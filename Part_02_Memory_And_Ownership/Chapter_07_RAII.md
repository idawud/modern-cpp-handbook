# Chapter 07 — RAII

## Learning Objectives

- Understand RAII as the foundation of C++ resource management
- Write correct RAII wrappers for arbitrary resources
- Understand exception safety guarantees
- Apply scope guards and deferred execution

---

## Table of Contents

1. [Background](#background)
2. [Theory: Resource Acquisition Is Initialisation](#theory)
3. [Exception Safety Guarantees](#exception-safety)
4. [Writing RAII Wrappers](#writing-raii)
5. [Scope Guards](#scope-guards)
6. [RAII in Multi-Resource Scenarios](#multi-resource)
7. [Practical Examples](#practical-examples)
8. [Common Mistakes](#common-mistakes)
9. [Performance Notes](#performance-notes)
10. [Interview Questions](#interview-questions)
11. [Summary](#summary)
12. [Further Reading](#further-reading)

---

## Background

RAII is the single most important C++ idiom. It solves the resource leak problem that plagues C code and makes C++ resource management correct by construction, even in the presence of exceptions.

The core insight: **bind resource lifetime to object lifetime**. Constructors acquire; destructors release. The compiler guarantees destructor calls on scope exit — even through exceptions and early returns.

---

## Theory: Resource Acquisition Is Initialisation

```
Resource lifecycle without RAII (C-style):

  acquire()  ─────────────────────────────────▶  release()
                    if exception thrown here ↑
                         release() is SKIPPED
                         → resource leak

Resource lifecycle with RAII:

  Constructor  ──── object on stack ────  Destructor (guaranteed)
   acquires                               releases
                    if exception thrown:
                    stack unwinding calls all destructors
                    → NO resource leak
```

```cpp
#include <cstdio>
#include <stdexcept>

// C-style: fragile
void c_style(const char* path) {
    FILE* f = fopen(path, "r");
    // ...
    if (some_error()) {
        fclose(f);  // must remember to release
        return;     // easy to forget; impossible with exceptions
    }
    // ...
    fclose(f);  // must call on EVERY path
}

// RAII: safe
class File {
public:
    explicit File(const char* path, const char* mode) {
        f_ = fopen(path, mode);
        if (!f_) throw std::runtime_error{"cannot open file"};
    }
    ~File() noexcept { if (f_) fclose(f_); }

    File(const File&) = delete;
    File& operator=(const File&) = delete;
    File(File&& o) noexcept : f_{o.f_} { o.f_ = nullptr; }
    File& operator=(File&& o) noexcept {
        if (this != &o) {
            if (f_) fclose(f_);
            f_ = std::exchange(o.f_, nullptr);
        }
        return *this;
    }

    FILE* get() const noexcept { return f_; }
private:
    FILE* f_ = nullptr;
};

void raii_style(const char* path) {
    File f{path, "r"};          // acquired
    // ... use f.get() ...
    if (some_error()) return;   // File destructor runs — closed
    // ... more code ...
}                               // File destructor runs — closed
```

---

## Exception Safety Guarantees

Every function should clearly provide one of these guarantees:

| Level | Guarantee |
|---|---|
| **No-throw** | Operation never throws. State unchanged on return. |
| **Strong** | If operation throws, state is as if it never ran (transaction). |
| **Basic** | If operation throws, no resources are leaked, invariants hold, but state may have changed. |
| **None** | No guarantee — may leak, corrupt, or crash. Never acceptable in production code. |

```cpp
// Strong guarantee example: transactional update
void BankAccount::transfer(BankAccount& to, Money amount) {
    // Don't modify either account until we know both operations will succeed
    if (balance_ < amount) throw std::runtime_error{"insufficient funds"};

    // Use a temporary to avoid partial modification:
    auto new_balance = balance_ - amount;   // may throw if Money operator throws
    auto new_to_balance = to.balance_ + amount;

    // Only now commit (these must be noexcept):
    balance_ = new_balance;
    to.balance_ = new_to_balance;
    // Strong guarantee: if the first line above throws, nothing has changed
}

// Basic guarantee example: push_back to vector
// If allocation fails, vector is unchanged (elements not pushed)
// But internal state (capacity) may have changed
```

---

## Writing RAII Wrappers

### Template for any single-resource RAII class

```cpp
#include <utility>

template<typename Handle, typename Deleter>
class UniqueHandle {
public:
    explicit UniqueHandle(Handle h, Deleter d = Deleter{})
        : handle_{h}, deleter_{std::move(d)}
    {
        if (!is_valid(handle_)) throw std::runtime_error{"invalid handle"};
    }

    ~UniqueHandle() noexcept {
        if (is_valid(handle_)) deleter_(handle_);
    }

    UniqueHandle(const UniqueHandle&) = delete;
    UniqueHandle& operator=(const UniqueHandle&) = delete;

    UniqueHandle(UniqueHandle&& o) noexcept
        : handle_{std::exchange(o.handle_, invalid_value())}
        , deleter_{std::move(o.deleter_)} {}

    UniqueHandle& operator=(UniqueHandle&& o) noexcept {
        if (this != &o) {
            if (is_valid(handle_)) deleter_(handle_);
            handle_  = std::exchange(o.handle_, invalid_value());
            deleter_ = std::move(o.deleter_);
        }
        return *this;
    }

    [[nodiscard]] Handle get() const noexcept { return handle_; }
    [[nodiscard]] explicit operator bool() const noexcept { return is_valid(handle_); }

private:
    static bool  is_valid(Handle h) noexcept { return h != invalid_value(); }
    static Handle invalid_value() noexcept   { return Handle{}; }

    Handle  handle_;
    Deleter deleter_;
};

// Concrete use: POSIX file descriptor
struct FdDeleter { void operator()(int fd) const noexcept { ::close(fd); } };
using FdHandle = UniqueHandle<int, FdDeleter>;
```

### Real-world: mutex lock guard equivalent

```cpp
// std::lock_guard is RAII for mutexes — same pattern
#include <mutex>

std::mutex mtx;
void safe_operation() {
    std::lock_guard<std::mutex> lock{mtx};  // acquires in constructor
    // ... critical section ...
}  // releases in destructor — even if exception thrown
```

---

## Scope Guards

A scope guard runs arbitrary code at scope exit, regardless of how (exception, return, fall-through).

```cpp
#include <functional>
#include <exception>
#include <utility>

// Unconditional scope exit action
class ScopeExit {
public:
    template<typename F>
    explicit ScopeExit(F&& fn) : fn_{std::forward<F>(fn)} {}

    ~ScopeExit() noexcept {
        try { fn_(); } catch (...) {}
    }

    ScopeExit(const ScopeExit&) = delete;
    ScopeExit& operator=(const ScopeExit&) = delete;

private:
    std::function<void()> fn_;
};

// Run only on success (no exception)
class ScopeSuccess {
    std::function<void()> fn_;
    int exceptions_on_entry_ = std::uncaught_exceptions();
public:
    template<typename F>
    explicit ScopeSuccess(F&& fn) : fn_{std::forward<F>(fn)} {}
    ~ScopeSuccess() noexcept(false) {
        if (std::uncaught_exceptions() == exceptions_on_entry_) fn_();
    }
};

// Run only on failure (exception unwinding)
class ScopeFail {
    std::function<void()> fn_;
    int exceptions_on_entry_ = std::uncaught_exceptions();
public:
    template<typename F>
    explicit ScopeFail(F&& fn) : fn_{std::forward<F>(fn)} {}
    ~ScopeFail() noexcept {
        if (std::uncaught_exceptions() > exceptions_on_entry_) {
            try { fn_(); } catch (...) {}
        }
    }
};

// Usage:
void do_transaction(Database& db) {
    db.begin();
    ScopeFail rollback{[&]{ db.rollback(); }};
    ScopeSuccess commit{[&]{ db.commit(); }};

    // ... do work — may throw ...
    // On throw: rollback() runs
    // On success: commit() runs
}
```

---

## RAII in Multi-Resource Scenarios

When acquiring multiple resources, order matters: if the second acquisition fails, the first must be released.

```cpp
// BAD: manual two-resource management
void bad_two_resources() {
    Resource* r1 = new Resource{"a"};
    Resource* r2 = new Resource{"b"};  // if this throws, r1 leaks
    // ...
    delete r2;
    delete r1;
}

// GOOD: RAII objects in correct order
void good_two_resources() {
    auto r1 = std::make_unique<Resource>("a");
    auto r2 = std::make_unique<Resource>("b");  // if throws, r1 cleaned up
    // ...
}  // r2 destroyed first, then r1 — correct reverse order

// GOOD: RAII with mutex and other resource
void with_lock_and_resource() {
    std::lock_guard lock{mtx};
    auto conn = pool.acquire();
    // both released in reverse order at scope exit
}
```

---

## Practical Examples

### Database transaction RAII

```cpp
class Transaction {
public:
    explicit Transaction(Database& db) : db_{db} {
        db_.execute("BEGIN TRANSACTION");
        committed_ = false;
    }

    ~Transaction() noexcept {
        if (!committed_) {
            try { db_.execute("ROLLBACK"); }
            catch (...) {}  // destructors must not throw
        }
    }

    void commit() {
        db_.execute("COMMIT");
        committed_ = true;
    }

    // Non-copyable, non-movable (holds reference to db)
    Transaction(const Transaction&) = delete;
    Transaction& operator=(const Transaction&) = delete;

private:
    Database& db_;
    bool committed_;
};

void transfer_funds(Database& db, int from, int to, int amount) {
    Transaction tx{db};

    db.execute("UPDATE accounts SET balance = balance - ? WHERE id = ?", amount, from);
    db.execute("UPDATE accounts SET balance = balance + ? WHERE id = ?", amount, to);

    tx.commit();
    // If any execute() throws, tx destructor runs ROLLBACK
}
```

### Network connection pool slot

```cpp
class ConnectionSlot {
public:
    explicit ConnectionSlot(ConnectionPool& pool)
        : pool_{pool}, conn_{pool.acquire()}
    {}

    ~ConnectionSlot() noexcept {
        pool_.release(std::move(conn_));
    }

    Connection& connection() noexcept { return conn_; }

    ConnectionSlot(const ConnectionSlot&) = delete;
    ConnectionSlot& operator=(const ConnectionSlot&) = delete;

private:
    ConnectionPool& pool_;
    Connection conn_;
};

std::string query_user(ConnectionPool& pool, int user_id) {
    ConnectionSlot slot{pool};
    return slot.connection().query("SELECT name FROM users WHERE id = ?", user_id);
    // connection returned to pool regardless of outcome
}
```

---

## Common Mistakes

### Mistake 1: Throwing in destructors

```cpp
class BadCleanup {
    ~BadCleanup() {
        flush();  // may throw! If this runs during stack unwinding: std::terminate
    }
};

class GoodCleanup {
    ~GoodCleanup() noexcept {
        try { flush(); }
        catch (const std::exception& e) {
            log_error(e.what());  // log but don't propagate
        }
    }
};
```

### Mistake 2: Returning raw pointer from factory

```cpp
// BAD: caller must remember to delete
Resource* make_resource() { return new Resource{}; }

// GOOD: ownership is clear
std::unique_ptr<Resource> make_resource() {
    return std::make_unique<Resource>();
}
```

### Mistake 3: Scope guard with capturing-by-ref when object is moved

```cpp
void process(std::string data) {
    ScopeExit guard{[&data]{ log("done: " + data); }};
    use_and_move(std::move(data));  // data now empty
    // guard's lambda captures data by ref — will log empty string
}
```

---

## Performance Notes

- RAII destructors on stack objects: zero overhead — optimised to the same assembly as explicit `free()`/`close()`
- Scope guards using `std::function`: small heap allocation possible — use template-based scope guard for hot paths
- Exception handling tables: added to binary when `noexcept(false)` functions exist; `noexcept` reduces this overhead
- RAII eliminates runtime checks (null checks before `delete`) — correct code is also fast code

---

## Interview Questions

**Q: What is RAII?**

A: Resource Acquisition Is Initialisation — a C++ idiom where resource acquisition occurs in a constructor and release occurs in the destructor. Because the C++ runtime guarantees destructor calls on scope exit (including exception unwinding), resources are always correctly released.

**Q: What are the four exception safety guarantees?**

A: No-throw (never throws), strong (all-or-nothing — throws leave state unchanged), basic (no leaks, invariants hold, state may differ), none (no guarantee — unacceptable). Functions should provide the strongest guarantee practical.

**Q: What is a scope guard?**

A: An RAII object that runs a callable at scope exit. Variants: `ScopeExit` (always), `ScopeSuccess` (only if no exception), `ScopeFail` (only if exception). Useful for ad-hoc cleanup without writing a full class.

**Q: Why must destructors not throw?**

A: If a destructor throws during stack unwinding (triggered by another exception), `std::terminate` is called. Mark destructors `noexcept` and swallow or log exceptions within them.

---

## Summary

- RAII: constructor acquires, destructor releases — compiler guarantees cleanup
- Exception safety levels: no-throw > strong > basic > none
- Write RAII wrappers for any C API that has acquire/release semantics
- Scope guards provide ad-hoc RAII without full classes
- Destructors must be `noexcept` — catch and log, never propagate
- Multi-resource scenarios: declare RAII objects in acquisition order, destroyed in reverse

---

## Further Reading

- Stroustrup, B. — *The C++ Programming Language*, Chapter 13 (exception handling)
- Sutter, H. — *Exceptional C++*: exception safety idioms
- *C++ Core Guidelines* — E: Error handling
- Abrahams, D. — *Exception-Safety in Generic Components*
