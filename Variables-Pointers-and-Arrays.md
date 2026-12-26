# Variables, Pointers, and Arrays

## Locals

```text
UInt_64 n = 4
UInt_64 m
Float_64 x = 1.5
Bool ok = True
UInt_64 &r = n
UInt_8 test = 5, a = 2
```

A local may be declared with or without an initializer. Locals are scoped to the block that declares them. Several locals of the same type may share a declaration. A reference local must be initialized from an lvalue.

A scalar declaration without an initializer leaves the storage as the stack provides it. A sized array declaration zero-fills missing elements.

## Globals

```text
UInt_64 counter = 0
Float_64 g = 1.5
UInt_8 table[4] = {10, 20, 30, 40}
Box gbox(4)
```

Globals live in `.data`. A `Const` global with a literal initializer becomes an immediate constant. A class global is constructed at startup, before `Main`.

## Pointers

```text
UInt_64 value = 10
UInt_64 *p = &value
UInt_64 n = *p
*p = 20

UInt_64 *empty = Null
If (empty == Null)
	Return
```

`&` takes the address of a local or global. `*` loads or stores through a pointer.

`Const UInt_64 *p` may read `*p` and may be reassigned. A store through `p` is rejected. `UInt_64 * Const p` may write through `*p` and cannot be reassigned.

Member access on a pointer uses `->`. Member access on an object uses `.`:

```text
Box *heap = New Box()
heap->value = 4
Box local(4)
local.value = 4
```

## Indexing

```text
Char_8 buf[4]
buf[0] = 65
UInt_64 idx = 0
buf[idx + 1] = 66

UInt_8 *heap = New UInt_8[4]
heap[1] = 7

Inner items[2]
items[0].value = 4
Item *heapItems = New Item[3]
heapItems[1].value = 11
holder.items[0].value = 4
```

The index may be an expression. Indexing scales by the element size. Indexing is unchecked.

An indexed class element uses `.` for fields. Member chains such as `o.inner.value` and `items[i].inner.field` read or write nested fields.

```text
UInt_64 nums[3] = {1, 2, 3}
If (nums.Length != 3)
	Return 1
If (Sizeof(nums) != 24)
	Return 2
```

## Out-parameters and references

```text
Void Fill(UInt_64 *out)
{
	*out = 300
}

UInt_64 x = 0
Fill(&x)

Void Inc(UInt_64 &n)
{
	n = n + 1
}

Inc(x)
```

A pointer parameter receives an address. A reference parameter receives an lvalue without `&`.

## String-initialized locals

```text
Char_8 *Name()
{
	Char_8 text[] = "x64"
	Return text
}
```

String-initialized local arrays are stored in `.data`, so returning their address remains valid after the function returns. Returning the address of an ordinary stack local is unsafe.
