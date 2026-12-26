# Building

## Requirements

- CMake 3.18.4 or newer
- A C++20 compiler

Linux and macOS use the system C++ compiler. Windows uses MSVC. The EHS sources used by the compiler live in `third_party/ehs`.

## Source build

From the repository root:

```bash
cmake -S . -B build
cmake --build build
```

On Windows, configure and build from a Visual Studio x64 developer shell, or from CLion with the Visual Studio toolchain.

Single-config generators write `ArctyxTools` into the build root. Multi-config generators, such as Visual Studio, write it into `build/Release` or `build/Debug`. CLion Ninja builds write into the CLion build directory.

Linux outputs include:

```text
build/ArctyxTools
build/libArctyx.so
build/plugins/architectures/libx64Arch.so
build/plugins/architectures/libaarch64Arch.so
build/plugins/languages/libArctyxLang.so
```

Windows uses `ArctyxTools.exe`, `Arctyx.dll`, and `.dll` plugins. macOS uses `libArctyx.dylib` and `.dylib` plugins.

A project build copies the `Heap_*.arc` units into the build directory. The compiler looks for those units next to `ArctyxTools`, then in the parent folder when the tool sits in `build`.

Plugins load from the directory that contains `ArctyxTools`. Linux and macOS builds look for the compiler library next to that executable.

## Release packages

[GitHub Releases](https://github.com/Karutoh/Arctyx/releases) contain:

- `arctyx-linux-x64.tar.gz`
- `arctyx-linux-aarch64.tar.gz`
- `arctyx-windows-x64.zip`
- `arctyx-macos-arm64.tar.gz`
- `arctyx-macos-x64.tar.gz`

Each archive includes `ArctyxTools`, the compiler library, plugins, and the heap units. Windows packages also include the MSVC runtime DLLs those binaries need.

Extract the archive and run the tool from that directory:

```bash
./ArctyxTools path/to/Main.arc Main
```

A tag named `v*` publishes the packages. Pushes and pull requests to `main` build the same packages.

To assemble the same layout as a release package:

```bash
bash scripts/package-release.sh build dist/arctyx .
```

## Tests

`tests/` contains language programs. Compile them from the repository root so relative paths resolve:

```bash
./build/ArctyxTools tests/destructors.arc destructors
./destructors
./build/ArctyxTools tests/lang_features.arc lang_features
./lang_features
```

`tests/alias_bad_prim.arc`, `tests/alias_bad_local.arc`, `tests/alias_bad_file.arc`, `tests/move_copy_error.arc`, and `tests/extra_class_parent.arc` are rejected at compile time.
