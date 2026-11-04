# $rendermesh

`$rendermesh` loads a mesh source (`.dmx`, `.smd` or `.fbx`) under a name. It
draws nothing until a [`$modelgroup`](modelgroup) references that name. Together
the two replace stock `$body`, `$model` and `$bodygroup`, which are still
accepted.

The optional block edits the mesh as it loads; the file on disk is never
modified. An unedited mesh can also be loaded straight from `$modelgroup` - see
[direct source files](modelgroup#direct-source-files).

## Syntax

```
$rendermesh <name> "<file>"

$rendermesh <name> "<file>" { options }
```

The name must be unique. The extension may be omitted - `.dmx`, `.smd` and
`.fbx` are tried in that order. Paths are relative to the script.

Only geometry, bones and morph shapes are read. The flex rig comes from
`$datamodelflexes` and DMX bone markup from `$datamodeljoints`.

## Example

```
$rendermesh body "meshes/survivor_body.dmx"
$rendermesh head "meshes/survivor_head.dmx"
$rendermesh hat  "meshes/hat.dmx"

$modelgroup base { mesh body head }
$modelgroup headwear {
    blank
    mesh hat
}
```

The same file can be loaded under several names with different options; options
on one entry never affect another.

## Options

```
$rendermesh <name> "<file>" {
    $exceptionlist [inclusive|exclusive] { <mesh name> ... }
    $skinnedbonecull <aggressive|tree>
    $scalebone <bone> <factor> [x] [y] [z]
    $decimate <factor>
    $decimatemesh <factor> <mesh> [<mesh> ...]
    $use_skeletalaware_decimation
    $meshedit [ignoreselectwarn] { <operation> ... }
    $nomorph
    $vta "<file>" { flex "<name>" frame <index> [position <f>] [decay <f>] ... }
    $vca "<file>" [<controller name>]
}
```

### $exceptionlist

```
$exceptionlist [inclusive|exclusive] { <mesh name> ... }
```

`inclusive` (the default) keeps only the listed meshes; `exclusive` keeps
everything else. Names are case-insensitive. An excluded mesh contributes no
geometry, materials or morph shapes. A name that matches nothing is a compile
error.

```
$rendermesh head "meshes/character.dmx" {
    $exceptionlist { head eyes teeth }
}
```

> [!WARNING]
> DMX and FBX only. An SMD has no named meshes, so this is an error there - use
> `$selectmaterial` in a [`$meshedit`](#meshedit) block.

### $skinnedbonecull

```
$skinnedbonecull <aggressive|tree>
```

Drops every bone no vertex of this mesh is weighted to.

| Mode | Result |
|---|---|
| `tree` | Keeps the parent chain above each skinned bone. |
| `aggressive` | Keeps only skinned bones; a dropped parent's transform is folded into what remains below it. |

Runs after every `$meshedit` block, so bones skinned only by deleted geometry are
dropped too. This is in addition to the normal bone collapse; bones kept by
attachments, hitboxes, `$definebone` or `$donotcollapse` survive as usual.

### $scalebone

```
$scalebone <bone> <factor> [x] [y] [z]
```

Scales a bone around its own origin, along its bind-pose axes, and bakes the
result into this mesh - pose-mode scale plus apply, as in Blender. Vertices move
by their weight on the bone and its children; normals, tangents, morph deltas and
child bone positions follow.

No axes scales all three; listed axes limit it to those. `<factor>` must be
greater than 0, and an unknown bone is an error. Repeatable. A child's
`$scalebone` stacks on its parent's, regardless of line order.

```
$rendermesh body "meshes/body.dmx" {
    $scalebone "ValveBiped.Bip01_Head1" 1.3
    $scalebone "ValveBiped.Bip01_L_UpperArm" 2
    $scalebone "ValveBiped.Bip01_L_Forearm" 0.5 y
}
```

> [!NOTE]
> When a child's axes don't line up with its parent's, a non-uniform parent
> scale shears the child, as it does in Blender.

### $decimate

```
$decimate <factor>
```

Reduces the mesh to that fraction of its faces as it loads. The factor is above
`0` and at most `1.0`; the result stays rigged. This affects the mesh everywhere
it is used - for distance-only reduction use `decimatemodel` in `$lod`.

### $decimatemesh

```
$decimatemesh <factor> <mesh> [<mesh> ...]
```

`$decimate` limited to the named DMX/FBX meshes, written on the same line. A mesh
may appear in only one `$decimatemesh`. `$decimate` and `$decimatemesh` run in
script order, so a later `$decimate` reduces the named meshes again.

```
$rendermesh "body" "body.dmx"
{
    $decimatemesh 0.3 "hair" "beard"
    $decimatemesh 0.6 "jacket"
}
```

### $use_skeletalaware_decimation

```
$use_skeletalaware_decimation
```

Makes every `$decimate` and `$decimatemesh` in the block weigh the rig:
triangles driven by different bones resist merging, so small weighted parts like
fingers keep their shape. Single-bone regions reduce normally. Position in the
block does not matter.

### $meshedit

```
$meshedit [ignoreselectwarn] {
    <operation> [arguments]
    ...
}
```

An ordered list of operations on a vertex selection, one per line; the leading
`$` is optional. Each block starts with the **whole mesh selected**. Blocks are
repeatable and run in script order, after `$scalebone` and decimation and before
`$skinnedbonecull`.

`ignoreselectwarn` suppresses unmatched-selection warnings for this block only.

```
$rendermesh body "meshes/body.dmx" {
    $meshedit {
        $selectnone
        $selectdatastream "outline$0" 0.1
        $duplicatemesh replaceselection
        $inflate 0.4
        $flipnormals
        $replacematerial "models/mychar/outline"
    }
}
```

An inverse-hull outline: faces weighted into the `outline` stream are copied,
pushed out, flipped and given their own material.

#### Selection

| Operation | Selects |
|---|---|
| `$selectall` / `$selectnone` | Everything / nothing. |
| `$invertselection` | Flips the selection. |
| `$selectmaterial [mode] [contains] <name> [<name> ...]` | Vertices using the materials. Case-insensitive, path and extension ignored. `contains` matches any material whose name includes one of the words. |
| `$selectmesh [mode] <name>` | Vertices of a named mesh in the file. |
| `$selectmeshbystream [mode] <stream>` | Vertices of every mesh that carries the stream. |
| `$selectdatastream [mode] <stream> [threshold]` | Vertices whose stream value is at least `threshold` (default `0.5`). |
| `$selectweights [mode] <bone> [threshold] [selectchildren]` | Vertices weighted to the bone above `threshold` (default `0.001`). `selectchildren` counts every descendant too. |

`mode` is `add` (default), `subtract` or `intersect`, written right after the
operation. Since the selection starts full, a lone `add` changes nothing - start
with `$selectnone` or use `intersect`.

Streams are DMX per-vertex float streams, named as in the file including the
`$N` suffix (`outline$0`), case-insensitive. An empty selection warns unless
`ignoreselectwarn` is set. `$selectmesh`, `$selectmeshbystream` and
`$selectdatastream` are DMX only.

#### Geometry

| Operation | Effect |
|---|---|
| `$deleteselection faces` | Deletes every face whose three corners are selected. |
| `$deleteselection vertices` | Deletes the selected vertices and every face touching one. |
| `$duplicatemesh [replaceselection]` | Copies the selected faces. `replaceselection` selects the copy. |
| `$replacematerial <material>` | Assigns the material to the selected faces. |
| `$flipnormals` | Inverts normals and winding of the selected faces. |
| `$weld [distance] [sharpedges]` | Merges selected vertices within `distance` (default `0.0001`). |
| `$inflate <amount> [hull\|normals] [thicknessclamp <factor>]` | Pushes the selected vertices out by `amount` units. |

```
$rendermesh body "meshes/body.dmx" {
    $meshedit {
        $inflate 0.5 normals
        $selectnone
        $selectmaterial "hood" "cape"
        $inflate -0.25 normals
        $selectall
        $flipnormals
    }
}
```

An empty selection makes these operations no-ops. Face operations act on faces
whose three corners are selected; a vertex shared with an unselected face is
split off first, so faces outside the selection keep their shape and material.

`$weld` merges across UV seams but only between vertices with the same material
and identical weights; each cluster lands on its centroid. Normals are averaged
unless `sharpedges` keeps authored splits.

`$inflate` defaults to `hull`, pushing along normals rebuilt from face geometry
(Solidify's high-quality normals); `normals` uses the vertex normals.
`thicknessclamp` works like Solidify's Clamp: a vertex whose shortest edge is
under `amount` × `factor` is pushed proportionally less. Morph targets follow.

#### Weights

| Operation | Effect |
|---|---|
| `$setweight <bone> [weight]` | Sets the bone's weight on the selected vertices (default `1.0`), scaling other influences to fill the rest. |
| `$shiftweights <bone> <x> <y> <z> <pitch> <yaw> <roll> [residualbone] [worldaxes]` | Ramps weight off the bone along a direction. Ignores the selection. |

`$shiftweights` measures each vertex along the offset `<x y z>`, rotated by
`<pitch yaw roll>`, from the bone's bind-pose origin - in bone axes, or model
axes with `worldaxes`. At and behind the origin the vertex hands **all** its
weight on the bone to `residualbone`; at and past the far end it keeps it all;
in between it blends linearly. Without `residualbone` the weight is spread over
the vertex's other influences.

```
$meshedit {
    $shiftweights "ValveBiped.Bip01_L_Forearm" 6 0 0 0 0 0 "ValveBiped.Bip01_L_UpperArm"
}
```

Weights must be `0` to `1`, and an unknown bone is an error. A vertex that cannot
take the edit - no other influence to absorb it, or at the influence limit - is
left unchanged and counted in a warning.

### $nomorph

```
$nomorph
```

Skips all morph data for this mesh - delta shapes, flex keys and balance.
`$nofacial` is an accepted spelling.

### $vta

```
$vta "<file>" {
    flex "<name>" frame <index> [position <f>] [decay <f>]
    ...
}
```

Imports morph targets from a `.vta` onto an SMD mesh. Every shape must be named
and picked by frame; a `flex` line without `frame <index>` is an error.

```
$rendermesh head "meshes/head.smd" {
    $vta "meshes/head.vta" {
        flex "smile" frame 1
        flex "frown" frame 2
    }
}
```

SMD only, and conflicts with `$nomorph`.

### $vca

```
$vca "<file>" [<controller name>]
```

Vertex cache animation: a `.vta` whose frames play back driven by one flex
controller, named after the file's basename by default. SMD only, and cannot be
combined with `$vta` on one mesh.
