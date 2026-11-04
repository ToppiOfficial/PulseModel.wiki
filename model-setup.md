# Model setup

Unified forms of stock model-setup commands. The legacy commands are still
accepted.

| Command | Legacy commands |
|---|---|
| `$modelarchetype` | `$staticprop`, `$simpleprop` |
| `$transformmodel` | `$origin`, `$scale`, `$upaxis` |
| `$renderpass` | `$opaque`, `$mostlyopaque` |
| `$vtxformat` | none |
| `$dx80` | none |

---

## $modelarchetype

```
$modelarchetype <character|general|static|simple>
```

`character` and `general` are the same value and are the default.

| Archetype | Result |
|---|---|
| `character` / `general` | Full skeletal model. Nothing is stripped. |
| `static` | Static prop. The skeleton collapses to a single `static_prop` bone and the model is flagged `STATIC_PROP`. |
| `simple` | One-bone rigid model. The root is renamed `prop_root`, every other bone collapses away, and every vertex is re-skinned fully onto the root. |

> [!WARNING]
> `static` discards jigglebones, procedural bones and aim-at bones, and cuts
> animations to a single bind-pose clip. Sequences that pointed at anything else
> are repointed at that clip.

`simple` keeps one real bone that sequences can move; `static` is never animated.

---

## $transformmodel

```
$transformmodel [origin <x> <y> <z>] [angles <pitch> <yaw> <roll>] [scale <f>]
```

Every clause is optional and order-independent.

| Clause | Effect |
|---|---|
| `origin <x> <y> <z>` | Move the model relative to its origin. |
| `angles <p> <y> <r>` | Rotate the model, in degrees. |
| `scale <f>` | Scale everything spatial in the model. |

`scale` reaches every position and distance: geometry, skeleton, animation,
hitboxes, attachment offsets, eyelid targets, VRD trigger offsets and VTA morph
deltas. Unlike stock `$scale`, a `.vrd` or `.vta` does not need re-exporting at
the new size.

> [!IMPORTANT]
> `scale` must be written **before** the first `$rendermesh` or `$sequence`,
> since scale is baked into each source as it loads. Writing it late is a
> compile error.

`$origin` and `$scale` write the same slots as `origin` and `scale`. `angles`
writes the same slot as `$upaxis`; whichever appears last wins.

---

## $renderpass

```
$renderpass <none|opaque|mostlyopaque>
```

| Value | Meaning |
|---|---|
| `none` | No hint. The default. |
| `opaque` | Fully opaque; translucency sorting is skipped. |
| `mostlyopaque` | Mostly opaque with some translucent parts; drawn in two passes. |

---

## $vtxformat

```
$vtxformat <0|1>
```

| Value | Layout | Games |
|---|---|---|
| `0` | Legacy strip headers. The default. | TF2, L4D2, GMod, HL2 |
| `1` | Full strip headers, with topology fields | SFM, CS:GO, Alien Swarm and later |

The `-vtxformat` switch overrides the script, so one script can build both
layouts.

> [!WARNING]
> The wrong layout compiles fine but will likely crash the target engine.

---

## $dx80

```
$dx80
```

Also writes a `.dx80.vtx` beside the `.dx90.vtx` at `$vtxformat 0`: 16 bones per
strip instead of 53, with flexed geometry skinned in software. By default only
the `.dx90.vtx` is written.

Format `0` does not imply a DirectX 8 path - the Left 4 Dead engine dropped it -
so add `$dx80` only for a game that still has one. Format `1` never writes a
`.dx80.vtx`. The `-dx80` switch forces it, overriding the script.
