# Building

ArctyxTools is a CMake project. The compiler, architecture plugins, and language plugin are built together.

## Requirements

- CMake 3.18.4 or newer
- A C++20 compiler

The EHS sources used by the compiler live in `third_party/ehs`.

## Configure and build

From the repository root:

```bash
cmake -S . -B build
cmake --build build
```

## Build outputs

```text
build/ArctyxTools
build/libArctyx.so
build/plugins/architectures/libx64Arch.so
build/plugins/architectures/libaarch64Arch.so
build/plugins/languages/libArctyxLang.so
```

On Windows the shared objects use the platform library names. Plugins must sit next to `ArctyxTools`:

```text
<ArctyxTools-dir>/plugins/architectures/
<ArctyxTools-dir>/plugins/languages/
```

ArctyxTools loads plugins from the directory that contains the executable. Studio and other hosts can change the working directory without breaking plugin lookup.

## Runtime library path

Linux and macOS builds load `libArctyx` from the directory that contains `ArctyxTools`. Release archives already use that layout.

## Releases

Push a `v*` tag to build Linux, Windows, and macOS packages on GitHub and attach them to the matching GitHub Release. Each package contains `ArctyxTools`, the compiler library, plugins, and `std/`.

## Plugins

| Plugin | Role |
| --- | --- |
| `libArctyx` | Compiler core, language support, linker |
| `x64Arch` | x64 architecture |
| `aarch64Arch` | AArch64 architecture |
| `ArctyxLang` | Arctyx language front end and code generation |

If no architecture plugin loads, `--arch` fails and the tool prints the loaded names.
