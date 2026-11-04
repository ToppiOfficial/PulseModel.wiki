# $physicsmodel

`$physicsmodel` describes the model's entire collision file (`.phy`) in one block: the collision
geometry, the ragdoll constraints, per-body mass and damping, and which bodies
are allowed to collide with each other.

It gathers into one block what stock QC splits across `$collisionmodel` and
`$collisionjoints`. Those legacy commands are still accepted; `$physicsmodel` is
PulseModel's unified form. Collision geometry rigged to one bone produces a rigid
body; geometry rigged across several bones can produce a ragdoll.

## Syntax

```
$physicsmodel {
    $physicsshape <source> [ { options } ]
    ...
}
```

## Examples

### Basic collision mesh

```
$physicsmodel {
    $physicsshape fromfile "meshes/prop_phys.dmx"
    $mass 10
}
```

For a collision mesh rigged to one bone, this creates a rigid physics body
with a total mass of 10 kg. Use a collision mesh authored for your model.

### Ragdoll

```
$physicsmodel {
    $physicsshape fromfile "meshes/ragdoll_phys.dmx" {
        concave
    }

    $physicsjoint "spine_1"    x limit -25 25 y limit -20 20 z limit -15 15
    $physicsjoint "l_upperarm" { x limit -90 90 y free z fixed }

    $physicsmarkup "head"   massbias 2.0
    $physicsmarkup "l_hand" mergeinto "l_forearm"

    $physicscollide "l_upperarm" "spine_1"
    $physicscollide "r_upperarm" "spine_1"

    $mass 85
    $rootbone "pelvis"
}
```

A ragdoll built from an authored physics mesh, with constraints on two joints, a
heavier head, the hand folded into the forearm, and two collision pairs enabled.

## Block reference

```
$physicsmodel {
    $physicsshape <fromfile "<file>" | fromrendermesh <rendermesh> | fromrender> [ { ... } ]
    $physicsjoint <bone> [ { ] <x|y|z> <free|limit <min> <max>|fixed> [friction] ... [ } ]
    $physicsmarkup <bone> [ { ] <field> <value> ... [ } ]
    $physicscollide <bone> <bone>
    $physicsnocollide <bone> <bone>

    $mass <kg>
    $automass
    $masscenter <x> <y> <z>
    $rootbone <bone>
    $noselfcollisions
    $assumeworldspace
    $damping <value>
    $rotdamping <value>
    $inertia <value>
    $drag <value>
    $weldposition <epsilon>
    $weldnormal <epsilon>
    $phyname "<name>"
    $animatedfriction <min> <max> <timein> <timeout> <timehold>
}
```

Anything written directly inside the block is a `$command`. Inside the nested
`$physicsshape`, `$physicsjoint` and `$physicsmarkup` blocks the options are
plain words with no `$`.

Surface properties come from the model's `$surfaceprop`; the materials on the
collision geometry are ignored and never reach the model.

`$physicsshape`, `$physicsjoint`, `$physicsmarkup`, `$physicscollide` and
`$physicsnocollide` exist only inside `$physicsmodel`; at top level they are a
compile error.

## $physicsshape

```
$physicsshape fromfile "<file>"           [ { ... } ]
$physicsshape fromrendermesh <rendermesh> [ { ... } ]
$physicsshape fromrender                  [ { ... } ]
```

Where the collision geometry comes from. The block is optional - every option
has a default, so `$physicsshape fromfile "phys.dmx"` on its own is a complete
shape. Several `$physicsshape` lines may appear in one `$physicsmodel`.

| Mode | Geometry |
|---|---|
| `fromfile` | An authored collision mesh loaded from disk (`.dmx` or `.smd`). |
| `fromrendermesh` | Generates collision hulls by convex decomposition from one named mesh already declared with [`$rendermesh`](rendermesh). |
| `fromrender` | No authored hull at all - hulls are **generated** from the render geometry by convex decomposition. |

Compiler messages identify shapes by their bone, render mesh, or source file.
Use bone names when setting joint constraints and per-body properties.

