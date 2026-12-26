# Templates and Aliases

## Class template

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
```

`Box<UInt_64>` instantiates the template. The generated type is `Box$UInt_64`. Nested instantiations continue the mangling: `Vector$Str$Char_8`.

Struct templates use the same parameter syntax.

## Value parameter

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

A parameter written as two names, such as `UInt_64 N`, is a value parameter. The body uses the name `N`. `Slot<7>` and `Slot<8>` are distinct types.

## Function template

```text
T Max<T>(T a, T b)
{
	If (a > b)
		Return a
	Return b
}

UInt_64 m = Max<UInt_64>(3, 8)
UInt_64 n = Max<UInt_64>(5)
```

The call supplies the type arguments. Function templates may overload by parameter list.

## Instantiation rules

- Parameters are written in `<>`
- The template needs a body
- A class or struct template name is defined once
- Argument count must match parameter count
- Nested instantiations are accepted when argument types are known
- Conversion operators substitute template parameters the same way methods do

## Libraries

`--library` and `--shared` store template source. A consumer can instantiate those templates with its own type arguments.

## `Alias`

```text
Alias Box64 = Box<UInt_64>
Alias Box8 = Box<UInt_8>

Box64 n(4)
```

Required form: `Alias Name = Template<Args>`.

Rejected:

- `Alias Byte = UInt_8`
- alias of an ordinary class
- alias in a different file from the template
- consumer alias of a library template
- alias name that collides with an existing alias or template

A library publishes aliases next to the templates that own them. A consumer may use an exported alias.

`Alias` is a keyword only as the first token of a line.
