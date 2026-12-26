# Foreign Functions

## `Extern`

`Extern` declares a function implemented by a native library. The call uses the platform C ABI.

```text
Extern "kernel32.dll" UInt_64 GetStdHandle(UInt_32 nStdHandle)
Extern "libc.so.6" UInt_64 getpid()
Extern "/usr/lib/libSystem.B.dylib" Void exit(UInt_32 code)
Extern UInt_64 helper(UInt_64 n)
```

The optional string is the library name. On Linux that name is typically a `.so`. On Windows it is a DLL. On macOS it is a dylib.

The header ends with `)`. `Extern` declarations have no Arctyx body. An `Extern` function returns a single value. A multi-value `Extern` is rejected with `Platform ABI function cannot return multiple values`.

`Extern` cannot be marked `Const` after `()`.

Linux executables that contain library `Extern` imports are linked as dynamic ELF images. Windows and macOS executables import the named libraries.

## `Syscall`

```text
UInt_64 n = Syscall(1, 1, data, size)
```

The first argument is the syscall number. Up to six further arguments are passed, for seven arguments in total. The result is the kernel return value.

`Syscall` is accepted for `--target linux` and `--target macos`. Darwin does not provide a stable syscall ABI, so macOS programs should import `/usr/lib/libSystem.B.dylib` with `Extern`. Windows rejects `Syscall` with `Syscall is only available for --target linux or macos.`

Linux x64 and Linux AArch64 use different syscall numbers. On x64 Linux the number and arguments go in the Linux syscall registers. On AArch64 Linux the number goes in `x8`.

## `FnAddr`

```text
UInt_64 p = FnAddr(Add)
UInt_64 (*typed)(UInt_64 n) = FnAddr(Twice)
p(4)
typed(5)
```

`FnAddr(FunctionName)` yields the absolute address of an Arctyx function. The address may be stored in an integer local or a typed function pointer and called. A typed function-pointer initializer must be `FnAddr(Func)`. An unknown name fails with `Unknown function in FnAddr.`

A function whose address is taken is compiled with the platform ABI, so it returns one value.

## `DataAddr`

```text
UInt_64 p = DataAddr(counter)
counterAddr = DataAddr(counter)
```

`DataAddr(global)` yields the absolute address of a `.data` variable. The compiled form is an assignment into a local.

See [Runtime and ABI](Runtime-and-ABI) for argument registers and calling conventions.
