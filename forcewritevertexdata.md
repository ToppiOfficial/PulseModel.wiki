# $forcewritevertexdata

```
$forcewritevertexdata
```

Writes empty `.vvd` and `.vtx` files beside a model with no body parts, which
otherwise compiles to a `.mdl` alone, as in studiomdl. No effect on a model with
geometry. The `-forcewritevertexdata` switch does the same and can only turn it
on.

```
$modelname "props/logic_anchor.mdl"
$forcewritevertexdata
$sequence idle "anims/idle.smd"
```

> [!WARNING]
> Empty vertex files loaded in the cases tested, but other uses, such as
> map-placed models, may still reject a model without real geometry. The safe
> alternative is a single small triangle with a fully transparent material.
