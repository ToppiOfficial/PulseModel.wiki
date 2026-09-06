# Eyes

`$eyeposition`, `$eyeball` and `$eyelid` set up a character's eyes: where the character looks from,
the spheres the engine rotates to look at things, and the eyelid shapes that
follow them.

`$eyeball` declares one eye - where it sits, how big it is, and which material
draws it. `$eyelid` connects a lid's three morph poses to that eye, so the lid
tracks the eyeball as it moves instead of sitting still. `$eyeposition` sets the
point the engine treats as the character's viewpoint.

All three are written at the top level of the script. Unlike most commands their
**order matters**: an `$eyeball` has to be declared before the `$eyelid` that
names it.

---

## $eyeposition

```
$eyeposition <x> <y> <z> [autoheight]
```

The model's ideal eye point: where the engine considers the character to be
looking from, and what tools use as the view origin. It is what NPCs aim their
gaze from and what decides whether something is in front of the character's face.

`autoheight` works out the height for you from the `$eyeball` lines - the eyes'
average height above the origin - and treats the Z you wrote as an offset from
that. It is the easy way to get a correct eye point without measuring the head:

```
$eyeposition 0 0 0 autoheight
```

Write an explicit position instead when the eye point should not sit at the eyes
themselves, or when the model has no `$eyeball` at all.

> [!IMPORTANT]
> `autoheight` needs at least one `$eyeball`; without one it is a compile error.

A model with eyeballs and no `$eyeposition` puts the engine's eye point at the
model origin - usually on the floor, between the feet. The compiler warns when
it sees that, because an unwritten `$eyeposition` is indistinguishable from one
written as `0 0 0`.

---

## $eyeball

```
$eyeball <name> bone <bone> origin <x> <y> <z> material <material>
         [diameter <d>] [angle <degrees>] [pupilscale <s>] [center]
```

| Option | Meaning |
|---|---|
| `bone <bone>` | The bone the eye is attached to. |
| `origin <x> <y> <z>` | Where the centre of the eyeball sits. |
| `material <material>` | The material that draws this eye. It is matched by name against the meshes, and that is how the compiler finds the eye's geometry. |
| `diameter <d>` | The eyeball's size. |
| `angle <degrees>` | How far the eye is turned outward from straight ahead. |
| `pupilscale <s>` | Scales the iris within the eye texture. |
| `center` | Place the eye at the centre of the material's own geometry, making `origin` an offset from that point rather than an absolute position. |

`bone`, `material` and a position are required - `origin`, or `center` on its own.
Options run to the next `$command`, so a long line can be wrapped and indented.

```
$eyeball "eye_right" bone "ValveBiped.Bip01_Head1" origin -1.2 3.4 65.1
    material "eyeball_r" diameter 1.05 angle 2 pupilscale 1

$eyeball "eye_left" bone "ValveBiped.Bip01_Head1" origin 1.2 3.4 65.1
    material "eyeball_l" diameter 1.05 angle 2 pupilscale 1
```

> [!IMPORTANT]
> `bone` is the **head** bone, not a dedicated eye bone. The engine rotates the
> eye geometry itself from that bone; giving it an eye bone that already moves
> with the eye produces an eye that swims or does not track at all.

A material that matches no mesh in the model is a compile error, so a renamed or
mistyped eye material cannot pass silently.

`center` is the easier form when you do not have exact coordinates: the eye is
placed at the middle of the geometry the material covers, and `origin` becomes a
small nudge from there.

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

Describes one lid - upper or lower - by three poses and the eye positions they
correspond to. As the eye looks up and down, the engine blends between them so
the lid follows the pupil.

| Slot | The pose where the lid is |
|---|---|
| `lowerer` | Pulled down. |
| `neutral` | At rest. |
| `raiser` | Pulled up. |

Each slot names a **delta state** (a morph from the mesh source) and a `target`:
the height the eye is looking at when that pose applies. All three slots are
required. Writing `-` instead of a name means that pose has no geometry of its
own.

`split <distance>` masks a pose to one side of the model's midline, so a single
delta that moves both lids can serve one eye per line. The sign picks the side
and the size sets how wide the blend is across the middle. Leave it out when the
deltas were authored per side, which is the usual case for DMX.

### Two forms

These examples use the eyes declared above, with a radius of `0.525`. The
morph names must match your source mesh; adjust the targets to your lid poses.
Use either the paired form or the per-eye form for a given lid.

**Both eyes at once** - one line covers the pair:

```
$eyelid upper lowerer "lid_lo" -0.45 neutral "lid_neutral" 0 raiser "lid_up" 0.3
        righteyeball "eye_right" lefteyeball "eye_left"
```

**One eye per line** - needs `flexdesc` to name the lid's own control:

```
$eyelid upper flexdesc "upper_r" lowerer "lid_lo_r" -0.45 neutral "lid_n_r" 0
        raiser "lid_up_r" 0.3 eyeball "eye_right"
```

The paired form names its controls after the lid type (`upper_right`,
`upper_left` and their `_lowerer` / `_neutral` / `_raiser` variants); the per-eye
form uses the `flexdesc` name you give. `flexdesc` belongs only to the per-eye
form, and the two forms cannot be mixed on one line.

> [!IMPORTANT]
> A `target` further from centre than the eyeball's radius is a compile error.
> The targets are positions on the eye, so they cannot sit outside it - if they
> are rejected, check the `diameter` on the `$eyeball` first.

The delta names are resolved against whichever mesh actually carries them, so
the three poses of one lid do not have to live in the same mesh. A name no mesh
carries is a compile error.
