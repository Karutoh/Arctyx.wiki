# Includes and Libraries

## `#include`

```text
#include "unit.arc"
#include "unit"
#include "folder/unit.arc"
```

`#include` splices source into the including file. The path is resolved relative to the file that contains the directive. The `.arc` extension may be omitted. An absolute path is loaded as written.

The same tagged-file selection and symbol fallback used for the entry source apply to includes. See [Targets and Source Files](Targets-and-Source-Files).

A file is included once. A later `#include` of the same resolved path is ignored.

`#library` is rejected:

```text
#library was removed; pass the library on the command line or list library= in the project file.
```

## Static `.arclib` files

```bash
./ArctyxTools --library math.arc math.arclib
./ArctyxTools -o app math.arclib app.arc
```

An `.arclib` stores `.text` bytes, `.data` bytes, symbols and signatures, relocations, and template source when the library defined templates.

Current libraries are written as format version 6. Version 6 records whether a parameter is a move parameter, whether a pointer parameter freezes the pointee, and whether a parameter is a reference. The reader still accepts versions 1 through 6. An unsupported version reports `ArctyxLib: unsupported version.`

Consumers can instantiate templates that the library stored, using the type arguments of the consumer.

Enum constants and literal `Const` globals travel as immediates in library metadata.

`--library` skips the heap unit. A consumer that uses `New` still needs a heap unit.

## Shared libraries

```bash
./ArctyxTools --shared math.arc math.so
./ArctyxTools -o app math.so app.arc
```

`--shared` writes a native `.so`, `.dll`, or `.dylib` and embeds Arctyx metadata so another Arctyx program can import symbols from it. Shared libraries keep the Windows console subsystem.

Each image owns the vtables of the classes it instantiates. A consumer does not import another image's vtables, `$vtable_init`, or `$vtables_ready`. Objects constructed inside a shared library keep the library vtable. Objects a consumer instantiates use the consumer vtable.

If the metadata cannot be read, the compiler reports `Could not read shared library "..."`.

## Linking

Pass libraries before the source, with `-o`, or with `--link`. A project's `library=` paths resolve from the project file. Command-line libraries replace that list.

A library path that contains an OS directory segment must match `--target`. See [Targets and Source Files](Targets-and-Source-Files).
