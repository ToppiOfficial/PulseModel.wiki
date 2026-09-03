# $driveraimat

`$driveraimat` is a [.pulseqc command](Home) available in **PulseModel**. It
makes a bone point at something: the engine rotates the bone at runtime so its
aim vector faces a target, instead of taking that bone's rotation from animation.

Use it for eyes that track a look-at target, a gun barrel that follows a muzzle
attachment, or any bone that should always face a given point.

It is the inline replacement for an `aimconstraint` in a `.vrd` file.
`$proceduralbones "file.vrd"` still loads, but writing the setup in the script is
preferred: it stays with the model and survives a decompile.

## Syntax

```
$driveraimat <bone> <target> <up x> <up y> <up z> <aim x> <aim y> <aim z>
```

| Argument | Meaning |
|---|---|
| `<bone>` | The bone being aimed. |
| `<target>` | What to point at. An **attachment** of that name is used if one exists, otherwise a bone of that name. |
| up vector | Which direction is "up" for the bone, keeping it from rolling around its aim. |
| aim vector | Which direction on the bone does the pointing. |

Both vectors are normalized as they are read, so their length does not matter.
The bone's parent and its base position both come from the skeleton, so neither
is written here.

## Example

```
$driveraimat "l_eye" "eyes_target" 0 0 1  1 0 0
```

The eye bone's local +X axis points at the `eyes_target` attachment, with +Z
holding it upright.

> [!IMPORTANT]
> An attachment always wins over a bone of the same name. If a bone is aiming
> somewhere unexpected, check whether an attachment shares the target's name.

> [!NOTE]
> The aim always pivots from the bone's rest position. A `.vrd` `aimconstraint`
> can carry its own base position; that is the one thing the inline form cannot
> express, so a model converted from a `.vrd` that used a custom base position
> needs `$proceduralbones` instead.

## See also

- [`$driverbone`](driverbone) - a helper bone posed from another bone's rotation
- `$jigglebone` - bones driven by physics rather than aimed
- `$proceduralbones` - the legacy `.vrd` file form
- `$attachment` - defining the target an aim-at bone points to
