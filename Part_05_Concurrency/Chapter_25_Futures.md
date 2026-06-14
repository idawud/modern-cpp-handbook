# Chapter 25 — Futures and Promises

## Learning Objectives
- Use `std::future`, `std::promise`, and `std::packaged_task`
- Apply `std::async` for simple async tasks
- Compose futures and handle exceptions across threads
- Understand shared futures

---

## Background

Futures and promises decouple producers (which compute values) from consumers (which use values), communicating across threads without manual mutex management.

```
Producer thread                Consumer thread
     │                               │
std::promise<T>             std::future<T>
     │ set_value(T)                  │
     └──── shared state ────────────►│ get() — blocks until ready
```

---

## std::promise and std::future

```cpp
#include <future>
#include <thread>
#include <stdexcept>

// Producer sets the value:
std::promise<int> promise;
std::future<int>  future = promise.get_future();

std::thread producer{[p = std::move(promise)]() mutable {
    try {
        int result = compute_heavy_result();
        p.set_value(result);
    } catch (...) {
        p.set_exception(std::current_exception());  // propagate exception
    }
}};

// Consumer blocks until value is ready:
try {
    int result = future.get();  // blocks; rethrows if producer threw
    std::cout << "Result: " << result << "\n";
} catch (const std::exception& e) {
    std::cerr << "Error: " << e.what() << "\n";
}

producer.join();
```

---

## std::async — Simple Async Execution

```cpp
#include <future>
#include <numeric>
#include <vector>

// std::async: launch asynchronously and get a future
std::future<int> f = std::async(std::launch::async, []() {
    return 42;
});

// Do other work here...
int result = f.get();  // wait and get result

// Parallel computation example:
std::vector<int> data(10'000'000);
std::iota(data.begin(), data.end(), 0);

// Split into two halves:
auto half = data.size() / 2;
auto f1 = std::async(std::launch::async, [&]{
    return std::accumulate(data.begin(), data.begin() + half, 0LL);
});
auto f2 = std::async(std::launch::async, [&]{
    return std::accumulate(data.begin() + half, data.end(), 0LL);
});

long long total = f1.get() + f2.get();

// Launch policies:
std::async(std::launch::async,  fn);  // always new thread
std::async(std::launch::deferred, fn);// lazy: runs when .get() called
std::async(fn);                        // either (implementation choice — avoid)
```

---

## std::packaged_task

`std::packaged_task<R(Args...)>` wraps a callable and connects it to a future. It provides a future, but you control when and how the callable is invoked.

```cpp
#include <future>
#include <thread>

// Wrap a function call:
std::packaged_task<int(int, int)> task{[](int a, int b) {
    return a + b;
}};

std::future<int> result = task.get_future();

// Run on another thread:
std::thread t{std::move(task), 10, 32};  // calls task(10, 32)
t.join();

std::cout << result.get() << "\n";  // 42

// Or run on this thread:
std::packaged_task<std::string()> task2{[]{ return std::string{"hello"}; }};
auto fut2 = task2.get_future();
task2();  // run synchronously
std::cout << fut2.get() << "\n";  // "hello"
```

---

## Shared Futures

`std::shared_future` allows multiple threads to wait on the same result:

```cpp
#include <future>
#include <thread>
#include <vector>

std::promise<int> p;
std::shared_future<int> sf = p.get_future().share();

// Multiple threads wait on the same result:
std::vector<std::jthread> waiters;
for (int i = 0; i < 4; ++i) {
    waiters.emplace_back([sf, i]{
        int val = sf.get();  // all 4 threads unblock simultaneously
        std::cout << "Thread " << i << " got: " << val << "\n";
    });
}

p.set_value(100);  // all 4 threads receive 100
```

---

## Exception Propagation Across Threads

```cpp
#include <future>
#include <stdexcept>

auto future = std::async(std::launch::async, []() -> int {
    throw std::runtime_error{"async operation failed"};
    return 0;
});

try {
    int result = future.get();  // rethrows the exception here
} catch (const std::runtime_error& e) {
    std::cerr << "Caught: " << e.what() << "\n";  // async operation failed
}
```

---

## Practical Example: Parallel Pipeline

```cpp
#include <future>
#include <string>
#include <vector>

// Stage 1: fetch
std::string fetch_data(const std::string& url);
// Stage 2: parse
std::vector<Record> parse(const std::string& raw);
// Stage 3: validate
std::vector<Record> validate(std::vector<Record> records);

// Pipeline with futures:
auto raw_future    = std::async(std::launch::async, fetch_data, "https://api.example.com");
auto parsed_future = std::async(std::launch::async, [&]{
    return parse(raw_future.get());     // waits for fetch
});
auto valid_future  = std::async(std::launch::async, [&]{
    return validate(parsed_future.get()); // waits for parse
});

auto results = valid_future.get();
```

---

## Interview Questions

**Q: What is the difference between `std::promise`, `std::future`, and `std::packaged_task`?**
A: `std::promise` is the write end — set_value or set_exception. `std::future` is the read end — get() blocks until value is available. `std::packaged_task` wraps a callable, provides a future, and lets you control when to invoke the callable.

**Q: What does `std::async` with `launch::deferred` do?**
A: The task runs lazily — on the calling thread when `.get()` is called. This is sequential execution, not async. It's useful for lazy evaluation patterns.

**Q: What is a `shared_future`?**
A: A future that can be copied and `.get()`'d from multiple threads. Regular `std::future` can only be get()'d once.

---

## Summary
- `promise<T>` + `future<T>`: one-shot channel between producer and consumer
- `std::async(launch::async, fn)`: simplest way to run fn asynchronously
- `packaged_task`: decouple callable wrapping from execution scheduling
- `shared_future`: broadcast one result to multiple consumers
- Exceptions propagate through future.get() — works across thread boundaries
- Avoid default launch policy (`std::async(fn)`) — behaviour is unspecified
