# Chapter 30 — vcpkg

## Learning Objectives
- Install and manage packages with vcpkg
- Use manifest mode for reproducible builds
- Integrate vcpkg with CMake and CI

---

## Background

vcpkg is Microsoft's C/C++ package manager. It integrates tightly with CMake and Visual Studio, supports 2000+ libraries, and in manifest mode produces reproducible builds via `vcpkg.json`.

---

## Installation

```bash
git clone https://github.com/microsoft/vcpkg.git
cd vcpkg && ./bootstrap-vcpkg.sh   # Linux/macOS
# or
.\bootstrap-vcpkg.bat              # Windows

export VCPKG_ROOT=$(pwd)
```

---

## Manifest Mode (Recommended)

Create `vcpkg.json` in your project root:

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "dependencies": [
    "fmt",
    "nlohmann-json",
    {
      "name": "openssl",
      "version>=": "3.0"
    },
    {
      "name": "boost-asio",
      "features": ["ssl"]
    }
  ]
}
```

---

## CMake Integration

```cmake
# Toolchain file does the vcpkg integration:
# cmake -B build -DCMAKE_TOOLCHAIN_FILE=$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake

find_package(fmt CONFIG REQUIRED)
find_package(nlohmann_json CONFIG REQUIRED)

target_link_libraries(myapp PRIVATE
    fmt::fmt
    nlohmann_json::nlohmann_json
)
```

CMakePresets.json for convenience:
```json
{
  "version": 3,
  "configurePresets": [{
    "name": "default",
    "generator": "Ninja",
    "binaryDir": "${sourceDir}/build",
    "cacheVariables": {
      "CMAKE_TOOLCHAIN_FILE": "$env{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake",
      "CMAKE_BUILD_TYPE": "Release"
    }
  }]
}
```

---

## Triplets (Platform/ABI Selection)

```bash
vcpkg install fmt:x64-linux           # 64-bit Linux, dynamic
vcpkg install fmt:x64-linux-static    # 64-bit Linux, static
vcpkg install fmt:arm64-osx           # Apple Silicon

# Custom triplet: override settings
# Create triplets/x64-linux-static-crt.cmake
set(VCPKG_TARGET_ARCHITECTURE x64)
set(VCPKG_CRT_LINKAGE static)
set(VCPKG_LIBRARY_LINKAGE static)
set(VCPKG_CMAKE_SYSTEM_NAME Linux)
```

---

## Private Registries

```json
{
  "registries": [{
    "kind": "git",
    "repository": "https://github.com/my-org/vcpkg-registry",
    "baseline": "abc123",
    "packages": ["my-internal-lib"]
  }]
}
```

---

## Summary
- Manifest mode (`vcpkg.json`): declarative, reproducible, version-locked
- CMake toolchain file: zero-config integration
- Triplets: control platform, ABI, and linkage
- Private registries: host internal packages
