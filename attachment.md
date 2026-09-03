# $attachment

`$attachment` is a .pulseqc command available in **PulseModel**. It declares a
named point on the model that the game hangs things off - muzzle flashes, held
weapons, particle effects, an aim-at target.

The stock studiomdl form still works unchanged. PulseModel adds a keyword form
with extra options, and folds `$attachmentbyverts` into it as a set of selector
clauses.

## Syntax

```
$attachment <name> <bone> [<x> <y> <z>] [absolute] [rigid] [rotate <p> <y> <r>]

$attachment <name> [bone <bone>] [origin <x> <y> <z>] [angles <p> <y> <r>]
                   [rigid] [absolute] [world_align]
                   [flexgroup <name>]... [flexmorph <name>]... [material <name>]...
```

Both forms are accepted, and can be mixed - the parser tells them apart by
looking at the token after the name: a clause keyword starts the keyword form,
anything else is read as the parent bone.

Everything after the name is optional and order-independent. An omitted origin or
angles is `0 0 0`. `position` and `rotate` are accepted as aliases of `origin`
and `angles`.

| Clause | Effect |
|---|---|
| `bone <bone>` | The parent bone. |
| `origin <x> <y> <z>` | Offset from the parent bone. |
| `angles <p> <y> <r>` | Orientation, in degrees. |
| `rigid` | Bind to the nearest ancestor bone that carries vertices (or is a `$definebone`) instead of pinning the named bone, so the named bone can still be collapsed. |
| `absolute` | The transform is model space rather than bone space. |
| `world_align` | Keep the attachment axis-aligned to the world regardless of how the bone is oriented. |
| `flexgroup <name>` | Selector - see below. Repeatable. |
| `flexmorph <name>` | Selector - see below. Repeatable. |
| `material <name>` | Selector - see below. Repeatable. |

With no `bone` clause and no selector, the attachment is model space and is
anchored to the root bone.

```
$attachment "muzzle" "ValveBiped.Bip01_R_Hand" origin 12 0 0 angles 0 0 0 rigid
$attachment "eyes" bone "ValveBiped.Bip01_Head1" origin 0 3.5 0.5 world_align
```

> [!NOTE]
> A bone whose name collides with a clause keyword (`bone`, `origin`, `rigid`,
> `material`…) must be quoted, or it is read as the start of the keyword form.

## Vertex selectors

`flexgroup`, `flexmorph` and `material` replace stock's separate
`$attachmentbyverts`. Each one selects a set of vertices; the attachment is
placed at the **average position** of everything selected.

| Clause | Selects |
|---|---|
| `flexmorph <name>` | The vertices a morph moves. Matches the delta state's own name, or the flex control it drives. |
| `flexgroup <name>` | The vertices moved by any morph driven by a controller in that group. |
| `material <name>` | Every vertex drawn with that material. Path and extension are ignored in the match. |

All three repeat and combine - the selected sets are unioned before averaging.

```
$attachment "mouth" flexmorph "jaw_drop" flexmorph "lip_part"
$attachment "chest_cam" material "body" origin 0 0 6
```

> [!IMPORTANT]
> With a selector present, `origin` is an **offset from the averaged position**,
> not a position in its own right.

> [!IMPORTANT]
> A selector-driven attachment with no `bone` clause takes the bone those
> vertices are most heavily weighted to, rather than defaulting to model space
> the way a bare bone-less attachment does.

A selector that matches nothing is a compile error - an unknown morph, a
flexgroup no controller belongs to, or a material no mesh uses.

## $declareattachment

```
$declareattachment <name>
```

Reserves an ordering slot so the attachment's final index is fixed at that point
in the script, the same idea as `$declaresequence`. A later `$attachment` of the
same name, or an attachment imported from a DMX by `$datamodeljoints`, fills the
slot in place instead of appending.

Attachments otherwise land in the order they are defined, with DMX-imported ones
after every scripted one - so this is the only way to place an imported
attachment between two scripted ones, and the way to keep an index stable when a
game or mod addresses attachments by number.

```
$declareattachment "muzzle"
$declareattachment "eyes"
$declareattachment "shell_eject"

$attachment "eyes" bone "ValveBiped.Bip01_Head1" origin 0 3.5 0.5
$attachment "muzzle" "weapon_bone" 12 0 0
```

`muzzle` is index 0, `eyes` is 1 and `shell_eject` is 2, whatever order their
definitions appear in - and `shell_eject` may come from the DMX.

> [!WARNING]
> A slot nothing ever fills is dropped with a warning, and everything after it
> shifts down an index. If indices matter, treat that warning as an error.
