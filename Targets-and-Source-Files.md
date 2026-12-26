# Targets and Source Files

Request an untagged `.arc` file. ArctyxTools picks the first existing match for the current `--arch` and `--target`:

1. `Name_X64_Linux.arc`
2. `Name_Linux.arc`
3. `Name_X64.arc`
4. `Name.arc`

The same order applies to `#include` paths and to the heap unit. Pass an untagged name such as `--heap /path/to/Heap` and let the compiler select the tagged file.

## Tagged request

A request that already includes a tag is loaded as written. The tag must match `--arch` and `--target`.

| Request | Result |
| --- | --- |
| `Heap_X64_Linux.arc` with `--arch x64 --target linux` | Loaded as written |
| `Heap_X64_Linux.arc` with `--arch aarch64` | `Source "..." is for x64 but --arch is aarch64.` |
| `Heap_Linux.arc` with `--target windows` | `Source "..." is for linux but --target is windows.` |

Tag suffixes are matched case-insensitively. The recognized suffixes are `_AARCH64_Linux`, `_AARCH64_Windows`, `_AARCH64_MacOS`, `_X64_Linux`, `_X64_Windows`, `_X64_MacOS`, `_Linux`, `_Windows`, `_MacOS`, `_AARCH64`, and `_X64`.

## Symbol fallback

When the compiler selects a tagged file for an untagged request, it compiles that tagged file first. It then compiles the untagged base file. Any symbol the tagged file does not declare is taken from the base file. A symbol the tagged file declares keeps the tagged definition.

A program that includes an untagged unit on Linux x64 sees the tagged definitions for names the tagged file declares, and the base definitions for names only the base file declares.

The same fallback applies to namespaced units. `ehs::Console::FromBase` can live in the untagged file while `ehs::Console::FromTagged` lives in the tagged file.

A request that already names the tagged file loads only that file.

## OS path segments

A path that contains a `windows`, `linux`, `macos`, or `darwin` directory segment is treated as OS-specific. Loading that unit for a different `--target` is rejected:

```text
OS-specific unit "..." is for windows but --target is linux. Use a matching source for that target, or build OS-native libraries on windows.
```

## Missing source

If no candidate exists, the compiler reports:

```text
Could not open source "Name.arc" for --arch x64 --target linux.
```
