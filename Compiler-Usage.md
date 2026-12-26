# Compiler Usage

```text
ArctyxTools [options] [-o output] [library ...] <input>
```

Flags come before the input. Libraries are listed before the source. `<input>` is an `.arc` source file or an `.arctyx` project file.

With no arguments, the tool compiles `../Main.arc` to `Main`.

## Options

| Option | Meaning |
| --- | --- |
| `--arch x64\|aarch64` | Target architecture. Default is the host architecture. |
| `--target linux\|windows\|macos` | Target OS. Default is the host OS. `win`, `win64`, `windows-x86_64`, `mac`, `darwin`, `osx`, and `macos-x86_64` are accepted aliases. |
| `--heap <path>` | Heap unit used by `New`, `Del`, and `DelArr`. Relative paths resolve from the source file. Omit this flag to load `Heap` next to `ArctyxTools`. |
| `--entry <path>` | Project entry source. Relative paths resolve from the project file. |
| `--executable` | Write an executable. Overrides a project `kind`. |
| `--library` | Write a static `.arclib` library. Default output is `out.arclib` when `-o` is omitted. |
| `--shared` | Write a shared library. Default output is `out.so`, `out.dll`, or `out.dylib`. |
| `-o <path>`, `--output <path>` | Output path. With `-o`, every path before the last input must be a library. |
| `--link <path>` | Link a compiled `.arclib`, `.so`, `.dll`, or `.dylib`. Repeat for each library. |
| `-g`, `--debug` | Emit debug information. Overrides project `mode=release`. |
| `--release` | Omit debug information. Overrides project `mode=debug`. |
| `--gui` | Windows GUI subsystem. Overrides project `gui=0`. |
| `--console` | Windows console subsystem. Overrides project `gui=1`. |

A library may also be listed as an input before the source:

```bash
./ArctyxTools -g -o ./app ./math.arclib ./app.arc
./ArctyxTools --link ./math.arclib app.arc app
```

When the command line lists libraries, those libraries replace a project's `library=` list.

## Project files

A `.arctyx` file is a list of `key=value` lines. Blank lines and `#` comments are ignored. Keys are case-insensitive.

| Key | Meaning |
| --- | --- |
| `name` | Default output name when `output` is omitted |
| `entry` | Entry source, required |
| `output` | Output path, relative to the project file |
| `arch` | `x64` or `aarch64` |
| `target` | `linux`, `windows`, or `macos` |
| `mode` | `debug` enables debug information |
| `kind` | `executable`, `library`, or `shared`. `exe` and `static` are accepted aliases |
| `heap` | Heap unit, relative to the project file |
| `library` | Link library. Repeat the key for each library |
| `gui` | `1`, `true`, `yes`, or `gui` selects the Windows GUI subsystem |

```text
name=Hello
entry=Hello.arc
output=Hello
arch=x64
target=linux
mode=debug
kind=executable
library=math.arclib
```

```bash
./ArctyxTools path/to/Hello.arctyx
./ArctyxTools --target linux --release -o /tmp/Hello path/to/Hello.arctyx
```

If `output` and `name` are both omitted, the project writes `out` next to the project file. Windows project executables gain `.exe` when the output path has no known extension. Project libraries and shared libraries gain the matching extension when needed.

## Output names without `-o`

| Kind | Default |
| --- | --- |
| Source compile with a second path | That second path is the output |
| `--library` | `out.arclib` |
| `--shared` on Linux | `out.so` |
| `--shared` on Windows | `out.dll` |
| `--shared` on macOS | `out.dylib` |

## Examples

Linux x64 executable:

```bash
./build/ArctyxTools tests/destructors.arc destructors
```

Windows x64 executable:

```bash
./build/ArctyxTools --arch x64 --target windows tests/destructors.arc destructors.exe
```

Static library, then a program that consumes it:

```bash
./build/ArctyxTools --library path/to/lib.arc lib.arclib
./build/ArctyxTools -o program lib.arclib path/to/use.arc
```

Shared library:

```bash
./build/ArctyxTools --shared path/to/lib.arc lib.so
```

An executable must have a global `Main`. `--library` skips the heap unit. Other builds need a heap unit when they use `New`, `Del`, or `DelArr`. See [Memory and Heap](Memory-and-Heap).

Linux and macOS executables are marked runnable after linking. macOS outputs linked on a Mac host are also ad-hoc signed.

## Command-line errors

| Message | Cause |
| --- | --- |
| `Missing name after --arch (e.g. x64, aarch64).` | `--arch` had no name |
| `Unknown --arch "...". Loaded architectures:` | The architecture plugin is missing or the name is unknown |
| `Missing OS after --target (linux\|windows\|macos).` | `--target` had no OS |
| `Unknown --target; use linux, windows, or macos.` | The OS name is not recognized |
| `Missing path after --heap.` | `--heap` had no path |
| `Missing path after --link.` | `--link` had no path |
| `Missing path after --entry.` | `--entry` had no path |
| `Missing path after -o.` | `-o` had no path |
| `Missing input after -o.` | `-o` was given with no source |
| `Expected a library before the source: ...` | A non-library path appeared before the source when `-o` was used |
| `Missing source after library inputs.` | Only library paths were given |
| `Unexpected argument: ...` | An extra path appeared after the input and output |
| `Project file not found: ...` | The `.arctyx` path does not exist |
| `Could not read project file: ...` | The project file could not be opened |
| `Project file is missing entry=: ...` | The project omitted `entry` |
| `Unknown project target "..."; use linux, windows, or macos.` | Project `target` is invalid |
| `Unknown project kind "..."; use executable, library, or shared.` | Project `kind` is invalid |
| `Compile failed: no machine code produced.` | Compilation produced an empty image |
| `Library write failed.` | The `.arclib` could not be written |
| `Shared library link failed.` | The shared library could not be linked |
| `Link failed.` | The executable could not be linked |
