# Cull methods

These top-level commands control which bones, flex data and animations survive
compilation. Mode names are case-insensitive. If a command is repeated, the
last value wins.

The defaults are:

```
$bonecullmethod aggressive
$flexcullmethod rules_only
$animationcullmethod aggressive
```

## $bonecullmethod

```
$bonecullmethod <aggressive|leafonly|none>
```

Controls removal and collapse of bones in the compiled skeleton.

| Mode | Result |
|---|---|
| `aggressive` | The default. Collapses bones that nothing needs to preserve, reparenting their children. |
| `leafonly` | Collapses eligible bones only when they have no children. Repeats until no more leaves can be removed. Completely unreferenced bones are still removed when the global skeleton is built. |
| `none` | Keeps skeletal bones, including unreferenced ones. Non-skeletal exporter nodes remain eligible for removal. |

Vertex weights alone do not protect a bone from collapse: its weights can be
transferred to a surviving ancestor. Animation, IK, attachments, hitboxes,
bonemerge, procedural bones and their dependencies, flex drivers and physics
can keep bones alive.

Use `$donotcollapse <bone>` to preserve a particular bone. `$alwayscollapse`
can force collapse even with `none`; explicitly protected bones still take
precedence. `leafonly` still requires the bone to have no children.

This replaces `$nocollapsebones`; use `$bonecullmethod none` to preserve the
skeleton globally.

For culling unskinned bones from an individual source as it loads, see
[`$skinnedbonecull`](rendermesh#skinnedbonecull). That mesh option runs separately;
`$bonecullmethod none` cannot restore bones already removed from a source.

## $flexcullmethod

```
$flexcullmethod <aggressive|rules_only|duplicates|none>
```

Controls pruning of the registered flex rig and morph data.

| Mode | Result |
|---|---|
| `rules_only` | The default. Performs aggressive pruning but retains all distinct flex controllers, including sliders with no surviving rule. Duplicate controllers are still merged. |
| `aggressive` | Merges duplicates, removes unreferenced morphs, then removes rules and controllers that do not contribute to surviving morph geometry, eyes or mouths, and cleans up unused flex descriptors. |
| `duplicates` | Merges same-name controllers and removes repeated rules, without pruning unused morphs or orphan rig entries. |
| `none` | Skips this pruning pass and retains the registered flex data. |

A morph is referenced when a flex rule drives or reads it, or an eyeball or
mouth uses it. Under `aggressive` and `rules_only`, imported morphs with none of
those references are removed. Keeping a controller alone does not keep a morph.
Use [`$flexrule`](flex#flexrule) or an imported
[DMX flex rig](datamodel-import) to connect the controls and shapes.

`rules_only` is useful when game code expects named controllers to exist even
on a model that has no geometry for their rules. Use `duplicates` or `none`
when you need unreferenced morph data to remain.

This command replaces the `-cullmorphs` and `-cullflex` launch options; their
pruning is covered by `aggressive`.

## $animationcullmethod

```
$animationcullmethod <aggressive|duplicates|none>
```

Controls pruning of animation definitions before the main compile pipeline.

| Mode | Result |
|---|---|
| `aggressive` | The default. Merges identically defined animations, then removes animations no sequence reaches. Dependencies sampled by a retained animation are also kept. |
| `duplicates` | Merges identically defined animations, retaining unreferenced definitions. |
| `none` | Keeps all declared animations without merging or removing them in this pass. |

This removes animations, not sequences. References are updated to use the
surviving animation when duplicates are merged. Duplicate matching compares
animation definitions, not just their names or their final motion.

Add `nocull` to an animation to exempt it from both duplicate merging and
unreferenced removal:

```
$animation idle "anims/idle.smd" nocull
```

`$declareanimation` slots are exempt from duplicate merging, but still need a
sequence reference to survive aggressive removal.

This command replaces the `-cullanims` launch option. Since pruning happens
before bone processing, an animation removed here does not keep bones alive.
