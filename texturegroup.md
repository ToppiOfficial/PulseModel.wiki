# $texturegroup

`$texturegroup` declares
**skins**: alternate sets of materials the same model can be drawn with, switched
in-game with the model's skin number, or from the skin dropdown in SFM and HLMV.

Use it for team colours, damage variants, or a prop that ships in four finishes
off one mesh.

## Syntax

```
$texturegroup {
    $set {
        material <replaced> <replacement>
        ...
    }
    ...
}
```

Each `$set` is one skin. A `material` line names the material to replace and what
to replace it with.

Skin 0 is the model as it was built, so it is never written here. The first
`$set` is skin 1, the second is skin 2, and so on in script order. Writing more
than one `$texturegroup` block just keeps adding skins.

A `$set` only needs to name the materials it actually changes - anything it does
not mention stays as it is in skin 0. The order of the lines inside a `$set` does
not matter.

Material names ignore path and file extension, so `red`, `red.vmt` and
`models/props/red.vmt` all name the same material, and the match is
case-insensitive.

## Example

```
$texturegroup {
    $set {
        material "body_blue" "body_red"
        material "trim_blue" "trim_red"
    }
    $set {
        material "body_blue" "body_green"
    }
}
```

Skin 0 is the blue model, skin 1 swaps the body and trim to red, and skin 2
changes only the body to green while the trim stays blue.

## Notes

Replacing a material the model does not actually use is a compile error naming
the set, so a typo or a renamed material cannot pass silently.

> [!IMPORTANT]
> A replacement is looked up the same way as the material it replaces, so it has
> to live in one of the model's `$cdmaterials` folders. A replacement is not a
> free path to any material on disk.

Materials that only ever appear as a replacement are kept even though no mesh
uses them directly. They will not be dropped as unused.

## Legacy positional format

The stock studiomdl format is also accepted: a full row of materials per group,
paired with row 0 by position, so every row repeats every material in the same
order.

```
$texturegroup skinfamilies {
    { "body_blue" "trim_blue" }
    { "body_red"  "trim_red"  }
    { "body_green" "trim_blue" }
}
```

The `$set` form above is PulseModel's alternative: each line names both sides of
one swap, so a skin lists only what changes and the ordering is irrelevant.
