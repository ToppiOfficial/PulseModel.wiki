# $culljigglebones

`$culljigglebones` drops every `$jigglebone` whose bone deforms nothing. A
jigglebone survives only if its bone, or any bone below it, has vertex weights
in the model's meshes.

## Syntax

```
$culljigglebones
```

Takes no arguments. Position in the script does not matter; it applies to every
`$jigglebone` in the model.

## Example

```
$jigglebone "hair_01" {
    is_flexible {
        length 10
    }
}
$jigglebone "hair_02" {
    is_flexible {
        length 10
    }
}
$jigglebone "hair_02_end" {
    is_flexible {
        length 10
    }
}

$culljigglebones
```

If only `hair_01` and `hair_02` carry weights, the jiggle on `hair_02_end` is
removed and the compile prints `Culling unskinned jigglebone "hair_02_end"`.

## What counts as skinned

Weights on any descendant count. The root of a chain whose own bone is unweighted
keeps its jiggle as long as something further down the chain is weighted, so the
chain still swings.

Only vertex weights count. An attachment, hitbox or physics body on an unweighted
jigglebone does not save the jiggle.

## What happens to the bone

Only the jiggle is removed. The bone then goes through the normal
[`$bonecullmethod`](cull-methods#bonecullmethod) pass like any other bone: under
the default `aggressive` it collapses unless something else keeps it, such as an
attachment, a hitbox, animation or `$donotcollapse`. Under `none` the bone stays
in the skeleton but no longer jiggles.
