# Compiler behavior

## Animation sources load the skeleton only

A file used as an animation - `$animation`, an inline `$sequence` file,
`$setbindpose`, `$driverbone` `poseanim` - contributes bones and frames only.
Meshes, materials and morphs in it are ignored, so a full character export works
as an animation source.

## Output and warnings

Every compile prints load progress and warnings; there is no quiet switch.
`$meshedit ignoreselectwarn` silences unmatched-selection warnings for its block
only.

Unrecognised command-line switches (`-nop4`, `-verbose`...) are reported and
ignored.

Warnings do not stop the compile. A successful build can still have dropped an
attachment slot, a hitbox import or a flex rule - read the output.

## Input formats

`.qc` scripts, or [`.qczip`](qczip) packages.
