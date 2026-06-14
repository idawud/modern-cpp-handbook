# Chapter 29 — CMake

## Learning Objectives
- Write modern target-based CMake
- Use FetchContent and find_package correctly
- Create installable, exportable packages
- Integrate with CI systems

---

## Modern CMake Philosophy

Modern CMake (3.14+) is about **targets and properties**, not variables. Every dependency becomes a target; properties flow transitively.

```
Target ──► PUBLIC properties  ──► propagate to dependents
       ──► PRIVATE properties ──► only for this target
       ──► INTERFACE properties ──► only for dependents, not this target
```

---

## Minimal Modern CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.20)
project(MyApp VERSION 1.2.0 LANGUAGES CXX)

# Global standards (affects all targets)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)   # no GNU extensions

# Library target
add_library(mylib STATIC
    src/network.cpp
    src/protocol.cpp
)

target_include_directories(mylib
    PUBLIC  include/          # consumers get this include path
    PRIVATE src/internal/     # only this target gets this path
)

target_compile_options(mylib
    PRIVATE
        $<$<CXX_COMPILER_ID:GNU,Clang>:-Wall -Wextra -Wpedantic>
        $<$<CXX_COMPILER_ID:MSVC>:/W4 /WX>
)

target_compile_features(mylib PUBLIC cxx_std_20)

# Executable target
add_executable(myapp src/main.cpp)
target_link_libraries(myapp
    PRIVATE mylib       # myapp links to mylib; include dirs/flags flow transitively
)
```

---

## Finding Dependencies

```cmake
# find_package: locate installed library
find_package(OpenSSL 3.0 REQUIRED)
target_link_libraries(mylib PRIVATE OpenSSL::SSL OpenSSL::Crypto)

# CMake-aware libraries expose IMPORTED targets (OpenSSL::SSL, etc.)
# Traditional libraries use variables: ${OPENSSL_LIBRARIES}, ${OPENSSL_INCLUDE_DIRS}

find_package(Threads REQUIRED)
target_link_libraries(mylib PRIVATE Threads::Threads)

find_package(fmt 9.0 REQUIRED)
target_link_libraries(mylib PUBLIC fmt::fmt)
```

---

## FetchContent — Dependency as CMake Subproject

```cmake
include(FetchContent)

FetchContent_Declare(
    googletest
    GIT_REPOSITORY https://github.com/google/googletest.git
    GIT_TAG        v1.14.0
    GIT_SHALLOW    TRUE
)
FetchContent_MakeAvailable(googletest)

FetchContent_Declare(
    fmt
    GIT_REPOSITORY https://github.com/fmtlib/fmt.git
    GIT_TAG        10.1.1
    GIT_SHALLOW    TRUE
)
FetchContent_MakeAvailable(fmt)

target_link_libraries(mylib PRIVATE fmt::fmt)
```

---

## Testing with CTest

```cmake
enable_testing()

add_executable(tests
    tests/test_network.cpp
    tests/test_protocol.cpp
)
target_link_libraries(tests PRIVATE mylib GTest::gtest_main)
include(GoogleTest)
gtest_discover_tests(tests)

# Run: cmake --build build && ctest --test-dir build -V
```

---

## Install and Export

```cmake
include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

install(TARGETS mylib
    EXPORT  MyLibTargets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

install(DIRECTORY include/
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

install(EXPORT MyLibTargets
    FILE        MyLibTargets.cmake
    NAMESPACE   MyLib::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/MyLib
)

configure_package_config_file(
    cmake/MyLibConfig.cmake.in
    ${CMAKE_CURRENT_BINARY_DIR}/MyLibConfig.cmake
    INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/MyLib
)

install(FILES ${CMAKE_CURRENT_BINARY_DIR}/MyLibConfig.cmake
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/MyLib
)
```

---

## Compiler Flags for Different Builds

```cmake
# Per-config flags:
target_compile_options(mylib PRIVATE
    $<$<CONFIG:Debug>:   -g -O0 -fsanitize=address,undefined>
    $<$<CONFIG:Release>: -O3 -DNDEBUG -march=native>
    $<$<CONFIG:RelWithDebInfo>: -O2 -g>
)

target_link_options(mylib PRIVATE
    $<$<CONFIG:Debug>: -fsanitize=address,undefined>
)
```

---

## CI Integration (GitHub Actions)

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - name: Install deps
        run: sudo apt-get install -y ninja-build
      - name: Configure
        run: cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
      - name: Build
        run: cmake --build build --parallel
      - name: Test
        run: ctest --test-dir build -V --output-on-failure
```

---

## Summary
- Modern CMake: targets + properties, not global variables
- `target_link_libraries` with PUBLIC/PRIVATE/INTERFACE controls transitive propagation
- `FetchContent`: reproducible source-based dependency management
- `find_package` with IMPORTED targets: zero-setup integration with installed packages
- `install(EXPORT ...)`: make your library findable by other CMake projects
