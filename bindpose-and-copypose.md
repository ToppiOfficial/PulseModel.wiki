# $bindposesequence, $bindposeanimation and copypose

These are .pulseqc additions available in **PulseModel** for building animation
out of poses the model already has, instead of out of a file on disk.

`$bindposeanimation` and `$bindposesequence` make a clip out of the model's
**bind pose** - the skeleton exactly as the mesh was rigged. `copypose` is an
option on `$animation` and `$sequence` that holds one frame of another clip
across a range of frames in this one.

- [`$bindposeanimation`](#bindposeanimation) - a clip that is just the bind pose
- [`$bindposesequence`](#bindposesequence) - the same, as a playable sequence
- [`copypose`](#copypose) - hold a frame from elsewhere over part of a clip

---

## $bindposeanimation

```
$bindposeanimation <name> [options]
```

The same command as `$animation`, minus the file. The clip is the model's bind
pose: the skeleton as loaded, including anything `$definebone` added.

It is one frame long unless `numframes` asks for more, and takes every option
`$animation` takes, so the pose can be adjusted, rotated or scaled like any other
clip.

```
$bindposeanimation a_reference
$bindposeanimation a_idle_hold numframes 30
```

This is the clean way to get a reference or T-pose clip without shipping a
one-frame `.smd` beside the model, and it is what other clips point at when they
need "the rig at rest".

---

## $bindposesequence

```
$bindposesequence <name> [options]
```

A `$sequence` whose single animation is the bind pose. It takes the same options
as `$sequence` - activity, events, fade times, and the animation options that
would normally land on the first blend.

```
$bindposesequence "ragdoll" {
    activity ACT_DIERAGDOLL 1
    fadein 0.2
    fadeout 0.2
}
```

Because it needs no animation source, it is the usual way to give a model the
one-frame reference sequence engines expect a model to have.

> [!NOTE]
> A non-option word in the body is an error rather than a filename. There is no
> animation to name - the bind pose is the animation.

---

## copypose

```
copypose <animation|sequence|bindpose> <source frame> <start> <end>
         [fadein <frames>] [fadeout <frames>] [position|rotation]
```

An option inside `$animation` or `$sequence`. It takes one frame from another
clip and holds it across frames `<start>` to `<end>` of this one.

Use it to pin part of an animation to a known pose - freezing a weapon hand to
its idle placement over a reload, or settling the end of a clip onto the pose the
next one starts from.

| Argument | Meaning |
|---|---|
| source | The animation or sequence to take the pose from. `bindpose` is a reserved name meaning the model's own bind pose. |
| source frame | Which frame of that clip to take. |
| start, end | The frame range of **this** clip the pose is held across. |
| `fadein <frames>` | Ramp the pose in over this many frames instead of snapping to it. |
| `fadeout <frames>` | Ramp it back out over this many frames at the end of the range. |
| `position` / `rotation` | Copy only that channel. Naming neither copies both. |

The trailing clauses may be written in any order.

```
$animation a_reload "anims/reload.smd" {
    copypose a_idle 0 0 24 fadein 4 fadeout 4
    copypose bindpose 0 30 40 rotation
}
```

> [!IMPORTANT]
> The clauses must be on the same line as the `copypose` itself. `fadein` and
> `fadeout` are also `$sequence` options, so a `copypose` on one line followed by
> a `fadeout 0.2` on the next would otherwise swallow that line as a fade width
> in frames.

> [!WARNING]
> The pose is copied exactly as it stands. If the source clip and this one were
> imported with different `scale` or `ignorescale` settings, that mismatch is
> copied straight through and the copied bones will not line up.

> [!WARNING]
> Clips are processed in the order they are declared, so a `copypose` source
> declared **below** this clip is copied before its own options have run - you
> get the raw imported clip, not the finished one. The compiler warns when this
> happens; move the source above to copy the finished pose. A `bindpose` source
> is exempt.

> [!NOTE]
> `bindpose` has only frame 0. Asking for any other frame of it is an error
> rather than a silent clamp.

Naming a `$sequence` copies its first blend animation.

Fade lengths are counted in **frames**, not seconds, unlike the `fadein` and
`fadeout` a `$sequence` takes.
