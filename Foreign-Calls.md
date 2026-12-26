# Foreign calls

Arctyx talks to the operating system with `Extern` for C ABI functions and `Syscall` for a kernel call. Addresses of Arctyx functions and globals can be passed as integers.

## `Extern`

The Windows heap unit declares:

```text
Extern "kernel32.dll" UInt_64 VirtualAlloc(UInt_64 address, UInt_64 size, UInt_32 type, UInt_32 protect)
Extern "kernel32.dll" UInt_32 VirtualFree(UInt_64 address, UInt_64 size, UInt_32 type)
```

The macOS heap unit declares:

```text
Extern "/usr/lib/libSystem.B.dylib" UInt_64 mmap(UInt_64 addr, UInt_64 size, UInt_64 protect, UInt_64 flags, UInt_64 fd, UInt_64 offset)
```

A declaration may omit the library string:

```text
Extern UInt_64 Helper(UInt_64 n)
```

`Extern` follows the native calling convention of the target and returns one value. A multi-value `Extern` reports `Platform ABI function cannot return multiple values: Name`. Windows executables import `kernel32` functions by DLL name. macOS heap units import from `/usr/lib/libSystem.B.dylib`.

## `Syscall`

The Linux x64 heap unit allocates with:

```text
UInt_64 raw = Syscall(9, 0, pages, 3, 34, none, 0)
```

`Syscall` takes the syscall number first, then up to six arguments.

- Linux x64: number in `rax`, arguments in `rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9`
- Linux AArch64: number in `x8`
- macOS: accepted by the compiler
- Windows: rejected with `Syscall is only available for --target linux or macos.`

Darwin does not provide a stable syscall ABI. macOS programs should use `Extern` with `/usr/lib/libSystem.B.dylib`.

## Function and data addresses

```text
UInt_64 fp = FnAddr(Twice)
fp(4)
addr = DataAddr(counter)
```

`FnAddr(Func)` is the address of a function. `DataAddr(global)` is the absolute address of a global. Foreign code can receive those addresses as integers. [Functions and calls](Functions-and-Calls) covers calling through a function pointer.
