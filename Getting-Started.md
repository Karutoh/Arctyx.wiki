# Getting Started

## Tool

Unpack a [release package](Building), or build from source:

```bash
cmake -S . -B build
cmake --build build
```

Keep `ArctyxTools` next to `plugins/`. The tool loads architecture and language plugins from the directory that contains the executable.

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

Flags come before the input path. `Main` is the executable entry. The integer it returns is the process exit code.

## Values and a branch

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

Keywords are case-sensitive. Use `If` and `Return`.

## Heap

```text
UInt_8 Main()
{
	UInt_64 *n = New UInt_64(4)
	Del n
	Return 0
}
```

If `--heap` is omitted, the compiler loads `Heap` from the folder that contains `ArctyxTools`. See [Memory and Heap](Memory-and-Heap).

## Project file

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

See [Compiler Usage](Compiler-Usage).

## Where to read next

- [Language Overview](Language-Overview) lists every language construct
- [Keyword Reference](Keyword-Reference) documents every keyword
- [Built-in Functions](Built-in-Functions) documents `New`, `Sizeof`, `IsA`, and the other compiler functions
- [References](References) documents `T &` locals, parameters, and returns
- [Memory and Heap](Memory-and-Heap) documents `New`, `Del`, `DelArr`, and `Defer`
- [Classes](Classes) documents objects
