# Functions

## Declaration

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

The header ends with `)`. The body brace is on the next line. A function may be called before its definition in the same unit.

A namespace function is called with `::`. From outside the namespace, the short name is rejected. Inside the same namespace, the short name works.

## Overloads

Functions and methods may share a name when their parameter lists differ. The call selects the matching parameter list. The same name with the same parameters is rejected. The compiler mangles a name with its parameter types, so overloads are distinct symbols.

A derived method with a new parameter list is a new overload. To override a base method, the derived method must use the same name and the same parameters.

## Parameters

```text
UInt_64 Sum(UInt_64 a, UInt_64 b, UInt_64 *out)
UInt_64 Inc(UInt_64 &n)
UInt_64 Add(UInt_64 a, UInt_64 b = 5)
UInt_8 Main(Const Char_8 *args)
```

Parameters may be primitives, pointers, references, class types, or `Mv` sources. `Const T *` freezes the pointee of a pointer parameter. `T * Const` freezes that pointer parameter.

A reference parameter receives the address of an lvalue. A reference argument that is not an lvalue is rejected.

A trailing parameter may have a default. A call must supply every required argument and may omit only trailing defaults. Extra arguments are rejected.

`Mv` parameters must be references, as in `Buf(Mv Buf &src)`.

Arguments past the register limit are passed on the stack. Methods and constructors also receive `this`.

## Returns

A function returns one type, a pointer, a reference, `Void`, a class object, or several values.

Class returns use a hidden result object. A reference return is written `UInt_64 &At(UInt_64 i)` and must return an lvalue.

```text
UInt_64, UInt_64 Pair(UInt_64 a, UInt_64 b)
{
	Return a, b
}

UInt_64 x, y = Pair(10, 20)
```

The right-hand side of a multi-value assignment must be a function call. The destination count must match the return count. A multi-return function can forward another multi-return call.

On x64, up to 9 return values travel in registers. Further values use a hidden result buffer. On AArch64 the register count is 8. `Extern` functions return a single value.

## Static locals

```text
UInt_64 Bump()
{
	Static UInt_64 n = 0
	n = n + 1
	Return n
}
```

A `Static` local is initialized once and keeps its value across calls.

## Function addresses

```text
UInt_64 fp = FnAddr(Twice)
UInt_64 (*typed)(UInt_64 n) = FnAddr(Twice)
fp(4)
typed(5)
```

`FnAddr` yields the absolute address of a function. That address may be stored and called. A typed function-pointer initializer must be `FnAddr(Func)`.

## Visibility

A file-scope function is public by default. `Priv` keeps it inside the defining unit. See [Visibility, Static, and Const](Visibility-Static-and-Const).
