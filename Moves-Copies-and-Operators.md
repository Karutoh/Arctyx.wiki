# Moves, copies, and operators

A class value can be copied, moved, assigned, or used with an operator. `tests/move.arc`, `tests/move_copy_error.arc`, and `tests/operator_override.arc` are the walkthroughs.

## Copy

If a class has no user-defined move, initializing or assigning one object from another copies the object bytes, unless a copy constructor or copy assignment is defined.

```text
Pair t = s
t = s
```

A copy constructor is a constructor whose only parameter is a pointer or a reference to that class:

```text
Buf(Buf *src)
Buf(Buf &src)
```

## Move

`Mv` marks a move source. The move parameter is a reference:

```text
Class Buf
{
	UInt_64 len

	Buf(UInt_64 n)
	{
		this->len = n
	}

	Buf(Mv Buf &src)
	{
		this->len = src.len
		src.len = 0
	}

	Void =(Mv Buf &src)
	{
		this->len = src.len
		src.len = 0
	}
}

Buf a(3)
Buf b(Mv a)
If (b.len != 3)
	Return 1
If (a.len != 0)
	Return 2

Buf c(7)
b = Mv c
```

Members of the source use `.`, as in `src.len`. A pointer form reports `Mv parameters are references. Write 'Mv Buf &name'.` See [References](References).

If a class defines a move and no copy, copying a named object is rejected. `tests/move_copy_error.arc` writes `Buf b = a` after defining only a move constructor:

```text
Cannot copy Buf; the class defines a move and no copy.
Cannot copy-assign Buf; the class defines a move and no copy.
```

A moved-from object is still destroyed at scope end.

## Assignment of classes that need destruction

If a class needs destruction and defines no assignment operator, assignment destroys the destination first and then copies or moves the source. [Objects](Objects) shows `live = next` destroying the old `live`.

## Operator overloads

```text
Virt UInt_64 +(Num *o)
UInt_64 -(Num *o)
Virt Void =(Num *src)
Virt Void +=(Num *o)
Virt Void ++()
Virt UInt_64()
UInt_64 *[](UInt_64 i)
UInt_64 &[](UInt_64 i)
```

```text
Num a(2)
Num b(3)
If (a + b != 5)
	Return 1
a += b
++a
UInt_64 n = a
```

Overloadable operators include arithmetic, compound assignment, increment, decrement, assignment, indexing, and conversion. `a - b` when `a` is `2` and `b` is `3` wraps to `18446744073709551615` because the result type is `UInt_64`.

A conversion operator is written as the destination type and empty `()`. Conversion operators cannot be `Static` and cannot return `Void`. A class may have one conversion to a given destination. Conversion applies to a named class local or `this`. `UInt_64 n = t` uses the conversion. `n = *p` does the same through a dereference.

## Virtual operators

A derived class overrides a `Virt` operator with the same signature. `Twice` overrides `+`, so `t + b` is `105` and `*p + b` is also `105` when `p` points at `t`. `-` on `Num` is not `Virt`, so `*p - b` still uses `Num.-` and returns `18446744073709551615`. `Hidden.-` hides the base operator for a `Hidden` receiver, returning `12`, while `*hp - b` returns `5`.

`++p` on a class pointer moves the pointer. Write `++*p` to invoke the class increment.

`p + b` reports `Pointer arithmetic needs an integer offset. Dereference the pointer to use a class operator.`

Pure operators work the same way as pure methods:

```text
Virt UInt_64 +(Shape *o) = Null
Virt UInt_64() = Null
```

`Square` implements them. `Shape *sh = &sq` can call `sh->Area()`, and `n = *sh` uses the conversion.

## Indexing

A load such as `bag[i]` calls `operator[]`. Assignment `bag[i] = v` stores through a pointer or reference returned by `operator[]`.

## Missing operators

Using an operator the class does not define reports `Class 'T' has no + operator.` or the matching operator name.
