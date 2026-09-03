# $physicsmodel

`$physicsmodel` is a [.pulseqc command](Home) available in **PulseModel**. It
describes the model's entire collision file (`.phy`) in one block: the collision
geometry, the ragdoll constraints, per-body mass and damping, and which bodies
are allowed to collide with each other.

It replaces both `$collisionmodel` and `$collisionjoints` from stock QC. There is
no separate joints command: the compiler counts the bones the collision geometry
lands on and decides by itself whether the result is a single rigid body or a
ragdoll.

## Syntax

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

> [!WARNING]
> `$physicsshape`, `$physicsjoint`, `$physicsmarkup`, `$physicscollide` and
> `$physicsnocollide` only exist inside `$physicsmodel`. Written at top level
> they are a compile error.

## Example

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

A ragdoll built from an authored physics mesh, with limits on three joints, a
heavier head, the hand folded into the forearm, and two collision pairs enabled.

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
| `fromrendermesh` | The same, but reusing a mesh already declared with [`$rendermesh`](rendermesh) instead of a separate file. |
| `fromrender` | No authored hull at all - hulls are **generated** from the render geometry by convex decomposition. |

Shapes are named after whatever identifies them (their bone, render mesh or
file). That name only appears in compiler messages, since bodies in the
collision file are identified by bone.

### Options for every mode

| Option | Default | Effect |
|---|---|---|
| `offsetorigin <x> <y> <z>` | `0 0 0` | Moves the geometry. |
| `offsetangles <p> <y> <r>` | `0 0 0` | Rotates the geometry, in degrees. |
| `importscale <f>` | `1` | Scales the geometry. Must be greater than 0. |
| `parentbone <bone>` | - | The bone the geometry attaches to. |
| `maxconvex <n>` | uncapped | Ceiling on how many pieces one shape may split into. |

Framing is applied as scale, then rotation, then translation.

### Options for fromfile and fromrendermesh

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

> [!IMPORTANT]
> `singlejoint` and `singlehull` require `parentbone`. Without it the compile
> fails.

> [!NOTE]
> A collision mesh modelled as one solid piece will not become a ragdoll - the
> geometry has to be rigged per bone and imported with `perjoint`.

### Options for fromrender

Generation settings, used only when hulls are computed from render geometry.

| Option | Default | Effect |
|---|---|---|
| `decimationfactor <f>` | `0.22` | Fraction of each generated hull's vertices to keep. Higher fits tighter and costs more. |
| `concavity <f>` | `0.04` | How closely the hulls follow concave detail. Lower is tighter and produces more pieces. |
| `maxhulls <n>` | `128` | Ceiling on generated pieces. |
| `cullweight <f>` | `0.42` | Minimum weight a vertex must carry on this body's bone for its face to be included. |
| `extrabone <bone>` | - | Also pulls in geometry weighted to this bone. Repeatable. |
| `excludemesh <rendermesh>` | - | Leaves a render mesh out of the generation. Repeatable. |

Without `parentbone`, `fromrender` builds one body from the whole render mesh
bound to the root - the usual case for a prop. With `parentbone`, it carves a
single body out of a skinned character, and that is when `cullweight`,
`extrabone` and `excludemesh` matter.

`decimationfactor` is clamped to `0.1` - `1.0`, `cullweight` to `0` - `1`, and
`maxhulls` to 128.

> [!TIP]
> Smoothly skinned characters need `cullweight` well below the default, or a body
> loses the faces that straddle its bone boundary.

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

Any axis may end with a bare number, which is its friction.

> [!IMPORTANT]
> An axis you do not write is **locked**, not free. Only the axes named here can
> move.

> [!NOTE]
> On a `free` or `limit` axis, omitted friction is `1`, not `0` - write an
> explicit `0` for a frictionless axis. A `fixed` axis is always frictionless and
> ignores the number.

> [!CAUTION]
> A bone may be named by several `$physicsjoint` lines, but naming the same axis
> twice is an error rather than a silent overwrite.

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
| `inertia <f>` | Inertia for this body. |
| `damping <f>` | Linear damping for this body. |
| `rotdamping <f>` | Rotational damping for this body. |
| `skip` | This bone gets no physics body at all. |
| `mergeinto <bone>` | Folds this bone's geometry into another body. |

> [!CAUTION]
> `skip` and `mergeinto` on one bone is an error - pick one. Writing the same
> field twice for a bone is also an error.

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
> The collision file stores an allowed-pair list, so there is nothing to cancel
> further down. A line matching no pair prints a warning and does nothing.

## Model-wide settings

| Command | Default | Effect |
|---|---|---|
| `$mass <kg>` | `1` | Total mass of the model, split across its bodies. |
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

> [!NOTE]
> Every body is at least 1 kg. A `$mass` of 0 or less does not fail the compile,
> it lands on that floor.

## See also

- [`$rendermesh`](rendermesh) - the meshes `fromrendermesh` and `excludemesh` name
- `$surfaceprop` - the material the collision reports; collision mesh materials are ignored
- `$contents`, `$jointcontents` - what the collision counts as for tracing
