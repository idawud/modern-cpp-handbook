# Appendix A — STL Complexity Reference

## Sequence Containers

### `std::vector<T>`

| Operation | Complexity | Notes |
|---|---|---|
| `operator[]`, `at()` | O(1) | Random access |
| `front()`, `back()` | O(1) | |
| `push_back()` | O(1) amortised | O(n) on reallocation |
| `pop_back()` | O(1) | |
| `insert(pos, val)` | O(n) | Shifts elements right of pos |
| `erase(pos)` | O(n) | Shifts elements left of pos |
| `begin()`, `end()` | O(1) | |
| `size()`, `empty()` | O(1) | |
| `reserve(n)` | O(n) or O(1) | O(n) if reallocation needed |
| `clear()` | O(n) | Destructs all elements |
| `std::sort` on vector | O(n log n) | Introsort |
| `std::find` on vector | O(n) | Linear scan |

### `std::array<T, N>`

| Operation | Complexity |
|---|---|
| All element access | O(1) |
| `fill()` | O(N) |
| `sort` (algorithm) | O(N log N) |

### `std::deque<T>`

| Operation | Complexity |
|---|---|
| `operator[]` | O(1) |
| `push_front()`, `pop_front()` | O(1) |
| `push_back()`, `pop_back()` | O(1) amortised |
| `insert(middle)` | O(n) |
| `erase(middle)` | O(n) |

### `std::list<T>` / `std::forward_list<T>`

| Operation | Complexity | Notes |
|---|---|---|
| `push_front()`, `push_back()` | O(1) | |
| `pop_front()`, `pop_back()` | O(1) | |
| `insert(it)` | O(1) | Given iterator |
| `erase(it)` | O(1) | Given iterator |
| `find` | O(n) | No random access |
| `sort()` | O(n log n) | Merge sort, stable |
| `splice()` | O(1) | Move range between lists |
| `size()` | O(1) | C++11: O(1) guaranteed |

---

## Ordered Associative Containers

### `std::map<K,V>` / `std::set<T>`

| Operation | Complexity | Notes |
|---|---|---|
| `find(key)` | O(log n) | Binary search in RB tree |
| `insert(val)` | O(log n) | |
| `erase(key)` | O(log n) | |
| `erase(it)` | O(1) amortised | |
| `lower_bound(key)` | O(log n) | |
| `upper_bound(key)` | O(log n) | |
| `equal_range(key)` | O(log n) | |
| `contains(key)` (C++20) | O(log n) | |
| `count(key)` | O(log n) | |
| `size()` | O(1) | |
| Iteration (begin→end) | O(n) | In sorted order |
| `extract(key)` (C++17) | O(log n) | Node handle, no allocation |

---

## Unordered Containers

### `std::unordered_map<K,V>` / `std::unordered_set<T>`

| Operation | Average | Worst Case | Notes |
|---|---|---|---|
| `find(key)` | O(1) | O(n) | Adversarial hash |
| `insert(val)` | O(1) | O(n) | Including possible rehash |
| `erase(key)` | O(1) | O(n) | |
| `count(key)` | O(1) | O(n) | |
| `operator[]` | O(1) | O(n) | Creates default on miss |
| `reserve(n)` | O(n) | O(n) | Rehash |
| Iteration | O(bucket_count) | — | Not proportional to n |

---

## Container Adaptors

### `std::priority_queue<T>`

| Operation | Complexity |
|---|---|
| `top()` | O(1) |
| `push(val)` | O(log n) |
| `pop()` | O(log n) |
| `size()` | O(1) |
| Construction from range | O(n) |

### `std::stack<T>` / `std::queue<T>`

| Operation | Complexity | Notes |
|---|---|---|
| `push()` | O(1) amortised | Depends on underlying |
| `pop()` | O(1) | |
| `top()`/`front()`/`back()` | O(1) | |

---

## Algorithm Complexities

| Algorithm | Complexity | Notes |
|---|---|---|
| `std::sort` | O(n log n) | Introsort, not stable |
| `std::stable_sort` | O(n log n) | Merge sort, stable |
| `std::partial_sort` | O(n log k) | k = distance to nth |
| `std::nth_element` | O(n) average | Not sorted, only nth |
| `std::merge` | O(n + m) | Requires sorted input |
| `std::lower_bound` | O(log n) | Requires sorted range |
| `std::binary_search` | O(log n) | Requires sorted range |
| `std::find` | O(n) | Linear |
| `std::count` | O(n) | |
| `std::accumulate` | O(n) | Sequential |
| `std::reduce` | O(n) | May be parallel |
| `std::transform` | O(n) | |
| `std::copy` | O(n) | |
| `std::fill` | O(n) | |
| `std::reverse` | O(n) | |
| `std::unique` | O(n) | Requires sorted for full dedup |
| `std::remove` / `remove_if` | O(n) | Returns new logical end |
| `std::rotate` | O(n) | |
| `std::partition` | O(n) | |
| `std::set_union` | O(n + m) | Sorted input required |
| `std::set_intersection` | O(n + m) | Sorted input required |
| `std::inplace_merge` | O(n log n) | O(n) with extra memory |
| `std::make_heap` | O(n) | |
| `std::push_heap` | O(log n) | |
| `std::pop_heap` | O(log n) | |
| `std::sort_heap` | O(n log n) | |

---

## Iterator Invalidation Quick Reference

| Container | Insert | Erase |
|---|---|---|
| `vector` | All if realloc; after point if not | From point to end |
| `deque` | All | Only erased element (ends) or from point (middle) |
| `list` / `forward_list` | None | Only erased node |
| `map` / `set` | None | Only erased node |
| `unordered_map` / `set` | All if rehash | Only erased element |

---

## Memory Characteristics

| Container | Memory Layout | Sizeof (64-bit) |
|---|---|---|
| `vector<T>` | Contiguous heap | 24 bytes (ptr + size + cap) |
| `array<T,N>` | Contiguous stack | N × sizeof(T) |
| `deque<T>` | Chunked heap | ~80 bytes + chunks |
| `list<T>` | Per-node heap | 24 bytes + N × (T + 2 ptrs) |
| `map<K,V>` | Per-node heap | ~48 bytes + N × node |
| `unordered_map<K,V>` | Bucket array + per-node | ~56 bytes + bucket array |
| `string` | SBO or heap | 32 bytes (small string opt) |
