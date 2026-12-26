# Arctyx

Arctyx is a compiled systems language. **ArctyxTools** compiles `.arc` sources and `.arctyx` projects to executables, static `.arclib` libraries, and shared libraries for x64 and AArch64 on Linux, Windows, and macOS.

This wiki is the language and toolchain reference. Heap units ship with ArctyxTools. Application libraries live outside this wiki.

## Start here

1. [Getting Started](Getting-Started) writes, compiles, and runs a first program.
2. [Building](Building) builds ArctyxTools from source, or unpacks a release package.
3. [Compiler Usage](Compiler-Usage) lists flags, project files, and output kinds.
4. [Language Overview](Language-Overview) is the map of the language.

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
- [Types](Types)
- [Variables, Pointers, and Arrays](Variables-Pointers-and-Arrays)
- [Operators and Expressions](Operators-and-Expressions)
- [Control Flow](Control-Flow)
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

## Quick compile

Flags come before the input path. Libraries are listed before the source. `-o` names the output.

```bash
./ArctyxTools Main.arc Main
./ArctyxTools -g -o ./app ./math.arclib ./app.arc
./ArctyxTools path/to/App.arctyx
```

`--arch` defaults to the host architecture. `--target` defaults to the host OS. Keywords and primitive names are case-sensitive. An executable needs a global `Main`. Programs that use `New`, `Del`, or `DelArr` need a heap unit. If `--heap` is omitted, the compiler loads `Heap` from the folder that contains `ArctyxTools`.
