# $transformbone

`$transformbone` is a .pulseqc command available in **PulseModel**. It moves or
rotates a bone's **bind pose** - where the bone sits when the model is at rest -
after the skeleton has been built, and decides what follows it: the mesh, the
child bones, the animations, the hitboxes.

It is the merged replacement for stock QC's `$rotatebone` and `$movebone`, with
the re-skinning options those never had.

Use it to fix a rig you cannot re-export: an arm resting at the wrong angle, a
weapon bone in the wrong place, a skeleton that needs its rest pose adjusted to
match animations authored against a different rig.

> [!CAUTION]
> This command is volatile and unpleasant to work with. Moving a bind pose late
> in the compile touches the mesh, the child bones, every animation and the
> hitboxes at once, and small option changes produce large, hard-to-predict
> differences in the result. Expect to compile and look at it repeatedly.
>
> If you can adjust the rig in the mesh or animation source instead, do that -
> it is faster and far more predictable. Reach for `$transformbone` when
> re-exporting genuinely is not an option.

## Syntax

```
$transformbone <bone> [options]
```

| Option | Effect |
|---|---|
| `angles <pitch> <yaw> <roll>` | Rotate the bone's rest orientation. |
| `position <x> <y> <z>` | Move the bone's rest position. |
| `worldangles` | Rotate around world axes instead of the bone's own. |
| `worldposition` | Move along world axes instead of the bone's own. |
| `transformweights <residualbone> [factor] [smoothing]` | Re-skin the affected vertices, ramping their weights onto `<residualbone>` so the mesh deforms smoothly instead of tearing. |
| `offset <x> <y> <z>` | Shift where that weight ramp ends. |
| `transformverts` | Let the mesh move with the bone, instead of being compensated to stay where it is. |
| `transformchildren` | Move the bone's whole subtree with it, instead of only the bone. |
| `ignoreanimation` | Never let this edit reach an animation. |
| `ignorehitbox` | Leave this bone's hitbox where it was in world space. |

At least one of `angles` or `position` is required - the rest are modifiers. The
options may be written in any order, and so may the `$transformbone` commands
themselves: they are all applied together once the skeleton is final, so where
they sit in the script does not matter.

`transformweights` takes two optional numbers after the bone name: `factor` (how
wide the ramp band is, default `1.0`) and `smoothing` (how much the ramp eases in
and out, default `0.0`). Both are clamped to `0` - `1`.

`transformverts` and `transformweights` are mutually exclusive - one carries the
mesh, the other re-weights it - and `offset` is only meaningful alongside
`transformweights`.

## Example

```
$transformbone "ValveBiped.Bip01_L_UpperArm" angles 0 0 -15 transformchildren
$transformbone "weapon_bone" position 0 1.5 0 worldposition ignoreanimation
```

The first drops the left arm 15 degrees at rest and takes the forearm and hand
with it; the second nudges a weapon bone in world space without letting that
nudge affect any animation.

## What follows the bone

By default the edit is compensated everywhere: the mesh keeps the shape it has
now, animations are converted against the new rest pose so clips authored for the
old one still play correctly, and hitboxes move with their bone.

The options change what opts out of that:

- `transformchildren` extends the edit down the bone's subtree.
- `transformverts` is the mesh side of it - the rigged vertices are no longer
  compensated, so the geometry moves with the bone.
- `transformweights` is the other mesh answer: instead of moving vertices whole,
  their weights ramp onto a residual bone so the mesh stretches rather than
  tearing.
- `ignoreanimation` cuts the edit out of every animation.
- `ignorehitbox` compensates this bone's hitbox so it stays where it was.

---

## ignoretransformbone

```
ignoretransformbone <angles|position>
```

An option inside `$animation` or `$sequence`. The clip is converted as if the
`$transformbone` edits of that category had never been made.

```
$animation a_reload "anims/reload.smd" {
    ignoretransformbone angles
}
```

Use it for a clip that was authored against the **original** rest pose and looks
wrong once the bind pose is edited - most often one imported from another model.

Angles and position are opted out separately, so write both lines to ignore
every edit:

```
$animation a_ref "anims/ref.smd" {
    ignoretransformbone angles
    ignoretransformbone position
}
```

`ignoreanimation` on the `$transformbone` itself is the other half of the same
switch: it takes one edit out of every clip, where `ignoretransformbone` takes
every edit out of one clip.

---

## Not the same as the `transformbone` animation option

`$animation` and `$sequence` also accept a `transformbone` option, which is a
different thing entirely:

```
transformbone <bone> [origin <x> <y> <z>] [angles <pitch> <yaw> <roll>]
```

That one offsets a bone across every frame of **one clip**, relative to its
parent, and changes nothing about the model's rest pose.

> [!IMPORTANT]
> `$transformbone` (top level, with a `$`) edits the bind pose for the whole
> model. `transformbone` (inside a clip body, no `$`) offsets a bone in that clip
> only. They take different arguments - `position` versus `origin` - and are not
> interchangeable.
