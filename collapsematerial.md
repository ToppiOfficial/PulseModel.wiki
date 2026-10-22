# $collapsematerial

`$collapsematerial` merges one material into another. Faces that use the first
material are built with the second instead, so the model ends up with a single
material and a single mesh where it had two.

## Syntax

```
$collapsematerial <material> <material to collapse to>
```

It has to come before the `$body`, `$model` or `$rendermesh` that loads the
material being collapsed. Giving it after that is a compile error.

Material names ignore file extension and match case-insensitively, either by
the bare name or the full path. The target does not need to be used by the
model already.

## Example

```
$collapsematerial "skin_detail" "skin_main"
$collapsematerial "eyelashes" "skin_main"

$body "body" "body.dmx"
```

Every face authored with `skin_detail` or `eyelashes` draws with `skin_main`.
The model has one skin material and one mesh for it.

## Notes

Collapses apply in script order, so `a` -> `b` followed by `b` -> `c` sends `a`
to `c`.

A collapsed material no longer exists in the model, so a `$texturegroup` or
`$lod` replacement has to name the target material instead.

`$renamematerial` is different. It renames a material slot after loading, and two
slots that end up with the same name stay two separate materials and meshes.
