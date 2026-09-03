# $meshsortorder

`$meshsortorder` is a .pulseqc command available in **PulseModel**. It sets the
order the model's meshes are drawn in, listed by material.

The engine draws a model's meshes in the order they appear in the file and never
sorts them itself, so this is the only handle on which translucent surface ends
up on top of which. It is what fixes hair drawing behind a face, a visor drawing
under the glass it should cover, or an eyelash vanishing into an eyeball.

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

Meshes are drawn **in the order listed**: the first material in the block is
drawn first, the last is drawn last and therefore ends up on top.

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

Everything not named draws first, then the body, then the eyeballs, then the
lashes over them, and the hair last of all.

> [!NOTE]
> A material name that matches nothing on any mesh prints a warning and orders
> nothing. That catches the usual cause of "my layering did not work" - a
> misspelled or renamed material.

## Effect on body part indices

Ordering applies to whole body parts as well as to the meshes inside them,
because the renderer's outer loop is the body part list. A body part is ranked by
the last-drawn material it contains, and the parts are re-sorted to match.

> [!CAUTION]
> This changes the index that `SetBodygroup`'s **first** argument takes. When the
> re-sort moves anything, the compiler prints the old and new index for every
> body part - any game code using hardcoded body part indices has to be updated
> to match.

The choices inside a body part are never touched, so the second argument to
`SetBodygroup` keeps working as written.
