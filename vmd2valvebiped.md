# vmd2valvebiped

> [!WARNING]
> Deprecated. vmd2valvebiped is no longer developed. It is off by default in the
> build (`-DPULSE_BUILD_VMD2VALVEBIPED=ON` to build it) and not in the release zips.

Retargets MikuMikuDance motion (`.vmd`) onto a ValveBiped skeleton, writing DMX
clips, or compiling them into an animation-only `.mdl` + `.ani`.

The `-mdl` supplies the proportions and must carry `$ikchain`s ending at
`ValveBiped.Bip01_L_Foot` and `ValveBiped.Bip01_R_Foot`, or the tool refuses to
run.

## Syntax

```
vmd2valvebiped -vmd <file> [-vmd <file>...] -mdl <file> [options]
```

| Option | |
|---|---|
| `-vmd <file>` | Motion to retarget. Repeatable; every clip uses the same `-mdl` and `-pmx`. |
| `-mdl <file>` | ValveBiped model giving the proportions and leg `$ikchain`s. |
| `-rig <file>` | SFM auto-rigger script (`.py`) for a `-mdl` that is not ValveBiped; see [SFM rig script](#sfm-rig-script). `-mdl` then needs no `$ikchain`. |
| `-pmx <file>` | MMD model the motion was authored for; its rest pose replaces the built-in skeleton. |
| `-armangle <deg>` | Arm droop of the built-in rest pose. Default `35`. Ignored with `-pmx`. |
| `-o <file>` | Output `.dmx` for a single `-vmd`. Default: beside the `.vmd`. Not allowed with several `-vmd` or `-compile`. |
| `-compile <name>` | Also build an animation-only model; `<name>` is its `$modelname`. |
| `-srcdir <dir>` | Where `-compile` writes clips and `.qc`. Default: `<name>_src` beside the first `.vmd`. |
| `-game <dir>` | Mod directory the model installs into, under `<dir>/models`. Default: the first `.vmd`'s folder. |
| `-start <frame>` | First MMD frame. Default `0`. |
| `-end <frame>` | Last MMD frame. Default: the last key. |
| `-walkframe <n>` | Extract root travel as `LX LY` movement every `<n>` frames; `0` places walkframes automatically. |
| `-walktolerance <units>` | Automatic walkframe tolerance. Default `4`. |
| `-faceset <name>` | Built-in face map: `auto` (default), `facs`, `visemes`, `direct` or `direct-scaled`. |
| `-facemap <file>` | Custom morph-to-flex map, replacing the built-in one. |
| `-eyerange <deg>` | Eye angle mapped to full gaze deflection. Default `30`. |
| `-camerafov <bone\|dmx>` | Store camera FOV on a child bone or in a separate camera DMX. |
| `-uncompressanim` | Keep every frame past the 5000-frame limit. |
| `-dmxencoding <enc>` | `binary` (default) or `keyvalues2`. |
| `-dmxmodel <n>` | DMX `format model` version: `15` (default), `1`, `18` or `22`. |

`-start` and `-end` apply to every `-vmd`. A `.vmd` that keys no standard bone
(camera, light or morph-only) is skipped; it is an error only when every `-vmd`
is skipped.

## Example

```
vmd2valvebiped -vmd "Ievan Polkka.vmd" -vmd addiction.vmd -mdl survivor_teenangst.mdl -compile survivors/anim_mmd_teenangst.mdl -game "C:\...\left4dead2"
```

Writes `models/survivors/anim_mmd_teenangst.mdl` and `.ani` with sequences
`Ievan_Polkka` and `addiction`, for `$includemodel`.

## Retargeting

| ValveBiped | MMD |
|---|---|
| `Pelvis` | `下半身`, plus the root motion of `全ての親` / `センター` / `グルーブ` / `腰` |
| `Spine`, `Spine1` | `上半身` |
| `Spine2`, `Spine4` | `上半身2` |
| `Neck1`, `Head1` | `首`, `頭` |
| `Clavicle`, `UpperArm`, `Forearm`, `Hand` | `肩`, `腕`, `ひじ`, `手首` |
| `Finger0`-`Finger42` | `親指０`-`２`, `人指`, `中指`, `薬指`, `小指` `１`-`３` |
| `Thigh`, `Calf`, `Foot` | solved from `足ＩＫ` through the model's leg `$ikchain` |

Rotations transfer in world space, so the target keeps its own bone
orientations; its arms are first posed into the MMD rest pose. Arm and wrist
twist (`腕捩`, `手捩`) carry into the forearm and hand. Unmapped bones hold their
bind pose relative to their parent.

Pelvis and foot travel scale by the leg-length ratio. Knees hinge on the hip's
side axis, as in MMD's leg IK; the `$ikchain` knee direction sets the bend. VMD
leg and toe IK switches are respected: with leg IK off, FK poses are used; toe
IK feeds foot orientation; keyed leg IK positions in baked motions are kept.
Arm IK is not imported. Morph keys map to the target's flex controllers.

A `-mdl` whose bind pose is not upright (`Pelvis` at the origin, unrotated, as on
L4D2's common infected) is stood up first in the frame its animations use.

Without `-pmx` the MMD side is a built-in A-pose skeleton; `-armangle` adjusts
it. A standard bone missing from a `.pmx` is held on its parent and listed.

> [!NOTE]
> A clip over 5000 frames is resampled, not cut: the frame rate drops to the
> highest whole fps that fits, keeping the length. 5998 frames becomes 4998 at
> 25 fps. `-uncompressanim` keeps 30 fps for branches that accept more.

## SFM rig script

`-rig` retargets onto a model with its own bone names, using the script SFM
rigs it with. The script is read, never run. It must end in the auto-rigger's
call, `BuildRig(num, toe, collar, boneList, footroll, fingers, handpreset)`, with
literal `num`, `True` or `False` options and a quoted bone list.

- The bone list names the skeleton: pelvis, up to four spine slots, neck, head, then each
  side's thigh, calf, foot, toe, clavicle, upper arm, forearm and hand. Names that
  the model lacks are listed and stop the run.
- Spine slots that are not ancestors of the neck are dropped; the last one kept takes the
  chest (`上半身2`), the others `上半身`.
- Travel goes on the bone above both the pelvis and the first spine bone, so a
  model whose spine is not under its pelvis moves as one piece.
- Legs bend toward the script's knee direction: foot to toe with `toe` on, otherwise
  the way the hands face. No `$ikchain` is needed.
- With `fingers` on, the hand's children in bone order are thumb to pinky, each
  followed down its first child up to three joints. A hand with other children
  (helpers, attachments) shifts this; the run prints the finger count per hand.
- The forearm roll transfer into the hand is off; twist helpers hold their bind pose.

## -compile

Writes the clips and a `.qc` into the source folder and runs `mdlcompiler` with
`-game`. The `.qc` has a `$definebone` and `$bonemerge` for every `-mdl` bone,
`$animblocksize 64`, and one `$sequence` per clip. No `.vvd` or `.vtx` is
written; ship the `.mdl` and `.ani` together. A failed compile keeps the source
folder.

Sequence names come from the `.vmd` filenames: each run of spaces, punctuation or
non-ASCII becomes one `_`, and repeats get `_2`, `_3`. Without `-compile`, each
`.dmx` is written beside its `.vmd` and the `$sequence` line is printed.

## Face and camera

Morph keys from `<motion>_face.vmd` override matching morphs in the motion. Flex
channels need DMX model 22: `-dmxmodel 22`, or `-compile`, which also writes
model 22 clips under `<game>/datamodel/flex_anims/`.

Camera keys come from `<motion>_camera.vmd`, falling back to the motion, and
produce `<clip>_camera.smd` with root `mmd_camera`. `-camerafov bone` adds
`mmd_camera_fov`; `-camerafov dmx` writes a separate camera DMX.

See the [integration API](development) for programmatic conversion.
