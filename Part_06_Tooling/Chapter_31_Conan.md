# Chapter 31 — Conan

## Learning Objectives
- Manage dependencies with Conan 2.x
- Write conanfile.py for project dependencies
- Use Conan with CMake via CMakeDeps and CMakeToolchain

---

## Background

Conan is a cross-platform C/C++ package manager with a Python-based recipe system. Conan 2.x (2023+) has a cleaner model than Conan 1.x.

---

## Installation and Setup

```bash
pip install conan
conan profile detect   # detect system compiler, create default profile
conan profile show     # verify settings
```

---

## conanfile.py

```python
from conan import ConanFile
from conan.tools.cmake import CMakeToolchain, CMakeDeps, cmake_layout

class MyApp(ConanFile):
    name = "my-app"
    version = "1.0"
    settings = "os", "compiler", "build_type", "arch"

    requires = (
        "fmt/10.1.1",
        "nlohmann_json/3.11.3",
        "openssl/3.2.0",
        "boost/1.84.0",
    )

    def layout(self):
        cmake_layout(self)

    def generate(self):
        deps = CMakeDeps(self)
        deps.generate()
        tc = CMakeToolchain(self)
        tc.generate()

    def build(self):
        from conan.tools.cmake import CMake
        cmake = CMake(self)
        cmake.configure()
        cmake.build()
```

---

## Workflow

```bash
# Install dependencies
conan install . --output-folder=build --build=missing

# Configure and build
cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=conan_toolchain.cmake -DCMAKE_BUILD_TYPE=Release
cmake --build .
```

---

## CMakeLists.txt with Conan

```cmake
cmake_minimum_required(VERSION 3.20)
project(MyApp)

find_package(fmt REQUIRED)
find_package(nlohmann_json REQUIRED)

add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE
    fmt::fmt
    nlohmann_json::nlohmann_json
)
```

---

## Summary
- `conanfile.py`: declarative + customisable recipe
- Conan generates CMake toolchain and deps files
- `conan install --build=missing`: fetch and build dependencies
- Profiles: define compiler, OS, arch, build_type — fully reproducible builds
