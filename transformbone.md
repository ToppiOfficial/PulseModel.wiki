# $transformbone

> [!CAUTION]
> **Obsolete.** `$transformbone` and the `ignoretransformbone` clip option are no
> longer accepted - either one is a compile error. Use
> [`$realignbone`](realignbone) for the bind-pose edit and
> [`$shiftweights`](rendermesh#weights) inside a `$meshedit` block for the
> re-skinning.

`$transformbone` moved or rotated a bone's bind pose and could re-skin the mesh
around the edit in the same line. Those two jobs are now separate commands: the
bone frame is edited by `$realignbone`, and the weights by the render mesh that
owns them.

## Replacements

| `$transformbone` | Replacement |
|---|---|
| `angles <p> <y> <r>` | `$realignbone <bone> angles <p> <y> <r>` |
| `position <x> <y> <z>` | `$realignbone <bone> origin <x> <y> <z>` |
| `worldangles` / `worldposition` | `worldaxes` on `$realignbone` - one switch for both |
| `transformchildren` | `affectchildren` on `$realignbone` |
| `ignoreanimation` | `ignoreanimation` on `$realignbone` |
| `transformweights <residualbone>` / `offset` | `$shiftweights <bone> <x y z> <p y r> <residualbone>` in the render mesh's `$meshedit` block |
| `transformverts`, `ignorehitbox` | No equivalent |
| `ignoretransformbone` (clip option) | No equivalent - use `ignoreanimation` on the edit |

`$shiftweights` is not a one-to-one copy of `transformweights`: it has no
`factor` or `smoothing`, and describes the ramp as a direction and length from
the bone's origin with a linear blend. Retune the values rather than copying
them over.

## Example

```
$transformbone "ValveBiped.Bip01_L_UpperArm" angles 0 0 -15 transformchildren
```

becomes

```
$realignbone "ValveBiped.Bip01_L_UpperArm" angles 0 0 -15 affectchildren
```

and a weight ramp from the elbow onto the upper arm is written on the render
mesh:

```
$rendermesh body "meshes/body.dmx" {
    $meshedit {
        $shiftweights "ValveBiped.Bip01_L_Forearm" 6 0 0 0 0 0 "ValveBiped.Bip01_L_UpperArm"
    }
}
```

The `transformbone` option inside `$animation` and `$sequence` - a per-clip bone
offset with `origin` and `angles` - is a different command and is unaffected.
