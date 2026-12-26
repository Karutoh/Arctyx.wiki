# Templates and Aliases

## Class templates

```text
Class Box<T>
{
	T value
}

Class Slot<UInt_64 N>
{
	UInt_64 Get()
	{
		Return N
	}
}

Box<UInt_64> box
Slot<7> slot
```

A template parameter may be a type name or a value parameter written `Type Name`. Instantiation uses `Name<Args>`. Nested instantiations such as `Vector<Str<Char_8>>` are allowed.

The generated name uses `$`. `Box<UInt_64>` becomes `Box$UInt_64`. A pointer argument uses `$P`.

Struct templates use `Struct Name<T>`.

## Function templates

```text
T Max<T>(T a, T b)
{
	If (a > b)
		Return a
	Return b
}

UInt_64 n = Max<UInt_64>(3, 5)
```

## Alias

```text
Alias Box64 = Box<UInt_64>
Box64 box
```

`Alias` names a class template instantiation. It must be written as `Alias Name = Template<Args>.`

Rules:

- The target must be a class template instance
- `Alias Byte = UInt_8` is rejected
- The alias must be declared in the same source as the template that owns it
- An alias of a library template must be declared with that template
- A duplicate alias name is rejected

`tests/alias_bad_prim.arc`, `tests/alias_bad_local.arc`, and `tests/alias_bad_file.arc` check those rejections.

## Libraries

A static library stores template source so a consumer can instantiate new type arguments. See [Includes and Libraries](Includes-and-Libraries).

## Errors

| Message | Cause |
| --- | --- |
| `Invalid template parameter list for Name.` | The `<...>` list is malformed |
| `Template Name has no body.` | The template body is missing |
| `Template Name is already defined.` | A second definition used the same name |
| `Invalid template arguments for Name.` | The instantiation arguments are malformed |
| `Template argument count does not match Name.` | Too few or too many arguments |
| `Alias must be written as Alias Name = Template<Args>.` | The alias syntax is wrong |
| `Alias Name must name a class template instance.` | The right-hand side is not a class template instantiation |
| `Alias Name must be declared in the same source as Template.` | The alias and the template live in different files |
| `Alias Name must be declared with the template that owns it.` | A consumer aliased a library template |
