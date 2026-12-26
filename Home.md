# Arctyx

Arctyx is a compiled systems language. **ArctyxTools** compiles `.arc` sources and `.arctyx` projects into executables, static `.arclib` libraries, and native shared libraries for x64 and AArch64 on Linux, Windows, and macOS.

This wiki is the language and toolchain reference. The standard support library is still under development and is omitted here.

## Start here

1. [Getting Started](Getting-Started) builds and runs a first program.
2. [Building](Building) covers source builds and release packages.
3. [Compiler Usage](Compiler-Usage) lists every command-line flag and project key.
4. [Language Overview](Language-Overview) is the map of the language.

## Toolchain

- [Building](Building)
- [Compiler Usage](Compiler-Usage)
- [Targets and Source Files](Targets-and-Source-Files) — tagged units and symbol fallback
- [Includes and Libraries](Includes-and-Libraries) — `#include`, `.arclib`, shared libraries
- [Linker](Linker) — images, vtables, process start

## Language

- [Language Overview](Language-Overview)
- [Lexical Structure](Lexical-Structure)
- [Keyword Reference](Keyword-Reference)
- [Built-in Functions](Built-in-Functions)
- [Types](Types)
- [Variables, Pointers, and Arrays](Variables-Pointers-and-Arrays)
- [References](References)
- [Operators and Expressions](Operators-and-Expressions)
- [Control Flow](Control-Flow)
- [Functions](Functions)
- [Classes](Classes)
- [Inheritance and Interfaces](Inheritance-and-Interfaces)
- [Structs](Structs)
- [Visibility, Static, and Const](Visibility-Static-and-Const)
- [Memory and Heap](Memory-and-Heap) — heap units, `New`/`Del`/`DelArr`, and `Defer`
- [Templates and Aliases](Templates-and-Aliases)
- [Move, Copy, and Operator Overloads](Move-Copy-and-Operators)
- [Namespaces and Enums](Namespaces-and-Enums)
- [Reflection](Reflection)
- [Foreign Functions](Foreign-Functions)
- [Runtime and ABI](Runtime-and-ABI)
- [Diagnostics](Diagnostics)
- [Current Limits](Current-Limits)

## Compile a program

Flags come before the input. An executable needs a global `Main`. `New`, `Del`, and `DelArr` need a heap unit.

```bash
./ArctyxTools Main.arc Main
./ArctyxTools -g -o ./app ./math.arclib ./app.arc
./ArctyxTools path/to/App.arctyx
```

Keywords, primitive names, `True`, `False`, `Null`, and `this` are case-sensitive.
