# Getting Started

This page compiles and runs a first Arctyx program. Toolchain details are on [Building](Building) and [Compiler Usage](Compiler-Usage).

## Install or build

Unpack a release archive, or build from source:

```bash
cmake -S . -B build
cmake --build build
```

`ArctyxTools` loads plugins from the directory that contains the executable. Keep that layout intact. See [Building](Building).

## First program

Write `Hello.arc`:

```text
UInt_8 Main()
{
	Return 0
}
```

Statements end at a newline or at `;`. Function bodies open with `{` on the line after the header. `Main` is the executable entry. The value it returns is the process exit code.

Compile and run:

```bash
./ArctyxTools Hello.arc Hello
./Hello
```

On Windows the output is `Hello.exe` when a project file is used, or the name given after the source. A positional output after the source is accepted:

```bash
./ArctyxTools --arch x64 --target windows Hello.arc Hello.exe
```

Flags come **before** the input path.

## A program with values

```text
UInt_64 Add(UInt_64 a, UInt_64 b)
{
	Return a + b
}

UInt_8 Main(Const Char_8 *args)
{
	UInt_64 n = Add(2, 3)
	If (n != 5)
		Return 1
	Return 0
}
```

`Main` may take no parameters or `Const Char_8 *args`. Keywords are case-sensitive: write `If` and `Return`, not `if` and `return`.

## Heap allocation

`New`, `Del`, and `DelArr` need a heap unit. If `--heap` is omitted, ArctyxTools loads `Heap` from its own folder.

```text
UInt_8 Main()
{
	UInt_64 *n = New UInt_64(4)
	Del n
	Return 0
}
```

See [Memory and Heap](Memory-and-Heap).

## Project files

An `.arctyx` file names the entry source and the build settings:

```text
name=Hello
entry=Hello.arc
output=Hello
arch=x64
target=linux
mode=debug
kind=executable
```

```bash
./ArctyxTools Hello.arctyx
```

Command-line flags override the matching project values. See [Compiler Usage](Compiler-Usage).

## Next

- [Language Overview](Language-Overview) for the shape of the language
- [Classes](Classes) for objects, constructors, and methods
- [Includes and Libraries](Includes-and-Libraries) for `#include` and compiled libraries
