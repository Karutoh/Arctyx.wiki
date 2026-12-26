# Build the compiler

ArctyxTools is built with CMake and a C++20 compiler. Linux and macOS use the system C++ compiler. Windows uses MSVC. The EHS sources the compiler links live in `third_party/ehs`.

## Configure and build

From the repository root:

```bash
cmake -S . -B build
cmake --build build
```

CMake 3.18.4 or newer is required. On Windows, configure from a Visual Studio x64 developer shell or from CLion with the Visual Studio toolchain.

A single-config generator writes `ArctyxTools` into the build root. Visual Studio writes it into `build/Release` or `build/Debug`. CLion Ninja writes into the CLion build directory.

A Linux tree after the build looks like this:

```text
build/ArctyxTools
build/libArctyx.so
build/plugins/architectures/libx64Arch.so
build/plugins/architectures/libaarch64Arch.so
build/plugins/languages/libArctyxLang.so
```

Windows uses `ArctyxTools.exe`, `Arctyx.dll`, and `.dll` plugins. macOS uses `libArctyx.dylib` and `.dylib` plugins.

The build copies `Heap_*.arc` into the build directory. ArctyxTools loads architecture plugins from `plugins/architectures` and the language plugin from `plugins/languages`, both next to the executable. Linux and macOS also look for the compiler library next to that executable. The heap search looks next to the tool, then in the parent folder when the tool sits in `build`.

## Release packages

GitHub Releases publish:

- `arctyx-linux-x64.tar.gz`
- `arctyx-linux-aarch64.tar.gz`
- `arctyx-windows-x64.zip`
- `arctyx-macos-arm64.tar.gz`
- `arctyx-macos-x64.tar.gz`

Each archive contains `ArctyxTools`, the compiler library, plugins, and the heap units. Windows packages also contain the MSVC runtime DLLs those binaries need.

A tag named `v*` publishes the packages. Pushes and pull requests to `main` build the same packages. To assemble the release layout locally:

```bash
bash scripts/package-release.sh build dist/arctyx .
```

## Compile the tests

Run the compiler from the repository root so relative paths resolve:

```bash
./build/ArctyxTools tests/destructors.arc destructors
./destructors
./build/ArctyxTools tests/lang_features.arc lang_features
./lang_features
```

`tests/alias_bad_prim.arc`, `tests/alias_bad_local.arc`, `tests/alias_bad_file.arc`, `tests/move_copy_error.arc`, and `tests/extra_class_parent.arc` are supposed to fail at compile time.
