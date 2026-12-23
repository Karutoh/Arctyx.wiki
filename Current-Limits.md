# Current Limits

This page records behavior that is implemented only in part, or that is intentionally left to the machine.

## Intentionally unchecked

The compiler leaves these cases as ordinary machine operations:

- signed overflow wraps
- array and pointer indexing is unchecked
- shifts are unchecked
- null dereference is unchecked
- uninitialized scalar locals keep whatever bits the storage already holds
- a pointer used after `Del` or `DelArr` is an ordinary dangling access

## Const

- `&constLocal` produces an address. A later store through that pointer can change the local.
- `Const UInt_64 *p` freezes the pointer binding. The pointee can still be written through `*p`.
- `Const Box *p` likewise freezes the pointer binding. Calls through `p` are not limited to `Const` methods.

## Static visibility

File-scope and namespace-scope `Static` symbols are hidden from native shared-library exports. A consumer of a static `.arclib` can still call those symbols in the current compiler.

## Structs

`Class` is the complete object model: constructors, methods, inheritance, reflection, and operator overloads. `Struct` currently groups fields. Member access on structs is less complete than on classes.

## Lexical limits

- Integer literals are decimal.
- Primitive type names are case-sensitive.
- Function, class, struct, and namespace bodies need `{` on the line after the header.

## Target limits

- Windows AArch64 PE images load at the preferred image base. Absolute addresses are patched as move sequences, which PE `DIR64` relocations cannot rewrite.
- Small Windows PE images keep `.data` at RVA `0x5000`. Larger images place `.data` after `.rdata`, and the linker patches absolute data addresses to that VA.
- macOS images currently use a fixed data base.
- Darwin does not provide a stable syscall ABI. Use `Extern` with `/usr/lib/libSystem.B.dylib` on macOS.

## Language surface still narrow

- Templates take type parameters and instantiate on use. Value template parameters are absent.
- Conversion operators apply to a named class local or `this`. A temporary class value is not converted.
- Inheritance is single-parent.
- `Del` runs the destructor of the pointer's class type. A base pointer does not select a derived destructor.
- `New Class[n]` constructs each element and `DelArr` destroys them. Member access on an indexed element such as `items[i].value` is incomplete.
- `Extern` follows the C ABI of the target and returns one value.
- There is no exception system. Errors are return values or process exit codes.

## Tooling

- `-g` emits DWARF for source-level debugging. `--release` omits debug information.
