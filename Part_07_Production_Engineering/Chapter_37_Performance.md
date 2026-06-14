# Chapter 37 — Performance Engineering

## Learning Objectives
- Apply systematic performance engineering methodology
- Understand CPU pipeline, branch prediction, and vectorisation
- Write code that the compiler can optimise
- Use compiler hints and intrinsics

---

## Background

Performance engineering is not about micro-optimising random code. It is a systematic process: measure, identify bottleneck, understand root cause, apply targeted fix, measure again. The bottleneck almost always lies in 5–10% of the code.

---

## Understanding Modern CPU Performance

```
Modern CPU execution pipeline:
  Fetch → Decode → Dispatch → Execute (OoO) → Retire

Key performance constraints:
  1. Memory latency: L1=4c, L2=12c, L3=40c, RAM=200c
  2. Branch misprediction: ~15 cycle penalty
  3. Instruction throughput: limited execution ports
  4. Vectorisation: SIMD executes 4/8/16 ops simultaneously
  5. Dependency chains: long chains serialise execution

Latency reference (approximate, Intel Skylake):
  Register: 0 cycles
  L1 cache: 4 cycles
  L2 cache: 12 cycles
  L3 cache: 40 cycles
  DRAM:     200 cycles
  SSD:      100,000 cycles
  Network:  500,000+ cycles
```

---

## Writing Compiler-Friendly Code

```cpp
// 1. Prefer sequential memory access (cache-friendly):
// BAD: random access pattern
for (int i = 0; i < n; ++i) {
    result += data[indices[i]];   // random dereference → cache miss every time
}

// GOOD: sequential access
for (int i = 0; i < n; ++i) {
    result += data[i];            // sequential → hardware prefetcher works
}

// 2. Avoid branches in hot loops:
// BAD: branch in inner loop
for (int i = 0; i < n; ++i) {
    if (data[i] > 0) result += data[i];   // branch → misprediction risk
}

// GOOD: branchless equivalent
for (int i = 0; i < n; ++i) {
    result += data[i] * (data[i] > 0);    // branchless multiply
}

// EVEN BETTER: use std::max or predicated operations
for (int i = 0; i < n; ++i) {
    result += std::max(data[i], 0);       // compiler generates CMOV or predication
}

// 3. Help the compiler vectorise:
// BAD: aliasing prevents vectorisation
void scale(float* dst, const float* src, float factor, int n) {
    for (int i = 0; i < n; ++i)
        dst[i] = src[i] * factor;
    // Compiler must assume dst and src may alias → can't vectorise
}

// GOOD: restrict hints (or separate arrays)
void scale(float* __restrict__ dst, const float* __restrict__ src,
           float factor, int n) {
    for (int i = 0; i < n; ++i)
        dst[i] = src[i] * factor;  // compiler can now vectorise
}
```

---

## Compiler Optimisation Hints

```cpp
// likely/unlikely: branch prediction hints
#include <cassert>

void process(int x) {
    if (x == 0) [[unlikely]] {
        handle_zero();
        return;
    }
    // Common path — compiler places it first in the binary
    normal_process(x);
}

// assume: tell compiler an expression is always true (UB if false!)
void sorted_search(const int* arr, int n, int target) {
    [[assume(n > 0)]];              // C++23
    // or: __builtin_assume(n > 0); // GCC/Clang
    // compiler can skip null checks for n
}

// restrict: no aliasing
void add(float* __restrict__ a, const float* __restrict__ b, int n);

// Compiler-specific: force/prevent inlining
__attribute__((always_inline)) inline void hot_path();
__attribute__((noinline)) void cold_path();  // keep out of instruction cache
```

---

## Avoiding Common Performance Pitfalls

