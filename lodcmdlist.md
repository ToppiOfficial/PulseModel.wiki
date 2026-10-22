# $lodcmdlist

`$lodcmdlist` names a reusable set of [`$lod`](lod) options. A `$lod` or
`$shadowlod` block pulls the set in with `lodcmdlist <name>`, which reads exactly
as if its options had been written inline at that point.

## Syntax

```
$lodcmdlist <name> {
    <$lod options>
}
```

Inside a `$lod` or `$shadowlod` block:

```
lodcmdlist <name>
```

The body takes any option a `$lod` block accepts. Names are case-insensitive and
must be unique; a second `$lodcmdlist` with the same name is an error. A list
must be declared before the first block that uses it, and it cannot contain
`lodcmdlist` itself.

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

$lod 45 {
    decimateallmodel 0.2
    lodcmdlist "lowbones"
    nomorphs
}

$shadowlod {
    lodcmdlist "lowbones"
    replacemodel body body_shadow
}
```

All three LODs collapse the same bones without repeating the list.

## Behavior

The list's options are checked when a block uses it, not when it is declared, so
an error inside the body is reported at the use site. A list that is never used
is never checked. A `$include` inside the body is resolved at each use.

A block may use several lists, and may use one list more than once. Options that
hold a single value per LOD (`decimateallmodel`, `nomorphs` / `facial`) take
whichever setting comes last, so an inline option after `lodcmdlist` overrides
the list's.

Options are applied the same way they would be inline: `use_shadowlod_materials`
from a list still only takes effect inside `$shadowlod`, and `facial` cannot turn
facial animation back on for the shadow LOD.
