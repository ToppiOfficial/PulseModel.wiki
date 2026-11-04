# $hboxset

Hitboxes go inside an `$hboxset { }` block or as top-level `$hbox` lines, as in
stock QC. Each `$hboxset` creates and selects a set; top-level `$hbox` lines
append to the selected set until the next `$hboxset`.

## Syntax

```
$hboxset <name> {
    $hbox <group> <bone> <minx> <miny> <minz> <maxx> <maxy> <maxz>
          [angles <pitch> <yaw> <roll>] [radius <r>] [name <hitboxname>]
    ...
}

$hboxset <name>
$hbox <group> <bone> <minx> <miny> <minz> <maxx> <maxy> <maxz> ...
```

Braced and unbraced sets mix. Closing a block does not deselect its set.
Selection follows command order, including through `$include`. Bounds are in
bone space; trailing clauses are order-independent.

| Clause | Effect |
|---|---|
| `angles <p> <y> <r>` | Rotates the box within bone space. |
| `radius <r>` | Makes the hitbox a capsule of that radius. |
| `name <hitboxname>` | Names the box. |

`<group>` `8` is neck (CS:GO).

## Example

```
$hboxset "default" {
    $hbox 1 "ValveBiped.Bip01_Head1"   -3 -3 -3   6 4 4
    $hbox 2 "ValveBiped.Bip01_Spine2"  -6 -8 -8  12 8 8
    $hbox 4 "ValveBiped.Bip01_L_UpperArm" -1 -3 -3 11 3 3  angles 0 0 90
    $hbox 6 "ValveBiped.Bip01_L_Thigh" -2 -4 -4  18 4 4  name "l_thigh"
}
```

> [!IMPORTANT]
> Any authored `$hboxset` or `$hbox` turns off generated hitboxes entirely. Bones
> no set covers are untraceable, with no warning.

A top-level `$hbox` before any `$hboxset` warns once and creates a `default` set.
With nothing authored or imported, a `default` set is generated from vertex
bounds, as in stock.

## $renamehboxset

```
$renamehboxset <existing name> <new name>
```

Renames a declared set, including one imported by `$datamodeljoints` or the
implicit `default`. It does not change which set is selected.

```
$hbox 1 "ValveBiped.Bip01_Head1" -3 -3 -3 6 4 4
$renamehboxset "default" "standing"
$hbox 2 "ValveBiped.Bip01_Spine2" -6 -8 -8 12 8 8
```

Both hitboxes belong to `standing`. Generated hitboxes are created later and
cannot be renamed.

> [!IMPORTANT]
> Only sets declared **above** the rename are visible. Naming one not yet
> declared is an error.
