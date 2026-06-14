# Chapter 26 — Atomics

## Learning Objectives
- Use `std::atomic<T>` for lock-free shared state
- Understand memory orders: relaxed, acquire, release, seq_cst
- Implement common lock-free patterns
- Recognise when atomics are insufficient

---

## Background

`std::atomic<T>` guarantees indivisible read-modify-write operations. No other thread can observe a partial update. Crucially, atomics also provide **memory ordering** guarantees that control how other memory operations are ordered around the atomic operation.

---

## Basic Atomic Operations

```cpp
#include <atomic>
#include <thread>

std::atomic<int> counter{0};

// All operations are atomic (indivisible):
counter.store(0);                    // write
int val = counter.load();            // read
int old = counter.exchange(42);      // write, return old value
counter.fetch_add(1);                // read-modify-write
counter.fetch_sub(1);
counter += 1;                        // same as fetch_add(1)
++counter;                           // pre-increment

// Compare-exchange: the heart of lock-free algorithms
int expected = 5;
bool swapped = counter.compare_exchange_strong(expected, 10);
// If counter == expected: counter = 10, return true
// If counter != expected: expected = counter, return false

// Weak version: may spuriously fail (use in loops):
while (!counter.compare_exchange_weak(expected, expected + 1)) {
    // expected updated to current value on failure
}

// Atomic<bool>:
std::atomic<bool> flag{false};
flag.store(true);
if (flag.load()) { /* ... */ }
flag = false;  // same as store

// Atomic<T*>:
std::atomic<Node*> head{nullptr};
head.store(new_node);
Node* top = head.load();
head.compare_exchange_strong(top, top->next);
```

---

## Atomic Memory Orders

Memory order specifies what guarantees the atomic operation provides about other (non-atomic) memory operations around it.

```
Weakest                                                    Strongest
relaxed ──► consume ──► acquire/release ──► acq_rel ──► seq_cst
  (no ordering)              (one-way fence)          (total global order)
```

### `memory_order_relaxed`

No ordering guarantees — only atomicity. Cheapest option.

```cpp
// Suitable for: counters where only the final value matters
std::atomic<int> hit_count{0};
void record_hit() {
    hit_count.fetch_add(1, std::memory_order_relaxed);
    // No need for ordering around the counter itself
}
```

### `memory_order_release` / `memory_order_acquire`

The fundamental synchronisation pair: establishes a happens-before relationship.

```
Thread 1:                           Thread 2:
  data = compute_result()             if (ready.load(acquire)) {
  ready.store(true, release)            use(data);  // SAFE: sees data
                                      }
```

```cpp
#include <atomic>

std::atomic<bool> ready{false};
int data = 0;

// Producer thread:
data = 42;                              // non-atomic write
ready.store(true, std::memory_order_release);  // "publishes" data

// Consumer thread:
while (!ready.load(std::memory_order_acquire)) {}  // spin wait
std::cout << data << "\n";             // guaranteed to see 42
```

### `memory_order_seq_cst` (default)

Sequential consistency: a total global order of all seq_cst operations. All threads agree on the order. Strongest and most expensive — generates full memory fence on most architectures.

```cpp
// Default: all operations are seq_cst unless specified
counter.fetch_add(1);                              // seq_cst
counter.fetch_add(1, std::memory_order_seq_cst);  // explicit
```

### Memory order quick reference

| Order | When to use |
|---|---|
| `relaxed` | Statistics counters, non-coordinating flags |
| `release` | Store that "publishes" data to another thread |
| `acquire` | Load that "receives" data published by another thread |
| `acq_rel` | Read-modify-write that both publishes and receives (CAS in loop) |
| `seq_cst` | When you need a total global order across multiple atomics |

---

## Lock-Free Patterns

### Spinlock

```cpp
#include <atomic>

class Spinlock {
    std::atomic_flag flag_ = ATOMIC_FLAG_INIT;
public:
    void lock() noexcept {
        while (flag_.test_and_set(std::memory_order_acquire)) {
            // Hint CPU to yield (prevents pipeline thrashing)
#if defined(__x86_64__)
            __builtin_ia32_pause();
#elif defined(__aarch64__)
            asm volatile("yield");
#endif
        }
    }
    void unlock() noexcept {
        flag_.clear(std::memory_order_release);
    }
};
```

