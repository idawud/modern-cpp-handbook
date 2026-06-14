# Appendix C — Interview Questions

A comprehensive collection of C++ interview questions for senior engineers, organised by topic.

---

## Core Language

**Q: What is the difference between `T`, `T&`, `T&&`, and `const T&` as function parameters?**

A: `T` — pass by value; copy or move constructed at call site. `T&` — non-const lvalue reference; caller's object may be modified. `const T&` — const lvalue reference; no copy, no modification; binds to rvalues and lvalues. `T&&` — either rvalue reference (if T is not deduced) or forwarding reference (if T is deduced template parameter).

---

**Q: What is undefined behaviour and why is it dangerous beyond just crashes?**

A: UB means the standard places no requirements on program behaviour. The compiler is permitted to assume UB never occurs and optimise accordingly — this may silently remove bounds checks, overflow guards, or security checks. UB may produce wrong results without crashing, or work in debug and crash in release.

---

**Q: What is the difference between `static_cast`, `reinterpret_cast`, `dynamic_cast`, and `const_cast`?**

A: `static_cast` — compile-time checked conversion (numeric, up/down inheritance, void*); `reinterpret_cast` — raw bit reinterpretation (pointer aliasing); `dynamic_cast` — runtime RTTI-checked downcast, returns nullptr or throws; `const_cast` — add/remove const/volatile only.

---

**Q: What is NRVO and why should you not `std::move` on a return statement?**

A: Named Return Value Optimisation — the compiler constructs the return value directly in the caller's storage, eliminating copy and move. `return std::move(x)` produces an xvalue, which disables NRVO, causing a move construction that is strictly slower than zero construction.

---

**Q: What are value categories in C++?**

A: Every expression has a value category: lvalue (has identity, not movable by default), prvalue (no identity, temporary, movable), xvalue (has identity but declared movable via `std::move`). glvalue = lvalue | xvalue; rvalue = prvalue | xvalue.

---

## Memory and Ownership

**Q: What is RAII? Give a concrete example.**

A: Resource Acquisition Is Initialisation — resources are acquired in constructors and released in destructors. Since C++ guarantees destructor calls on scope exit (including exceptions), resources are always released. Example: `std::lock_guard` acquires a mutex on construction, releases on destruction — even if an exception is thrown inside the critical section.

---

**Q: What is the difference between `unique_ptr` and `shared_ptr`?**

A: `unique_ptr` — single owner, non-copyable, movable, zero overhead vs raw pointer. `shared_ptr` — shared ownership via reference count in a control block; copying increments the count (atomic operation); object destroyed when count reaches zero.

---

**Q: Why does `make_shared` outperform `shared_ptr(new T)`?**

A: `make_shared` performs a single allocation for both the control block and the T object. `shared_ptr(new T)` performs two separate allocations. Single allocation is more cache-friendly, halves allocator overhead, and is exception-safe in expression contexts.

---

**Q: What is the Rule of Five and when does it apply?**

A: If your class directly manages a resource (raw pointer, file handle) and you define any of: destructor, copy constructor, copy assignment, move constructor, move assignment — you must define all five. Otherwise the compiler may generate incorrect defaults for the omitted ones.

---

**Q: What is the Rule of Zero?**

A: If all data members manage their own resources via RAII types (smart pointers, strings, vectors), declare none of the six special member functions. The compiler generates all of them correctly based on the member types.

---

**Q: What is PMR and why is it useful?**

A: Polymorphic Memory Resources (C++17) — a `memory_resource` interface with a runtime-polymorphic pointer. All `std::pmr::vector<T>` are the same type regardless of backing allocator. Enables arena/pool allocators with the full STL without type proliferation.

---

## Generic Programming

**Q: What is SFINAE?**

A: Substitution Failure Is Not An Error — when template argument substitution produces an invalid type or expression in the immediate context, the overload is silently removed from the candidate set instead of producing a compile error. Enables compile-time conditional dispatch. C++20 Concepts provide the same capability with better ergonomics and error messages.

---

**Q: What is a forwarding reference and how does it differ from an rvalue reference?**

A: `T&&` where T is a deduced template parameter is a forwarding reference — it can bind to both lvalues (T deduced as `U&`) and rvalues (T deduced as `U`). `T&&` where T is fixed is an rvalue reference — binds only to rvalues. Use `std::forward<T>` to preserve the original value category.

---

**Q: What is CRTP and what problem does it solve?**

A: Curiously Recurring Template Pattern — `class D : public Base<D>`. The base class knows the exact derived type at compile time via `static_cast<const D*>(this)`, enabling static polymorphism (compile-time dispatch) with zero virtual overhead. C++20 Concepts are often cleaner for constraint-only use cases.

