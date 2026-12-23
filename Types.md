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

Primitive names are case-sensitive.

## Pointers

```text
UInt_64 *p
Char_8 *text
Box *box
```

A pointer is 8 bytes on the supported 64-bit targets. `T *` can point at a primitive, a class, a struct, or another pointer. `Null` is the null pointer constant with value 0.

## Arrays

```text
UInt_8 buf[4]
Char_8 name[32]
UInt_64 table[3]
UInt_8 init[4] = {10, 20, 30, 40}
UInt_64 hits[2] = {592, 700}
UInt_8 unsized[] = {7, 8, 9}
```

A local or global array has a fixed element count. `N` is the number of elements. Storage is `N` times the element size, so `UInt_64 table[3]` occupies 24 bytes. An unsized array needs a brace initializer. Extra elements are an error. Missing elements are zero.

A string initializer fills a `Char_8` array from the literal.

Heap arrays use `New`:

```text
UInt_8 *heap = New UInt_8[4]
UInt_64 *words = New UInt_64[4]
UInt_8 *filled = New UInt_8[] = {1, 2, 3}
```

`New T[N]` allocates `N` elements of `T`. `New Class[N]` default-constructs each class element. Heap array initializers require a primitive element type.

## Classes

A class value is an object. A class pointer is `ClassName *`. Classes reserve a leading 8-byte type id used by `IsA` and `TypeOf`. See [Classes](Classes).

## Structs

A struct is a field group. See [Structs](Structs).

## Enums

Enum members are `UInt_64` constants named `EnumName::Member`. See [Namespaces and Enums](Namespaces-and-Enums).

## Templates and aliases

`Box<UInt_64>` is a class type generated from `Box<T>`. `Alias Box64 = Box<UInt_64>` makes `Box64` another name for that instantiation. See [Templates and Aliases](Templates-and-Aliases).

## User-defined type names

A class or struct name used as a type is recognized after the declaration is parsed. In some positions the tokenizer first treats an unknown name as an identifier and then promotes the preceding identifier to a type when a name follows.

## Casts

A C-style cast reinterprets or converts a value:

```text
UInt_16 *words = (UInt_16 *)buf
UInt_64 n = (UInt_64)3.9
```

Integer-to-float and float-to-integer conversions are available in assignments, arguments, and casts. Float-to-integer conversion truncates toward zero, so `(UInt_64)3.9` is `3`.

## `Const` in parameter lists

`Const` may appear on a parameter:

```text
UInt_8 Main(Const Char_8 *args)
```

The declaration modifier `Const` makes a binding immutable after initialization. See [Visibility, Static, and Const](Visibility-Static-and-Const).