### Lock-free stack

```cpp
#include <atomic>
#include <memory>

template<typename T>
class LockFreeStack {
    struct Node {
        T value;
        Node* next;
        explicit Node(T v, Node* n) : value(std::move(v)), next(n) {}
    };

    std::atomic<Node*> head_{nullptr};

public:
    void push(T val) {
        Node* new_node = new Node{std::move(val), head_.load(std::memory_order_relaxed)};
        while (!head_.compare_exchange_weak(
            new_node->next, new_node,
            std::memory_order_release,
            std::memory_order_relaxed)) {}
    }

    std::optional<T> pop() {
        Node* old_head = head_.load(std::memory_order_acquire);
        while (old_head &&
               !head_.compare_exchange_weak(
                   old_head, old_head->next,
                   std::memory_order_release,
                   std::memory_order_acquire)) {}
        if (!old_head) return std::nullopt;
        T val = std::move(old_head->value);
        delete old_head;  // NOTE: ABA problem in real code — use hazard pointers
        return val;
    }
};
```

---

## Common Mistakes

### Mistake 1: Using `relaxed` for synchronisation

```cpp
// BUG: relaxed provides no happens-before — consumer may not see data
std::atomic<bool> ready{false};
int data = 0;
// producer: data = 42; ready.store(true, relaxed);
// consumer: if (ready.load(relaxed)) use(data);  // UB: data may be 0
```

### Mistake 2: Thinking atomic<T> is free

```cpp
// atomic<T> on a contended cache line causes cache-line bouncing:
// Thread 1 writes → invalidates Thread 2's cache line → Thread 2 stalls
// Use per-thread counters + merge for statistics
```

### Mistake 3: Race on non-atomic side data with atomic flag

```cpp
// Atomic flag but non-atomic data still has a race:
std::atomic<bool> has_value{false};
std::string value;   // NOT atomic

// Thread 1: value = "hello"; has_value.store(true, relaxed);  // BUG
// Thread 2: if (has_value.load(relaxed)) use(value);  // UB
// Fix: use release/acquire for has_value
```

---

## Performance Notes

- `relaxed` → `acquire/release`: 1–3 ns difference on modern CPUs (no full fence)
- `seq_cst` on x86: free (x86 has TSO — seq_cst stores need MFENCE or XCHG)
- `seq_cst` on ARM: expensive (requires DMB SY — full memory barrier)
- Avoid false sharing: pad atomics to cache line size (64 bytes): `alignas(64) std::atomic<int>`
- `std::atomic_ref<T>` (C++20): apply atomic ops to non-atomic object

---

## Interview Questions

**Q: What is the difference between `memory_order_relaxed` and `memory_order_seq_cst`?**
A: `relaxed` provides only atomicity — no ordering guarantees. Other memory ops may be reordered around it. `seq_cst` provides a total global order — all threads see all seq_cst operations in the same order. Most expensive.

**Q: What is the acquire-release memory model?**
A: A store with `release` "publishes" all preceding writes to any thread that does an `acquire` load and sees the stored value. This establishes a happens-before: everything before the release is visible after the acquire.

**Q: What is `compare_exchange_strong` vs `compare_exchange_weak`?**
A: `weak` may spuriously fail even when the expected value matches — use in a loop. `strong` never spuriously fails. `weak` may be faster on some architectures (allows using LL/SC instructions directly). Use `weak` in CAS loops, `strong` when you don't retry.

---

## Summary
- `std::atomic<T>`: indivisible read/write/RMW operations on T
- Default memory order is `seq_cst` — correct but potentially slower than needed
- `release/acquire` pair: cheapest correct synchronisation across threads
- `relaxed`: only for statistics/non-coordinating flags
- Lock-free structures use CAS (`compare_exchange_weak`) loops
- Pad atomic variables to cache line to avoid false sharing
