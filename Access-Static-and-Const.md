# Access, static, and const

This chapter covers who may name a declaration, which declarations are shared, and which bindings may change.

## Visibility

Declarations are public by default.

- No modifier: public
- `Priv`: the owning class or struct, or the defining compilation for a file-scope symbol
- `Prot`: the owning class and classes that inherit it

`Prot` is valid only on class or struct members. A declaration cannot be both `Priv` and `Prot`. Duplicate modifiers are rejected. Imported `Priv` symbols stay hidden from consumers. File-scope `Priv` remains visible inside the defining compilation.

Access to a hidden member reports `'Name' is Priv.` or `'Name' is Prot.`

## Static locals and class members

```text
Static UInt_64 calls = 0
Static UInt_64 * Const slot = &value

Class Box
{
	Static UInt_64 count

	Static UInt_64 Count()
	{
		Return count
	}
}

Box::Count()
```

A static local lives in `.data`, is initialized once, and keeps its value across calls. A static class member belongs to the class. A static method has no `this`. Call it as `Box::Count()`.

A file-scope or namespace-scope `Static` symbol is hidden from native shared-library exports. A consumer of a static `.arclib` can still call those symbols. Class `Static` members remain exported from shared libraries.

## Const values

```text
Const UInt_64 k = 7
```

A `Const` local or field cannot be assigned after initialization. A file-scope `Const` needs a literal initializer. An instance `Const` field may be set in a constructor:

```text
Const UInt_64 tag

Box(UInt_64 v)
{
	this->tag = v
}
```

## Const pointers

```text
Const UInt_64 *frozen = &value
UInt_64 * Const bound = &value
Const UInt_64 * Const both = &value
```

`Const T *` freezes the pointee. The pointer may be reassigned. `T * Const` freezes the pointer binding. The pointee may still be written. `Const T * Const` freezes both.

[Pointers](Pointers) walks through `tests/const_ptr.arc` and `tests/const_ptr_binding.arc`.

## Const methods

```text
UInt_64 Get() Const
{
	Return this->value
}
```

A `Const` method may be called on a `Const` object or through `Const Class *`. It cannot modify `this`. Calling a non-const method on a `Const` object reports `Cannot call 'Set' on Const 'box'.` Only instance methods can be marked `Const`.
