# Arctyx Wiki

This wiki documents **ArctyxTools**, the Arctyx compiler and linker, and the **Arctyx language**.

Heap units ship with ArctyxTools. Application libraries live outside this wiki.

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

Flags come before the input path. Libraries are listed before the source. `-o` names the output.

```bash
./build/ArctyxTools Main.arc Main
./build/ArctyxTools -g -o ./app ./math.arclib ./app.arc
./build/ArctyxTools path/to/App.arctyx
```

`--arch` defaults to the host architecture. `--target` defaults to the host OS. An `.arctyx` project file supplies `entry`, `output`, `arch`, `target`, `mode`, `kind`, `gui`, `heap`, and `library=`. Command-line flags override the matching project values, including `--release`, `--console`, `--executable`, `--entry`, and `--link`.

An executable needs a global `Main` function. Programs that use `New`, `Del`, or `DelArr` need a heap unit that defines `OperatorNew`, `OperatorDelete`, and `OperatorDeleteArray`. If `--heap` is omitted, the compiler loads `Heap` from the folder that contains `ArctyxTools`. `Null` is the null pointer literal. Keywords and primitive names are case-sensitive. Namespace members use `::`, as in `ehs::Console::Write`. A static method is called as `Box::Count()`. A class may inherit one class and any number of interfaces. `Mv` marks a move source. On Windows, `--gui` selects the GUI subsystem and `--console` selects the console subsystem.
