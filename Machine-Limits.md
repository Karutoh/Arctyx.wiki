# Machine limits

Some behavior is left to the machine. Some behavior is implemented only in part. This chapter lists those cases so a program can avoid them.

## Unchecked machine behavior

Integer overflow wraps. That is why `UInt_64` subtraction of `3` from `2` yields `18446744073709551615` in `tests/operator_override.arc`.

Array and pointer indexing is unchecked. Shifts are unchecked. Null dereference is unchecked. Uninitialized scalar locals keep whatever bits the storage already holds. A pointer used after `Del` or `DelArr` is an ordinary dangling access. Neither keyword clears the pointer.

## Const and addresses

`&constLocal` produces an address. A later store through that pointer can change the local. `Const T *` and `T * Const` are still enforced for stores and reassignment as described on [Pointers](Pointers).

## Visibility of `Static`

File-scope and namespace-scope `Static` symbols are hidden from native shared-library exports. A consumer of a static `.arclib` can still call those symbols. Class `Static` members remain exported from shared libraries.

## Structs

`Class` is the complete object model. `Struct` groups fields. A struct has no vptr, constructor, destructor, method, inheritance, `IsA`, or operator overload.

## Strings and conversions

Conversion operators apply to a named class local or `this`. `==` on `Char_8 *` compares addresses.

## Inheritance

A class may inherit one class and any number of interfaces. Extra class parents are rejected. A class parent, when present, is written first.

## Heap forms

`Type *name = New Type(value)` stores a primitive initializer. A full-expression `New Type(...)` for a primitive allocates without that store. Heap array brace initializers are a declaration form and require a primitive element type. The shipped macOS heap units allocate with `mmap` and currently leave delete as a no-op.

## Interop

`Extern` follows the C ABI of the target and returns one value. There is no exception system. Errors are return values or process exit codes. `Syscall` is accepted for `--target macos`, but Darwin does not provide a stable syscall ABI.

## Images

Each image owns the vtables of the classes it instantiates. Windows AArch64 PE images load at the preferred image base. Small Windows PE images keep `.data` at RVA `0x5000`. Larger images place `.data` after `.rdata`.

## Tooling

`-g` emits DWARF. `--release` omits debug information. The standard support library is under development and is omitted from this manual.
