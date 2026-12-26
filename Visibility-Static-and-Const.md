# Visibility, Static, and Const

Modifiers come before the declaration:

```text
Priv UInt_64 secret
Prot UInt_64 guarded
Static UInt_64 count
Const UInt_64 tag = 9
Static Const UInt_64 id = 1
Virt UInt_64 Eat()
```

A declaration may combine `Static` or `Const` with `Priv` or `Prot`. `Priv` and `Prot` together is an error. Duplicate modifiers are an error.

## Public by default

Every declaration is public unless it is marked `Priv` or `Prot`. `Pub` is rejected.

## Priv

`Priv` on a class or struct member is visible only inside that class or struct. Access from outside fails with `'secret' is Priv.`

`Priv` on a file-scope function or global stays visible inside the defining compilation. A consumer that imports that symbol from a library cannot use it. Shared libraries hide `Priv` exports.

## Prot

`Prot` is valid only on class or struct members. A `Prot` member is visible inside the owning class and inside derived classes. Access from unrelated code fails with `'guarded' is Prot.`

## Static locals

```text
Static UInt_64 n = 0
```

The first call initializes `n`. Later calls reuse the stored value.

## Static class members

A static member is one shared variable named `Class.member`. It is read and written as `count` inside the class. A static method is called as `Box::Count()`.

`Static` may also mark a file-scope or namespace-scope function or global. Shared libraries hide those symbols from the native export table. Consumers of a static `.arclib` can still see them in the current implementation. See [Current Limits](Current-Limits).

## Const bindings

```text
Const UInt_64 k = 7
```

Assignment or increment of a `Const` local, parameter, global, or member is rejected with `Cannot assign to Const 'k'.`

A `Const` local needs an initializer. A file-scope `Const` needs a literal initializer: a number, a negated number, or `True` / `False`. A literal `Const` global is compiled as an immediate.

An instance `Const` field may be assigned in a constructor. After construction, a write is rejected.

A `Const` class object keeps that immutability after construction. Assignment of the object, assignment of a field, and a call to a method that is not `Const` are rejected.

## Const pointers

`Const T *` freezes the pointee. The pointer binding may change. A store through that pointer fails with `Cannot write through Const 'p'.`

`T * Const` freezes the pointer binding. The pointee may still be written.

`Const T * Const` freezes both. A parameter written `Const Char_8 *args` is a pointer to `Const` characters.

A call that would pass a `Const` pointer to a mutable pointer parameter fails with `Cannot pass Const pointer to mutable 'Name'.`

## Const methods

```text
UInt_64 Get() Const
```

A `Const` method may be called on a `Const` object. Inside that method, `this` is `Const`. `b.Set(1)` fails with `Cannot call 'Set' on Const 'b'.` when `Set` is not `Const`.

A conversion operator follows the same rule: `Const Char_8 *() Const`. Constructors and destructors cannot be `Const`. Only instance methods can be marked `Const` after `()`.
