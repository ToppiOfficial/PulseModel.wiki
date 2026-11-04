# Eyes

`$eyeposition`, `$eyeball` and `$eyelid`. All are top-level, and **order
matters**: an `$eyeball` must be declared before the `$eyelid` that names it.

---

## $eyeposition

```
$eyeposition <x> <y> <z> [autoheight]
```

`autoheight` takes the height from the average of the `$eyeball` lines and
treats the written Z as an offset from it. It needs at least one `$eyeball`, or
the compile fails.

```
$eyeposition 0 0 0 autoheight
```

A model with eyeballs and no `$eyeposition` gets its eye point at the origin;
the compiler warns.

---

## $eyeball

```
$eyeball <name> bone <bone> origin <x> <y> <z> material <material>
         [diameter <d>] [angle <degrees>] [pupilscale <s>] [center]
```

| Option | Meaning |
|---|---|
| `bone <bone>` | The bone the eye is attached to. |
| `origin <x> <y> <z>` | Eyeball centre. |
| `material <material>` | The eye material; the eye's geometry is found by this name. |
| `diameter <d>` | Eyeball size. |
| `angle <degrees>` | Outward turn from straight ahead. |
| `pupilscale <s>` | Iris scale within the texture. |
| `center` | Place the eye at the centre of the material's geometry; `origin` becomes an offset from there. |

`bone`, `material` and a position (`origin`, or `center` alone) are required.
Options run to the next `$command`, so the line may wrap. A material that matches
no mesh is a compile error.

```
$eyeball "eye_right" bone "ValveBiped.Bip01_Head1" origin -1.2 3.4 65.1
    material "eyeball_r" diameter 1.05 angle 2 pupilscale 1

$eyeball "eye_left" bone "ValveBiped.Bip01_Head1" origin 1.2 3.4 65.1
    material "eyeball_l" diameter 1.05 angle 2 pupilscale 1
```

> [!IMPORTANT]
> `bone` is the **head** bone. An eye bone that already moves with the eye makes
> the eye swim or stop tracking.

---

## $eyelid

```
$eyelid <upper|lower>
        lowerer <delta> <target>
        neutral <delta> <target>
        raiser  <delta> <target>
        [split <distance>]
        (righteyeball <name> lefteyeball <name> | flexdesc <name> eyeball <name>)
```

All three slots are required; each names a delta state and the eye height it
applies at. `-` instead of a name means the pose has no geometry.

`split <distance>` masks a pose to one side of the midline: the sign picks the
side, the size sets the blend width. Leave it out for per-side deltas.

Paired form, one line for both eyes:

```
$eyelid upper lowerer "lid_lo" -0.45 neutral "lid_neutral" 0 raiser "lid_up" 0.3
        righteyeball "eye_right" lefteyeball "eye_left"
```

Per-eye form, with `flexdesc` naming the lid control:

```
$eyelid upper flexdesc "upper_r" lowerer "lid_lo_r" -0.45 neutral "lid_n_r" 0
        raiser "lid_up_r" 0.3 eyeball "eye_right"
```

The paired form names its controls after the lid type (`upper_right`,
`upper_left` and their `_lowerer` / `_neutral` / `_raiser` variants). The two
forms cannot be mixed on one line.

> [!IMPORTANT]
> A `target` further from centre than the eyeball's radius is a compile error -
> check the `$eyeball` `diameter` first.

Deltas resolve against whichever mesh carries them, so one lid's poses may span
meshes. A delta no mesh carries is a compile error.
