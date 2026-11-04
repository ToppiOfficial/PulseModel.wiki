# $transformbone

> [!CAUTION]
> **Obsolete.** `$transformbone` and the `ignoretransformbone` clip option are a
> compile error. Use [`$realignbone`](realignbone) for the bind-pose edit and
> [`$shiftweights`](rendermesh#weights) in `$meshedit` for the re-skinning.

## Replacements

| `$transformbone` | Replacement |
|---|---|
| `angles <p> <y> <r>` | `$realignbone <bone> angles <p> <y> <r>` |
| `position <x> <y> <z>` | `$realignbone <bone> origin <x> <y> <z>` |
| `worldangles` / `worldposition` | `worldaxes` on `$realignbone` |
| `transformchildren` | `affectchildren` on `$realignbone` |
| `ignoreanimation` | `ignoreanimation` on `$realignbone` |
| `transformweights <residualbone>` / `offset` | `$shiftweights <bone> <x y z> <p y r> <residualbone>` in `$meshedit` |
| `transformverts`, `ignorehitbox` | No equivalent |
| `ignoretransformbone` (clip option) | No equivalent - use `ignoreanimation` on the edit |

`$shiftweights` has no `factor` or `smoothing` and ramps linearly along a
direction from the bone's origin, so retune the values rather than copying them.

```
$transformbone "ValveBiped.Bip01_L_UpperArm" angles 0 0 -15 transformchildren
```

becomes

```
$realignbone "ValveBiped.Bip01_L_UpperArm" angles 0 0 -15 affectchildren
```

The per-clip `transformbone` option inside `$animation` and `$sequence` is a
different command and is unaffected.
