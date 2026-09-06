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

Every compile prints what it loads, what it registers and every warning it finds.
There is no quiet, silent or log-level switch, and there is no way to suppress an
individual warning.

Anything unrecognised on the command line is reported and ignored rather than
rejected, so switches from studiomdl front ends (`-nop4`, `-verbose` and the
like) are harmless but do nothing.

Warnings are printed and the compile continues. A model that built
"successfully" can still have dropped an attachment slot, ignored a hitbox
import or skipped a flex rule. Read the output.

## .qc is accepted, stock QC is not

The compile script is `.pulseqc`. A file named `.qc` is accepted as the same
thing - the extension is interchangeable and the parser does not care which one
it sees.

> [!WARNING]
> This is not stock QC support. A `.qc` written for studiomdl is parsed as
> `.pulseqc`, and an unrecognised `$command` is a hard error, so a stock script
> fails on the first command PulseModel does not have. The extension is accepted;
> the dialect is not.
