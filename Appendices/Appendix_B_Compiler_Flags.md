# Appendix B — Compiler Flags Reference

## GCC / Clang Common Flags

### Language Standard

```bash
-std=c++17          # C++17
-std=c++20          # C++20
-std=c++23          # C++23
-std=c++2c          # C++26 (experimental)
-std=gnu++20        # C++20 + GNU extensions (avoid for portable code)
```

### Warning Flags

```bash
# Essential for all projects:
-Wall               # common warnings
-Wextra             # extra warnings
-Wpedantic          # strict standard conformance

# Highly recommended:
-Wshadow            # variable shadows another
-Wnon-virtual-dtor  # base class without virtual destructor
-Wold-style-cast    # C-style casts
-Wcast-align        # potentially misaligned pointer cast
-Wunused            # unused variables/parameters
-Woverloaded-virtual # hidden virtual overloads
-Wconversion        # implicit type conversions
-Wsign-conversion   # signed/unsigned conversion
-Wnull-dereference  # (GCC) potential null pointer dereference
-Wdouble-promotion  # float promoted to double
-Wformat=2          # format string checks

# Make warnings errors (use in CI):
-Werror             # all warnings become errors
-Werror=shadow      # only specific warning becomes error
```

### Optimisation Flags

```bash
-O0                 # no optimisation (fastest compile, for debugging)
-O1                 # basic optimisation
-O2                 # recommended for release (safe, good performance)
-O3                 # aggressive (may increase binary size)
-Os                 # optimise for size
-Og                 # debug-friendly optimisation (better than -O0 for debug builds)
-Ofast              # -O3 + -ffast-math (breaks IEEE 754 — use carefully)

# Specific:
-ffast-math         # approximate floating-point (breaks NaN checks etc.)
-march=native       # optimise for current CPU (breaks portability)
-march=x86-64-v3    # target AVX2 (portable within modern x86-64)
-fno-omit-frame-pointer  # needed for profiling, sanitizers, crash reports
```

### Debug Flags

```bash
-g                  # debug symbols (DWARF format)
-g3                 # maximum debug info (includes macros)
-ggdb               # GDB-specific debug info
-gdwarf-5           # use DWARF 5 format (more compact)
```

### Sanitizer Flags

```bash
# Address + UB (recommended for development):
-fsanitize=address,undefined
-fno-sanitize-recover=all    # halt on first error
-fno-omit-frame-pointer      # needed for stack traces

# Thread sanitizer:
-fsanitize=thread

# Memory sanitizer (Clang only):
-fsanitize=memory

# Link flags must match compile flags:
# Add -fsanitize=... to both CXXFLAGS and LDFLAGS
```

### Link-Time Optimisation

```bash
-flto               # enable LTO
-flto=thin          # Clang ThinLTO (parallel, faster)
-fuse-linker-plugin # GCC: use linker plugin for better LTO
```

### Code Generation

```bash
-fPIC               # position-independent code (required for .so)
-fPIE               # position-independent executable (security)
-fvisibility=hidden # default symbol visibility: hidden
-fvisibility-inlines-hidden  # hide inline function symbols
-fno-exceptions     # disable exception support (embedded systems)
-fno-rtti           # disable RTTI (reduces binary size)
```

### Diagnostic Flags

```bash
-fdiagnostics-color=always   # coloured error output
-ftemplate-backtrace-limit=0 # show full template instantiation stack
-fmacro-backtrace-limit=0    # full macro expansion trace
-ftime-report                # show where compilation time is spent
-fopt-info-vec               # report vectorisation decisions
```

---

## Recommended Flag Sets

### Debug Build

```cmake
target_compile_options(mylib PRIVATE
    -std=c++20 -g -O0
    -Wall -Wextra -Wpedantic -Wshadow -Wnon-virtual-dtor
    -fsanitize=address,undefined
    -fno-sanitize-recover=all
    -fno-omit-frame-pointer
)
target_link_options(mylib PRIVATE -fsanitize=address,undefined)
```

### Release Build

```cmake
target_compile_options(mylib PRIVATE
    -std=c++20 -O2 -DNDEBUG
    -Wall -Wextra
    -fvisibility=hidden
    -fno-omit-frame-pointer
    -flto=thin
)
target_link_options(mylib PRIVATE -flto=thin)
```

### Embedded / Size-Optimised

```cmake
target_compile_options(mylib PRIVATE
    -std=c++20 -Os
    -fno-exceptions -fno-rtti
    -ffunction-sections -fdata-sections
    -fvisibility=hidden
)
target_link_options(mylib PRIVATE -Wl,--gc-sections)
```

---

## MSVC Flags

```
/std:c++20          # C++20
/std:c++latest      # latest (C++23 features)
/W4                 # warning level 4 (equivalent to -Wall -Wextra)
/WX                 # warnings as errors
/O2                 # optimise for speed
/Od                 # no optimisation
/Zi                 # debug info
/GL                 # LTO (whole-program optimisation)
/GR-                # disable RTTI
/EHs-               # disable C++ exceptions (EHs-c- for no exceptions at all)
/fsanitize:address  # ASan (VS 2019 16.9+)
/permissive-        # strict standard conformance
/Zc:__cplusplus     # correct __cplusplus macro value
```

---

## Clang-Specific Flags

```bash
-stdlib=libc++              # use LLVM's libc++ instead of libstdc++
-fmodules                   # enable Clang modules
-fcolor-diagnostics         # coloured errors
-Weverything                # ALL warnings (overwhelming — use selectively)
-Wno-c++98-compat           # suppress C++98 compat warnings from -Weverything
-fsanitize=memory           # MSan (Clang only)
-fcoverage-mapping          # source-based coverage (for llvm-cov)
-fprofile-instr-generate    # PGO instrumentation
```

---

## CMake Generator Expressions for Flags

```cmake
target_compile_options(mylib PRIVATE
    # Compiler-specific:
    $<$<CXX_COMPILER_ID:GNU>:  -Wno-deprecated-declarations>
    $<$<CXX_COMPILER_ID:Clang>: -Wno-ignored-attributes>
    $<$<CXX_COMPILER_ID:MSVC>:  /wd4996>

    # Config-specific:
    $<$<CONFIG:Debug>:   -fsanitize=address,undefined>
    $<$<CONFIG:Release>: -O3 -march=native>
)
```