```cpp
// 1. Unnecessary virtual dispatch in hot loop
class Processor {
    virtual void process(int x) = 0;  // virtual: one indirect call per element
};

// Fix: use static polymorphism (CRTP/templates) for hot paths
template<typename Derived>
class ProcessorBase {
    void process(int x) {
        static_cast<Derived*>(this)->process_impl(x);  // devirtualised
    }
};

// 2. std::function overhead in hot path
std::function<int(int)> fn = [](int x) { return x * 2; };
// std::function: virtual dispatch + possible heap allocation

// Fix: template parameter
template<typename F>
void apply_all(const std::vector<int>& v, F fn) {
    for (int x : v) result += fn(x);  // inlined by compiler
}

// 3. Allocations in hot path
void process_message(const Message& msg) {
    std::string temp = msg.header + ": " + msg.body;  // allocation!
    log(temp);
}
// Fix: use string_view, PMR allocator, or static buffer

// 4. Unnecessary copies
void process(std::vector<int> data) { /* ... */ }  // copies entire vector
void process(const std::vector<int>& data) { /* ... */ }  // reference, no copy
void process(std::span<const int> data) { /* ... */ }  // non-owning view
```

---

## SIMD Intrinsics (Advanced)

```cpp
#include <immintrin.h>  // Intel AVX/SSE

// Manual SIMD sum of float array (8 floats at a time with AVX):
float simd_sum(const float* data, int n) {
    __m256 sum_vec = _mm256_setzero_ps();
    int i = 0;
    for (; i + 8 <= n; i += 8) {
        __m256 v = _mm256_loadu_ps(data + i);
        sum_vec = _mm256_add_ps(sum_vec, v);
    }
    // Horizontal sum of 8 lanes:
    float tmp[8];
    _mm256_storeu_ps(tmp, sum_vec);
    float result = tmp[0]+tmp[1]+tmp[2]+tmp[3]+tmp[4]+tmp[5]+tmp[6]+tmp[7];
    // Handle remainder:
    for (; i < n; ++i) result += data[i];
    return result;
}
// Note: the compiler auto-vectorises most loops — check with -fopt-info-vec
// Manual SIMD only when profiler confirms the compiler fails to vectorise
```

---

## Summary
- Profile first — always find the bottleneck before optimising
- Cache efficiency: sequential access > random access
- Branchless code: avoids misprediction penalties
- Restrict pointers: enables auto-vectorisation
- `[[likely]]`/`[[unlikely]]`: guide branch prediction
- Avoid virtual dispatch, `std::function`, allocations in hot paths
- SIMD: use auto-vectorisation first; manual intrinsics only when necessary

---

# Chapter 38 — Cache Locality

## Learning Objectives
- Understand cache hierarchy and cache-miss penalties
- Apply structure layout optimisation
- Avoid false sharing in concurrent code
- Use AoS vs SoA for SIMD and cache efficiency

---

## Cache Hierarchy

```
Registers:    ~0 cycles    ~32 bytes
L1 cache:     4 cycles     32–64 KB   (per core)
L2 cache:     12 cycles    256 KB–1 MB (per core)
L3 cache:     40 cycles    4–64 MB    (shared)
DRAM:         200 cycles   8–512 GB
```

Every cache miss to DRAM costs ~200 cycles. With 10 million misses per second: 2 billion cycles wasted — 1+ seconds on a 2 GHz CPU.

---

## Structure Layout Optimisation

```cpp
// BAD: hot fields interspersed with cold fields
struct BadEntity {
    uint64_t id;          // 8 bytes — hot (used in tight loop)
    char     name[256];   // 256 bytes — cold (only for display)
    double   x, y, z;     // 24 bytes — hot
    char     description[512]; // 512 bytes — cold
    float    velocity;    // 4 bytes — hot
    // Total: 804 bytes — one entity = 13 cache lines!
    // Accessing x,y,z requires loading description into cache
};

// GOOD: group hot fields together (cold/hot split)
struct HotFields {
    uint64_t id;
    double   x, y, z;
    float    velocity;
    // Total: 36 bytes — fits in one cache line
};

struct ColdFields {
    char     name[256];
    char     description[512];
};

struct Entity {
    HotFields  hot;    // cache line for computation
    ColdFields cold;   // separate cache lines for display/IO
};
```

