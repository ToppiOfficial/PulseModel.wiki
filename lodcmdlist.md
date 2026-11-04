# $lodcmdlist

`$lodcmdlist` names a reusable set of [`$lod`](lod) options. `lodcmdlist <name>`
inside a `$lod` or `$shadowlod` block reads as if the options were written
inline there.

## Syntax

```
$lodcmdlist <name> {
    <$lod options>
}
```

Names are case-insensitive and unique. A list must be declared before its first
use and cannot contain `lodcmdlist`.

## Example

```
$lodcmdlist "lowbones" {
    collapsejigglebones
    collapseproceduralbones
    bonetreecollapse "ValveBiped.Bip01_L_Finger0"
    bonetreecollapse "ValveBiped.Bip01_R_Finger0"
}

$lod 20 {
    decimateallmodel 0.5
    lodcmdlist "lowbones"
}

$shadowlod {
    lodcmdlist "lowbones"
    replacemodel body body_shadow
}
```

## Behavior

Options are checked at each use, not at declaration, so errors report at the
use site and an unused list is never checked. A `$include` in the body resolves
at each use.

A block may use several lists, or one list more than once. Single-value options
(`decimateallmodel`, `nomorphs` / `facial`) take the last setting, so an inline
option after `lodcmdlist` overrides the list. `use_shadowlod_materials` still
only applies in `$shadowlod`, and `facial` cannot re-enable facial animation on
the shadow LOD.
