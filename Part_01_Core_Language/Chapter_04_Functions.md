# Chapter 04 — Functions

## Learning Objectives

- Use `noexcept`, `[[nodiscard]]`, `[[likely]]`, `[[unlikely]]` correctly
- Understand function overload resolution
- Use default arguments, deleted functions, and `= default`
- Understand `std::function` vs function pointers vs templates
- Apply CTAD and abbreviated function templates (C++20)

---

## Table of Contents

1. [Background](#background)
2. [Function Signatures and Specifiers](#signatures)
3. [Overload Resolution](#overload-resolution)
4. [Default Arguments](#default-arguments)
5. [Deleted Functions](#deleted-functions)
6. [noexcept](#noexcept)
7. [Attributes: nodiscard, likely, unlikely, deprecated](#attributes)
8. [std::function vs Templates vs Function Pointers](#callables)
9. [Abbreviated Function Templates (C++20)](#abbreviated-templates)
10. [Practical Examples](#practical-examples)
11. [Common Mistakes](#common-mistakes)
12. [Performance Notes](#performance-notes)
13. [Interview Questions](#interview-questions)
14. [Summary](#summary)
15. [Further Reading](#further-reading)

---

## Background

Functions in modern C++ are significantly more expressive than their C equivalents. Between `noexcept` contracts, attribute annotations, overload resolution mechanics, and the choice between `std::function`, function pointers, and templates, there are many decisions that affect both correctness and performance.

---

## Function Signatures and Specifiers

```cpp
#include <string>

// Full modern function signature
[[nodiscard]] std::string process(
    const std::string& input,   // in parameter
    std::string& output,         // out/inout parameter
    int max_len = 256            // default argument
) noexcept(false);               // explicit noexcept(false)

// constexpr function — may run at compile time
constexpr int factorial(int n) noexcept {
    return n <= 1 ? 1 : n * factorial(n - 1);
}
static_assert(factorial(5) == 120);

// inline — hint (compiler may ignore)
inline double square(double x) noexcept { return x * x; }

// C++20: consteval — must run at compile time
consteval int compile_time_only(int n) { return n * n; }
```

### Parameter passing conventions

| Scenario | Convention |
|---|---|
| Read-only cheap type (int, float, ptr) | by value |
| Read-only expensive type (string, vector) | `const T&` or `std::string_view`/`std::span` |
| Output parameter | return by value (prefer) or `T&` |
| Optional input | `std::optional<T>` or `const T*` |
| Takes ownership | by value + `std::move` inside |
| Sink (always moves) | by value |
| Perfect forward | `T&&` (forwarding reference) |

```cpp
// Sink function — accepts both copy and move efficiently
void store_name(std::string name) {
    names_.push_back(std::move(name));
}

// Non-owning read-only view — cheaper than const std::string&
// accepts std::string, string_view, char*, char[]
void log_message(std::string_view msg) noexcept;
```

---

## Overload Resolution

The compiler selects the best matching overload through a ranked sequence of conversions.

### Overload resolution ranking

1. Exact match (no conversion)
2. Trivial conversion (array→pointer, function→pointer, cv-adjustment)
3. Promotion (float→double, char→int)
4. Standard conversion (int→double, derived*→base*)
5. User-defined conversion (constructor, conversion operator)
6. Variadic (...)

```cpp
#include <string>
#include <string_view>

void process(int x)           { /* 1 */ }
void process(double x)        { /* 2 */ }
void process(const char* s)   { /* 3 */ }
void process(std::string_view s) { /* 4 */ }

int main() {
    process(42);          // calls (1): exact match
    process(3.14);        // calls (2): exact match
    process("hello");     // calls (3): const char* — exact; or (4) if (3) absent
    process(std::string{"hi"});  // calls (4): std::string → string_view conversion
}
```

### Overloading on const

```cpp
class Buffer {
public:
    char& operator[](std::size_t i)       { return data_[i]; }      // (1)
    const char& operator[](std::size_t i) const { return data_[i]; } // (2)
    // (1) selected for non-const Buffer — allows mutation
    // (2) selected for const Buffer — read-only
private:
    char data_[1024];
};
```

### Hidden overloads and using declarations

```cpp
class Base {
public:
    void log(int x);
    void log(double x);
};

class Derived : public Base {
public:
    using Base::log;     // bring all Base::log overloads into scope
    void log(std::string_view s);  // add new overload
};
```

---

## Default Arguments

Default arguments must be specified at the **declaration** and appear from right to left.

```cpp
// Declaration in header
void connect(std::string_view host,
             uint16_t port = 443,
             bool tls = true,
             int timeout_ms = 5000);

// Definition in .cpp — do NOT repeat defaults
void connect(std::string_view host, uint16_t port, bool tls, int timeout_ms) {
    // ...
}

// Usage
connect("api.example.com");               // port=443, tls=true, timeout=5000
connect("api.example.com", 8080);         // tls=true, timeout=5000
connect("api.example.com", 8080, false);  // timeout=5000
```

**Pitfall:** Default arguments evaluated at call site, not definition site.

```cpp
int counter = 0;
void f(int x = ++counter);  // counter incremented each call — surprising

f();  // counter = 1
f();  // counter = 2
```

---

## Deleted Functions

`= delete` prevents a function from being called, providing a clear error message over obscure linker errors.

```cpp
// Prevent copying of a non-copyable class
class Socket {
public:
    Socket(const Socket&) = delete;
    Socket& operator=(const Socket&) = delete;
    Socket(Socket&&) noexcept = default;
    Socket& operator=(Socket&&) noexcept = default;
};

// Prevent implicit conversion
class Temperature {
public:
    explicit Temperature(double celsius) : celsius_(celsius) {}

    // Delete conversion from int to prevent Temperature{25} where 25 might be Fahrenheit
    explicit Temperature(int) = delete;

private:
    double celsius_;
};

// Prevent calling with wrong type
void process(int x);
void process(double) = delete;  // won't silently convert double to int

process(1.5);  // ERROR: deleted — clear mistake rather than silent conversion
```

---

## noexcept

`noexcept` is a contract: the function will not propagate exceptions. If it does, `std::terminate` is called.

```cpp
// noexcept(true) — does not throw
void swap_values(int& a, int& b) noexcept {
    int tmp = a;
    a = b;
    b = tmp;
}

// noexcept(expr) — conditional
template<typename T>
void swap(T& a, T& b) noexcept(noexcept(T(std::move(a)))) {
    T tmp(std::move(a));
    a = std::move(b);
    b = std::move(tmp);
}

// std::vector uses noexcept to choose move vs copy
// If T's move constructor is noexcept, vector uses move during reallocation
// If not noexcept, vector copies instead (for exception safety)
```

### noexcept and move semantics

```cpp
class MyClass {
public:
    // CRITICAL: mark move ops noexcept so std::vector can use them
    MyClass(MyClass&&) noexcept = default;
    MyClass& operator=(MyClass&&) noexcept = default;
};

// Without noexcept: std::vector copies MyClass on reallocation — expensive
// With noexcept: std::vector moves — O(1) per element
```

### When to use noexcept

- Move constructors and move assignment operators — **always**
- Swap functions — **always**
- Destructors — automatically noexcept unless declared otherwise
- Simple getters and observers — if genuinely non-throwing
- Functions calling only noexcept functions — propagates naturally

---

## Attributes

### `[[nodiscard]]`

```cpp
// C++17: function level
[[nodiscard]] std::error_code connect(std::string_view host);

// C++20: with reason string
[[nodiscard("check for connection errors")]]
std::error_code connect(std::string_view host);

// C++17: type level — all functions returning this type are nodiscard
struct [[nodiscard]] ErrorCode {
    int code;
};

ErrorCode do_something();
do_something();  // Warning: result ignored
```

### `[[likely]]` and `[[unlikely]]` (C++20)

```cpp
// Hint the branch predictor / optimiser
void process(int x) {
    if (x == 0) [[unlikely]] {
        handle_zero_case();
        return;
    }
    // common case
    normal_process(x);
}

// In tight loops
for (int i = 0; i < n; ++i) {
    if (data[i] != SENTINEL) [[likely]] {
        process(data[i]);
    }
}
```

### `[[deprecated]]`

```cpp
[[deprecated("Use new_api() instead")]]
void old_api();

[[deprecated]] void also_old();
```

### `[[maybe_unused]]`

```cpp
void f([[maybe_unused]] int debug_param) {
    // Suppresses unused parameter warning in release builds
    assert(debug_param >= 0);  // only used in debug
}
```

---

## std::function vs Templates vs Function Pointers

### Function pointers

```cpp
// C-style: fast, no heap, no overhead, but inflexible
using Comparator = bool(*)(int, int);
bool less_than(int a, int b) { return a < b; }

void sort_array(int* arr, int n, Comparator cmp) {
    // ... use cmp(a, b)
}
sort_array(arr, n, less_than);
// Cannot pass lambda with capture to function pointer!
```

### `std::function`

```cpp
#include <functional>
#include <string>

// Type-erased callable — flexible but has overhead
// - Heap allocation for large closures
// - Virtual dispatch on call
// - Cannot inline

int counter = 0;
std::function<void()> tick = [&counter]() { ++counter; };
// Capturing lambda stored in std::function — may heap allocate

// Appropriate use: callback stored as member variable
class EventBus {
    std::function<void(const std::string&)> on_message_;
public:
    void set_handler(std::function<void(const std::string&)> h) {
        on_message_ = std::move(h);
    }
};
```

### Templates (fastest, most flexible, no overhead)

```cpp
// Template: inlined at call site, no overhead, works with any callable
template<typename Func>
void for_each(int* arr, int n, Func&& fn) {
    for (int i = 0; i < n; ++i) {
        fn(arr[i]);
    }
}

int arr[] = {1, 2, 3, 4, 5};
int sum = 0;
for_each(arr, 5, [&sum](int x) { sum += x; });  // inlined, no allocation
```

### Decision guide

| Situation | Choice |
|---|---|
| Template parameter, no type erasure needed | Template |
| Store heterogeneous callbacks in a container | `std::function` |
| C API compatibility | Function pointer |
| Stateful callback with small closure | `std::function` (SBO may avoid heap) |
| Hot path callback | Template (inlined) |
| C++23 small function overhead concern | `std::move_only_function` |

---

## Abbreviated Function Templates (C++20)

C++20 allows `auto` parameters in regular functions — they implicitly become function templates.

```cpp
// C++20: abbreviated template — each auto is a separate template parameter
auto add(auto a, auto b) {
    return a + b;
}
// Equivalent to:
// template<typename T, typename U>
// auto add(T a, U b) { return a + b; }

// With concepts (see Chapter 22):
auto process(std::integral auto value) {
    return value * 2;
}

// Combining:
auto max_element(std::ranges::range auto& container) {
    return *std::ranges::max_element(container);
}
```

---

## Practical Examples

### Production: asynchronous callback registry

```cpp
#include <functional>
#include <string>
#include <unordered_map>
#include <vector>

class CallbackRegistry {
public:
    using Handler = std::function<void(std::string_view)>;

    // Register returns a token for later removal
    [[nodiscard]] int on_event(std::string event_type, Handler handler) {
        int id = next_id_++;
        handlers_[std::move(event_type)].emplace_back(id, std::move(handler));
        return id;
    }

    void emit(std::string_view event_type, std::string_view data) {
        auto it = handlers_.find(std::string{event_type});
        if (it == handlers_.end()) return;
        for (auto& [id, handler] : it->second) {
            handler(data);
        }
    }

    void remove(std::string_view event_type, int id) {
        auto it = handlers_.find(std::string{event_type});
        if (it == handlers_.end()) return;
        auto& vec = it->second;
        vec.erase(
            std::remove_if(vec.begin(), vec.end(),
                [id](const auto& p){ return p.first == id; }),
            vec.end()
        );
    }

private:
    std::unordered_map<std::string, std::vector<std::pair<int, Handler>>> handlers_;
    int next_id_ = 0;
};
```

### Production: compile-time dispatch with if constexpr

```cpp
#include <type_traits>
#include <string>
#include <sstream>

template<typename T>
[[nodiscard]] std::string serialize(const T& value) {
    if constexpr (std::is_same_v<T, bool>) {
        return value ? "true" : "false";
    } else if constexpr (std::is_integral_v<T>) {
        return std::to_string(value);
    } else if constexpr (std::is_floating_point_v<T>) {
        std::ostringstream oss;
        oss << value;
        return oss.str();
    } else if constexpr (std::is_convertible_v<T, std::string_view>) {
        return std::string{std::string_view{value}};
    } else {
        static_assert(sizeof(T) == 0, "No serialisation for this type");
    }
}
```

---

## Common Mistakes

### Mistake 1: noexcept on functions that call throwing functions

```cpp
void read_file(const std::string& path) noexcept {
    std::ifstream f(path);
    if (!f) throw std::runtime_error("not found");  // CALLS std::terminate!
}
```

### Mistake 2: std::function in a hot loop

```cpp
// Slow: std::function virtual dispatch, potential heap alloc
std::function<int(int)> fn = [](int x) { return x * 2; };
for (int i = 0; i < 1'000'000; ++i) total += fn(i);

// Fast: template parameter — inlined
auto fn2 = [](int x) { return x * 2; };
for (int i = 0; i < 1'000'000; ++i) total += fn2(i);
```

### Mistake 3: Default arguments in virtual functions

```cpp
class Base {
    virtual void process(int x = 10) {}
};
class Derived : public Base {
    void process(int x = 20) override {}
};

Derived d;
Base& b = d;
b.process();  // x = 10 — default from Base, but CALLS Derived::process
              // Confusing: default from static type, dispatch on dynamic type
```

---

## Performance Notes

- `noexcept` allows the compiler to omit exception table entries — reduces binary size
- Move constructors marked `noexcept` allow `std::vector` to use moves during reallocation
- `std::function` has SBO (small buffer optimisation) — small closures avoid heap allocation; threshold is typically 16–32 bytes
- Template functions are inlined at the call site — zero overhead vs function pointer's indirect call overhead
- `[[likely]]`/`[[unlikely]]` hints improve branch prediction and code layout in hot paths

---

## Interview Questions

**Q: What is the difference between `noexcept` and `noexcept(false)`?**

A: `noexcept` or `noexcept(true)` declares the function will not propagate exceptions; `std::terminate` is called if it does. `noexcept(false)` (or no specification) means the function may throw. Destructors are implicitly `noexcept(true)`.

**Q: When should you use `std::function` vs a template parameter?**

A: Use `std::function` when you need to store a heterogeneous callable as a member variable, return it, or store multiple callbacks of different types in a container. Use a template parameter when the callable is only used locally or passed through — templates inline the call and eliminate overhead.

**Q: What happens if a `noexcept` function throws?**

A: `std::terminate()` is called immediately, bypassing stack unwinding. This is by design — it makes `noexcept` a strong contract useful for writing exception-safe code at higher levels.

**Q: What is the overload resolution ranking?**

A: Exact match > trivial conversions > promotions > standard conversions > user-defined conversions > variadic. The best viable candidate is selected; ambiguity causes a compile error.

---

## Summary

- Use `const T&` or views (`string_view`, `span`) for read-only expensive types
- Sink functions should take by value to allow move
- `noexcept` is a contract — mark move ops and swap as `noexcept`
- `[[nodiscard]]` prevents silent discarding of error codes and resources
- Prefer template parameters over `std::function` in hot paths
- `= delete` provides clear errors for forbidden operations
- C++20 abbreviated templates simplify generic function syntax

---

## Further Reading

- Meyers, S. — *Effective Modern C++*, Items 40–42 (concurrency + callables)
- *C++ Core Guidelines* — F: Functions section
- cppreference.com — Overload resolution, noexcept specifier
