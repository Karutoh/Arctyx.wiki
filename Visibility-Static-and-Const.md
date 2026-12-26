# Visibility, Static, and Const

## Visibility

Declarations are public by default.

| Modifier | Visibility |
| --- | --- |
| none | Public |
| `Priv` | Owning class or struct, or the defining compilation for a file-scope symbol |
| `Prot` | Owning class and classes that inherit it |

`Prot` is valid only on class or struct members. A declaration cannot be both `Priv` and `Prot`. Duplicate modifiers are rejected.

Imported `Priv` symbols stay hidden from consumers. File-scope `Priv` remains visible inside the defining compilation.

Access to a hidden member reports `'Name' is Priv.` or `'Name' is Prot.`

## `Static`

### Static locals

```text
Static UInt_64 calls = 0
Static UInt_64 * Const slot = &value
```

A static local lives in `.data`, is initialized once, and keeps its value across calls.

### Static class members

```text
Static UInt_64 count

Static UInt_64 Count()
{
	Return count
}

Box::Count()
```

A static member belongs to the class. A static method has no `this`. Call it as `Box::Count()`.

### File-scope `Static`

A file-scope or namespace-scope `Static` symbol is hidden from native shared-library exports. A consumer of a static `.arclib` can still call those symbols. Class `Static` members remain exported from shared libraries.

## `Const` values

```text
Const UInt_64 k = 7
```

A `Const` local or field cannot be assigned after initialization. Assignment reports `Cannot assign to Const 'k'.`

A file-scope `Const` needs a literal initializer. That value is an immediate.

An instance `Const` field may be set in a constructor:

```text
Const UInt_64 tag

Box(UInt_64 v)
{
	this->tag = v
}
```

## `Const` pointers

```text
Const UInt_64 *frozen = &value
UInt_64 * Const bound = &value
Const UInt_64 * Const both = &value
```

| Form | Pointer binding | Store through the pointer |
| --- | --- | --- |
| `T *` | mutable | allowed |
| `Const T *` | mutable | rejected |
| `T * Const` | frozen | allowed |
| `Const T * Const` | frozen | rejected |

`Const T *` follows C++: the pointee is constant. `T * Const` freezes the pointer itself.

A `Const` pointer binding needs an initializer. Reassignment reports `Cannot assign to Const 'bound'.` A store through `Const T *` reports `Cannot write through Const 'frozen'.`

Pointer fields use the same spellings:

```text
UInt_64 * Const slot
Const UInt_64 * frozen
```

## `Const` methods

```text
UInt_64 Get() Const
{
	Return this->value
}
```

A `Const` method may be called on a `Const` object or through `Const Class *`. It cannot modify `this`. Calling a non-const method on a `Const` object reports `Cannot call 'Set' on Const 'box'.`

Only instance methods can be marked `Const`. Constructors, destructors, and `Static` methods cannot.

## Addresses of `Const` locals

`&constLocal` produces an address. A later store through that pointer can change the local. See [Current Limits](Current-Limits).
