# $attachment

The stock form still works. PulseModel adds a keyword form with extra options,
and folds `$attachmentbyverts` into it as selector clauses.

## Syntax

```
$attachment <name> <bone> [<x> <y> <z>] [absolute] [rigid] [rotate <p> <y> <r>]

$attachment <name> [inherit <name>] [bone <bone>] [origin <x> <y> <z>] [angles <p> <y> <r>]
                   [rigid] [absolute] [world_align]
                   [flexgroup <name>]... [flexmorph <name>]... [material <name>]...
```

The two forms mix: the bone may follow the name directly or be given with
`bone`. Clauses are optional and order-independent; omitted origin and angles are
`0 0 0`. `position` and `rotate` alias `origin` and `angles`.

| Clause | Effect |
|---|---|
| `inherit <name>` | Copy every setting from an earlier `$attachment`. Write it first; later clauses override. |
| `bone <bone>` | The parent bone. |
| `origin <x> <y> <z>` | Offset from the parent bone. |
| `angles <p> <y> <r>` | Orientation, in degrees. |
| `rigid` | Bind to the nearest ancestor that carries vertices (or is a `$definebone`), so the named bone can still collapse. |
| `absolute` | The transform is model space. |
| `world_align` | Stay axis-aligned to the world regardless of the bone. |
| `flexgroup <name>` | Selector. Repeatable. |
| `flexmorph <name>` | Selector. Repeatable. |
| `material <name>` | Selector. Repeatable. |

With no `bone` and no selector, the attachment is model space on the root bone.

```
$attachment "muzzle" "ValveBiped.Bip01_R_Hand" origin 12 0 0 rigid
$attachment "eyes" bone "ValveBiped.Bip01_Head1" origin 0 3.5 0.5 world_align
$attachment "eye_R" bone "ValveBiped.Bip01_Head1" origin 1.5 3 0.5 angles 0 90 0 rigid
$attachment "eye_L" inherit "eye_R" origin -1.5 3 0.5
```

A bone whose name is a clause keyword (`bone`, `origin`, `rigid`, `material`...)
must be quoted.

> [!NOTE]
> `inherit` only sees script `$attachment`s defined earlier. A DMX-imported
> attachment or an unfilled `$declareattachment` slot cannot be inherited.

## Vertex selectors

The attachment is placed at the **average position** of the selected vertices.
All three repeat and combine as a union.

| Clause | Selects |
|---|---|
| `flexmorph <name>` | Vertices a morph moves, by delta name or the controller it drives. |
| `flexgroup <name>` | Vertices moved by any morph whose controller is in that group. |
| `material <name>` | Every vertex drawn with that material. Path and extension ignored. |

```
$attachment "mouth" flexmorph "jaw_drop" flexmorph "lip_part"
$attachment "chest_cam" material "body" origin 0 0 6
```

> [!IMPORTANT]
> With a selector, `origin` is an **offset from the average**, and with no `bone`
> the attachment takes the bone those vertices are most heavily weighted to.

A selector that matches nothing is a compile error.

## $declareattachment

```
$declareattachment <name>
```

Fixes an attachment's index at this point, like `$declaresequence`. A later
`$attachment` of the same name, or one imported by `$datamodeljoints`, fills the
slot instead of appending. Otherwise attachments land in definition order with
DMX imports after every scripted one.

```
$declareattachment "muzzle"
$declareattachment "eyes"
$declareattachment "shell_eject"

$attachment "eyes" bone "ValveBiped.Bip01_Head1" origin 0 3.5 0.5
$attachment "muzzle" "weapon_bone" 12 0 0
```

`muzzle` is 0, `eyes` 1 and `shell_eject` 2, whatever order they are defined in -
`shell_eject` may come from the DMX.

> [!WARNING]
> An unfilled slot is dropped with a warning and later indices shift down.
