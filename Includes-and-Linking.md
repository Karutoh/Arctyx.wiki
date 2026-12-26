# Includes and linking

A program is assembled from source includes and compiled libraries. `#include` splices source. Libraries are passed on the command line or listed in a project file.

## Include source

```text
#include "unit.arc"
#include "unit"
#include "folder/unit.arc"
```

The path is resolved relative to the file that contains the directive. `.arc` may be omitted. An absolute path is loaded as written. Tagged-file selection and symbol fallback apply to includes. A file is included once. A later include of the same resolved path is ignored.

`#library` is rejected:

```text
#library was removed; pass the library on the command line or list library= in the project file.
```

An include whose path is not quoted reports `Invalid #include.` A missing file reports `Could not open include "..."`.

## Static libraries

```bash
./ArctyxTools --library math.arc math.arclib
./ArctyxTools -o app math.arclib app.arc
```

An `.arclib` stores `.text`, `.data`, symbols and signatures, relocations, and template source when the library defined templates. The writer emits format version 6. Version 6 records move parameters, `Const` pointees, and reference parameters. The reader still accepts versions 1 through 6. Any other version reports `ArctyxLib: unsupported version.`

A consumer can instantiate a template the library stored, using the consumer's type arguments. Enum constants and literal `Const` globals travel as immediates.

`--library` skips the heap unit. A consumer that uses `New` still needs a heap unit.

## Shared libraries

```bash
./ArctyxTools --shared math.arc math.so
./ArctyxTools -o app math.so app.arc
```

`--shared` writes a native `.so`, `.dll`, or `.dylib` and embeds Arctyx metadata so another Arctyx program can import symbols. Shared libraries keep the Windows console subsystem.

Each image owns the vtables of the classes it instantiates. A consumer does not import another image's vtables, `$vtable_init`, or `$vtables_ready`. An object constructed inside a shared library keeps the library vtable. An object the consumer instantiates uses the consumer vtable.

If the metadata cannot be read, the compiler reports `Could not read shared library "..."`.

## What the linker reports

ArctyxTools links the image itself. Failures include:

- `Linker Error: unresolved symbol "...".`
- `Linker Error: .text section is empty.`
- `Linker Error: could not write "...".`
- `Linker Error: short write to "...".`
- `Linker Error: Windows PE requires at least ExitProcess / kernel32 imports.`

A library path that contains an OS directory segment has to match `--target`. See [Source selection](Source-Selection). Image layout and process start are on [Process and ABI](Process-and-ABI).
