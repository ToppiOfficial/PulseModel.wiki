# $hboxset

`$hboxset` declares
a named set of hitboxes - the boxes the game traces bullets and melee against.
`$hitboxset` is accepted as the same command.

Braces are optional. Hitboxes may be written inside an `$hboxset { }` block or
as top-level `$hbox` commands, like stock QC. Each `$hboxset` declaration creates
and selects a new set; following top-level hitboxes belong to that set until
another `$hboxset` is declared.

## Syntax

```
$hboxset <name> {
    $hbox <group> <bone> <minx> <miny> <minz> <maxx> <maxy> <maxz>
          [angles <pitch> <yaw> <roll>] [radius <r>] [name <hitboxname>]
    ...
}
```

The same syntax without braces is:

```
$hboxset <name>
$hbox <group> <bone> <minx> <miny> <minz> <maxx> <maxy> <maxz>
      [angles <pitch> <yaw> <roll>] [radius <r>] [name <hitboxname>]
```

Braced and unbraced sets can be mixed. Closing a block does not deselect its set:
a subsequent top-level `$hbox` still appends to it. Set selection follows command
order, including commands read through `$include`.

The bounds are in the bone's own space. The trailing clauses are optional and may
be written in any order.

| Clause | Effect |
|---|---|
| `angles <p> <y> <r>` | Rotates the box within the bone's space, for a limb that does not sit axis-aligned. |
| `radius <r>` | Makes the hitbox a capsule of that radius instead of a box. |
| `name <hitboxname>` | A name for the box, for game code that addresses hitboxes individually. |

`<group>` is the hit group the box reports when hit, which is what the game reads
to decide damage. The usual Source values are:

| Value | Group |
|---|---|
| `0` | generic |
| `1` | head |
| `2` | chest |
| `3` | stomach |
| `4` | left arm |
| `5` | right arm |
| `6` | left leg |
| `7` | right leg |

## Example

```
$hboxset "default" {
    $hbox 1 "ValveBiped.Bip01_Head1"   -3 -3 -3   6 4 4
    $hbox 2 "ValveBiped.Bip01_Spine2"  -6 -8 -8  12 8 8
    $hbox 4 "ValveBiped.Bip01_L_UpperArm" -1 -3 -3 11 3 3  angles 0 0 90
    $hbox 6 "ValveBiped.Bip01_L_Thigh" -2 -4 -4  18 4 4  name "l_thigh"
}
```

Several sets can be declared, each with its own name, and the game switches
between them at runtime - the usual reason being a different hitbox layout for a
different stance or model state.

> [!IMPORTANT]
> Declaring any `$hboxset` or authoring any `$hbox` turns off the automatically generated hitboxes
> completely. The model gets exactly the sets written in the script, in script
> order - so a set that covers only some bones leaves the rest of the model
> untraceable, with no warning.

If a top-level `$hbox` appears before any `$hboxset`, the compiler warns once and
creates a set named `default`. Further hitboxes append to it until an explicit
`$hboxset` selects a new set.

When no sets or hitboxes are authored or imported, the compiler generates a
single `default` set from the bones' vertex bounds, the same as stock.

## Renaming a set

```
$renamehboxset <existing name> <new name>
```

Renames a set that has already been declared. It exists so a shared hitbox block
pulled in with `$include` can be reused under a different set name without
editing the block itself.

It also applies to a set imported by `$datamodeljoints`, which arrives under
whatever name the DMX gave it.

The implicit `default` set can be renamed after the first `$hbox` creates it:

```
$hbox 1 "ValveBiped.Bip01_Head1" -3 -3 -3 6 4 4
$renamehboxset "default" "standing"
$hbox 2 "ValveBiped.Bip01_Spine2" -6 -8 -8 12 8 8
```

Both hitboxes belong to `standing`. Renaming changes the name without changing
the selected set. Placing the rename before the first `$hbox` is an error if no
set named `default` exists yet; automatically generated hitboxes are created
later and cannot be renamed by this command.

> [!IMPORTANT]
> `$renamehboxset` only sees sets declared **above** it. Naming a set that has
> not been declared yet is an error, not a rename that waits.