---

**Q: What are Concepts (C++20) and how do they improve on SFINAE?**

A: Concepts are named, composable boolean predicates on template parameters. They produce clear, readable error messages (constraint violated), support subsumption for overload ranking, and are composable with `&&` and `||`. SFINAE requires cryptic `enable_if` chains and produces incomprehensible error messages.

---

## Concurrency

**Q: What is a data race?**

A: Two evaluations in different threads where at least one is a write to a memory location and there is no happens-before relationship between them. Data races are undefined behaviour — the program may produce any result.

---

**Q: What are the C++ memory orders and when would you use each?**

A: `relaxed` — only atomicity, no ordering (use for independent counters); `acquire` — all subsequent reads see stores done before the corresponding release; `release` — all preceding stores are visible to threads that acquire; `acq_rel` — both acquire and release (for CAS loops); `seq_cst` — total global order of all seq_cst operations (use when multiple atomics must be seen in the same order by all threads).

---

**Q: What is `std::jthread` and how does it differ from `std::thread`?**

A: `std::jthread` automatically joins in its destructor (RAII) — `std::thread` terminates the program if destroyed without join/detach. `std::jthread` also supports cooperative cancellation via `std::stop_token`.

---

**Q: What is false sharing?**

A: Two threads writing to different variables that happen to reside on the same CPU cache line (64 bytes). Every write by one thread invalidates the other thread's cached copy of the line — causing cache-line ping-pong at 200+ cycle cost per operation. Fix by padding structures to 64 bytes with `alignas(64)`.

---

**Q: What is the difference between a mutex and an atomic?**

A: An atomic provides indivisible read/write/RMW on a single variable with memory ordering guarantees. A mutex provides mutual exclusion for a critical section — any code within, accessing any variables. Use atomics for single-variable coordination; mutex for protecting multi-variable invariants.

---

## Performance

**Q: What is cache locality and why does it matter?**

A: Modern CPUs access memory through cache lines (64 bytes). Cache miss penalty: L1 = 4 cycles, DRAM = 200 cycles. Cache-local code accesses memory sequentially or within small areas. Cache-hostile code: pointer-chasing (linked lists, trees), random access patterns, large struct padding wasting cache lines.

---

**Q: When should you use `std::vector` vs `std::map`?**

A: Default: `std::vector`. It is contiguous (cache-friendly), O(1) random access, O(1) amortised push_back. Use `std::map` when: sorted iteration required, O(log n) lookup by key, frequent insertion/deletion in middle. For O(1) lookup: `std::unordered_map` — but benchmark first; vector + linear search is faster for n < ~50 due to cache effects.

---

**Q: What is LTO and what benefit does it provide?**

A: Link-Time Optimisation — the compiler performs cross-translation-unit optimisation at link time. Functions in different .cpp files can be inlined into each other. Typical benefit: 5–20% performance improvement for programs with many small cross-TU functions.

---

## Design and Production

**Q: What is type erasure? Give an example.**

A: Type erasure removes static type information and stores any type satisfying an interface at runtime. `std::function<void()>` holds any void() callable (lambda, function pointer, functor) — the caller doesn't know the underlying type. Implemented via virtual dispatch on an internal base class (Concept + Model pattern).

---

**Q: What is the PIMPL idiom and why is it used?**

A: Pointer to Implementation — the public class holds a `unique_ptr` to a forward-declared implementation struct. All private data lives in the .cpp file. Benefits: ABI stability (adding members to Impl doesn't change the public class's size), compilation firewall (changing Impl doesn't recompile users of the header).

---

**Q: What is ABI stability and what changes break it?**

A: ABI (Application Binary Interface) is the binary contract between compiled code: symbol names, calling conventions, object layout, vtable layout. Changes that break ABI: adding/removing/reordering data members, adding virtual functions, changing base classes. ABI-safe: adding non-virtual member functions, adding type aliases.

---

**Q: How do you implement a plugin system in C++?**

A: Use `dlopen`/`dlsym` (POSIX) or `LoadLibrary`/`GetProcAddress` (Windows). Export entry points with `extern "C"` linkage (no name mangling). Include an API version check. Use `RTLD_LOCAL` to isolate plugin symbols. Provide factory functions (`create_plugin`/`destroy_plugin`) as the stable boundary.

---

**Q: What are sanitizers and which do you run in CI?**

A: Compiler instrumentation tools that insert runtime checks. ASan (AddressSanitizer): memory safety — use-after-free, buffer overflow. UBSan: undefined behaviour — integer overflow, null dereference. TSan: data races. Run ASan+UBSan on every PR. TSan in a separate CI job (cannot combine with ASan).
