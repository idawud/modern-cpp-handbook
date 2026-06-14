# Chapter 08 — Smart Pointers

## Learning Objectives

- Use `unique_ptr`, `shared_ptr`, `weak_ptr` correctly and with confidence
- Understand the performance characteristics of each
- Know when raw pointers are still appropriate
- Use custom deleters effectively
- Avoid shared_ptr cycles with weak_ptr

---

## Table of Contents

1. [Background](#background)
2. [unique_ptr — Single Ownership](#unique-ptr)
3. [shared_ptr — Shared Ownership](#shared-ptr)
4. [weak_ptr — Non-owning Observer](#weak-ptr)
5. [Custom Deleters](#custom-deleters)
6. [Raw Pointers: When They Remain Correct](#raw-pointers)
7. [Practical Examples](#practical-examples)
8. [Common Mistakes](#common-mistakes)
9. [Performance Notes](#performance-notes)
10. [Interview Questions](#interview-questions)
11. [Summary](#summary)
12. [Further Reading](#further-reading)

---

## Background

Raw owning pointers (`new`/`delete`) are obsolete in modern C++. The three smart pointer types cover essentially all ownership scenarios:

| Pointer | Ownership | Overhead vs raw |
|---|---|---|
| `unique_ptr` | Exclusive | Zero (with default deleter) |
| `shared_ptr` | Shared (ref-counted) | Control block + atomic refcount |
| `weak_ptr` | None (observer) | Like `shared_ptr` but non-owning |

---

## unique_ptr — Single Ownership

`std::unique_ptr<T>` owns exactly one object. It cannot be copied; it can be moved.

```cpp
#include <memory>
#include <string>
#include <vector>

// Creation — always use make_unique
auto conn = std::make_unique<Connection>("localhost", 5432);

// Move semantics — transfer ownership
auto moved_conn = std::move(conn);  // conn is now nullptr
// conn.get() == nullptr

// Release: give up ownership
Connection* raw = conn.release();   // conn is now nullptr; YOU own raw
delete raw;                         // you must clean up

// Reset: replace or delete
conn.reset();                       // deletes current, conn = nullptr
conn.reset(new Connection("db2"));  // deletes current, takes new ownership

// Access
Connection* ptr = conn.get();       // non-owning raw pointer
conn->query("SELECT 1");            // operator->
(*conn).query("SELECT 1");          // operator*

// Boolean check
if (conn) { /* not null */ }

// Arrays
auto buf = std::make_unique<uint8_t[]>(4096);
buf[0] = 0xFF;  // operator[] for array form
```

### unique_ptr as function parameter/return

```cpp
// FACTORY: return unique_ptr — clear ownership transfer
std::unique_ptr<Widget> create_widget(int type) {
    switch (type) {
        case 0: return std::make_unique<ButtonWidget>();
        case 1: return std::make_unique<TextWidget>();
        default: return nullptr;
    }
}

// SINK: takes ownership
void register_handler(std::unique_ptr<Handler> h) {
    handlers_.push_back(std::move(h));
}

// OBSERVE: doesn't take ownership — use raw or ref
void configure(Widget* w);       // non-owning, may be null
void configure(Widget& w);       // non-owning, never null

// CORRECT usage:
auto w = create_widget(0);
configure(w.get());              // pass raw non-owning ptr
configure(*w);                   // pass reference
register_handler(std::move(w));  // transfer ownership
```

---

## shared_ptr — Shared Ownership

`std::shared_ptr<T>` shares ownership. A control block holds a reference count; the object is destroyed when the count reaches zero.

```cpp
#include <memory>

// Creation — ALWAYS use make_shared (single allocation for object + control block)
auto s1 = std::make_shared<std::string>("hello");
auto s2 = s1;   // shares ownership; refcount = 2
auto s3 = s1;   // refcount = 3

s1.reset();     // refcount = 2
s2.reset();     // refcount = 1
// s3 reset or goes out of scope: refcount = 0, string destroyed

// Introspection
std::cout << s1.use_count() << "\n";   // reference count
std::cout << s1.unique() << "\n";      // true if refcount == 1

// shared_ptr to derived class
class Base { virtual ~Base() = default; };
class Derived : public Base {};

std::shared_ptr<Base> base = std::make_shared<Derived>();
// Destructor chain called correctly even though stored as shared_ptr<Base>
```

### Control block layout

```
std::make_shared<T>(args):
┌─────────────────────────────────┐
│  Control Block                  │
│  ┌────────────┐  ┌───────────┐  │
│  │ ref_count  │  │ weak_count│  │
│  └────────────┘  └───────────┘  │
│  ┌───────────────────────────┐  │
│  │  T object (in-place)      │  │
│  └───────────────────────────┘  │
└─────────────────────────────────┘
One allocation: object + control block together

shared_ptr<T>(new T):
- Two allocations: one for T, one for control block
- AVOID this pattern
```

### enable_shared_from_this

When a class needs to create `shared_ptr` from `this` (e.g., for async callbacks):

```cpp
#include <memory>

class Session : public std::enable_shared_from_this<Session> {
public:
    void start() {
        // Capture shared ownership of this for the async callback
        auto self = shared_from_this();
        async_read(socket_, [self](std::error_code ec, std::size_t n) {
            self->on_read(ec, n);
            // Session stays alive until callback completes
        });
    }
private:
    Socket socket_;
    void on_read(std::error_code ec, std::size_t n);
};

// Session MUST be managed by shared_ptr
auto session = std::make_shared<Session>();
session->start();
```

---

## weak_ptr — Non-owning Observer

`std::weak_ptr<T>` observes a `shared_ptr`-managed object without extending its lifetime. Used to break reference cycles.

```cpp
#include <memory>

auto shared = std::make_shared<Widget>();
std::weak_ptr<Widget> weak = shared;

// Check if object still alive, get temporary strong ref:
if (auto locked = weak.lock()) {
    locked->update();  // object guaranteed alive for this scope
} else {
    // Object was already destroyed
}

// expired(): quick check without locking
if (!weak.expired()) {
    // ... but object might be destroyed before you lock!
    // ALWAYS use .lock() for actual access
}
```

### Breaking cycles

```cpp
// CYCLE: a owns b, b owns a — neither ever destroyed
struct Node {
    std::shared_ptr<Node> next;  // Creates cycle!
};

// FIX: one direction uses weak_ptr
struct Node {
    std::shared_ptr<Node> next;
    std::weak_ptr<Node>   prev;  // Non-owning back-pointer
};

// Observer pattern: subject holds weak refs to observers
class Subject {
    std::vector<std::weak_ptr<Observer>> observers_;

    void notify() {
        // Remove dead observers, call live ones
        observers_.erase(
            std::remove_if(observers_.begin(), observers_.end(),
                [](const std::weak_ptr<Observer>& w) { return w.expired(); }),
            observers_.end()
        );
        for (auto& weak : observers_) {
            if (auto obs = weak.lock()) {
                obs->on_event();
            }
        }
    }
};
```

---

## Custom Deleters

Both `unique_ptr` and `shared_ptr` support custom deleters.

```cpp
#include <memory>
#include <cstdio>

// unique_ptr with lambda deleter (type is part of template parameter)
auto file = std::unique_ptr<FILE, decltype(&fclose)>(
    fopen("data.txt", "r"), &fclose
);

// Cleaner: function object deleter (allows [[no_unique_address]])
struct FcloseDeleter {
    void operator()(FILE* f) const noexcept { fclose(f); }
};
std::unique_ptr<FILE, FcloseDeleter> file2{fopen("data.txt", "r")};

// shared_ptr: deleter stored in control block, not in type
auto mapped = std::shared_ptr<void>(
    mmap(nullptr, size, PROT_READ, MAP_PRIVATE, fd, 0),
    [size](void* p) { munmap(p, size); }
);

// Pool allocator with custom deleter
template<typename T>
struct PoolDeleter {
    Pool* pool;
    void operator()(T* p) const noexcept {
        p->~T();
        pool->deallocate(p);
    }
};

template<typename T, typename... Args>
auto pool_make_unique(Pool& pool, Args&&... args) {
    T* p = static_cast<T*>(pool.allocate(sizeof(T)));
    ::new(p) T(std::forward<Args>(args)...);
    return std::unique_ptr<T, PoolDeleter<T>>{p, PoolDeleter<T>{&pool}};
}
```

---

## Raw Pointers: When They Remain Correct

Raw pointers are still appropriate for **non-owning** use:

```cpp
// 1. Non-owning parameter — lifetime guaranteed by caller
void process(const Widget* widget);   // may be null
void process(const Widget& widget);   // never null (prefer this)

// 2. Observing a smart-pointer-owned object
auto owner = std::make_unique<Database>();
DatabaseQuery q{owner.get()};  // q doesn't own; owner lives longer than q

// 3. Linked list nodes, tree nodes — internal structure where you control lifetime
struct TreeNode {
    int value;
    TreeNode* parent;            // raw: owner is the tree, not nodes
    std::unique_ptr<TreeNode> left;
    std::unique_ptr<TreeNode> right;
};

// 4. C API compatibility
extern "C" void c_library_fn(Resource* r);
auto res = std::make_unique<Resource>();
c_library_fn(res.get());

// NEVER:
// - Raw owning pointers in new code
// - delete raw pointer obtained from get()
// - Store raw pointer when shared_ptr might deallocate
```

---

## Practical Examples

### Service locator with shared_ptr

```cpp
#include <memory>
#include <unordered_map>
#include <string>
#include <typeindex>
#include <stdexcept>

class ServiceLocator {
public:
    template<typename T>
    void register_service(std::shared_ptr<T> service) {
        services_[std::type_index(typeid(T))] = std::move(service);
    }

    template<typename T>
    std::shared_ptr<T> get() const {
        auto it = services_.find(std::type_index(typeid(T)));
        if (it == services_.end()) {
            throw std::runtime_error{"service not registered"};
        }
        return std::static_pointer_cast<T>(it->second);
    }

private:
    std::unordered_map<std::type_index, std::shared_ptr<void>> services_;
};

// Usage:
ServiceLocator loc;
loc.register_service(std::make_shared<Database>("localhost"));
loc.register_service(std::make_shared<Logger>("/var/log/app.log"));

auto db = loc.get<Database>();
auto logger = loc.get<Logger>();
```

### unique_ptr polymorphic collection

```cpp
#include <memory>
#include <vector>
#include <algorithm>

class Drawable {
public:
    virtual ~Drawable() = default;
    virtual void draw() const = 0;
    [[nodiscard]] virtual double area() const = 0;
};

class Circle : public Drawable {
    double r_;
public:
    explicit Circle(double r) : r_{r} {}
    void draw() const override { /* ... */ }
    double area() const override { return 3.14159 * r_ * r_; }
};

class Rectangle : public Drawable {
    double w_, h_;
public:
    Rectangle(double w, double h) : w_{w}, h_{h} {}
    void draw() const override { /* ... */ }
    double area() const override { return w_ * h_; }
};

class Scene {
public:
    void add(std::unique_ptr<Drawable> shape) {
        shapes_.push_back(std::move(shape));
    }

    void render() const {
        for (const auto& s : shapes_) s->draw();
    }

    [[nodiscard]] double total_area() const {
        double sum = 0.0;
        for (const auto& s : shapes_) sum += s->area();
        return sum;
    }

private:
    std::vector<std::unique_ptr<Drawable>> shapes_;
};

int main() {
    Scene scene;
    scene.add(std::make_unique<Circle>(5.0));
    scene.add(std::make_unique<Rectangle>(3.0, 4.0));
    scene.add(std::make_unique<Circle>(2.5));

    scene.render();
    std::cout << "Total area: " << scene.total_area() << "\n";
}
```

---

## Common Mistakes

### Mistake 1: Constructing shared_ptr directly (two allocations)

```cpp
// BAD: two separate allocations
auto sp = std::shared_ptr<Widget>(new Widget{});

// GOOD: single allocation
auto sp = std::make_shared<Widget>();
```

### Mistake 2: Calling shared_from_this in constructor

```cpp
class Bad : public std::enable_shared_from_this<Bad> {
    Bad() {
        auto self = shared_from_this();  // UB: no shared_ptr exists yet
    }
};
```

### Mistake 3: Storing get() result beyond the smart pointer's lifetime

```cpp
Widget* raw = make_unique<Widget>().get();  // unique_ptr destroyed immediately
raw->update();  // UB: dangling pointer
```

### Mistake 4: Circular shared_ptr ownership

```cpp
struct Parent { std::shared_ptr<Child> child; };
struct Child  { std::shared_ptr<Parent> parent; };  // CYCLE — use weak_ptr
```

---

## Performance Notes

- `unique_ptr<T>` with default deleter: **zero overhead** vs raw pointer on most operations
- `shared_ptr` construction (`make_shared`): one allocation; two operations per copy (atomic increment/decrement)
- `shared_ptr` copy in hot path: ~10–50 ns per copy (atomic CAS) — prefer `const shared_ptr&` to avoid copies
- `weak_ptr::lock()`: acquires briefly, atomic operations — fast but non-trivial
- Control block: 24–32 bytes typically; `make_shared` co-locates it with the object
- Custom deleters in `unique_ptr`: part of the type — use `[[no_unique_address]]` if stateless

---

## Interview Questions

**Q: What is the difference between `make_shared` and `shared_ptr(new T)`?**

A: `make_shared` performs a single allocation for both the object and the control block, improving locality and performance. `shared_ptr(new T)` performs two separate allocations. Additionally, `make_shared` is exception-safe in expressions; `shared_ptr(new T(...))` in certain contexts may leak if an exception is thrown between the `new` and the `shared_ptr` constructor.

**Q: When should you use `weak_ptr`?**

A: To break shared_ptr cycles (preventing memory leaks), or to hold a non-owning reference to an object managed by shared_ptr — where you need to check if the object is still alive before using it.

**Q: What is `enable_shared_from_this` and why is it needed?**

A: It allows a class to create a `shared_ptr` to itself (`shared_from_this()`). Without it, you'd create a new `shared_ptr` from `this` which would create a separate control block — leading to double-free. The base class sets up the weak_ptr infrastructure on the first shared_ptr creation.

**Q: Is `unique_ptr` zero-cost?**

A: Yes, with the default deleter. The type is laid out such that the pointer and deleter (if empty) take the same space as a raw pointer, and operations compile to the same instructions.

---

## Summary

- `unique_ptr`: single owner, zero overhead, use for all heap objects by default
- `shared_ptr`: shared ownership, reference counted — only when genuinely shared
- `weak_ptr`: non-owning observer, breaks cycles, check with `.lock()`
- Always use `make_unique` and `make_shared` — never `new` in modern code
- Raw pointers remain correct for **non-owning** access
- Custom deleters work for any acquire/release resource (not just memory)
- `enable_shared_from_this` for safely getting `shared_ptr<this>` in callbacks

---

## Further Reading

- Meyers, S. — *Effective Modern C++*, Items 18–22 (smart pointers)
- *C++ Core Guidelines* — R: Resource management
- cppreference.com — `std::unique_ptr`, `std::shared_ptr`, `std::weak_ptr`
