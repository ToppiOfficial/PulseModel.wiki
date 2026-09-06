# $meshsortorder

`$meshsortorder` sets the
order the model's meshes are drawn in, listed by material.

Use it to adjust overlapping translucent surfaces, such as hair, eyelashes,
or a visor. The order is fixed for the model; it does not change with the view.

## Syntax

```
$meshsortorder {
    <material>
    <material>
    ...
}
```

Materials are named the way they are in your `$cdmaterials` folder. Any path and
file extension is ignored, so `hair`, `hair.vmt` and `models/char/hair.vmt` all
match the same material, and the match is case-insensitive.

Meshes are drawn **in the order listed**: the first material is drawn first
and the last is drawn last. This affects how translucent surfaces overlap.

Materials you do not list are drawn **before** every listed one, keeping the
order they already had. So a block only needs to name the surfaces whose layering
actually matters.

## Example

```
$meshsortorder {
    body
    eyeball
    eyelash
    hair
}
```

Unlisted materials draw first, followed by the body, eyeballs, eyelashes, and
hair. Check the result from several viewing angles.

A material name that matches nothing on any mesh prints a warning and orders
nothing. That catches the usual cause of "my layering did not work" - a
misspelled or renamed material.

## Effect on body part indices

The command also reorders body parts. Each body part is ordered by the
last-drawn material it contains.

> [!CAUTION]
> This changes the index that `SetBodygroup`'s **first** argument takes. When the
> re-sort moves anything, the compiler prints the old and new index for every
> body part - any game code using hardcoded body part indices has to be updated
> to match.

The choices inside a body part are never touched, so the second argument to
`SetBodygroup` keeps working as written.
