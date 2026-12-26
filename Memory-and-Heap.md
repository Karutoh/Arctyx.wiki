# Memory and Heap

Arctyx uses manual allocation. `New` asks the heap unit for storage. `Del` and `DelArr` return that storage.

## Heap unit

The compiler loads a heap unit for executables and shared libraries. The shipped units are `Heap_*.arc`. That unit must define:

```text
UInt_64 OperatorNew(UInt_64 size)
Void OperatorDelete(UInt_64 ptr)
Void OperatorDeleteArray(UInt_64 ptr)
```

The compiler looks up `ehs::Heap::OperatorNew`, `Heap::OperatorNew`, or `OperatorNew`, and the same pattern for the delete operators.

`--heap` selects the unit. Filename tags apply. A relative heap path is resolved from the source file. If `--heap` is omitted, the compiler loads `Heap` from the folder that contains `ArctyxTools`, or from that folder's parent when the tool sits in a `build` directory.

Library mode (`--library`) skips the heap unit.

If `OperatorNew` is missing, compilation fails with `Heap OperatorNew not found.`

Allocation sizes passed to `OperatorNew` are rounded up to a multiple of 16. A requested size of 0 becomes 1 before that rounding.

## New

```text
UInt_64 *n = New UInt_64
UInt_64 *z = New UInt_64(1)
UInt_8 *buf = New UInt_8[4]
UInt_8 *filled = New UInt_8[] = {1, 2, 3}
Box *box = New Box()
Box *made = New Box(4)
Box *items = New Box[3]
```

`New Type` allocates one object. `New Type(value)` allocates a primitive and stores the initializer. `New Class(...)` allocates a class, writes the vptr, and runs the matching constructor. `New Class(args)` is a full expression.

`New Class[count]` allocates eight extra bytes, stores the element count, default-constructs each element, and writes each element's vptr. The returned pointer names the first element. `items[i].value` accesses a field of that element.

Heap arrays created with `New` expose `ptr.Length` as the element count.

## Del and DelArr

```text
Del n
Del box
DelArr buf
DelArr this->data
Defer Del box
```

`Del` of a class pointer calls the destructor from the object's vtable, then calls `OperatorDelete`. `Animal *p = New Dog()` therefore runs `Dog`'s destructor.

`DelArr` of a primitive array calls `OperatorDeleteArray` with the pointer `New` returned. `DelArr` of a class array reads the count cookie, destroys elements from last to first through each element's vtable, then calls `OperatorDeleteArray` with the original allocation address. `DelArr` of `Null` is a no-op.

The operand is a local pointer, or an instance pointer field named directly or as `this->field`. `Del` and `DelArr` do not clear the pointer.

## Stack and globals

Locals, parameters, and local arrays live on the stack for the lifetime of the function. A class local is destroyed when its scope ends or when `Return` leaves the function. Stack arrays of classes default-construct each element.

Globals live in `.data` for the lifetime of the program.

## Allocator policy

The language does not prescribe the allocator algorithm. The heap unit implements the operators for the target OS. Allocation failure is reported by whatever value that unit returns, typically 0.
