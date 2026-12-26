# Built-in Functions

These names are keywords. They are case-sensitive.

## `New`

```text
UInt_64 *n = New UInt_64
UInt_64 *v = New UInt_64(4)
Box *box = New Box()
Box *ready = New Box(4)
UInt_8 *buf = New UInt_8[4]
UInt_8 *filled = New UInt_8[] = {1, 2, 3}
Item *items = New Item[3]
```

`New Type` allocates one object and returns a pointer. In a declaration such as `UInt_64 *v = New UInt_64(4)`, a primitive `New` stores that initializer. A full-expression `New UInt_64(...)` allocates the primitive without that store. `New Class(...)` constructs the heap object and returns a pointer.

`New Type[N]` allocates a heap array. Heap arrays store an 8-byte count cookie in front of the first element. The returned pointer names the first element. `name.Length` reads that cookie.

Heap array brace initializers are a declaration form: `Type *name = New Type[] = { ... }`. They require a primitive element type. A class heap array default-constructs each element.

Allocation size is rounded up to a multiple of 16. Size 0 becomes 1 first. Abstract classes and interfaces cannot be allocated. See [Memory and Heap](Memory-and-Heap).

`New` calls the heap unit's `OperatorNew`. If that function is missing, the compiler reports `Heap OperatorNew not found.`

## `Del`

```text
Del ptr
Del this->ptr
Del data
```

`Del` of a class pointer runs the vtable destructor, then `OperatorDelete`. `Del` of a primitive pointer calls `OperatorDelete`. `Del` does not clear the pointer.

## `DelArr`

```text
DelArr buf
DelArr items
DelArr this->items
```

`DelArr` of a primitive array subtracts the cookie and calls `OperatorDeleteArray`. `DelArr` of a class array destroys elements last to first, then calls `OperatorDeleteArray` with the original allocation address. `DelArr` of `Null` is a no-op. `DelArr` does not clear the pointer.

## `Sizeof`

```text
Sizeof(UInt_64)
Sizeof(UInt_64 *)
Sizeof(name)
Sizeof(nums)
```

`Sizeof` yields the allocation size in bytes as a `UInt_64` immediate.

| Argument | Result |
| --- | --- |
| Primitive type | Primitive width |
| `T *` | 8 |
| Local or global name | Storage size of that name |
| Stack array name | Full array size |
| Pointer or reference local | 8 |
| Class or struct type | Type size, including the class vptr |

`Sizeof(nums)` of `UInt_64 nums[3]` is `24`.

## `Length`

```text
nums.Length
heapNums.Length
```

`name.Length` is the element count of a stack array or a heap array created with `New`. A stack `UInt_64 nums[3]` has length `3`.

## `IsA`

```text
Bool isAnimal = IsA(animal, Animal)
If (IsA(ptr, Dog))
	Return 1
```

`IsA(pointer, Type)` is `True` when the object's runtime type is `Type` or a class that inherits or implements `Type`. The first argument is a named pointer local. See [Reflection](Reflection).

## `TypeOf`

```text
UInt_64 id = TypeOf(ptr)
```

`TypeOf` returns the runtime type id of a class object pointer. See [Reflection](Reflection).

## `FnAddr`

```text
UInt_64 fp = FnAddr(Twice)
UInt_64 (*typed)(UInt_64 n) = FnAddr(Twice)
fp(4)
typed(5)
```

`FnAddr(Func)` is the address of a function. An integer local or a typed function pointer may hold that address and be called.

## `DataAddr`

```text
addr = DataAddr(counter)
```

`DataAddr(global)` is the absolute address of a global variable.

## `Syscall`

```text
UInt_64 raw = Syscall(9, 0, pages, 3, 34, none, 0)
```

`Syscall` takes a syscall number and up to six further arguments. The compiler accepts `Syscall` for `--target linux` and `--target macos`. Darwin does not provide a stable syscall ABI. macOS programs should call `/usr/lib/libSystem.B.dylib` through `Extern`. See [Foreign Functions](Foreign-Functions).

## `Mv`

```text
Buf b(Mv a)
dst = Mv src

Buf(Mv Buf &src)
Void =(Mv Buf &src)
```

`Mv` marks a move source. In a constructor or assignment declaration, the move parameter must be a reference. See [Move, Copy, and Operator Overloads](Move-Copy-and-Operators) and [References](References).
