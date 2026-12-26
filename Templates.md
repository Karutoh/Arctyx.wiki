# Templates

A template is a class, struct, or function written with parameters. The compiler instantiates it when a program names those arguments.

## Class and value parameters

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
If (slot.Get() != 7)
	Return 27
```

A template parameter may be a type name or a value parameter written `Type Name`. Instantiation uses `Name<Args>`. Nested instantiations such as `Vector<Str<Char_8>>` are allowed.

The generated name uses `$`. `Box<UInt_64>` becomes `Box$UInt_64`. A pointer argument uses `$P`.

Struct templates use `Struct Name<T>`.

`tests/destructors.arc` instantiates `Slot<UInt_64>`. Leaving `UseSlot` runs the instantiated destructor.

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

`Alias` names a class template instantiation. It has to be written as `Alias Name = Template<Args>.`

- The target has to be a class template instance. `Alias Byte = UInt_8` is rejected.
- The alias has to be declared in the same source as the template that owns it. `tests/alias_bad_local.arc` aliases `Slot` without defining it.
- An alias of a library template has to be declared with that template. `tests/alias_bad_file.arc` includes `alias_owner.arc` and then aliases `Slot`.
- A duplicate alias name is rejected.

## Libraries

A static library stores template source so a consumer can instantiate new type arguments. See [Includes and linking](Includes-and-Linking).

## Template errors

- `Invalid template parameter list for Name.`
- `Template Name has no body.`
- `Template Name is already defined.`
- `Invalid template arguments for Name.`
- `Template argument count does not match Name.`
- `Alias must be written as Alias Name = Template<Args>.`
- `Alias Name must name a class template instance.`
- `Alias Name must be declared in the same source as Template.`
- `Alias Name must be declared with the template that owns it.`
