# Chapter 28 — Coroutines (C++20)

## Learning Objectives
- Understand coroutine mechanics: suspend, resume, destroy
- Use `co_await`, `co_yield`, `co_return`
- Write generators and async tasks
- Understand the promise_type protocol

---

## Background

C++20 coroutines are stackless, suspendable functions. Unlike threads (which have their own stack and OS scheduling), coroutines share a thread and yield control explicitly. They enable:

- **Generators**: lazily produce a sequence of values
- **Async tasks**: write asynchronous code in synchronous style
- **Coroutine pipelines**: composable lazy processing chains

---

## Coroutine Keywords

```cpp
// co_return: return from a coroutine (terminates it)
// co_yield:  suspend and produce a value to the caller
// co_await:  suspend and wait for another operation to complete

// A function is a coroutine if its body contains ANY of these
```

---

## The Promise Type Protocol

Every coroutine type requires an associated `promise_type`. The compiler uses it to control coroutine behaviour:

```cpp
struct MyPromise {
    // Called to create the coroutine's return object:
    MyCoroutine get_return_object();

    // Called at the start: suspend immediately or proceed?
    std::suspend_always  initial_suspend();   // suspend on entry
    std::suspend_never   initial_suspend();   // run immediately

    // Called at the end: suspend or destroy?
    std::suspend_always  final_suspend() noexcept;

    // Called on co_return val:
    void return_value(T val);
    void return_void();

    // Called on co_yield val:
    std::suspend_always yield_value(T val);

    // Exception handling:
    void unhandled_exception();
};
```

---

## Generator Pattern

```cpp
#include <coroutine>
#include <optional>
#include <stdexcept>

template<typename T>
class Generator {
public:
    struct promise_type {
        std::optional<T> current_value;

        Generator get_return_object() {
            return Generator{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        std::suspend_always initial_suspend() { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        std::suspend_always yield_value(T val) {
            current_value = std::move(val);
            return {};
        }
        void return_void() {}
        void unhandled_exception() { std::rethrow_exception(std::current_exception()); }
    };

    using Handle = std::coroutine_handle<promise_type>;

    explicit Generator(Handle h) : handle_{h} {}
    ~Generator() { if (handle_) handle_.destroy(); }

    Generator(const Generator&) = delete;
    Generator(Generator&& o) noexcept : handle_{std::exchange(o.handle_, {})} {}

    // Iterator support:
    struct Sentinel {};
    struct Iterator {
        Handle handle;
        bool operator==(Sentinel) const { return handle.done(); }
        T operator*() const { return *handle.promise().current_value; }
        Iterator& operator++() { handle.resume(); return *this; }
    };

    Iterator begin() { handle_.resume(); return Iterator{handle_}; }
    Sentinel end()   { return {}; }

private:
    Handle handle_;
};

// Usage — write as if sequential, executes lazily:
Generator<int> fibonacci() {
    int a = 0, b = 1;
    while (true) {
        co_yield a;
        auto next = a + b;
        a = b;
        b = next;
    }
}

Generator<int> range(int start, int end, int step = 1) {
    for (int i = start; i < end; i += step) {
        co_yield i;
    }
}

// Range-based for works with generators:
for (int n : range(0, 10, 2)) {
    std::cout << n << " ";  // 0 2 4 6 8
}

// Take first 10 Fibonacci numbers:
int count = 0;
for (int f : fibonacci()) {
    if (count++ == 10) break;
    std::cout << f << " ";  // 0 1 1 2 3 5 8 13 21 34
}
```

---

## Async Task Pattern

```cpp
#include <coroutine>
#include <functional>
#include <variant>
#include <stdexcept>

// Simple Task<T>: a coroutine that produces one value asynchronously
template<typename T>
class Task {
public:
    struct promise_type {
        std::variant<std::monostate, T, std::exception_ptr> result;
        std::coroutine_handle<> continuation;

        Task get_return_object() {
            return Task{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        std::suspend_never  initial_suspend() { return {}; }
        std::suspend_always final_suspend() noexcept {
            if (continuation) continuation.resume();
            return {};
        }
        void return_value(T val) { result.template emplace<T>(std::move(val)); }
        void unhandled_exception() {
            result.template emplace<std::exception_ptr>(std::current_exception());
        }
    };

    using Handle = std::coroutine_handle<promise_type>;

    explicit Task(Handle h) : handle_{h} {}
    ~Task() { if (handle_) handle_.destroy(); }
    Task(const Task&) = delete;
    Task(Task&& o) noexcept : handle_{std::exchange(o.handle_, {})} {}

    // co_await support:
    bool await_ready() const noexcept { return handle_.done(); }
    void await_suspend(std::coroutine_handle<> caller) noexcept {
        handle_.promise().continuation = caller;
    }
    T await_resume() {
        if (auto* ex = std::get_if<std::exception_ptr>(&handle_.promise().result)) {
            std::rethrow_exception(*ex);
        }
        return std::move(std::get<T>(handle_.promise().result));
    }

    T get() {
        while (!handle_.done()) handle_.resume();
        return await_resume();
    }

private:
    Handle handle_;
};

// Example: async computations chained with co_await
Task<int> compute_a() {
    co_return 21;
}

Task<int> compute_b() {
    co_return 21;
}

Task<int> compute_total() {
    int a = co_await compute_a();  // suspends until a is ready
    int b = co_await compute_b();  // suspends until b is ready
    co_return a + b;
}

int result = compute_total().get();  // 42
```

