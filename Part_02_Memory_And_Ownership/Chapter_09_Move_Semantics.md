# Chapter 09 — Move Semantics

## Learning Objectives

- Understand what "move" means at the machine level
- Write correct move constructors and move assignment operators
- Understand the "valid but unspecified" state after move
- Apply move semantics to custom types correctly
- Understand interaction with exception safety

---

## Table of Contents

1. [Background](#background)
2. [What Move Actually Does](#what-move-does)
3. [Move Constructor](#move-constructor)
4. [Move Assignment Operator](#move-assignment)
5. [std::move and std::exchange](#stdmove-stdexchange)
6. [Moved-From State](#moved-from-state)
7. [Move and Containers](#move-and-containers)
8. [Move-Only Types](#move-only-types)
9. [Practical Examples](#practical-examples)
10. [Common Mistakes](#common-mistakes)
11. [Performance Notes](#performance-notes)
12. [Interview Questions](#interview-questions)
13. [Summary](#summary)
14. [Further Reading](#further-reading)

---

## Background

Move semantics (C++11) allow the transfer of resources from one object to another without copying. The canonical example: moving a `std::vector<T>` is O(1) — three pointer swaps — instead of O(n) element copies. This transforms many algorithms from O(n) copies to O(1) moves.

---

## What Move Actually Does

Move is not a language primitive — it is a convention. A move constructor or move assignment operator is expected to:

1. **Steal** resources (pointer, file handle, etc.) from the source
2. **Null out** the source so its destructor is harmless
3. Be `noexcept` whenever possible

```
Before move:
  src:  [ ptr → [heap data] ]   capacity=1000  size=500
  dst:  (uninitialized or empty)

After move:
  src:  [ ptr → nullptr ]        capacity=0     size=0
  dst:  [ ptr → [heap data] ]   capacity=1000  size=500

No heap allocation. No element copies. Just pointer/int copies.
```

---

## Move Constructor

```cpp
#include <utility>
#include <cstring>
#include <algorithm>

class Buffer {
public:
    explicit Buffer(std::size_t size)
        : data_{new uint8_t[size]}, size_{size}
    {
        std::memset(data_, 0, size_);
    }

    // Copy constructor: allocate new storage, copy data
    Buffer(const Buffer& other)
        : data_{new uint8_t[other.size_]}, size_{other.size_}
    {
        std::memcpy(data_, other.data_, size_);
    }

    // Move constructor: steal storage, null out source
    Buffer(Buffer&& other) noexcept
        : data_{other.data_}    // steal pointer
        , size_{other.size_}    // steal size
    {
        other.data_ = nullptr;  // null source
        other.size_ = 0;        // null source
        // other.~Buffer() will call delete[] nullptr — safe
    }

    ~Buffer() noexcept {
        delete[] data_;  // delete[] nullptr is a no-op
    }

    [[nodiscard]] std::size_t size() const noexcept { return size_; }
    [[nodiscard]] uint8_t* data() noexcept { return data_; }

private:
    uint8_t* data_ = nullptr;
    std::size_t size_ = 0;
};
```

### Using `std::exchange` for cleaner move

`std::exchange(obj, new_val)` sets `obj = new_val` and returns the old value.

```cpp
Buffer(Buffer&& other) noexcept
    : data_{std::exchange(other.data_, nullptr)}
    , size_{std::exchange(other.size_, 0)}
{}
// More concise — and impossible to forget to null the source
```

---

## Move Assignment Operator

Move assignment must handle self-assignment and release existing resources.

```cpp
Buffer& operator=(Buffer&& other) noexcept {
    if (this == &other) return *this;  // self-assignment guard

    // Release current resources
    delete[] data_;

    // Steal from source
    data_ = std::exchange(other.data_, nullptr);
    size_ = std::exchange(other.size_, 0);

    return *this;
}
```

### Copy-and-swap for combined copy/move assignment

```cpp
// Single assignment operator handles both copy and move
// Parameter taken by value: copy-constructed for lvalues, move-constructed for rvalues
Buffer& operator=(Buffer other) noexcept {
    swap(*this, other);  // exchange contents; other's dtor cleans up old data
    return *this;
}

friend void swap(Buffer& a, Buffer& b) noexcept {
    using std::swap;
    swap(a.data_, b.data_);
    swap(a.size_, b.size_);
}
```

---

## std::move and std::exchange

### `std::move` is a cast

```cpp
// std::move does NOT move anything.
// It casts its argument to an rvalue reference (xvalue).
// The actual moving is done by the move constructor/assignment.

std::string s = "hello";
std::string t = std::move(s);  // cast s to rvalue; move ctor of t steals s's buffer
// s is now in a valid-but-unspecified state (typically empty)
```

### `std::exchange`

```cpp
#include <utility>

int old = std::exchange(value, 0);
// Equivalent to:
// int old = value;
// value = 0;
// return old;

// Extremely useful in move constructors and reset functions:
void reset() noexcept {
    delete[] std::exchange(data_, nullptr);
    size_ = 0;
}
```

---

## Moved-From State

The C++ standard requires that a moved-from object is in a **valid but unspecified** state. This means:

- The object's destructor must run safely
- Methods may be called, but results are unspecified (e.g., `size()` may return 0 or any value)
- You must not rely on its value unless you re-assign it

```cpp
std::vector<int> v{1, 2, 3, 4, 5};
std::vector<int> w = std::move(v);

// v is valid but unspecified:
// v.size() may return 0 (typical) but guaranteed to be valid
// v.clear() is safe — good practice before reuse
// v.push_back(99) is safe

std::cout << v.size() << "\n";  // 0 in practice; spec says: unspecified
v.push_back(99);                // safe
```

### Design guideline for moved-from state

Leave moved-from objects in a **clearly empty/default** state. Document this in your class:

```cpp
class Handle {
public:
    Handle(Handle&& other) noexcept
        : handle_{std::exchange(other.handle_, INVALID_HANDLE)}
    {}
    // After move: other.handle_ == INVALID_HANDLE
    // Destructor: if (handle_ != INVALID_HANDLE) close(handle_);
    // Moved-from objects: destructor is a no-op
};
```

---

## Move and Containers

`std::vector` uses move semantics during reallocation **if** the element's move constructor is `noexcept`. Otherwise it copies (for exception safety).

```cpp
#include <vector>

class GoodElement {
public:
    GoodElement(GoodElement&&) noexcept = default;  // noexcept: vector MOVES
};

class BadElement {
public:
    BadElement(BadElement&&) {}  // not noexcept: vector COPIES on reallocation
};

// Check with:
static_assert(std::is_nothrow_move_constructible_v<GoodElement>);
```

### Container operations and move

```cpp
std::vector<std::string> names;

// push_back with rvalue: moves the string
names.push_back("Alice");                    // temp: move
std::string n = "Bob";
names.push_back(std::move(n));              // n moved into vector; n now empty

// emplace_back: constructs in-place — avoids any move
names.emplace_back("Charlie");              // constructed directly in vector

// Moving from vector:
std::vector<std::string> copy   = names;       // copies all strings
std::vector<std::string> moved  = std::move(names);  // O(1): moves the buffer
// names is now empty
```

---

## Move-Only Types

Some types should be non-copyable but movable — they represent unique ownership:

```cpp
#include <memory>
#include <utility>

class UniqueResource {
public:
    explicit UniqueResource(int id) : id_{id} {
        acquire(id_);
    }
    ~UniqueResource() noexcept {
        if (id_ != -1) release(id_);
    }

    // Non-copyable
    UniqueResource(const UniqueResource&) = delete;
    UniqueResource& operator=(const UniqueResource&) = delete;

    // Movable
    UniqueResource(UniqueResource&& other) noexcept
        : id_{std::exchange(other.id_, -1)} {}

    UniqueResource& operator=(UniqueResource&& other) noexcept {
        if (this != &other) {
            if (id_ != -1) release(id_);
            id_ = std::exchange(other.id_, -1);
        }
        return *this;
    }

    [[nodiscard]] int id() const noexcept { return id_; }

private:
    int id_ = -1;
    static void acquire(int id) { /* ... */ }
    static void release(int id) noexcept { /* ... */ }
};

// Move-only types work naturally with unique_ptr, vector (via emplace_back), etc.
std::vector<UniqueResource> resources;
resources.emplace_back(1);  // construct in-place
resources.emplace_back(2);
// Moving vector reallocates: uses move ctor (noexcept) — correct
```

---

## Practical Examples

### String builder with move semantics

```cpp
#include <string>
#include <vector>
#include <sstream>

class StringBuilder {
public:
    StringBuilder& append(std::string s) & {
        parts_.push_back(std::move(s));
        return *this;
    }

    // rvalue overload: on temporaries, move the builder itself
    StringBuilder&& append(std::string s) && {
        parts_.push_back(std::move(s));
        return std::move(*this);
    }

    [[nodiscard]] std::string build() const {
        std::string result;
        std::size_t total = 0;
        for (const auto& p : parts_) total += p.size();
        result.reserve(total);
        for (const auto& p : parts_) result += p;
        return result;
    }

    // Move-build: more efficient if this is an rvalue
    [[nodiscard]] std::string build() && {
        return build();  // or optimise further
    }

private:
    std::vector<std::string> parts_;
};

auto result = StringBuilder{}
    .append("Hello")
    .append(", ")
    .append("World")
    .build();
```

### Pipeline with move-only stages

```cpp
#include <memory>
#include <vector>
#include <functional>

class Pipeline {
public:
    using Stage = std::function<std::string(std::string)>;

    Pipeline& add_stage(Stage stage) {
        stages_.push_back(std::move(stage));
        return *this;
    }

    [[nodiscard]] std::string run(std::string input) const {
        std::string result = std::move(input);
        for (const auto& stage : stages_) {
            result = stage(std::move(result));
        }
        return result;
    }

private:
    std::vector<Stage> stages_;
};

auto pipeline = Pipeline{}
    .add_stage([](std::string s) { /* trim */ return s; })
    .add_stage([](std::string s) { /* uppercase */ return s; })
    .add_stage([](std::string s) { /* validate */ return s; });

auto output = pipeline.run("  hello world  ");
```

---

## Common Mistakes

### Mistake 1: Using object after move

```cpp
auto v = std::vector<int>{1, 2, 3};
auto w = std::move(v);
v.push_back(4);     // OK — valid but unspecified state; push_back works
std::cout << v[0];  // Undefined if v is empty after move
```

### Mistake 2: Move constructor not noexcept — vector copies

```cpp
class MyType {
public:
    MyType(MyType&&) { /* throws possible */ }  // no noexcept
    // std::vector<MyType> will COPY on reallocation, not move — slow
};
```

### Mistake 3: Moving a const object

```cpp
const std::string s = "hello";
std::string t = std::move(s);  // std::move casts to const std::string&&
// No move ctor matches const&&; copy ctor is called instead
// std::move on const is a no-op (silently copies)
```

### Mistake 4: Self-move assignment

```cpp
// Without guard: deletes data, then tries to use deleted data
Buffer& operator=(Buffer&& other) noexcept {
    delete[] data_;                         // BUG if other == *this
    data_ = std::exchange(other.data_, nullptr);
    return *this;
}
// Fix: add if (this != &other) guard
```

---

## Performance Notes

- Move for `std::string`: swaps internal buffer pointer — O(1)
- Move for `std::vector<T>`: swaps 3 pointers — O(1) regardless of element count
- Move for `std::map`, `std::unordered_map`: swaps root node — O(1)
- Move of plain structs: same as copy (no resource to steal)
- `emplace_back` vs `push_back(T{...})`: emplace constructs in-place — avoids one temporary construction and move
- `std::is_nothrow_move_constructible_v<T>`: test before placing in vector if performance matters

---

## Interview Questions

**Q: What does `std::move` actually do?**

A: `std::move` is an unconditional cast to an rvalue reference. It does not move anything — it enables the move constructor or move assignment operator to be selected by overload resolution. The actual resource transfer is performed by those special member functions.

**Q: What state is an object in after being moved from?**

A: A valid but unspecified state. The object must be safely destructible and methods may be called, but the results are unspecified. In practice, standard library types leave moved-from objects empty/default-initialised.

**Q: Why should move constructors be `noexcept`?**

A: `std::vector` (and other containers) must provide the strong exception guarantee during reallocation. If the move constructor can throw, the container falls back to copying elements — O(n) instead of O(1). Marking moves `noexcept` enables the fast path.

**Q: What is `std::exchange` and when is it useful?**

A: `std::exchange(obj, new_val)` atomically sets `obj = new_val` and returns the old value. In move constructors, `data_{std::exchange(other.data_, nullptr)}` steals the pointer and nulls the source in one expression — cleaner than two statements.

---

## Summary

- Move = steal resources from source, null out source, both objects remain valid
- Always mark move constructors and move assignment `noexcept`
- Use `std::exchange` for clean pointer stealing in move constructors
- Moved-from state: valid but unspecified — safe to destruct, do not rely on value
- `std::move` is a cast — it does not move; move ctors/assignment do
- `std::vector` uses moves on reallocation only if move ctor is `noexcept`
- Move-only types model unique ownership (like `unique_ptr`)

---

## Further Reading

- Meyers, S. — *Effective Modern C++*, Items 23–29
- Thomas Becker — *C++ Rvalue References Explained*
- Howard Hinnant — *Moved-from state of library types*
- cppreference.com — Move constructors, `std::exchange`
