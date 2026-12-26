# Templates and Aliases

## Class templates

```text
Class Box<T>
{
	T value

	Box(T v)
	{
		this->value = v
	}

	T Get()
	{
		Return this->value
	}
}

Box<UInt_64> n(4)
Box<UInt_8> b(3)
```

A use such as `Box<UInt_64>` instantiates the template. The generated class is mangled as `Box$UInt_64`. Nested instantiations include further `$` names, as in `Str$Char_8` and `Vector$Str$Char_8`. Each distinct argument list produces its own type.

Struct templates use the same parameter syntax.

## Value parameters

```text
Class Slot<UInt_64 N>
{
	UInt_64 Get()
	{
		Return N
	}
}

Slot<7> slot
```

A template parameter may be a type name or a value parameter written `Type Name`. `Slot<7>` and `Slot<8>` are distinct types.

## Function templates

```text
T Max<T>(T a, T b)
{
	If (a > b)
		Return a
	Return b
}

UInt_64 m = Max<UInt_64>(3, 8)
```

The call supplies the type arguments. Function templates may share a name when their parameter lists differ.

## Rules

- The parameter list is written in angle brackets.
- The template must have a body.
- A class or struct template name may be defined once in a compilation.
- The argument count must match the parameter count.
- Nested instantiations such as `Box<Slot<UInt_64>>` are accepted when the argument types are known.

Template source is kept so a later use can instantiate a new argument list.

## Libraries

A `--library` or `--shared` build stores template source in the library. A consumer that links that unit can instantiate the template with its own type arguments.

## Alias

```text
Alias Box64 = Box<UInt_64>
Box64 n(4)
```

`Alias` names a class template instantiation. The required form is `Alias Name = Template<Args>`. `Box64` and `Box<UInt_64>` are the same type.

Restrictions:

- The right-hand side must be a class template instance.
- `Alias Byte = UInt_8` is rejected.
- An ordinary class cannot be aliased.
- The alias must be declared in the same source file as the template that owns it.
- A consumer cannot declare an alias for a template that came from a library. Declare that alias in the library, next to the template.
- An alias name cannot collide with an existing alias or template.

`Alias` is a declaration keyword at the start of a line. In any other position it is an ordinary identifier.
