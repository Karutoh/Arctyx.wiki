# Includes and Libraries

Arctyx has one source-level directive: `#include`. Compiled libraries are linked from the command line or from a project file.

## `#include`

```text
#include "path/to/unit.arc"
#include "path/to/unit"
```

`#include` splices another source unit into the current compile. The `.arc` extension may be omitted. The path is resolved relative to the file that contains the directive. Absolute paths are accepted, including Windows drive paths such as `C:/units/Unit.arc`.

Filename tags apply to the included name. See [Targets and Source Files](Targets-and-Source-Files).

A file is included once. A second include of the same resolved path is ignored.

The included unit may itself contain `#include` directives.

`#include` must appear at the start of a line, after optional spaces or tabs. The path is quoted.

## Linking a library

Pass each compiled library before the source:

```bash
./build/ArctyxTools -g -o ./app ./math.arclib ./app.arc
./build/ArctyxTools -g -o ./app ./math.so ./app.arc
```

`--link` is also accepted:

```bash
./build/ArctyxTools --link math.arclib app.arc app
```

A project file may list `library=` entries. Relative project paths resolve from the project file. Relative library inputs on the command line resolve from the current directory. A relative `--link` path is resolved from the source file. When the command line names any library, that list replaces the project's `library=` entries.

| Extension | Kind |
| --- | --- |
| `.arclib` | Static Arctyx library. Code and data are linked into the consumer. |
| `.so`, `.dll`, `.dylib` | Shared library. Signatures and templates are imported. Code stays in the shared object. |

## Static `.arclib` files

An `.arclib` stores:

- `.text` bytes
- `.data` bytes
- symbols and signatures
- relocations
- template source, when the library defined templates

Current libraries are written as format version 6. Version 6 records whether a parameter is a reference and whether a pointer parameter freezes the pointee. The reader still accepts versions 1 through 5.

Consumers can instantiate templates that the library stored, using the type arguments of the consumer.

## Shared libraries

A shared library written by `--shared` contains native code plus an Arctyx metadata section. Linking `math.so` reads that metadata so the consumer can call exported Arctyx functions, construct exported classes, and instantiate exported templates.

Place the shared library where the consumer can load it at runtime, according to the target OS.

Each image owns its vtables and `$vtable_init`. A consumer does not import a shared library's `Class.$vtable`, `$vtable_init`, or `$vtables_ready`. Objects constructed inside the library keep the library vtable. Objects a consumer instantiates use the consumer vtable.

Shared libraries hide:

- `Priv` symbols
- compiler-generated `$static.*` storage
- file-scope and namespace-scope `Static` symbols
- string-literal symbols

Class `Static` members remain exported because their names contain a `.`.

## Library compile workflow

Library author:

```bash
./build/ArctyxTools --library math.arc math.arclib
./build/ArctyxTools --shared math.arc math.so
```

Consumer:

```bash
./build/ArctyxTools -o app math.arclib app.arc
./build/ArctyxTools -o app math.so app.arc
```

Aliases that name a library template must be declared with that template, inside the library. A consumer may use an alias exported by the library. A consumer may not declare a new alias for a library template.