### Options for every mode

| Option | Default | Effect |
|---|---|---|
| `offsetorigin <x> <y> <z>` | `0 0 0` | Moves the geometry. |
| `offsetangles <p> <y> <r>` | `0 0 0` | Rotates the geometry, in degrees. |
| `importscale <f>` | `1` | Scales the geometry. Must be greater than 0. |
| `parentbone <bone>` | - | The bone the geometry attaches to. |
| `maxconvex <n>` | uncapped | Ceiling on how many pieces one shape may split into. |

Framing is applied as scale, then rotation, then translation.

### Options for fromfile

| Option | Default | Effect |
|---|---|---|
| `importtype <perjoint\|singlejoint\|singlehull>` | `perjoint` | See below. |
| `concave` | off | Splits disjoint mesh islands into separate convex pieces instead of hulling the whole thing as one. |
| `remove2d` | off | Discards flat, zero-volume geometry that cannot become a hull. |

| Import type | Result |
|---|---|
| `perjoint` | Keeps the mesh's own rigging. The only mode that can produce a ragdoll on its own. |
| `singlejoint` | Pins every piece onto `parentbone`, whatever it was rigged to. |
| `singlehull` | Keeps only `parentbone`'s share of the mesh and drops the rest. |

`singlejoint` and `singlehull` both require `parentbone`. A collision mesh
modelled as one solid piece cannot become a ragdoll either way - the geometry has
to be rigged per bone and imported with `perjoint`.

### Options for fromrender and fromrendermesh

Both modes use the same convex decomposition pipeline. `fromrendermesh` limits its input to the named mesh. `importtype`, `concave`, and `remove2d` are exclusive to `fromfile` and are rejected by both generation modes.

| Option | Default | Effect |
|---|---|---|
| `decimationfactor <f>` | `0.22` | Fraction of each generated hull's vertices to keep. Higher fits tighter and costs more. |
| `concavity <f>` | `0.04` | How closely the hulls follow concave detail. Lower is tighter and produces more pieces. |
| `maxhulls <n>` | `128` | Ceiling on generated pieces. |
| `maxdepth <n>` | `4` | Maximum decomposition recursion depth, from `0` to `10`. |
| `cullweight <f>` | `0.42` | Minimum weight a vertex must carry on this body's bone for its face to be included. |
| `extrabone <bone>` | - | Also pulls in geometry weighted to this bone. Repeatable. |
| `excludemesh <rendermesh>` | - | **fromrender only.** Leaves a render mesh out of generation. Repeatable; rejected by `fromrendermesh`. |

Without `parentbone`, either generation mode builds one body bound to the root.
`fromrender` uses the whole render model, while `fromrendermesh` uses only the
named mesh. With `parentbone`, both filter that geometry by bone weights using
`cullweight` and optional `extrabone` entries. `excludemesh` applies only to
`fromrender`, with or without `parentbone`.

For example, generate collision from a single declared render mesh:

```
$physicsmodel {
    $physicsshape fromrendermesh "body" {
        concavity 0.04
        maxhulls 8
        maxdepth 4
    }
}
```

`decimationfactor` is clamped to `0.1` - `1.0`, `cullweight` to `0` - `1`, and
`maxhulls` to 128.

Smoothly skinned characters need `cullweight` well below the default, or a body
loses the faces that straddle its bone boundary.

> [!WARNING]
> Generated collision is a convenience, not a replacement for an authored hull.
> Expect to tune `concavity` and `decimationfactor` per model, and check the
> result in-game before shipping it.

## $physicsjoint

```
$physicsjoint <bone> x limit -25 25  y free  z fixed
$physicsjoint <bone> { x limit -25 25 0.5 }
```

Ragdoll constraints for one bone. Braces are optional - without them the axes run
to the end of the line.

| Type | Meaning |
|---|---|
| `free` | The axis rotates without limit. |
| `limit <min> <max>` | The axis rotates within those angles, in degrees. |
| `fixed` | The axis does not rotate. |

