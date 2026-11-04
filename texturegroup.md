# $texturegroup

PulseModel adds a `$set` form alongside the stock positional rows: each line
names one swap, so a skin lists only what changes.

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

Skin 0 is the model as built and is never written. The first `$set` is skin 1,
and further `$texturegroup` blocks keep adding skins. Unmentioned materials stay
as in skin 0; line order inside a `$set` does not matter. Names ignore path and
extension and match case-insensitively.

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

## Notes

Replacing a material the model does not use is a compile error naming the set.

> [!IMPORTANT]
> A replacement must resolve through the model's `$cdmaterials` folders like any
> other material.

Replacement-only materials are kept, not culled as unused.

The stock form is also accepted:

```
$texturegroup skinfamilies {
    { "body_blue" "trim_blue" }
    { "body_red"  "trim_red"  }
}
```
