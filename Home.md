# Arctyx manual

Arctyx is a compiled systems language. You write `.arc` files. **ArctyxTools** compiles them into an executable, a static `.arclib`, or a native shared library for x64 and AArch64 on Linux, Windows, and macOS.

This manual teaches the language by walking through complete programs, then states the rule that program demonstrates. Keywords, primitive names, `True`, `False`, `Null`, and `this` are case-sensitive. `Return` is valid. `return` is not.

The standard support library is still under development and is omitted here.

## Read in this order

If you have never compiled an Arctyx program:

1. [First program](First-Program)
2. [Build the compiler](Build-the-Compiler) if you are not using a release package
3. [Command line](Command-Line)
4. [Source form](Source-Form) through [Functions and calls](Functions-and-Calls)
5. [Objects](Objects), [Inheritance](Inheritance), [Memory and heap](Memory-and-Heap)

If you already compile, jump to the chapter that matches the construct you need. [References](References) covers `T &`. [Memory and heap](Memory-and-Heap) covers `New`, `Del`, `DelArr`, and `Defer`.

## What a program looks like

```text
UInt_64 Add(UInt_64 a, UInt_64 b)
{
	Return a + b
}

UInt_8 Main()
{
	If (Add(2, 3) != 5)
		Return 1
	Return 0
}
```

Compile and run:

```bash
./ArctyxTools Add.arc Add
./Add
```

`Main` is the executable entry. The integer it returns is the process exit code. Flags come before the input path.

## Chapters

Get a compiler: [Build the compiler](Build-the-Compiler), [Command line](Command-Line), [Source selection](Source-Selection), [Includes and linking](Includes-and-Linking).

Write a program: [Source form](Source-Form), [Types and literals](Types-and-Literals), [Variables](Variables), [Pointers](Pointers), [Arrays](Arrays), [References](References), [Expressions](Expressions), [Branching and loops](Branching-and-Loops), [Functions and calls](Functions-and-Calls).

Objects and memory: [Objects](Objects), [Inheritance](Inheritance), [Structs](Structs), [Access, static, and const](Access-Static-and-Const), [Memory and heap](Memory-and-Heap), [Moves, copies, and operators](Moves-Copies-and-Operators), [Templates](Templates).

Runtime: [Namespaces and enums](Namespaces-and-Enums), [Runtime type checks](Runtime-Type-Checks), [Foreign calls](Foreign-Calls), [Process and ABI](Process-and-ABI).

Failures: [Compile errors](Compile-Errors), [Machine limits](Machine-Limits).
