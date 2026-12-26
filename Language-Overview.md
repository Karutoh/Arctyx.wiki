# Language Overview

This page is the map of Arctyx. Each construct has a dedicated page with syntax, rules, and examples.

## Program

A program is a set of declarations: functions, classes, interfaces, structs, enums, namespaces, globals, and `#include` lines. A function or type body is a braced block. Statements end at a newline or `;`.

An executable starts at a global `Main`. `Main` returns an integer exit code and may take no parameters or `Const Char_8 *args`. On Linux and macOS the start stub passes a zero first argument.

Declarations are public by default. `Priv` and `Prot` restrict access. `Pub` is rejected.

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

`Const T *` freezes the pointee. `T * Const` freezes the pointer binding.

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
| `Syscall` | Kernel call |
| `Mv` | Move source |

## Keywords

See [Keyword Reference](Keyword-Reference).

Control flow: `If`, `Elif`, `Else`, `While`, `For`, `Switch`, `Case`, `Default`, `Break`, `Continue`, `Return`. `Defer` is documented on [Memory and Heap](Memory-and-Heap#defer).

Declarations: `Class`, `Interface`, `Struct`, `Enum`, `Namespace`, `Alias`, `Extern`, `Const`, `Static`, `Priv`, `Prot`, `Virt`.

## Objects

See [Classes](Classes), [Inheritance and Interfaces](Inheritance-and-Interfaces), and [Move, Copy, and Operator Overloads](Move-Copy-and-Operators).

Classes have constructors, destructors, methods, operators, conversions, inheritance, and virtual dispatch. A class may inherit one class and any number of interfaces. `Dog.Eat()` and `Animal *jake = New Dog(); jake->Eat()` call the derived override when `Eat` is `Virt`.

## Qualification

- `ehs::Console::Write` for namespace members
- `box.Get()` and `ptr->Get()` for members
- `Box::Count()` for static methods
- `Animal::Eat()` for a base implementation
- `Color::Green` for enum members
- `items[i].value` for a field of an indexed class element

## Interop

See [Foreign Functions](Foreign-Functions). `Extern` calls a C ABI function. `Syscall` issues a kernel call. `FnAddr` and `DataAddr` produce absolute addresses.

## Machine behavior

Signed and unsigned overflow wrap. Indexing, shifts, and null dereference are unchecked. See [Current Limits](Current-Limits).
