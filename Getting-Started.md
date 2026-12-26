# Getting Started

## Tool

Use a [release package](Building), or build from source:

```bash
cmake -S . -B build
cmake --build build
```

Keep `ArctyxTools` next to `plugins/`. The tool loads architecture plugins from `plugins/architectures` and the language plugin from `plugins/languages`, both under the directory that contains the executable.

## First program

`Hello.arc`:

```text
UInt_8 Main()
{
	Return 0
}
```

Compile and run:

```bash
./ArctyxTools Hello.arc Hello
./Hello
```

On Windows the executable is typically `Hello.exe`. Flags come before the input path. `Main` is the executable entry. The integer it returns is the process exit code.

`Main` may also take `Const Char_8 *args`. Many tests use that form. On Linux and macOS the start stub passes a zero first argument.

## Values and a branch

```text
UInt_64 Add(UInt_64 a, UInt_64 b)
{
	Return a + b
}

UInt_8 Main()
{
	UInt_64 n = Add(2, 3)
	If (n != 5)
		Return 1
	Return 0
}
```

Write `If` and `Return`. `if` and `return` are rejected because keywords are case-sensitive.

## Heap

```text
UInt_8 Main()
{
	UInt_64 *n = New UInt_64(4)
	Del n
	Return 0
}
```

If `--heap` is omitted, the compiler loads `Heap` from the Arctyx root next to `ArctyxTools`. See [Memory and Heap](Memory-and-Heap).

## Project file

`Hello.arctyx`:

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

## Where to read next

- [Language Overview](Language-Overview) lists every language construct
- [Keyword Reference](Keyword-Reference) documents every keyword
- [Built-in Functions](Built-in-Functions) documents `New`, `Sizeof`, `IsA`, and the other compiler functions
- [References](References) documents `T &`
- [Memory and Heap](Memory-and-Heap) documents allocation, release, and `Defer`
- [Classes](Classes) documents objects
