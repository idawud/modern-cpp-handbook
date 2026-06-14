# Chapter 15 — Algorithms

## Learning Objectives
- Use the full breadth of `<algorithm>` and `<numeric>`
- Understand algorithm complexity guarantees
- Apply parallel execution policies (C++17)
- Compose algorithms correctly

---

## Algorithm Categories

```
Non-modifying:  find, count, any_of, all_of, none_of, search, mismatch
Modifying:      copy, move, fill, transform, replace, remove, reverse
Sorting:        sort, stable_sort, partial_sort, nth_element, merge
Partitioning:   partition, stable_partition, partition_copy
Numeric:        accumulate, reduce, inner_product, partial_sum, iota
Set operations: set_union, set_intersection, set_difference
Heap:           make_heap, push_heap, pop_heap, sort_heap
```

---

## Essential Algorithms

```cpp
#include <algorithm>
#include <numeric>
#include <vector>
#include <string>

std::vector<int> v{5, 3, 1, 4, 2, 8, 6, 7};

// --- Searching ---
auto it = std::find(v.begin(), v.end(), 4);          // O(n)
auto it2 = std::find_if(v.begin(), v.end(), [](int x){ return x > 5; }); // O(n)
bool any  = std::any_of(v.begin(), v.end(), [](int x){ return x > 7; }); // true
bool all  = std::all_of(v.begin(), v.end(), [](int x){ return x > 0; }); // true
int  cnt  = std::count_if(v.begin(), v.end(), [](int x){ return x % 2 == 0; });

// --- Sorting ---
std::sort(v.begin(), v.end());                        // O(n log n), not stable
std::stable_sort(v.begin(), v.end());                 // O(n log n), stable
std::sort(v.begin(), v.end(), std::greater<int>{});   // descending
std::sort(v.begin(), v.end(), [](int a, int b){ return a > b; }); // same

// Partial sort: only sort the smallest k elements
std::partial_sort(v.begin(), v.begin() + 3, v.end()); // first 3 are sorted min

// nth_element: element at position n would be correct; others partitioned
std::nth_element(v.begin(), v.begin() + v.size()/2, v.end()); // median in O(n)

// --- Transformation ---
std::vector<int> result(v.size());
std::transform(v.begin(), v.end(), result.begin(), [](int x){ return x * 2; });

// Binary transform:
std::vector<int> a{1,2,3}, b{4,5,6}, c(3);
std::transform(a.begin(), a.end(), b.begin(), c.begin(), std::plus<int>{});
// c = {5, 7, 9}

// --- Removal (erase-remove idiom) ---
v.erase(std::remove(v.begin(), v.end(), 3), v.end());
v.erase(std::remove_if(v.begin(), v.end(), [](int x){ return x % 2 == 0; }), v.end());

// C++20: std::erase and std::erase_if (free functions)
#include <vector>
std::erase(v, 3);                                            // removes all 3s
std::erase_if(v, [](int x){ return x % 2 == 0; });          // removes evens

// --- Numeric ---
int  sum  = std::accumulate(v.begin(), v.end(), 0);           // O(n)
int  prod = std::accumulate(v.begin(), v.end(), 1, std::multiplies<int>{});
auto [mn, mx] = std::minmax_element(v.begin(), v.end());     // O(n)

std::vector<int> iota_v(10);
std::iota(iota_v.begin(), iota_v.end(), 0);                  // 0,1,...,9

// Prefix sum:
std::vector<int> prefix(v.size());
std::partial_sum(v.begin(), v.end(), prefix.begin());

// --- Set operations (requires sorted ranges) ---
std::vector<int> s1{1,2,3,4}, s2{3,4,5,6}, out;
std::set_intersection(s1.begin(),s1.end(), s2.begin(),s2.end(), std::back_inserter(out));
// out = {3, 4}
```

---

## Parallel Execution Policies (C++17)

```cpp
#include <execution>
#include <algorithm>
#include <numeric>

std::vector<int> big(10'000'000);
std::iota(big.begin(), big.end(), 0);

// seq: sequential (default)
auto sum_seq = std::reduce(std::execution::seq, big.begin(), big.end());

// par: parallel (multiple threads)
auto sum_par = std::reduce(std::execution::par, big.begin(), big.end());

// par_unseq: parallel + SIMD vectorisation
auto sum_simd = std::reduce(std::execution::par_unseq, big.begin(), big.end());

// Sort in parallel:
std::sort(std::execution::par_unseq, big.begin(), big.end());

// Note: par_unseq operations must be safe to reorder and vectorise
// Don't use IO, locks, or memory allocation inside the lambda
```

---

## C++20 Algorithm Improvements

```cpp
#include <algorithm>
#include <ranges>

std::vector<int> v{5,3,1,4,2};

// ranges algorithms: take range directly, return subrange
std::ranges::sort(v);
auto it = std::ranges::find(v, 3);

// Projections: sort by member without writing a full comparator
struct Person { std::string name; int age; };
std::vector<Person> people{{"Alice",30},{"Bob",25},{"Charlie",35}};
std::ranges::sort(people, {}, &Person::age);       // sort by age
std::ranges::sort(people, std::greater{}, &Person::age); // sort by age desc

// ranges::copy_if with back_inserter:
std::vector<int> evens;
std::ranges::copy_if(v, std::back_inserter(evens), [](int x){ return x%2==0; });
```

---

## Interview Questions

**Q: What is the erase-remove idiom?**
A: `std::remove` shifts non-removed elements to the front and returns an iterator to the new logical end. The elements after it are in an unspecified state. `v.erase(remove(...), v.end())` then removes those elements. C++20's `std::erase_if` does this in one call.

**Q: What is the difference between `std::accumulate` and `std::reduce`?**
A: `accumulate` is always left-to-right and cannot be parallelised. `reduce` may operate in any order (the operation must be associative and commutative) — enabling parallel execution policies.

**Q: Why does `std::sort` not work on `std::list`?**
A: `std::sort` requires random access iterators for O(1) position arithmetic. `std::list::iterator` is only bidirectional. Use `list.sort()` (merge sort, O(n log n), stable).

---

## Summary
- Know the algorithm categories and complexity guarantees
- Erase-remove idiom: `v.erase(std::remove_if(...), v.end())` or C++20 `std::erase_if`
- C++17 parallel policies: `std::execution::par`, `par_unseq` for CPU-bound work
- C++20 ranges algorithms: take ranges directly, support projections, return subranges
- `std::reduce` over `std::accumulate` for parallel-friendly numeric reduction
