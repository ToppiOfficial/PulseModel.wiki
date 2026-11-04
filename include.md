# $include

## Syntax

```
$include "<file>" [localdir] [optional]
```

| Option | Effect |
|---|---|
| `localdir` | Skip the registered search directories. |
| `optional` | A file found nowhere does nothing instead of failing. |

```
$include "shared/hitboxes.qci"
$include "local/overrides.qci" optional
$include "shared/anims.qci" localdir
```

## Lookup order

1. Relative to the file the `$include` is written in.
2. Relative to the root script's directory.
3. Each `$addincludesearchdir`, in registration order, then each
   `-includesearchdir`.

An absolute path is used as-is. In a search directory that lacks the relative
path, the bare filename is tried last. `localdir` stops after step 2.

> [!IMPORTANT]
> Only search directories registered **above** the `$include` serve it.

> [!IMPORTANT]
> Inside an included file, source filenames, `$proceduralbones` and every other
> path stay relative to the **root** script; only `$include` paths are relative
> to the including file.

## Other behavior

Recursive includes are a compile error. `$include` is spliced in where it
stands, so it also works inside a braced body. `$break` in an included file ends
the entire script; see [conditionals](conditionals).
