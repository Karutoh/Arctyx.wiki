# Functions

## Declaration forms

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

UInt_64 &At(UInt_64 i)
{
	Return slots[i]
}

UInt_64, UInt_64 Pair(UInt_64 a, UInt_64 b)
{
	Return a, b
}

Priv UInt_64 Hidden()
{
	Return 1
}
```

The header ends with `)`. The body is a braced block. A function may be called before its definition in the same unit.

A namespaced function is called with `::`. Inside the namespace, the short name works. Outside the namespace, the short name is rejected with `Function 'Name' requires a namespace, as in Ns::Name.`

## Entry

```text
UInt_8 Main()
{
	Return 0
}

UInt_8 Main(Const Char_8 *args)
{
	Return 0
}
```

An executable needs `Main` declared outside any namespace. Tests and the README commonly declare `Main(Const Char_8 *args)`. The Linux and macOS start stubs pass a zero first argument to `Main`. The integer `Main` returns is the process exit code.

## Parameters

```text
UInt_64 Sum(UInt_64 a, UInt_64 *out)
Void Inc(UInt_64 &n)
UInt_64 Add(UInt_64 a, UInt_64 b = 5)
UInt_8 Main(Const Char_8 *args)
UInt_64 Read(Const UInt_64 *p)
UInt_64 Write(UInt_64 * Const p)
Buf(Mv Buf &src)
```

Allowed parameter kinds: primitive, pointer, reference, class, `Const` variants, defaulted parameters, and `Mv` references.

A reference argument must be an lvalue. Trailing omitted arguments use their defaults. A missing required argument or an extra argument fails overload matching. See [References](References).

A `Const T *` argument cannot be passed to a mutable `T *` parameter. The compiler reports `Cannot pass Const pointer to mutable 'Name'.`

## Overloads

```text
UInt_64 Add(UInt_64 a, UInt_64 b)
UInt_64 Add(UInt_64 a)
```

Same name, different parameter lists. The call selects the match. Same name and same parameters is an error. The compiler mangles the symbol with the parameter types. A pointer parameter is mangled with `$P`. A reference parameter is mangled with `$R`.

A derived method with a new parameter list is a new overload. An override of a `Virt` method needs the same name and the same parameters. See [Inheritance and Interfaces](Inheritance-and-Interfaces).

## Returns

One value, several values, `Void`, a class object, a pointer, or a reference.

```text
UInt_64 x, y = Pair(10, 20)
a, b = Pair(3, 4)
Return Pair(a, b)
UInt_64 first = Pair(11, 12)
```

A multi-value assignment needs a call on the right. Counts must match. Class returns use a hidden result object. A reference return needs an lvalue.

On x64, up to 9 return values travel in registers. On AArch64, 8. Further values use a hidden buffer. `Extern` returns one value.

## Calls

```text
Add(1, 2)
Math::Add(1, 2)
Box::Count()
obj.Get()
ptr->Get()
Animal::Eat()
fp(4)
```

Nested calls are allowed. Arguments are evaluated and spilled.

An instance method needs an object. A static method is called as `Box::Count()`. A dotted static call is rejected.

## Static locals

```text
Static UInt_64 n = 0
```

Initialized once. Keeps its value across calls.

## Function pointers

```text
UInt_64 fp = FnAddr(Twice)
UInt_64 (*typed)(UInt_64 n) = FnAddr(Twice)
```

See [Built-in Functions](Built-in-Functions).

## Recursion

A function may call itself.
