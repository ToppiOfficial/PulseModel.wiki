# $culljigglebones

```
$culljigglebones
```

Drops every `$jigglebone` whose bone, and every bone below it, has no vertex
weights. Position in the script does not matter.

```
$jigglebone "hair_01" {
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

If only `hair_01` carries weights, `hair_02_end` loses its jiggle and
the compile prints `Culling unskinned jigglebone "hair_02_end"`.

Weights on any descendant keep a chain root's jiggle. Only vertex weights count -
an attachment, hitbox or physics body does not.

Only the jiggle is removed. The bone then goes through
[`$bonecullmethod`](cull-methods#bonecullmethod) like any other: under
`aggressive` it collapses unless something else keeps it; under `none` it stays
but no longer jiggles.
