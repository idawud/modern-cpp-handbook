# Chapter 14 — Iterators

## Learning Objectives
- Understand iterator categories and their capabilities
- Write iterator-compatible custom types
- Use iterator adaptors and stream iterators
- Apply C++20 iterator concepts

---

## Iterator Categories

```
InputIterator ──→ ForwardIterator ──→ BidirectionalIterator ──→ RandomAccessIterator ──→ ContiguousIterator (C++17)
```

| Category | Ops | Examples |
|---|---|---|
| Input | `++`, `*`, `->`, `==`, `!=` | `std::istream_iterator` |
| Forward | Input + multi-pass | `std::forward_list::iterator` |
| Bidirectional | Forward + `--` | `std::list::iterator`, `std::map::iterator` |
| Random Access | Bidirectional + `+`, `-`, `[]`, `<` | `std::vector::iterator` |
| Contiguous | RandomAccess + contiguous memory | `std::vector::iterator` (C++17) |

---

## Writing a Custom Iterator

```cpp
#include <iterator>
#include <cstddef>

// Range that generates integers [start, end)
class IntRange {
public:
    class Iterator {
    public:
        using iterator_category = std::random_access_iterator_tag;
        using value_type        = int;
        using difference_type   = std::ptrdiff_t;
        using pointer           = const int*;
        using reference         = int;  // value, not reference — read-only

        explicit Iterator(int value) : value_{value} {}

        int  operator*() const noexcept { return value_; }
        Iterator& operator++()    noexcept { ++value_; return *this; }
        Iterator  operator++(int) noexcept { auto tmp = *this; ++value_; return tmp; }
        Iterator& operator--()    noexcept { --value_; return *this; }
        Iterator  operator--(int) noexcept { auto tmp = *this; --value_; return tmp; }

        Iterator& operator+=(difference_type n) noexcept { value_ += n; return *this; }
        Iterator& operator-=(difference_type n) noexcept { value_ -= n; return *this; }
        Iterator  operator+(difference_type n)  const noexcept { return Iterator{value_ + static_cast<int>(n)}; }
        Iterator  operator-(difference_type n)  const noexcept { return Iterator{value_ - static_cast<int>(n)}; }

        difference_type operator-(const Iterator& o) const noexcept { return value_ - o.value_; }
        int operator[](difference_type n) const noexcept { return value_ + static_cast<int>(n); }

        bool operator==(const Iterator& o) const noexcept = default;
        auto operator<=>(const Iterator& o) const noexcept = default;

    private:
        int value_;
    };

    explicit IntRange(int start, int end) : start_{start}, end_{end} {}
    Iterator begin() const noexcept { return Iterator{start_}; }
    Iterator end()   const noexcept { return Iterator{end_};   }

private:
    int start_, end_;
};

// Usage:
for (int i : IntRange{0, 10}) { /* 0,1,...,9 */ }

std::vector<int> v;
std::ranges::copy(IntRange{1, 6}, std::back_inserter(v));  // v = {1,2,3,4,5}
```

---

## Iterator Adaptors

```cpp
#include <iterator>
#include <vector>
#include <algorithm>

// back_inserter: converts assignment to push_back
std::vector<int> src{1, 2, 3};
std::vector<int> dst;
std::copy(src.begin(), src.end(), std::back_inserter(dst));

// front_inserter: converts to push_front (for list/deque)
std::list<int> l;
std::copy(src.begin(), src.end(), std::front_inserter(l));

// inserter: arbitrary insert position
std::set<int> s;
std::copy(src.begin(), src.end(), std::inserter(s, s.begin()));

// reverse_iterator:
for (auto it = v.rbegin(); it != v.rend(); ++it) { /* reverse */ }

// move_iterator: moves from source range
std::vector<std::string> words{"hello", "world"};
std::vector<std::string> moved;
std::move(std::make_move_iterator(words.begin()),
          std::make_move_iterator(words.end()),
          std::back_inserter(moved));
// words now contains moved-from strings

// istream_iterator: read from stream
#include <sstream>
std::istringstream iss{"1 2 3 4 5"};
std::vector<int> nums(std::istream_iterator<int>{iss}, std::istream_iterator<int>{});
```

---

## C++20 Iterator Concepts

```cpp
#include <iterator>
#include <concepts>

// Constrain algorithms to specific iterator types
template<std::random_access_iterator It>
void fast_sort(It first, It last) {
    std::sort(first, last);
}

template<std::bidirectional_iterator It>
void reverse_range(It first, It last) {
    std::reverse(first, last);
}

// Using ranges concepts directly:
template<std::ranges::random_access_range R>
void sort_range(R& r) {
    std::ranges::sort(r);
}
```

---

## `std::span` — Non-owning Range View (C++20)

```cpp
#include <span>
#include <vector>
#include <array>

// span: lightweight non-owning view of contiguous data
void process(std::span<const int> data) {
    for (int v : data) { /* ... */ }
}

std::vector<int> v{1, 2, 3, 4, 5};
process(v);                    // from vector
process({v.data(), 3});        // first 3 elements
int arr[] = {1, 2, 3};
process(arr);                  // from C array

// Static extent (size known at compile time):
std::span<int, 5> fixed_span{v.data(), 5};
static_assert(fixed_span.size() == 5);

// Subspans:
auto first_two = fixed_span.first(2);
auto last_two  = fixed_span.last(2);
auto middle    = fixed_span.subspan(1, 3);
```

---

## Interview Questions

**Q: What is the difference between input and forward iterators?**
A: Input iterators are single-pass — once you increment, you can't go back and the old value is gone. Forward iterators are multi-pass — you can copy the iterator and read the same position multiple times.

**Q: Why does `std::sort` require random access iterators?**
A: Quicksort (and introsort, used by std::sort) requires O(1) jumps to arbitrary positions and O(1) comparison of iterator positions. These operations are only available on random access iterators.

---

## Summary
- Iterator categories determine which algorithms can use a container
- Custom iterators need `iterator_category` type alias and appropriate operators
- C++20 concepts formalize iterator requirements
- `std::span` provides safe non-owning views of contiguous ranges
- Iterator adaptors (`back_inserter`, `move_iterator`) compose algorithms without temporaries
