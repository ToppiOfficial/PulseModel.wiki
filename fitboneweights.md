# $fitboneweights

```
$fitboneweights [poses]
```

Vertices with more than three bone influences keep their three largest bones, but
the weights are re-solved instead of rescaled. They stay non-negative and sum to
1, and are fitted so the skinned position and normal match the full-weight skin
over `poses` random poses (default 2048, range 0 to 4096). Vertices with three or
fewer influences are untouched.

On by default. `$fitboneweights 0` keeps the three largest weights. `$staticprop`
and `$simpleprop` models skip it.

`-fitboneweights [poses]` on the command line overrides the script; a bare switch
uses the default.

## Poses

Every bone is rotated at random, about 8 degrees per axis on top of its parent's
rotation. The poses use a fixed seed and ignore the model's animations, so a model
and pose count always compile to the same weights.

Bones the engine translates are moved too: `$driverbone` helpers whose triggers
shift position, and `$jigglebone`s with `has_base_spring` or `boing`, capped at 1
unit and inside the base limits. Other jigglebones and rotation-only procedural
bones are posed by rotation alone.

> [!NOTE]
> Weights on affected vertices differ from studiomdl. Under extreme poses (around
> 90 degrees on every bone at once) normals can end up slightly worse than with the
> top three weights.