---

## Array of Structures vs Structure of Arrays

```cpp
// Array of Structures (AoS) — intuitive:
struct Particle { float x, y, z, vx, vy, vz; };
std::vector<Particle> particles(1000000);

// Update velocity (uses vx,vy,vz) — loads x,y,z too:
for (auto& p : particles) {
    p.vx += force_x;  // accessing p loads 24 bytes; only 4 used
    p.vy += force_y;
    p.vz += force_z;
}

// Structure of Arrays (SoA) — cache-optimal for SIMD:
struct Particles {
    std::vector<float> x, y, z;
    std::vector<float> vx, vy, vz;
};

Particles particles;
particles.vx.resize(1000000);
// ...

// Update velocity — sequential access, fully vectorisable:
for (int i = 0; i < n; ++i) {
    particles.vx[i] += force_x;  // pure sequential float array
    particles.vy[i] += force_y;  // compiler auto-vectorises
    particles.vz[i] += force_z;
}
```

---

## False Sharing

False sharing occurs when two threads write to different variables that share the same cache line (64 bytes).

```cpp
#include <atomic>
#include <thread>
#include <chrono>

// BAD: false sharing — both counters in the same cache line
struct Counters {
    std::atomic<int> a;  // thread 1 writes
    std::atomic<int> b;  // thread 2 writes
    // a and b are adjacent (8 bytes total, < 64-byte cache line)
    // BOTH invalidate each other's cache line on write — 5–10× slower
};

// GOOD: pad to separate cache lines
struct alignas(64) PaddedCounter {
    std::atomic<int> value;
    // 60 bytes padding implicit from alignas(64)
};

// Or explicit padding:
struct Counters {
    std::atomic<int> a;
    char             pad[60];  // push b to next cache line
    std::atomic<int> b;
};

// C++17: [[no_unique_address]] won't help here — use alignas
struct Counters {
    alignas(64) std::atomic<int> a;
    alignas(64) std::atomic<int> b;
};

// Thread-local accumulators (best solution for counters):
thread_local int local_counter = 0;
void increment() { ++local_counter; }
// Merge at end: sum all thread_local counters
```

---

## Prefetching

```cpp
// Software prefetch: hint CPU to load data before it's needed
// Use when hardware prefetcher fails (e.g., indirect/random access)

for (int i = 0; i < n; ++i) {
    // Prefetch data needed 8 iterations ahead:
    if (i + 8 < n) {
        __builtin_prefetch(&data[indices[i + 8]], 0, 1);
        //                               ^locality: 0=no temporal, 1=L3, 3=L1
    }
    result += data[indices[i]];
}
```

---

## Summary
- L1 cache: 4 cycles; DRAM: 200 cycles — cache misses are catastrophically expensive
- Group hot fields; separate cold fields into a different struct
- SoA > AoS for SIMD-heavy, field-uniform workloads
- False sharing: threads writing to adjacent fields cause cache-line ping-pong
- Pad concurrent data structures to 64 bytes to avoid false sharing
- Thread-local accumulators then merge > shared atomic counter

---

# Chapter 39 — ABI

## Learning Objectives
- Understand what ABI means and why it matters for shared libraries
- Identify ABI-breaking changes
- Use ABI stability techniques: PIMPL, opaque types, versioning
- Understand symbol visibility and name mangling

---

## What is ABI?

ABI (Application Binary Interface) defines the binary contract between compiled code:

- **Name mangling**: how C++ names become linker symbols
- **Calling conventions**: how arguments/return values are passed in registers/stack
- **Object layout**: offsets of member variables within structs/classes
- **vtable layout**: layout of virtual function dispatch tables
- **Exception handling tables**: format of unwinding information

**Breaking ABI** means a compiled library is no longer binary-compatible with code compiled against an older version. Callers may crash, corrupt memory, or call wrong functions.

---

## ABI-Breaking Changes

