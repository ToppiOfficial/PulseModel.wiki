# $lod / $shadowlod

`$lod` declares one level of detail: the geometry, bones and materials the model
switches to at a given distance. `$shadowlod` declares the special low-detail
mesh the engine uses when the model is only casting a shadow.

The full-detail model itself is LOD 0 and is never written as a block. Each
`$lod` block adds the next level in script order, so the first block is LOD 1.
Including the implicit root LOD, a model may have at most **8** levels.

## Syntax

```
$lod <switchvalue> {
    <options>
}

$shadowlod {
    <options>
}
```

`<switchvalue>` is the distance at which this LOD takes over. Write the blocks
in increasing order - they are not sorted for you. Negative switch values are
rejected; they are reserved for the shadow LOD, which is fixed at `-1`.

`$shadowlod` must be the last LOD block and there can be only one.

## Example

```
$lod 15 {
    decimateallmodel 0.6
    replacematerial "eyeball_r" "eyeball_lowdetail"
}

$lod 40 {
    decimateallmodel 0.25
    removemeshword "detail"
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

This LOD draws different geometry for `<model>`. The replacement may be a
declared [`$rendermesh`](rendermesh) name or a source file, loaded the same way
`$rendermesh` loads one.

`<model>` names an existing render mesh - either a `$rendermesh` alias or the
base filename of a loaded source (path and extension are ignored, and the match
is case-insensitive). An unknown name is an error. Only a render mesh can be
named; animation and collision sources cannot stand in as LOD geometry.

`replacemodel blank ...` is accepted and does nothing.

### removemodel

```
removemodel <model>
```

This LOD stops drawing `<model>` entirely. `<model>` is resolved the same way as
in `replacemodel`.

### decimatemodel

```
decimatemodel <model> <factor>
```

Auto-generates this LOD's geometry for `<model>` by simplifying the full-detail
mesh. `<factor>` is the share of triangles kept, from just above `0` to `1.0`
(`0.5` keeps about half). Values outside that range are an error.

The factor always applies to the **original** mesh, not the previous LOD, so
`0.5` then `0.25` gives half and a quarter of the full-detail triangle count.

Skinning is preserved: the vertex pool is copied and only the face lists shrink,
so the generated LOD needs no reweighting. On a `staticprop` model the mesh
border is pinned, since there is no skeleton to hold a seam together.

### decimateallmodel

```
decimateallmodel <factor>
```

The same simplification applied to every model in this LOD that does not already
have a `replacemodel` or `decimatemodel` entry.

Priority per model is `replacemodel`, then `decimatemodel`, then
`decimateallmodel`. A model matched by none of the three keeps its full-detail
geometry at this LOD.

### removemesh

```
removemesh <material>
```

Removes every mesh using `<material>` from this LOD. Matching is on the material
base name - path and extension are ignored - and is case-insensitive.

### removemeshword

```
removemeshword <word>
```

Removes every mesh whose material base name contains `<word>` anywhere.
Case-insensitive substring match.

Geometry that a `removemesh` / `removemeshword` will drop is skipped by the
decimator, so nothing is spent simplifying meshes this LOD is about to discard.

### replacematerial

```
replacematerial <material> <replacement>
```

This LOD draws `<material>` with `<replacement>` instead - typically a cheaper
shader for distant geometry. The replacement is referenced by name and does not
join the model's material table, so it does not count against
[`$modelbudget`](modelbudget) material limits.

## Bone options

### replacebone

```
replacebone <bone> <replacement>
```

Vertices weighted to `<bone>` are reweighted onto `<replacement>` at this LOD,
which lets the LOD run on a smaller bone set. Chains are collapsed: `a -> b` and
`b -> c` becomes `a -> c` and `b -> c`.

### bonetreecollapse

```
bonetreecollapse <bone>
```

Folds `<bone>`'s entire subtree into `<bone>`. The named bone itself is kept;
every descendant is replaced by it. This is the usual way to drop fingers, face
bones or cloth chains on far LODs without listing each bone.

If the named bone did not survive bone culling, the option is silently ignored.

## Other options

### nomorphs / nofacial

```
nomorphs
```

Disables facial animation for this LOD, so flexed geometry is not carried in the
LOD's strip data. `nofacial` is the same option. `$shadowlod` has this on by
default.

### use_shadowlod_materials

```
use_shadowlod_materials
```

Tells the engine to render shadows with the shadow LOD's own materials rather
than substituting a depth-only material. Only meaningful inside `$shadowlod`;
on a plain `$lod` it is accepted and ignored.

## Notes

- LOD geometry goes through the same bone pipeline as the rest of the model, so
  a `replacemodel` mesh or a decimated source is remapped along with everything
  else.
- `$lod` cannot bring back data culled earlier. A bone removed by
  [`$bonecullmethod`](cull-methods) or by a `$rendermesh`
  [`$skinnedbonecull`](rendermesh#skinnedbonecull) is already gone before LODs
  are applied.
- Both `.vtx` layouts carry the LOD data; see `$vtxformat` in
  [Model setup](model-setup) for which one your game needs.
