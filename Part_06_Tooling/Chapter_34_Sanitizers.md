# Chapter 34 — Sanitizers

## Learning Objectives
- Use AddressSanitizer (ASan) to detect memory errors
- Use UndefinedBehaviorSanitizer (UBSan) to detect UB
- Use ThreadSanitizer (TSan) to detect data races
- Use MemorySanitizer (MSan) for uninitialised reads
- Integrate sanitizers into CI pipelines

---

## Background

Sanitizers are compiler instrumentation tools that insert runtime checks into your binary. They detect classes of bugs that are otherwise invisible — silent data corruption, use-after-free, data races — at a 2–5× slowdown. They are **not optional** in serious C++ development. Run them in CI. Find bugs before users do.

---

## AddressSanitizer (ASan)

Detects: use-after-free, heap/stack/global buffer overflow, use-after-return, use-after-scope, double-free, invalid free.

```bash
# Compile flags:
clang++ -std=c++20 -g -fsanitize=address -fno-omit-frame-pointer program.cpp -o program
# or GCC:
g++ -std=c++20 -g -fsanitize=address -fno-omit-frame-pointer program.cpp -o program

# Run normally — ASan checks happen at runtime:
./program
```

```cpp
// Example bugs ASan catches:

// 1. Heap buffer overflow:
int* arr = new int[5];
arr[5] = 42;  // OOB write — ASan reports immediately
delete[] arr;

// 2. Use after free:
int* p = new int{42};
delete p;
*p = 99;   // ASan: heap-use-after-free

// 3. Stack buffer overflow:
char buf[16];
memcpy(buf, source, 32);  // ASan: stack-buffer-overflow

// 4. Use after scope:
int* dangling = nullptr;
{
    int local = 5;
    dangling = &local;
}
*dangling = 10;  // ASan: stack-use-after-scope
```

### ASan output example

```
==12345==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x602000000054
READ of size 4 at 0x602000000054 thread T0
    #0 0x401234 in main /path/to/program.cpp:15:12
    #1 0x7f... in __libc_start_main
SUMMARY: AddressSanitizer: heap-buffer-overflow /path/to/program.cpp:15:12
```

---

## UndefinedBehaviorSanitizer (UBSan)

Detects: signed integer overflow, null pointer dereference, type misalignment, invalid enum values, shift OOB, divide by zero, VLA bounds.

```bash
g++ -std=c++20 -g -fsanitize=undefined program.cpp -o program
# For more detailed diagnostics:
g++ -std=c++20 -g -fsanitize=undefined -fno-sanitize-recover=all program.cpp -o program
```

```cpp
// Bugs UBSan catches:

// 1. Signed integer overflow:
int x = INT_MAX;
int y = x + 1;   // UBSan: signed integer overflow

// 2. Null pointer dereference:
int* p = nullptr;
*p = 5;          // UBSan: null pointer dereference (also ASan)

// 3. Shift out of range:
uint32_t v = 1u << 32;  // UBSan: shift exponent >= width

// 4. Invalid enum:
enum class Color { Red=0, Green=1, Blue=2 };
Color c = static_cast<Color>(99);  // UBSan: load of value not in enum

// 5. Misaligned access:
char buf[8];
int* ip = reinterpret_cast<int*>(buf + 1);  // misaligned
*ip = 42;  // UBSan: misaligned-pointer-use
```

---

## ThreadSanitizer (TSan)

Detects: data races (two threads, one write, no synchronisation).

```bash
clang++ -std=c++20 -g -fsanitize=thread program.cpp -o program
# Note: cannot combine with ASan or MSan
```

```cpp
// Bug TSan catches:
int shared = 0;

std::thread t1{[&]{ shared++; }};
std::thread t2{[&]{ shared++; }};
t1.join(); t2.join();
// TSan: data race on shared
// Fix: std::atomic<int> or mutex-protected access
```

### TSan output example

```
WARNING: ThreadSanitizer: data race (pid=12345)
  Write of size 4 at 0x... by thread T2:
    #0 operator++ /path/to/program.cpp:8
  Previous write of size 4 at 0x... by thread T1:
    #0 operator++ /path/to/program.cpp:8
SUMMARY: ThreadSanitizer: data race /path/to/program.cpp:8
```

---

## MemorySanitizer (MSan)

Detects: use of uninitialised memory. Clang only.

```bash
clang++ -std=c++20 -g -fsanitize=memory -fno-omit-frame-pointer program.cpp -o program
```

```cpp
// Bug MSan catches:
int x;
if (x > 0) {   // MSan: use of uninitialized value
    do_work();
}

// Array with some uninitialised elements:
int arr[10];
arr[0] = 1;
int sum = arr[0] + arr[5];  // MSan: arr[5] uninitialized
```

---

