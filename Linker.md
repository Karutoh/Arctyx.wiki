# Linker

ArctyxTools links the compiled image itself. There is no separate linker command.

## Images

| Target | Executable | Shared library |
| --- | --- | --- |
| Linux | ELF | `.so` |
| Windows | PE | `.dll` |
| macOS | Mach-O | `.dylib` |

Linux images use a data base of `0x402000` plus any linked library data. Windows x64 images use a preferred image base of `0x140000000` and emit base relocations when absolute addresses are present. Small Windows PE images keep `.data` at RVA `0x5000`. Larger images place `.data` after `.rdata`. Windows AArch64 PE images load at the preferred image base. macOS images prefer linked address `0x100000000` and a data base of `0x100002000` plus any linked library data.

## Process start

An executable starts with a small stub:

1. Call `$vtable_init`.
2. Construct file-scope class objects.
3. Call `Main`. On Linux and macOS the stub zeros the first argument register, so `Main(Const Char_8 *args)` receives `Null`.
4. Exit with the value `Main` returned.

Linux uses the `exit` syscall: 60 on x64, 93 on AArch64. macOS calls `exit` from `/usr/lib/libSystem.B.dylib`. Windows calls `ExitProcess`.

Windows executables use the console subsystem by default, with a detached allocation policy, so launching them does not create a console window and Command Prompt waits for them to finish. `--gui` selects the GUI subsystem. `--console` selects the console subsystem and overrides project `gui=1`. Shared libraries keep the console subsystem.

## Vtables

Each compiled image stores a vtable for the classes it instantiates:

| Slot | Contents |
| --- | --- |
| 0 | type id |
| 1 | destructor, or 0 when the class needs no destructor |
| 2 and later | `Virt` methods, operators, and conversions |

Each executable or shared library initializes its own vtables before user code uses those classes. A consumer does not import another image's vtables.

## Unresolved symbols

The linker reports:

- `Linker Error: unresolved symbol "...".`
- `Linker Error: .text section is empty.`
- `Linker Error: could not write "...".`
- `Linker Error: short write to "...".`
- `Linker Error: Windows PE requires at least ExitProcess / kernel32 imports.`

## Debug information

`-g` emits DWARF for source-level debugging. `--release` omits it.
