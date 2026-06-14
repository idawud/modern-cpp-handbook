# Chapter 50 — Type Erasure

## Learning Objectives
- Understand type erasure and when to apply it
- Implement type erasure with virtual interfaces, function pointers, and `std::any`
- Write a `std::function`-style type-erased callable
- Understand the small buffer optimisation (SBO)
- Apply `std::any`, `std::function`, and `std::move_only_function`

---

## Background

Type erasure removes static type information and replaces it with a runtime interface. It bridges compile-time polymorphism (templates) and runtime polymorphism (virtual) — giving you a single type that can hold any object satisfying a concept, without requiring a common base class.

Classic examples: `std::function<void()>` holds any callable (lambda, function pointer, functor) without knowing its exact type at the call site.

---

## The Problem Type Erasure Solves

```cpp
// Without type erasure: all types must be known at compile time
template<typename F>
void schedule(F&& fn) { /* ... */ }

// Problem: can't store heterogeneous callables in a container
std::vector<std::function<void()>> tasks;   // type erasure needed!
tasks.push_back([]{ std::cout << "task 1"; });
tasks.push_back([]{ std::cout << "task 2"; });  // different closure type!
// Without std::function, these two lambdas have different types
```

---

## Implementation: Virtual Interface Method

```cpp
#include <memory>
#include <utility>
#include <type_traits>

// A type-erased callable: any void() callable
class AnyCallable {
    struct Base {
        virtual ~Base() = default;
        virtual void invoke() = 0;
        virtual std::unique_ptr<Base> clone() const = 0;
    };

    template<typename F>
    struct Model : Base {
        F fn_;
        explicit Model(F f) : fn_{std::move(f)} {}
        void invoke() override { fn_(); }
        std::unique_ptr<Base> clone() const override {
            return std::make_unique<Model<F>>(fn_);
        }
    };

    std::unique_ptr<Base> impl_;

public:
    AnyCallable() = default;

    template<typename F>
    requires (!std::is_same_v<std::decay_t<F>, AnyCallable>)
    AnyCallable(F&& fn)
        : impl_{std::make_unique<Model<std::decay_t<F>>>(std::forward<F>(fn))}
    {}

    AnyCallable(const AnyCallable& o) : impl_{o.impl_ ? o.impl_->clone() : nullptr} {}
    AnyCallable(AnyCallable&&) noexcept = default;
    AnyCallable& operator=(const AnyCallable& o) {
        impl_ = o.impl_ ? o.impl_->clone() : nullptr;
        return *this;
    }
    AnyCallable& operator=(AnyCallable&&) noexcept = default;

    void operator()() {
        if (!impl_) throw std::bad_function_call{};
        impl_->invoke();
    }

    explicit operator bool() const noexcept { return impl_ != nullptr; }
};

// Usage:
AnyCallable c1 = []{ std::cout << "hello\n"; };
AnyCallable c2 = &some_function;

std::vector<AnyCallable> tasks{c1, c2};
for (auto& t : tasks) t();
```

---

## Small Buffer Optimisation (SBO)

Heap allocation per type-erased object is expensive. SBO stores small objects inline:

```cpp
#include <aligned_storage>
#include <cstring>

template<typename Signature, std::size_t SBOSize = 32>
class SBOFunction;

template<typename R, typename... Args, std::size_t SBOSize>
class SBOFunction<R(Args...), SBOSize> {
    // Aligned storage for small object optimisation
    alignas(alignof(std::max_align_t)) std::byte sbo_[SBOSize];
    bool uses_sbo_ = false;

    struct VTable {
        R    (*invoke)(void*, Args&&...);
        void (*destroy)(void*);
        void (*copy)(void* dst, const void* src);
    };

    const VTable* vtable_ = nullptr;

    template<typename F>
    static const VTable* get_vtable() {
        static const VTable vt{
            // invoke:
            [](void* p, Args&&... args) -> R {
                return (*static_cast<F*>(p))(std::forward<Args>(args)...);
            },
            // destroy:
            [](void* p) { static_cast<F*>(p)->~F(); },
            // copy:
            [](void* dst, const void* src) {
                new(dst) F(*static_cast<const F*>(src));
            }
        };
        return &vt;
    }

public:
    SBOFunction() = default;

    template<typename F>
    requires (!std::is_same_v<std::decay_t<F>, SBOFunction>)
    SBOFunction(F&& fn) {
        using Fd = std::decay_t<F>;
        vtable_ = get_vtable<Fd>();
        if constexpr (sizeof(Fd) <= SBOSize && alignof(Fd) <= alignof(std::max_align_t)) {
            new(sbo_) Fd(std::forward<F>(fn));
            uses_sbo_ = true;
        } else {
            auto* ptr = new Fd(std::forward<F>(fn));
            std::memcpy(sbo_, &ptr, sizeof(ptr));
            uses_sbo_ = false;
        }
    }

    ~SBOFunction() {
        if (vtable_) {
            vtable_->destroy(data());
            if (!uses_sbo_) {
                void* ptr;
                std::memcpy(&ptr, sbo_, sizeof(ptr));
                ::operator delete(ptr);
            }
        }
    }

    R operator()(Args&&... args) {
        return vtable_->invoke(data(), std::forward<Args>(args)...);
    }

private:
    void* data() {
        if (uses_sbo_) return sbo_;
        void* ptr;
        std::memcpy(&ptr, sbo_, sizeof(ptr));
        return ptr;
    }
};
```

