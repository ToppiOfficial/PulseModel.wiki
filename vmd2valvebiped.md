# vmd2valvebiped

`vmd2valvebiped` is a subtool shipped with **PulseModel** that retargets MikuMikuDance
motion (`.vmd`) onto a ValveBiped skeleton - L4D2 survivors, HL2 characters and
anything rigged to the same bone names. It writes each motion as a DMX animation
clip, and can compile the clips straight into an animation-only `.mdl` + `.ani`.

The target `.mdl` supplies the proportions. It must carry `$ikchain`s ending at
`ValveBiped.Bip01_L_Foot` and `ValveBiped.Bip01_R_Foot`; without both the tool
refuses to run.

It lives in `PulseModel/subtools/`.

## Syntax

```
vmd2valvebiped -vmd <file> [-vmd <file>...] -mdl <file> [options]
```

| Option | |
|---|---|
| `-vmd <file>` | MMD motion to retarget. Repeat it for several clips; every clip goes through the same `-mdl` and `-pmx`. |
| `-mdl <file>` | ValveBiped model giving the proportions and the leg `$ikchain`s. |
| `-pmx <file>` | MMD model the motion was authored for. Its rest pose replaces the built-in standard MMD skeleton. |
| `-armangle <deg>` | Arm droop below horizontal of the built-in MMD rest pose. Default `35`. Ignored with `-pmx`. |
| `-o <file>` | Output `.dmx` for a single `-vmd`. Default: the `.vmd`'s name, beside it. Not allowed with several `-vmd` or with `-compile`. |
| `-compile <name>` | Also build an animation-only model. `<name>` is its `$modelname`. |
| `-srcdir <dir>` | Where `-compile` writes its clips and `.qc`. Default: `<name>_src` beside the first `.vmd`. |
| `-game <dir>` | Mod directory the compiled model installs into, under `<dir>/models`. Default: the first `.vmd`'s folder. |
| `-start <frame>` | First MMD frame. Default `0`. |
| `-end <frame>` | Last MMD frame. Default: the motion's last key. |
| `-walkframe <n>` | Extract root travel as sequence movement (`LX LY`), every `<n>` frames; `0` places walkframes automatically. |
| `-walktolerance <units>` | Tolerance for automatic walkframe placement. Default `4`. |
| `-faceset <name>` | Built-in face map: `auto` (default), `facs`, `visemes`, `direct`, or `direct-scaled`. |
| `-facemap <file>` | Custom MMD morph-to-flex map, replacing the built-in map. |
| `-eyerange <deg>` | Eye angle mapped to full gaze deflection. Default `30`. |
| `-camerafov <bone\|dmx>` | Store camera FOV on a child bone or in a separate camera DMX. |
| `-uncompressanim` | Keep every frame past the 5000-frame limit. |
| `-dmxencoding <enc>` | `binary` (default) or `keyvalues2`. |
| `-dmxmodel <n>` | DMX `format model` version: `15` (default), `1`, `18`, or `22`. |

`-start` and `-end` apply to every `-vmd`. A `.vmd` that keys no standard MMD bone -
a camera, light or morph-only motion - is skipped with a message; it is an error
only when every `-vmd` is skipped.

## Example

```
vmd2valvebiped -vmd "Ievan Polkka.vmd" -vmd addiction.vmd -mdl survivor_teenangst.mdl -compile survivors/anim_mmd_teenangst.mdl -game "C:\...\left4dead2"
```

Writes `left4dead2/models/survivors/anim_mmd_teenangst.mdl` and `.ani` with two
sequences, `Ievan_Polkka` and `addiction`. Pull them into a character with:

```
$includemodel "survivors/anim_mmd_teenangst.mdl"
```

## What is retargeted

