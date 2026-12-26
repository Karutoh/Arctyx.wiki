# Memory and Heap

## Heap unit contract

Executables and shared libraries load a heap unit. `--library` skips it.

The unit defines:

```text
UInt_64 OperatorNew(UInt_64 size)
Void OperatorDelete(UInt_64 ptr)
Void OperatorDeleteArray(UInt_64 ptr)
```

The compiler looks up `ehs::Heap::OperatorNew`, `ehs::Heap::OperatorDelete`, and `ehs::Heap::OperatorDeleteArray` first, then the unqualified names. The shipped heap units declare those functions inside `Namespace ehs` and `Namespace Heap`.

`--heap` selects the unit. Filename tags apply. A relative path resolves from the source file. If omitted, the compiler loads `Heap` next to `ArctyxTools`, or from the parent folder when the tool sits in `build`.

Shipped units: `Heap_Windows.arc`, `Heap_X64_Linux.arc`, `Heap_AARCH64_Linux.arc`, `Heap_X64_MacOS.arc`, `Heap_AARCH64_MacOS.arc`.

## Allocation

See [Built-in Functions](Built-in-Functions) for every `New` form.

The compiler rounds the requested size up to a multiple of 16. Size 0 becomes 1 first. Heap arrays include an 8-byte count cookie in front of the first element. The returned pointer names the first element. `name.Length` reads that cookie.

## Release

See [Built-in Functions](Built-in-Functions) for `Del` and `DelArr`.

`Del` of a class pointer runs the vtable destructor, then `OperatorDelete`. `DelArr` of a primitive array subtracts the cookie and then calls `OperatorDeleteArray`. `DelArr` of a class array destroys elements last to first, then `OperatorDeleteArray` with the original allocation address. `DelArr` of `Null` is a no-op.

Neither keyword clears the pointer.

```text
Defer Del box
Defer DelArr items
```

See [Defer](Defer).

## Stack

Locals, parameters, and local arrays live on the stack. Class locals are destroyed at scope end. Stack class arrays default-construct each element. `items[i].field` accesses an element field. `items.Length` is the element count.

## Globals

Globals live in `.data` for the life of the program.

## Failure

The heap unit reports allocation failure with its own return value, typically 0. The language does not prescribe the allocator algorithm.
