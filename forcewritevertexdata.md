# $forcewritevertexdata

`$forcewritevertexdata` writes the `.vvd` and `.vtx` files even when the model
has no geometry.

By default, a model with no body parts - an animation-only model, for example -
compiles to a `.mdl` alone, as studiomdl does. With this command, empty
`.vvd`/`.vtx` files are saved next to it.

## Syntax

```
$forcewritevertexdata
```

It takes no arguments. It has no effect on a model that has geometry, since
those files are always written.

The `-forcewritevertexdata` command-line switch does the same thing. It can only
turn the command on, never off.

## Example

```
$modelname "props/logic_anchor.mdl"
$forcewritevertexdata
$sequence idle "anims/idle.smd"
```

This writes `logic_anchor.mdl` with empty `.vvd` and `.vtx` files beside it.

> [!WARNING]
> Source loaded the empty files without problems in testing, but that covers only
> the cases that were tried. Other uses, such as map-placed models or other model
> types, may still reject a model without real geometry. The safest option is to
> skip this command and give the model a single small triangle with a fully
> transparent (0 alpha) material.