---

## std::function vs std::move_only_function (C++23)

```cpp
#include <functional>

// std::function: copyable, stores copyable callables
std::function<void()> f1 = []{ std::cout << "hello\n"; };
std::function<void()> f2 = f1;  // copies the callable

// Problem: can't store move-only callables (e.g., lambda capturing unique_ptr)
auto ptr = std::make_unique<int>(42);
// std::function<void()> f3 = [p = std::move(ptr)]{ use(*p); };  // ERROR: not copyable

// C++23: std::move_only_function — allows non-copyable callables
#include <functional>
std::move_only_function<void()> f4 = [p = std::make_unique<int>(42)]{
    std::cout << *p << "\n";
};
// f4 can only be moved, not copied — correct semantics for move-only callable

// Performance: std::move_only_function is typically faster than std::function
// (no copy-semantic overhead)
```

---

## Type-Erased Serialiser (Production Pattern)

```cpp
#include <string>
#include <vector>
#include <memory>
#include <type_traits>

// Type-erased serialiser: any type with a serialise() method
class AnySerialiser {
    struct Concept {
        virtual ~Concept() = default;
        virtual std::string serialise() const = 0;
        virtual std::size_t size_hint() const = 0;
    };

    template<typename T>
    struct Model final : Concept {
        T obj_;
        explicit Model(T o) : obj_{std::move(o)} {}
        std::string serialise() const override { return obj_.serialise(); }
        std::size_t size_hint() const override { return obj_.size_hint(); }
    };

    std::unique_ptr<Concept> concept_;

public:
    template<typename T>
    requires (!std::is_same_v<std::decay_t<T>, AnySerialiser>)
    AnySerialiser(T&& obj)
        : concept_{std::make_unique<Model<std::decay_t<T>>>(std::forward<T>(obj))}
    {}

    std::string serialise() const { return concept_->serialise(); }
    std::size_t size_hint() const { return concept_->size_hint(); }
};

// Usage: store heterogeneous serialisable objects
struct User {
    std::string name;
    std::string serialise() const { return "{\"name\":\"" + name + "\"}"; }
    std::size_t size_hint() const { return name.size() + 12; }
};

struct Order {
    int id;
    std::string serialise() const { return "{\"id\":" + std::to_string(id) + "}"; }
    std::size_t size_hint() const { return 20; }
};

std::vector<AnySerialiser> items;
items.emplace_back(User{"Alice"});
items.emplace_back(Order{42});

for (const auto& item : items) {
    std::cout << item.serialise() << "\n";
}
```

---

## Common Mistakes

### Mistake 1: Storing dangling reference in erased type

```cpp
int x = 42;
std::function<int()> fn = [&x]{ return x; };
// If x goes out of scope: fn() is UB
// For stored callables: capture by value
```

### Mistake 2: Type erasure of non-trivially destructible types without virtual destructor

```cpp
struct Concept {
    ~Concept() {}  // non-virtual: Model destructor may not run!
    // Always: virtual ~Concept() = default;
};
```

---

## Interview Questions

**Q: What is type erasure?**
A: Type erasure is a technique that removes compile-time type information and replaces it with a runtime interface. It allows heterogeneous objects satisfying a concept to be stored in a single container or passed as a single type, without requiring a common base class in the user's code.

**Q: How does `std::function` work internally?**
A: `std::function` stores a copy of the callable in either a small inline buffer (SBO — typically 16–32 bytes) or a heap allocation. It uses a vtable (function pointers or virtual base class) to dispatch `operator()`, `copy`, and `destroy` polymorphically.

**Q: What is the difference between `std::function` and `std::move_only_function`?**
A: `std::function` requires the callable to be copy-constructible (to support copying the `std::function` itself). `std::move_only_function` (C++23) only requires movability — it can hold non-copyable callables like lambdas capturing `unique_ptr`. It is typically faster due to eliminated copy-semantic overhead.

---

## Summary
- Type erasure: store any type satisfying an interface without common base class
- Pattern: Concept (abstract base) + Model<T> (concrete wrapper) + outer class
- SBO: store small objects inline to avoid heap allocation (like `std::function`)
- `std::function`: copyable type-erased callable — SBO for small lambdas
- `std::move_only_function` (C++23): move-only version — allows `unique_ptr` captures
- `std::any`: general-purpose type erasure without interface — use `any_cast`
