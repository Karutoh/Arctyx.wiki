# Current Limits

This page records behavior that is left to the machine, or that the compiler implements only in part.

## Left to the machine

- Integer overflow wraps.
- Array and pointer indexing is unchecked.
- Shifts are unchecked.
- Null dereference is unchecked.
- Uninitialized scalar locals keep whatever bits the storage already holds.
- A pointer used after `Del` or `DelArr` is an ordinary dangling access. Neither keyword clears the pointer.

## Const

- `&constLocal` produces an address. A later store through that pointer can change the local.
- `Const T *` and `T * Const` are enforced for stores and reassignment as described on [Visibility, Static, and Const](Visibility-Static-and-Const).

## Static visibility

File-scope and namespace-scope `Static` symbols are hidden from native shared-library exports. A consumer of a static `.arclib` can still call those symbols. Class `Static` members remain exported from shared libraries.

## Structs

`Class` is the complete object model. `Struct` groups fields. A struct has no vptr, constructor, destructor, method, inheritance, `IsA`, or operator overload.

## Source form

- Function, class, struct, and namespace bodies are braced blocks. The usual form puts `{` on the line after the header.
- A reference argument must be an lvalue. A cast such as `(Char_8 *)raw` is not an lvalue. See [References](References).

## Conversions and strings

- Conversion operators apply to a named class local or `this`.
- `==` on `Char_8 *` compares addresses.

## Inheritance

A class may inherit one class and any number of interfaces. Extra class parents are rejected. A class parent, when present, is written first in the parent list.

## Heap forms

- `Type *name = New Type(value)` stores the primitive initializer. A full-expression `New Type(...)` for a primitive allocates without that store.
- Heap array brace initializers are a declaration form: `Type *name = New Type[] = { ... }`.
- Heap array brace initializers require a primitive element type.
- The shipped macOS heap units allocate with `mmap` and currently leave `OperatorDelete` and `OperatorDeleteArray` as no-ops.

## Interop and errors

- `Extern` follows the C ABI of the target and returns one value.
- There is no exception system. Errors are return values or process exit codes.
- `Syscall` is accepted for `--target macos`, but Darwin does not provide a stable syscall ABI. Use `Extern` with `/usr/lib/libSystem.B.dylib` on macOS.

## Shared libraries

Each image owns the vtables of the classes it instantiates. A consumer does not import another image's vtables.

## Targets

- Windows AArch64 PE images load at the preferred image base.
- Small Windows PE images keep `.data` at RVA `0x5000`. Larger images place `.data` after `.rdata`.

## Tooling

`-g` emits DWARF for source-level debugging. `--release` omits debug information.

## Omitted from this wiki

The standard support library is under development and is omitted here.
