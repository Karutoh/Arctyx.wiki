# Foreign Functions

## Extern

`Extern` declares a function implemented by a native library. The call uses the platform C ABI.

```text
Extern "kernel32.dll" UInt_64 GetStdHandle(UInt_32 nStdHandle)
Extern "libc.so.6" UInt_64 getpid()
Extern "/usr/lib/libSystem.B.dylib" Void exit(UInt_32 code)
Extern UInt_64 helper(UInt_64 n)
```

The optional string is the library name. On Linux that name is typically a `.so`. On Windows it is a DLL. On macOS it is a dylib.

The header ends with `)`. `Extern` declarations have no Arctyx body. `Extern` functions return a single value.

Linux executables that contain library `Extern` imports are linked as dynamic ELF images. Windows and macOS executables import the named libraries.

## Syscall

```text
UInt_64 n = Syscall(1, 1, data, size)
```

The first argument is the syscall number. Up to six further arguments are passed. The result is the kernel return value.

`Syscall` is available for `--target linux`. A Windows target rejects it. The compiler still accepts `Syscall` for `--target macos`, but Darwin does not provide a stable syscall ABI. macOS programs should import `/usr/lib/libSystem.B.dylib` with `Extern`.

Linux x64 and Linux AArch64 use different syscall numbers. On x64 Linux the number and arguments go in the Linux syscall registers. On AArch64 Linux the number goes in `x8`.

## FnAddr

```text
UInt_64 p = FnAddr(Add)
UInt_64 (*typed)(UInt_64 n) = FnAddr(Twice)
typed(5)
```

`FnAddr(FunctionName)` yields the absolute address of an Arctyx function. The address may be stored and called. A typed function-pointer initializer must be `FnAddr(Func)`.

## DataAddr

```text
UInt_64 p = DataAddr(counter)
```

`DataAddr(global)` yields the absolute address of a `.data` variable.

See [Runtime and ABI](Runtime-and-ABI) for argument registers and calling conventions.