## Combining Sanitizers

```bash
# ASan + UBSan: recommended for most projects
g++ -std=c++20 -g \
    -fsanitize=address,undefined \
    -fno-sanitize-recover=all \
    -fno-omit-frame-pointer \
    program.cpp -o program

# TSan alone (cannot combine with ASan):
g++ -std=c++20 -g -fsanitize=thread program.cpp -o program

# MSan (Clang only, cannot combine with ASan):
clang++ -std=c++20 -g -fsanitize=memory program.cpp -o program
```

---

## CMake Integration

```cmake
option(ENABLE_SANITIZERS "Enable ASan + UBSan" OFF)

if(ENABLE_SANITIZERS)
    message(STATUS "Sanitizers: ASan + UBSan enabled")
    target_compile_options(mylib PRIVATE
        -fsanitize=address,undefined
        -fno-sanitize-recover=all
        -fno-omit-frame-pointer
        -g
    )
    target_link_options(mylib PRIVATE
        -fsanitize=address,undefined
    )
endif()

# Configure: cmake -B build -DENABLE_SANITIZERS=ON -DCMAKE_BUILD_TYPE=Debug
```

---

## CI Pipeline Integration

```yaml
# GitHub Actions example:
jobs:
  sanitize:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - name: Build with sanitizers
        run: |
          cmake -B build_san \
            -DCMAKE_BUILD_TYPE=Debug \
            -DENABLE_SANITIZERS=ON \
            -DCMAKE_CXX_COMPILER=clang++
          cmake --build build_san --parallel
      - name: Run tests under sanitizers
        run: |
          cd build_san
          ASAN_OPTIONS=halt_on_error=1:detect_leaks=1 \
          UBSAN_OPTIONS=halt_on_error=1:print_stacktrace=1 \
          ctest -V --output-on-failure
```

---

## Sanitizer Options

```bash
# ASan options (via environment variable):
ASAN_OPTIONS=detect_leaks=1:halt_on_error=1:abort_on_error=1 ./program

# UBSan options:
UBSAN_OPTIONS=print_stacktrace=1:halt_on_error=1:suppressions=ubsan.supp ./program

# TSan options:
TSAN_OPTIONS=halt_on_error=1:second_deadlock_stack=1 ./program

# Leak sanitizer (part of ASan on Linux):
LSAN_OPTIONS=suppressions=lsan.supp ./program
```

### Suppression files

```
# ubsan.supp — suppress known false positives
alignment:src/legacy_code.cpp
```

---

## Valgrind (Alternative Memory Checker)

Valgrind Memcheck is slower (~10–20×) than ASan but doesn't require recompilation:

```bash
valgrind --leak-check=full --error-exitcode=1 ./program
valgrind --tool=helgrind ./program   # data race detection (like TSan)
valgrind --tool=cachegrind ./program # cache profiling
```

---

## Common Mistakes

### Mistake 1: Only running sanitizers locally, not in CI

Sanitizers find bugs that only appear under specific memory layouts or thread schedules. CI must run them on every PR.

### Mistake 2: Ignoring sanitizer warnings as "known"

Every sanitizer report is a bug or UB. Suppress intentionally with `__attribute__((no_sanitize("address")))` only after understanding why it's a false positive.

### Mistake 3: Shipping sanitizer-enabled binaries

Sanitizer instrumentation adds 2–5× overhead and is for development only. Never ship sanitizer-enabled production binaries.

---

## Performance Notes

| Sanitizer | Slowdown | Memory Overhead |
|---|---|---|
| ASan | 2× | 3× |
| UBSan | 1.2× | minimal |
| TSan | 5–15× | 5–10× |
| MSan | 3× | 2× |
| Valgrind | 10–20× | 2× |

---

## Interview Questions

**Q: What does AddressSanitizer detect that Valgrind doesn't?**
A: ASan can detect use-after-return (stack variable returned by address used later) and use-after-scope, which Valgrind typically misses. ASan is also 5–10× faster than Valgrind.

**Q: Can you combine ASan and TSan?**
A: No. ASan and TSan use different shadow memory schemes that conflict. Run them in separate CI jobs.

**Q: What is the difference between UBSan and a hard compile error?**
A: UBSan detects undefined behaviour at runtime — values that are only known at runtime (like overflow of a variable read from input). Compile-time checks catch only statically-knowable issues.

---

## Summary
- ASan: memory safety — use-after-free, buffer overflow, double-free
- UBSan: undefined behaviour — overflow, null deref, misalignment, invalid enum
- TSan: concurrency bugs — data races
- MSan: uninitialised reads (Clang only)
- Run ASan+UBSan in CI on every PR — non-negotiable
- TSan in separate CI job (cannot combine with ASan)
- `halt_on_error=1`: stop on first error for clean CI failure
