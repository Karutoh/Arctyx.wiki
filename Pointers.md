# Pointers

A pointer holds an address. This chapter walks through the const-pointer tests, then the object-pointer forms.

## Address, dereference, and index

```text
UInt_64 value = 10
UInt_64 *p = &value
*p = 20
UInt_64 n = *p
p[0] = 30
UInt_64 *empty = Null
```

`&` takes an address. `*` dereferences. Pointer indexing scales by the pointee size. `Null` is zero. `!p` is `True` when `p` is `Null`.

A pointer parameter receives an address:

```text
UInt_64 WriteThrough(UInt_64 *p, UInt_64 v)
{
	*p = v
	Return *p
}

WriteThrough(&a, 4)
```

A reference parameter is different: the call passes the object itself. See [References](References).

## `Const T *` freezes the value

`tests/const_ptr.arc` binds a pointer to a constant pointee:

```text
UInt_64 a = 3
UInt_64 b = 9
Const UInt_64 *p = &a
If (*p != 3)
	Return 1
p = &b
If (*p != 9)
	Return 2
```

`p` may be reassigned. A store through `*p` is rejected with `Cannot write through Const 'p'.` A function that takes `Const UInt_64 *` may read the pointee. Passing that pointer to a `UInt_64 *` parameter reports `Cannot pass Const pointer to mutable 'WriteThrough'.`

The same spelling works for class pointers. `Const Box *bp = &box` may call `bp->Get()` when `Get` is a `Const` method. `bp->Set(8)` is rejected.

## `T * Const` freezes the binding

`tests/const_ptr_binding.arc` freezes the pointer itself:

```text
UInt_64 * Const p = &a
*p = 4
If (a != 4)
	Return 2
```

`*p` may still be written. Reassignment of `p` reports `Cannot assign to Const 'p'.` `Const UInt_64 * Const cp` freezes both the pointee and the binding.

A `Const` pointer binding needs an initializer. `T * Const` with no name after `*` reports `Const pointer needs a name after '*'.`

Pointer fields use the same spellings:

```text
UInt_64 * Const slot
Const UInt_64 * frozen
```

## Object pointers

```text
Box local(4)
Box *heap = New Box(4)
local.value = 4
heap->value = 4
```

Use `.` on an object and `->` on a pointer. `++p` on a class pointer moves the pointer. Write `++*p` or `*p + b` to invoke a class operator through that pointer.

## Addresses of `Const` locals

`&constLocal` produces an address. A later store through that pointer can change the local. [Machine limits](Machine-Limits) records that gap.
