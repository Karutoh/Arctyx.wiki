# Variables, Pointers, and Arrays

## Local variables

```text
UInt_64 n = 4
UInt_64 m
Float_64 x = 1.5
Bool ok = True
UInt_64 &r = n
UInt_8 test = 5, a = 2
Const UInt_64 k = 7
Static UInt_64 calls = 0
```

A local belongs to the block that declares it. Several locals of the same type may share a declaration. A scalar without an initializer keeps whatever bits the storage already holds. A `Const` local needs an initializer. Assignment to a `Const` local reports `Cannot assign to Const 'k'.`

A reference local uses `T &name` and needs an lvalue initializer. See [References](References).

A `Static` local is stored in `.data`, initialized once, and keeps its value across calls.

## Global variables

```text
UInt_64 counter = 0
Float_64 g = 1.5
UInt_8 table[4] = {10, 20, 30, 40}
Const UInt_64 tag = 9
Box gbox(4)
```

Globals live in `.data`. A literal `Const` global is an immediate. A class global is constructed before `Main`.

## Pointers

```text
UInt_64 value = 10
UInt_64 *p = &value
*p = 20
UInt_64 n = *p
p[0] = 30

UInt_64 *empty = Null
```

`&` takes an address. `*` dereferences. Pointer indexing scales by the pointee size.

```text
Const UInt_64 *frozen = &value
UInt_64 * Const bound = &value
```

`frozen` may be reassigned. A store through `*frozen` reports `Cannot write through Const 'frozen'.` `bound` may store through `*bound`. Reassignment of `bound` reports `Cannot assign to Const 'bound'.`

```text
Box local(4)
Box *heap = New Box(4)
local.value = 4
heap->value = 4
```

## Arrays

```text
Char_8 buf[4]
buf[0] = 65
UInt_64 hits[3] = {592, 700, 1}
UInt_8 unsized[] = {7, 8, 9}
Char_8 name[] = "ok"
Inner items[2]
items[1].value = 11
```

The index may be an expression. Indexing is unchecked. A sized array zero-fills missing elements. Extra initializers report `Too many initializers for array name.` An unsized array needs a brace initializer, otherwise the compiler reports `Unsized array name needs a brace initializer.`

A stack class array such as `Inner items[2]` default-constructs each element.

```text
UInt_8 *heap = New UInt_8[4]
UInt_8 *filled = New UInt_8[] = {1, 2, 3}
Item *heapItems = New Item[3]
heapItems[1].value = 11
holder.items[0].value = 4
```

Heap array brace initializers require a primitive element type.

```text
nums.Length
Sizeof(nums)
For (UInt_64 n : nums)
```

## Member chains

```text
o.inner.value
items[i].inner.field
Make().value
holder.items[0].Get()
```

## Addresses for calls

```text
Fill(&x)
Inc(x)
```

A pointer parameter receives an address. A reference parameter receives an lvalue. See [References](References).

## String-initialized locals

```text
Char_8 text[] = "x64"
Return text
```

Those arrays live in `.data`, so the returned address remains valid. Returning the address of an ordinary stack local is unsafe after the function returns.
