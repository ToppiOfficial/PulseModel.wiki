# $driverbone

`$driverbone` is a [.pulseqc command](Home) available in **PulseModel**. It sets
up a **procedural bone**: a helper bone the engine poses by itself at runtime,
interpolated between poses you author, driven by the rotation of another bone.

This is what makes a shoulder helper bulge as the arm lifts, or a skirt bone
swing as the thigh rotates - motion that follows the skeleton without being
animated in any sequence.

It is the inline replacement for a `quatinterp` helper in a `.vrd` file.
`$proceduralbones "file.vrd"` still loads, but writing the setup in the script is
preferred: it stays with the model and survives a decompile.

## Syntax

```
$driverbone <helper> <driver> [relative|absolute] [poseanim "<file>"] {
    basepos <x> <y> <z>
    trigger <tolerance> <driver roll> <driver pitch> <driver yaw> <helper roll> <helper pitch> <helper yaw> <x> <y> <z>
    posetrigger <tolerance> <frame>
    ...
}
```

`<helper>` is the bone being driven, `<driver>` is the bone that drives it.

Each `trigger` is one authored pose - "when the driver reaches this rotation, put
the helper here". The engine blends between the triggers as the driver moves, so
two or three well-placed poses cover the full range of a joint.

| Argument | Meaning |
|---|---|
| `tolerance` | How wide this trigger's influence is, in degrees. Must be greater than 0. |
| driver roll / pitch / yaw | The driver rotation this trigger fires at, in degrees. |
| helper roll / pitch / yaw | The rotation the helper takes at that point, in degrees. |
| `x y z` | The position the helper takes at that point. |

Rotations are written roll, pitch, yaw - in that order - not the pitch-yaw-roll
of a QAngle.

`basepos <x> <y> <z>` is an offset added to every trigger position in the block,
so a whole set of poses can be shifted without editing each line. It may appear
anywhere in the block and defaults to `0 0 0`. At least one trigger is required.

## Example

```
$driverbone "l_shoulder_helper" "l_upperarm" relative {
    trigger 45   0  0  0     0  0 15    0 0 0
    trigger 45   0 60  0     0 30  0    0 0 2
}
```

The helper stays at rest while the arm is down, then rotates and lifts as the
upper arm pitches up to 60 degrees.

## relative and absolute

This decides what the numbers on a `trigger` line mean.

| Mode | Trigger poses are read as |
|---|---|
| `absolute` (default) | A complete parent-relative pose. An all-zero trigger puts the helper at its parent's origin, so `basepos` has to carry the bind pose. This is the convention a `.vrd` uses. |
| `relative` | A delta from the bone's bind pose. An all-zero trigger leaves the helper at rest, and `basepos` is a plain shared offset. |

`relative` is usually easier to author by hand, since you describe how far the
bone moves instead of rebuilding its whole pose.

> [!IMPORTANT]
> Trigger values copied out of a `.vrd` are absolute. Pasting them into a
> `relative` block puts the bone somewhere else entirely, with no error.

## Sampling poses from an animation

Instead of typing rotations, `posetrigger` reads them from a frame of an
animation file:

```
$driverbone "helper_skirt_l" "l_thigh" absolute poseanim "anims/skirt_poses" {
    posetrigger 30 0
    posetrigger 30 12
    posetrigger 30 24
}
```

`poseanim` names the file (`.dmx` or `.smd`, extension optional). Each
`posetrigger` gives a tolerance and a frame number counting from 0, and both the
driver's and the helper's pose are read from that frame. The workflow is to pose
the rig in your modelling tool, export the poses as an animation, and point at
the frames.

The file has to contain both the driver and the helper bone, and every frame you
name must pose them.

> [!IMPORTANT]
> A sampled frame is a complete parent-relative pose, so a `posetrigger` is
> always absolute regardless of the block mode. One block can mix hand-written
> `relative` triggers with sampled ones - only the hand-written ones follow the
> mode.

> [!NOTE]
> When the pose file holds several clips, the named clip is used. A file with
> nothing but a `BindPose` clip falls back to that single frame.

## Limits

> [!WARNING]
> A bone holds at most 32 triggers. Past that the extra ones are **dropped with a
> warning** rather than refused, so a long hand-written list can silently lose
> its tail.

## See also

- [`$driveraimat`](driveraimat) - a bone that points at a target instead
- `$jigglebone` - bones driven by physics rather than by another bone
- `$proceduralbones` - the legacy `.vrd` file form
- `$definebone` - keeps a helper bone alive when nothing is weighted to it