---

## co_await Mechanics

```cpp
// co_await expr requires 'expr' to be an awaitable:
// An awaitable has:
//   bool await_ready()       — can we skip suspension?
//   void await_suspend(handle) — called on suspension; receives caller's handle
//   T    await_resume()      — called on resume; produces the result of co_await

// std::suspend_always:
//   await_ready():   return false (always suspend)
//   await_suspend(): no-op
//   await_resume():  no-op

// std::suspend_never:
//   await_ready():   return true (never suspend)
//   await_suspend(): unreachable
//   await_resume():  no-op

// Coroutine frame:
// Each coroutine has a heap-allocated frame containing:
//   - Promise object
//   - Local variables
//   - Suspension point
//   - Return-to handle
```

---

## Generator with Filtering (Lazy Pipeline)

```cpp
Generator<int> filter(Generator<int> src, std::function<bool(int)> pred) {
    for (int val : src) {
        if (pred(val)) co_yield val;
    }
}

Generator<int> transform(Generator<int> src, std::function<int(int)> fn) {
    for (int val : src) {
        co_yield fn(val);
    }
}

// Compose:
auto evens   = filter(range(0, 100), [](int x){ return x % 2 == 0; });
auto doubled = transform(std::move(evens), [](int x){ return x * 2; });

for (int val : doubled) {
    std::cout << val << " ";  // 0 4 8 12 ... (evens doubled)
}
```

---

## Common Mistakes

### Mistake 1: co_await on a coroutine that completed synchronously

```cpp
// If initial_suspend returns suspend_never, the coroutine may complete
// before the first co_await — the handle is already done
// Always check handle.done() or use suspend_always initial_suspend for tasks
```

### Mistake 2: Generator frame lifetime

```cpp
// Generator frame lives until the Generator object is destroyed or coroutine completes
// Storing a Generator by reference and using it after the owner destroys it = UB
auto get_generator() {
    return range(0, 10);  // OK: Generator returned by value, frame owned by caller
}

Generator<int>* ptr = nullptr;
{
    auto g = range(0, 10);
    ptr = &g;
}  // g destroyed — frame destroyed
for (int x : *ptr) { /* UB */ }
```

---

## Performance Notes

- Coroutine frame: one heap allocation per coroutine (may be optimised away by compiler in some cases)
- Suspension: ~nanoseconds — much cheaper than thread context switch (~microseconds)
- `co_await`: potential heap allocation if the awaitable stores a continuation
- Generators: lazy — only compute what you iterate; no intermediate allocation
- C++23: `std::generator<T>` — standard generator type (no need to roll your own)

---

## Interview Questions

**Q: What is the difference between a coroutine and a thread?**
A: A thread has its own stack and is scheduled by the OS. A coroutine is stackless — it runs on the caller's thread and suspends by saving minimal state to a heap-allocated frame. Coroutines are cooperative (explicit yield) vs threads (preemptive). Coroutines are much cheaper to create and switch between.

**Q: What are the three coroutine keywords in C++20?**
A: `co_return` (terminate coroutine and return a value), `co_yield` (suspend and produce a value), `co_await` (suspend and wait for another operation).

**Q: What is a promise_type?**
A: The customisation point for coroutine behaviour. Each coroutine return type must have an associated `promise_type` with specific members (`get_return_object`, `initial_suspend`, `final_suspend`, `return_value`/`return_void`, `unhandled_exception`). The compiler generates calls to these.

---

## Summary
- Coroutines: stackless, resumable functions — `co_return`, `co_yield`, `co_await`
- `promise_type`: controls initial suspend, final suspend, value delivery, exception handling
- Generator: uses `co_yield` to lazily produce sequences — zero intermediate allocation
- Task: async operation that can be co_awaited by other coroutines
- Awaitable protocol: `await_ready()`, `await_suspend()`, `await_resume()`
- C++23: `std::generator<T>` is the standard generator implementation
- Use an async framework (ASIO, libunifex, stdexec) for production async coroutines

---

## Further Reading
- cppreference.com — Coroutines
- Lewis Baker — *Understanding C++ Coroutines* (series)
- Dietmar Kühl — *Coroutines: Under the covers*
- C++23 `std::generator` — P2502
