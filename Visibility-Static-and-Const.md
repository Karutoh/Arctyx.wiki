# Visibility, Static, and Const

## Modifier order

Modifiers come before the declaration. `Priv` and `Prot` cannot be combined. Duplicate modifiers are rejected.

```text
Priv UInt_64 secret
Prot UInt_64 guarded
Static UInt_64 count
Const UInt_64 tag = 9
Static Const UInt_64 id = 1
Virt UInt_64 Eat()
```

## Public by default

Every declaration is public unless marked `Priv` or `Prot`. `Pub` is rejected.

## `Priv`

- Class or struct member: visible only inside that type
- File-scope function or global: visible in the defining compilation
- Shared library: hidden from native exports

## `Prot`

Valid only on class or struct members. Visible inside the owning type and derived classes.

## `Static` locals

```text
Static UInt_64 n = 0
```

Initialized on first execution. Persists across calls.

## `Static` class members

```text
Static UInt_64 count
Static Const UInt_64 tag = 9
Static UInt_64 Count()
```

One shared variable per class. A static method is called as `Box::Count()`.

## File-scope `Static`

Hides the symbol from shared-library native exports. A static `.arclib` consumer can still see it. See [Current Limits](Current-Limits).

## `Const` bindings

```text
Const UInt_64 k = 7
Const Box b(4)
```

Assignment and increment are rejected. A `Const` local needs an initializer. A file-scope `Const` needs a literal: a number, a negated number, a float, or `True` / `False`. Literal `Const` globals are immediates.

An instance `Const` field may be assigned in a constructor.

A `Const` class object rejects object assignment, field assignment, and calls to methods that are not `Const`.

## `Const` pointers

| Form | Pointer binding | Pointee |
| --- | --- | --- |
| `T *` | mutable | mutable |
| `Const T *` | mutable | frozen |
| `T * Const` | frozen | mutable |
| `Const T * Const` | frozen | frozen |

A store through `Const T *` is rejected. Passing `Const T *` to a mutable `T *` parameter is rejected.

## `Const` methods

```text
UInt_64 Get() Const
Const Char_8 *() Const
```

Callable on a `Const` object. Inside the method, `this` is `Const`. Constructors and destructors cannot be `Const`. Only instance methods can take `Const` after `()`.
