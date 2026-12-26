# Compiler Usage

`ArctyxTools` compiles one translation unit, applies includes and libraries, generates machine code, and links the result. The input may be an `.arc` source file or an `.arctyx` project file.

## Command line

```text
ArctyxTools [options] [-o output] [library ...] <input>
```

Flags come before the input path. Compiled libraries are listed before the source. `-o` names the output. A positional output after the source is still accepted.

With no arguments, the tool compiles `../Main.arc` to `Main`.

## Options

| Option | Meaning |
| --- | --- |
| `--arch x64` or `--arch aarch64` | Target architecture. Default is the host architecture. |
| `--target linux`, `--target windows`, or `--target macos` | Target OS. Default is the host OS. Accepted aliases include `win`, `win64`, `windows-x86_64`, `mac`, `darwin`, `osx`, and `macos-x86_64`. |
| `--heap <path>` | Heap unit loaded for executables and shared libraries. Filename tags apply. A relative path is resolved from the source file. Omit this flag to load `Heap` from the Arctyx root next to `ArctyxTools`. |
| `--entry <path>` | Project entry source. A relative path is resolved from the project file. |
| `--executable` | Write an executable. Overrides a project `kind`. |
| `--library` | Write a static `.arclib`. Default output is `out.arclib`. Overrides a project `kind`. |
| `--shared` | Write a shared library. Default output is `out.so`, `out.dll`, or `out.dylib`. Overrides a project `kind`. |
| `-o <path>` or `--output <path>` | Output path. |
| `--link <path>` | Link against a compiled `.arclib`, `.so`, `.dll`, or `.dylib`. Repeat for each library. A relative `--link` path is resolved from the source file. CLI libraries replace a project's `library=` list. |
| `-g` or `--debug` | Emit DWARF debug information. Overrides project `mode=release`. |
| `--release` | Omit debug information. Overrides project `mode=debug`. |
| `--gui` | Windows GUI subsystem. Overrides project `gui=0`. |
| `--console` | Windows console subsystem. Overrides project `gui=1`. |

A library file may also appear as an input before the source. Relative library inputs on the command line are resolved from the current directory.

## Project files

`<input>` may end in `.arctyx`. The project file is a list of `key=value` lines. Blank lines and lines that start with `#` are ignored. Keys are matched without regard to letter case.

| Key | Meaning |
| --- | --- |
| `entry` | Source file to compile, relative to the project file. Required. |
| `output` | Output path, relative to the project file. |
| `name` | Used as the output name when `output` is omitted. |
| `arch` | Target architecture. |
| `target` | Target OS. |
| `mode` | `debug` enables debug information. `release` omits debug information. |
| `kind` | `executable` or `exe`, `library` or `static`, or `shared`. Default is an executable. |
| `gui` | `1`, `true`, `yes`, or `gui` selects the Windows GUI subsystem. |
| `heap` | Heap unit relative to the project file. |
| `library` | Compiled library to link against. Repeat the key for each library. |

Command-line flags override the matching project values. Libraries on the command line replace the project's `library=` list. Other keys, such as `version`, `folder`, `file`, and Studio session fields, are ignored by the compiler.

On Windows, a project output with no `.exe` suffix receives `.exe`.

```text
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

## Output kinds

### Executable

1. Resolves the input with filename tags.
2. Loads the heap unit.
3. Expands `#include` and loads linked libraries.
4. Compiles and links an executable for `--target`.
5. Requires a global `Main` declared outside any namespace.

`Main` may take no parameters or `Const Char_8 *args`.

### Static library

`--library` writes an `.arclib` containing code, data, symbol metadata, relocations, and template source. Current libraries use format version 6. Library mode skips the heap unit. `Main` is optional.

### Shared library

`--shared` loads the heap unit, compiles the unit, and writes a native shared library with an Arctyx metadata section. `Main` is optional.

## Examples

```bash
./build/ArctyxTools --arch x64 --target linux app.arc app
./build/ArctyxTools --arch x64 --target windows app.arc app.exe
./build/ArctyxTools --gui --arch x64 --target windows app.arc app.exe
./build/ArctyxTools --library math.arc math.arclib
./build/ArctyxTools --shared math.arc math.so
./build/ArctyxTools path/to/App.arctyx
./build/ArctyxTools -g -o app app.arc
./build/ArctyxTools --heap /path/to/Heap app.arc app
```

## Console output

The tool prints progress such as plugin loading, include processing, compilation, and the written path. Compile errors are logged through EHS. When stdout is not a TTY, redirecting that stream is the safer way to capture a failing compile.

## Windows console and GUI

Windows executables use the console subsystem with a detached allocation policy. Launching them does not create a console window, and Command Prompt waits for them to finish. A program can still write to inherited console handles, attach to a parent terminal, or allocate a console when the process has none. Shared libraries keep the console subsystem.

`--gui` selects the Windows GUI subsystem. `--console` selects the console subsystem and overrides project `gui=1`.

## Default heap unit

If `--heap` is omitted, the compiler loads `Heap` from the folder that contains `ArctyxTools`. A project build copies the `Heap_*.arc` units into that build directory. The compiler also checks the parent folder when the tool sits in a `build` directory.

Filename tags apply, so `--heap /path/to/Heap` selects the matching tagged heap file. An absolute `--heap` path is the reliable choice when the source file is outside the tree that contains the heap unit.

See [Memory and Heap](Memory-and-Heap).
