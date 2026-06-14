# Chapter 12 — Polymorphic Memory Resources (PMR)

## Learning Objectives

- Understand the PMR model and how it differs from traditional allocators
- Use `std::pmr` containers with custom memory resources
- Implement custom `memory_resource` subclasses
- Apply monotonic, pool, and unsynchronised pool resources

---

## Table of Contents

1. [Background](#background)
2. [The PMR Design](#pmr-design)
3. [Built-in Memory Resources](#builtin-resources)
4. [pmr Containers](#pmr-containers)
5. [Custom memory_resource](#custom-resource)
6. [Practical Examples](#practical-examples)
7. [Common Mistakes](#common-mistakes)
8. [Performance Notes](#performance-notes)
9. [Interview Questions](#interview-questions)
10. [Summary](#summary)
11. [Further Reading](#further-reading)

---

## Background

Traditional allocators (Chapter 11) have a major problem: they are part of the container's type. `std::vector<int, MyAllocator>` and `std::vector<int>` are different types. You cannot pass one where the other is expected.

PMR (C++17) solves this by separating the allocator into a **runtime polymorphic** resource. All `std::pmr::vector<int>` types are the same type regardless of where they get memory from.

---

## The PMR Design

```
Traditional allocator:
  std::vector<int, PoolAlloc<int>>  ←—— type encodes allocator
  std::vector<int>                  ←—— different type
  Cannot use interchangeably

PMR approach:
  std::pmr::vector<int>  ←—— always the same type
         │
         └── holds pointer to memory_resource (runtime polymorphic)
                     │
            ┌────────┴─────────────┐
            │                      │
    monotonic_buffer_resource   pool_resource
    (arena allocator)           (free-list pool)
```

```cpp
#include <memory_resource>
#include <vector>
#include <string>

namespace pmr = std::pmr;

// All the same type — just different backing resources:
pmr::vector<int> v1;                            // uses default (new_delete_resource)
pmr::vector<int> v2{pmr::null_memory_resource()}; // always throws bad_alloc

char buf[1024];
pmr::monotonic_buffer_resource arena{buf, sizeof(buf)};
pmr::vector<int> v3{&arena};                   // allocates from buf

pmr::unsynchronized_pool_resource pool;
pmr::vector<int> v4{&pool};                    // allocates from pool

// Pass v1, v2, v3, v4 to the same function:
void process(pmr::vector<int>& v);
```

---

## The `memory_resource` Interface

```cpp
namespace std::pmr {
class memory_resource {
public:
    virtual ~memory_resource() = default;

    void* allocate(std::size_t bytes, std::size_t alignment = alignof(std::max_align_t)) {
        return do_allocate(bytes, alignment);
    }

    void deallocate(void* p, std::size_t bytes,
                    std::size_t alignment = alignof(std::max_align_t)) {
        do_deallocate(p, bytes, alignment);
    }

    bool is_equal(const memory_resource& other) const noexcept {
        return do_is_equal(other);
    }

protected:
    virtual void* do_allocate(std::size_t bytes, std::size_t alignment) = 0;
    virtual void  do_deallocate(void* p, std::size_t bytes, std::size_t alignment) = 0;
    virtual bool  do_is_equal(const memory_resource& other) const noexcept = 0;
};
}
```

---

## Built-in Memory Resources

### `monotonic_buffer_resource` — Arena / bump-pointer

Fast allocation, no individual deallocation, bulk-free on destruction.

```cpp
#include <memory_resource>
#include <vector>
#include <string>

void process_request(const RawRequest& raw) {
    // Stack-backed arena for this request's lifetime
    char local_buf[16 * 1024];  // 16 KB on stack
    std::pmr::monotonic_buffer_resource arena{local_buf, sizeof(local_buf)};

    // When local_buf exhausted, falls back to new_delete_resource by default
    // or to a specified upstream:
    // std::pmr::monotonic_buffer_resource arena{local_buf, sizeof(local_buf),
    //     std::pmr::new_delete_resource()};

    std::pmr::vector<std::pmr::string>  tokens{&arena};
    std::pmr::unordered_map<std::pmr::string, int> params{&arena};

    // ... parse raw into tokens and params ...
    // All allocations from local_buf — no heap calls if data fits

    // arena destroyed at end of scope: local_buf released trivially
    // No individual frees needed
}
```

### `unsynchronized_pool_resource` — Thread-local pool

Free-list pool; efficient reuse of same-size allocations. **Not thread-safe**.

```cpp
#include <memory_resource>

thread_local std::pmr::unsynchronized_pool_resource tls_pool;

void per_thread_work() {
    std::pmr::vector<int> v{&tls_pool};
    // ... use v ...
    // Freed memory returns to pool for reuse within this thread
}
```

### `synchronized_pool_resource` — Thread-safe pool

Like `unsynchronized_pool_resource` but thread-safe (uses internal mutex).

```cpp
std::pmr::synchronized_pool_resource shared_pool;

// Safely used from multiple threads:
void thread_fn() {
    std::pmr::vector<std::pmr::string> v{&shared_pool};
}
```

### Built-in global resources

```cpp
// Returns pointer to singleton new_delete_resource (default)
std::pmr::memory_resource* r1 = std::pmr::new_delete_resource();

// Returns pointer to resource that always throws bad_alloc
std::pmr::memory_resource* r2 = std::pmr::null_memory_resource();

// Get/set the default resource (used when no resource specified)
std::pmr::set_default_resource(my_custom_resource);
std::pmr::memory_resource* current = std::pmr::get_default_resource();
```

---

## PMR Containers

All standard containers have PMR aliases in `<memory_resource>` under `std::pmr::`:

```cpp
std::pmr::string
std::pmr::vector<T>
std::pmr::deque<T>
std::pmr::list<T>
std::pmr::forward_list<T>
std::pmr::map<K, V>
std::pmr::multimap<K, V>
std::pmr::set<T>
std::pmr::multiset<T>
std::pmr::unordered_map<K, V>
std::pmr::unordered_set<T>
```

They are all aliases for:

```cpp
using pmr::vector<T> = std::vector<T, std::pmr::polymorphic_allocator<T>>;
```

```cpp
// Nested containers inherit resource propagation
std::pmr::monotonic_buffer_resource arena{64 * 1024};

std::pmr::vector<std::pmr::string> lines{&arena};
lines.emplace_back("first line");    // string also allocated from arena
lines.emplace_back("second line");   // and this one too

// Because polymorphic_allocator propagates by default to nested containers
```

---

## Custom memory_resource

```cpp
#include <memory_resource>
#include <cstddef>
#include <cassert>
#include <array>

// Instrumented resource: counts allocations
class InstrumentedResource : public std::pmr::memory_resource {
public:
    explicit InstrumentedResource(std::pmr::memory_resource* upstream
                                  = std::pmr::new_delete_resource())
        : upstream_{upstream} {}

    std::size_t allocation_count()   const noexcept { return allocs_; }
    std::size_t deallocation_count() const noexcept { return deallocs_; }
    std::size_t bytes_allocated()    const noexcept { return bytes_; }

protected:
    void* do_allocate(std::size_t bytes, std::size_t align) override {
        ++allocs_;
        bytes_ += bytes;
        return upstream_->allocate(bytes, align);
    }

    void do_deallocate(void* p, std::size_t bytes, std::size_t align) override {
        ++deallocs_;
        upstream_->deallocate(p, bytes, align);
    }

    bool do_is_equal(const std::pmr::memory_resource& other) const noexcept override {
        return this == &other;
    }

private:
    std::pmr::memory_resource* upstream_;
    std::size_t allocs_   = 0;
    std::size_t deallocs_ = 0;
    std::size_t bytes_    = 0;
};

// Fixed-size stack resource (no fallback)
template<std::size_t N>
class StackResource : public std::pmr::memory_resource {
public:
    StackResource() : pos_{0} {}

protected:
    void* do_allocate(std::size_t bytes, std::size_t align) override {
        std::uintptr_t current = reinterpret_cast<std::uintptr_t>(buffer_.data()) + pos_;
        std::uintptr_t aligned = (current + align - 1) & ~(align - 1);
        std::size_t new_pos = (aligned - reinterpret_cast<std::uintptr_t>(buffer_.data())) + bytes;
        if (new_pos > N) throw std::bad_alloc{};
        pos_ = new_pos;
        return reinterpret_cast<void*>(aligned);
    }

    void do_deallocate(void*, std::size_t, std::size_t) noexcept override {
        // monotonic: no-op
    }

    bool do_is_equal(const std::pmr::memory_resource& other) const noexcept override {
        return this == &other;
    }

private:
    alignas(std::max_align_t) std::array<std::byte, N> buffer_;
    std::size_t pos_;
};
```

---

## Practical Examples

### Request-scoped parsing with zero heap

```cpp
#include <memory_resource>
#include <vector>
#include <string>
#include <unordered_map>

struct ParsedRequest {
    std::pmr::string method;
    std::pmr::string path;
    std::pmr::unordered_map<std::pmr::string, std::pmr::string> headers;
    std::pmr::vector<std::byte> body;

    explicit ParsedRequest(std::pmr::memory_resource* mr)
        : method{mr}, path{mr}, headers{mr}, body{mr} {}
};

class HttpServer {
    void handle(const RawBytes& raw) {
        // All parsing uses a per-request arena — zero heap overhead
        alignas(64) char arena_buf[32 * 1024];
        std::pmr::monotonic_buffer_resource arena{arena_buf, sizeof(arena_buf)};

        ParsedRequest req{&arena};
        parse_into(raw, req);
        dispatch(req);

        // arena (and all strings/maps/vectors) destroyed here trivially
    }
};
```

### Test instrumentation

```cpp
#include <memory_resource>
#include <vector>
#include <gtest/gtest.h>

TEST(MyContainerTest, NoHeapAllocationsOnSmallInput) {
    InstrumentedResource tracker;

    {
        std::pmr::vector<int> v{&tracker};
        v.reserve(10);
        for (int i = 0; i < 10; ++i) v.push_back(i);
    }

    EXPECT_EQ(tracker.allocation_count(), 1);    // one reserve allocation
    EXPECT_EQ(tracker.deallocation_count(), 1);  // freed on destruction
    EXPECT_LE(tracker.bytes_allocated(), 64U);   // small footprint
}
```

---

## Common Mistakes

### Mistake 1: Resource outlives containers using it

```cpp
std::pmr::vector<int>* v = nullptr;
{
    std::pmr::monotonic_buffer_resource arena{4096};
    v = new std::pmr::vector<int>{&arena};
    v->push_back(1);
}  // arena destroyed here — v's allocator now dangles
v->push_back(2);  // UB: allocation goes to destroyed arena
```

### Mistake 2: Mixing resources in one container

```cpp
std::pmr::monotonic_buffer_resource a1{1024};
std::pmr::monotonic_buffer_resource a2{1024};

std::pmr::vector<int> v{&a1};
v.push_back(1);

// Containers with different resources are SAME TYPE
// but you cannot safely steal/swap memory between them:
std::pmr::vector<int> v2{&a2};
std::swap(v, v2);  // if propagate_on_swap = false: UB if resources differ
```

---

## Performance Notes

- `monotonic_buffer_resource`: allocation = pointer bump O(1); deallocation = no-op; reset = O(1)
- `unsynchronized_pool_resource`: O(1) amortised; better for mixed-size allocations than monotonic
- `synchronized_pool_resource`: adds mutex per allocation; avoid in tight loops
- Stack-backed arena: zero heap pressure; perfect for request-scoped work
- PMR containers are identical to standard containers except for the allocator type — no runtime overhead on element operations

---

## Interview Questions

**Q: What problem does PMR solve compared to classic allocators?**

A: Classic allocators are part of the container's type — containers with different allocators are incompatible types. PMR makes the allocator a runtime-polymorphic pointer, so all `pmr::vector<int>` are the same type regardless of the backing memory resource.

**Q: What is `monotonic_buffer_resource` and when is it appropriate?**

A: A bump-pointer arena that allocates from a pre-allocated buffer. Allocation is O(1) (just increment a pointer); individual deallocation is a no-op; reset is O(1). Ideal for short-lived, scoped allocations (request parsing, per-frame game data, test fixtures) where all allocations live for the same duration.

**Q: What is the difference between `unsynchronized_pool_resource` and `synchronized_pool_resource`?**

A: `unsynchronized_pool_resource` is not thread-safe — use it per-thread (e.g., `thread_local`). `synchronized_pool_resource` is thread-safe via internal locking — suitable for shared pools accessed from multiple threads.

---

## Summary

- PMR separates allocator from container type — all `pmr::vector<T>` are the same type
- `memory_resource` is a virtual base class; override `do_allocate`, `do_deallocate`, `do_is_equal`
- `monotonic_buffer_resource`: fastest — bump-pointer arena; bulk-free on destruction
- `unsynchronized_pool_resource`: efficient per-thread pool; NOT thread-safe
- `synchronized_pool_resource`: thread-safe pool; has locking overhead
- Stack-backed arenas: zero heap calls for fits-in-buffer workloads
- Resources must outlive all containers that use them

---

## Further Reading

- Pablo Halpern — *Polymorphic Memory Resources* — C++Now 2018
- cppreference.com — `std::pmr::memory_resource`
- P0220R1 — Library Fundamentals V1 (PMR proposal)
