# Namespaces and enums

Namespaces group declarations under a path. Enums name integer constants.

## Namespaces

```text
Namespace Math
{
	UInt_64 Add(UInt_64 a, UInt_64 b)
	{
		Return a + b
	}
}

UInt_64 n = Math::Add(2, 3)
```

Namespaces nest. The shipped heap units use that form:

```text
Namespace ehs
{
	Namespace Heap
	{
		UInt_64 OperatorNew(UInt_64 size)
		{
			Return 0
		}
	}
}
```

A namespaced function is stored under its full path, as in `ehs::Heap::OperatorNew`. Inside the namespace, the short name works. Outside the namespace, call the full path with `::`.

A dotted namespace call reports `Namespace access uses '::', as in ehs::Console::Write.` A bare call of a namespaced function reports `Function 'Add' requires a namespace, as in Math::Add.`

`Main` has to be declared outside any namespace. [Source selection](Source-Selection) describes tagged namespace units such as `symbol_fallback_ns_unit_X64_Linux.arc`.

## Enums

```text
Enum Color
{
	Red
	Green = 5
	Blue
}
```

The first member is `0` unless it has an initializer. Each later member is one more than the previous value, unless it has its own initializer. `Color::Red` is `0`, `Color::Green` is `5`, `Color::Blue` is `6`.

Members are `UInt_64` constants named `EnumName::Member`. `tests/switch.arc` uses them as `Case` values:

```text
Switch (c)
{
	Case Color::Red:
		Return 1
	Case Color::Green:
		Return 2
	Default:
		Return 9
}
```

Enum constants travel as immediates in `.arclib` metadata.
