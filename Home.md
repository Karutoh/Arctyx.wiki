# Arctyx Wiki

This wiki documents **ArctyxTools**, the Arctyx compiler and linker, and the **Arctyx language**.

The standard support library is under development and is omitted from this wiki.

## Toolchain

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

Flags come before the input path. The output path is positional.

```bash
./build/ArctyxTools Main.arc Main
```

`--arch` defaults to the host architecture. `--target` defaults to the host OS.

An executable needs a global `Main` function. Programs that use `New`, `Del`, or `DelArr` need a heap unit that defines `OperatorNew`, `OperatorDelete`, and `OperatorDeleteArray`. If `--heap` is omitted, the compiler loads `Heap` from the folder that contains `ArctyxTools`. Namespace members use `::`, as in `ehs::Console::Write`. On Windows, `--gui` selects the GUI subsystem.
