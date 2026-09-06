# $transformbone

`$transformbone` moves or
rotates a bone's **bind pose** - where the bone sits when the model is at rest -
after the skeleton has been built, and decides what follows it: the mesh, the
child bones, the animations, the hitboxes.

It is the merged replacement for stock QC's `$rotatebone` and `$movebone`, with
the re-skinning options those never had.

Use it to fix a rig you cannot re-export: an arm resting at the wrong angle, a
weapon bone in the wrong place, a skeleton that needs its rest pose adjusted to
match animations authored against a different rig.

> [!CAUTION]
> Changing a bind pose can affect mesh deformation, child bones, animations,
> and hitboxes. Check each of these on the compiled model.

Editing the source rig is usually easier when it is available. Use this command
when the adjustment needs to happen in the compile script.

## Syntax

```
$transformbone <bone> [options]
```

## Example

```
$transformbone "ValveBiped.Bip01_L_UpperArm" angles 0 0 -15 transformchildren
$transformbone "weapon_bone" position 0 1.5 0 worldposition ignoreanimation
```

The first rotates the upper arm's rest orientation by -15 degrees of roll and
moves its child bones with it. The second moves a weapon bone in world space
without affecting its animations.

## Options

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

At least one of `angles` or `position` is required. Options may be written in
any order. Placement of the command in the script does not affect when the
bind-pose edit takes effect.

`transformweights` takes two optional numbers after the bone name: `factor` (how
wide the ramp band is, default `1.0`) and `smoothing` (how much the ramp eases in
and out, default `0.0`). Both are clamped to `0` - `1`.

`transformverts` and `transformweights` are mutually exclusive - one carries the
mesh, the other re-weights it - and `offset` is only meaningful alongside
`transformweights`.

## What follows the bone

By default, the mesh keeps its shape, animations are adjusted to the new bind
pose, and hitboxes follow their bones. Use the options above to change which
parts follow the edit.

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
