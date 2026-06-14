# Chapter 36 — Profiling

## Learning Objectives
- Profile CPU and memory usage with perf, gprof, Valgrind
- Use Google Benchmark for microbenchmarks
- Interpret flame graphs
- Apply Tracy and Intel VTune for production profiling

---

## Background

Profile before optimising. Amdahl's Law: if 10% of your code runs 90% of the time, optimising the other 90% gives at most 10% speedup. Find the hotspot first.

```
Profiling workflow:
  1. Measure overall performance (wall time, throughput)
  2. Profile to find hotspot (perf, gprof, VTune)
  3. Understand why (cache misses, branch misprediction, memory allocation)
  4. Optimise hotspot
  5. Measure again — verify improvement, check for regressions
```

---

## perf (Linux)

```bash
# Compile with debug info but keep optimisations:
g++ -std=c++20 -O2 -g -fno-omit-frame-pointer program.cpp -o program

# Basic CPU profiling:
perf record -g ./program          # record with call graph
perf report                       # interactive TUI report
perf report --stdio               # text report

# Quick stats:
perf stat ./program               # counts: cycles, instructions, cache misses
perf stat -e cache-misses,cache-references,instructions,cycles ./program

# Example output:
# 1,234,567,890  cycles
#   987,654,321  instructions     #    0.80  insn per cycle
#    12,345,678  cache-misses     #    1.23% of all cache refs
#     1,234,567  branch-misses    #    0.45% of all branches

# Flamegraph (visual call graph):
perf record -F 99 -g ./program
perf script | stackcollapse-perf.pl | flamegraph.pl > flame.svg
# Open flame.svg in browser — widest boxes = hottest functions
```

---

## Google Benchmark

Google Benchmark is the standard for C++ microbenchmarks.

```cpp
#include <benchmark/benchmark.h>
#include <vector>
#include <algorithm>
#include <numeric>
#include <string>

// Basic benchmark:
static void BM_VectorSort(benchmark::State& state) {
    std::vector<int> v(state.range(0));
    std::iota(v.begin(), v.end(), 0);
    std::shuffle(v.begin(), v.end(), std::mt19937{42});

    for (auto _ : state) {
        std::vector<int> copy = v;                    // setup
        benchmark::DoNotOptimize(copy.data());        // prevent opt
        std::sort(copy.begin(), copy.end());
        benchmark::ClobberMemory();                   // flush CPU state
    }
    state.SetItemsProcessed(state.iterations() * state.range(0));
}
// Range: run for sizes 64, 512, 4096, 32768
BENCHMARK(BM_VectorSort)->Range(64, 32768)->Unit(benchmark::kMicrosecond);

// Comparing two implementations:
static void BM_LinearSearch(benchmark::State& state) {
    std::vector<int> v(10000);
    std::iota(v.begin(), v.end(), 0);
    for (auto _ : state) {
        auto it = std::find(v.begin(), v.end(), state.range(0));
        benchmark::DoNotOptimize(it);
    }
}
BENCHMARK(BM_LinearSearch)->Arg(5000)->Arg(9999);

static void BM_BinarySearch(benchmark::State& state) {
    std::vector<int> v(10000);
    std::iota(v.begin(), v.end(), 0);
    for (auto _ : state) {
        auto it = std::lower_bound(v.begin(), v.end(), state.range(0));
        benchmark::DoNotOptimize(it);
    }
}
BENCHMARK(BM_BinarySearch)->Arg(5000)->Arg(9999);

// String comparison benchmark:
static void BM_StringCopy(benchmark::State& state) {
    std::string src(state.range(0), 'x');
    for (auto _ : state) {
        std::string copy = src;     // measure copy cost
        benchmark::DoNotOptimize(copy.data());
    }
    state.SetBytesProcessed(state.iterations() * state.range(0));
}
BENCHMARK(BM_StringCopy)->Range(8, 1 << 20);  // 8 bytes to 1 MB

BENCHMARK_MAIN();
```

```cmake
# CMake integration:
find_package(benchmark REQUIRED)
add_executable(benchmarks bench/benchmarks.cpp)
target_link_libraries(benchmarks PRIVATE benchmark::benchmark mylib)
```

