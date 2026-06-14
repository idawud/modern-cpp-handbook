# Chapter 16 — Ranges (C++20)

## Learning Objectives

- Understand the ranges library design: ranges, views, and algorithms
- Compose lazy view pipelines
- Write custom views and range adaptors
- Understand the performance model of views

---

## Table of Contents

1. [Background](#background)
2. [Range Concepts](#range-concepts)
3. [Views and View Adaptors](#views)
4. [View Pipeline Composition](#pipeline)
5. [Owning Ranges](#owning-ranges)
6. [Writing Custom Views (C++23)](#custom-views)
7. [Practical Examples](#practical-examples)
8. [Common Mistakes](#common-mistakes)
9. [Performance Notes](#performance-notes)
10. [Interview Questions](#interview-questions)
11. [Summary](#summary)
12. [Further Reading](#further-reading)

---

## Background

The Ranges library (C++20) provides:
1. **Range concepts**: formalize what a range is
2. **Range algorithms**: like `<algorithm>` but take ranges directly
3. **Views**: lazy, composable transformations over ranges
4. **Range factories**: `iota`, `single`, `empty`, `repeat`

The core insight: views are **lazy** — no computation happens until you iterate. This allows composing complex pipelines with zero intermediate allocations.

---

## Range Concepts

```cpp
#include <ranges>
#include <concepts>

// A range is anything with begin() and end()
template<typename R>
concept range = requires(R& r) {
    std::ranges::begin(r);
    std::ranges::end(r);
};

// Subconcepts:
// sized_range    — has size() in O(1)
// common_range   — begin() and end() are the same type
// input_range    — single-pass
// forward_range  — multi-pass
// bidirectional_range — supports --
// random_access_range — supports +, -, []
// contiguous_range    — elements in contiguous memory

// Check:
static_assert(std::ranges::random_access_range<std::vector<int>>);
static_assert(std::ranges::bidirectional_range<std::list<int>>);
static_assert(!std::ranges::bidirectional_range<std::forward_list<int>>);
```

---

## Views and View Adaptors

Views are lightweight objects that represent transformations. They have O(1) construction and hold no data — they reference the underlying range.

```cpp
#include <ranges>
#include <vector>
#include <string>
#include <iostream>

namespace rv = std::ranges::views;  // convenience alias
// or: namespace rv = std::views;

std::vector<int> v{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

// filter: keep elements matching predicate
auto evens = v | rv::filter([](int x){ return x % 2 == 0; });
// Lazy: no computation yet

// transform: map elements
auto doubled = v | rv::transform([](int x){ return x * 2; });

// take: first n elements
auto first5 = v | rv::take(5);

// drop: skip first n elements
auto skip3 = v | rv::drop(3);

// take_while / drop_while:
auto ascending = v | rv::take_while([](int x){ return x < 5; });

// reverse: iterate backwards
auto rev = v | rv::reverse;

// enumerate (C++23): pairs of (index, value)
// C++20 workaround: rv::transform on iota
auto indexed = rv::zip(rv::iota(0), v);  // C++23

// join: flatten nested ranges
std::vector<std::vector<int>> nested{{1,2},{3,4},{5,6}};
auto flat = nested | rv::join;

// split: split by delimiter
std::string csv = "one,two,three";
auto parts = csv | rv::split(',');

// iota: generate sequence
auto naturals = rv::iota(1, 11);  // 1..10
auto inf_nats  = rv::iota(0);     // 0, 1, 2, ... (infinite!)

// keys / values for map-like ranges
std::map<std::string,int> scores{{"Alice",90},{"Bob",85}};
auto names = scores | rv::keys;
auto vals  = scores | rv::values;
```

---

## View Pipeline Composition

```cpp
#include <ranges>
#include <vector>
#include <string>
#include <iostream>

struct Employee {
    std::string name;
    std::string dept;
    double      salary;
};

std::vector<Employee> employees{
    {"Alice", "Engineering", 95000.0},
    {"Bob",   "Marketing",   70000.0},
    {"Carol", "Engineering", 105000.0},
    {"Dave",  "Marketing",   65000.0},
    {"Eve",   "Engineering", 88000.0},
};

// Composable, lazy pipeline:
auto high_earner_names = employees
    | std::views::filter([](const Employee& e) {
        return e.dept == "Engineering" && e.salary > 90000.0;
      })
    | std::views::transform([](const Employee& e) {
        return e.name;
      })
    | std::views::take(5);

// Materialise results (evaluate the lazy pipeline):
std::vector<std::string> names;
std::ranges::copy(high_earner_names, std::back_inserter(names));
// names = {"Alice", "Carol"}

// Print directly (iteration triggers evaluation):
for (const auto& name : high_earner_names) {
    std::cout << name << "\n";
}

// to<std::vector> — C++23 range-to-container
// auto names_vec = high_earner_names | std::ranges::to<std::vector>();
```

---

## Range Algorithms

```cpp
#include <algorithm>
#include <ranges>
#include <vector>

std::vector<int> v{5, 3, 1, 4, 2};

// No begin/end needed — ranges algorithms take the range directly
std::ranges::sort(v);
std::ranges::reverse(v);

auto it = std::ranges::find(v, 3);
auto pos = std::ranges::find_if(v, [](int x){ return x > 3; });

bool sorted = std::ranges::is_sorted(v);

// Projections: sort by member/key without writing comparator
struct Point { int x, y; };
std::vector<Point> pts{{3,1},{1,5},{2,3}};
std::ranges::sort(pts, {}, &Point::x);          // sort by x
std::ranges::sort(pts, std::greater{}, &Point::y); // sort by y desc

// find_if with projection:
auto found = std::ranges::find_if(pts, [](int y){ return y > 3; }, &Point::y);

// Count with projection:
int count = std::ranges::count_if(pts, [](int x){ return x > 1; }, &Point::x);
```

---

## Range Factories

```cpp
#include <ranges>
#include <vector>

// iota: [start, end) sequence
auto nums = std::ranges::views::iota(0, 10);      // 0..9

// repeat (C++23):
// auto threes = std::views::repeat(3, 5);         // 3, 3, 3, 3, 3

// single: one-element range
auto one = std::views::single(42);

// empty: zero-element range
auto none = std::views::empty<int>;

// Generate infinite sequence and take N:
auto squares = std::views::iota(1)
             | std::views::transform([](int n){ return n * n; })
             | std::views::take(10);
// squares: 1, 4, 9, 16, 25, 36, 49, 64, 81, 100
```

---

## Practical Examples

### Data processing pipeline

```cpp
#include <ranges>
#include <vector>
#include <string>
#include <charconv>
#include <optional>
#include <numeric>

// Parse CSV fields, convert to int, filter valid, sum
std::string row = "10,bad,20,30,,50";

auto parse_int = [](std::string_view sv) -> std::optional<int> {
    int result{};
    auto [ptr, ec] = std::from_chars(sv.data(), sv.data() + sv.size(), result);
    if (ec != std::errc{}) return std::nullopt;
    return result;
};

// Split into fields, parse, filter valid, sum
// C++20 views::split gives subranges; convert to string_view:
auto fields = row | std::views::split(',');

std::vector<int> valid_nums;
for (auto field : fields) {
    std::string_view sv{field.begin(), field.end()};
    if (auto v = parse_int(sv)) valid_nums.push_back(*v);
}

int total = std::reduce(valid_nums.begin(), valid_nums.end());
// total = 110
```

### Lazy file processing

```cpp
#include <ranges>
#include <fstream>
#include <string>
#include <iostream>

// Process only lines matching a prefix — lazily
auto process_log(const std::string& path, std::string_view prefix) {
    // C++20: std::ranges::istream_view for line-by-line reading
    // (Using istream_iterator for compatibility)
    std::ifstream file{path};
    // Note: requires C++23 std::views::istream or custom range
    // For C++20 approach, wrap in a generator coroutine (Chapter 28)
}

// Simulated: in-memory lines
std::vector<std::string> logs{
    "INFO: server started",
    "ERROR: connection refused",
    "INFO: request handled",
    "ERROR: timeout",
    "DEBUG: verbose info",
};

auto errors = logs
    | std::views::filter([](const std::string& line){
        return line.starts_with("ERROR");
      });

for (const auto& err : errors) {
    std::cout << err << "\n";
}
```

---

## Common Mistakes

### Mistake 1: Views referencing destroyed ranges

```cpp
auto get_view() {
    std::vector<int> v{1, 2, 3};
    return v | std::views::filter([](int x){ return x > 1; });
    // v destroyed at function exit; view holds dangling reference!
}
// Iterating the returned view is UB
```

### Mistake 2: Mutating a range through a filter view

```cpp
std::vector<int> v{1, 2, 3, 4, 5};
auto evens = v | std::views::filter([](int x){ return x % 2 == 0; });
for (auto& x : evens) {
    x = 99;  // OK: modifies v through the view
}
// But do NOT change the predicate's truth value!
// Setting even element to odd would corrupt the view's invariants
```

### Mistake 3: Thinking views are free

```cpp
// Each evaluation of the pipeline re-runs all stages:
auto expensive_view = big_data
    | std::views::filter(costly_predicate)
    | std::views::transform(costly_transform);

// Iterating twice: runs filter + transform twice!
for (auto x : expensive_view) { /* first pass */ }
for (auto x : expensive_view) { /* second pass — re-evaluates! */ }

// If you need multiple passes: materialise first
auto materialised = expensive_view | std::ranges::to<std::vector>();
```

---

## Performance Notes

- Views: O(1) construction, O(0) space (no data stored)
- Pipeline evaluation: each element goes through all stages on demand — no intermediate allocations
- `filter` view: may cause irregular access patterns — cache-unfriendly on dense rejection
- `transform` view: typically inlined by compiler — equivalent to hand-written loop
- `to<vector>` (C++23): materialise into owned container — enables multiple passes, better cache behaviour
- Views of views: each `|` is constant cost — deep pipelines have no per-layer overhead at iteration time

---

## Interview Questions

**Q: What is a view in the ranges library?**

A: A view is a lightweight, non-owning, lazy range adaptor. It stores no elements — only the transformation logic and a reference/iterator to the underlying range. Evaluation is deferred until iteration.

**Q: What is the difference between `std::ranges::sort` and `std::sort`?**

A: `std::ranges::sort` takes a range directly (no begin/end pair), supports projections, and returns a result range. `std::sort` requires iterator pairs and no projections. Both use the same introsort algorithm.

**Q: What is a projection in ranges algorithms?**

A: A callable applied to each element before comparison/search. `std::ranges::sort(vec, {}, &Employee::salary)` sorts by salary without writing a custom comparator. Projections compose with comparators: `std::ranges::sort(vec, std::greater{}, &Employee::salary)` sorts descending by salary.

---

## Summary

- Views are lazy, composable range adaptors — zero intermediate allocations
- `|` composes views into pipelines — evaluated left-to-right on iteration
- Range algorithms take ranges directly, support projections
- Infinite ranges: `iota(0) | take(N)` — generated on demand
- Materialise with `ranges::copy` + `back_inserter`, or C++23 `ranges::to<vector>`
- Views reference their source range — ensure source outlives the view
- C++23 adds `zip`, `cartesian_product`, `chunk`, `stride`, `slide`, `repeat`, `to`

---

## Further Reading

- Barry Revzin — *C++20 Ranges Overview*
- Eric Niebler — *Range-v3 library* (origin of C++20 ranges)
- cppreference.com — Ranges library, Views
- C++23 P2214 — Ranges plan for C++23
