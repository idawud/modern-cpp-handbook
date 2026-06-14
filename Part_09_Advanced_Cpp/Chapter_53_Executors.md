# Chapter 53 — Executors and Execution Policies

## Learning Objectives
- Understand the executor model and its motivation
- Use `std::execution` policies for parallel algorithms
- Understand P2300 (C++26 `std::execution`)
- Apply `std::jthread` work queues

---

## Background

The executor model decouples "what to do" from "where and when to do it." An executor is a handle to an execution context (thread pool, GPU, single thread, etc.). The C++17 execution policies (`std::execution::par`, `par_unseq`) are the first standardised executors. C++26's P2300 `std::execution` (stdexec) provides a composable sender/receiver model.

---

## C++17 Execution Policies

```cpp
#include <execution>
#include <algorithm>
#include <vector>
#include <numeric>

std::vector<int> v(10'000'000);
std::iota(v.begin(), v.end(), 0);

// Sequential (default, equivalent to no policy):
std::sort(std::execution::seq, v.begin(), v.end());

// Parallel:
std::sort(std::execution::par, v.begin(), v.end());

// Parallel + SIMD vectorisation:
std::sort(std::execution::par_unseq, v.begin(), v.end());

// Parallel reduce (sum):
long long sum = std::reduce(std::execution::par_unseq,
                             v.begin(), v.end(), 0LL);

// transform_reduce: parallel dot product
long long dot = std::transform_reduce(
    std::execution::par_unseq,
    a.begin(), a.end(), b.begin(), 0LL);

// Rules for par_unseq lambdas:
// - Must not allocate/deallocate
// - Must not use mutexes or IO
// - Must not call functions that aren't re-entrant
// - Must not access shared state without synchronisation
```

---

## Simple Thread Pool Executor

```cpp
#include <functional>
#include <queue>
#include <mutex>
#include <condition_variable>
#include <thread>
#include <vector>
#include <future>

class Executor {
public:
    explicit Executor(std::size_t n_threads = std::thread::hardware_concurrency()) {
        for (std::size_t i = 0; i < n_threads; ++i) {
            threads_.emplace_back([this]{
                while (true) {
                    std::function<void()> task;
                    {
                        std::unique_lock lock{mu_};
                        cv_.wait(lock, [this]{ return !tasks_.empty() || stop_; });
                        if (stop_ && tasks_.empty()) return;
                        task = std::move(tasks_.front());
                        tasks_.pop();
                    }
                    task();
                }
            });
        }
    }

    ~Executor() {
        { std::lock_guard lock{mu_}; stop_ = true; }
        cv_.notify_all();
        for (auto& t : threads_) t.join();
    }

    template<typename F>
    auto execute(F&& fn) -> std::future<std::invoke_result_t<F>> {
        using R = std::invoke_result_t<F>;
        auto task = std::make_shared<std::packaged_task<R()>>(std::forward<F>(fn));
        auto future = task->get_future();
        { std::lock_guard lock{mu_}; tasks_.emplace([task]{ (*task)(); }); }
        cv_.notify_one();
        return future;
    }

private:
    std::vector<std::thread>          threads_;
    std::queue<std::function<void()>> tasks_;
    std::mutex                        mu_;
    std::condition_variable           cv_;
    bool                              stop_ = false;
};

// Usage:
Executor pool{4};
auto f1 = pool.execute([]{ return compute_a(); });
auto f2 = pool.execute([]{ return compute_b(); });
auto result = f1.get() + f2.get();
```

---

## Summary
- C++17 execution policies: `seq`, `par`, `par_unseq` for STL algorithms
- `par_unseq`: parallel + vectorised — strongest constraints on lambda
- Executor pattern: decouples task submission from execution context
- Thread pool: submit → future pattern for async task management
- C++26 P2300: sender/receiver model for composable async pipelines

---
