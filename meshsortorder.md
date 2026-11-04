# $meshsortorder

`$meshsortorder` fixes the draw order of the model's meshes by material, for
layering overlapping translucent surfaces. The order is static, not
view-dependent.

## Syntax

```
$meshsortorder {
    <material>
    ...
}
```

Names ignore path and extension and match case-insensitively. Meshes draw **in
the order listed**; unlisted materials draw before every listed one, in their
existing order.

## Example

```
$meshsortorder {
    body
    eyeball
    eyelash
    hair
}
```

A name that matches no mesh warns and orders nothing.

## Body part indices

Body parts are reordered too, each by the last-drawn material it contains.

> [!CAUTION]
> This changes `SetBodygroup`'s **first** argument. When anything moves, the
> compiler prints old and new indices for every body part. Choice indices inside
> a body part are never touched.
