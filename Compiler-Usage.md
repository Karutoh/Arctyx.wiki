# Compiler Usage

`ArctyxTools` compiles one translation unit, applies includes and libraries, generates machine code, and links the result. The input may be an `.arc` source file or an `.arctyx` project file.

## Command line

```text
ArctyxTools [options] [-o output] [library ...] <input>
```

Flags come **before** the input path. Compiled libraries are listed before the source. `-o` names the output. A positional output after the source is still accepted.

With no arguments, the tool compiles `../Main.arc` to `Main`.

## Options

| Option | Meaning |
| --- | --- |
| `--arch x64` or `--arch aarch64` | Target architecture. Default is the host architecture. |
| `--target linux`, `--target windows`, or `--target macos` | Target OS. Default is the host OS. Accepted aliases include `win`, `win64`, `mac`, `darwin`, and `osx`. |
| `--heap <path>` | Heap unit loaded for executables and shared libraries. Filename tags apply to this path. A relative path is resolved from the source file. Omit this flag to load `Heap` from the Arctyx root next to `ArctyxTools`. |
| `--entry <path>` | Project entry source. A relative path is resolved from the project file. |
| `--executable` | Write an executable. Overrides a project `kind`. |
| `--library` | Write a static `.arclib`. Default output is `out.arclib`. Overrides a project `kind`. |
| `--shared` | Write a shared library. Default output is `out.so`, `out.dll`, or `out.dylib`. Overrides a project `kind`. |
| `-o <path>` or `--output <path>` | Output path. |
| `--link <path>` | Link against a compiled `.arclib`, `.so`, `.dll`, or `.dylib`. Repeat for each library. A relative `--link` path is resolved from the source file. CLI libraries replace a project's `library=` list. |
| `-g` or `--debug` | Emit DWARF debug information. Overrides project `mode=release`. |
| `--release` | Omit debug information. Overrides project `mode=debug`. |
| `--gui` | Windows GUI subsystem. The process starts without a console. Overrides project `gui=0`. |
| `--console` | Windows console subsystem. Overrides project `gui=1`. |

A library file may also appear as an input before the source:

```bash
./build/ArctyxTools -g -o ./app.exe ./math.arclib ./app.arc
./build/ArctyxTools -g -o ./app.exe ./math.so ./app.arc
```

Relative library inputs are resolved from the current directory.

`--executable`, `--library`, and `--shared` are compile modes. An ordinary invocation produces an executable.

## Project files

`<input>` may end in `.arctyx`. The project file is a list of `key=value` lines. Blank lines and lines that start with `#` are ignored.

| Key | Meaning |
| --- | --- |
| `entry` | Source file to compile, relative to the project file. Required. |
| `output` | Output path, relative to the project file. |
| `name` | Used as the output name when `output` is omitted. |
| `arch` | Target architecture. |
| `target` | Target OS. |
| `mode` | `debug` enables debug information. `release` omits debug information. |
| `kind` | `executable`, `library`, or `shared`. Default is an executable. |
| `gui` | `1`, `true`, `yes`, or `gui` selects the Windows GUI subsystem. |
| `heap` | Heap unit relative to the project file. |
| `library` | Compiled library to link against. Repeat the key for each library. Relative paths resolve from the project file. |

Command-line flags override the matching project values. `--arch`, `--target`, `--heap`, `--entry`, `-o`, `--debug`, `--release`, `--gui`, `--console`, `--executable`, `--library`, and `--shared` each replace the corresponding project key. A positional output path overrides `output` and `name`. Libraries on the command line, either as `--link` or as inputs before the project file, replace the project's `library=` list. Other keys, such as `version`, `folder`, `file`, and Studio session fields, are ignored by the compiler.

On Windows, a project output with no `.exe` suffix receives `.exe`.

```text
# Application
version=1
name=App
entry=src/Main.arc
output=App
arch=x64
target=windows
mode=debug
kind=executable
gui=1
library=libs/math.arclib
```

```bash
./build/ArctyxTools path/to/App.arctyx
./build/ArctyxTools --arch aarch64 --target linux --release -o /tmp/App path/to/App.arctyx
```

## What each mode does

### Executable

1. Resolves the input with filename tags.
2. Loads the heap unit.
3. Expands `#include` and loads linked libraries.
4. Compiles and links an executable for `--target`.
5. Requires a global `Main` declared outside any namespace.

`Main` may take no parameters or `Const Char_8 *args`. The integer it returns becomes the process exit code.

### Static library (`--library`)

Writes an `.arclib` containing code, data, symbol metadata, relocations, and template source. Current libraries use format version 6. Library mode skips the heap unit. `Main` is optional.

### Shared library (`--shared`)

Loads the heap unit, compiles the unit, and writes a native shared library with an Arctyx metadata section. `Main` is optional.

## Examples

Linux x64 executable:

```bash
./build/ArctyxTools --arch x64 --target linux app.arc app
```

Windows x64 executable:

```bash
./build/ArctyxTools --arch x64 --target windows app.arc app.exe
```

Windows GUI executable:

```bash
./build/ArctyxTools --gui --arch x64 --target windows app.arc app.exe
```

AArch64 Linux executable:

```bash
./build/ArctyxTools --arch aarch64 --target linux app.arc app
```

Static library:

```bash
./build/ArctyxTools --library --arch x64 --target linux math.arc math.arclib
```

Shared library:

```bash
./build/ArctyxTools --shared --arch x64 --target linux math.arc math.so
```

Project file:

```bash
./build/ArctyxTools path/to/App.arctyx
./build/ArctyxTools --release --console --target linux -o /tmp/App path/to/App.arctyx
```

Debug build:

```bash
./build/ArctyxTools -g -o app app.arc
```

Explicit heap unit:

```bash
./build/ArctyxTools --heap /path/to/Heap app.arc app
```

## Console output

The tool prints progress such as plugin loading, include processing, compilation, and the written path. Compile errors are logged through EHS. When stdout is not a TTY, redirecting that stream is the safer way to capture a failing compile.

## Windows console and GUI

Windows executables use the console subsystem with a detached allocation policy. Launching them does not create a console window, and Command Prompt waits for them to finish. A program can still write to inherited console handles, attach to a parent terminal, or allocate a console when the process has none. Shared libraries keep the console subsystem.

`--gui` selects the Windows GUI subsystem. Those programs start without a console and use the same attach and allocate path when they need one. `--console` selects the console subsystem and overrides project `gui=1`.

## Default heap unit

If `--heap` is omitted, the compiler loads `Heap` from the folder that contains `ArctyxTools`. A project build copies the `Heap_*.arc` units into that build directory. The compiler also checks the parent folder when the tool sits in a `build` directory.

Pass `--heap` with a path the compiler can open when the heap unit lives elsewhere. Filename tags apply, so `--heap /path/to/Heap` selects the matching tagged heap file. A relative `--heap` path is resolved from the source file.

An absolute `--heap` path, including a Windows drive path, is the reliable choice when the source file is outside the tree that contains the heap unit.

The heap unit must define:

- `OperatorNew(UInt_64 size)` returning the allocated address
- `OperatorDelete(UInt_64 ptr)`
- `OperatorDeleteArray(UInt_64 ptr)`

The compiler searches `ehs::Heap::`, `Heap::`, and the unqualified names. Allocation sizes passed to `OperatorNew` are rounded up to a multiple of 16. A requested size of 0 becomes 1 before that rounding.

See [Memory and Heap](Memory-and-Heap).
