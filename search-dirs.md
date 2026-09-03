# $addsearchdir and $addincludesearchdir

`$addsearchdir` and `$addincludesearchdir` are .pulseqc commands available in
**PulseModel**. They register fallback directories to look in when a file is not
where the script says it is.

They cover two separate things and keep two separate lists: `$addsearchdir` is
for **source files** - meshes, animations, pose files, `.vrd`, `.vta` -
and `$addincludesearchdir` is for the scripts [`$include`](include) pulls in.

Together they replace stock QC's `$pushd` and `$popd`. Instead of a current
directory the rest of the script has to keep track of, a registered directory is
simply one more place the compiler looks - nothing to push, nothing to pop, and
no way to leave the script in a state a later command did not expect.

## Syntax

```
$addsearchdir <dir>
$addincludesearchdir <dir>
```

Both are repeatable, and both are searched in the order they were registered.

```
$addsearchdir "../shared/meshes"
$addincludesearchdir "../shared/qci"
```

## Source file lookup

A source filename is looked for:

1. Relative to the **root script's** directory.
2. Each `$addsearchdir` directory, in registration order.
3. Each `-filesearchdir` directory given on the command line.

An absolute path is used as-is and nothing else is tried. When a file is found
nowhere, the error lists every location that was checked.

## Include lookup

Covered on the [`$include`](include) page - the order differs, because an include
path is resolved against the file it is written in before anything else.

## Relative directories

A relative directory is resolved when the command is read, so the entry means one
fixed place afterwards. Which base it resolves against differs:

| Command | A relative dir is relative to |
|---|---|
| `$addsearchdir` | The root script's directory. |
| `$addincludesearchdir` | The file the command is written in. |

> [!IMPORTANT]
> That difference matters in an included prefab. An `$addincludesearchdir` there
> is relative to the prefab, while an `$addsearchdir` in the same file is still
> relative to the root script - matching where each kind of path is looked up
> from.

> [!IMPORTANT]
> Only directories registered **above** a reference can serve it. Both lists are
> built as the script is read, so a search dir written after the `$rendermesh` or
> `$include` that needs it does nothing.

The command-line forms `-filesearchdir` and `-includesearchdir` are searched
after everything the script registered, so a script's own directories always win.
