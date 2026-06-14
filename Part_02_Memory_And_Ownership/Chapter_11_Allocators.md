# Chapter 11 — Allocators

## Learning Objectives

- Understand the C++ allocator model and why it exists
- Write a custom allocator
- Use allocators to integrate pools with STL containers
- Understand allocator propagation rules

---

## Table of Contents

1. [Background](#background)
2. [The Allocator Concept](#allocator-concept)
3. [Stateless Allocators](#stateless-allocators)
4. [Stateful Allocators and Propagation](#stateful-allocators)
5. [Pool Allocator Pattern](#pool-allocator)
6. [Practical Examples](#practical-examples)
7. [Common Mistakes](#common-mistakes)
8. [Performance Notes](#performance-notes)
9. [Interview Questions](#interview-questions)
10. [Summary](#summary)
11. [Further Reading](#further-reading)

---

## Background

The default allocator calls `::operator new` (which typically calls `malloc`). For performance-critical code, custom allocators replace the allocator to use:

- **Memory pools**: pre-allocated blocks; O(1) allocation
- **Arena allocators**: bump-pointer allocation; O(1) alloc, O(1) bulk free
- **Stack allocators**: allocate from stack; zero heap pressure
- **NUMA-aware allocators**: allocate on specific CPU memory nodes

The C++17 PMR (Polymorphic Memory Resources) system makes allocator customisation dramatically simpler. See Chapter 12.

---

## The Allocator Concept

Any type satisfying the Allocator named requirement can be used with STL containers.

Minimum requirements (C++11 minimal allocator):

```cpp
template<typename T>
struct MinimalAllocator {
    using value_type = T;

    MinimalAllocator() = default;
    template<typename U>
    MinimalAllocator(const MinimalAllocator<U>&) noexcept {}

    [[nodiscard]] T* allocate(std::size_t n) {
        if (n > std::numeric_limits<std::size_t>::max() / sizeof(T))
            throw std::bad_alloc{};
        if (auto* p = static_cast<T*>(std::malloc(n * sizeof(T)))) return p;
        throw std::bad_alloc{};
    }

    void deallocate(T* p, std::size_t) noexcept {
        std::free(p);
    }
};

// Equality: two allocators are equal if memory from one can be freed by the other
template<typename T, typename U>
bool operator==(const MinimalAllocator<T>&, const MinimalAllocator<U>&) noexcept {
    return true;  // stateless: all instances equivalent
}
```

---

## Stateless Allocators

Stateless allocators have no per-instance data. They are the simplest to implement and have zero overhead.

```cpp
#include <memory>
#include <cstdlib>
#include <limits>
#include <new>

// Aligned allocator — allocates with explicit alignment
template<typename T, std::size_t Alignment = alignof(T)>
class AlignedAllocator {
public:
    using value_type = T;

    AlignedAllocator() = default;
    template<typename U>
    AlignedAllocator(const AlignedAllocator<U, Alignment>&) noexcept {}

    [[nodiscard]] T* allocate(std::size_t n) {
        if (n == 0) return nullptr;
        void* p = std::aligned_alloc(Alignment, n * sizeof(T));
        if (!p) throw std::bad_alloc{};
        return static_cast<T*>(p);
    }

    void deallocate(T* p, std::size_t) noexcept {
        std::free(p);
    }

    template<typename U>
    struct rebind { using other = AlignedAllocator<U, Alignment>; };
};

template<typename T, typename U, std::size_t A>
bool operator==(const AlignedAllocator<T,A>&, const AlignedAllocator<U,A>&) noexcept {
    return true;
}

// Usage: SIMD-friendly vector of floats (64-byte aligned)
using SimdVec = std::vector<float, AlignedAllocator<float, 64>>;

SimdVec data(1024);  // 64-byte aligned — safe for AVX-512 SIMD ops
```

---

## Stateful Allocators and Propagation

Stateful allocators carry per-instance data (e.g., a pointer to a pool).

```cpp
#include <memory>
#include <vector>

class MemoryPool {
public:
    explicit MemoryPool(std::size_t size)
        : buffer_(size), pos_(0) {}

    void* allocate(std::size_t bytes, std::size_t align) {
        std::size_t aligned_pos = (pos_ + align - 1) & ~(align - 1);
        if (aligned_pos + bytes > buffer_.size()) throw std::bad_alloc{};
        void* p = buffer_.data() + aligned_pos;
        pos_ = aligned_pos + bytes;
        return p;
    }

    void reset() noexcept { pos_ = 0; }

private:
    std::vector<char> buffer_;
    std::size_t       pos_;
};

template<typename T>
class PoolAllocator {
public:
    using value_type = T;
    using propagate_on_container_copy_assignment = std::true_type;
    using propagate_on_container_move_assignment = std::true_type;
    using propagate_on_container_swap           = std::true_type;

    explicit PoolAllocator(MemoryPool* pool) noexcept : pool_{pool} {}

    template<typename U>
    PoolAllocator(const PoolAllocator<U>& other) noexcept : pool_{other.pool_} {}

    [[nodiscard]] T* allocate(std::size_t n) {
        return static_cast<T*>(pool_->allocate(n * sizeof(T), alignof(T)));
    }

    void deallocate(T*, std::size_t) noexcept {
        // Pool: individual deallocation is a no-op; bulk reset via pool_.reset()
    }

    template<typename U> friend class PoolAllocator;
    MemoryPool* pool_;
};

template<typename T, typename U>
bool operator==(const PoolAllocator<T>& a, const PoolAllocator<U>& b) noexcept {
    return a.pool_ == b.pool_;
}

// Usage:
MemoryPool pool{1024 * 1024};  // 1 MB pool
std::vector<int, PoolAllocator<int>> v{PoolAllocator<int>{&pool}};
v.push_back(1);
v.push_back(2);
// All allocations from pool; reset in O(1)
pool.reset();
```

### Allocator propagation traits

| Trait | Effect |
|---|---|
| `propagate_on_container_copy_assignment` | Copy the allocator with the container |
| `propagate_on_container_move_assignment` | Move the allocator with the container |
| `propagate_on_container_swap` | Swap allocators when containers are swapped |
| `is_always_equal` | All instances are equivalent (stateless) |

---

## Practical Examples

### Frame allocator for game engine

```cpp
#include <cstddef>
#include <cassert>
#include <cstdint>
#include <memory>

class FrameAllocator {
public:
    explicit FrameAllocator(std::size_t capacity)
        : memory_{std::make_unique<std::byte[]>(capacity)}
        , capacity_{capacity}
        , used_{0}
    {}

    [[nodiscard]] void* allocate(std::size_t size, std::size_t align = alignof(std::max_align_t)) noexcept {
        std::uintptr_t current = reinterpret_cast<std::uintptr_t>(memory_.get()) + used_;
        std::uintptr_t aligned = (current + align - 1) & ~(align - 1);
        std::size_t padding = aligned - current;

        if (used_ + padding + size > capacity_) return nullptr;
        used_ += padding + size;
        return reinterpret_cast<void*>(aligned);
    }

    void reset() noexcept { used_ = 0; }
    [[nodiscard]] std::size_t used() const noexcept { return used_; }

private:
    std::unique_ptr<std::byte[]> memory_;
    std::size_t capacity_;
    std::size_t used_;
};

// Game loop pattern:
class GameLoop {
    FrameAllocator frame_alloc_{16 * 1024 * 1024};  // 16 MB per frame

    void run_frame() {
        frame_alloc_.reset();      // O(1) reset each frame
        // ... all per-frame allocations from frame_alloc_
        // ... no individual frees needed
    }
};
```

---

## Common Mistakes

### Mistake 1: Not implementing rebind correctly

STL containers may need to allocate different types (e.g., list nodes). Rebind allows this:

```cpp
// Rebind is automatically derived in C++11 via rebind template
// If your allocator has unusual template params, provide it explicitly:
template<typename T>
class MyAlloc {
    template<typename U>
    struct rebind { using other = MyAlloc<U>; };
};
```

### Mistake 2: Stateful allocator inequality causing UB

```cpp
// If two containers with unequal allocators are swapped:
// Elements must be moved/copied to the other allocator's memory
// If propagate_on_container_swap = false and allocators unequal:
// swap is undefined behaviour
```

---

## Performance Notes

- Pool allocator: O(1) allocation; zero fragmentation; reset is O(1)
- Stateless allocators: same overhead as `malloc`/`free`
- Aligned allocator: necessary for SIMD; `std::aligned_alloc` vs `_mm_malloc`
- Allocator state must be copied/moved with the container — propagation traits control this

---

## Interview Questions

**Q: What is an allocator in C++?**

A: An allocator is a policy object that controls how memory is acquired and released for STL containers. The default allocator uses `::operator new`/`::operator delete`. Custom allocators intercept all container allocations.

**Q: What is the difference between a stateless and stateful allocator?**

A: A stateless allocator has no member data — all instances are equivalent. A stateful allocator carries per-instance data (e.g., a pool pointer) — different instances may allocate from different pools.

**Q: Why might you use a pool allocator with a vector?**

A: To reduce `malloc` overhead, improve cache locality, eliminate fragmentation, or enable bulk deallocation (reset the pool instead of freeing individual elements).

---

## Summary

- Allocators customise memory acquisition for STL containers
- Stateless allocators: zero overhead, simplest to write
- Stateful allocators: carry pool/arena pointer; propagation traits control copy/move behaviour
- Pool allocators: O(1) alloc, O(1) bulk reset — valuable for game loops, request processing, parsers
- C++17 PMR (Chapter 12) is the modern preferred approach for most use cases

---

## Further Reading

- Pablo Halpern — *Allocator-Aware Library Fundamentals*
- cppreference.com — Allocator named requirement
- Howard Hinnant — Custom allocators talk (C++Now)
