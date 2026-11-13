# $fitboneweights [experimental]

```
$fitboneweights [poses]
```

Vertices with more than three bone influences are reduced to three by re-solving
the weights, instead of keeping the three largest and rescaling them. The bones
kept are the same three; only their weights change. The new weights are
non-negative, sum to 1, and are chosen to match the full-weight skin over
`poses` random poses (default 256, range 1 to 4096). Vertices with three or
fewer influences are untouched, and the file format is unchanged.

```
$modelname "characters/example.mdl"
$fitboneweights
```

`-fitboneweights [poses]` on the command line does the same and overrides the
script's pose count. A bare switch uses the default.

## Poses

Every bone is rotated at random, about 8 degrees deviation per axis, each on top
of its parent's rotation, so deep chains swing further at the tip. The poses use
a fixed seed and do not come from the model's animations, so a given model and
pose count always compile to the same weights.

Bones the engine translates are also moved: a `$driverbone` helper whose
triggers shift its position, and a `$jigglebone` with `has_base_spring` or
`boing`. Base-spring offsets stay inside the bone's base limits and every
nudge is capped at 1 unit. Plain `is_flexible` and `is_rigid` jigglebones and
rotation-only procedural bones are posed by rotation alone.

More poses only reduce sampling noise; compile time barely moves, since the
pose sums are tabulated once per bone pair.

> [!NOTE]
> Weights on affected vertices differ from studiomdl. The fit minimizes
> position error only, so normals are not optimized directly.