```cpp
// Changes that BREAK ABI (recompile all users required):

class Widget {  // v1
    int x_;     // offset 0
    int y_;     // offset 4
};

class Widget {  // v2 — ABI BREAK
    int x_;     // offset 0
    int z_;     // NEW FIELD — shifts layout? No, same offset
    int y_;     // offset 8 — WAS offset 4 — existing code reads wrong bytes
};

// ABI-breaking changes:
// 1. Add/remove/reorder data members
// 2. Change size of any data member (e.g., int32_t → int64_t)
// 3. Add virtual functions to a class (changes vtable)
// 4. Change base classes
// 5. Change calling convention
// 6. Change exception specification (noexcept vs throws)

// ABI-SAFE changes:
// 1. Add non-virtual member functions
// 2. Add new classes (don't affect existing ones)
// 3. Add static members
// 4. Add typedefs/type aliases
// 5. Add template specialisations
```

---

## PIMPL — Pointer to Implementation

PIMPL (Private Implementation) pattern provides ABI stability and compilation firewall:

```cpp
// widget.h — stable ABI: size is always sizeof(unique_ptr) = 8 bytes
class Widget {
public:
    explicit Widget(int id);
    ~Widget();                       // must be defined where Impl is complete
    Widget(Widget&&) noexcept;
    Widget& operator=(Widget&&) noexcept;

    void set_name(std::string name);
    std::string get_name() const;
    void process();

private:
    struct Impl;                     // forward declaration
    std::unique_ptr<Impl> pImpl_;    // opaque pointer — stable size forever
};

// widget.cpp — implementation details hidden from ABI consumers
struct Widget::Impl {
    int         id;
    std::string name;
    std::vector<int> internal_data;  // can change without breaking ABI
    // ... add/remove fields freely without recompiling callers
};

Widget::Widget(int id) : pImpl_{std::make_unique<Impl>()} {
    pImpl_->id = id;
}
Widget::~Widget() = default;  // must be in .cpp where Impl is complete
Widget::Widget(Widget&&) noexcept = default;
Widget& Widget::operator=(Widget&&) noexcept = default;

void Widget::set_name(std::string name) { pImpl_->name = std::move(name); }
std::string Widget::get_name() const    { return pImpl_->name; }
void Widget::process() {
    // ... can use all Impl internals
}
```

---

## Symbol Visibility

Control which symbols are exported from a shared library:

```cpp
// gcc/clang visibility attributes:
#if defined(__GNUC__) || defined(__clang__)
#  define PUBLIC  __attribute__((visibility("default")))
#  define PRIVATE __attribute__((visibility("hidden")))
#elif defined(_MSC_VER)
#  define PUBLIC  __declspec(dllexport)   // or dllimport for callers
#  define PRIVATE
#endif

// Export only the public API:
PUBLIC  void do_public_work();
PRIVATE void helper_function();  // not visible in .so/.dll symbol table

// CMake: set default visibility to hidden
target_compile_options(mylib PRIVATE -fvisibility=hidden -fvisibility-inlines-hidden)
# Mark only PUBLIC symbols explicitly
```

---

## Name Mangling and extern "C"

```cpp
// C++ mangles names to encode overloads, namespaces, template params:
// void foo(int) → _Z3fooi
// void foo(double) → _Z3food
// std::vector<int>::push_back → ... (very long)

// C linkage — no mangling — for plugin APIs and C interop:
extern "C" {
    void* create_plugin();
    void  destroy_plugin(void* p);
    int   run_plugin(void* p, int x);
}

// C++ class exported via C interface (stable, ABI-safe):
class MyPlugin {
    // ... C++ internals
};

extern "C" {
    void* create_plugin()      { return new MyPlugin{}; }
    void  destroy_plugin(void* p) { delete static_cast<MyPlugin*>(p); }
    int   run_plugin(void* p, int x) {
        return static_cast<MyPlugin*>(p)->run(x);
    }
}
```

---

