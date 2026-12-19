# Building

ArctyxTools is a CMake project. The compiler, architecture plugins, and language plugin are built together.

## Requirements

- CMake 3.18.4 or newer
- A C++20 compiler

Linux and macOS builds use the system C++ compiler. Windows builds use MinGW-w64 UCRT64. MSVC is not supported, because the compiler plugins use the Itanium C++ ABI.

The EHS sources used by the compiler live in `third_party/ehs`.

## Configure and build

From the repository root:

```bash
cmake -S . -B build
cmake --build build
```

On Windows, run those commands from an MSYS2 UCRT64 shell.

## Build outputs

Linux:

```text
build/ArctyxTools
build/libArctyx.so
build/plugins/architectures/libx64Arch.so
build/plugins/architectures/libaarch64Arch.so
build/plugins/languages/libArctyxLang.so
```

Windows uses `ArctyxTools.exe`, `libArctyx.dll`, and `.dll` plugins. macOS uses `libArctyx.dylib` and `.dylib` plugins.

Plugins must sit next to `ArctyxTools`:

```text
<ArctyxTools-dir>/plugins/architectures/
<ArctyxTools-dir>/plugins/languages/
```

ArctyxTools loads plugins from the directory that contains the executable. Studio and other hosts can change the working directory without breaking plugin lookup.

## Runtime library path

Linux and macOS builds load `libArctyx` from the directory that contains `ArctyxTools`. Release archives already use that layout.

## Releases

Push a `v*` tag to build packages on GitHub and attach them to the matching GitHub Release:

- `arctyx-linux-x64.tar.gz`
- `arctyx-linux-aarch64.tar.gz`
- `arctyx-windows-x64.zip`
- `arctyx-macos-arm64.tar.gz`
- `arctyx-macos-x64.tar.gz`

Each package contains `ArctyxTools`, the compiler library, plugins, and `std/`. Windows packages also include the MinGW runtime DLLs those binaries need. Current packages are listed on the [GitHub Releases](https://github.com/Karutoh/Arctyx/releases) page.

On macOS and Linux, Homebrew can install the matching release package:

```bash
brew install karutoh/tap/arctyx
```

That install puts `ArctyxTools` on `PATH`. If `--heap` is omitted, the wrapper uses the packaged heap unit.

Pushes and pull requests to `main` build and smoke-test the same packages.

## Plugins

| Plugin | Role |
| --- | --- |
| `libArctyx` | Compiler core, language support, linker |
| `x64Arch` | x64 architecture |
| `aarch64Arch` | AArch64 architecture |
| `ArctyxLang` | Arctyx language front end and code generation |

If no architecture plugin loads, `--arch` fails and the tool prints the loaded names.
