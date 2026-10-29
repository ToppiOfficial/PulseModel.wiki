# PulseModel

**PulseModel** is a Source-engine model compiler. It takes a `.pulseqc` compile
script plus DMX, SMD or FBX sources and writes `.mdl`, `.vvd`, `.vtx` and `.phy`.

The compile script is **not stock QC**, but it accepts the standard studiomdl
command surface and adds its own commands on top - often a single unified command
folding several legacy ones. An unrecognised `$command` is a hard error.

These pages describe the PulseModel additions. For commands shared with stock
studiomdl, use the corresponding Source documentation. An unlisted command is
not necessarily supported.

## Geometry

| Page | Commands |
|---|---|
| [Render meshes](rendermesh) | `$rendermesh`, its load options and `$meshedit` |
| [Model groups](modelgroup) | `$modelgroup` - bodyparts, bodygroups and direct source files |
| [Mesh sort order](meshsortorder) | `$meshsortorder` |
| [Texture groups](texturegroup) | `$texturegroup` - skins |
| [$collapsematerial](collapsematerial) | Merge one material into another |
| [$lod](lod) | `$lod`, `$shadowlod` - levels of detail |

## Skeleton

| Page | Commands |
|---|---|
| [$driverbone](driverbone) | Procedural bones driven by another bone |
| [$driveraimat](driveraimat) | Bones that point at a target |
| [$realignbone](realignbone) | Per-bone bind-pose realignment, `$norealign` |
| [$attachment](attachment) | `$attachment`, `$declareattachment` |

## Face

| Page | Commands |
|---|---|
| [Flex](flex) | `$flexcontroller`, `$flexrule`, `$flexlocalvar`, `$flexcorrective`, `$flexdominate`, `$morphsplitstereo`, `$wrinklescale` |
| [Eyes](eyes) | `$eyeposition`, `$eyeball`, `$eyelid` |

## Physics and hitboxes

| Page | Commands |
|---|---|
| [$physicsmodel](physicsmodel) | The whole collision file in one block |
| [$hboxset](hboxset) | `$hboxset`, `$hbox`, `$renamehboxset` |

## Animation

| Page | Commands |
|---|---|
| [Bind pose and copypose](bindpose-and-copypose) | `$bindposeanimation`, `$bindposesequence`, `copypose` |
| [Rest pose baking](rest-pose) | `$setbindpose`, `$setflex` |

## Model setup

| Page | Commands |
|---|---|
| [Model setup](model-setup) | `$modelarchetype`, `$transformmodel`, `$renderpass`, `$vtxformat`, `$nodx80` |
| [Cull methods](cull-methods) | `$bonecullmethod`, `$flexcullmethod`, `$animationcullmethod` |
| [$modelbudget](modelbudget) | Bone and material ceilings |
| [$forcewritevertexdata](forcewritevertexdata) | `.vvd`/`.vtx` for a model with no geometry |
| [DMX rig import](datamodel-import) | `$datamodeljoints`, `$datamodelflexes` |

## Script structure

| Page | Commands |
|---|---|
| [Conditionals](conditionals) | `$if`, `$elif`, `$ifdef`, `$ifndef`, `$switch`, `$break`, `$assert` |
| [$include](include) | Prefabs, `localdir`, `optional` |
| [Search directories](search-dirs) | `$addsearchdir`, `$addincludesearchdir` |

## Compiler

| Page | |
|---|---|
| [Behavior](behavior) | Things the compiler does for every model |

## Subtools

| Page | |
|---|---|
| [vmd2valvebiped](vmd2valvebiped) | MMD motion (`.vmd`) onto a ValveBiped skeleton, as DMX or a compiled `.mdl` |

## Obsolete

| Page | |
|---|---|
| [$transformbone](transformbone) | Replaced by `$realignbone` and `$meshedit` `$shiftweights` |

---

This documentation was written with AI assistance and proofread by me.
