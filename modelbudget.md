# $modelbudget

`$modelbudget` is a .pulseqc command available in **PulseModel**. It sets the
compile ceilings for one model: how many bones and how many materials it may end
up with. Exceeding either is a compile error naming the count.

Its real use is raising the bone ceiling. The default is 255, which is what most
Source branches expect; a model that genuinely needs more has to say so.

## Syntax

```
$modelbudget {
    bones <n>
    materials <n>
}

$modelbudget bones <n>
```

Braces are optional when setting a single field.

| Field | Default | Maximum |
|---|---|---|
| `bones` | 255 | 1024 |
| `materials` | 32767 | 32767 |

A value outside `1` to the maximum is rejected at parse time.

```
$modelbudget bones 320
```

## What is counted

> [!IMPORTANT]
> The bone budget is checked against the **final** bone count, after every
> collapse and merge pass has run - not against the bones the sources came in
> with. A model whose sources carry 400 bones but collapses to 180 passes a
> budget of 255.

Materials are counted the same way, from the model's finished material table.
Materials reachable only through `$texturegroup` are part of that table, so skins
count toward the budget.

> [!WARNING]
> Raising `bones` past 255 does not make the engine accept the model. The
> ceiling here is the compiler's; whether the model loads depends on the game
> branch it is built for. Raise it only when the target is known to handle it.
