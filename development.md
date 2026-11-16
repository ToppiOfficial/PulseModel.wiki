# Development

Run `mdlcompiler -api` for editor and pipeline integration. Send one JSON request
to stdin, then close stdin. Each process handles one request.

## Protocol

Requests use API version `2`. Stdout contains one `@tag {JSON}` record per line;
logs go to stderr. Responses start with `@api` and finish with
`@result {"exitCode":0}` on success. Check the final result and process exit code.

## Compiler methods

| Method | Request fields | Result |
|---|---|---|
| `catalog` | None | Capabilities and accepted QC command names. |
| `analyze` | `script`, optional `arguments`, `files` | Load and validate without writing compiled files; report dependencies, diagnostics and conditional branches. |
| `compile` | `script`, optional `arguments` | Compile saved files and report dependencies with content hashes. |
| `preview` | `script`, optional `arguments`, `files` | Compile and return model files through the API instead of writing them to disk. |
| `rename` | `arguments` | Write an existing compiled model under a new model name. |

`arguments` is an array of CLI argument strings. `script` is the QC or QCZip path.
For `analyze` and `preview`, `files` maps absolute script/include paths to unsaved
text. Relative references resolve as if that text were saved at those paths.
`compile` reads saved files and does not accept `files`.

Example requests, sent to separate `mdlcompiler -api` processes:

```json
{"version":2,"method":"catalog"}
```

```json
{"version":2,"method":"compile","script":"character.qc","arguments":["-game","path/to/game"]}
```

Preview output uses `@file` metadata followed by `@data` records containing base64
chunks. Decode and concatenate the chunks for each file.

## Dependencies

`@dependency` records give each file's `kind` and `path`; compilation adds a
16-digit FNV-1a 64-bit `hash`. `@dependencies` reports whether the list is complete.
Packaged members also have an `archive` path; their hash is the archive's hash.

Track compiler arguments as well as dependency content when deciding whether to
recompile. Analysis does not provide content hashes.

## Other tools

`mdldecompiler -api` supports `capabilities` and `decompile`; the latter accepts
an `arguments` array containing model paths and decompiler options, and reports
written files with `@output` records.

`vmd2valvebiped -api` (deprecated) supports `capabilities`, `motion` and `camera`.
These use the same protocol; inspect capabilities before using optional conversion
features.
