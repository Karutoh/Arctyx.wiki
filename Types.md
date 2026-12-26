# Types

## Primitives

| Type | Size | Notes |
| --- | --- | --- |
| `Bool` | 1 | `True` is 1, `False` is 0 |
| `Byte` | 1 | unsigned |
| `Char_8` | 1 | unsigned character |
| `Char_16` | 2 | unsigned character |
| `Char_32` | 4 | unsigned character |
| `UInt_8` | 1 | unsigned integer |
| `UInt_16` | 2 | unsigned integer |
| `UInt_32` | 4 | unsigned integer |
| `UInt_64` | 8 | unsigned integer |
| `SInt_8` | 1 | signed integer |
| `SInt_16` | 2 | signed integer |
| `SInt_32` | 4 | signed integer |
| `SInt_64` | 8 | signed integer |
| `Float_32` | 4 | IEEE-754 single |
| `Float_64` | 8 | IEEE-754 double |
| `Void` | 0 | function result with no value |

Primitive names are case-sensitive. Integer values convert to float in mixed expressions and assignments. Float-to-integer conversion truncates toward zero.

## Pointers

```text
UInt_64 *p
Char_8 *text
Box *box
Const UInt_64 *frozen
UInt_64 * Const bound
Const UInt_64 * Const both
```

A pointer is 8 bytes on the supported 64-bit targets. `Null` is the null pointer constant.

`Const T *` freezes the pointee. The pointer may be reassigned. `T * Const` freezes the binding. The pointee may still be written. `Const T * Const` freezes both.

## References

```text
UInt_64 n = 4
UInt_64 &r = n
r = 7
```

A reference names an existing lvalue. Writes through the reference update that object. A reference initializer or argument must be an lvalue.

## Arrays

```text
UInt_8 buf[4]
UInt_64 hits[2] = {592, 700}
UInt_8 unsized[] = {7, 8, 9}
Inner items[2]
Char_8 name[32] = "ok"
```

A stack or global array has a fixed element count. Storage is `N` times the element size. An unsized array needs a brace initializer. Extra elements are an error. Missing elements are zero. Stack arrays of classes are allowed and default-construct each element.

`name.Length` is the element count of a stack array or a heap array created with `New`. `Sizeof(name)` of a stack array is the full array size in bytes.

Heap arrays use `New`:

```text
UInt_8 *heap = New UInt_8[4]
UInt_8 *filled = New UInt_8[] = {1, 2, 3}
Inner *items = New Inner[2]
```

`New Class[N]` default-constructs each class element. Heap array initializers require a primitive element type.

## Classes and interfaces

A class value is an object. A class pointer is `ClassName *`. Every class object begins with an 8-byte vptr. See [Classes](Classes) and [Inheritance and Interfaces](Inheritance-and-Interfaces).

An `Interface` is an abstract class type and cannot be constructed.

## Structs, enums, templates

A `Struct` groups fields. Enum members are `UInt_64` constants named `EnumName::Member`. `Box<UInt_64>` and `Slot<7>` are template instantiations. `Alias Box64 = Box<UInt_64>` names an instantiation.

## Function pointers

```text
UInt_64 (*typed)(UInt_64 n) = FnAddr(Twice)
typed(5)
```

An untyped integer local may also hold `FnAddr` and be called.

## Sizeof

```text
Sizeof(UInt_64)
Sizeof(UInt_64 *)
Sizeof(nums)
```

`Sizeof` yields the allocation size in bytes.

## Casts

```text
UInt_16 *words = (UInt_16 *)buf
UInt_64 n = (UInt_64)3.9
```

A cast such as `(Char_8 *)raw` is not an lvalue. Assign the result to a named pointer before passing that pointer as a reference.

A C-style cast of a class object uses the class conversion operator when one exists. See [Move, Copy, and Operator Overloads](Move-Copy-and-Operators).
