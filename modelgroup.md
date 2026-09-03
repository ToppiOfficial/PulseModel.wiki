# $modelgroup

`$modelgroup` is a [.pulseqc command](Home) available in **PulseModel**. It
declares one body part of the model and the meshes it can draw, replacing stock
QC's `$body`, `$model` and `$bodygroup` with a single command. Every mesh it
names must already exist as a [`$rendermesh`](rendermesh).

A group written inline is a fixed part that is always drawn. A group written as
a block is a switchable bodygroup, selectable in-game with `SetBodygroup` or from
the bodygroup dropdown in SFM and HLMV.

## Syntax

```
$modelgroup <name> <rendermesh> ... [name <display>]

$modelgroup <name> {
    blank
    mesh [<display>] <rendermesh> ... [name <display>]
    ...
}
```

`studio` is accepted in place of `mesh`. Each `mesh` line is one selectable
choice, in the order written; `blank` is a choice that draws nothing. Listing
several render meshes on one line draws them as a single model, so meshes can be
mixed and matched without exporting a combined file per combination.

> [!NOTE]
> `blank` needs the `{ }` form. A single-choice inline part with nothing to draw
> is meaningless and is rejected.

## Example

```
$rendermesh body    "meshes/body.dmx"
$rendermesh head    "meshes/head.dmx"
$rendermesh cap     "meshes/cap.dmx"
$rendermesh helmet  "meshes/helmet.dmx"
$rendermesh visor   "meshes/visor.dmx"

$modelgroup base body head

$modelgroup headwear {
    blank
    mesh cap
    mesh helmet
    mesh helmet visor name "helmet_full"
}
```

This draws the body and head as one permanent model, and adds a `headwear`
bodygroup with four choices: nothing, a cap, a helmet, and the helmet with its
visor drawn as one model.

## Choice names

The name shown in SFM and HLMV for each choice comes from, in order:

1. `name <display>`, written anywhere on the line.
2. A leading word on a `mesh` line that is not a `$rendermesh` name.
3. Otherwise the render-mesh names joined with `_`.

```
mesh helmet_visor helmet      -> "helmet_visor"  (leading word)
mesh helmet visor name "full" -> "full"
mesh helmet visor             -> "helmet_visor"  (joined)
```

Names are lowercased, and any character that is not a letter, digit, `_` or `-`
becomes `_`. An inline group's single choice is named after the group.

> [!IMPORTANT]
> A display name that happens to match a `$rendermesh` name must use
> `name <display>`, otherwise it is read as another mesh to draw.

> [!WARNING]
> A choice name longer than 63 characters is truncated in the compiled model.
> The compiler warns and gives the line; shorten it with `name <display>`.

## Ordering

The order of the `$modelgroup` commands is the body part index that
`SetBodygroup`'s first argument takes, and the order of `mesh` lines inside a
group is the choice index. Reordering the script reorders both.

> [!CAUTION]
> `$meshsortorder` re-sorts body parts to control draw order. When it does, the
> compiler prints the old -> new index mapping - any code calling `SetBodygroup`
> with hardcoded indices has to be updated to match.

## Merging meshes on one line

`mesh a b c` fuses those render meshes into one model, as if they had been
exported together out of a single scene. Bones unify by name, vertices and faces
are concatenated and re-grouped by material, and morph shapes sharing a name fuse
into one so a single flex drives both halves.

> [!WARNING]
> Only merge meshes rigged to the same skeleton. If two parts were exported
> against different bind transforms for the same bone name, the first one wins
> and the other deforms incorrectly.

## Errors

> [!CAUTION]
> These fail the compile rather than being silently accepted:
> - Two `$modelgroup` blocks sharing a name.
> - A mesh name that no `$rendermesh` declared.
> - The same render mesh listed twice on one `mesh` line.
> - A `mesh` line with no render mesh on it.
> - Naming one choice twice.

## See also

- [`$rendermesh`](rendermesh) - declares the meshes this command draws
- `$modelgrouppreset` - a named combination of choices the engine can switch to
- `$meshsortorder` - draw order for translucent surfaces; re-sorts body parts
