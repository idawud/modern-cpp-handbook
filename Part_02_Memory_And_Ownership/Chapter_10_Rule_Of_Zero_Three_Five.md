# Chapter 10 — Rule of Zero, Three, and Five

## Learning Objectives

- Apply the Rule of Zero to eliminate boilerplate in modern classes
- Apply the Rule of Five when managing raw resources
- Understand compiler-generated special member function rules
- Recognise when user-defined special members suppress implicit generation

---

## Table of Contents

1. [Background](#background)
2. [The Six Special Member Functions](#six-special-members)
3. [Rule of Zero](#rule-of-zero)
4. [Rule of Five](#rule-of-five)
5. [Rule of Three (Legacy)](#rule-of-three)
6. [Compiler Generation Rules](#generation-rules)
7. [Practical Examples](#practical-examples)
8. [Common Mistakes](#common-mistakes)
9. [Performance Notes](#performance-notes)
10. [Interview Questions](#interview-questions)
11. [Summary](#summary)
12. [Further Reading](#further-reading)

---

## Background

The rules of Zero/Three/Five guide when to define special member functions. Modern C++ philosophy: if your class members manage their own resources, you should rarely need to write any special member functions. When you do need them (for raw resource management), you must write all five.

---

## The Six Special Member Functions

```cpp
class T {
    T();                         // default constructor
    T(const T&);                 // copy constructor
    T& operator=(const T&);      // copy assignment
    T(T&&) noexcept;             // move constructor       (C++11)
    T& operator=(T&&) noexcept;  // move assignment        (C++11)
    ~T();                        // destructor
};
```

---

## Rule of Zero

**If your class has no raw resource management, declare none of the six special members.**

Let the compiler generate them all correctly based on member types.

```cpp
// Rule of Zero: all members own their resources via RAII types
class Session {
    std::string                       id_;
    std::unique_ptr<Socket>           socket_;
    std::vector<std::string>          pending_messages_;
    std::shared_ptr<Logger>           logger_;
    std::chrono::steady_clock::time_point created_at_;

    // NO special member functions declared.
    // - Default constructor: default-constructs all members
    // - Destructor: destructs all members (unique_ptr closes socket)
    // - Copy: DELETED (because unique_ptr is non-copyable) — correct!
    // - Move: generated, moves all members — correct!
};

// Test the implied semantics:
static_assert(!std::is_copy_constructible_v<Session>);  // correct
static_assert( std::is_move_constructible_v<Session>);  // correct
```

### Why Rule of Zero works

The RAII members (`unique_ptr`, `vector`, `string`, `shared_ptr`) already implement correct:
- Destruction (release resources)
- Copy (for copyable members) or deletion (for move-only members)
- Move (transfer resources)

You add nothing by rewriting this logic yourself.

---

## Rule of Five

**If you must define any one of: destructor, copy constructor, copy assignment, move constructor, move assignment — define all five.**

This applies when your class directly manages a raw resource.

```cpp
#include <utility>
#include <stdexcept>
#include <cstring>

class RawBuffer {
public:
    explicit RawBuffer(std::size_t size)
        : data_{new char[size]}, size_{size}
    {
        std::memset(data_, 0, size_);
    }

    // 1. Destructor
    ~RawBuffer() noexcept {
        delete[] data_;
    }

    // 2. Copy constructor
    RawBuffer(const RawBuffer& other)
        : data_{new char[other.size_]}, size_{other.size_}
    {
        std::memcpy(data_, other.data_, size_);
    }

    // 3. Copy assignment
    RawBuffer& operator=(const RawBuffer& other) {
        if (this == &other) return *this;
        char* new_data = new char[other.size_];
        std::memcpy(new_data, other.data_, other.size_);
        delete[] data_;
        data_ = new_data;
        size_ = other.size_;
        return *this;
    }

    // 4. Move constructor
    RawBuffer(RawBuffer&& other) noexcept
        : data_{std::exchange(other.data_, nullptr)}
        , size_{std::exchange(other.size_, 0)}
    {}

    // 5. Move assignment
    RawBuffer& operator=(RawBuffer&& other) noexcept {
        if (this == &other) return *this;
        delete[] data_;
        data_ = std::exchange(other.data_, nullptr);
        size_ = std::exchange(other.size_, 0);
        return *this;
    }

    [[nodiscard]] char*       data()  noexcept { return data_; }
    [[nodiscard]] const char* data()  const noexcept { return data_; }
    [[nodiscard]] std::size_t size()  const noexcept { return size_; }

private:
    char*       data_ = nullptr;
    std::size_t size_ = 0;
};
```

### Copy-and-swap to reduce duplication

```cpp
class RawBuffer {
public:
    // ... constructors and destructor as above ...

    // swap (noexcept, used by both copy and move assignment)
    friend void swap(RawBuffer& a, RawBuffer& b) noexcept {
        using std::swap;
        swap(a.data_, b.data_);
        swap(a.size_, b.size_);
    }

    // Copy assignment via copy-and-swap
    RawBuffer& operator=(RawBuffer other) noexcept {
        swap(*this, other);
        return *this;
    }
    // This single operator= handles both copy and move:
    // - lvalue arg: copy-constructed into 'other', then swapped
    // - rvalue arg: move-constructed into 'other', then swapped

    // Move constructor still needed explicitly (copy-and-swap alone doesn't give it)
    RawBuffer(RawBuffer&& other) noexcept
        : data_{std::exchange(other.data_, nullptr)}
        , size_{std::exchange(other.size_, 0)}
    {}
};
```

---

## Rule of Three (Legacy)

Pre-C++11, only three special members existed. If you defined any, you likely needed all three:

```cpp
// C++03 style — reference only for understanding legacy code
class LegacyBuffer {
    char* data_;
    std::size_t size_;

public:
    explicit LegacyBuffer(std::size_t size) : data_(new char[size]), size_(size) {}
    ~LegacyBuffer() { delete[] data_; }
    LegacyBuffer(const LegacyBuffer& o)
        : data_(new char[o.size_]), size_(o.size_)
    { std::memcpy(data_, o.data_, size_); }
    LegacyBuffer& operator=(const LegacyBuffer& o) {
        if (this != &o) {
            delete[] data_;
            data_ = new char[o.size_];
            size_ = o.size_;
            std::memcpy(data_, o.data_, size_);
        }
        return *this;
    }
    // No move — C++03 didn't have it
};
```

In modern C++, wrap `data_` in `std::unique_ptr<char[]>` and apply Rule of Zero.

---

## Compiler Generation Rules

These rules are subtle. Refer to this table when uncertain:

```
Declared by user        | Default ctor | Copy ctor | Copy assign | Move ctor | Move assign | Destructor
------------------------|--------------|-----------|-------------|-----------|-------------|------------
Nothing                 | Generated    | Generated | Generated   | Generated | Generated   | Generated
Default ctor            | User         | Generated | Generated   | Generated | Generated   | Generated
Copy ctor               | NOT gen.     | User      | Generated   | NOT gen.  | NOT gen.    | Generated
Copy assign             | Generated    | Generated | User        | NOT gen.  | NOT gen.    | Generated
Move ctor               | NOT gen.     | DELETED   | DELETED     | User      | NOT gen.    | Generated
Move assign             | Generated    | DELETED   | DELETED     | NOT gen.  | User        | Generated
Destructor              | Generated    | Generated | Generated   | NOT gen.  | NOT gen.    | User
Any of 5 copy/move/dtor | ...varies... | see above | see above   | see above | see above   | ...
```

**Critical rules:**

1. Declaring a **destructor** suppresses implicit move generation → class falls back to copying
2. Declaring a **move constructor** or **move assignment** deletes implicit copy operations
3. Declaring a **copy constructor** suppresses implicit move generation

```cpp
// Common trap: declaring destructor kills moves
class SlowClass {
    std::vector<Data> data_;
public:
    ~SlowClass() { log("destroyed"); }  // user-defined destructor
    // Move constructor: NOT generated
    // Move assignment: NOT generated
    // std::vector<SlowClass> will COPY on reallocation — slow!
};

// Fix:
class FastClass {
    std::vector<Data> data_;
public:
    ~FastClass() { log("destroyed"); }
    FastClass(FastClass&&) noexcept = default;         // explicitly generate
    FastClass& operator=(FastClass&&) noexcept = default;
};
```

---

## Practical Examples

### Rule of Zero in production class

```cpp
#include <memory>
#include <string>
#include <vector>
#include <functional>
#include <chrono>

class HttpClient {
public:
    using ResponseCallback = std::function<void(Response)>;

    explicit HttpClient(std::string base_url)
        : base_url_{std::move(base_url)}
        , conn_{std::make_unique<TcpConnection>(base_url_)}
        , timeout_{std::chrono::seconds{30}}
    {}

    // All six specials handled by members:
    // - destructor: unique_ptr closes conn, string/vector free memory
    // - copy: DELETED (unique_ptr non-copyable) — correct, clients aren't shared
    // - move: generated — moves all members

    void get(std::string path, ResponseCallback cb) {
        pending_.push_back({std::move(path), std::move(cb)});
        flush_pending();
    }

private:
    struct PendingRequest {
        std::string      path;
        ResponseCallback callback;
    };

    std::string                      base_url_;
    std::unique_ptr<TcpConnection>   conn_;
    std::chrono::seconds             timeout_;
    std::vector<PendingRequest>      pending_;

    void flush_pending();
};
```

### Rule of Five for a memory-mapped file

```cpp
#include <sys/mman.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <unistd.h>
#include <stdexcept>
#include <utility>
#include <cstddef>

class MappedFile {
public:
    explicit MappedFile(const char* path) {
        int fd = ::open(path, O_RDONLY);
        if (fd < 0) throw std::runtime_error{"cannot open file"};

        struct stat st{};
        ::fstat(fd, &st);
        size_ = static_cast<std::size_t>(st.st_size);

        data_ = ::mmap(nullptr, size_, PROT_READ, MAP_PRIVATE, fd, 0);
        ::close(fd);

        if (data_ == MAP_FAILED) {
            data_ = nullptr;
            throw std::runtime_error{"mmap failed"};
        }
    }

    ~MappedFile() noexcept {
        if (data_) ::munmap(data_, size_);
    }

    MappedFile(const MappedFile&) = delete;              // not copyable (file mapping)
    MappedFile& operator=(const MappedFile&) = delete;

    MappedFile(MappedFile&& other) noexcept
        : data_{std::exchange(other.data_, nullptr)}
        , size_{std::exchange(other.size_, 0)}
    {}

    MappedFile& operator=(MappedFile&& other) noexcept {
        if (this != &other) {
            if (data_) ::munmap(data_, size_);
            data_ = std::exchange(other.data_, nullptr);
            size_ = std::exchange(other.size_, 0);
        }
        return *this;
    }

    [[nodiscard]] const void* data() const noexcept { return data_; }
    [[nodiscard]] std::size_t size() const noexcept { return size_; }

private:
    void*       data_ = nullptr;
    std::size_t size_ = 0;
};
```

---

## Common Mistakes

### Mistake 1: Defining destructor, forgetting to add move

```cpp
class Instrumented {
    std::vector<int> data_;
public:
    ~Instrumented() { stats::record_destroy(); }
    // PROBLEM: move suppressed; vector<Instrumented> copies on realloc

    // FIX:
    // ~Instrumented() { stats::record_destroy(); }
    // Instrumented(Instrumented&&) noexcept = default;
    // Instrumented& operator=(Instrumented&&) noexcept = default;
};
```

### Mistake 2: Not handling self-assignment in copy assignment

```cpp
// BUG:
Buffer& operator=(const Buffer& other) {
    delete[] data_;            // if other == *this, just deleted our data!
    data_ = new char[other.size_];  // other.data_ is now dangling
    // ...
}

// FIX: check first
Buffer& operator=(const Buffer& other) {
    if (this == &other) return *this;
    // ... safe to proceed
}

// OR: copy-and-swap (inherently self-assignment safe)
Buffer& operator=(Buffer other) noexcept { swap(*this, other); return *this; }
```

### Mistake 3: Making move assignment return void

```cpp
// WRONG: breaks chaining a = b = c
void operator=(Buffer&& other) noexcept;

// CORRECT:
Buffer& operator=(Buffer&& other) noexcept { ... return *this; }
```

---

## Performance Notes

- Rule of Zero classes: compiler-generated specials are as efficient as hand-written ones
- Copy-and-swap idiom: elegant but requires one extra move (for copy assignment) — acceptable trade for safety
- Missing `noexcept` on move: `std::vector` will copy instead of move during reallocation
- `= default` on move ops: compiler generates the same code, but marks it `noexcept` if all members are `noexcept` movable

---

## Interview Questions

**Q: What is the Rule of Zero?**

A: If all data members manage their own resources via RAII types (smart pointers, string, vector), do not declare any of the six special member functions. The compiler will generate correct ones automatically.

**Q: What is the Rule of Five?**

A: If you define any one of destructor, copy constructor, copy assignment, move constructor, or move assignment, you should define all five. Defining only some leaves the others in potentially incorrect compiler-generated states.

**Q: What happens to move operations when you declare a destructor?**

A: The compiler suppresses implicit generation of both the move constructor and move assignment operator. The class falls back to copying — potentially much slower for container reallocation.

**Q: What is copy-and-swap and why is it useful?**

A: Copy-and-swap implements assignment by constructing a temporary copy (handling allocation), then swapping internals with it (noexcept), and letting the temporary destruct (freeing old resources). It's exception-safe, self-assignment-safe, and reduces duplicate code.

---

## Summary

- **Rule of Zero**: prefer member types that manage their own resources; declare no special members
- **Rule of Five**: if you need any special member, define all five explicitly
- Declaring a user destructor suppresses implicit move generation — add `= default` move ops
- Always mark move constructor and move assignment `noexcept`
- Copy-and-swap: exception-safe and self-assignment-safe assignment idiom
- Use `static_assert` with type traits to verify intended copy/move semantics

---

## Further Reading

- Meyers, S. — *Effective Modern C++*, Item 17 (special member generation)
- Howard Hinnant — *Rule of Zero*
- *C++ Core Guidelines* — C.20–C.22: Special operations rules
- cppreference.com — Copy constructor, Move constructor
