# Chapter 23 — Threads

## Learning Objectives
- Launch, join, and detach threads correctly
- Use `std::jthread` (C++20) for automatic joining
- Pass data to and from threads safely
- Understand thread IDs and hardware concurrency

---

## Background

`std::thread` (C++11) wraps OS threads. The C++ threading model maps directly to pthreads on POSIX and Windows threads on Win32, with a uniform API. C++20 adds `std::jthread` — a joining thread that is RAII-correct and supports cooperative cancellation.

---

## std::thread Basics

```cpp
#include <thread>
#include <iostream>
#include <vector>
#include <numeric>
#include <stdexcept>

// Launch a thread:
std::thread t{[]{ std::cout << "hello from thread\n"; }};
t.join();    // wait for completion (or detach())

// Thread with arguments (copies/moves arguments):
void worker(int id, std::string name) {
    std::cout << "Thread " << id << ": " << name << "\n";
}

std::thread t2{worker, 1, "processor"};
t2.join();

// Pass by reference — MUST use std::ref:
int counter = 0;
std::thread t3{[](int& c) { ++c; }, std::ref(counter)};
t3.join();
// counter == 1

// Hardware concurrency hint:
unsigned int hw_threads = std::thread::hardware_concurrency();
std::cout << "Available threads: " << hw_threads << "\n";

// Thread ID:
std::thread::id main_id = std::this_thread::get_id();
```

### Thread must be joined or detached

```cpp
// WRONG: thread destructs without join/detach → std::terminate
{
    std::thread t{[]{ /* work */ }};
    // CRASH: t goes out of scope without join() or detach()
}

// CORRECT: join
{
    std::thread t{[]{ /* work */ }};
    t.join();
}

// CORRECT: detach (thread runs independently — you lose control)
{
    std::thread t{[]{ /* daemon work */ }};
    t.detach();  // thread runs until completion on its own
}
```

---

## std::jthread (C++20)

`std::jthread` automatically joins in its destructor — RAII thread. Also supports cooperative cancellation via `std::stop_token`.

```cpp
#include <thread>
#include <chrono>
#include <iostream>

// Auto-joining thread — no explicit join needed
{
    std::jthread t{[]{ 
        std::cout << "working\n"; 
    }};
}  // t.join() called automatically here

// Cooperative cancellation:
std::jthread worker{[](std::stop_token token) {
    while (!token.stop_requested()) {
        do_work();
        std::this_thread::sleep_for(std::chrono::milliseconds{10});
    }
    std::cout << "worker: stop requested, exiting\n";
}};

std::this_thread::sleep_for(std::chrono::seconds{1});
worker.request_stop();  // signals stop_token
// worker destructor joins — worker exits cleanly

// Stop callback:
std::stop_callback on_stop{worker.get_stop_token(), []{
    std::cout << "cleanup on stop\n";
}};
```

---

## Thread-Safe Data Sharing

The fundamental rule: **any shared mutable data accessed from multiple threads must be synchronised.** See Chapter 24 for mutexes.

```cpp
#include <thread>
#include <mutex>
#include <vector>
#include <numeric>

// Parallel sum — each thread works on its own partition
std::vector<long long> compute_partial_sums(
    const std::vector<int>& data, unsigned int n_threads) {

    std::vector<long long> partial_sums(n_threads, 0);
    std::vector<std::jthread> threads;

    std::size_t chunk = data.size() / n_threads;
    for (unsigned i = 0; i < n_threads; ++i) {
        std::size_t start = i * chunk;
        std::size_t end   = (i == n_threads - 1) ? data.size() : start + chunk;
        threads.emplace_back([&, i, start, end] {
            // Each thread writes to its own partial_sums[i] — no sharing
            partial_sums[i] = std::accumulate(
                data.begin() + start, data.begin() + end, 0LL);
        });
    }
    // jthreads join when vector is destroyed at end of scope
    return partial_sums;
}
```

---

## Thread Pool

