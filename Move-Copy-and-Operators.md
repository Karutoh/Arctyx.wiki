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

`Ctor` lookup treats those forms as copy constructors. A by-value parameter such as `Buf(Buf src)` is a different constructor shape. Reference parameters are documented on [References](References).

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

The compiler also moves when it can prove the source is a temporary: returning a class object, or assigning from a call. If the class has no user move, the compiler moves by copying the bytes and zeroing the source.

`Buf z(Mv y)` works even when the class has no move constructor. In that case the compiler uses the same byte move.

If a class defines a move and defines no copy, copying a named object is an error:

```text
Cannot copy Buf; the class defines a move and no copy.
Cannot copy-assign Buf; the class defines a move and no copy.
```

A moved-from object is still destroyed. Pointer fields are released only if the destructor does so.

## Operator overloads

A class may overload:

```text
= + - * / % < > <= >= == != && || & | ^ << >> ++ --
+= -= *= /= %= &= |= ^= <<= >>= []
```

`!`, `~`, `?`, and `.` are not overloadable.

```text
UInt_64 +(Buf *other)
{
	Return this->len + other->len
}

If (c + d == 13)
	Return 0
```

The method name is the operator. The left operand is `this`. The right operand is typically a pointer to the other object.

`++` and `--` take empty `()`. Assignment may be overloaded in copy and move form. A named right-hand object uses the copy operator when one exists. `Mv` or a temporary uses the move operator.

A load such as `bag[i]` calls `operator[]`. Assignment `bag[i] = v` stores through a pointer or reference returned by `operator[]`. A pointer return is written `UInt_64 *[](UInt_64 i)`. A reference return is written `UInt_64 &[](UInt_64 i)`. If the overload returns neither, assignment reports:

```text
[] assignment needs a pointer or reference return from operator[].
```

Operators may be marked `Virt`. A derived class with the same operator and the same parameters overrides that slot. Dispatch through a base pointer follows the object's vtable. A derived operator that is not marked `Virt` still overrides a virtual base operator of the same signature.

Pointer arithmetic on a class pointer moves the pointer:

```text
++p
```

Write `*p + b` to invoke a class operator through a pointer. Mixing a pointer offset with a class operator is rejected with `Pointer arithmetic needs an integer offset. Dereference the pointer to use a class operator.`

## Conversion operators

```text
Class Text
{
	Priv Char_8 *data
	UInt_64 len

	Const Char_8 *()
	{
		Return this->data
	}

	UInt_64()
	{
		Return this->len
	}
}

Text t
Char_8 *p = t
UInt_64 n = t
UInt_64 m = (UInt_64)t
```

The destination type is the operator name, followed by empty `()`. The same overload is used for an implicit conversion and for an explicit cast. An implicit conversion applies when a named class local or `this` is used where the destination type is expected. A temporary class value is not converted.

`Const` on the destination is part of the written type. After `Const` is stripped, `Const Char_8 *` matches a `Char_8 *` destination. Mark the operator `Const` after `()` to convert a `Const` object: `Const Char_8 *() Const`.

A class may define one conversion for each destination type and pointer form. A second conversion to the same destination is rejected with `Class 'T' already has a conversion to ...`. A derived class inherits conversions from its parent. A conversion may be `Virt`. Conversion operators cannot be `Static` and cannot return `Void`.
