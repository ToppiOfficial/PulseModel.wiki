# $setbindpose and $setflex

`$setbindpose` bakes a frame from a pose file into the rest mesh and skeleton.
`$setflex` applies a fixed amount of a morph to the rest mesh. Both can be used
on the same model; baked morphs follow the bones into the chosen pose.

---

## $setbindpose

```
$setbindpose <file> <frame> [meshonly]
```

Re-skins every vertex to one frame of a pose file and updates the rest skeleton
to match. The file is read as an animation source: it contributes bones and
animation only, never geometry or materials, and its extension may be left off.

```
$setbindpose "anims/aim_pose.smd" 0
```

May be written once per script. Frames are zero-based. A frame outside the clip
is clamped with a warning. A file with no animation is a compile error.

### Skeleton and animation

Bones are matched by name and receive the sampled world-space transforms.
A bone missing from the pose file follows its moved parent while retaining its
local offset and rotation. This continues through descendant branches, and
their weighted vertices follow them. Unmatched roots retain their source pose.

Animation frames are not rewritten. [`$bindposeanimation` and
`$bindposesequence`](bindpose-and-copypose) use the resulting compiled bind pose.

This command neither sets the static prop flag nor collapses the skeleton.
Normal bone culling still applies. Use
[`$modelarchetype static` or `simple`](model-setup) separately when a collapsed
prop is wanted; omit those archetypes when the model needs its skeleton.

### Mesh-only compatibility

Add `meshonly` on the same line to preserve the earlier behavior:

```
$setbindpose "anims/aim_pose.smd" 0 meshonly
```

Only the mesh is posed; the rest skeleton remains unchanged. Bones absent from
the pose file stay in their source pose instead of following the posed parent.
Animations therefore act on geometry already baked away from that skeleton.

---

## $setflex

```
$setflex <morph> <strength>
```

Applies a morph to the rest mesh at a fixed strength and leaves it there. The
shape becomes part of the base geometry rather than something a controller drives.

```
$setflex "browRaise" 0.35
$setflex "jawOpen" 1
```

Repeatable - each line bakes another morph, and they accumulate.

Strength is `0` to `1`. A value outside that range is clamped, with a warning
naming the line.

> [!WARNING]
> A morph name that no source carries is a warning, not an error. The compile
> succeeds and the shape is simply not applied, so a renamed or mistyped morph
> shows up as a model that looks untouched.

When used together with `$setbindpose`, the morph is applied **after** the model
is posed and its deltas are rotated by the posed bones, so the shape follows the
new pose instead of pulling toward the original one.
