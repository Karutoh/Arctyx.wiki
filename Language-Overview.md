# Language Overview

Arctyx is a compiled systems language with classes, pointers, templates, and manual heap allocation. The generated program is native code for the selected architecture and OS.

## Source

A program is a set of declarations in `.arc` files: functions, classes, interfaces, structs, enums, namespaces, globals, and `#include` directives. An `.arctyx` project file names the entry source and the build settings.

Declarations are public by default. `Priv` and `Prot` restrict access. `Pub` is rejected.

Bodies open with `{` on the line after the header.

## Entry

An executable starts at a global `Main` function. `Main` may take no parameters or `Const Char_8 *args`. The integer it returns is the process exit code. `Main` must sit outside every namespace.

## Values

| Kind | Written as |
| --- | --- |
| Primitive | `UInt_64`, `Float_32`, `Bool`, ... |
| Pointer | `T *` |
| Const pointee | `Const T *` |
| Const binding | `T * Const` |
| Reference | `T &` |
| Null pointer | `Null` |
| Array | `T name[N]` or `New T[N]` |
| Class object | `Box local(4)` or `New Box(4)` |

Keywords, primitive names, `True`, `False`, `Null`, and `this` are case-sensitive.

## Behavior

- [Control Flow](Control-Flow): `If`, `While`, `For`, `Switch`, `Defer`, `Return`
- [Functions](Functions): overloads, references, defaults, multiple returns
- [Classes](Classes): constructors, destructors, methods
- [Inheritance and Interfaces](Inheritance-and-Interfaces): one class parent, interfaces, `Virt`
- [Move, Copy, and Operator Overloads](Move-Copy-and-Operators): `Mv`, operators, conversions
- [Templates and Aliases](Templates-and-Aliases): `Box<T>`, `Slot<UInt_64 N>`, `Alias`
- [Memory and Heap](Memory-and-Heap): `New`, `Del`, `DelArr`

## Qualification

- Namespace members use `::`, as in `ehs::Console::Write`
- Class and struct members use `.` and `->`
- A static method is called as `Box::Count()`
- A derived method can call a base implementation as `Animal::Eat()`
- Enum members use `Color::Green`

## Interop

`Extern` calls a C ABI function. `Syscall` issues a Linux kernel call. `FnAddr` and `DataAddr` produce absolute addresses. See [Foreign Functions](Foreign-Functions).

## Machine behavior

Signed overflow wraps. Indexing, shifts, and null dereference are unchecked. See [Current Limits](Current-Limits).
