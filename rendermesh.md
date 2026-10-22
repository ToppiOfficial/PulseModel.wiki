# $rendermesh

`$rendermesh` loads
a mesh source file (`.dmx`, `.smd` or `.fbx`) and gives it a name the rest of the
script can refer to. It does not draw anything on its own - a
[`$modelgroup`](modelgroup) has to reference the name before the mesh reaches the
compiled model. Together the two commands cover what stock QC splits across
`$body`, `$model` and `$bodygroup`, which are also still accepted.

An optional block edits the mesh as it loads: filtering out meshes, culling
bones, welding, inflating, flipping normals, decimating, adding a toon outline and attaching legacy morph files. The source file on
disk is never modified.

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
    $removemeshword <keyword>
    $cullvertex <stream> <threshold>
    $skinnedbonecull <aggressive|tree>
    $weld [seams] [sharp [<degrees>]]
    $inflate <float> [material <name> ...]
    $inflate <float> [mesh <name> ...]
    $flipnormals
    $scalebone <bone> <factor> [x] [y] [z]
    $decimate <factor>
    $decimatemesh <factor> <mesh> [<mesh> ...]
    $use_skeletalaware_decimation
    $toonoutline <stream> <thickness> [<min> <max>] [noweld] [permaterial]
                 [forceuseoutline] [materialname <name>] [cdmaterial <dir>]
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
> meshes, so `$exceptionlist` on an SMD is an error - use `$removemeshword`.

### $removemeshword

```
$removemeshword <keyword>
```

Drops every face whose **material** name contains the keyword (case-insensitive,
matched anywhere in the name). Repeatable, works on any source format, and is
independent of `$exceptionlist`.

```
$removemeshword "_proxy"
$removemeshword "shadowmesh"
```

### $cullvertex

```
$cullvertex <stream> <threshold>
```

Deletes every vertex whose weight in `<stream>` is above `<threshold>`, along
with every face touching it. `<stream>` names a per-vertex float stream in a DMX
mesh, written exactly as it is in the file including its `$N` suffix
(`cullvertex$0`), case-insensitive. Repeatable, one stream per line.

The cull happens as the file loads, before every other option in the block. A
DmeMesh without the stream is left untouched; a stream no mesh in the file has
prints a warning. DMX only - an SMD or FBX source is an error.

```
$rendermesh body "meshes/body.dmx" {
    $cullvertex "cullvertex$0" 0.5
}
```

This removes every face touching a vertex weighted above `0.5` in the
`cullvertex` vertex group.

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

This adds to the compiler's own bone collapse rather than replacing it. Bones
kept alive by attachments, hitboxes, `$definebone` or `$donotcollapse` survive as
usual.

### $weld

```
$weld [seams] [sharp [<degrees>]]
```

Merges vertices sharing an exact position, within one material and with
identical bone weights. Normals are averaged. Adding `seams` also merges across
differing UVs, fusing texture seams; without it a UV split keeps its own vertex.

`sharp` preserves hard edges the way Blender's sharp-edge handling does: two
vertices at the same position whose normals were authored split stay separate
instead of averaging into one smooth normal. Everything else still welds.

The optional `<degrees>` is a tolerance, not a smoothing angle - normals that
differ by less than it merge anyway. Leave it off to keep every authored split,
or give a small value (5-30) to fuse near-identical normals an exporter wrote
with slightly different floats.

```
$weld                  // merge everything, all normals averaged
$weld sharp            // merge, but never smooth an authored hard edge
$weld seams sharp 30   // also fuse UV seams; normals within 30 deg merge
```

> [!WARNING]
> Plain `$weld` averages normals, so intentional hard edges (mechanical parts,
> creased armor) smooth out. Use `$weld sharp` when the mesh has hard edges worth
> keeping, and plain `$weld` only to repair an exporter that split everything.

### $inflate

```
$inflate <float>
$inflate <float> material <name> [<name> ...]
$inflate <float> mesh <name> [<name> ...]
```

