# $modelbudget

`$modelbudget` sets the compile ceilings for bones and materials. Exceeding
either is a compile error naming the count.

## Syntax

```
$modelbudget {
    bones <n>
    materials <n>
}

$modelbudget bones <n>
```

Braces are optional for a single field.

| Field | Default | Maximum |
|---|---|---|
| `bones` | 255 | 1024 |
| `materials` | 32767 | 32767 |

Values outside `1` to the maximum are rejected.

## What is counted

> [!IMPORTANT]
> The bone budget checks the **final** bone count, after every collapse and
> merge. Sources with 400 bones that collapse to 180 pass a budget of 255.

Materials are counted from the finished material table, which includes
`$texturegroup` skins.

> [!WARNING]
> Raising `bones` past 255 only lifts the compiler's ceiling; whether the model
> loads depends on the game branch.
