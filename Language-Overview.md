# Language Overview

Arctyx is a compiled systems language with classes, pointers, templates, and manual heap allocation.

## Source files

Source files use the `.arc` extension. A program is a set of declarations: functions, classes, structs, enums, namespaces, globals, and directives. An `.arctyx` project file names the entry source and the build settings. See [Compiler Usage](Compiler-Usage).

## Entry point

An executable starts at a global function named `Main`:

```text
UInt_8 Main()
{
	Return 0
}
```

or:

```text
UInt_8 Main(Const Char_8 *args)
{
	Return 0
}
```

`Main` must be declared outside any namespace. The value it returns is the process exit code.

## Declarations

Declarations are public by default. Mark a declaration `Priv` or `Prot` to restrict access. `Pub` is rejected.

Function, method, class, struct, and namespace bodies open with `{` on the line after the header:

```text
UInt_64 Add(UInt_64 a, UInt_64 b)
{
	Return a + b
}
```

A function header must end with `)`. The body brace belongs on the following line.

## Values and memory

- Primitives have fixed widths.
- Pointers are written `T *`. `Const T *` freezes the pointee. `T * Const` freezes the pointer binding.
- `Null` is the null pointer literal.
- `Type &name` is a reference.
- Local arrays live on the stack.
- `New` allocates from the heap unit.
- `Del` and `DelArr` release heap objects.

See [Memory and Heap](Memory-and-Heap).

## Control flow

`If`, `Elif`, `Else`, `While`, `For`, `Switch`, `Case`, `Default`, `Break`, `Continue`, `Defer`, and `Return` are the control-flow keywords. Keywords are case-sensitive, so `If` is a keyword and `if` is an identifier.

## Types with behavior

- `Class` supports methods, constructors, destructors, inheritance, virtual dispatch, reflection, operator overloads, and conversion operators.
- `Interface` declares an abstract type whose methods are `Virt ... = Null`.
- `Struct` groups fields.
- `Enum` defines named `UInt_64` constants.
- Templates generate classes, structs, and functions for concrete type arguments. A template parameter may be a type or a value, as in `Slot<UInt_64 N>`.
- `Alias` names a class template instantiation.
- Namespace members use `::`, as in `ehs::Console::Write`. Class and struct members use `.` and `->`. A static method is called as `Box::Count()`. A derived method can call a base implementation as `Animal::Eat()`. Enum members use `Color::Green`.

## Interop

- `Extern` declares a C ABI function from a native library.
- `Syscall` issues a kernel call on Linux. macOS programs call system libraries through `Extern`.
- `FnAddr` and `DataAddr` produce absolute addresses. A function address may be stored and called.

## What the language leaves to the machine

Arctyx lets the CPU perform wrapping signed arithmetic, out-of-range indexing, shifts, and null dereference as the hardware does. Bounds checks and overflow traps are omitted so the generated code stays close to the instruction stream.

See [Current Limits](Current-Limits) for features that are still incomplete.
