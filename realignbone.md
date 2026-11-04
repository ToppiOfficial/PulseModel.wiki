# $realignbone

`$realignbone` changes one bone's bind-pose orientation, origin or both without
moving the mesh skinned to it. Children keep their model-space placement, and
animations are converted so they play back the same.

With no `origin` or `angles` it is the per-bone `$realignbones`: X is aimed at
the bone's only child.

## Syntax

```
$realignbone <bone> [origin <x> <y> <z>] [angles <pitch> <yaw> <roll>]
             [worldaxes] [absolute] [affectchildren] [ignoreanimation]

$norealign <bone> [<bone> ...]
```

Options are order-independent. A later line for the same bone replaces the
earlier one; `$norealign` cancels it.

## Example

```
$realignbone "ValveBiped.Bip01_L_Forearm"
$realignbone "weapon_bone" angles 0 90 0 affectchildren
$realignbone "ValveBiped.Bip01_Head1" origin 0 0 1.5 worldaxes ignoreanimation
$norealign "ValveBiped.Bip01_L_Clavicle"
```

## Options

| Option | Effect |
|---|---|
| `origin <x> <y> <z>` | Offsets the origin along the bone's axes. |
| `angles <pitch> <yaw> <roll>` | Rotates the frame around the bone's axes, in degrees. The origin stays put. |
| `worldaxes` | `origin` and `angles` use model axes. |
| `absolute` | `origin` and `angles` are the model-space position and orientation, not offsets. |
| `affectchildren` | Carries every descendant along. Requires `origin` or `angles`. |
| `ignoreanimation` | Clips are converted as if the edit had never been made. |

An unknown or collapsed bone warns and is skipped, as does an automatic realign
on a bone without a single child. Weights are untouched - use
[`$shiftweights`](rendermesh#weights) for that.

## $norealign

Excludes bones from every automatic realignment - `$realignbones` and the one IK
chain bones get. A bone with a manual `origin` or `angles` realign is already
exempt.
