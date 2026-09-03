# Model setup

`$modelarchetype`, `$transformmodel`, `$renderpass` and `$vtxformat` are .pulseqc
commands available in **PulseModel**. Each replaces a cluster of stock QC flags
with one command that takes a named value.

| Command | Replaces |
|---|---|
| `$modelarchetype` | `$staticprop`, `$simpleprop` |
| `$transformmodel` | `$origin`, `$rotatemodel`/`$upaxis` rotation, `$scale` |
| `$renderpass` | `$opaque`, `$mostlyopaque` |
| `$vtxformat` | nothing - it is new |

---

## $modelarchetype

```
$modelarchetype <character|general|static|simple>
```

What kind of model this is. `character` and `general` are the same value and are
the default.

| Archetype | Result |
|---|---|
| `character` / `general` | A full skeletal model. Nothing is stripped. |
| `static` | A static prop. The skeleton collapses to a single `static_prop` bone and the model is flagged `STATIC_PROP`. |
| `simple` | One-bone rigid model. The root is renamed `prop_root`, every other bone is orphaned so it collapses away, and every vertex is re-skinned fully onto the root. |

> [!WARNING]
> `static` discards jigglebones, procedural bones and aim-at bones outright, and
> animations are cut to a single bind-pose clip. Sequences that pointed at
> anything else are repointed at that clip.

`simple` keeps the model animatable as a whole - it still has one real bone that
sequences can move - where `static` produces a prop the engine never animates.

---

## $transformmodel

```
$transformmodel [origin <x> <y> <z>] [angles <pitch> <yaw> <roll>] [scale <f>]
```

The whole model-space transform in one command. Every clause is optional and
order-independent, so `$transformmodel origin 0 0 32` is complete on its own.

| Clause | Effect |
|---|---|
| `origin <x> <y> <z>` | Move the model relative to its origin. |
| `angles <p> <y> <r>` | Rotate the model, in degrees. |
| `scale <f>` | Scale everything spatial in the model. |

`scale` reaches every value that means a position or a distance: mesh geometry,
the skeleton, animation, hitboxes, attachment offsets, eyelid targets, VRD
procedural bone trigger offsets and VTA morph deltas. Nothing has to be
pre-scaled to match it.

> [!NOTE]
> This is not how stock studiomdl behaves. There, `$scale` misses parts of the
> rig, and a `.vrd` or `.vta` authored at the original size has to be re-exported
> pre-scaled to line up. Here they are scaled on load along with everything else.

> [!IMPORTANT]
> `scale` must be written **before** the first `$rendermesh` or `$sequence`.
> Scale is baked into each source as it loads, so a source read earlier would
> silently keep the old scale. Writing it late is a compile error rather than a
> wrong model.

`angles` writes the same slot as `$upaxis`, so whichever appears last wins.

---

## $renderpass

```
$renderpass <none|opaque|mostlyopaque>
```

How the engine should treat the model when sorting translucency.

| Value | Meaning |
|---|---|
| `none` | No hint. The default. |
| `opaque` | The model is fully opaque; skip translucency sorting for it. |
| `mostlyopaque` | The model is mostly opaque with some translucent parts, and is drawn in two passes. |

`none` is writable so the default can be stated explicitly rather than left
implied.

---

## $vtxformat

```
$vtxformat <0|1>
```

Which `.vtx` layout to write. This has no stock equivalent - studiomdl writes
whichever layout it was built for.

| Value | Layout | Games |
|---|---|---|
| `0` | Legacy strip headers. The default. | TF2, L4D2, GMod, HL2 |
| `1` | Full strip headers, with topology fields | SFM, CS:GO, Alien Swarm and later |

The `-vtxformat` command-line switch overrides whatever the script says, which is
how one script builds both layouts.

> [!WARNING]
> The wrong layout still compiles cleanly - the file is only wrong once the
> target engine reads it. A model that renders correctly in one engine branch and
> not in another is this setting before it is anything else.
