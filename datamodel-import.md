# $datamodeljoints and $datamodelflexes

`$datamodeljoints` and `$datamodelflexes` pull rig markup out of a DMX instead of hand-writing it in
the script: jigglebones, procedural bones, hitboxes and attachments from
`$datamodeljoints`, and the face rig - controllers, correctives, dominators and
rules - from `$datamodelflexes`.

`$rendermesh` deliberately imports **geometry, bones and raw morph deltas only**.
Everything the modelling tool authored around that comes in through these two
commands, or not at all.

The file they read does not have to be the model's own mesh - it is read purely
for its rig, so one character's markup or face rig can be lifted onto another.

In practice most DMX exporters never write these sections, so there is usually
nothing for these commands to import. They are useful in two cases: a DMX
authored as keyvalues2 with the rig sections written by hand, or one exported
from **PulseSrcOps** - a fork of Blender Source Tools that can write them.
Against an ordinary binary DMX out of a stock exporter, expect these commands
to find nothing.

## Syntax

```
$datamodeljoints <file> [jigglebones] [proceduralbones] [hitboxes] [attachments]
{
    $proceduralbones
    {
        settriggeraoi <bone> <degrees> frame <n> | framerange <min> <max>
        removetrigger <bone> frame <n> | framerange <min> <max>
    }
}

$datamodelflexes <file> [flexcontroller] [flexcorrective] [flexdominator] [flexrule]
```

The keywords select what to import. Listing none imports everything the file has.
The `.dmx` extension may be left off.

Neither command builds skeleton or geometry, and neither adds materials - the DMX
is opened for its rig and nothing else.

```
$datamodeljoints "meshes/character.dmx"
$datamodeljoints "meshes/other_character.dmx" attachments
$datamodelflexes "meshes/face.dmx" flexcontroller flexcorrective
```

## $datamodeljoints

| Keyword | Imports |
|---|---|
| `jigglebones` | Jiggle bone setups. |
| `proceduralbones` | Procedural bone helpers, the equivalent of `$driverbone`/`$driveraimat`. |
| `hitboxes` | Hitbox sets. |
| `attachments` | Attachment points. |

Imported jigglebones, procedural bones, and attachments are dropped if their
bone is missing from the compiled skeleton. Imported hitboxes instead cause a
compile error when their bone is missing.

> [!IMPORTANT]
> Imported hitboxes are all-or-nothing, and script order decides. If any hitbox
> set already exists at that point - an `$hboxset` above the line, or an earlier
> `$datamodeljoints` - the whole imported list is dropped with a warning. An
> `$hboxset` written *below* the import is not blocked by it, and the model ends
> up with both.

An imported set keeps the name it has in the DMX. `$renamehboxset` works on it
like any other set, as long as the rename is written below the
`$datamodeljoints` that brought it in:

```
$datamodeljoints "meshes/character.dmx" hitboxes
$renamehboxset "default" "standing"
```

Imported attachments land after every attachment written in the script. Use
[`$declareattachment`](attachment) to pin one to a specific index.

### $proceduralbones

The optional block after `$datamodeljoints` edits the triggers of the procedural
bones that line imported.

| Option | Effect |
|---|---|
| `settriggeraoi <bone> <degrees>` | Sets the angle of influence of the selected triggers. The angle must be greater than 0. |
| `removetrigger <bone>` | Drops the selected triggers from the bone. |

Each option selects triggers with `frame <n>`, or with `framerange <min> <max>` (both ends included).
Trigger numbers start at 0 and follow the trigger order in the DMX. Removed triggers do not
renumber the rest, so every line refers to the file's original order.

The bone must be a procedural bone imported by the same `$datamodeljoints` line,
and every selected trigger must exist in the file. If a trigger is set twice, the
first `settriggeraoi` wins and the later one is skipped with a warning. Removing
every trigger of a bone is a compile error.

```
$datamodeljoints "meshes/character.dmx" proceduralbones
{
    $proceduralbones
    {
        settriggeraoi "forearm_twist" 45 framerange 0 2
        removetrigger "forearm_twist" frame 3
    }
}
```

The first three triggers of `forearm_twist` get a 45 degree angle of influence,
and the fourth trigger is dropped.

## $datamodelflexes

| Keyword | Imports |
|---|---|
| `flexcontroller` | The face's sliders. |
| `flexcorrective` | Combination correctives - shapes that fire when several controls are up. |
| `flexdominator` | Domination rules, which suppress a shape as other controls rise. |
| `flexrule` | The expressions driving each morph. |

This imports the control layer only. The morphs themselves - the delta shapes
and their wrinkle data - come from the mesh through `$rendermesh`, and are
unaffected by whether `$datamodelflexes` is used at all. What is imported here
is what drives them.

The categories depend on each other, so some combinations are rejected outright:

- `flexcorrective` requires `flexcontroller` - a corrective reads the controllers
  it combines.
- `flexdominator` requires `flexcorrective` - a domination is a tail on a
  corrective's rule.

Several `$datamodelflexes` lines merge. A controller a previous line already
brought in is reused rather than duplicated, so importing two files that share
control names produces one set of sliders.

Whatever comes in this way needs no hand-written equivalent: a rig imported with
`flexcorrective` already has its correctives, and adding `$flexcorrective` lines
for the same morphs does nothing, since the first rule on a morph wins.

## Duplicates

First definition wins. Anything already defined in the script - or by an earlier
`$datamodel*` line - is kept, and the later one is discarded.

Hitbox sets use the all-or-nothing import rules described above.
