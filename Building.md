# Building

ArctyxTools is a CMake project. The compiler, architecture plugins, and language plugin are built together.

## Requirements

- CMake 3.18.4 or newer
- A C++20 compiler

Linux and macOS builds use the system C++ compiler. Windows builds use MSVC.

The EHS sources used by the compiler live in `third_party/ehs`.

## Configure and build

From the repository root:

```bash
cmake -S . -B build
cmake --build build
```

On Windows, configure and build from a Visual Studio x64 developer shell, or from CLion with the Visual Studio toolchain. A Visual Studio generator is multi-config, so pass `--config Release` or `--config Debug` to `cmake --build`.

A project build copies the `Heap_*.arc` units into the build directory.

## Build outputs

Linux:

```text
build/ArctyxTools
build/libArctyx.so
build/plugins/architectures/libx64Arch.so
build/plugins/architectures/libaarch64Arch.so
build/plugins/languages/libArctyxLang.so
build/Heap_*.arc
```

Windows MSVC builds with a Visual Studio generator:

```text
build/Release/ArctyxTools.exe
build/Release/Arctyx.dll
build/Release/plugins/architectures/x64Arch.dll
build/Release/plugins/architectures/aarch64Arch.dll
build/Release/plugins/languages/ArctyxLang.dll
build/Heap_*.arc
```

CLion Ninja builds write the same files into the CLion build directory, such as `cmake-build-release/ArctyxTools.exe` and `cmake-build-release/plugins/languages/ArctyxLang.dll`. Heap units are copied into that build directory. A Visual Studio generator places the executable, compiler library, and plugins under `build/Release` or `build/Debug`, and copies heap units into `build`. macOS uses `libArctyx.dylib` and `.dylib` plugins.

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

Each package contains `ArctyxTools`, the compiler library, plugins, and the heap units. Windows packages also include the MSVC runtime DLLs those binaries need: `vcruntime140.dll`, `vcruntime140_1.dll`, and `msvcp140.dll`. Current packages are listed on the [GitHub Releases](https://github.com/Karutoh/Arctyx/releases) page.

Pushes and pull requests to `main` build and smoke-test the same packages. The Windows job configures with Visual Studio x64 and packages `build/Release`.

To assemble the same layout as a release package:

```bash
bash scripts/package-release.sh build dist/arctyx .
```

On a Visual Studio Windows build, pass `build/Release` as the build directory.

## Plugins

| Plugin | Role |
| --- | --- |
| `libArctyx` / `Arctyx.dll` | Compiler core, language support, linker |
| `x64Arch` | x64 architecture |
| `aarch64Arch` | AArch64 architecture |
| `ArctyxLang` | Arctyx language front end and code generation |

If no architecture plugin loads, `--arch` fails and the tool prints the loaded names.
