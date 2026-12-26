# Foreign Functions

## `Extern`

```text
Extern "kernel32.dll" UInt_64 VirtualAlloc(UInt_64 address, UInt_64 size, UInt_32 type, UInt_32 protect)
Extern "kernel32.dll" UInt_32 VirtualFree(UInt_64 address, UInt_64 size, UInt_32 type)
Extern "/usr/lib/libSystem.B.dylib" UInt_64 mmap(UInt_64 addr, UInt_64 size, UInt_64 Prot, UInt_64 flags, UInt_64 fd, UInt_64 offset)
Extern UInt_64 Helper(UInt_64 n)
```

`Extern` declares a C ABI function. The optional string is the library that exports it. The function follows the native calling convention of the target.

`Extern` returns one value. A multi-value `Extern` reports `Platform ABI function cannot return multiple values: Name`.

Windows executables import `kernel32` functions by DLL name. macOS heap units import from `/usr/lib/libSystem.B.dylib`.

## `Syscall`

```text
UInt_64 raw = Syscall(number, a, b, c, d, e, f)
```

`Syscall` takes the syscall number first, then up to six arguments.

| Target | Availability |
| --- | --- |
| Linux x64 | syscall number in `rax`, arguments in `rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9` |
| Linux AArch64 | syscall number in `x8` |
| macOS | accepted by the compiler |
| Windows | rejected |

`Syscall is only available for --target linux or macos.`

Darwin does not provide a stable syscall ABI. macOS programs should use `Extern` with `/usr/lib/libSystem.B.dylib`. The shipped Linux heap units use `Syscall`. The shipped macOS heap units use `mmap` through `Extern`.

## Function and data addresses

`FnAddr(Func)` and `DataAddr(global)` produce absolute addresses that foreign code can receive as integers. See [Built-in Functions](Built-in-Functions).
