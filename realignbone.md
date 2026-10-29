# $realignbone

`$realignbone` changes one bone's bind-pose frame - its orientation, its origin,
or both - without moving the mesh skinned to it. Child bones stay where they are
in model space, and animations are converted to the new frame so they play back
the same.

Written with no `origin` or `angles`, it is the per-bone form of
`$realignbones`: the bone's X axis is aimed at its only child.

## Syntax

```
$realignbone <bone> [origin <x> <y> <z>] [angles <pitch> <yaw> <roll>]
             [worldaxes] [absolute] [affectchildren] [ignoreanimation]

$norealign <bone> [<bone> ...]
```

Options may be written in any order. One `$realignbone` per bone: a later line
for the same bone replaces the earlier one, and `$norealign` cancels it.

## Example

```
$realignbone "ValveBiped.Bip01_L_Forearm"
$realignbone "weapon_bone" angles 0 90 0 affectchildren
$realignbone "ValveBiped.Bip01_Head1" origin 0 0 1.5 worldaxes ignoreanimation
$norealign "ValveBiped.Bip01_L_Clavicle"
```

The forearm is aimed at its child. The weapon bone turns 90 degrees of yaw and
carries its whole subtree with it. The head's origin rises 1.5 units in model
space, and its clips are left as authored. The clavicle is kept out of every
automatic realignment.

## Options

| Option | Effect |
|---|---|
| `origin <x> <y> <z>` | Moves the bone's origin by this offset, along the bone's own axes. |
| `angles <pitch> <yaw> <roll>` | Rotates the bone's frame around its own axes, in degrees. The origin stays put. |
| `worldaxes` | `origin` and `angles` work along model axes instead of the bone's. |
| `absolute` | `origin` is the bone's model-space position and `angles` its model-space orientation, not offsets. |
| `affectchildren` | Carries every descendant bone along with the edit. Requires `origin` or `angles`. |
| `ignoreanimation` | Leaves this edit out of every animation: clips are converted as if it had never been made. |

A bone that is unknown or collapsed away prints a warning and is skipped, and so
does an automatic realign on a bone with no single child.

Mesh weights are not touched. To move skin influence off a bone, use
[`$shiftweights`](rendermesh#weights) in a `$meshedit` block.

## $norealign

```
$norealign <bone> [<bone> ...]
```

Keeps the bones out of every automatic realignment - `$realignbones`, and the
realignment IK chain bones get on their own. A bone with a manual
`$realignbone` (`origin` or `angles`) is already exempt from both.
