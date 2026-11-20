# $driverbone

`$driverbone` declares a quat-interp procedural bone inline - the replacement for
a `.vrd` `quatinterp` helper. `$proceduralbones "file.vrd"` still loads, but the
inline form survives a decompile.

## Syntax

```
$driverbone <helper> <driver> [local|absolute] [poseanim "<file>"] {
    basepos <x> <y> <z>
    influence_input <strength>
    influence_output <strength>
    trigger <tolerance> <driver roll> <driver pitch> <driver yaw> <helper roll> <helper pitch> <helper yaw> <x> <y> <z>
    posetrigger <tolerance> <frame>
    ...
}
```

| Argument | Meaning |
|---|---|
| `tolerance` | Trigger influence, in degrees. Must be greater than 0. |
| driver roll / pitch / yaw | Driver rotation the trigger fires at, in the driver's local axes. |
| helper roll / pitch / yaw | Helper rotation at that point. |
| `x y z` | Helper position at that point. |

Rotations are roll, pitch, yaw - not QAngle order. `basepos` is added to every
trigger position, may appear anywhere in the block, and defaults to `0 0 0`. At
least one trigger is required.

## Example

```
$driverbone "l_shoulder_helper" "l_upperarm" local {
    trigger 45   0  0  0     0  0 15    0 0 0
    trigger 45   0 60  0     0 30  0    0 0 2
}
```

## local and absolute

| Mode | Trigger poses are read as |
|---|---|
| `absolute` (default) | Full parent-relative values for the driver rotation and the helper pose, as in a `.vrd`. The driver rotation is the driver's own local rotation, so the rest trigger needs the driver's bind rotation. All zeros puts the helper at its parent's origin, so `basepos` carries the bind pose. |
| `local` | Deltas from the bind poses, for both the driver rotation and the helper pose. All zeros is the rest trigger. |

> [!IMPORTANT]
> `.vrd` trigger values are absolute. Pasted into a `local` block they put the
> bone somewhere else, with no error.

## influence_input and influence_output

Both default to `1.0` and may appear anywhere in the block. They apply to every
trigger, `posetrigger` and `absolute` ones included.

| Option | Scales | Range |
|---|---|---|
| `influence_input` | The driver's rotation from its bind pose before the triggers are tested. At `0.8` a 90° driver turn counts as 72°. | `> 0` |
| `influence_output` | The helper pose from its bind pose - rotation and position. At `0.5` a 90° helper trigger becomes 45°. | `>= 0` |

They combine: `influence_input 0.6` with `influence_output 0.8` makes 0.6 of the
driver's motion produce 0.8 of the helper's. Both are baked into the trigger data
at compile time, so the `.mdl` carries ordinary triggers. `influence_input` moves
each trigger to `1 / strength` times its driver rotation and scales its tolerance
by the same factor; `influence_output` scales the helper rotation and offset
around the helper's bind pose, `basepos` included.

> [!NOTE]
> Scaling is around the bind pose, so in an `absolute` block a rest trigger that
> differs from the helper's bind pose is moved too. A `local` rest trigger of all
> zeros is never moved.

> [!NOTE]
> Exact for a driver that turns on one axis; approximate for multi-axis drivers.
> A strength that would push a trigger past 180° is a compile error - the engine
> cannot tell that apart from the opposite turn.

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
> hand-written `local` triggers with sampled ones.

> [!WARNING]
> A bone holds at most 32 triggers. Extras are **dropped with a warning**.
