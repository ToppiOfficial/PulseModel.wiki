# $rendermesh

`$rendermesh` loads
a mesh source file (`.dmx`, `.smd` or `.fbx`) and gives it a name the rest of the
script can refer to. It does not draw anything on its own - a
[`$modelgroup`](modelgroup) has to reference the name before the mesh reaches the
compiled model. Together the two commands cover what stock QC splits across
`$body`, `$model` and `$bodygroup`, which are also still accepted.

An optional block edits the mesh as it loads: filtering out meshes, culling
bones, scaling bones, decimating, attaching legacy morph files, and running
ordered selection, geometry and weight edits through
[`$meshedit`](#meshedit). The source file on disk is never modified.

For an unedited mesh, `$modelgroup` can also load a filename directly,
provided it includes `.smd`, `.dmx`, or `.fbx`. This creates a private render mesh
without a named alias or the editing/filtering options below. See
[direct source files and caveats](modelgroup#direct-source-files).

## Syntax

```
$rendermesh <name> "<file>"

$rendermesh <name> "<file>" { options }
```

The name must be unique. The file extension may be omitted - `.dmx`, `.smd` and
`.fbx` are tried in that order. Paths are relative to the script.

What is read from the file is geometry, bones and morph shapes. The flex rig
behind those shapes comes from `$datamodelflexes`, and DMX bone markup from
`$datamodeljoints`.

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

This loads three meshes, draws the body and head together as the model's base,
and makes the hat a switchable bodygroup.

The same source can be loaded under different names with different options.
Options on one entry do not affect another. Each entry needs a unique name.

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

Chooses which named meshes inside the file are used. `inclusive` (the default)
keeps only what is listed; `exclusive` keeps everything except what is listed.
Names are case-insensitive and match the mesh's name in the source file.

An excluded mesh contributes no geometry, no materials and no morph shapes, so
this also keeps unwanted materials out of the model's material list.

```
$rendermesh head "meshes/character.dmx" {
    $exceptionlist { head eyes teeth }
}
```

A listed name that matches nothing in the file is a compile error, so typos
cannot pass silently.

> [!WARNING]
> DMX and FBX only. An SMD groups its triangles by material and has no named
> meshes, so `$exceptionlist` on an SMD is an error - use `$selectmaterial` in a
> [`$meshedit`](#meshedit) block.

### $skinnedbonecull

```
$skinnedbonecull <aggressive|tree>
```

Drops every bone that no vertex of this mesh is weighted to. Useful when a
shared skeleton export gives each body part the full rig.

| Mode | Result |
|---|---|
| `tree` | Keeps the parent chain above each skinned bone, so the hierarchy stays intact. |
| `aggressive` | Keeps only bones that are actually skinned; a dropped parent's transform is folded into what remains below it. |

It runs after every `$meshedit` block, so bones skinned only by deleted geometry
are dropped too. This adds to the compiler's own bone collapse rather than
replacing it. Bones
kept alive by attachments, hitboxes, `$definebone` or `$donotcollapse` survive as
usual.

### $scalebone

```
$scalebone <bone> <factor> [x] [y] [z]
```

Scales a bone around its own origin, along its own bind-pose axes, and bakes
the result into this render mesh. It works like scaling a bone in Blender's pose
mode and applying it. Vertices move in proportion to the weight they have on the
bone or any of its children. Normals, tangents and morph deltas are updated to
match, and the child bones' positions move with the scale.

With no axes, the bone scales on all three. Listing axes limits the scale to
those axes, in any combination, and the others stay at 1. `<factor>` must be
greater than 0. An unknown bone name is an error. Repeatable.

A child with its own `$scalebone` scales relative to its parent: its factor
stacks on top of the parent's, whatever order the lines are written in.

```
$rendermesh body "meshes/body.dmx" {
    $scalebone "ValveBiped.Bip01_Head1" 1.3
    $scalebone "ValveBiped.Bip01_L_UpperArm" 2
    $scalebone "ValveBiped.Bip01_L_Forearm" 0.5 y
}
```

The head grows by 1.3 on every axis. The whole left arm doubles in size, and the
forearm gets an extra 0.5 on its own y axis.

> [!NOTE]
> When a child's axes don't line up with its parent's, a non-uniform parent
> scale shears the child instead of scaling it cleanly, as it does in Blender.

### $decimate

```
$decimate <factor>
```

Reduces the mesh to that fraction of its face count as it loads - `0.5` is
roughly half the triangles. The factor must be above `0` and at most `1.0`
(`1.0` leaves the mesh untouched). The result stays rigged to the same skeleton.

This affects the mesh everywhere it is used. To lower detail only at distance,
use `decimatemodel` inside `$lod` instead.

### $decimatemesh

```
$decimatemesh <factor> <mesh> [<mesh> ...]
```

The same as `$decimate`, limited to the named meshes inside the source file (DMX
or FBX mesh names). The names must be on the same line as the command. Meshes not
listed are left alone, and a mesh may appear in only one `$decimatemesh` line.

`$decimate` and `$decimatemesh` lines run in script order, so a `$decimate` after
a `$decimatemesh` reduces the named meshes again.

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

Makes every `$decimate` and `$decimatemesh` in this block take the rig into account. Triangles
driven by different bones are harder to merge, so small weighted parts like
fingers keep their shape instead of vanishing first. Parts moved by a single
bone still reduce normally.

Its position in the block does not matter. Without it, decimation uses shape
alone. A mesh with one bone or none decimates the same either way.

```
$rendermesh "body" "body.dmx"
{
    $use_skeletalaware_decimation
    $decimate 0.5
}
```

### $meshedit

```
$meshedit [ignoreselectwarn] {
    <operation> [arguments]
    ...
}
```

Runs an ordered list of operations against a vertex selection, the way you would
in a modelling tool. One operation per line; the leading `$` is optional.

Every block starts with the **whole mesh selected**, and operations run top to
bottom. A block is repeatable; each one starts fresh and they run in script
order, after `$scalebone` and decimation, and before `$skinnedbonecull`.

Put `$inflate`, `$flipnormals` and `$weld` inside `$meshedit`. The former
`$rendermesh` options `$removemesh`, `$removemeshword`, `$cullvertex` and
`$toonoutline` are no longer accepted. Use selection and geometry operations below.

`ignoreselectwarn` suppresses unmatched-selection warnings for this block only.
Other warnings and validation errors still apply.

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

This builds an inverse-hull outline: the faces weighted into the `outline`
stream are copied, the copy is pushed out, turned inside out and given its own
material. The original faces are untouched.

#### Selection

| Operation | Selects |
|---|---|
| `$selectall` / `$selectnone` | Everything / nothing. |
| `$invertselection` | Flips the selection. |
| `$selectmaterial [mode] [contains] <name> [<name> ...]` | Vertices using the materials. Case-insensitive, path and extension ignored. `contains` matches any material whose name includes one of the words instead. |
| `$selectmesh [mode] <name>` | Vertices of a named mesh in the file. |
| `$selectmeshbystream [mode] <stream>` | Vertices of every mesh that carries the stream, whatever its values. |
| `$selectdatastream [mode] <stream> [threshold]` | Vertices whose stream value is at least `threshold` (default `0.5`). |
| `$selectweights [mode] <bone> [threshold] [selectchildren]` | Vertices weighted to the bone above `threshold` (default `0.001`). `selectchildren` also counts every descendant bone. |

`mode` is `add` (the default), `subtract` or `intersect`, written straight after
the operation name. Since the selection starts full, an `add` on its own changes
nothing - begin with `$selectnone`, or use `intersect`.

Streams are per-vertex float streams in a DMX mesh, written exactly as in the
file including the `$N` suffix (`outline$0`), case-insensitive. A
selection matching no vertices prints a warning unless `ignoreselectwarn` is
set. `$selectmesh`, `$selectmeshbystream` and `$selectdatastream` are DMX only;
on an SMD or FBX source they are an error.

#### Geometry

| Operation | Effect |
|---|---|
| `$deleteselection faces` | Deletes every face whose three corners are selected. |
| `$deleteselection vertices` | Deletes the selected vertices and every face touching one. |
| `$duplicatemesh [replaceselection]` | Copies the selected faces. `replaceselection` makes the copy the new selection. |
| `$replacematerial <material>` | Assigns the material to the selected faces. |
| `$flipnormals` | Inverts normals and winding of the selected faces. |
| `$weld [distance] [sharpedges]` | Merges selected vertices within `distance` (default `0.0001`). |
| `$inflate <amount> [hull\|normals] [thicknessclamp <factor>]` | Pushes the selected vertices out by `amount` model units. |

To inflate the whole mesh along its vertex normals, then shrink only the hood
and cape, use separate selections. Normal flipping follows the selection too:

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

Use `$selectmesh` for named DMX meshes instead of `$selectmaterial`. An unmatched
selection makes these geometry operations no-ops. Material selection works with
DMX, SMD and FBX sources.

Face operations act on faces whose three corners are selected. A vertex shared
with an unselected face is split off first, so faces outside the selection keep
their shape and material.

`$weld` merges across UV seams but only between vertices with the same material
and identical bone weights; each cluster lands on its centroid. Normals are
averaged unless `sharpedges` is given, which keeps authored normal splits.

`$inflate` defaults to `hull`, which pushes along a normal rebuilt from the face
geometry - Blender Solidify's high quality normals - so authored normals cannot
bend the shell. `normals` pushes along the vertex normals instead.
`thicknessclamp` works like Solidify's Clamp: a vertex whose shortest edge is
under `amount` × `factor` is pushed proportionally less. Morph targets follow.

#### Weights

| Operation | Effect |
|---|---|
| `$setweight <bone> [weight]` | Sets the bone's weight on the selected vertices (default `1.0`) and scales the other influences to fill the rest. `1.0` makes the bone the only influence. |
| `$shiftweights <bone> <x> <y> <z> <pitch> <yaw> <roll> [residualbone] [worldaxes]` | Ramps weight off the bone along a direction. Ignores the selection. |

`$shiftweights` measures each vertex along the offset `<x y z>`, rotated by
`<pitch yaw roll>`, starting from the bone's bind-pose origin. The offset is in
the bone's own axes, or model axes with `worldaxes`. At the origin and behind it
the vertex hands **all** of its weight on the bone to `residualbone`; at the far
end of the offset and beyond it keeps it all; in between it blends linearly.
Without `residualbone`, the shifted weight is spread over the vertex's other
influences. Only vertices weighted to the bone are touched.

```
$meshedit {
    $shiftweights "ValveBiped.Bip01_L_Forearm" 6 0 0 0 0 0 "ValveBiped.Bip01_L_UpperArm"
}
```

This ramps the forearm's weight in over the first 6 units past the elbow, handing
the rest to the upper arm.

Weights must be between `0` and `1`, and an unknown bone is an error. A vertex
that cannot take the edit - no other influence to absorb the weight, or already
at the influence limit - is left unchanged and counted in a warning.

### $nomorph

```
$nomorph
```

Skips morph data for this mesh entirely - delta shapes, flex keys and balance
data are never read. `$nofacial` is an accepted spelling. Use it on a mesh that
ships with leftover shapes you do not want.

### $vta

```
$vta "<file>" {
    flex "<name>" frame <index> [position <f>] [decay <f>]
    ...
}
```

Imports morph targets from a legacy `.vta` file onto an SMD mesh.

```
$rendermesh head "meshes/head.smd" {
    $vta "meshes/head.vta" {
        flex "smile" frame 1
        flex "frown" frame 2
        flex "blink" frame 3
    }
}
```

A `.vta` file does not name its shapes, so every shape must be named here and
picked by frame index. A `flex` line without `frame <index>` is an error.

> [!WARNING]
> SMD only - a DMX carries its own delta shapes. `$vta` also conflicts with
> `$nomorph`.

### $vca

```
$vca "<file>" [<controller name>]
```

Vertex cache animation. Same file format as `$vta`, but the frames play back as
an animation driven by a single flex controller instead of being named shapes,
so nothing is listed. The controller name defaults to the file's basename.

> [!WARNING]
> SMD only, and `$vta` and `$vca` cannot both be used on one mesh.
