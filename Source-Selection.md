# Source selection

Ask ArctyxTools for an untagged `.arc` file. The tool then looks for a file that matches `--arch` and `--target`, in this order:

1. `Name_X64_Linux.arc`
2. `Name_Linux.arc`
3. `Name_X64.arc`
4. `Name.arc`

The same search applies to `#include` paths and to the heap unit. Pass `--heap Heap` and let the compiler pick `Heap_X64_Linux.arc` or the matching tagged unit.

## Ask for a tagged file

A request that already contains a tag is loaded as written. The tag has to match the current target:

- `Heap_X64_Linux.arc` with `--arch x64 --target linux` loads
- `Heap_X64_Linux.arc` with `--arch aarch64` reports `Source "..." is for x64 but --arch is aarch64.`
- `Heap_Linux.arc` with `--target windows` reports `Source "..." is for linux but --target is windows.`

Tag suffixes are matched without regard to case. The recognized suffixes are `_AARCH64_Linux`, `_AARCH64_Windows`, `_AARCH64_MacOS`, `_X64_Linux`, `_X64_Windows`, `_X64_MacOS`, `_Linux`, `_Windows`, `_MacOS`, `_AARCH64`, and `_X64`.

## Fill gaps from the untagged file

When the compiler selects a tagged file for an untagged request, it compiles the tagged file first and then the untagged base file. A symbol the tagged file declares keeps the tagged definition. A symbol only the base file declares is taken from the base file.

`tests/symbol_fallback.arc` includes `symbol_fallback_unit.arc`. On Linux x64 that include compiles `symbol_fallback_unit_X64_Linux.arc` and then the untagged unit, so `FromTagged()` returns `2`, `FromBase()` returns `7`, and `Overridden()` returns `9`.

The same fallback works for namespaced units. A request that already names the tagged file loads only that file.

## OS directory names

A path that contains a `windows`, `linux`, `macos`, or `darwin` directory segment is treated as OS-specific. Loading that unit for a different `--target` reports:

```text
OS-specific unit "..." is for windows but --target is linux. Use a matching source for that target, or build OS-native libraries on windows.
```

## Missing files

If no candidate exists, the compiler reports:

```text
Could not open source "Name.arc" for --arch x64 --target linux.
```
