# Chapter 24 — Mutexes and Locks

## Learning Objectives
- Use mutex types and their lock guards correctly
- Understand deadlock, livelock, and priority inversion
- Apply `std::shared_mutex` for reader-writer patterns
- Use condition variables for thread coordination

---

## Mutex Types

```cpp
#include <mutex>
#include <shared_mutex>

std::mutex              mtx;       // basic mutual exclusion
std::recursive_mutex    rec_mtx;   // same thread can lock multiple times
std::timed_mutex        timed_mtx; // try_lock_for(), try_lock_until()
std::shared_mutex       rw_mtx;    // multiple readers OR one writer
```

---

## Lock Guards

Always use RAII lock guards — never lock/unlock manually:

```cpp
#include <mutex>
#include <shared_mutex>

std::mutex mtx;
std::vector<int> shared_data;

// lock_guard: simple RAII, non-movable
void write_lock() {
    std::lock_guard<std::mutex> lock{mtx};  // locked
    shared_data.push_back(42);
}  // unlocked

// unique_lock: movable, supports deferred/timed/conditional locking
void flexible_lock() {
    std::unique_lock<std::mutex> lock{mtx};

    // Can unlock and re-lock:
    lock.unlock();
    do_something_without_lock();
    lock.lock();

    shared_data.push_back(99);
}

// scoped_lock (C++17): locks multiple mutexes atomically (deadlock-free)
std::mutex mtx1, mtx2;
void lock_two() {
    std::scoped_lock lock{mtx1, mtx2};  // locks both atomically
    // both unlocked on scope exit
}

// shared_lock: shared (reader) lock on shared_mutex
std::shared_mutex rw_mtx;
std::string shared_value;

std::string read_value() {
    std::shared_lock lock{rw_mtx};  // multiple readers can hold simultaneously
    return shared_value;
}

void write_value(std::string val) {
    std::unique_lock lock{rw_mtx};  // exclusive write lock
    shared_value = std::move(val);
}
```

---

## Condition Variables

```cpp
#include <mutex>
#include <condition_variable>
#include <queue>
#include <optional>

template<typename T>
class BoundedQueue {
public:
    explicit BoundedQueue(std::size_t max) : max_{max} {}

    void push(T val) {
        std::unique_lock lock{mtx_};
        not_full_.wait(lock, [this] { return queue_.size() < max_; });
        queue_.push(std::move(val));
        not_empty_.notify_one();
    }

    T pop() {
        std::unique_lock lock{mtx_};
        not_empty_.wait(lock, [this] { return !queue_.empty(); });
        T val = std::move(queue_.front());
        queue_.pop();
        not_full_.notify_one();
        return val;
    }

    std::optional<T> try_pop_for(std::chrono::milliseconds timeout) {
        std::unique_lock lock{mtx_};
        if (!not_empty_.wait_for(lock, timeout, [this]{ return !queue_.empty(); })) {
            return std::nullopt;
        }
        T val = std::move(queue_.front());
        queue_.pop();
        not_full_.notify_one();
        return val;
    }

private:
    std::queue<T>             queue_;
    std::size_t               max_;
    std::mutex                mtx_;
    std::condition_variable   not_empty_;
    std::condition_variable   not_full_;
};
```

---

## Deadlock Avoidance

```cpp
// Rule 1: Always lock multiple mutexes in the same order
// Rule 2: Use scoped_lock for locking multiple mutexes atomically

// DEADLOCK-PRONE:
void transfer(Account& from, Account& to, int amount) {
    std::lock_guard lf{from.mtx};  // if two threads swap from/to → deadlock
    std::lock_guard lt{to.mtx};
    from.balance -= amount;
    to.balance   += amount;
}

// SAFE: scoped_lock acquires both atomically
void safe_transfer(Account& from, Account& to, int amount) {
    std::scoped_lock lock{from.mtx, to.mtx};
    from.balance -= amount;
    to.balance   += amount;
}
```

---

## std::call_once — Thread-Safe Singleton Init

```cpp
#include <mutex>

class Singleton {
public:
    static Singleton& instance() {
        std::call_once(init_flag_, []{
            instance_ = std::make_unique<Singleton>();
        });
        return *instance_;
    }
private:
    Singleton() = default;
    static std::once_flag init_flag_;
    static std::unique_ptr<Singleton> instance_;
};

// Simpler: Meyers singleton (guaranteed by standard since C++11):
Singleton& get_instance() {
    static Singleton inst;  // thread-safe initialisation guaranteed
    return inst;
}
```

---

## Interview Questions

**Q: What is the difference between `lock_guard` and `unique_lock`?**
A: `lock_guard` is simpler and non-movable — it locks on construction and unlocks on destruction. `unique_lock` supports deferred locking, manual unlock/re-lock, timed locking, and can be moved. Required by `condition_variable::wait`.

**Q: How does `scoped_lock` prevent deadlock?**
A: `scoped_lock` acquires multiple mutexes atomically using a deadlock-avoidance algorithm (equivalent to `std::lock`). Even if two threads try to acquire the same mutexes in opposite order, the algorithm ensures neither starves.

**Q: Why must you always check the condition in a while loop (or use the predicate form of wait)?**
A: Spurious wakeups — condition variables can wake up without a notification. The predicate form `cv.wait(lock, pred)` is equivalent to `while (!pred()) cv.wait(lock)`, handling spurious wakeups correctly.

---

## Summary
- `lock_guard`: simplest RAII lock — use for most cases
- `unique_lock`: flexible, movable — required for `condition_variable::wait`
- `scoped_lock` (C++17): deadlock-free locking of multiple mutexes
- `shared_mutex` + `shared_lock`: reader-writer pattern
- `condition_variable`: `wait(lock, pred)` for thread coordination
- Always use the predicate form of `wait` — handles spurious wakeups
