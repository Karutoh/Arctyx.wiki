# Arctyx

Arctyx is a compiled systems language. **ArctyxTools** turns `.arc` sources and `.arctyx` projects into executables, static `.arclib` libraries, and shared libraries for x64 and AArch64 on Linux, Windows, and macOS.

This wiki documents the toolchain and every language construct the compiler accepts.

## Start

1. [Getting Started](Getting-Started)
2. [Building](Building)
3. [Compiler Usage](Compiler-Usage)
4. [Language Overview](Language-Overview)
5. [Keyword Reference](Keyword-Reference)
6. [Built-in Functions](Built-in-Functions)

## Toolchain

- [Getting Started](Getting-Started)
- [Building](Building)
- [Compiler Usage](Compiler-Usage)
- [Targets and Source Files](Targets-and-Source-Files)
- [Includes and Libraries](Includes-and-Libraries)
- [Linker](Linker)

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
- [Defer](Defer)
- [Functions](Functions)
- [Classes](Classes)
- [Inheritance and Interfaces](Inheritance-and-Interfaces)
- [Structs](Structs)
- [Visibility, Static, and Const](Visibility-Static-and-Const)
- [Memory and Heap](Memory-and-Heap)
- [Templates and Aliases](Templates-and-Aliases)
- [Move, Copy, and Operator Overloads](Move-Copy-and-Operators)
- [Namespaces and Enums](Namespaces-and-Enums)
- [Reflection](Reflection)
- [Foreign Functions](Foreign-Functions)
- [Runtime and ABI](Runtime-and-ABI)
- [Diagnostics](Diagnostics)
- [Current Limits](Current-Limits)

## Compile

```bash
./ArctyxTools Main.arc Main
./ArctyxTools -g -o ./app ./math.arclib ./app.arc
./ArctyxTools path/to/App.arctyx
```

Flags come before the input. Keywords and primitive names are case-sensitive. An executable needs a global `Main`. `New`, `Del`, and `DelArr` need a heap unit. If `--heap` is omitted, ArctyxTools loads `Heap` from its own folder.
