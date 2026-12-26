# First program

This chapter gets a compiler on the machine, compiles one file, and shows the three things almost every program uses: a function, a branch, and a heap allocation.

## Get the tool

Download a package from [GitHub Releases](https://github.com/Karutoh/Arctyx/releases), extract it, and run `ArctyxTools` from that folder. The plugins and the `Heap_*.arc` units have to sit with the tool. If you are building from source, follow [Build the compiler](Build-the-Compiler).

## Compile one file

Create `Hello.arc`:

```text
UInt_8 Main()
{
	Return 0
}
```

Then:

```bash
./ArctyxTools Hello.arc Hello
./Hello
```

On Windows the output is typically `Hello.exe`. `Main` has to be declared at file scope, outside any namespace. Its integer result becomes the process exit code.

`Main` may also be written `Main(Const Char_8 *args)`. The tests use that form. On Linux and macOS the start stub currently passes `Null` as that argument.

## Call a function and branch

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

A call may appear before the function is defined in the same file. `If` takes a parenthesized condition. Zero is false. The body may be one following statement or a braced block.

## Allocate and release

```text
UInt_8 Main()
{
	UInt_64 *n = New UInt_64(4)
	If (*n != 4)
		Return 1
	Del n
	Return 0
}
```

`New`, `Del`, and `DelArr` need a heap unit. If you omit `--heap`, ArctyxTools loads `Heap` next to itself, choosing a tagged file such as `Heap_X64_Linux.arc` for the current architecture and OS. [Memory and heap](Memory-and-Heap) describes the unit, the array cookie, and `Defer`.

## Use a project file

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

Command-line flags override the matching project values. The full option list is on [Command line](Command-Line).

## Next

[Source form](Source-Form) covers statements, comments, and names. [Types and literals](Types-and-Literals) covers the values those statements store.
