# Development

Switches for third-party tools that run `mdlcompiler` themselves and read its
output, such as editors, live previews and asset pipelines.

> [!NOTE]
> None of these are needed to compile a model. When compiling from the command
> line or from a compile GUI such as Crowbar, leave them out.

## Listing the commands

```
mdlcompiler -dumpcommands
```

`-dumpcommands` prints every `$command` the compiler accepts, one per line, and
exits. No script is needed. An editor can use the list for syntax highlighting
or completion, and to check that the compiler it found is `mdlcompiler`.

## Reading the script from stdin

```
mdlcompiler <path\to\script.pulseqc> -stdin
```

`-stdin` reads the script's text from standard input instead of from disk. The
path is still required. Relative paths, `$include` and error messages resolve
as if the text were saved at that path, so an editor can compile an unsaved
buffer exactly as it would compile the file. The file itself does not need to
exist.

## Procedural bone dump

```
mdlcompiler <script.pulseqc> -dumpprocedural
```

`-dumpprocedural` resolves the script's skeleton and its `$jigglebone`,
`$driverbone` and `$driveraimat` rules, prints them to standard output and stops.
No files are written. The values are the ones the `.mdl` would store, with bones
referred to by name.

Each rule is one line starting with `@proc`, mixed in with the normal compile
log. Names are quoted. The dump always ends with `@proc end`, so a dump without
it did not finish.

```
@proc bone "<name>"
@proc jiggle "<bone>" <flags> <34 floats>
@proc driver "<bone>" "<driver bone>" <12 floats per trigger>
@proc aimat "<bone>" "<parent>" bone|attachment "<aim target>" <9 floats>
@proc end
```

- `bone` lines list the final skeleton, in bone-index order.
- `jiggle` floats follow the `mstudiojigglebone_t` field order, from `length` to
  `boingAmplitude`.
- `driver` triggers are `inverse tolerance, trigger quat xyzw, pos xyz, quat xyzw`.
  The line holds as many triggers as the rule has.
- `aimat` floats are the aim vector, the up vector and the base position.

Combined with `-stdin`, a tool can preview procedural bone edits on an already
compiled model without saving the script or running a full compile.

## Dependency dump

```
mdlcompiler <script.pulseqc> -dumpdependencies
```

`-dumpdependencies` compiles the model as normal. After a successful compile it
prints every file the compile read, one line each, then `@dep end`. Nothing is
printed if the compile fails.

```
@dep script <hash> <absolute path>
@dep include <hash> <absolute path>
@dep source <hash> <absolute path>
@dep end
```

- `script` is the compile script, `include` is a file pulled in by `$include`,
  and `source` is everything else: meshes, animations, `.vrd`, `.vta`/`.vca`.
- A file is listed once, however many commands use it.
- `<hash>` is a 64-bit [FNV-1a](https://en.wikipedia.org/wiki/Fowler%E2%80%93Noll%E2%80%93Vo_hash_function)
  of the file's content, written as 16 lower-case hex digits.
- The path is the rest of the line and may contain spaces.
- With `-stdin`, the `script` line hashes the text that was piped in.

To tell whether a compiled model is out of date, keep the lines from its last
compile and hash those files again with the same function. If any file is missing
or hashes differently, the model needs a recompile. The compiler does not have to
run for that check.

> [!TIP]
> With the same command line, the file list only changes when a listed file
> changes, so re-hashing the recorded files is enough. A copy or checkout that
> leaves the content the same does not flag the model. Changed switches such as
> `-defvar` or `-filesearchdir` are not covered; the tool has to track those.
