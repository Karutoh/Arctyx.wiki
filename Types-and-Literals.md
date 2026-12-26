# Types and literals

Every value has a type. This chapter starts from the literals in `tests/lang_features.arc` and `tests/float_impl.arc`, then lists the type forms a declaration can use.

## Integers, characters, and strings

```text
If (0x10 != 16)
	Return 1
If (0b1010 != 10)
	Return 2

Char_8 ch = 'A'
If (ch != 65)
	Return 3

Char_8 *s = "hi"
If (s[0] != 104)
	Return 11
```

Integer literals may be decimal, hexadecimal (`0x10` or `0X10`), or binary (`0b1010` or `0B1010`). A character literal is an integer value. `'A'` is `65`. Escapes: `\n`, `\t`, `\r`, `\0`, `\\`, `\'`. A literal longer than one character reports `Characters cannot extend to more than one.`

A string literal has type `Char_8 *`. Escapes also include `\"`, `\{`, and `\}`. String literals used as values live in `.data`. A `Char_8` array initialized from a string copies those bytes, including a trailing NUL. `==` on two `Char_8 *` values compares addresses.

## Floats

```text
Float_64 a = 1.5
Float_64 d = 4
UInt_64 u = (UInt_64)3.9
```

A float literal contains a decimal point. `Float_64 d = 4` stores `4.0`. Integers convert to float in mixed expressions. Integer assignment from a float truncates toward zero, so `(UInt_64)3.9` is `3`. A leading `-` is unary negation.

## Primitive types

| Type | Size | Role |
| --- | --- | --- |
| `Bool` | 1 | `True` is 1, `False` is 0 |
| `Byte` | 1 | raw byte |
| `Char_8` | 1 | 8-bit character |
| `Char_16` | 2 | 16-bit character |
| `Char_32` | 4 | 32-bit character |
| `UInt_8` `UInt_16` `UInt_32` `UInt_64` | 1, 2, 4, 8 | unsigned integers |
| `SInt_8` `SInt_16` `SInt_32` `SInt_64` | 1, 2, 4, 8 | signed integers |
| `Float_32` | 4 | IEEE-754 single |
| `Float_64` | 8 | IEEE-754 double |
| `Void` | 0 | function result with no value |

`Sizeof(UInt_64)` is `8`. `Sizeof(Char_8)` is `1`. `Sizeof(UInt_64 *)` is `8`.

## Other type forms

```text
UInt_64 n
UInt_64 *p
Const UInt_64 *frozen
UInt_64 * Const bound
UInt_64 &r
UInt_64 nums[3]
Box box
Box *heap
Named *iface
Point point
Color c
Box<UInt_64> box
Slot<7> slot
UInt_64 (*typed)(UInt_64 n)
```

A pointer is 8 bytes. `Null` is the null pointer. A reference names an existing lvalue; see [References](References). `Const T *` freezes the pointee. `T * Const` freezes the pointer binding. See [Pointers](Pointers) and [Access, static, and const](Access-Static-and-Const).

A class value is an object with an 8-byte vptr. An interface pointer may refer to a class that implements the interface. A struct is a field group with no vptr. Enum members are `UInt_64` constants. Template instantiations use `Name<Args>`. Function pointers hold `FnAddr`.

## Casts

```text
(UInt_16 *)buf
(UInt_64)3.9
(Const Char_8 *)text
```

A class cast uses a conversion operator when the operand is a named class local or `this`. A cast is not an lvalue, so it cannot initialize a reference.
