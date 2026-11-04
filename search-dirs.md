# $addsearchdir and $addincludesearchdir

Fallback directories, kept as two lists: `$addsearchdir` for **source files**
(meshes, animations, pose files, `.vrd`, `.vta`) and `$addincludesearchdir` for
[`$include`](include) scripts. Stock `$pushd` / `$popd` are also accepted.

## Syntax

```
$addsearchdir <dir>
$addincludesearchdir <dir>
```

Repeatable; searched in registration order.

```
$addsearchdir "../shared/meshes"
$addincludesearchdir "../shared/qci"
```

## Source file lookup

1. Relative to the **root script's** directory.
2. Each `$addsearchdir`, in registration order.
3. Each `-filesearchdir`.

An absolute path is used as-is. A file found nowhere lists every location
checked. Include lookup order is on the [`$include`](include) page.

## Relative directories

Resolved when the command is read.

| Command | A relative dir is relative to |
|---|---|
| `$addsearchdir` | The root script's directory. |
| `$addincludesearchdir` | The file the command is written in. |

> [!IMPORTANT]
> Only directories registered **above** a reference serve it. A search dir
> written after the `$rendermesh` or `$include` that needs it does nothing.

Command-line `-filesearchdir` and `-includesearchdir` are searched after
everything the script registered.
