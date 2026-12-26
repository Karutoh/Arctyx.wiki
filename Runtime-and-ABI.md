# Runtime and ABI

Arctyx functions use the native calling convention of the target.

## x64 System V

Used by `--target linux` and `--target macos` with `--arch x64`.

| Role | Registers |
| --- | --- |
| Integer / pointer arguments | `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`, then the stack |
| First return value | `rax` |
| Further return values | `rdx`, `rcx`, `rsi`, `rdi`, `r8`, `r9`, `r10`, `r11` |
| Syscall number | `rax` |
| Syscall arguments | `rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9` |

## x64 Microsoft

Used by `--target windows` with `--arch x64`.

| Role | Registers |
| --- | --- |
| Integer / pointer arguments | `rcx`, `rdx`, `r8`, `r9`, then the stack |
| Shadow space | 32 bytes reserved by the caller |
| First return value | `rax` |

Calls reserve the Win64 shadow space. `Extern` functions and Arctyx functions on Windows both use this convention.

## AArch64

Used by `--arch aarch64` on Linux, Windows, and macOS.

| Role | Registers |
| --- | --- |
| Integer / pointer arguments | `x0`–`x7`, then the stack |
| Return values | `x0`–`x7` |
| Linux syscall number | `x8` |
| Darwin syscall number | `x16` |

## Hidden arguments

- Instance methods and constructors receive `this`.
- A function that returns a class object receives a hidden result pointer.
- Multi-return values beyond the register set are written through a hidden buffer.
- A reference parameter is passed as the address of the referred object.

## Class objects

A class object begins with an 8-byte vptr. Each image stores a vtable for the classes it instantiates:

| Slot | Contents |
| --- | --- |
| 0 | type id |
| 1 | destructor, or 0 when the class needs no destructor |
| 2 and later | `Virt` methods, operators, and conversions |

Each executable or shared library initializes its own vtables before user code uses those classes. A consumer does not import another image's vtables. Objects constructed inside a shared library keep the library vtable. Objects a consumer instantiates use the consumer vtable.

A `Virt` call loads the object's vptr, loads the method slot, and calls that address. `Del` of a class pointer loads slot 1 and skips the call when the slot is 0.

## Process start and exit

The linker writes a small entry stub:

1. Call `Main`.
2. Exit with the value `Main` returned.

Linux uses the `exit` syscall. macOS calls `exit` from `/usr/lib/libSystem.B.dylib`. Windows calls `ExitProcess`.

Windows executables use the console subsystem by default, with a detached allocation policy. `--gui` selects the GUI subsystem. `--console` selects the console subsystem and overrides project `gui=1`. Shared libraries keep the console subsystem.

## Heap calls

`New` calls `OperatorNew` with the rounded size. `Del` of a class pointer runs the vtable destructor, then passes the object pointer to `OperatorDelete`. `DelArr` of a primitive array passes the pointer `New` returned. `DelArr` of a class array destroys each element through its vtable, then passes the original allocation address, which sits eight bytes before the first element.

## Object format notes

Linux images use fixed virtual addresses for `.text` and `.data`. Windows x64 images use a preferred image base of `0x140000000` and emit base relocations when absolute addresses are present. macOS images use a fixed data base in the current linker.

See [Linker](Linker).
