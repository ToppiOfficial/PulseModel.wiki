# Conditionals

`$if`, `$elif`, `$ifdef`, `$ifndef` and `$switch` are .pulseqc commands available
in **PulseModel**. They compile part of a script only when a condition holds, so
one script can cover several models, several games, or a debug and a release
build without being copied and edited. `$break` and `$assert` decide what happens
when a branch is reached.

They work on **script variables** - the names `$definevariable` sets, or that the
command line passes in. The branch that wins is compiled exactly as if it had
been typed in place of the `$if`; the branches that lose are skipped entirely and
never read.

## Syntax

```
$if <condition> {
    ...
}
$elif <condition> {
    ...
}
$else {
    ...
}

$ifdef <variable> {
    ...
}

$ifndef <variable> {
    ...
}
```

Every clause takes a `{ }` block. There is no `$endif` - the closing brace ends
the clause. `$elif` and `$else` are optional, may follow any of the three
openers, and can be chained as far as needed.

Blocks may contain any commands, including other conditionals.

## Where a conditional can go

A conditional resolves wherever it is written - at the top level, inside another
conditional, and **inside a command's own `{ }` block**. The winning branch is
spliced in place as if its lines had been typed there, so a block can switch
individual options on and off, not just whole commands.

```
$sequence "walk" "walk_anim" fps 30 {
    $if footstep_sounds {
        event AE_CL_PLAYSOUND 12 "npc/footstep"
    }
    $switch game {
        $case "l4d2" { fadein 0.1 }
        $default {}
    }
}
```

The same works inside any braced body - `$weightlist`, `$bodygroup`, and the
rest.

## $if - test a value

`$if` evaluates a condition made of variables, values and operators.

A bare word is read as a **variable name**. A quoted string, a number, or
anything produced by a `$name$` expansion is read as a **value**.

| Operator | Meaning |
|---|---|
| `==` `!=` | Equal, not equal. |
| `>` `<` `>=` `<=` | Ordering. |
| `&&` | Both sides true. |
| `\|\|` | Either side true. |

A condition with no operator is just a truth test of the value: `0`, `false` and
an empty string are false, anything else is true.

If both sides of a comparison are numbers they are compared numerically,
otherwise they are compared as text.

```
$definevariable game "l4d2"
$definevariable lods 3

$if game == "l4d2" {
    $vtxformat 0
}
$elif game == "sfm" {
    $vtxformat 1
}
$else {
    $vtxformat 0
}

$if lods > 2 && game != "sfm" {
    $lod 20 { replacemodel body body_lod1 }
}
```

> [!IMPORTANT]
> Operators need a space on each side. `game=="l4d2"` is read as a single word
> and fails with "an operator needs a space on each side" - write
> `game == "l4d2"`.

Text comparison is case-sensitive, as are variable names themselves. `"L4D2"`
and `"l4d2"` are different values.

Parentheses are not supported in a condition. Where grouping is needed, split the
test across nested `$if` blocks.

## $ifdef and $ifndef - test for existence

```
$ifdef <variable> { ... }
$ifndef <variable> { ... }
```

`$ifdef` runs its block when the variable exists at all; `$ifndef` when it does
not. Both take one bare variable name and nothing else - a comparison belongs
under `$if`.

```
$ifndef surfaceprop {
    $definevariable surfaceprop "flesh"
}

$ifdef debug_hitboxes {
    $include "shared/debug_hitboxes.pulseqc"
}
```

This is the usual way to give a variable a default without overwriting one the
command line already provided.

> [!IMPORTANT]
> `$ifdef` asks whether the variable **exists**, not whether it is true. A
> variable set to `0`, `false` or an empty string is still defined, so `$ifdef`
> takes its branch. Use `$if` to test the value.

## $switch - pick one of several values

```
$switch <variable> {
    $case <value> {
        ...
    }
    ...
    $default {
        ...
    }
}
```

Compiles the one `$case` whose value matches the variable, or the `$default` when
none does. It is the readable form of a long `$if`/`$elif` chain that keeps
testing the same variable.

```
$switch game {
    $case "l4d2" {
        $vtxformat 0
        $surfaceprop "flesh"
    }
    $case "tf2" {
        $vtxformat 0
    }
    $case "sfm" {
        $vtxformat 1
    }
    $default {
    }
}
```

The variable is written as a bare name, and it has to be defined above the
`$switch`. Only one `$case` ever runs - there is no fall-through between them.

> [!IMPORTANT]
> A `$default` block is required. Leave it empty if unmatched values should
> do nothing.

A `$case` is a label, not a condition: the match is exact text, so `1` does not
match `1.0` and `"L4D2"` does not match `"l4d2"`.

## $break and $assert

```
$break [<message>]
$assert [<message>]
```

`$break` stops reading the script at that line. Everything below it is ignored -
in this file and in every file that `$include`d it - but the model still compiles
from what was read up to that point.

`$assert` is the hard version: reaching the line is a compile error, and nothing
is written.

```
$ifndef game {
    $assert "define `game` with -defvar before compiling this script"
}

$if lods == 0 {
    $break "no LODs requested, skipping the LOD block"
}
```

Both take an optional message, printed with the file and line.

> [!IMPORTANT]
> `$break` is not "skip this block". It ends the script for good, including the
> parents of an `$include`, so nothing after it anywhere is read. Use it to stop
> early on purpose, not to leave a branch.

## What gets checked, and when

A variable used in a condition must already be defined above that line, or the
compile fails naming it. Every clause's condition in a chain is checked even
after an earlier one has won, so a typo in a later `$elif` is still reported.

Only conditions are checked that way. The **contents** of a branch that loses
are never read at all - undefined variables, unknown commands and missing files
inside a skipped block cost nothing and report nothing. A block only fails once
its condition actually selects it.

> [!IMPORTANT]
> One exception applies when a conditional sits **inside another command's
> block**: a `$name$` expansion is resolved even in a branch that loses, so the
> variable it names must exist. Bare variable names in the condition, unknown
> commands and missing files in a losing branch still cost nothing - only
> `$name$` expansions are affected.
