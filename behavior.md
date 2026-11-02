# Compiler behavior

Things `mdlcompiler` does the same way for every model, independent of any one
command.

## Animation sources load the skeleton only

A file referenced as an animation - by `$animation`, a `$sequence` naming a file
inline, `$setbindpose`, or `$driverbone`'s `poseanim` - is read for its bones and
its animation frames and nothing else.

Meshes, materials, and morph targets in animation sources are ignored.

You can use a full character export as an animation source without stripping
out the mesh first. Its geometry, materials, and morphs do not become part of
the compiled model.

## The compiler is always verbose

Every compile prints its load progress and warnings. There is no global quiet or
log-level switch. `$meshedit ignoreselectwarn { ... }` suppresses unmatched-selection
warnings in that block only; see [mesh editing](rendermesh#meshedit).

Anything unrecognised on the command line is reported and ignored rather than
rejected, so switches from studiomdl front ends (`-nop4`, `-verbose` and the
like) are harmless but do nothing.

Warnings are printed and the compile continues. A model that built
"successfully" can still have dropped an attachment slot, ignored a hitbox
import or skipped a flex rule. Read the output.

## Input formats

Use `.qc` for scripts or [`.qczip`](qczip) for packaged scripts and source files.

