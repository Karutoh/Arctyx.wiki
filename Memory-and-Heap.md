# Memory and Heap

Arctyx uses manual allocation. `New` asks the heap unit for storage. `Del` and `DelArr` return that storage.

## Heap unit contract

The compiler loads a heap unit for executables and shared libraries. The shipped heap units live at the Arctyx root as `Heap_*.arc`. That unit must define:

```text
UInt_64 OperatorNew(UInt_64 size)
{
	...
}

Void OperatorDelete(UInt_64 ptr)
{
	...
}

Void OperatorDeleteArray(UInt_64 ptr)
{
	...
}
```

The compiler looks up those functions as `ehs::Heap::OperatorNew`, `Heap::OperatorNew`, or `OperatorNew`, and the same pattern for the delete operators.

`--heap` selects the unit. Filename tags apply. A relative heap path is resolved from the source file. If `--heap` is omitted, the compiler loads `Heap` from the folder that contains `ArctyxTools`, or from that folder’s parent when the tool sits in a `build` directory. See [Compiler Usage](Compiler-Usage).

If `OperatorNew` is missing, compilation fails with `Heap OperatorNew not found.` The same form is used for the delete operators.

Library mode (`--library`) skips the heap unit.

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

`New Type` allocates one object. `New Type(value)` allocates a primitive and stores the initializer. `New Type[count]` allocates an array. `New Class` and `New Class(...)` allocate a class, write the type id, and run the matching constructor.

`New Class[count]` allocates eight extra bytes, stores the element count, and default-constructs each element. The returned pointer names the first element.

The size passed to `OperatorNew` is the object or array size, rounded up to a multiple of 16. A class array includes the count cookie in that size.

## Del and DelArr

```text
Del n
Del box
DelArr buf
DelArr data
DelArr this->data
```

`Del` runs the class destructor when the pointer names a class that needs destruction, then calls `OperatorDelete`. `DelArr` of a primitive array calls `OperatorDeleteArray` with the pointer `New` returned. `DelArr` of a class array reads the count cookie, destroys elements from last to first, then calls `OperatorDeleteArray` with the original allocation address. `DelArr` of `Null` is a no-op. The operand is a local pointer, or an instance pointer field named directly or as `this->field`.

`Del` and `DelArr` do not clear the pointer. Using the pointer after release is left as ordinary memory access.

## Stack allocation

Locals, parameters, and local arrays live on the stack for the lifetime of the function. A class local is destroyed when its scope ends or when `Return` leaves the function. Returning the address of an ordinary stack local is unsafe. String-initialized local arrays are an exception because they live in `.data`.

## Globals

Globals live in `.data` for the lifetime of the program.

## What the heap unit owns

The language does not prescribe the allocator algorithm. The heap unit implements `OperatorNew` and the delete operators for the target OS. Allocation failure is reported by whatever value that unit returns, typically 0.
