# $setbindpose and $setflex

`$setbindpose` and `$setflex` are .pulseqc commands available in **PulseModel**.
Both bake something into the model's rest mesh: `$setbindpose` re-skins the
geometry to a frame of an animation, `$setflex` applies a fixed amount of a morph.

They run together on the same pass, so a model can be posed and have a morph
held at once - and the morph deltas follow the bones into the new pose.

The realistic use for both is producing a static or simple prop out of a model
that was authored as a full character.

---

## $setbindpose

```
$setbindpose <file> <frame>
```

Re-skins every vertex to one frame of a pose file, so the model's rest geometry
becomes that pose. The file is read as an animation source: it contributes bones
and animation only, never geometry or materials, and its extension may be left
off.

```
$setbindpose "anims/aim_pose.smd" 0
```

May be written once per script.

> [!WARNING]
> Do not use this on an animated model. The bone table is **not** moved to match
> the pose - only the geometry is. The mesh ends up posed while the skeleton
> stays where it was, and every animation plays on top of that mismatch, so the
> model deforms wrongly the moment anything moves.

> [!IMPORTANT]
> In practice this is a command for one job: turning a complex skeletal model
> into a static or simple prop frozen in a chosen pose. Pair it with
> [`$modelarchetype static` or `simple`](model-setup), where the skeleton is
> collapsed anyway and the bones staying put costs nothing. On a model that keeps
> its rig it is far more trouble than posing the source.

Bones the pose file does not contain are left alone, so a partial pose file only
moves what it names.

> [!NOTE]
> A frame outside the clip is clamped with a warning, not rejected. A file with
> no animation at all is a compile error.

Unlike stock's `$staticproppose`, this neither sets the static prop flag nor
collapses the skeleton. Ask for that separately with
[`$modelarchetype static`](model-setup).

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