Any axis may end with a bare number, which is its friction; left off, it is `1`.
A `fixed` axis is always frictionless and ignores the number.

Only the axes named here move: an axis you do not write is locked. A bone may be
named by several `$physicsjoint` lines, but naming the same axis twice is an
error rather than a silent overwrite.

## $physicsmarkup

```
$physicsmarkup <bone> massbias 2.0 damping 0.5
$physicsmarkup <bone> { skip }
```

Per-body overrides. Braces are optional, the same as `$physicsjoint`. Each field
falls back to the `$physicsmodel` setting of the same name when it is not written
here.

| Field | Effect |
|---|---|
| `massbias <f>` | Scales this body's share of the model's total mass. |
| `mass <kg>` | Gives this body exactly this mass, on top of `$mass`. Must be greater than 0. |
| `inertia <f>` | Inertia for this body. |
| `damping <f>` | Linear damping for this body. |
| `rotdamping <f>` | Rotational damping for this body. |
| `skip` | This bone gets no physics body at all. |
| `mergeinto <bone>` | Folds this bone's geometry into another body. |

`skip` and `mergeinto` on one bone is an error - pick one - as is `mass` with
`massbias`, or writing the same field twice for a bone.

### Fixed mass

Bodies without `mass` split `$mass` by volume and `massbias` as usual. Each body
with `mass` gets exactly that value and adds it to the model's total, so the other
bodies keep their masses:

```
$physicsmodel {
    $physicsshape fromfile "meshes/character_phys.dmx"
    $mass 85
    $physicsmarkup "tail_1" mass 6
}
```

The template bodies still share 85 kg, `tail_1` weighs 6 kg, and the model totals
91 kg. The collision file stores this as an ordinary `massbias` and total mass.

When every body has `mass`, the total is their sum and `$mass` is unused. Under
`$automass`, `mass` is ignored with a warning.

> [!WARNING]
> A body without `mass` on an otherwise all-`mass` model takes the whole `$mass`
> alone - 1 kg if `$mass` is not written.

## $physicscollide and $physicsnocollide

```
$physicscollide <bone> <bone>
$physicsnocollide <bone> <bone>
```

By default the bodies of a ragdoll do not collide with each other.
`$physicscollide` enables one pair; the pair is symmetric, so the order of the
two bones does not matter. Use it to stop limbs passing through the torso.

`$physicsnocollide` removes a pair that was already enabled.

> [!IMPORTANT]
> `$physicsnocollide` only cancels `$physicscollide` lines written **above** it.
> A line matching no enabled pair prints a warning and does nothing.

## Model-wide settings

| Command | Default | Effect |
|---|---|---|
| `$mass <kg>` | `1` | Total mass shared across the bodies that have no `mass` markup. |
| `$automass` | off | Derives mass from the collision volume instead. |
| `$masscenter <x> <y> <z>` | - | Forces the center of mass. |
| `$rootbone <bone>` | - | The bone the ragdoll hierarchy is built from. |
| `$noselfcollisions` | off | No body of this model ever collides with another. |
| `$assumeworldspace` | off | The collision source is already in model space, so it is not remapped onto the skeleton's bind pose. |
| `$damping <f>` | `0` | Default linear damping for every body. |
| `$rotdamping <f>` | `0` | Default rotational damping for every body. |
| `$inertia <f>` | `1` | Default inertia for every body. |
| `$drag <f>` | engine default | Air drag. Left out of the file entirely unless written. |
| `$weldposition <f>` | `0` | Position tolerance when merging collision vertices. |
| `$weldnormal <f>` | `0.999` | Normal tolerance when merging collision vertices. |
| `$phyname "<name>"` | model name | Name recorded inside the collision file. |
| `$animatedfriction <min> <max> <timein> <timeout> <timehold>` | off | Ragdoll joint friction ramp, for a ragdoll that stiffens after being hit. |

Every body is at least 1 kg. A `$mass` of 0 or less does not fail the compile,
it lands on that floor.
