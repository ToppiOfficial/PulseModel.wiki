# $collapsematerial

`$collapsematerial` builds every face of one material with another, leaving one
material and one mesh where there were two.

## Syntax

```
$collapsematerial <material> <material to collapse to>
```

Must come before the `$body`, `$model` or `$rendermesh` that loads the material;
after it is a compile error. Names ignore extension and match case-insensitively
by bare name or full path. The target need not already be used.

## Example

```
$collapsematerial "skin_detail" "skin_main"
$collapsematerial "eyelashes" "skin_main"

$body "body" "body.dmx"
```

## Notes

Collapses apply in script order, so `a` -> `b` then `b` -> `c` sends `a` to `c`.
A collapsed material no longer exists, so `$texturegroup` and `$lod` replacements
must name the target.

`$renamematerial` differs: two slots renamed to the same name stay two materials
and two meshes.
