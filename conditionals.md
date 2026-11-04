# Conditionals

`$if`, `$elif`, `$ifdef`, `$ifndef` and `$switch` compile part of a script only
when a condition on **script variables** holds - variables from
`$definevariable` or the command line. The winning branch is compiled as if typed
in place; losing branches are never read. `$break` and `$assert` stop the
compile.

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

Every clause takes a `{ }` block; there is no `$endif`. `$elif` and `$else` may
follow any opener and chain as far as needed. Blocks may nest.

## Inside command blocks

A conditional also resolves **inside a command's own `{ }` block**, so a block can
switch individual options:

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

## $if

A bare word is a **variable name**. A quoted string, a number, or a `$name$`
expansion is a **value**.

| Operator | Meaning |
|---|---|
| `==` `!=` | Equal, not equal. |
| `>` `<` `>=` `<=` | Ordering. |
| `&&` | Both true. |
| `\|\|` | Either true. |

With no operator the value is truth-tested: `0`, `false` and an empty string are
false. Two numbers compare numerically, anything else as text.

```
$definevariable game "l4d2"
$definevariable lods 3

$if game == "l4d2" {
    $vtxformat 0
}
$elif game == "sfm" {
    $vtxformat 1
}

$if lods > 2 && game != "sfm" {
    $lod 20 { replacemodel body body_lod1 }
}
```

> [!IMPORTANT]
> Operators need a space on each side. `game=="l4d2"` is one word and fails.

Text comparison and variable names are case-sensitive. Parentheses are not
supported; nest `$if` blocks instead.

## $ifdef and $ifndef

```
$ifdef <variable> { ... }
$ifndef <variable> { ... }
```

Take one bare variable name. The usual way to default a variable without
overriding the command line:

```
$ifndef surfaceprop {
    $definevariable surfaceprop "flesh"
}
```

> [!IMPORTANT]
> `$ifdef` tests **existence**, not truth. A variable set to `0`, `false` or
> an empty string is still defined.

## $switch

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

Compiles the matching `$case`, or `$default`. The variable must be defined above
the `$switch`. No fall-through. Matching is exact text: `1` does not match `1.0`,
and case matters.

> [!IMPORTANT]
> `$default` is required. Leave it empty if unmatched values should do nothing.

## $break and $assert

```
$break [<message>]
$assert [<message>]
```

`$break` stops reading the script; the model compiles from what was read.
`$assert` fails the compile. Both print the optional message with file and line.

```
$ifndef game {
    $assert "define `game` with -defvar before compiling this script"
}
```

> [!IMPORTANT]
> `$break` ends the whole script, including the parents of an `$include` - it is
> not "leave this block".

## What gets checked

A variable in a condition must be defined above that line. Every condition in a
chain is checked even after one has won, so a typo in a later `$elif` is still
reported. The contents of a losing branch are never read - unknown commands,
undefined variables and missing files there report nothing.

> [!IMPORTANT]
> Inside another command's block, `$name$` expansions are resolved even in a
> losing branch, so their variables must exist.
