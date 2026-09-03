# $hboxset

`$hboxset` is a [.pulseqc command](Home) available in **PulseModel**. It declares
a named set of hitboxes - the boxes the game traces bullets and melee against.
`$hitboxset` is accepted as the same command.

The difference from stock QC is placement: every `$hbox` is written **inside** an
`$hboxset { }` block. There is no bare top-level `$hbox` and no implicit
"default" set, so which set a box belongs to is read straight off the script
rather than inferred from the order the commands happen to appear in.

## Syntax

```
$hboxset <name> {
    $hbox <group> <bone> <minx> <miny> <minz> <maxx> <maxy> <maxz>
          [angles <pitch> <yaw> <roll>] [radius <r>] [name <hitboxname>]
    ...
}
```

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
> Declaring any `$hboxset` turns off the automatically generated hitboxes
> completely. The model gets exactly the sets written in the script, in script
> order - so a set that covers only some bones leaves the rest of the model
> untraceable, with no warning.

Without any `$hboxset`, the compiler generates a single `default` set from the
bones' vertex bounds, the same as stock.

## Renaming a set

```
$renamehboxset <existing name> <new name>
```

Renames a set that has already been declared. It exists so a shared hitbox block
pulled in with `$include` can be reused under a different set name without
editing the block itself.

> [!IMPORTANT]
> `$renamehboxset` only sees sets declared **above** it. Naming a set that has
> not been declared yet is an error, not a rename that waits.

## See also

- `$definebone` - keeps a bone alive so a hitbox can still attach to it
- `$transformbone` - moving a bone's bind pose; hitboxes are compensated to stay put
- `$include` - sharing one hitbox block between models
