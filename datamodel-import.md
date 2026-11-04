# $datamodeljoints and $datamodelflexes

`$rendermesh` reads only geometry, bones and raw morph deltas. DMX rig markup
comes in through these two commands: jigglebones, procedural bones, hitboxes and
attachments from `$datamodeljoints`; controllers, correctives, dominators and
rules from `$datamodelflexes`.

The file is read only for its rig, so it does not have to be the model's own
mesh. Stock exporters do not write these sections - expect them from hand-written
keyvalues2 or a **PulseSrcOps** export.

## Syntax

```
$datamodeljoints <file> [jigglebones] [proceduralbones] [hitboxes] [attachments]

$datamodelflexes <file> [flexcontroller] [flexcorrective] [flexdominator] [flexrule]
```

No keywords imports everything. The `.dmx` extension may be omitted. Neither
command adds bones, geometry or materials.

```
$datamodeljoints "meshes/character.dmx"
$datamodeljoints "meshes/other_character.dmx" attachments
$datamodelflexes "meshes/face.dmx" flexcontroller flexcorrective
```

## $datamodeljoints

Imported jigglebones, procedural bones and attachments are dropped if their bone
is not in the compiled skeleton; a hitbox on a missing bone is a compile error.

> [!IMPORTANT]
> Imported hitboxes are all-or-nothing. If any set already exists at that line -
> an `$hboxset` above it, or an earlier `$datamodeljoints` - the whole import is
> dropped with a warning. An `$hboxset` *below* the import is not blocked, and
> the model gets both.

An imported set keeps its DMX name; `$renamehboxset` works on it when written
below the import. Imported attachments land after every scripted one - use
[`$declareattachment`](attachment) to pin an index.

## $datamodelflexes

Imports the control layer only; the morphs themselves always come from the mesh.

- `flexcorrective` requires `flexcontroller`.
- `flexdominator` requires `flexcorrective`.

Several lines merge, reusing controllers already imported.

## Duplicates

First definition wins: anything already defined by the script or an earlier
`$datamodel*` line is kept, and the later one is discarded.
