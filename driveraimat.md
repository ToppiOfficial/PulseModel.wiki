# $driveraimat

`$driveraimat` declares an aim-at procedural bone inline - the replacement for a
`.vrd` `aimconstraint`. `$proceduralbones "file.vrd"` still loads, but the inline
form survives a decompile.

## Syntax

```
$driveraimat <bone> <target> <up x> <up y> <up z> <aim x> <aim y> <aim z>
```

| Argument | Meaning |
|---|---|
| `<bone>` | The bone being aimed. |
| `<target>` | An **attachment** of that name if one exists, otherwise a bone. |
| up vector | The bone's up direction. |
| aim vector | The bone's aim direction. |

Vectors are normalized on read. Parent and base position come from the skeleton.

## Example

```
$driveraimat "l_eye" "eyes_target" 0 0 1  1 0 0
```

> [!IMPORTANT]
> An attachment always wins over a bone of the same name.

The aim pivots from the bone's rest position. A `.vrd` `aimconstraint` with a
custom base position cannot be expressed inline - keep it in `$proceduralbones`.
