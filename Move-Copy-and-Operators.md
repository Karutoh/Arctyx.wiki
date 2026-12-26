# Move, Copy, and Operator Overloads

## Copy

If a class has no user-defined move, assigning or initializing one object from another copies the object bytes, unless a copy constructor or copy assignment is defined.

```text
Pair t = s
```

A copy constructor is a constructor whose parameter is the class type, a pointer to that class, or a reference to that class.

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

A pointer form such as `Mv Buf *src` is rejected with `Mv parameters are references. Write 'Mv Buf &name'.` Members of the source use `.`, as in `src.len`.

The compiler also moves when it can prove the source is a temporary: returning a class object, or assigning from a call. If the class has no user move, the compiler moves by copying the bytes and zeroing the source.

`Buf z(Mv y)` works even when the class has no move constructor.

If a class defines a move and defines no copy, copying a named object is an error:

```text
Cannot copy Buf; the class defines a move and no copy.
Cannot copy-assign Buf; the class defines a move and no copy.
```

A moved-from object is still destroyed.

## Operator overloads

A class may overload:

`=`, `+`, `-`, `*`, `/`, `%`, `<`, `>`, `<=`, `>=`, `==`, `!=`, `&&`, `||`, `&`, `|`, `^`, `<<`, `>>`, `++`, `--`, `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>=`, `[]`

```text
UInt_64 +(Buf *other)
{
	Return this->len + other->len
}

If (c + d == 13)
	Return 0
```

The method name is the operator. The left operand is `this`. The right operand is typically a pointer to the other object.

Assignment may be overloaded in copy and move form. A named right-hand object uses the copy operator when one exists. `Mv` or a temporary uses the move operator.

A load such as `bag[i]` calls `operator[]`. Assignment `bag[i] = v` stores through a pointer or reference returned by `operator[]`. A reference return is written `UInt_64 &[](UInt_64 i)`.

Operators may be marked `Virt`. A derived class with the same operator and the same parameters overrides that slot. Dispatch through a base pointer follows the object's vtable. Pointer arithmetic on a class pointer moves the pointer; write `*p + b` to invoke the class operator.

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

The destination type is the operator name, followed by empty `()`. The same overload is used for an implicit conversion and for an explicit cast. An implicit conversion applies when a named class local or `this` is used where the destination type is expected.

`Const` on the destination is part of the written type. After `Const` is stripped, `Const Char_8 *` matches a `Char_8 *` destination. Mark the operator `Const` after `()` to convert a `Const` object: `Const Char_8 *() Const`.

A class may define one conversion for each destination type and pointer form. A derived class inherits conversions from its parent. A conversion may be `Virt`.
