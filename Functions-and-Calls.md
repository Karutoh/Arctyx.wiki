# Functions and calls

A function has a return type, a name, a parameter list, and a braced body. This chapter covers declarations, overloads, returns, and the ways a call can name its target.

## Declare and call

```text
UInt_64 Add(UInt_64 a, UInt_64 b = 5)
{
	Return a + b
}

Void Clear()
{
	Return
}

UInt_8 Main()
{
	If (Add(4) != 9)
		Return 13
	If (Add(4, 1) != 5)
		Return 14
	Return 0
}
```

The header ends with `)`. A function may be called before its definition in the same file. A trailing parameter may have a default. A call has to supply every required argument and may omit only trailing defaults. An extra argument fails overload matching and reports `No matching overload for 'Add'.`

`Add('A')` is `70` because `'A'` is `65` and the omitted second argument defaults to `5`.

## Parameters

```text
UInt_64 Sum(UInt_64 a, UInt_64 *out)
Void Inc(UInt_64 &n)
UInt_64 Read(Const UInt_64 *p)
UInt_64 Write(UInt_64 * Const p)
Buf(Mv Buf &src)
```

A parameter may be a primitive, pointer, reference, class, `Const` variant, defaulted value, or `Mv` reference. A reference argument has to be an lvalue. A `Const T *` argument cannot be passed to a mutable `T *` parameter.

## Overloads

```text
UInt_64 Add(UInt_64 a, UInt_64 b)
UInt_64 Add(UInt_64 a)
```

Same name, different parameter lists. Same name and same parameters report `Function Add is already defined with the same parameters.` The compiler mangles the symbol with the parameter types. A pointer parameter uses `$P`. A reference parameter uses `$R`.

A derived method with a new parameter list is a new overload. Overriding a `Virt` method needs the same name and the same parameters.

## Returns

```text
UInt_64 x, y = Pair(10, 20)
UInt_64 first = Pair(11, 12)
UInt_64 *Make()
UInt_64 &At(UInt_64 i)
```

A function may return one value, several values, `Void`, a class object, a pointer, or a reference. Class returns use a hidden result object. A reference return needs an lvalue. On x64, up to 9 return values travel in registers. On AArch64, 8. Further values use a hidden buffer. `Extern` and `Main` return one value.

## Call forms

```text
Add(1, 2)
Math::Add(1, 2)
Box::Count()
obj.Get()
ptr->Get()
Animal::Eat()
fp(4)
```

A namespaced function is called with `::`. Outside the namespace, the short name reports `Function 'Add' requires a namespace, as in Math::Add.` A dotted namespace call reports `Namespace access uses '::', as in ehs::Console::Write.`

An instance method needs an object. `'Get' needs an object.` is reported when the receiver is missing. A static method is called as `Box::Count()`. A dotted static call reports `Static method 'Count' is called as Box::Count().`

## Function pointers and static locals

```text
UInt_64 fp = FnAddr(Twice)
If (fp(4) != 8)
	Return 37
UInt_64 (*typed)(UInt_64 n) = FnAddr(Twice)
If (typed(5) != 10)
	Return 38

Static UInt_64 n = 0
```

A typed function pointer has to be initialized from `FnAddr(Func)`. A static local is initialized once and keeps its value. A function may call itself.

## Entry

An executable needs `Main` declared outside any namespace. [First program](First-Program) shows both `Main()` and `Main(Const Char_8 *args)`.
