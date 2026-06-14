# Chapter 27 — The C++ Memory Model

## Learning Objectives
- Understand the C++11 memory model and why it exists
- Understand sequenced-before, synchronises-with, happens-before
- Identify data races vs well-defined concurrent access
- Apply the memory model to reason about correctness

---

## Background

Before C++11, C++ had no memory model. Multi-threaded code relied on platform-specific behaviour. C++11 introduced a formal memory model that defines exactly what threads can observe — enabling portable concurrent code and enabling compiler/hardware optimisations to remain correct.

---

## Key Relations

```
sequenced-before:
  Within a single thread, evaluation A is sequenced before B if A completes before B starts.
  int x = a() + b();  // a() and b() are unsequenced (UB if they share state and one writes)

synchronises-with:
  An acquire operation on atomic A synchronises-with a release operation on the same A
  that stored the value it loaded.

happens-before:
  A happens-before B if:
    - A is sequenced-before B (same thread), OR
    - A synchronises-with B (across threads), OR
    - A happens-before X and X happens-before B (transitivity)

Data race:
  Two evaluations where:
  - at least one modifies a memory location
  - neither happens-before the other
  Result: UNDEFINED BEHAVIOUR
```

---

## Practical Memory Model Rules

```cpp
#include <atomic>

// RULE 1: Concurrent access to non-atomic objects = UB if any write involved
int shared = 0;
// Thread 1: shared = 1;     // write
// Thread 2: int x = shared; // read — DATA RACE (UB)

// RULE 2: Atomic operations are always safe (but ordering matters for correctness)
std::atomic<int> atom{0};
// Thread 1: atom.store(1, relaxed);   // safe
// Thread 2: int x = atom.load(relaxed); // safe — may or may not see 1

// RULE 3: release-acquire establishes happens-before
std::atomic<bool> flag{false};
int data = 0;
// Thread 1: data = 42; flag.store(true, release);
// Thread 2: while (!flag.load(acquire)); use(data);
// Thread 2 is GUARANTEED to see data == 42

// RULE 4: Happens-before is transitive
// If A hb→ B and B hb→ C, then A hb→ C
// This allows chaining synchronisation across multiple atomics
```

---

## Fences

`std::atomic_thread_fence` provides ordering without tying it to a specific atomic operation:

```cpp
#include <atomic>

std::atomic<bool> ready{false};
int payload = 0;

// Producer:
payload = 42;
std::atomic_thread_fence(std::memory_order_release);  // all prior stores complete
ready.store(true, std::memory_order_relaxed);

// Consumer:
while (!ready.load(std::memory_order_relaxed)) {}
std::atomic_thread_fence(std::memory_order_acquire);  // all subsequent loads see the stores
int val = payload;  // sees 42
```

---

## Volatile ≠ Thread-Safe

`volatile` is NOT an atomics replacement. It prevents the compiler from caching reads/writes to the variable, but provides no memory ordering guarantees and no atomicity.

```cpp
volatile int flag = 0;  // WRONG for thread synchronisation
// - No atomic guarantee: store/load may not be indivisible on all architectures
// - No memory ordering: compiler/CPU may reorder around volatile
// - Use std::atomic<int> instead

// volatile IS correct for:
// - Memory-mapped hardware registers
// - setjmp/longjmp-related variables
// - Signal handlers (combined with sig_atomic_t)
```

---

## Interview Questions

**Q: What is a data race in C++?**
A: Two evaluations in different threads where at least one modifies a memory location and neither happens-before the other. Data races produce undefined behaviour — the program may produce any result, crash, or appear correct while being subtly wrong.

**Q: Why is `volatile` insufficient for threading?**
A: `volatile` prevents compiler caching of reads/writes but provides no atomicity (operation may not be indivisible) and no memory ordering (CPU may reorder operations). `std::atomic` provides both.

**Q: What does "happens-before" mean?**
A: A formal relation between evaluations. If A happens-before B, then the effects of A are visible to B. Established by sequenced-before (same thread order) and synchronises-with (atomic acquire-release pairs) relationships.

---

## Summary
- C++ memory model defines what threads can observe — replacing platform-specific rules
- Data race = UB; always synchronise shared mutable state
- happens-before = sequenced-before + synchronises-with + transitivity
- `volatile` is NOT for threading — use `std::atomic`
- Fences decouple ordering from specific atomic variables