| ValveBiped | MMD |
|---|---|
| `Pelvis` | `下半身`, plus the root motion of `全ての親` / `センター` / `グルーブ` / `腰` |
| `Spine`, `Spine1` | `上半身` |
| `Spine2`, `Spine4` | `上半身2` |
| `Neck1`, `Head1` | `首`, `頭` |
| `Clavicle`, `UpperArm`, `Forearm`, `Hand` | `肩`, `腕`, `ひじ`, `手首` |
| `Finger0`-`Finger42` | `親指０`-`２`, `人指`, `中指`, `薬指`, `小指` `１`-`３` |
| `Thigh`, `Calf`, `Foot` | solved from `足ＩＫ` through the model's leg `$ikchain` |

Rotations are transferred in world space, so the target keeps its own bone
orientations. The target's arms are first posed into the MMD rest pose, then the
motion is applied. Arm and wrist twist (`腕捩`, `手捩`) carry into the forearm and
hand.

Pelvis and foot movement is scaled by the target's leg length over the MMD leg
length, so a short or tall character keeps its feet planted. Each knee hinges on
the hip's side axis, as in MMD's own leg IK: kicks and deep folds keep the knee
facing forward, and spinning a foot does not swing the knee. The `$ikchain` knee
direction sets which way the hinge bends.

Bones not in the table - weapon bones, helpers, twist bones, attachments - hold
their bind pose relative to their parent.

A `-mdl` whose bind pose is not upright - a rig that leaves `Pelvis` at the origin,
unrotated, and relies on its animations to stand it (such as L4D2's common
infected) - is stood up first, in the frame those animations use, with its ankles
just off the floor. Upright rigs are used as they are.

VMD leg and toe IK switches are respected. With leg IK disabled, authored FK
poses are used; toe IK contributes to foot orientation. Baked motions with keyed
leg IK positions retain those foot positions.

Morph keys map to the target's flex controllers. Arm IK is not imported.

## MMD rest pose

Without `-pmx`, the MMD side is a built-in standard skeleton in an A-pose.
Motions made for an unusual model can land with offset arms; `-armangle` adjusts
the arm droop, and `-pmx` reads the exact rest pose from the model. A standard bone
the `.pmx` lacks is held on its parent, and the tool lists those bones.

## Frame limit

> [!NOTE]
> A clip longer than 5000 frames is resampled to fit, not cut: the frame rate
> drops to the highest whole fps that fits the whole motion, and playback length
> stays the same. A 5998-frame motion comes out as 4998 frames at 25 fps.
> `-uncompressanim` keeps every frame at 30 fps for engine branches that accept
> more.

## -compile

Writes the clips and a `.qc` into `<name>_src/` beside the first `.vmd` (or
`-srcdir`), then runs
`mdlcompiler` from the PulseModel folder with `-game`. The `.qc` holds:

- a `$definebone` for every bone of the `-mdl`, and its `$bonemerge` tags
- `$animblocksize 64`
- one `$sequence` per clip

The model has no mesh, so no `.vvd` or `.vtx` is written. Copy the `.mdl` and its
`.ani` together. When the compile fails, the `_src` folder is kept for a manual
rerun.

Sequence names come from the `.vmd` filenames: each run of spaces, punctuation or
non-ASCII characters becomes one `_`, so a Japanese filename collapses to its
ASCII parts. A repeated name gets `_2`, `_3`. Rename the `.vmd` for a readable
sequence name.

Without `-compile`, each `.dmx` is written beside its `.vmd` and the matching
`$sequence` line is printed.

## Face and camera output

Morph keys from `<motion>_face.vmd`, when present, override matching morphs in
the motion. Flex channels require DMX model 22: use `-dmxmodel 22`, or `-compile`
to also write model 22 clips under `<game>/datamodel/flex_anims/`.

Camera keys come from `<motion>_camera.vmd`, falling back to the motion itself.
They produce a `<clip>_camera.smd` with root bone `mmd_camera`; `-camerafov bone`
adds `mmd_camera_fov`, while `-camerafov dmx` writes a separate camera DMX.

Audio conversion (`-sound`) is no longer supported.

For programmatic motion and camera conversion, see the [integration API](development).
