# PulseModel

**PulseModel** is a Source engine model toolkit targeting MDL v49, with QC
compilation and model decompilation for Windows and Linux.

> **Beta.** New commands may be experimental and can change or be removed between
> versions as concepts are tested. Expect rough edges and script compatibility changes.

These pages cover PulseModel additions. For shared commands, use the Source
documentation. Unknown commands are compile errors; an unlisted command is not
necessarily supported.

## Geometry

| Page | Commands |
|---|---|
| [Render meshes](rendermesh) | `$rendermesh`, its load options, `$meshedit` and `$skeletonedit` |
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
| [Model setup](model-setup) | `$modelarchetype`, `$transformmodel`, `$renderpass`, `$vtxformat`, `$dx80` |
| [Cull methods](cull-methods) | `$bonecullmethod`, `$flexcullmethod`, `$animationcullmethod` |
| [$modelbudget](modelbudget) | Bone and material ceilings |
| [$forcewritevertexdata](forcewritevertexdata) | `.vvd`/`.vtx` for a model with no geometry |
| [$fitboneweights](fitboneweights) | Refit the weights when reducing 4+ influences to 3 (on by default, `0` = off) |
| [DMX rig import](datamodel-import) | `$datamodeljoints`, `$datamodelflexes` |

## Script structure

| Page | Commands |
|---|---|
| [Conditionals](conditionals) | `$if`, `$elif`, `$ifdef`, `$ifndef`, `$switch`, `$break`, `$assert` |
| [$include](include) | Prefabs, `localdir`, `optional` |
| [QCZip packages](qczip) | Bundle a QC and its sources for compilation |
| [Search directories](search-dirs) | `$addsearchdir`, `$addincludesearchdir` |

## Compiler

| Page | |
|---|---|
| [Behavior](behavior) | Things the compiler does for every model |
| [Development](development) | Versioned integration API |

## Subtools

| Page | |
|---|---|
| [vmd2valvebiped](vmd2valvebiped) | Deprecated. MMD motion (`.vmd`) onto a ValveBiped skeleton, as DMX or a compiled `.mdl` |

## Obsolete

| Page | |
|---|---|
| [$transformbone](transformbone) | Replaced by `$realignbone` and `$meshedit` `$shiftweights` |

---

This documentation was written with AI assistance and proofread by me.
