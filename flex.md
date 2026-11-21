# Flex

Face rig commands. Morphs come from the mesh source; nothing drives a morph
until a rule exists for it.

All are top-level and collected after the whole script is read, so their
position relative to `$rendermesh` does not matter.

- [`$flexcontroller`](#flexcontroller)
- [`$flex2way`](#flex2way)
- [`$flexnway`](#flexnway)
- [`$flexrule`](#flexrule)
- [`$flexlocalvar`](#flexlocalvar)
- [`$flexcorrective`](#flexcorrective)
- [`$flexdominate`](#flexdominate)
- [`$renamemorph`](#renamemorph)
- [`$morphsplitstereo`](#morphsplitstereo)
- [`$wrinklescale`](#wrinklescale)

---

## $flexcontroller

```
$flexcontroller <group> [range <min> <max>] <name> [<name>...]
```

`range` defaults to `0 1` and applies to every name **after** it, so one line
can mix ranges:

```
$flexcontroller mouth range 0 1 smile frown
$flexcontroller eyes  range -45 45 eyes_updown eyes_rightleft
```

Redeclaring a controller warns and keeps the first declaration.

---

## $flex2way

```
$flex2way <group> [range <min> <max>] <controller> <morphNeg> <morphPos>
```

One slider split across two morphs: below zero drives `morphNeg`, above zero
drives `morphPos`, each by the slider's magnitude. `range` defaults to `-1 1`.
The model carries a native 2-way remap, so the slider shows as one control in
HLMV.

```
$flex2way brow range -1 1 brow_ud brow_down brow_up
```

Exactly two morphs.

---

## $flexnway

```
$flexnway <group> [range <min> <max>] <controller> <morph> <morph> <morph> [<morph>...]
```

Creates `<controller>` (`range` defaults to `0 1`) and `multi_<controller>`
(`-1 1`). The morphs are spaced evenly along `multi_<controller>` in the order
listed. Each peaks at its own position, crosses its neighbours linearly, and the
two ends hold full value past the extremes. Every morph is scaled by
`<controller>`.

```
$flexnway mouth vowel mouth_a mouth_i mouth_o mouth_u
```

At least three morphs; use `$flex2way` for two.

For both commands, the morphs must exist in a `$rendermesh` used by a body.
Each morph belongs to one remap, and a morph already driven by a `$flexrule`,
a `$flexcorrective` or a `$datamodelflexes` rig is a compile error. Controller
names must be unique. `$renamemorph` applies to the listed names.

---

## $flexrule

```
$flexrule <morph> = <expression>
```

The expression runs to the end of the command; whitespace inside it does not
matter. Stock's `%<morph> = ...` spelling is also accepted.

| In an expression | Means |
|---|---|
| `name` | A flex controller's value. |
| `%name` | Another morph's value. |
| a number | A constant. |
| `+` `-` `*` `/` | Arithmetic, including unary `-`. |
| `( )` | Grouping. |
| `max(a, b)`, `min(a, b)` | Larger or smaller of two values. |

```
$flexcontroller mouth range 0 1 smile jaw_open

$flexrule smile_left  = smile * 0.5
$flexrule smile_open  = min(smile, jaw_open)
$flexrule cheek_puff  = %smile_open * 0.25
```

Every name in an expression must exist, or the compile fails naming it.

> [!WARNING]
> A morph carries one rule. A second `$flexrule` for the same morph is ignored
> with a warning and the compile still succeeds.

---

## $flexlocalvar

```
$flexlocalvar <name> [<name>...]
```

A name that behaves like a morph in expressions (referenced with `%`) but drives
no geometry.

```
$flexlocalvar smile_amount

$flexrule smile_amount = min(smile, 1 - jaw_open)
$flexrule cheek_l = %smile_amount
$flexrule cheek_r = %smile_amount
```

---

## $flexcorrective

```
$flexcorrective <morph> <control> <control> [<control>...]
```

The morph fires only when **every** listed control is up, by the amount they are
all up. A bare name is a controller; `%name` is a morph. At least two controls
are required.

```
$flexcorrective smile_jawopen smile jaw_open
```

A rig imported with `$datamodelflexes` already carries its correctives.

---

## $flexdominate

```
$flexdominate <morph> <dominator> [<dominator>...]
```

The listed controls **suppress** the morph as they rise. A bare name is a
controller; `%name` is a morph. At least one dominator is required.

```
$flexrule aa_shape = phoneme_aa
$flexdominate aa_shape jaw_open
```

The suppression is appended to the morph's rule, so it may be written before or
after that rule. On a `$morphsplitstereo` morph, the base name applies it to both
`L` and `R` halves.

> [!IMPORTANT]
> The morph must have a rule from `$flexrule` or `$flexcorrective`. Dominating a
> morph driven straight from its controller is a compile error.

---

## $renamemorph

```
$renamemorph <morph> <newname>
```

Renames a morph in every loaded `$rendermesh` and updates its references in
rules and other commands. Case-insensitive, and may appear before or after what
it affects. Renames run in script order, so they chain. A missing source morph,
or a new name already in use, fails the compile.

---

## $morphsplitstereo

```
$morphsplitstereo [splitfactor <f>] <morph> [<morph>...]
```

Splits a morph into `<name>L` and `<name>R` using the mesh's **balance** data.
`splitfactor` applies to every name after it; the default `0` means "use the
mesh's balance".

```
$morphsplitstereo smile frown
$morphsplitstereo splitfactor 0.5 brow_raise
```

> [!IMPORTANT]
> Without balance data both halves move together. A non-zero `splitfactor`
> synthesises balance from each vertex's distance across the midline.

---

## $wrinklescale

```
$wrinklescale <morph> <scale>
```

Generates wrinkle values from a morph's vertex movement, replacing any already
present: each vertex gets its displacement divided by the morph's largest
displacement, times `<scale>`.

```
$wrinklescale brow_raise 1.0
$wrinklescale brow_lower -0.5
$wrinklescale smile 0
```

The sign of the scale is the sign of the values; `0` clears them. Applies to
every loaded source carrying the morph, using its name after `$renamemorph`
(case-insensitive). No source carrying it fails the compile. Repeated for one
morph, the last scale wins.
