# $bindposesequence, $bindposeanimation and copypose

`$bindposeanimation` and `$bindposesequence` make a clip from the **compiled bind
pose**, including [`$setbindpose`](rest-pose) and `$definebone` changes.
`copypose` holds one frame of another clip across a range of this one.

---

## $bindposeanimation

```
$bindposeanimation <name> [options]
```

`$animation` without the file. One frame long unless `numframes` asks for more,
and takes every `$animation` option.

```
$bindposeanimation a_reference
$bindposeanimation a_idle_hold numframes 30
```

---

## $bindposesequence

```
$bindposesequence <name> [options]
```

A `$sequence` whose single animation is the bind pose. Takes every `$sequence`
option. A non-option word in the body is an error, not a filename.

```
$bindposesequence "ragdoll" {
    activity ACT_DIERAGDOLL 1
    fadein 0.2
    fadeout 0.2
}
```

---

## copypose

```
copypose <animation|sequence|bindpose> <source frame> <start> <end>
         [fadein <frames>] [fadeout <frames>] [position|rotation]
```

An `$animation` / `$sequence` option.

| Argument | Meaning |
|---|---|
| source | The clip to take the pose from. `bindpose` is reserved for the model's bind pose. |
| source frame | Frame of that clip. |
| start, end | Frame range of **this** clip the pose is held across. |
| `fadein <frames>` | Ramp the pose in. |
| `fadeout <frames>` | Ramp it out at the end of the range. |
| `position` / `rotation` | Copy only that channel. Neither copies both. |

Trailing clauses are order-independent and must stay on the same line.

```
$animation a_reload "anims/reload.smd" {
    copypose a_idle 0 0 24 fadein 4 fadeout 4
    copypose bindpose 0 30 40 rotation
}
```

> [!IMPORTANT]
> `copypose` fades are in **frames**; the `$sequence` `fadein`/`fadeout` options
> are in seconds.

> [!WARNING]
> The pose is copied as-is. A source imported with different `scale` or
> `ignorescale` settings will not line up.

> [!WARNING]
> Clips process in declaration order, so a source declared **below** this clip is
> copied raw, before its own options run. The compiler warns; move the source
> above. `bindpose` is exempt.

`bindpose` has only frame 0; any other frame is an error. A `$sequence` source
copies its first blend animation.
