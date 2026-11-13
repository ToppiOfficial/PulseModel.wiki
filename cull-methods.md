# Cull methods

Top-level commands controlling which bones, flex data and animations survive.
Modes are case-insensitive; if repeated, the last wins. Defaults:

```
$bonecullmethod aggressive
$flexcullmethod rules_only
$animationcullmethod aggressive
```

## $bonecullmethod

```
$bonecullmethod <aggressive|leafonly|skinned|none>
```

| Mode | Result |
|---|---|
| `aggressive` | Collapses bones nothing needs to preserve, reparenting their children. |
| `leafonly` | Collapses eligible bones only when childless, repeating until none are left. Completely unreferenced bones are still removed. |
| `skinned` | `aggressive`, but every bone with LOD 0 vertex weights in any source is kept. |
| `none` | Keeps skeletal bones, including unreferenced ones. Non-skeletal exporter nodes can still be removed. |

Outside `skinned`, vertex weights alone do not protect a bone - they move to a
surviving ancestor. Animation, IK, attachments, hitboxes, bonemerge, procedural
bones, flex drivers and physics do.

`$donotcollapse <bone>` keeps a bone. `$alwayscollapse` forces collapse even
under `none` and `skinned`; protected bones still win, and `leafonly` still
requires no children. Replaces `$nocollapsebones`. The `-ignorealwayscollapse`
switch drops every `$alwayscollapse` in the script.

`none` cannot restore bones a [`$skinnedbonecull`](rendermesh#skinnedbonecull)
already removed from a source.

## $flexcullmethod

```
$flexcullmethod <aggressive|rules_only|duplicates|none>
```

| Mode | Result |
|---|---|
| `rules_only` | Aggressive pruning, but every distinct controller is kept, including sliders with no surviving rule. Duplicates still merge. |
| `aggressive` | Merges duplicates, removes unreferenced morphs, then rules and controllers that do not reach surviving morph geometry, eyes or mouths, and unused flex descriptors. |
| `duplicates` | Merges same-name controllers and repeated rules only. |
| `none` | No pruning. |

A morph is referenced when a rule drives or reads it, or an eyeball or mouth uses
it; under `aggressive` and `rules_only` other morphs are removed. Keeping a
controller does not keep a morph. Replaces `-cullmorphs` and `-cullflex`.

## $animationcullmethod

```
$animationcullmethod <aggressive|duplicates|none>
```

| Mode | Result |
|---|---|
| `aggressive` | Merges identically defined animations, then removes those no sequence reaches. Dependencies of a kept animation are kept. |
| `duplicates` | Merges identical definitions only. |
| `none` | No merging or removal. |

Removes animations, never sequences; references follow merged duplicates.
Matching compares definitions, not names or final motion.

`nocull` exempts an animation from both passes:

```
$animation idle "anims/idle.smd" nocull
```

`$declareanimation` slots are exempt from merging but still need a sequence
reference to survive `aggressive`. Replaces `-cullanims`. Pruning runs before
bone processing, so a removed animation keeps no bones alive.
