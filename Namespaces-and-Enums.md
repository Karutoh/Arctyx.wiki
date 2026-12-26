# Namespaces and Enums

## Namespaces

```text
Namespace Math
{
	UInt_64 Add(UInt_64 a, UInt_64 b)
	{
		Return a + b
	}

	Namespace Detail
	{
		UInt_64 Scale(UInt_64 n)
		{
			Return n * 2
		}
	}
}
```

Namespaces nest. A declaration inside `Math` is named `Math::Add` in the symbol table. From outside that namespace, the call uses `::`:

```text
Math::Add(1, 2)
Math::Detail::Scale(3)
ehs::Console::Write(text, len)
```

A bare call such as `Add(1, 2)` from `Main` is rejected with `Function 'Add' requires a namespace, as in Math::Add.` Inside `Math`, a function may call `Add` by the short name.

The same identifier and parameter list may appear in two namespaces. The callee then names the namespace, as in `A::Val()` and `B::Val()`.

Namespace members use `::`. A dotted form such as `Math.Add` is rejected with `Namespace access uses '::', as in ehs::Console::Write.`

Class and struct members use `.` and `->`. A class static method is called as `Box::Count()`. A derived method can call a base implementation as `Animal::Eat()`. Enum members use `Color::Green`.

`Main` must stay outside every namespace.

A namespace body opens with `{` on the next line.

## Enums

```text
Enum Color
{
	Red
	Green = 5
	Blue
}

UInt_64 c = Color::Green
```

Enum members are `UInt_64` constants. The first member is `0` unless it has an initializer. Each following member is the previous value plus one, unless it has its own initializer.

In the example:

| Member | Value |
| --- | --- |
| `Color::Red` | 0 |
| `Color::Green` | 5 |
| `Color::Blue` | 6 |

Access uses `::`:

```text
Color::Green
```

Enum constants are compile-time values. They behave like `Const` integers. A `Switch` `Case` may name an enum member.
