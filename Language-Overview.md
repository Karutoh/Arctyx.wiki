# Language Overview

This page is the map of the language. Each construct has a dedicated page.

## Program shape

A program is a set of declarations: functions, classes, interfaces, structs, enums, namespaces, globals, and `#include` lines. Bodies open with `{` on the line after the header. Statements end at a newline or `;`.

An executable starts at global `Main`. `Main` may take no parameters or `Const Char_8 *args`.

Declarations are public by default. `Priv` and `Prot` restrict access.

## Names and literals

See [Lexical Structure](Lexical-Structure).

- Identifiers, keywords, primitives, `True`, `False`, `Null`, and `this` are case-sensitive
- Integers: decimal, `0x` hex, `0b` binary
- Floats contain a decimal point
- Characters such as `'A'` are integer values
- Strings such as `"hi"` have type `Char_8 *`

## Types

See [Types](Types).

Primitives, pointers, [references](References), arrays, classes, interfaces, structs, enums, template instantiations, and function pointers.

## Built-in functions

See [Built-in Functions](Built-in-Functions).

| Function | Role |
| --- | --- |
| `New` | Heap allocation |
| `Del` | Release one heap object |
| `DelArr` | Release a heap array |
| `Sizeof` | Allocation size in bytes |
| `Length` | Array element count, written `name.Length` |
| `IsA` | Runtime type test |
| `TypeOf` | Runtime type id |
| `FnAddr` | Function address |
| `DataAddr` | Global address |
| `Syscall` | Kernel call on Linux |
| `Mv` | Move source |

## Keywords

See [Keyword Reference](Keyword-Reference) for every keyword and its syntax.

Control flow: `If`, `Elif`, `Else`, `While`, `For`, `Switch`, `Case`, `Default`, `Break`, `Continue`, [`Defer`](Memory-and-Heap#defer), `Return`.

Declarations: `Class`, `Interface`, `Struct`, `Enum`, `Namespace`, `Alias`, `Extern`, `Const`, `Static`, `Priv`, `Prot`, `Virt`.

## Objects

See [Classes](Classes), [Inheritance and Interfaces](Inheritance-and-Interfaces), and [Move, Copy, and Operator Overloads](Move-Copy-and-Operators).

Classes have constructors, destructors, methods, operators, conversions, inheritance, and virtual dispatch. A class may inherit one class and any number of interfaces.

## Qualification

- `ehs::Console::Write` for namespace members
- `box.Get()` and `ptr->Get()` for members
- `Box::Count()` for static methods
- `Animal::Eat()` for a base implementation
- `Color::Green` for enum members
- `items[i].value` for a field of an indexed class element

## Interop

See [Foreign Functions](Foreign-Functions). `Extern` calls a C ABI function. `Syscall` is a Linux kernel call. `FnAddr` and `DataAddr` produce absolute addresses.

## Machine behavior

Signed overflow wraps. Indexing, shifts, and null dereference are unchecked. See [Current Limits](Current-Limits).
