# $rendermesh

`$rendermesh` is a [.pulseqc command](Home) available in **PulseModel**. It loads
a mesh source file (`.dmx`, `.smd` or `.fbx`) and gives it a name the rest of the
script can refer to. It does not draw anything on its own - a
[`$modelgroup`](modelgroup) has to reference the name before the mesh reaches the
compiled model. Together the two commands replace stock QC's `$body`, `$model`
and `$bodygroup`.

An optional block edits the mesh as it loads: filtering out meshes, culling
bones, welding, decimating and attaching legacy morph files. The source file on
disk is never modified.

## Syntax

```
$rendermesh <name> "<file>"

$rendermesh <name> "<file>" {
    $exceptionlist [inclusive|exclusive] { <mesh name> ... }
    $removemeshword <keyword>
    $skinnedbonecull <aggressive|tree>
    $weld [seams]
    $decimate <factor>
    $nomorph
    $vta "<file>" { flex "<name>" frame <index> [position <f>] [decay <f>] ... }
    $vca "<file>" [<controller name>]
}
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

> [!NOTE]
> Every `$rendermesh` gets its own private copy of the file. Two entries can
> point at the same source with different options and neither affects the other.

> [!WARNING]
> A second `$rendermesh` using an existing name is a compile error, not an
> override.

## Options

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

> [!CAUTION]
> A listed name that matches nothing in the file is a compile error, so typos
> cannot pass silently.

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

> [!NOTE]
> This adds to the compiler's own bone collapse rather than replacing it. Bones
> kept alive by attachments, hitboxes, `$definebone` or `$donotcollapse` survive
> as usual.

### $weld

```
$weld [seams]
```

Merges vertices sharing an exact position, within one material and with
identical bone weights. Normals are averaged. Adding `seams` also merges across
differing UVs, fusing texture seams; without it a UV split keeps its own vertex.

> [!WARNING]
> Welding averages normals, so intentional hard edges (mechanical parts, creased
> armor) smooth out. Use it to repair an exporter that split everything, not as a
> routine optimization.

### $decimate

```
$decimate <factor>
```

Reduces the mesh to that fraction of its face count as it loads - `0.5` is
roughly half the triangles. The factor must be above `0` and at most `1.0`
(`1.0` leaves the mesh untouched). The result stays rigged to the same skeleton.

> [!TIP]
> This affects the mesh everywhere it is used. To lower detail only at distance,
> use `decimatemodel` inside `$lod` instead.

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

> [!IMPORTANT]
> A `.vta` file does not name its shapes, so every shape must be named here and
> picked by frame index. A `flex` line without `frame <index>` is an error.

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

## See also

- [`$modelgroup`](modelgroup) - draws these meshes and makes them switchable
- `$datamodeljoints`, `$datamodelflexes` - importing DMX bone markup and the flex rig
- `$wrinklescale` - applied to every `$rendermesh` declared after it
- `$lod` - per-distance detail, including `replacemodel` pointing at a `$rendermesh`
