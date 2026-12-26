# Move, Copy, and Operator Overloads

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

Those forms are copy constructors. Reference parameters are documented on [References](References).

## Move

`Mv` marks a move source. A move parameter is a reference:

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

Buf a(4)
Buf b(Mv a)
b = Mv a
```

A pointer form such as `Mv Buf *src` is rejected:

```text
Mv parameters are references. Write 'Mv Buf &name'.
```

Members of the source use `.`, as in `src.len`.

If a class defines a move and no copy, copying a named object is rejected:

```text
Cannot copy Buf; the class defines a move and no copy.
Cannot copy-assign Buf; the class defines a move and no copy.
```

A moved-from object is still destroyed at scope end.

## Assignment of classes that need destruction

If a class needs destruction and defines no assignment operator, assignment destroys the destination first and then copies or moves the source. See [Classes](Classes).

## Operator overloads

```text
UInt_64 +(Num *o)
UInt_64 -(Num *o)
Void =(Num *src)
Void +=(Num *o)
Void ++()
UInt_64()
UInt_64 *[](UInt_64 i)
UInt_64 &[](UInt_64 i)
```

Overloadable operators include arithmetic, compound assignment, increment, decrement, assignment, indexing, and conversion.

```text
Num a(2)
Num b(3)
If (a + b != 5)
	Return 1
a += b
++a
UInt_64 n = a
```

A conversion operator is written as the destination type and empty `()`:

```text
Virt UInt_64()
{
	Return this->v
}
```

Conversion operators cannot be `Static` and cannot return `Void`. A class may have one conversion to a given destination. Conversion applies to a named class local or `this`.

## Virtual operators

```text
Virt UInt_64 +(Num *o)
```

A derived class overrides a `Virt` operator with the same signature. `Num *p = &derived; *p + b` uses the derived operator. `p + b` moves the pointer and is rejected when that mix is invalid:

```text
Pointer arithmetic needs an integer offset. Dereference the pointer to use a class operator.
```

Write `*p + b` to invoke a class operator through a pointer.

## Indexing

A load such as `bag[i]` calls `operator[]`. Assignment `bag[i] = v` stores through a pointer or reference returned by `operator[]`. A pointer return is written `UInt_64 *[](UInt_64 i)`. A reference return is written `UInt_64 &[](UInt_64 i)`. If the overload returns neither, assignment reports:

```text
[] assignment needs a pointer or reference return from operator[].
```

## Missing operators

Using an operator the class does not define reports `Class 'T' has no + operator.` or the matching operator name.