## Summary
- ABI = binary contract: symbol names, calling convention, object layout, vtable layout
- Breaking ABI: add/remove/reorder members, change virtual functions, change base class
- PIMPL: stable ABI at cost of one heap allocation + indirection per method call
- Hidden visibility: reduce symbol table size, prevent accidental ABI exposure
- `extern "C"`: stable API for plugin systems and cross-language interop

---

# Chapter 40 — Linking

## Learning Objectives
- Understand static vs dynamic linking trade-offs
- Use link-time optimisation (LTO)
- Diagnose and fix linker errors
- Control symbol visibility and version scripts

---

## Static vs Dynamic Libraries

```
Static library (.a / .lib):
  - Archive of .o files
  - Linked directly into executable at link time
  - Binary is self-contained: no runtime dependency
  - Larger binary
  - No runtime symbol conflicts
  - Requires relinking for library updates

Dynamic library (.so / .dll / .dylib):
  - Linked at runtime by the dynamic linker
  - Multiple executables share one copy in memory
  - Smaller per-binary footprint
  - Library can be updated independently
  - Symbol conflicts possible (ODR violations across .so boundaries)
```

```cmake
# Static library:
add_library(mylib STATIC src/lib.cpp)

# Dynamic library:
add_library(mylib SHARED src/lib.cpp)
set_target_properties(mylib PROPERTIES VERSION 1.2.3 SOVERSION 1)

# Interface-only (header-only):
add_library(mylib INTERFACE)
target_include_directories(mylib INTERFACE include/)
```

---

## Link-Time Optimisation (LTO)

LTO allows the compiler to optimise across translation unit boundaries — inlining functions from different .cpp files:

```cmake
# CMake:
set(CMAKE_INTERPROCEDURAL_OPTIMIZATION TRUE)  # enables LTO for all targets
# or per-target:
set_property(TARGET mylib PROPERTY INTERPROCEDURAL_OPTIMIZATION TRUE)
```

```bash
# Manual:
g++ -O2 -flto -fuse-linker-plugin -o program a.o b.o c.o

# Thin LTO (faster, parallel — Clang):
clang++ -O2 -flto=thin -o program a.o b.o c.o
```

LTO typical improvements: 5–20% for inlineable cross-TU functions. Increases link time significantly.

---

## Common Linker Errors

```
# Undefined reference: definition missing from any TU
undefined reference to `Widget::process()`
# Fix: add the .cpp file to the build, or link the library

# Multiple definition: ODR violation (two TUs define the same symbol)
multiple definition of `global_counter`
# Fix: use `extern int global_counter;` in header, define once in .cpp
# Or: use `inline` (C++17 inline variables)

# Symbol version mismatch: compiled against different library version
/usr/lib/libfoo.so: undefined symbol foo@GLIBC_2.38
# Fix: recompile against the installed version

# Circular dependency:
libA depends on libB, libB depends on libA
# Fix: use --start-group / --end-group:
target_link_libraries(myapp PRIVATE -Wl,--start-group libA libB -Wl,--end-group)
# Or: restructure to eliminate circular dep
```

---

## Version Scripts (Linux)

Control which symbols are exported from .so, with versioning:

```
# mylib.map
MYLIB_1.0 {
  global:
    create_widget;
    destroy_widget;
    widget_process;
  local: *;   # everything else hidden
};

MYLIB_1.1 {
  global:
    widget_configure;   # new symbol in 1.1
} MYLIB_1.0;            # inherits all 1.0 symbols
```

```cmake
target_link_options(mylib PRIVATE -Wl,--version-script=${CMAKE_CURRENT_SOURCE_DIR}/mylib.map)
```

---

## Summary
- Static: self-contained, no runtime dep; dynamic: shared, updatable
- LTO: cross-TU inlining — enable for release builds
- Common linker errors: undefined reference (missing .cpp/lib), multiple definition (ODR)
- Version scripts: control exported symbols + support backward-compatible ABI versioning
