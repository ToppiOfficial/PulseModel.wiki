# $modelgroup

`$modelgroup` declares one body part of the model and the meshes it can draw,
folding stock QC's `$body`, `$model` and `$bodygroup` into a single command.
Those legacy studiomdl commands are still accepted, each with its own syntax;
`$modelgroup` is PulseModel's unified form. Each mesh reference can be a declared
[`$rendermesh`](rendermesh) name or an explicit source filename.

A group written inline is a fixed part that is always drawn. A group written as
a block is a switchable bodygroup, selectable in-game with `SetBodygroup` or from
the bodygroup dropdown in SFM and HLMV.

## Body limits and transparency

You do not need to split a model across multiple single-choice `$modelgroup`
declarations to work around StudioMDL's 65K vertex limit per body. `mdlcompiler` handles the necessary
splitting automatically.

For transparency draw order, use [`$meshsortorder`](meshsortorder) to order meshes
by material instead of splitting the model into separate body parts. This order
is fixed and does not change with the viewing angle.

## Syntax

```
$modelgroup <name> <mesh-reference> ... [name <display>]

$modelgroup <name> {
    blank
    mesh [<display>] <mesh-reference> ... [name <display>]
    ...
}
```

`studio` is accepted in place of `mesh`. Each `mesh` line is one selectable
choice, in the order written; `blank` is a choice that draws nothing. Listing
several render meshes on one line draws them as a single model, so meshes can be
mixed and matched without exporting a combined file per combination.

`blank` needs the `{ }` form - a single-choice inline part with nothing to draw
is meaningless and is rejected.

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
    mesh cap
    mesh helmet
    mesh helmet visor name "helmet_full"
}
```

This draws the body and head as one permanent model, and adds a `headwear`
bodygroup with four choices: nothing, a cap, a helmet, and the helmet with its
visor drawn as one model.

## Direct source files

Direct filenames must include `.smd`, `.dmx`, or `.fbx` (case-insensitive).
A plain name is a `$rendermesh` reference; the compiler does not guess a file
extension here. Files use the normal [source search directories](search-dirs).

```text
$modelgroup "body" "meshes/body.dmx"

$modelgroup headwear {
    blank
    mesh "meshes/cap.smd" name "cap"
    mesh "meshes/helmet.fbx" name "helmet"
}
```

You can mix named render meshes and direct files, including different supported
formats, in one choice:

```text
$rendermesh helmet "meshes/helmet.fbx" {
    $meshedit {
        $selectnone
        $selectmaterial contains "proxy"
        $deleteselection faces
    }
}
$modelgroup headwear {
    blank
    mesh helmet "meshes/visor.dmx" name "helmet_full"
}
```

### Caveats

- **No per-mesh editing or filtering block.** Direct files cannot use
  `$exceptionlist`, `$skinnedbonecull`, `$meshedit`, `$decimate`, `$nomorph` / `$nofacial`, `$vta`, or `$vca` options. Declare a `$rendermesh`
  when you need these. Model-wide commands and LOD options still apply normally.
- **The source loads as a private render mesh.** Geometry, bones and available
  morph shapes are read, just as with an unedited `$rendermesh`. Each direct
  reference gets its own source, separate from named render meshes, animation
  loads and other direct references. It neither edits the file on disk nor
  inherits edits from another declaration using that file.
- **No named alias is created.** Commands that require a `$rendermesh` name,
  such as `$physicsshape fromrendermesh`, still need a declared `$rendermesh`.
  If a token already matches a declared alias, that alias takes precedence.
- **Morph shapes are not a flex rig.** Use `$datamodelflexes` for the DMX flex
  rig and `$datamodeljoints` for DMX bone markup as usual. An SMD needing external
  VTA/VCA morphs must use `$rendermesh` to attach them.
- **Merging rules still apply.** Files listed together form one choice;
  different formats do not remove the shared-skeleton requirement below.

## Choice names

The name shown in SFM for each choice comes from, in order:

1. `name <display>`, written anywhere on the line.
2. A leading word on a `mesh` line that is neither a `$rendermesh` name nor a supported source filename.
3. Otherwise the mesh references (aliases or filenames) joined with `_`.

```
mesh helmet_visor helmet      -> "helmet_visor"  (leading word)
mesh helmet visor name "full" -> "full"
mesh helmet visor             -> "helmet_visor"  (joined)
```

Automatically generated names are lowercased, and any character that is not a letter, digit, `_` or `-`
becomes `_`. An inline group's single choice defaults to the group name.
Explicit display names are kept as written. Use `name <display>` to avoid a
generated name containing a source path and extension.

> [!IMPORTANT]
> A display name that matches a `$rendermesh` name or looks like a supported filename must use
> `name <display>`, otherwise it is read as another mesh to draw.

> [!WARNING]
> A choice name longer than 63 characters is truncated in the compiled model.
> The compiler warns and gives the line; shorten it with `name <display>`.

## Ordering

The order of the `$modelgroup` commands is the body part index that
`SetBodygroup`'s first argument takes, and the order of `mesh` lines inside a
group is the choice index. Reordering the script reorders both.

> [!CAUTION]
> [`$meshsortorder`](meshsortorder) re-sorts body parts to control draw order. When it does, the
> compiler prints the old -> new index mapping - any code calling `SetBodygroup`
> with hardcoded indices has to be updated to match.

## Merging meshes on one line

`mesh a b c` combines those render meshes into one selectable model. Morphs
with the same name affect all merged parts together.

> [!WARNING]
> Only merge meshes rigged to the same skeleton. If two parts were exported
> against different bind transforms for the same bone name, the first one wins
> and the other deforms incorrectly.

## Errors

These fail the compile rather than being silently accepted:

- Two `$modelgroup` blocks sharing a name.
- A mesh reference that is neither a declared `$rendermesh` nor an explicit `.smd`, `.dmx`, or `.fbx` filename.
- A direct file that cannot be found or loaded.
- The same render-mesh alias or identical direct filename listed twice on one `mesh` line.
- A `mesh` line with no valid mesh reference on it.
- Naming one choice twice.
