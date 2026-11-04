# $driverbone

`$driverbone` declares a quat-interp procedural bone inline - the replacement for
a `.vrd` `quatinterp` helper. `$proceduralbones "file.vrd"` still loads, but the
inline form survives a decompile.

## Syntax

```
$driverbone <helper> <driver> [relative|absolute] [poseanim "<file>"] {
    basepos <x> <y> <z>
    trigger <tolerance> <driver roll> <driver pitch> <driver yaw> <helper roll> <helper pitch> <helper yaw> <x> <y> <z>
    posetrigger <tolerance> <frame>
    ...
}
```

| Argument | Meaning |
|---|---|
| `tolerance` | Trigger influence, in degrees. Must be greater than 0. |
| driver roll / pitch / yaw | Driver rotation the trigger fires at. |
| helper roll / pitch / yaw | Helper rotation at that point. |
| `x y z` | Helper position at that point. |

Rotations are roll, pitch, yaw - not QAngle order. `basepos` is added to every
trigger position, may appear anywhere in the block, and defaults to `0 0 0`. At
least one trigger is required.

## Example

```
$driverbone "l_shoulder_helper" "l_upperarm" relative {
    trigger 45   0  0  0     0  0 15    0 0 0
    trigger 45   0 60  0     0 30  0    0 0 2
}
```

## relative and absolute

| Mode | Trigger poses are read as |
|---|---|
| `absolute` (default) | A full parent-relative pose, as in a `.vrd`. All zeros puts the helper at its parent's origin, so `basepos` carries the bind pose. |
| `relative` | A delta from the bind pose. All zeros leaves the helper at rest. |

> [!IMPORTANT]
> `.vrd` trigger values are absolute. Pasted into a `relative` block they put the
> bone somewhere else, with no error.

## posetrigger

Reads a trigger from a frame of an animation file instead:

```
$driverbone "helper_skirt_l" "l_thigh" absolute poseanim "anims/skirt_poses" {
    posetrigger 30 0
    posetrigger 30 12
    posetrigger 30 24
}
```

`poseanim` is a `.dmx` or `.smd` (extension optional). Frames count from 0, and
both driver and helper poses are read from the frame; the file must pose both on
every named frame. With several clips, the named clip is used; a file holding
only `BindPose` uses that frame.

> [!IMPORTANT]
> A `posetrigger` is always absolute regardless of block mode. A block can mix
> hand-written `relative` triggers with sampled ones.

> [!WARNING]
> A bone holds at most 32 triggers. Extras are **dropped with a warning**.