```bash
# Run:
./benchmarks --benchmark_filter="BM_Vector.*"
./benchmarks --benchmark_format=json > results.json

# Compare two runs:
./benchmarks --benchmark_out=before.json
# ... make change ...
./benchmarks --benchmark_out=after.json
compare.py benchmarks before.json after.json
```

---

## Valgrind Callgrind (Call Graph Profiler)

```bash
valgrind --tool=callgrind --callgrind-out-file=callgrind.out ./program
callgrind_annotate callgrind.out
kcachegrind callgrind.out    # GUI viewer
```

---

## Valgrind Massif (Heap Profiler)

```bash
valgrind --tool=massif ./program
ms_print massif.out.12345   # text report
massif-visualizer massif.out.12345  # GUI
```

---

## HeapTrack (Linux Heap Profiler)

```bash
heaptrack ./program
heaptrack_gui heaptrack.program.12345.gz
```

---

## Tracy Profiler (Instrumentation-Based)

Tracy is a real-time, low-overhead frame profiler suitable for games and servers.

```cpp
#include <Tracy.hpp>

void render_frame() {
    ZoneScoped;  // profiles this scope

    {
        ZoneScopedN("Physics");
        physics_update();
    }
    {
        ZoneScopedN("Rendering");
        render_scene();
    }
}

void process_request(const Request& req) {
    ZoneScoped;
    ZoneText(req.url.c_str(), req.url.size());
    // ...
}

// Memory tracking:
void* ptr = operator new(size);
TracyAlloc(ptr, size);
operator delete(ptr);
TracyFree(ptr);
```

---

## Interpreting Flame Graphs

```
       ┌────────────────────────────────────────────┐
       │              main                          │  ← wide = hot
       ├───────────────────┬────────────────────────┤
       │  process_batch    │       io_loop           │
       ├────┬──────────────┤                        │
       │str │ json_parse   │                        │
       │cpy │              │                        │
       └────┴──────────────┴────────────────────────┘
         ^        ^
     narrow     wide = hotspot: json_parse is expensive
```

Reading flame graphs:
- **Width** = proportion of time spent (including callees)
- **Height** = call stack depth
- **Wide flat tops** = where time is actually spent
- Look for wide frames with **no children** — those are the actual CPU consumers

---

## Common Performance Investigation Checklist

```
1. Check perf stat: instructions/cycle < 1? → memory bound
2. Check cache-misses > 5%? → improve data locality (Chapter 38)
3. Check branch-misses > 5%? → reduce branching in hot loop
4. Check allocations in hot path? → use pool/PMR allocator
5. Check virtual calls in hot loop? → devirtualise with final/templates
6. Check std::function in hot path? → replace with template
7. Check unnecessary copies? → std::move, string_view, span
8. Check single-threaded bottleneck? → parallelise with std::execution::par
```

---

## Interview Questions

**Q: What is a flame graph and how do you read it?**
A: A flame graph visualises call stacks sampled at regular intervals. The x-axis represents time (sorted alphabetically, not chronologically). Width represents the proportion of samples where the function appears. Wide flat frames at the top of a call stack are hotspots.

**Q: What does `benchmark::DoNotOptimize` do?**
A: It forces the compiler to treat the argument as having been used, preventing the optimiser from eliminating the benchmark computation as dead code. `ClobberMemory()` additionally forces all pending memory writes to complete.

**Q: What is the difference between `perf stat` and `perf record`?**
A: `perf stat` gives aggregate counts (total cycles, instructions, cache misses) for the whole program. `perf record` samples the call stack at regular intervals, attributing time to specific functions, allowing you to find hotspots.

---

## Summary
- Profile before optimising — find the actual hotspot
- `perf stat`: aggregate hardware counters — quick overview
- `perf record` + flame graph: identify which functions are hot
- Google Benchmark: microbenchmarks with controlled measurement + statistics
- Callgrind: instruction-level profiling, no sampling jitter
- Massif/HeapTrack: heap allocation profiling — find memory hogs
- Tracy: low-overhead instrumented profiling for game/server workloads
- Interpreting results: wide tops in flame graph = real CPU consumers
