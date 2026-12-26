# Functions

## Declaration and definition

```text
UInt_64 Add(UInt_64 a, UInt_64 b)
{
	Return a + b
}

Void Clear()
{
	Return
}

UInt_64 *Make()
{
	UInt_64 *n = New UInt_64(1)
	Return n
}
```

The header ends with `)`. The body brace is on the next line.

A function may be called before its definition in the same unit. The compiler registers declarations first, then compiles bodies.

A namespace function is called with `::`:

```text
Math::Add(90, 20)
ehs::Console::WriteLn(msg, 6)
```

From outside the namespace, the short name is rejected. Inside the same namespace, the short name works. See [Namespaces and Enums](Namespaces-and-Enums).

## Overloads

Functions and methods may share a name when their parameter lists differ:

```text
UInt_64 Add(UInt_64 a, UInt_64 b)
{
	Return a + b
}

UInt_64 Add(UInt_64 a)
{
	Return a + 1
}
```

The call selects the matching parameter list. The same name with the same parameters is rejected:

```text
Function Add is already defined with the same parameters.
```

The compiler mangles a function or method name with its parameter types, so overloads are distinct symbols. The same identifier and parameters may appear in different namespaces or classes. The callee then names the namespace or class.

A derived class may declare a method with a new parameter list. That is a new overload. To override a base method, the derived method must use the same name and the same parameters. `Virt` on the base method selects dynamic dispatch.

## Parameters

```text
UInt_64 Sum(UInt_64 a, UInt_64 b, UInt_64 *out)
{
	*out = a + b
	Return a + b
}

UInt_64 Inc(UInt_64 &n)
{
	n = n + 1
	Return n
}

UInt_64 Add(UInt_64 a, UInt_64 b = 5)
{
	Return a + b
}
```

Parameters may be primitives, pointers, references, class types, or `Mv` sources. `Const` may precede a parameter type. `Const T *` freezes the pointee of a pointer parameter. `T * Const` freezes that pointer parameter.

A reference parameter receives the address of an lvalue. Uses of the name read or write the referred object. A reference argument that is not an lvalue is rejected:

```text
Reference argument must be an lvalue.
```

A trailing parameter may have a default, as in `Add(UInt_64 a, UInt_64 b = 5)`. A call must supply every required argument and may omit only trailing defaults. Extra arguments are rejected.

`Mv` parameters must be references, as in `Buf(Mv Buf &src)`.

Arguments past the register limit are passed on the stack. Methods and constructors also receive `this`.

## Return values

A function returns one type, a pointer, a reference, `Void`, a class object, or several values.

Class returns use a hidden result object. The caller receives the constructed value.

A reference return is written `UInt_64 &At(UInt_64 i)`. The returned value must be an lvalue.

## Multiple return values

```text
UInt_64, UInt_64 Pair(UInt_64 a, UInt_64 b)
{
	Return a, b
}

UInt_64 x, y = Pair(10, 20)
a, b = Pair(3, 4)
```

The right-hand side of a multi-value assignment must be a function call. The destination count must match the function's return count.

A multi-return function can forward another multi-return call:

```text
UInt_64, UInt_64 Forward(UInt_64 a, UInt_64 b)
{
	Return Pair(a, b)
}
```

Return values may mix types:

```text
Float_64, UInt_64 Mixed(Float_64 x, UInt_64 n)
{
	Return x, n
}

UInt_64, Bool Peekish(UInt_64 v)
{
	If (v == 0)
		Return 0, False
	Return v, True
}

UInt_64 word, Bool ok = Peekish(7)
```

On x64, up to 9 return values travel in registers. Further values use a hidden result buffer. On AArch64 the register count is 8.

`Extern` functions use the platform ABI and return a single value.

## Static locals

```text
UInt_64 Bump()
{
	Static UInt_64 n = 0
	n = n + 1
	Return n
}
```

A `Static` local is initialized once and keeps its value across calls. See [Visibility, Static, and Const](Visibility-Static-and-Const).

## Recursion and nested calls

Calls may nest. Arguments are evaluated and spilled so later argument evaluation can reuse registers safely.

## Function addresses

```text
UInt_64 addr = FnAddr(Add)
UInt_64 fp = FnAddr(Twice)
UInt_64 (*typed)(UInt_64 n) = FnAddr(Twice)
fp(4)
typed(5)
```

`FnAddr` yields the absolute address of a function. That address may be stored in an integer local or in a typed function pointer and called. A typed function-pointer initializer must be `FnAddr(Func)`. See [Foreign Functions](Foreign-Functions).

## Visibility

A file-scope function is public by default. `Priv` keeps it inside the defining unit. See [Visibility, Static, and Const](Visibility-Static-and-Const).
