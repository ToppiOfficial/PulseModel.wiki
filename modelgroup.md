# $modelgroup

`$modelgroup` declares one body part and the meshes it can draw, replacing stock
`$body`, `$model` and `$bodygroup` (still accepted). Each mesh reference is a
[`$rendermesh`](rendermesh) name or a source filename.

An inline group is a fixed part that is always drawn. A block group is a
switchable bodygroup.

There is no need to split a model into several body parts to stay under the 65K
vertex limit per body - oversized meshes are split automatically. For
translucency draw order use [`$meshsortorder`](meshsortorder), not separate body
parts.

## Syntax

```
$modelgroup <name> <mesh-reference> ... [name <display>]

$modelgroup <name> {
    blank
    studio [<display>] <mesh-reference> ... [name <display>]
    ...
}
```

Each `studio` line is one choice, in order; `blank` draws nothing and needs the
`{ }` form. Several meshes on one line are drawn as one model.

## Example

```
$rendermesh body    "meshes/body.dmx"
$rendermesh head    "meshes/head.dmx"
$rendermesh cap     "meshes/cap.dmx"
$rendermesh helmet  "meshes/helmet.dmx"
$rendermesh visor   "meshes/visor.dmx"

$modelgroup base body head

$modelgroup headwear {
    blank
    studio cap
    studio helmet
    studio helmet visor name "helmet_full"
}
```

## Direct source files

A direct filename must include `.smd`, `.dmx` or `.fbx` (case-insensitive); a
plain name is always a `$rendermesh` reference. Files use the normal
[search directories](search-dirs). Named meshes and files of any supported
format can be mixed on one line.

```
$modelgroup "body" "meshes/body.dmx"

$modelgroup headwear {
    blank
    studio "meshes/cap.smd" name "cap"
    studio helmet "meshes/visor.dmx" name "helmet_full"
}
```

- **No editing block.** `$exceptionlist`, `$skinnedbonecull`, `$meshedit`,
  `$decimate`, `$nomorph`, `$vta` and `$vca` need a `$rendermesh`. Model-wide
  commands and LOD options still apply.
- **Private source.** Each direct reference loads its own copy, like an unedited
  `$rendermesh`, and never shares edits with another declaration of that file.
- **No alias.** Commands that take a `$rendermesh` name, such as
  `$physicsshape fromrendermesh`, still need one. A token matching a declared
  alias is read as the alias.
- **Morphs only.** The flex rig still comes from `$datamodelflexes`; an SMD that
  needs VTA/VCA morphs must use `$rendermesh`.

## Choice names

A choice's display name comes from, in order:

1. `name <display>`, anywhere on the line.
2. A leading word on a `studio` line that is neither a `$rendermesh` name nor a
   source filename.
3. Otherwise the mesh references joined with `_`.

```
studio helmet_visor helmet      -> "helmet_visor"  (leading word)
studio helmet visor name "full" -> "full"
studio helmet visor             -> "helmet_visor"  (joined)
```

Generated names are lowercased, with any character other than a letter, digit,
`_` or `-` turned into `_`. An inline group's choice defaults to the group name.
Explicit names are kept as written.

> [!IMPORTANT]
> A display name that matches a `$rendermesh` name or looks like a filename must
> use `name <display>`, or it is read as another mesh.

> [!WARNING]
> A choice name longer than 63 characters is truncated. The compiler warns with
> the line.

## Ordering

`$modelgroup` order is the body part index (`SetBodygroup`'s first argument);
`studio` line order is the choice index.

> [!CAUTION]
> [`$meshsortorder`](meshsortorder) can re-sort body parts. The compiler then
> prints the old -> new index mapping; hardcoded `SetBodygroup` indices must be
> updated.

## Merging meshes on one line

Morphs with the same name across merged meshes move together.

> [!WARNING]
> Only merge meshes rigged to the same skeleton. If two parts have different
> bind transforms for the same bone name, the first wins and the other deforms
> incorrectly.

## Errors

- Two `$modelgroup` blocks sharing a name.
- A reference that is neither a declared `$rendermesh` nor a `.smd`, `.dmx` or
  `.fbx` filename.
- A direct file that cannot be found or loaded.
- The same alias or filename twice on one `studio` line.
- A `studio` line with no mesh reference.
- Naming one choice twice.
