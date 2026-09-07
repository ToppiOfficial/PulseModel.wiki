# Flex

The flex commands build the face rig: the sliders a game or SFM animator moves
and the rules that connect those sliders to the mesh's morphs.

A morph (delta state, shape key) comes in from the mesh source. A **flex
controller** is a slider. A **flex rule** connects the two - it says how much of a
morph to apply for a given slider position. Nothing drives a morph until a rule
exists for it.

All of these are written at the top level of the script, not inside any mesh or
body block, and they are collected once the whole script is read - so where you
put them relative to `$rendermesh` does not matter.

- [`$flexcontroller`](#flexcontroller) - declare a slider
- [`$flexrule`](#flexrule) - drive a morph from an expression
- [`$flexlocalvar`](#flexlocalvar) - a named intermediate value
- [`$flexcorrective`](#flexcorrective) - a morph that fires when several controls are up
- [`$flexdominate`](#flexdominate) - controls that suppress a morph as they rise
- [`$renamemorph`](#renamemorph) - rename a morph and its script references
- [`$morphsplitstereo`](#morphsplitstereo) - split one morph into left and right halves
- [`$wrinklescale`](#wrinklescale) - generate wrinkle values for a morph

---

## $flexcontroller

```
$flexcontroller <group> [range <min> <max>] <name> [<name>...]
```

Declares one or more sliders. `<group>` is the category they appear under
(`eyes`, `mouth`, `phoneme` and so on), and each `<name>` becomes a slider an
animator can move.

`range` sets the slider's minimum and maximum, defaulting to `0 1`. It applies to
every name **after** it on the line, so one line can declare sliders with
different ranges:

```
$flexcontroller mouth range 0 1 smile frown
$flexcontroller eyes  range -45 45 eyes_updown eyes_rightleft
```

Declaring a controller name that already exists warns and keeps the first
declaration.

---

## $flexrule

```
$flexrule <morph> = <expression>
```

Drives one morph from an expression. The expression runs to the end of the
command, and whitespace inside it does not matter - `(1 - smile)` and `(1-smile)`
parse identically.

| In an expression | Means |
|---|---|
| `name` | The current value of that flex controller. |
| `%name` | The current value of another morph. |
| a number | A constant. |
| `+` `-` `*` `/` | The usual arithmetic, including a leading `-` for negation. |
| `( )` | Grouping. |
| `max(a, b)`, `min(a, b)` | The larger or smaller of two values. |

```
$flexcontroller mouth range 0 1 smile jaw_open

$flexrule smile_left  = smile * 0.5
$flexrule smile_open  = min(smile, jaw_open)
$flexrule cheek_puff  = %smile_open * 0.25
```

Every controller and morph named in an expression has to exist, or the compile
fails naming the one it could not find.

> [!WARNING]
> A morph can carry only one rule. If two `$flexrule` lines name the same morph,
> the first one wins and the second is ignored with a warning - the compile still
> succeeds, so watch for it in the output.

The `$flexrule <morph> = ...` and stock's `%<morph> = ...` spellings are both
accepted.

---

## $flexlocalvar

```
$flexlocalvar <name> [<name>...]
```

Reserves a name that behaves like a morph in expressions but drives no geometry.
Use it to compute a value once and reuse it in several rules, instead of
repeating the same sub-expression:

```
$flexlocalvar smile_amount

$flexrule smile_amount = min(smile, 1 - jaw_open)
$flexrule cheek_l = %smile_amount
$flexrule cheek_r = %smile_amount
```

A local var is referenced with `%` like any other morph.

---

## $flexcorrective

```
$flexcorrective <morph> <control> <control> [<control>...]
```

A corrective shape: the morph fires only when **every** listed control is up, and
by the amount they are all up. This is the fix-up shape for a combination the
individual morphs handle badly on their own - a smile that needs reshaping once
the jaw is also open.

A bare name is a flex controller; `%name` is another morph.

```
$flexcorrective smile_jawopen smile jaw_open
```

At least two controls are required. For a morph driven by a single control, use
`$flexrule` instead.

This is the hand-written equivalent of what a DMX combination operator produces,
so a face rig imported with `$datamodelflexes` already has its correctives and
does not need these lines.

---

## $flexdominate

```
$flexdominate <morph> <dominator> [<dominator>...]
```

The opposite of a corrective: the listed controls **suppress** the morph as they
rise. Use it where two shapes fight over the same geometry and one should win - a
phoneme shape that has to give way once the jaw opens fully.

A bare name is a flex controller; `%name` is another morph. At least one
dominator is required.

```
$flexrule aa_shape = phoneme_aa
$flexdominate aa_shape jaw_open
```

The suppression is appended to the morph's existing rule, so `$flexdominate` may
be written anywhere in the script - before or after the rule it modifies.

If the morph was split with `$morphsplitstereo`, naming the base morph applies
the suppression to both the `L` and `R` halves.

> [!IMPORTANT]
> The morph must already have a rule from `$flexrule` or `$flexcorrective`.
> Dominating a morph that is driven straight from its controller is a compile
> error - there is no rule for the suppression to attach to.

---

## $renamemorph

```
$renamemorph <morph> <newname>
```

Renames a morph in every loaded `$rendermesh` and updates its references in flex
rules and other script commands. Names are case-insensitive, and the command may
appear before or after the mesh or references it affects.

```
$renamemorph smile smile_wide
```

Renames run in script order, so they can be chained. The compile fails if the
source morph does not exist or the new name is already used by any loaded mesh.

---

## $morphsplitstereo

```
$morphsplitstereo [splitfactor <f>] <morph> [<morph>...]
```

Splits one morph into a left/right pair, `<name>L` and `<name>R`, so the two
halves of the face can be driven independently from a shape that was authored as
one. The engine decides how much of each vertex belongs to each side from the
mesh's **balance** data - there is no controller side to this command.

Like `$flexcontroller`'s `range`, `splitfactor` applies to every name after it,
so one line can mix factors. It defaults to `0`, meaning "use the mesh's own
balance data"; pass `0` again to go back to that for the names that follow.

```
$morphsplitstereo smile frown
$morphsplitstereo splitfactor 0.5 brow_raise
```

> [!IMPORTANT]
> A mesh with no balance data has nothing to split the halves apart with, and the
> pair will move together. `splitfactor` covers that case by synthesising balance
> from each vertex's distance across the model's midline - a crude substitute for
> painted balance weights, but enough for a symmetrical face.
---

## $wrinklescale

```
$wrinklescale <morph> <scale>
```

Generates wrinkle values from a morph's vertex movement, replacing any wrinkle
values already present on that morph. Each vertex gets its displacement length
divided by the morph's largest displacement, multiplied by `<scale>`.
The largest movement therefore gets the full scale; smaller movements get
proportionally less.

```
$wrinklescale brow_raise 1.0
$wrinklescale brow_lower -0.5
$wrinklescale smile 0
```

Positive and negative scales produce wrinkle values of that sign. `0` clears
wrinkle values. A morph with no positional movement also gets zero values.
This command supplies wrinkle data; the material must support wrinkles to show
an effect.

The command applies to every loaded source containing that morph, including
merged meshes. Names are case-insensitive and use the final name after any
`$renamemorph`. Sources without the morph are skipped; if no source contains it,
the compile fails. If repeated for the same morph, the last scale wins.

Write it at the top level, before or after `$rendermesh`. It takes a morph name
and scale only, with no controller argument.
