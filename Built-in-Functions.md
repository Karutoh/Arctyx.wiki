# Built-in Functions

These names are compiler functions. They are not user-defined Arctyx functions, except for the heap operators that `New`, `Del`, and `DelArr` call.

## `New`

```text
New Type
New Type[count]
New Class
New Class(args)
Type *name = New Type(value)
Type *name = New Type[count]
Type *name = New Type[] = { ... }
Class *name = New Class[count]
```

`New` asks the heap unit for storage and returns a pointer.

- `New Type` allocates one primitive
- `Type *name = New Type(value)` allocates a primitive and stores `value`. This initializer form is a pointer declaration
- `New Type[count]` allocates `count` elements. The count may be an expression. The returned pointer names the first element
- `Type *name = New Type[] = { ... }` allocates a primitive heap array from a brace initializer
- `New Class` and `New Class(args)` allocate a class, store the vptr, and run the matching constructor
- `Type *name = New Class[count]` allocates a count cookie, default-constructs each class element, and returns a pointer to the first element

`New Class(args)` is a full expression and returns a pointer to the constructed heap object:

```text
Box *box = New Box(4)
```

Allocation size is rounded up to a multiple of 16. Size 0 becomes 1 before rounding. Abstract classes and interfaces cannot be allocated. See [Memory and Heap](Memory-and-Heap).

## `Del`

```text
Del pointer
Del this->pointer
Del this.pointer
```

`Del` releases one heap object.

If the pointer names a class, `Del` loads the destructor from the object's vtable and calls it, then calls `OperatorDelete`. A base pointer therefore runs the derived destructor. If the vtable destructor slot is 0, `Del` skips the destructor call.

The pointer is not cleared.

## `DelArr`

```text
DelArr pointer
DelArr this->pointer
DelArr this.pointer
```

`DelArr` releases a heap array.

- Primitive array: subtracts the 8-byte count cookie from the pointer `New` returned, then calls `OperatorDeleteArray` with that original allocation address
- Class array: reads the count cookie, destroys elements from last to first through each vtable, then calls `OperatorDeleteArray` with the original allocation address
- `Null`: no-op

## `Sizeof`

```text
Sizeof(UInt_64)
Sizeof(UInt_64 *)
Sizeof(name)
Sizeof(Box)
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

## `Length`

```text
name.Length
ptr.Length
```

`Length` is the element count of an array.

- Stack array: compile-time count
- Heap array created with `New`: loads the count cookie that sits eight bytes before the first element

`Length` is written as a member of the array name. It is not a method call.

## `IsA`

```text
Bool ok = IsA(pointer, ClassName)
```

`IsA` returns `True` when the object's runtime type is `ClassName` or a class derived from `ClassName`.

The first argument is a pointer local. The second argument is a known class name. `IsA` loads the object's vptr, reads the type id in vtable slot 0, and compares that id with the named class and its descendants.

## `TypeOf`

```text
UInt_64 id = TypeOf(pointer)
```

`TypeOf` returns the type id stored in the object's vtable. The value matches the class symbol id assigned during compilation.

## `FnAddr`

```text
UInt_64 addr = FnAddr(FunctionName)
UInt_64 (*typed)(UInt_64 n) = FnAddr(FunctionName)
addr(args)
typed(args)
```

`FnAddr` yields the absolute address of an Arctyx function. The address may be stored in an integer local or a typed function pointer and called. A typed function-pointer initializer must be `FnAddr(Func)`.

## `DataAddr`

```text
UInt_64 addr = DataAddr(global)
```

`DataAddr` yields the absolute address of a `.data` variable.

## `Syscall`

```text
UInt_64 result = Syscall(number, arg1, arg2, arg3, arg4, arg5, arg6)
```

`Syscall` issues a kernel call. The first argument is the syscall number. Up to six further arguments are passed. The result is the kernel return value.

`Syscall` is accepted for `--target linux`. The compiler also accepts it for `--target macos`, but Darwin does not provide a stable syscall ABI. Windows rejects `Syscall`.

## `Mv`

```text
Buf b(Mv a)
dst = Mv src

Buf(Mv Buf &src)
Void =(Mv Buf &src)
```

`Mv` marks a move source. In a constructor or assignment declaration, the move parameter must be a reference. See [Move, Copy, and Operator Overloads](Move-Copy-and-Operators) and [References](References).

## Heap operators

The heap unit must define these functions. User code calls them through `New`, `Del`, and `DelArr`.

```text
UInt_64 OperatorNew(UInt_64 size)
Void OperatorDelete(UInt_64 ptr)
Void OperatorDeleteArray(UInt_64 ptr)
```

The compiler looks up `ehs::Heap::OperatorNew` and the other `ehs::Heap::` names first, then the unqualified names. The shipped heap units declare those operators inside `Namespace ehs` and `Namespace Heap`.

## `Main`

```text
UInt_8 Main()
UInt_8 Main(Const Char_8 *args)
```

`Main` is the executable entry. It must be a global function outside every namespace. The returned integer becomes the process exit code. Libraries do not require `Main`.
