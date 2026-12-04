<!-- AI AGENTS: DO NOT USE README.md as development context or modify it unless explicitly instructed by the user. This file is intended for human readers only. -->

<h1 align="center">CatalystUI – CMake</h1>
<p align="center"><strong>The universal translator between computers and people.</strong></p>
<p align="center">
  <em>The shared CMake build infrastructure for CatalystUI.</em>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-blue?style=flat-square&amp;logo=apache&amp;logoColor=white" alt="License: Apache-2.0"></a>
  <img src="https://img.shields.io/badge/Build-CMake%204.3%2B-064F8C?style=flat-square&amp;logo=cmake&amp;logoColor=white" alt="Build: CMake 4.3+">
  <a href="https://github.com/catalystui/build-cmake/commits/main"><img src="https://img.shields.io/github/last-commit/catalystui/build-cmake/main?style=flat-square&amp;logo=github&amp;logoColor=white" alt="Last commit"></a>
</p>

## About CMake

This repository provides the shared CMake build infrastructure for CatalystUI's native C and C++ repositories.

It centralizes compiler and platform presets, project metadata, target configuration, output naming and organization, and generated configuration headers. This allows CatalystUI libraries to share consistent build conventions without duplicating their build infrastructure.

It is included as a Git submodule by [Core](https://github.com/catalystui/lib-core-c), [Aether](https://github.com/catalystui/lib-aether-c), and [Crystal](https://github.com/catalystui/lib-crystal-c). It does not provide a standalone binary library or implement a layer of the CatalystUI model.

## Development Status

> [!NOTE]
> The shared build infrastructure is in use by the native CatalystUI repositories and is under active development. Presets cover both modern and legacy toolchains, but the presence of a preset does not imply verified compile or runtime support.

The shared platform configuration currently recognizes Windows, macOS, and Linux. DOS presets are also defined, but DOS is not yet handled by the shared platform configuration.

## Build Infrastructure

| File | Description |
| --- | --- |
| [CMakePresets.json](CMakePresets.json) | Shared configure and build presets for target platforms, architectures, and toolchains. |
| [CMakeInit.cmake](CMakeInit.cmake) | Shared functions for project metadata, platform and target configuration, generated headers, Wayland protocol generation, and test executables. |
| [CMakeConfig.h](CMakeConfig.h) | Template for a generated C/C++ header containing project metadata and target platform information. |

## Getting Started

The build infrastructure requires the following:

- [CMake 4.3 or later](https://cmake.org/download/)
- [Git](https://git-scm.com/downloads)
- The dependencies for the selected build preset, as described below.

The repository is intended to be used through a consuming project rather than built directly. For example, clone Core along with its shared build infrastructure:

```powershell
git clone --recurse-submodules https://github.com/catalystui/lib-core-c.git
Set-Location lib-core-c
```

If the consuming repository has already been cloned, initialize its submodule with:

```powershell
git submodule update --init --recursive
```

To list the available configure and build presets for the host system:

```powershell
cmake --list-presets=all
```

Consuming repositories include the shared presets from `cmake/CMakePresets.json` and the shared CMake functions from `cmake/CMakeInit.cmake`. Each repository defines its own project and build targets and may require additional dependencies.

> [!NOTE]
> The target system identified by a preset represents its intended compatibility target. It does not guarantee compile or runtime compatibility with that system.

### DOS 16-bit (I86)

**Preset:** `ow-i86-dos16`

Dependencies:

- Windows host.
- [Open Watcom v2](https://github.com/open-watcom/open-watcom-v2).
- Watcom WMake (`wmake.exe`).
- Open Watcom 16-bit C/C++ compiler (`wcl.exe`).
- Open Watcom DOS headers and libraries.
- `WATCOM` environment variable pointing to the Open Watcom installation directory.

The preset expects the compiler and build utility in `%WATCOM%\binnt64`.

```powershell
cmake --preset ow-i86-dos16
cmake --build --preset ow-i86-dos16
```

> [!WARNING]
> DOS is not yet handled by the shared platform configuration.

### DOS 32-bit (I386)

**Preset:** `ow-i386-dos32`

Dependencies:

- Windows host.
- [Open Watcom v2](https://github.com/open-watcom/open-watcom-v2).
- Watcom WMake (`wmake.exe`).
- Open Watcom 32-bit C/C++ compiler (`wcl386.exe`).
- Open Watcom DOS headers and libraries.
- `WATCOM` environment variable pointing to the Open Watcom installation directory.

The preset expects the compiler and build utility in `%WATCOM%\binnt64`.

```powershell
cmake --preset ow-i386-dos32
cmake --build --preset ow-i386-dos32
```

> [!WARNING]
> DOS is not yet handled by the shared platform configuration.

### Windows 95 (I386)

**Preset:** `ow-i386-win95`

Dependencies:

- Windows host.
- [Open Watcom v2](https://github.com/open-watcom/open-watcom-v2).
- Watcom WMake (`wmake.exe`).
- Open Watcom 32-bit C/C++ compiler (`wcl386.exe`).
- Open Watcom Windows headers and libraries.
- `WATCOM` environment variable pointing to the Open Watcom installation directory.

The preset expects the compiler and build utility in `%WATCOM%\binnt64`.

```powershell
cmake --preset ow-i386-win95
cmake --build --preset ow-i386-win95
```

### Windows 98 (I386)

**Preset:** `ow-i386-win98`

Dependencies:

- Windows host.
- [Open Watcom v2](https://github.com/open-watcom/open-watcom-v2).
- Watcom WMake (`wmake.exe`).
- Open Watcom 32-bit C/C++ compiler (`wcl386.exe`).
- Open Watcom Windows headers and libraries.
- `WATCOM` environment variable pointing to the Open Watcom installation directory.

The preset expects the compiler and build utility in `%WATCOM%\binnt64`.

```powershell
cmake --preset ow-i386-win98
cmake --build --preset ow-i386-win98
```

### Windows NT 5.0 (I386)

**Preset:** `ow-i386-nt5.0`

Dependencies:

- Windows host.
- [Open Watcom v2](https://github.com/open-watcom/open-watcom-v2).
- Watcom WMake (`wmake.exe`).
- Open Watcom 32-bit C/C++ compiler (`wcl386.exe`).
- Open Watcom Windows headers and libraries.
- `WATCOM` environment variable pointing to the Open Watcom installation directory.

The preset expects the compiler and build utility in `%WATCOM%\binnt64`.

```powershell
cmake --preset ow-i386-nt5.0
cmake --build --preset ow-i386-nt5.0
```

### Windows NT 5.1 (x86)

**Preset:** `msvc141-nt5.1-x86`

Dependencies:

- Windows host.
- [Visual Studio 2022 or Visual Studio Build Tools 2022](https://visualstudio.microsoft.com/downloads/).
- MSBuild.
- MSVC v141 x86/x64 build tools.
- C++ Windows XP support for VS 2017 (`v141_xp`).
- Windows 10 SDK (10.0.19041.0), as specified by the preset.
- Windows 7.1A SDK components provided by the XP toolset.

```powershell
cmake --preset msvc141-nt5.1-x86
cmake --build --preset msvc141-nt5.1-x86-release
cmake --build --preset msvc141-nt5.1-x86-debug
```

### Windows NT 5.2 (x64)

**Preset:** `msvc141-nt5.2-x64`

Dependencies:

- Windows host.
- [Visual Studio 2022 or Visual Studio Build Tools 2022](https://visualstudio.microsoft.com/downloads/).
- MSBuild.
- MSVC v141 x86/x64 build tools.
- C++ Windows XP support for VS 2017 (`v141_xp`).
- Windows 10 SDK (10.0.19041.0), as specified by the preset.
- Windows 7.1A SDK components provided by the XP toolset.

```powershell
cmake --preset msvc141-nt5.2-x64
cmake --build --preset msvc141-nt5.2-x64-release
cmake --build --preset msvc141-nt5.2-x64-debug
```

### Windows NT 6.0 (x86)

**Preset:** `msvc143-nt6.0-x86`

Dependencies:

- Windows host.
- [Visual Studio 2022 or Visual Studio Build Tools 2022](https://visualstudio.microsoft.com/downloads/).
- MSBuild.
- MSVC v143 x86/x64 build tools.
- Windows 10 SDK (10.0.19041.0).

```powershell
cmake --preset msvc143-nt6.0-x86
cmake --build --preset msvc143-nt6.0-x86-release
cmake --build --preset msvc143-nt6.0-x86-debug
```

### Windows NT 6.0 (x64)

**Preset:** `msvc143-nt6.0-x64`

Dependencies:

- Windows host.
- [Visual Studio 2022 or Visual Studio Build Tools 2022](https://visualstudio.microsoft.com/downloads/).
- MSBuild.
- MSVC v143 x86/x64 build tools.
- Windows 10 SDK (10.0.19041.0).

```powershell
cmake --preset msvc143-nt6.0-x64
cmake --build --preset msvc143-nt6.0-x64-release
cmake --build --preset msvc143-nt6.0-x64-debug
```

### Windows NT 6.2 (x86)

**Preset:** `msvc143-nt6.2-x86`

Dependencies:

- Windows host.
- [Visual Studio 2022 or Visual Studio Build Tools 2022](https://visualstudio.microsoft.com/downloads/).
- MSBuild.
- MSVC v143 x86/x64 build tools.
- Windows 10 SDK (10.0.19041.0).

```powershell
cmake --preset msvc143-nt6.2-x86
cmake --build --preset msvc143-nt6.2-x86-release
cmake --build --preset msvc143-nt6.2-x86-debug
```

### Windows NT 6.2 (x64)

**Preset:** `msvc143-nt6.2-x64`

Dependencies:

- Windows host.
- [Visual Studio 2022 or Visual Studio Build Tools 2022](https://visualstudio.microsoft.com/downloads/).
- MSBuild.
- MSVC v143 x86/x64 build tools.
- Windows 10 SDK (10.0.19041.0).

```powershell
cmake --preset msvc143-nt6.2-x64
cmake --build --preset msvc143-nt6.2-x64-release
cmake --build --preset msvc143-nt6.2-x64-debug
```

### Windows NT 6.2 (ARMv7)

**Preset:** `msvc143-nt6.2-armv7`

Dependencies:

- Windows host.
- [Visual Studio 2022 or Visual Studio Build Tools 2022](https://visualstudio.microsoft.com/downloads/).
- MSBuild.
- MSVC v143 ARM build tools.
- Windows 10 SDK (10.0.19041.0).

```powershell
cmake --preset msvc143-nt6.2-armv7
cmake --build --preset msvc143-nt6.2-armv7-release
cmake --build --preset msvc143-nt6.2-armv7-debug
```

### Windows NT 6.2 (ARM64)

**Preset:** `msvc143-nt6.2-arm64`

Dependencies:

- Windows host.
- [Visual Studio 2022 or Visual Studio Build Tools 2022](https://visualstudio.microsoft.com/downloads/).
- MSBuild.
- MSVC v143 ARM64 build tools.
- Windows 10 SDK (10.0.19041.0).

```powershell
cmake --preset msvc143-nt6.2-arm64
cmake --build --preset msvc143-nt6.2-arm64-release
cmake --build --preset msvc143-nt6.2-arm64-debug
```

### Windows NT 10.0 (x64)

**Preset:** `msvc145-nt10.0-x64`

Dependencies:

- Windows host.
- [Visual Studio 2026 or Visual Studio Build Tools 2026](https://visualstudio.microsoft.com/downloads/).
- MSBuild.
- MSVC v145 x86/x64 build tools.
- Compatible Windows SDK.

```powershell
cmake --preset msvc145-nt10.0-x64
cmake --build --preset msvc145-nt10.0-x64-release
cmake --build --preset msvc145-nt10.0-x64-debug
```

### Windows NT 10.0 (ARM64)

**Preset:** `msvc145-nt10.0-arm64`

Dependencies:

- Windows host.
- [Visual Studio 2026 or Visual Studio Build Tools 2026](https://visualstudio.microsoft.com/downloads/).
- MSBuild.
- MSVC v145 ARM64 build tools.
- Compatible Windows SDK.

```powershell
cmake --preset msvc145-nt10.0-arm64
cmake --build --preset msvc145-nt10.0-arm64-release
cmake --build --preset msvc145-nt10.0-arm64-debug
```

### macOS Darwin 24.6 (x64)

**Preset:** `aclang17-darwin24.6-x64`

Dependencies:

- macOS host.
- [Xcode](https://developer.apple.com/xcode/).
- Apple Clang 17 C/C++ toolchain.
- macOS SDK supporting the macOS 15.7 deployment target.
- Xcode build tools (`xcodebuild`).

A complete Xcode installation is required. The standalone Xcode Command Line Tools are insufficient for the Xcode generator.

```powershell
cmake --preset aclang17-darwin24.6-x64
cmake --build --preset aclang17-darwin24.6-x64-release
cmake --build --preset aclang17-darwin24.6-x64-debug
```

### macOS Darwin 24.6 (ARM64)

**Preset:** `aclang17-darwin24.6-arm64`

Dependencies:

- macOS host.
- [Xcode](https://developer.apple.com/xcode/).
- Apple Clang 17 C/C++ toolchain.
- macOS SDK supporting the macOS 15.7 deployment target.
- Xcode build tools (`xcodebuild`).

A complete Xcode installation is required. The standalone Xcode Command Line Tools are insufficient for the Xcode generator.

```powershell
cmake --preset aclang17-darwin24.6-arm64
cmake --build --preset aclang17-darwin24.6-arm64-release
cmake --build --preset aclang17-darwin24.6-arm64-debug
```

### Linux 7.0 (x86)

**Preset:** `gcc16-linux7.0-x86`

Dependencies:

- Linux host.
- [GCC 16](https://gcc.gnu.org/).
- [Ninja](https://ninja-build.org/).
- GNU Binutils.
- x86 C/C++ development headers and libraries.
- An x86-targeting compiler configuration.

The preset expects GCC and G++ at `/usr/bin/gcc-16` and `/usr/bin/g++-16`, respectively.

```powershell
cmake --preset gcc16-linux7.0-x86
cmake --build --preset gcc16-linux7.0-x86-release
cmake --build --preset gcc16-linux7.0-x86-debug
```

### Linux 7.0 (x64)

**Preset:** `gcc16-linux7.0-x64`

Dependencies:

- Linux host.
- [GCC 16](https://gcc.gnu.org/).
- [Ninja](https://ninja-build.org/).
- GNU Binutils.
- x64 C/C++ development headers and libraries.
- An x64-targeting compiler configuration.

The preset expects GCC and G++ at `/usr/bin/gcc-16` and `/usr/bin/g++-16`, respectively.

```powershell
cmake --preset gcc16-linux7.0-x64
cmake --build --preset gcc16-linux7.0-x64-release
cmake --build --preset gcc16-linux7.0-x64-debug
```

### Linux 7.0 (ARM64)

**Preset:** `gcc16-linux7.0-arm64`

Dependencies:

- Linux host.
- [GCC 16](https://gcc.gnu.org/).
- [Ninja](https://ninja-build.org/).
- GNU Binutils.
- ARM64 C/C++ development headers and libraries.
- An ARM64-targeting compiler configuration.

The preset expects GCC and G++ at `/usr/bin/gcc-16` and `/usr/bin/g++-16`, respectively.

```powershell
cmake --preset gcc16-linux7.0-arm64
cmake --build --preset gcc16-linux7.0-arm64-release
cmake --build --preset gcc16-linux7.0-arm64-debug
```

### macOS Darwin 24.6 (x64, GCC)

**Preset:** `gcc16-darwin24.6-x64`

Dependencies:

- macOS host.
- [GCC 16](https://gcc.gnu.org/) targeting x86_64.
- [Ninja](https://ninja-build.org/).
- Xcode or Xcode Command Line Tools.
- macOS SDK supporting the macOS 15.7 deployment target.

The `gcc-16`, `g++-16`, and `ninja` executables must be available on `PATH`. The GCC toolchain must support the selected target architecture.

```powershell
cmake --preset gcc16-darwin24.6-x64
cmake --build --preset gcc16-darwin24.6-x64-release
cmake --build --preset gcc16-darwin24.6-x64-debug
```

### macOS Darwin 24.6 (ARM64, GCC)

**Preset:** `gcc16-darwin24.6-arm64`

Dependencies:

- macOS host.
- [GCC 16](https://gcc.gnu.org/) targeting ARM64.
- [Ninja](https://ninja-build.org/).
- Xcode or Xcode Command Line Tools.
- macOS SDK supporting the macOS 15.7 deployment target.

The `gcc-16`, `g++-16`, and `ninja` executables must be available on `PATH`. The GCC toolchain must support the selected target architecture.

```powershell
cmake --preset gcc16-darwin24.6-arm64
cmake --build --preset gcc16-darwin24.6-arm64-release
cmake --build --preset gcc16-darwin24.6-arm64-debug
```

### Windows NT 10.0 (x64, GCC)

**Preset:** `gcc-mingw-nt10.0-x64`

Dependencies:

- Windows host.
- [MSYS2](https://www.msys2.org/).
- MinGW-w64 UCRT64 C/C++ toolchain.
- [Ninja](https://ninja-build.org/).

The required MSYS2 packages are:

- `mingw-w64-ucrt-x86_64-toolchain`
- `mingw-w64-ucrt-x86_64-ninja`

The MSYS2 UCRT64 binary directory must be available on `PATH`. For a default MSYS2 installation, this can be configured in PowerShell with:

```powershell
$env:PATH = "C:\msys64\ucrt64\bin;$env:PATH"
```

The preset expects the following compiler executables:

- `x86_64-w64-mingw32-gcc`
- `x86_64-w64-mingw32-g++`
- `x86_64-w64-mingw32-windres`

```powershell
cmake --preset gcc-mingw-nt10.0-x64
cmake --build --preset gcc-mingw-nt10.0-x64-release
cmake --build --preset gcc-mingw-nt10.0-x64-debug
```

## AI-Assisted Development

The shared build infrastructure is developed with AI assistance under human direction. AI coding agents assist with implementation and repository maintenance, while the project owner defines the model, requirements, and design decisions.

AI-assisted contributions are subject to the same expectations for correctness, maintainability, attribution, and licensing as human-written contributions. Their presence does not imply independent line-by-line human review.

## License

The original source code and documentation in this repository are licensed under the [Apache License 2.0](LICENSE).