```cpp
#include <thread>
#include <functional>
#include <queue>
#include <mutex>
#include <condition_variable>
#include <vector>
#include <future>
#include <stdexcept>

class ThreadPool {
public:
    explicit ThreadPool(std::size_t n_threads) {
        for (std::size_t i = 0; i < n_threads; ++i) {
            workers_.emplace_back([this] {
                while (true) {
                    std::function<void()> task;
                    {
                        std::unique_lock lock{mutex_};
                        cv_.wait(lock, [this] {
                            return stop_ || !tasks_.empty();
                        });
                        if (stop_ && tasks_.empty()) return;
                        task = std::move(tasks_.front());
                        tasks_.pop();
                    }
                    task();
                }
            });
        }
    }

    template<typename F, typename... Args>
    auto submit(F&& fn, Args&&... args)
        -> std::future<std::invoke_result_t<F, Args...>>
    {
        using R = std::invoke_result_t<F, Args...>;
        auto task = std::make_shared<std::packaged_task<R()>>(
            [fn = std::forward<F>(fn),
             ...args = std::forward<Args>(args)]() mutable {
                return fn(std::move(args)...);
            }
        );
        auto future = task->get_future();
        {
            std::lock_guard lock{mutex_};
            if (stop_) throw std::runtime_error{"pool is stopped"};
            tasks_.emplace([task]{ (*task)(); });
        }
        cv_.notify_one();
        return future;
    }

    ~ThreadPool() {
        { std::lock_guard lock{mutex_}; stop_ = true; }
        cv_.notify_all();
        for (auto& w : workers_) w.join();
    }

private:
    std::vector<std::thread>            workers_;
    std::queue<std::function<void()>>   tasks_;
    std::mutex                          mutex_;
    std::condition_variable             cv_;
    bool                                stop_ = false;
};

// Usage:
ThreadPool pool{4};
auto f1 = pool.submit([](int x) { return x * x; }, 5);
auto f2 = pool.submit([]{ return std::string{"done"}; });
std::cout << f1.get() << "\n";  // 25
std::cout << f2.get() << "\n";  // done
```

---

## Common Mistakes

### Mistake 1: Forgetting to join/detach

```cpp
void spawn_worker() {
    std::thread t{[]{ heavy_work(); }};
    // BUG: t destructs here → std::terminate()
    // FIX: t.join() or t.detach() or use std::jthread
}
```

### Mistake 2: Capturing local by reference in detached thread

```cpp
void bad_detach() {
    int local = 42;
    std::thread t{[&local]{ use(local); }};  // local may be destroyed!
    t.detach();
}  // local destroyed here; thread still running → dangling ref

// Fix: capture by value, or use shared_ptr
void safe_detach() {
    auto shared = std::make_shared<int>(42);
    std::thread t{[shared]{ use(*shared); }};  // shared_ptr extends lifetime
    t.detach();
}
```

### Mistake 3: Data race on shared mutable data

```cpp
int counter = 0;
std::thread t1{[&]{ for(int i=0;i<1000;++i) ++counter; }};
std::thread t2{[&]{ for(int i=0;i<1000;++i) ++counter; }};
t1.join(); t2.join();
// counter is UNDEFINED — data race (UB)
// Fix: use std::atomic<int> or mutex-protected increment
```

---

## Performance Notes

- Thread creation: ~10–100 µs (kernel call); use thread pools for fine-grained tasks
- `std::thread::hardware_concurrency()`: ideal thread count for CPU-bound work
- False sharing: threads updating nearby cache lines cause cache invalidation — pad to 64 bytes (see Chapter 38)
- `std::jthread`: same overhead as `std::thread`; stop_token adds ~1 atomic load per check

---

## Interview Questions

**Q: What is the difference between `std::thread` and `std::jthread`?**
A: `std::jthread` automatically joins in its destructor (RAII-correct) and provides cooperative cancellation via `std::stop_token`. `std::thread` terminates the program if destroyed without join/detach.

**Q: What is a data race?**
A: Two threads access the same memory location concurrently, at least one access is a write, and there is no synchronisation. Data races are undefined behaviour — the program may produce any result, including crashes, corruption, or appearing to work correctly.

**Q: How do you pass data to a thread by reference?**
A: Use `std::ref()` wrapper. Thread arguments are moved/copied by default. `std::ref(x)` passes a `reference_wrapper` that the thread function receives as a reference.

---

## Summary
- `std::thread`: manual join/detach required; destructor terminates without it
- `std::jthread` (C++20): auto-join + cooperative cancellation via `std::stop_token`
- All shared mutable data must be synchronised (mutex, atomic, or message passing)
- Use `std::ref()` to pass arguments by reference to threads
- Thread pools amortise creation cost for fine-grained tasks
- `hardware_concurrency()`: number of hardware threads available
