# Move, Copy, and Operator Overloads

## Copy

If a class has no user-defined move, assigning or initializing one object from another copies the object bytes, unless a copy constructor or copy assignment is defined.

```text
Pair t = s
```

A copy constructor is a constructor whose parameter is the class type, a pointer to that class, or a reference to that class.

## Move constructors

A move constructor takes `Mv` and a reference to the class. The required form is:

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
}

Buf a(4)
Buf b(Mv a)
```

`Mv` parameters are references. A pointer form such as `Mv Buf *src` is rejected with `Mv parameters are references. Write 'Mv Buf &name'.`

After the move, `a` is left in the state the constructor wrote. The usual pattern zeros the source fields. Members of the source use `.`, as in `src.len`.

`Mv` in a constructor call is explicit:

```text
Buf b(Mv a)
```

## Move assignment

```text
Void =(Mv Buf &src)
{
	this->len = src.len
	src.len = 0
}

c = Mv b
```

## Implicit move

The compiler moves when it can prove the source is a temporary:

```text
Buf Make(UInt_64 n)
{
	Buf t(n)
	Return t
}

Buf d = Make(7)
d = Make(9)
```

Returning a class object and assigning from a call both use move when a move constructor or move assignment exists. If the class has no user move, the compiler moves by copying the bytes and zeroing the source.

## Copy after a user move

If a class defines a move and defines no copy constructor or copy assignment, copying a named object is an error:

```text
Cannot copy Buf; the class defines a move and no copy.
Cannot copy-assign Buf; the class defines a move and no copy.
```

Use `Mv` for named objects, or add a copy constructor and copy assignment.

## Default move

`Buf z(Mv y)` works even when the class has no move constructor. The compiler transfers the bytes and zeros the source.

## Operator overloads

A class may overload these operators:

`=`, `+`, `-`, `*`, `/`, `%`, `<`, `>`, `<=`, `>=`, `==`, `!=`, `&&`, `||`, `&`, `|`, `^`, `<<`, `>>`, `++`, `--`, `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>=`, `[]`

```text
Class Buf
{
	UInt_64 Len()
	{
		Return this->len
	}

	UInt_64 +(Buf *other)
	{
		Return this->len + other->len
	}

	Bool ==(Buf *other)
	{
		If (this->len == other->len)
			Return True
		Return False
	}
}

If (c + d == 13)
	Return 0
```

The method name is the operator. The left operand is `this`. The right operand is the parameter, typically a pointer to the other object.

Assignment may be overloaded in both copy and move form:

```text
Void =(Buf *src)
{
	...
}

Void =(Mv Buf &src)
{
	...
}
```

A load such as `bag[i]` calls `operator[]`. Assignment `bag[i] = v` stores through a pointer or reference returned by `operator[]`. A reference return is written `UInt_64 &[](UInt_64 i)`.

Operators and conversion operators may be marked `Virt`. A derived class with the same operator and the same parameters overrides that slot. A call through a base pointer dispatches to the derived operator. A non-`Virt` operator binds to the static type of the pointer.

## Conversion operators

A class may convert to another type with a cast overload. The destination type is the operator name, followed by empty `()`. The operator returns the converted value.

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

The same overload is used for an implicit conversion and for an explicit cast. An implicit conversion applies when a class object or `this` is used where the destination type is expected: a function argument, a local initializer, an assignment, or a `Return`. A C-style cast such as `(UInt_64)t` or `(Const Char_8 *)t` uses that overload as well.

`Const` on the destination is part of the written type. After `Const` is stripped, `Const Char_8 *` matches a `Char_8 *` destination. To let a `Const` object convert, mark the operator `Const` after `()`: `Const Char_8 *() Const`.

A derived class inherits conversions from its parent. A class may define one conversion for each destination type and pointer form.

A conversion may be `Virt`. Dispatch through a base pointer uses the derived conversion.

## Overload selection

A named right-hand object uses the copy operator when one exists. `Mv` or a temporary uses the move operator. If only one assignment operator exists, the compiler uses the available match when the rules above allow it.
