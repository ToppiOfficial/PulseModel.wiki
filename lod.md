# $lod / $shadowlod

`$lod` declares one level of detail; `$shadowlod` declares the shadow-only LOD.

LOD 0 is the model itself and is never written as a block. Each `$lod` adds the
next level in script order. A model has at most **8** levels, LOD 0 included.

## Syntax

```
$lod <switchvalue> {
    <options>
}

$shadowlod {
    <options>
}
```

Write blocks in increasing switch value - they are not sorted. Negative values
are rejected; the shadow LOD is fixed at `-1`. `$shadowlod` must be the last LOD
block and there can be only one.

## Example

```
$lod 15 {
    decimateallmodel 0.6
    replacematerial "eyeball_r" "eyeball_lowdetail"
}

$lod 40 {
    decimateallmodel 0.25
    use_skeletalaware_decimation
    removemeshsubstring "detail"
    replacematerialsubstring "cloth2" "cloth2_general"
    collapsejigglebones
    collapseproceduralbones
    nomorphs
}

$shadowlod {
    replacemodel body body_shadow
    use_shadowlod_materials
}
```

## Geometry options

### replacemodel

```
replacemodel <model> <rendermesh-or-file>
```

Draws different geometry for `<model>` at this LOD. The replacement is a
[`$rendermesh`](rendermesh) name or a source file.

`<model>` is a `$rendermesh` alias or the base filename of a loaded source (path
and extension ignored, case-insensitive). An unknown name is an error, and only
render meshes can be named. `replacemodel blank ...` is accepted and does
nothing.

### removemodel

```
removemodel <model>
```

Stops drawing `<model>` at this LOD. Resolved as in `replacemodel`.

### decimatemodel

```
decimatemodel <model> <factor>
```

Generates this LOD's geometry for `<model>` by simplifying the full-detail mesh.
`<factor>` is the share of triangles kept, above `0` and at most `1.0`.

The factor always applies to the **original** mesh, so `0.5` then `0.25` gives
half and a quarter of the full-detail count. Skinning is preserved - only the
face lists shrink. On a static prop the mesh border is pinned.

### decimateallmodel

```
decimateallmodel <factor>
```

The same, for every model in this LOD without a `replacemodel` or
`decimatemodel` entry. Priority per model is `replacemodel`, `decimatemodel`,
then `decimateallmodel`; a model matched by none keeps its full-detail geometry.

### removesmallmeshes

```
removesmallmeshes <size> [<model> ...]
```

Drops geometry islands (connected by shared vertex position) whose bounding box
is smaller than `<size>` on every axis. `<size>` must be positive. With no names
it applies to every model in the LOD.

```
$lod 40 {
    decimateallmodel 0.25
    removesmallmeshes 2.0 body
}
```

Runs before decimation. A model with no replace/decimate entry still gets a
trimmed copy of its full-detail geometry.

### removemesh

```
removemesh <material>
```

Removes every mesh using `<material>`, matched on base name, case-insensitive.

### removemeshsubstring

```
removemeshsubstring <substring>
```

Removes every mesh whose material base name contains `<substring>`,
case-insensitive. Geometry dropped by either remove option is skipped by the
decimator.

### replacematerial

```
replacematerial <material> <replacement>
```

Draws `<material>` with `<replacement>` at this LOD. The replacement does not
join the model's material table, so it does not count against
[`$modelbudget`](modelbudget).

Names match by exact, case-insensitive DMX basename; full stored paths are also
accepted and take precedence. A registered replacement keeps its resolved full
path; an unregistered one is written as supplied.

### replacematerialsubstring

```
replacematerialsubstring <substring> <replacement>
```

Replaces every material whose base name contains `<substring>` (case-insensitive,
paths ignored). The substring must not be empty. The destination must be an existing
render or skin material, matched by full path or basename; a missing destination
is a compile error.

`replacematerialsubstring "cloth2" "cloth2_general"` replaces `cloth2_metal1` and
`cloth2_fabric`, skipping the destination itself. Explicit `replacematerial`
entries take precedence, then the first matching substring rule. Rules do not chain.
Only the material changes; UVs and mesh batches stay as they are.

## Bone options

### replacebone

```
replacebone <bone> <replacement>
```

Reweights `<bone>`'s vertices onto `<replacement>` at this LOD. Chains collapse:
`a -> b` and `b -> c` become `a -> c` and `b -> c`.

### bonetreecollapse

```
bonetreecollapse <bone>
```

Folds every descendant of `<bone>` into it; the named bone is kept. Silently
ignored if the bone did not survive culling.

### collapsejigglebones

```
collapsejigglebones
```

Reweights jigglebone vertices onto their parents for this LOD, resolving nested
chains to the surviving ancestor. Root bones are unchanged. `replacebone` and
`bonetreecollapse` mappings take precedence.

### collapseproceduralbones

```
collapseproceduralbones
```

The same for quat-interp and aim-at output/helper bones. Jigglebones, driver
bones and aim targets are not selected.

Both collapse options change LOD weights and bone-use flags only, not the
model-wide procedural definitions; other uses may still keep a bone.

## Other options

### lodcmdlist

```
lodcmdlist <name>
```

Inserts a [`$lodcmdlist`](lodcmdlist) inline at this point.

### nomorphs / nofacial

```
nomorphs
```

Leaves flexed geometry out of this LOD's strip data. `nofacial` is the same
option. On by default in `$shadowlod`.

### use_skeletalaware_decimation

```
use_skeletalaware_decimation
```

Makes this LOD's `decimatemodel` and `decimateallmodel` weigh the rig, as
[`$use_skeletalaware_decimation`](rendermesh#use_skeletalaware_decimation) does
on `$rendermesh`.

### use_shadowlod_materials

```
use_shadowlod_materials
```

Renders shadows with the shadow LOD's own materials instead of a depth-only
override - needed for transparency-dependent shadows. Only meaningful in
`$shadowlod`; ignored on a `$lod`. Material replacement alone does not reduce
mesh batch counts.

## Notes

- Options apply to both `$lod` and `$shadowlod` unless noted, and only to their
  own block.
- LOD geometry goes through the same bone remap as the rest of the model.
- `$lod` cannot restore bones already removed by
  [`$bonecullmethod`](cull-methods) or
  [`$skinnedbonecull`](rendermesh#skinnedbonecull).
