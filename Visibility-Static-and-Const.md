# Visibility, Static, and Const

Modifiers come before the declaration:

```text
Priv UInt_64 secret
Prot UInt_64 guarded
Static UInt_64 count
Const UInt_64 tag = 9
Static Const UInt_64 id = 1
Virt UInt_64 Eat()
```

A declaration may combine `Static` or `Const` with `Priv` or `Prot`. `Priv` and `Prot` together is an error. Duplicate modifiers are an error. `Virt` marks an instance method. See [Classes](Classes).

## Public by default

Every declaration is public unless it is marked `Priv` or `Prot`. `Pub` is rejected:

```text
Pub is not a keyword. Declarations are public unless marked Priv or Prot.
```

## Priv

`Priv` on a class or struct member is visible only inside that class or struct.

```text
Class Box
{
	Priv UInt_64 secret

	UInt_64 Secret()
	{
		Return secret
	}
}
```

Access from outside the class fails with `'secret' is Priv.`

`Priv` on a file-scope function or global stays visible inside the defining compilation. A consumer that imports that symbol from a library cannot use it.

Shared libraries hide `Priv` exports.

## Prot

`Prot` is valid only on class or struct members. A file-scope `Prot` declaration is an error.

A `Prot` member is visible inside the owning class and inside derived classes.

```text
Class Box
{
	Prot UInt_64 guarded
}

Class Kid : Box
{
	UInt_64 Guarded()
	{
		Return guarded
	}
}
```

Access from unrelated code fails with `'guarded' is Prot.`

## Static locals

```text
UInt_64 Bump()
{
	Static UInt_64 n = 0
	n = n + 1
	Return n
}
```

The first call initializes `n`. Later calls reuse the stored value. The compiler emits a `.data` slot and a once-guard for that local.

## Static class members

```text
Class Box
{
	Static UInt_64 count
	Static Const UInt_64 tag = 9

	Box()
	{
		count = count + 1
	}

	Static UInt_64 Count()
	{
		Return count
	}
}
```

A static member is one shared variable named `Class.member`. It is read and written as `count` inside the class. A static method is called as `Box::Count()`.

Static methods take no `this`. Inside the class, `Count()` still names the static method. Outside the class, `Box.Count()`, `box.Count()`, and `box->Count()` are rejected.

## File-scope Static

`Static` may mark a file-scope or namespace-scope function or global. Shared libraries hide those symbols from the native export table.

Consumers of a static `.arclib` can still see file-scope `Static` symbols in the current implementation. See [Current Limits](Current-Limits).

## Const

`Const` makes a binding immutable after initialization.

```text
Const UInt_64 k = 7
```

Assignment or increment of a `Const` local, parameter, global, or member is rejected:

```text
Cannot assign to Const 'k'.
```

A `Const` local needs an initializer. A file-scope `Const` needs a literal initializer: a number, a negated number, or `True` / `False`.

A literal `Const` global is compiled as an immediate. Reading it does not load from `.data`.

An instance `Const` field is a real field. The constructor may assign it while the constructor is running:

```text
Class Box
{
	Const UInt_64 tag

	Box()
	{
		this->tag = 9
	}
}
```

After construction, `this->tag = 1` is rejected.

`Static Const` class members with a literal initializer are immediate constants.

A `Const` class object keeps that immutability after construction. Assignment of the object, assignment of a field, and a call to a method that is not `Const` are rejected.

## Const pointers

`Const T *` freezes the pointee. The pointer binding may change:

```text
UInt_64 a = 3
UInt_64 b = 9
Const UInt_64 *p = &a
UInt_64 n = *p
p = &b
```

A store through that pointer is rejected:

```text
Cannot write through Const 'p'.
```

`T * Const` freezes the pointer binding. The pointee may still be written:

```text
UInt_64 * Const q = &a
*q = 4
```

`Const T * Const` freezes both. A parameter written `Const Char_8 *args` is a pointer to `Const` characters.

A call that would pass a `Const` pointer to a mutable pointer parameter is rejected:

```text
Cannot pass Const pointer to mutable 'Name'.
```

## Const methods

A method marked `Const` may be called on a `Const` object. Inside that method, `this` is `Const`, so field writes and calls to non-`Const` methods are rejected.

```text
Class Box
{
	UInt_64 value

	Box(UInt_64 v)
	{
		this->value = v
	}

	UInt_64 Get() Const
	{
		Return this->value
	}

	Void Set(UInt_64 v)
	{
		this->value = v
		Return
	}
}

Const Box b(4)
UInt_64 n = b.Get()
```

`b.Set(1)` fails because `Set` is not `Const`. A non-`Const` object may call both `Const` and non-`Const` methods.

Write `Const` after the closing parenthesis: `UInt_64 Get() Const`. A conversion operator follows the same rule. `Const Char_8 *() Const` is a `Const` conversion, so a `Const` object may convert through it. Constructors and destructors cannot be `Const`.

```text
Cannot call 'Set' on Const 'b'.
```

## Const parameters

```text
UInt_8 Main(Const Char_8 *args)
```

`Const` on a parameter prevents assignment to that parameter. `Const T *` on a parameter also prevents stores through that pointer.
