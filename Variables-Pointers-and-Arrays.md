# Variables, Pointers, and Arrays

## Locals

```text
UInt_64 n = 4
UInt_64 m
Float_64 x = 1.5
Bool ok = True
```

A local may be declared with or without an initializer. Locals are scoped to the block that declares them. A later local with the same name in an outer block is a different slot.

Several locals of the same type may share a declaration:

```text
UInt_8 test = 5, a = 2
```

## Globals

```text
UInt_64 counter = 0
Float_64 g = 1.5
UInt_8 table[4] = {10, 20, 30, 40}
UInt_64 hits[2] = {592, 700}
```

Globals live in `.data`. A `Const` global with a literal initializer becomes an immediate constant.

A class global is constructed at startup. Constructor arguments run before `Main`:

```text
Box g(4)
Box empty
```

See [Classes](Classes).

## Pointers

```text
UInt_64 value = 10
UInt_64 *p = &value
UInt_64 n = *p
*p = 20
```

`&` takes the address of a local or global. `*` loads or stores through a pointer. `Null` is a null pointer:

```text
UInt_64 *empty = Null
If (empty == Null)
	Return
```

Member access on a pointer uses `->`. Member access on an object uses `.`:

```text
Box *heap = New Box()
heap->value = 4
Box local(4)
local.value = 4
```

## Arrays and indexing

```text
Char_8 buf[4]
buf[0] = 65
UInt_64 idx = 0
buf[idx + 1] = 66
UInt_8 b = buf[2]

UInt_64 hits[3]
hits[0] = 592
UInt_64 y = hits[0]
```

The index may be an expression. Indexing scales by the element size. A `UInt_64` array stores and loads full 8-byte elements, so `hits[0] = 592` keeps the value 592.

A pointer also supports indexing. The index scales by the pointee size:

```text
UInt_8 *heap = New UInt_8[4]
heap[1] = 7
UInt_64 *words = New UInt_64[4]
words[1] = 700
```

## Address of a local for out-parameters

```text
Void Fill(UInt_64 *out)
{
	*out = 300
	Return
}

UInt_64 Addr()
{
	UInt_64 x = 0
	Fill(&x)
	Return x
}
```

## Uninitialized storage

A scalar declaration without an initializer leaves the storage as the stack or `.data` provides it. The compiler currently emits no implicit zeroing for ordinary uninitialized scalars.

A sized array declaration zero-fills missing elements. `UInt_64 hits[3]` starts with three zeros.

## Lifetime of string-initialized locals

```text
Char_8 *Name()
{
	Char_8 text[] = "x64"
	Return text
}
```

String-initialized local arrays are stored in `.data`, so returning their address remains valid after the function returns.
