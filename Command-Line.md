# Command line

ArctyxTools is invoked as:

```text
ArctyxTools [options] [-o output] [library ...] <input>
```

Flags come first. Libraries come before the source. `<input>` is an `.arc` file or an `.arctyx` project file. With no arguments, the tool compiles `../Main.arc` to `Main`.

## Compile an executable

```bash
./ArctyxTools tests/destructors.arc destructors
./ArctyxTools --arch x64 --target windows tests/destructors.arc destructors.exe
./ArctyxTools -g -o ./app ./math.arclib ./app.arc
```

`--arch` defaults to the host architecture. `--target` defaults to the host OS. Accepted target aliases include `win`, `win64`, `windows-x86_64`, `mac`, `darwin`, `osx`, and `macos-x86_64`.

`-g` or `--debug` emits DWARF. `--release` omits it.

## Choose what to write

| Flag | Result |
| --- | --- |
| none, or `--executable` | executable |
| `--library` | static `.arclib`. Default name `out.arclib` |
| `--shared` | `.so`, `.dll`, or `.dylib`. Default name `out.so`, `out.dll`, or `out.dylib` |

`--library` skips the heap unit. Other builds load a heap unit when they use `New`, `Del`, or `DelArr`. `--heap` names that unit. A relative `--heap` path resolves from the source file.

Windows executables use the console subsystem by default. Launching them does not create a console window, and Command Prompt waits for them to finish. `--gui` selects the GUI subsystem. `--console` selects the console subsystem. Shared libraries keep the console subsystem.

Linux and macOS executables are marked runnable after linking. A macOS link on a Mac host is also ad-hoc signed.

## Project files

An `.arctyx` file is `key=value` lines. Blank lines and `#` comments are ignored. Keys are case-insensitive.

```text
name=Hello
entry=Hello.arc
output=Hello
arch=x64
target=linux
mode=debug
kind=executable
heap=Heap
library=math.arclib
gui=0
```

`entry` is required. `mode=debug` enables debug information. `kind` may be `executable`, `library`, or `shared`. `exe` and `static` are accepted aliases. `gui` values `1`, `true`, `yes`, and `gui` select the Windows GUI subsystem. Repeat `library=` for each library. Relative `entry`, `output`, `heap`, and `library` paths resolve from the project file.

```bash
./ArctyxTools path/to/Hello.arctyx
./ArctyxTools --target linux --release -o /tmp/Hello path/to/Hello.arctyx
./ArctyxTools --entry Other.arc path/to/Hello.arctyx
```

Command-line libraries replace a project's `library=` list. If both `output` and `name` are omitted, the project writes `out` next to the project file. Windows project executables gain `.exe` when needed. Project libraries gain the matching extension when needed.

## Link libraries

```bash
./ArctyxTools --library math.arc math.arclib
./ArctyxTools -o program math.arclib use.arc
./ArctyxTools --link math.arclib use.arc program
./ArctyxTools --shared math.arc math.so
./ArctyxTools -o app math.so app.arc
```

When `-o` is used, every path before the last input has to be a library. [Includes and linking](Includes-and-Linking) describes `.arclib` format 6 and shared-library metadata.

## Command-line failures

The tool prints a message and exits non-zero when a flag is missing its value, `--arch` or `--target` is unknown, a project file cannot be read, `entry=` is missing, or compilation or linking produces no output. A failed compile also prints `Compile failed: no machine code produced.` when the image is empty.
