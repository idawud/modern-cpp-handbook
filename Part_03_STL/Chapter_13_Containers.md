# Chapter 13 — Containers

## Learning Objectives

- Choose the correct container for each scenario
- Understand internal implementations, complexity, and iterator invalidation
- Avoid common container performance pitfalls
- Use C++17/20 container improvements

---

## Table of Contents

1. [Background](#background)
2. [Sequence Containers](#sequence-containers)
3. [Associative Containers](#associative-containers)
4. [Unordered Containers](#unordered-containers)
5. [Container Adaptors](#container-adaptors)
6. [Complexity Reference Table](#complexity-table)
7. [Iterator Invalidation Rules](#iterator-invalidation)
8. [Container Selection Guide](#selection-guide)
9. [Practical Examples](#practical-examples)
10. [Common Mistakes](#common-mistakes)
11. [Performance Notes](#performance-notes)
12. [Interview Questions](#interview-questions)
13. [Summary](#summary)
14. [Further Reading](#further-reading)

---

## Background

The STL containers are the backbone of C++ data structures. Each has specific performance characteristics tied to its internal layout. Understanding these is the difference between O(1) and O(n) operations at scale.

The golden rule: **`std::vector` first, always. Deviate only with measured justification.**

---

## Sequence Containers

### `std::vector<T>`

**Internal**: Heap-allocated contiguous array. Three pointers: `begin`, `end`, `capacity_end`.

```
[ 1 | 2 | 3 | 4 | _ | _ ]
  ^begin     ^end       ^capacity_end
```

```cpp
#include <vector>
#include <algorithm>
#include <numeric>

std::vector<int> v;
v.reserve(100);          // pre-allocate: avoids reallocations

v.push_back(42);         // O(1) amortised
v.emplace_back(42);      // constructs in-place — avoid redundant moves

v.insert(v.begin(), 0);  // O(n) — shifts all elements

// Random access
int x = v[3];            // O(1), no bounds check
int y = v.at(3);         // O(1), throws if out of bounds

// Common patterns
v.erase(                 // erase-remove idiom
    std::remove(v.begin(), v.end(), 42), v.end()
);
std::sort(v.begin(), v.end());  // O(n log n) — fastest sort for vector

// Sizing
v.resize(50);            // adds default-constructed elements if grown
v.shrink_to_fit();       // non-binding request to reduce capacity to size

// Memory characteristics
// sizeof(vector<T>) = 24 bytes (3 pointers on 64-bit)
// Grows by ~2x on reallocation (implementation defined)
```

**When to use**: Default choice. Cache-friendly, fast iteration, fast random access.

**When NOT to use**: Frequent insertion/deletion at arbitrary positions (O(n) shift).

### `std::array<T, N>`

**Internal**: Stack-allocated C array with STL interface. Size fixed at compile time.

```cpp
#include <array>

std::array<int, 5> a{1, 2, 3, 4, 5};
std::array<int, 5> b{};           // zero-initialised

a[2] = 99;
a.at(2);                          // bounds-checked

// Range-based for, algorithms — all work
std::sort(a.begin(), a.end());

// Stack allocation — zero heap overhead
static_assert(sizeof(std::array<int, 5>) == 20);

// Can be constexpr
constexpr std::array<int, 4> PRIMES{2, 3, 5, 7};
```

**When to use**: Fixed-size collections known at compile time. Stack allocation required.

### `std::deque<T>`

**Internal**: Array of fixed-size chunks. Supports O(1) push/pop at both ends.

```
Chunks: [...] [...] [...] [...] 
           ^front      ^back
```

```cpp
#include <deque>

std::deque<int> d;
d.push_front(0);   // O(1) — unlike vector
d.push_back(1);    // O(1)
d.pop_front();     // O(1)
d.pop_back();      // O(1)

d[0];              // O(1) random access (but slower than vector due to indirection)
```

**When to use**: Need O(1) push/pop at both ends. `std::queue` and `std::stack` use it by default.

**When NOT to use**: Iteration-heavy workloads (poor cache behaviour vs vector). Never use as general-purpose vector replacement.

### `std::list<T>`

**Internal**: Doubly-linked list. Each node: `[prev* | data | next*]`.

```cpp
#include <list>

std::list<int> l{1, 2, 3, 4, 5};
auto it = std::find(l.begin(), l.end(), 3);
l.insert(it, 99);    // O(1) insertion given iterator
l.erase(it);         // O(1) erasure given iterator

l.splice(l.end(), other_list);  // O(1) splice
l.sort();            // O(n log n) — uses merge sort (stable)
l.unique();          // O(n) — removes consecutive duplicates
l.merge(other_list); // O(n) — merges two sorted lists
```

**When to use**: Frequent O(1) insertions/deletions at arbitrary positions with a known iterator. Node stability (iterators never invalidated by insert/erase except to the erased element).

**When NOT to use**: Almost always. Poor cache behaviour; each node is a separate allocation. Benchmark before choosing over vector.

### `std::forward_list<T>`

Singly-linked list. Minimal memory overhead (one pointer per node). No `size()` (O(1) would require a counter; O(n) traversal). Rare in practice.

---

## Associative Containers

All ordered associative containers use **red-black trees** internally.

### `std::map<K, V>` and `std::set<T>`

```cpp
#include <map>
#include <set>

std::map<std::string, int> scores;
scores["Alice"] = 95;                          // O(log n) insert
scores.insert({"Bob", 87});                    // O(log n)
scores.emplace("Charlie", 90);                 // O(log n) — avoids pair copy

// C++17: try_emplace — only constructs value if key not present
scores.try_emplace("Alice", 100);             // Alice already exists — no-op
// This avoids constructing the value only to throw it away

// C++17: insert_or_assign — always inserts/updates
scores.insert_or_assign("Dave", 85);

// Lookup
auto it = scores.find("Alice");               // O(log n)
if (it != scores.end()) { /* found */ }

// C++20: contains
if (scores.contains("Alice")) { /* ... */ }

// Ordered iteration — sorted by key
for (const auto& [name, score] : scores) { /* in alphabetical order */ }

// Lower/upper bound
auto lo = scores.lower_bound("B");  // first key >= "B"
auto hi = scores.upper_bound("D");  // first key >  "D"
```

**Node handles (C++17)**: Extract and insert nodes without allocation:

```cpp
auto node = scores.extract("Alice");   // O(log n), no allocation
node.key()   = "Alicia";              // rename key (impossible with erase+insert)
scores.insert(std::move(node));        // O(log n), no allocation
```

### Memory layout of map

```
Each node: [key | value | left* | right* | parent* | color]
One heap allocation per element — poor cache locality
```

---

## Unordered Containers

### `std::unordered_map<K, V>` and `std::unordered_set<T>`

**Internal**: Hash table with separate chaining (typically linked lists per bucket).

```cpp
#include <unordered_map>
#include <string>

std::unordered_map<std::string, int> lookup;
lookup.reserve(1000);              // reserve bucket count — avoids rehash

lookup["key"] = 42;                // O(1) average, O(n) worst case
lookup.insert({"key2", 43});
lookup.emplace("key3", 44);

// Avoid repeated hashing:
auto [it, inserted] = lookup.emplace("key4", 45);

// Lookup
auto it = lookup.find("key");      // O(1) average
if (it != lookup.end()) {}

// Load factor control
lookup.max_load_factor(0.5);       // rehash when 50% full
lookup.rehash(2048);               // set bucket count directly

// Custom hash for struct key
struct Point { int x, y; };
struct PointHash {
    std::size_t operator()(const Point& p) const noexcept {
        std::size_t h1 = std::hash<int>{}(p.x);
        std::size_t h2 = std::hash<int>{}(p.y);
        return h1 ^ (h2 << 32) ^ (h2 >> 32);  // mix
    }
};
std::unordered_map<Point, int, PointHash> grid;
```

**When to use**: O(1) average lookup by key, key order unimportant.

**When NOT to use**: Worst-case performance required (adversarial hash inputs), iteration order must be stable, keys are small integers (use flat array or Robin Hood hash map instead).

**Performance reality**: `unordered_map` has large constants due to pointer-per-bucket design. For small maps (< 100 elements), `std::map` or linear scan of `std::vector<pair<K,V>>` may be faster.

---

## Container Adaptors

### `std::stack<T>`

LIFO adaptor over `deque` by default.

```cpp
#include <stack>
std::stack<int> s;
s.push(1); s.push(2); s.push(3);
s.top();     // 3 — peek
s.pop();     // removes 3

// Use vector as backing for cache efficiency:
std::stack<int, std::vector<int>> fast_stack;
```

### `std::queue<T>`

FIFO adaptor over `deque`.

```cpp
#include <queue>
std::queue<std::string> q;
q.push("first");
q.front();   // "first" — peek
q.pop();     // removes "first"
```

### `std::priority_queue<T>`

Max-heap by default (largest element at top).

```cpp
#include <queue>
#include <functional>

std::priority_queue<int> max_pq;         // max at top
max_pq.push(3); max_pq.push(1); max_pq.push(4);
max_pq.top();    // 4
max_pq.pop();    // removes 4

// Min-heap:
std::priority_queue<int, std::vector<int>, std::greater<int>> min_pq;

// Custom comparator:
using Entry = std::pair<int, std::string>; // {priority, data}
auto cmp = [](const Entry& a, const Entry& b) { return a.first < b.first; };
std::priority_queue<Entry, std::vector<Entry>, decltype(cmp)> task_queue{cmp};
```

---

## Complexity Reference Table

| Container | Access | Search | Insert (avg) | Delete (avg) | Memory |
|---|---|---|---|---|---|
| `vector` | O(1) | O(n) | O(1) amort. end | O(n) middle | Contiguous |
| `array` | O(1) | O(n) | N/A (fixed) | N/A | Stack |
| `deque` | O(1) | O(n) | O(1) front/back | O(n) middle | Chunked |
| `list` | O(n) | O(n) | O(1) given iter | O(1) given iter | Per-node heap |
| `map` | O(log n) | O(log n) | O(log n) | O(log n) | Per-node heap |
| `set` | O(log n) | O(log n) | O(log n) | O(log n) | Per-node heap |
| `unordered_map` | O(1) avg | O(1) avg | O(1) avg | O(1) avg | Bucket array |
| `unordered_set` | O(1) avg | O(1) avg | O(1) avg | O(1) avg | Bucket array |
| `priority_queue` | O(1) top | N/A | O(log n) | O(log n) | Contiguous |

---

## Iterator Invalidation Rules

| Container | Invalidated by insert | Invalidated by erase |
|---|---|---|
| `vector` | All if reallocation; after-point otherwise | From point to end |
| `deque` | All | At the erased point only |
| `list` | None | Only the erased node |
| `map/set` | None | Only the erased node |
| `unordered_*` | All if rehash; none otherwise | Only erased element |

```cpp
// SAFE: erase-remove idiom preserves vector efficiency
std::vector<int> v{1, 2, 3, 2, 4, 2, 5};
v.erase(std::remove(v.begin(), v.end(), 2), v.end());

// SAFE in list: erase while iterating
for (auto it = l.begin(); it != l.end(); ) {
    if (*it == 2) it = l.erase(it);  // returns next valid iterator
    else          ++it;
}

// DANGEROUS: invalidated reference in vector
std::vector<int> v2{1, 2, 3};
int& ref = v2[0];
v2.push_back(4);  // may reallocate — ref may dangle
```

---

## Container Selection Guide

```
Need ordered sequence?
  ├─ Fixed size at compile time?        → std::array
  ├─ Frequent push/pop at front?         → std::deque
  ├─ Frequent insertion in middle?       → std::list (only if you have the iterator)
  └─ Otherwise                           → std::vector ✓

Need key-value lookup?
  ├─ Ordered by key needed?             → std::map
  ├─ Key uniqueness not required?       → std::multimap
  └─ Order unimportant?                 → std::unordered_map ✓

Need a set of unique keys?
  ├─ Ordered?                           → std::set
  └─ Unordered?                         → std::unordered_set ✓

Need a priority queue?                  → std::priority_queue
Need a stack?                           → std::stack (vector backing)
Need a queue?                           → std::queue
```

---

## Practical Examples

### LRU cache using list + unordered_map

```cpp
#include <list>
#include <unordered_map>
#include <optional>

template<typename K, typename V>
class LRUCache {
public:
    explicit LRUCache(std::size_t capacity) : capacity_{capacity} {}

    std::optional<V> get(const K& key) {
        auto it = index_.find(key);
        if (it == index_.end()) return std::nullopt;
        // Move to front (most recently used)
        lru_.splice(lru_.begin(), lru_, it->second);
        return it->second->second;
    }

    void put(K key, V value) {
        if (auto it = index_.find(key); it != index_.end()) {
            it->second->second = std::move(value);
            lru_.splice(lru_.begin(), lru_, it->second);
            return;
        }
        if (lru_.size() == capacity_) {
            index_.erase(lru_.back().first);
            lru_.pop_back();
        }
        lru_.emplace_front(key, std::move(value));
        index_[std::move(key)] = lru_.begin();
    }

private:
    using ListType = std::list<std::pair<K, V>>;
    std::size_t capacity_;
    ListType lru_;
    std::unordered_map<K, typename ListType::iterator> index_;
};
```

---

## Common Mistakes

### Mistake 1: Reallocation invalidates pointers and refs

```cpp
std::vector<int> v{1, 2, 3};
int* p = v.data();      // p points into v's buffer
v.push_back(4);         // REALLOCATION may happen
*p = 99;                // UB: p may be dangling
```

### Mistake 2: Using `operator[]` on map creates default entries

```cpp
std::map<std::string, int> m;
int x = m["missing"];  // inserts default (0) for "missing"!
// Use m.count("missing") or m.find("missing") for non-mutating lookup
```

### Mistake 3: `unordered_map` with poor hash — O(n) worst case

```cpp
// If keys cluster in few buckets, chains become O(n)
// Always measure; consider Robin Hood hash maps for critical paths
```

---

## Performance Notes

- `vector`: most cache-friendly; prefer for iteration-heavy workloads
- `map` vs `unordered_map`: benchmark for your data — map is often faster for small n
- `list`: node-per-allocation; cache-hostile; rarely better than vector in practice
- `unordered_map` default load factor 1.0: rehash at 100% full — set to 0.5–0.7 for performance
- `priority_queue` over `vector`: implicit heap — contiguous memory, fast push/pop

---

## Interview Questions

**Q: What container would you use for an LRU cache?**

A: `std::list` for the recency ordering (O(1) splice) + `std::unordered_map` for O(1) lookup by key. The map stores iterators into the list for O(1) removal.

**Q: Why is `std::vector` usually faster than `std::list` even for insertions?**

A: `std::vector` is cache-friendly — elements are contiguous. Even though insertion in the middle is O(n) shifts, those shifts are memcpy-like operations on cache-hot memory. `std::list` has O(1) insertion but each node is a separate allocation — terrible cache behaviour. Benchmarks consistently show vector wins for n < millions.

**Q: What happens when you call `v["key"]` on an unordered_map where "key" doesn't exist?**

A: `operator[]` default-constructs and inserts a value for the key. Use `.find()` or `.contains()` (C++20) for non-mutating lookup.

**Q: What is iterator invalidation and why does it matter?**

A: After certain operations (e.g., vector reallocation), existing iterators, pointers, and references to elements may become invalid. Using them is undefined behaviour. Know the invalidation rules for each container you use.

---

## Summary

- **`std::vector`**: default choice — contiguous, cache-friendly, O(1) amortised push_back
- **`std::array`**: fixed-size, stack-allocated, no overhead vs C array
- **`std::deque`**: O(1) front/back; poor cache behaviour vs vector for iteration
- **`std::list`**: O(1) splice given iterator; cache-hostile; rarely justified
- **`std::map/set`**: ordered, O(log n); use when order matters
- **`std::unordered_map/set`**: O(1) average; use when order unimportant
- **`std::priority_queue`**: O(log n) push/pop; heap over vector

---

## Further Reading

- Stroustrup, B. — *The C++ Programming Language*, Chapter 31
- cppreference.com — Container library
- Drepper, U. — *What Every Programmer Should Know About Memory*
- Robin Hood Hashing — faster unordered map for many workloads
