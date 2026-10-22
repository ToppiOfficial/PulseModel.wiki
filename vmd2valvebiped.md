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
| `-sound` | With `-compile`: play each clip's audio when its sequence starts, converted to a 44.1 kHz 16-bit `.wav`. |
| `-start <frame>` | First MMD frame. Default `0`. |
| `-end <frame>` | Last MMD frame. Default: the motion's last key. |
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

Not carried over: morph keys, IK on/off keys (the legs are always IK), toe IK
(`つま先ＩＫ`), and arm IK.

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

## -sound

For each `.vmd`, an audio file with the same name beside it - `dance.vmd` takes
`dance.wav`, or `dance.mp3` when there is no `.wav` - is converted to a 16-bit PCM
`.wav` at `<game>/sound/mmd/<sequence>.wav` and played from frame 0 of the sequence:

```
$sequence "dance" "dance.dmx" fps 30 {
    event AE_CL_PLAYSOUND 0 "mmd/dance.wav"
}
```

The file plays directly, with no soundscript. A clip with no matching audio gets no
event. Ship the `sound/mmd/` files with the model.

The event is client-side and only the local player hears it. It fires each time the
sequence starts, including on a loop, and nothing stops the sound when the sequence
is interrupted.

The output is always what the engine plays: 16-bit PCM, 44100 Hz (11025 and 22050
are kept as they are), mono or stereo. Other sample rates - 48 kHz is the usual one -
are resampled; more than two channels keep the first two. An `.mp3` comes out as a
`.wav`, so expect it several times larger.

> [!NOTE]
> `-start` trims the motion but not the audio, so a clip started past frame 0 plays
> out of sync.

The sound path must fit the engine's 64-character event limit; a longer `.vmd`
name is a hard error.
