# $setbindpose and $setflex

`$setbindpose` bakes a pose-file frame into the rest mesh and skeleton. `$setflex`
bakes a fixed amount of a morph into the rest mesh. Combined, baked morphs
follow the bones into the new pose.

---

## $setbindpose

```
$setbindpose <file> <frame> [meshonly]
```

The file is read as an animation source - bones and animation only - and its
extension may be omitted. Once per script. Frames are zero-based; an
out-of-range frame is clamped with a warning. A file with no animation is a
compile error.

```
$setbindpose "anims/aim_pose.smd" 0
```

Bones match by name and take the sampled world-space transforms. A bone missing
from the file follows its moved parent, keeping its local offset and rotation,
down through its branch with its weighted vertices. Unmatched roots keep their
source pose.

Animation frames are not rewritten. [`$bindposeanimation` and
`$bindposesequence`](bindpose-and-copypose) use the resulting bind pose. It does
not set the static prop flag or collapse the skeleton - use
[`$modelarchetype`](model-setup) for that.

`meshonly` poses only the mesh: the rest skeleton is unchanged, bones absent from
the file keep their source pose, and animations act on geometry already baked
away from the skeleton.

---

## $setflex

```
$setflex <morph> <strength>
```

Bakes a morph into the rest mesh at a fixed strength. Repeatable; bakes
accumulate. Strength is `0` to `1`, clamped with a warning.

```
$setflex "browRaise" 0.35
$setflex "jawOpen" 1
```

> [!WARNING]
> A morph no source carries is only a warning - the shape is silently not
> applied.

With `$setbindpose`, the morph is applied **after** posing, with its deltas
rotated by the posed bones.
