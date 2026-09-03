# $include

`$include` is a .pulseqc command available in **PulseModel**. It runs another
script's commands inline, where the `$include` stands - the prefab mechanism.

`localdir` and `optional` control where the file is looked for and what happens
when it is not there.

## Syntax

```
$include "<file>" [localdir] [optional]
```

| Option | Effect |
|---|---|
| `localdir` | Look only at the primary location; skip the registered search directories. |
| `optional` | Finding the file nowhere does nothing, instead of failing the compile. |

Both options may be written together, in either order.

```
$include "shared/hitboxes.qci"
$include "local/overrides.qci" optional
$include "shared/anims.qci" localdir
```

## Where the file is looked for

In order:

1. Relative to the file the `$include` is written in, so a nested include can
   name its sibling directly.
2. Relative to the root script's directory.
3. Each `$addincludesearchdir` directory, in registration order, then any
   `-includesearchdir` given on the command line.

An absolute path is used as-is and nothing else is tried. When a search directory
is tried and the request carried a relative path the directory does not have, the
bare filename is tried in that directory as a last resort.

`localdir` cuts the list down to steps 1 and 2.

> [!IMPORTANT]
> Only directories registered **above** the `$include` can serve it.
> `$addincludesearchdir` takes effect from where it is written, not for the whole
> script.

> [!IMPORTANT]
> Paths inside an included file behave differently from the include path itself.
> Source filenames, `$proceduralbones` and everything else stay relative to the
> **root** script's directory, while the `$include` path is relative to the file
> containing it. An included prefab that references a mesh next to itself has to
> spell that out from the root script.

## Other behavior

A file that includes itself, directly or through a chain, is a compile error
rather than a hang.

`$include` is a top-level command. It cannot appear inside a braced body, whose
contents are bare words rather than `$commands`.

An unbraced option list cannot run past the end of an included file, so an
include never leaves a command half-read.

> [!NOTE]
> `$break` inside an included file stops the whole compile, not just that file -
> see [conditionals](conditionals).