Moves each vertex along its normal by the given distance in model units.
Positive values expand an outward-facing mesh, negative values shrink it, and
`0` (the default) leaves it unchanged. The value must be finite.

This offsets the existing surface without duplicating vertices or faces or
adding a second shell. It changes the surface along its normals rather than
scaling the model around an origin. Morph targets receive the same normal-based
offset, including those imported through `$vta` or `$vca`.

With no scope the whole source inflates. `material` limits it to vertices using
the named materials - the path and extension are ignored, so `body` matches
`models/char/body.vmt`. `mesh` limits it to the named meshes inside the source
file, the same names `$exceptionlist` uses.

`$inflate` is repeatable and the lines run in script order, so a whole-source
pass followed by a scoped one stacks on the vertices both select.

```
$rendermesh body "meshes/body.dmx" {
    $inflate 0.5
    $inflate -0.25 material "hood" "cape"
    $inflate 1.0 mesh "shell"
}
```

A scope that matches no vertex is a compile error, and a mesh name may appear in
only one `$inflate mesh` line.

> [!WARNING]
> `mesh` needs named meshes, so it is DMX and FBX only - an SMD has none. Use
> `material` there.

Inflation runs after welding and morph loading, before `$flipnormals` and
decimation. Writing `$flipnormals` first does not reverse the inflation direction.

### $flipnormals

```
$flipnormals
```

Inverts the mesh's vertex normals and reverses triangle winding, turning its
faces inside out. Morph normal deltas are inverted too. Vertex positions and
the number of vertices and faces stay unchanged.

```
$rendermesh lining "meshes/lining.dmx" {
    $flipnormals
}
```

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

### $toonoutline

```
$toonoutline <stream> <thickness> [<min> <max>] [noweld] [permaterial]
             [forceuseoutline] [materialname <name>] [cdmaterial <dir>]
```

Adds an inverse-hull outline: a copy of the mesh, pushed out along its normals,
turned inside out and given its own material. The original mesh is unchanged.

`<stream>` names a per-vertex float stream in a DMX 22 mesh, written exactly as
it is in the file including its `$N` suffix (`toonoutline_weight$0`,
`outline$1`), case-insensitive. Each vertex is pushed out by `<thickness>` ×
its weight. Faces with a corner weight outside
`<min>`-`<max>` (default `0.1`-`1.0`) get no outline.

A DmeMesh without the stream counts as weight `0`. `forceuseoutline` makes it
`1.0` instead; meshes with the stream keep their weights. A stream no mesh in the
file has is an error unless `forceuseoutline` is given, which is also how SMD and
FBX sources are outlined. If nothing ends up outlined, the compile fails.

> [!TIP]
> Export the weights with PulseSrcOps (a fork of Blender Source Tools), which
> writes any `name$N` vertex group as a DMX vertex stream, or with any DMX
> exporter that supports custom vertex data.

| Option | Result |
|---|---|
| `noweld` | Don't weld the outline's seams. By default the outline is welded so hard edges and UV seams don't split the line. |
| `permaterial` | One `<material>_toonoutline` per source material instead of a single outline material. `materialname` changes the suffix. |
| `materialname <name>` | Sets the outline material name, default `toonoutline`. With `permaterial` it becomes the suffix: `materialname ink` gives `skin_ink`. |
| `cdmaterial <dir>` | Folder under `materials/` for the outline materials. Works with every other option. |

```
$rendermesh body "meshes/body.dmx" {
    $decimate 0.6
    $toonoutline "toonoutline_weight$0" 0.4 0.2 1.0 permaterial cdmaterial "models/mychar/outline/"
}
```

This outlines every face whose weights are all at least `0.2`, giving
materials such as `models/mychar/outline/skin_toonoutline`.

`$toonoutline` always runs last in the block, after `$inflate`, `$scalebone`,
`$flipnormals` and `$decimate`. A `decimatemodel` LOD reduces the outline too.
Flexes move the outline with the face and re-aim its offset along the flexed
normal, which needs normal deltas in the DMX.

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
