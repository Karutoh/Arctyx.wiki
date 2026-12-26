# Runtime and ABI

This page describes the calling convention, object layout, process start, and image addresses a compiled Arctyx program uses.

## Calling convention

Arctyx functions use the native convention of the target. Linux and macOS x64 use System V. Windows x64 uses the Microsoft convention. AArch64 uses the standard AArch64 convention on every supported OS.

### x64 System V

| Role | Registers |
| --- | --- |
| Integer and pointer arguments | `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`, then the stack |
| First return value | `rax` |
| Further return values | `rdx`, `rcx`, `rsi`, `rdi`, `r8`, `r9`, `r10`, `r11` |
| Linux syscall number | `rax` |
| Linux syscall arguments | `rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9` |

### x64 Microsoft

| Role | Registers |
| --- | --- |
| Integer and pointer arguments | `rcx`, `rdx`, `r8`, `r9`, then the stack |
| Shadow space | 32 bytes reserved by the caller |
| First return value | `rax` |

`Extern` functions and Arctyx functions on Windows both use this convention. Multi-return x64 functions still use up to 9 return registers.

### AArch64

| Role | Registers |
| --- | --- |
| Integer and pointer arguments | `x0` through `x7`, then the stack |
| Return values | `x0` through `x7` |
| Linux syscall number | `x8` |

## Hidden arguments and returns

- An instance method or constructor receives `this` as its first argument.
- A function that returns a class object receives a hidden result pointer.
- A multi-return function places the first values in registers. x64 allows 9 return registers. AArch64 allows 8. Further values are written through a hidden buffer.
- A reference parameter is the address of the referred object.
- `Main` and `Extern` return one value.

## Object layout

A class object begins with an 8-byte vptr. Fields follow. A struct has no vptr.

Each image stores a vtable for the classes it instantiates:

| Slot | Contents |
| --- | --- |
| 0 | type id |
| 1 | destructor, or 0 when the class needs no destructor |
| 2 and later | `Virt` methods, operators, and conversions |

`$vtable_init` writes those tables before user code runs. Each executable or shared library owns its own vtables. A consumer does not import another image's vtables, `$vtable_init`, or `$vtables_ready`. An object constructed inside a shared library keeps the library vtable. An object the consumer instantiates uses the consumer vtable.

A `Virt` call loads the vptr, loads the method slot, and calls that address. `Del` of a class pointer loads slot 1 and skips the destructor call when the slot is 0. `IsA` and `TypeOf` read slot 0.

## Process start

An executable begins in a stub that:

1. Calls `$vtable_init`.
2. Constructs file-scope class objects.
3. Calls global `Main`.
4. Exits with the integer `Main` returned.

`Main` may take no parameters or `Const Char_8 *args`. The Linux and macOS stubs zero the first argument register before calling `Main`, so the `args` form receives `Null` there.

Linux exits with syscall 60 on x64 and 93 on AArch64. macOS calls `exit` from `/usr/lib/libSystem.B.dylib`. Windows calls `ExitProcess`.

Windows executables use the console subsystem by default. Launching them does not create a console window, and Command Prompt waits for them to finish. `--gui` selects the GUI subsystem. `--console` selects the console subsystem. Shared libraries keep the console subsystem.

## Heap ABI

`New` rounds the request to a multiple of 16 and calls `OperatorNew`. `Del` of a class pointer runs the vtable destructor, then `OperatorDelete`. `DelArr` of a primitive array subtracts the 8-byte count cookie and calls `OperatorDeleteArray`. `DelArr` of a class array destroys elements last to first, then frees the original allocation, which sits eight bytes before the first element.

## Image addresses

Linux images place `.data` at `0x402000` plus any linked library data. Windows x64 images prefer `0x140000000` and emit base relocations for absolute addresses. Small Windows PE images keep `.data` at RVA `0x5000`. Larger images place `.data` after `.rdata`. Windows AArch64 PE images load at the preferred image base. macOS images prefer `0x100000000`, with data at `0x100002000` plus any linked library data.

`-g` adds DWARF. See [Linker](Linker).
