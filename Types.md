# Types

## Primitive types

| Type | Size | Signedness | Role |
| --- | --- | --- | --- |
| `Bool` | 1 | unsigned | `True` is 1, `False` is 0 |
| `Byte` | 1 | unsigned | raw byte |
| `Char_8` | 1 | unsigned | 8-bit character |
| `Char_16` | 2 | unsigned | 16-bit character |
| `Char_32` | 4 | unsigned | 32-bit character |
| `UInt_8` | 1 | unsigned | integer |
| `UInt_16` | 2 | unsigned | integer |
| `UInt_32` | 4 | unsigned | integer |
| `UInt_64` | 8 | unsigned | integer |
| `SInt_8` | 1 | signed | integer |
| `SInt_16` | 2 | signed | integer |
| `SInt_32` | 4 | signed | integer |
| `SInt_64` | 8 | signed | integer |
| `Float_32` | 4 | signed | IEEE-754 single |
| `Float_64` | 8 | signed | IEEE-754 double |
| `Void` | 0 | | function result with no value |

Primitive names are case-sensitive. `uint_64` reports `'uint_64' is not valid; the primitive is 'UInt_64'.`

Integers convert to float in mixed expressions. Integer assignment from a float truncates toward zero, so `(UInt_64)3.9` is `3`. `Float_64 d = 4` stores `4.0`.

`Bool` stores `True` as `1` and `False` as `0`. A numeric zero is also false in a condition.

## Pointer types

```text
T *
Const T *
T * Const
Const T * Const
```

A pointer is 8 bytes on every supported target. `T` may be a primitive, class, struct, interface, or another pointer. `Null` is the null pointer. `'null'` is rejected with `'null' is not valid; use 'Null'.`

`&name` produces a pointer. `*p` dereferences. `p[i]` scales by the pointee size.

`Const T *` freezes the pointee. The pointer may be reassigned. `T * Const` freezes the pointer binding. The pointee may still be written. `Const T * Const` freezes both.

```text
Const UInt_64 *frozen = &value
UInt_64 * Const bound = &value
Const UInt_64 * Const both = &value
```

See [Visibility, Static, and Const](Visibility-Static-and-Const).

## Reference types

```text
T &name
```

A reference names an existing lvalue. Uses of the name read or write the referred object. See [References](References).

## Array types

```text
T name[N]
T name[] = { ... }
T *heap = New T[N]
Class items[N]
Class *heapItems = New Class[N]
```

A stack or global array has a fixed count. Storage is `N` times the element size. `name.Length` is the element count. `Sizeof(name)` of a stack array is the full array size.

## Class types

A class value is an object. `ClassName *` is a class pointer. Every class object begins with an 8-byte vptr. See [Classes](Classes).

## Interface types

An interface is an abstract class type. `InterfaceName *` may point at a concrete class that implements the interface. An interface cannot be constructed.

## Struct types

A struct is a field group. See [Structs](Structs).

## Enum types

Enum members are `UInt_64` constants named `EnumName::Member`.

## Template types

```text
Box<UInt_64>
Slot<7>
Vector<Str<Char_8>>
```

The generated name uses `$`, as in `Box$UInt_64`. See [Templates and Aliases](Templates-and-Aliases).

## Function pointer types

```text
UInt_64 (*typed)(UInt_64 n) = FnAddr(Twice)
```

An integer local may also hold `FnAddr` and be called.

## Casts

```text
(UInt_16 *)buf
(UInt_64)3.9
(Const Char_8 *)text
```

A class cast uses a conversion operator when the operand is a named class local or `this`. A cast is not an lvalue.
