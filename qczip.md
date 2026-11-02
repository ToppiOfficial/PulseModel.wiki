# QCZip packages

Compile a QC and its sources from one `.qczip` file without unpacking it manually.

1. Name the main script `model.qc`.
2. ZIP the script and its sources, keeping paths used by the QC. `model.qc` must
   be at the archive root, with no enclosing folder.
3. Rename the `.zip` to `.qczip` and compile it:

```
mdlcompiler character.qczip -game "path/to/game"
```

Example archive contents:

```
model.qc
meshes/body.dmx
anims/idle.dmx
shared/physics.qci
```

Bundle referenced sources and includes for a portable package. External sources
can also be resolved beside the package or through configured search directories.
Normal compiler options still apply.

Use an ordinary, unencrypted ZIP. This packages compile inputs; install materials
and textures separately.
