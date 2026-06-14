# Chapter 05 — Lambdas

## Learning Objectives

- Understand lambda capture mechanics completely
- Use generic lambdas, recursive lambdas, and immediately invoked lambdas
- Understand lambda types and when to use `auto` vs `std::function`
- Apply C++20 lambda improvements: template parameters, consteval lambdas
- Use lambdas effectively in algorithm and coroutine contexts

---

## Table of Contents

1. [Background](#background)
2. [Lambda Anatomy](#anatomy)
3. [Capture Modes](#capture-modes)
4. [Generic Lambdas (C++14/20)](#generic-lambdas)
5. [Lambda as State Machine](#state-machine)
6. [Immediately Invoked Lambdas (IIFE)](#iife)
7. [Recursive Lambdas](#recursive-lambdas)
8. [C++20 Lambda Features](#cpp20)
9. [Practical Examples](#practical-examples)
10. [Common Mistakes](#common-mistakes)
11. [Performance Notes](#performance-notes)
12. [Interview Questions](#interview-questions)
13. [Summary](#summary)
14. [Further Reading](#further-reading)

---

## Background

Lambdas are syntactic sugar for anonymous function objects (functors). The compiler generates a unique closure type for each lambda expression. Understanding this lets you reason about their performance, capture semantics, and composition.

---

## Lambda Anatomy

```cpp
[capture-list](parameters) specifiers -> return_type { body }
//   |              |           |             |           |
//   |              |           |             |           function body
//   |              |           |             optional explicit return type
//   |              |           noexcept, mutable, constexpr, consteval
//   |              function parameters
//   variables captured from enclosing scope

// Minimal:
auto f = []{ return 42; };

// Full:
int offset = 10;
auto add = [offset](int x) mutable noexcept -> int {
    offset += 1;  // mutable: can modify captured copy
    return x + offset;
};
```

### What the compiler generates

```cpp
int threshold = 5;
auto greater_than = [threshold](int x) { return x > threshold; };

// Compiler generates something like:
class __lambda_42 {
public:
    __lambda_42(int t) : threshold(t) {}
    bool operator()(int x) const { return x > threshold; }
private:
    int threshold;
};
auto greater_than = __lambda_42{threshold};
```

---

## Capture Modes

### Capture by value `[=]` and `[var]`

```cpp
int x = 5, y = 10;

auto f = [x, y]{ return x + y; };     // captures copies of x and y
// x and y inside lambda are independent of the originals

auto g = [=]{ return x + y; };        // captures ALL used vars by value

// Modifying captured copy requires `mutable`
auto h = [x]() mutable { ++x; return x; };  // modifies copy, not original
```

### Capture by reference `[&]` and `[&var]`

```cpp
int count = 0;
auto increment = [&count]{ ++count; };  // reference to count

increment();
increment();
std::cout << count;  // 2 — original modified

auto g = [&]{ count = 0; };  // captures ALL used vars by reference
                              // DANGEROUS: g may outlive captured vars
```

### Mixed capture

```cpp
int x = 1, y = 2, z = 3;

// Specific: x by copy, y and z by ref
auto f = [x, &y, &z]{ return x + y + z; };

// Default by ref, x by value:
auto g = [&, x]{ return x + y + z; };  // x by value, y/z by ref

// Default by value, y by ref:
auto h = [=, &y]{ return x + y + z; };  // x/z by value, y by ref
```

### Capture of `this`

```cpp
class Widget {
    int value_ = 42;
    std::function<int()> make_getter() {
        return [this]{ return value_; };         // captures this pointer
        // return [*this]{ return value_; };     // C++17: captures copy of *this
    }
};

// [*this] is important for async callbacks:
class Server {
    std::string host_;
    void schedule_reconnect() {
        // [*this]: lambda holds a COPY — safe even if Server is destroyed
        timer_.post([*this]() mutable {
            connect(host_);
        });
    }
};
```

### Capture of structured bindings (C++20)

```cpp
auto [key, value] = get_entry();
// C++17: structured bindings NOT directly capturable
// C++20: they are:
auto fn = [key, value]{ process(key, value); };  // C++20 OK
```

---

## Generic Lambdas

### C++14: `auto` parameters

```cpp
// auto parameter = template parameter per use
auto add = [](auto a, auto b) { return a + b; };

add(1, 2);         // instantiated for int, int
add(1.0, 2.0);     // instantiated for double, double
add(1, 2.0);       // int + double
```

### C++20: explicit template parameters in lambdas

```cpp
// C++20: explicit template parameter list
auto typed_add = []<typename T>(T a, T b) -> T { return a + b; };

// Constrain with concepts:
auto integral_add = []<std::integral T>(T a, T b) { return a + b; };

// Variadic:
auto print_all = []<typename... Ts>(Ts&&... args) {
    ((std::cout << std::forward<Ts>(args) << " "), ...);
};

// Perfect forwarding in lambda:
auto forward_call = []<typename T>(T&& val) {
    process(std::forward<T>(val));
};
```

---

## Lambda as State Machine

Lambdas can encapsulate mutable state:

```cpp
#include <functional>

// Stateful counter
auto make_counter(int start = 0) {
    int count = start;
    return [count]() mutable { return count++; };
}

auto counter = make_counter(10);
counter();  // 10
counter();  // 11
counter();  // 12

// Rate limiter
auto make_rate_limiter(int max_per_second) {
    using Clock = std::chrono::steady_clock;
    int calls_this_second = 0;
    auto window_start = Clock::now();

    return [=]() mutable -> bool {
        auto now = Clock::now();
        if (now - window_start > std::chrono::seconds{1}) {
            window_start = now;
            calls_this_second = 0;
        }
        if (calls_this_second >= max_per_second) return false;
        ++calls_this_second;
        return true;
    };
}
```

---

## Immediately Invoked Lambdas (IIFE)

An immediately invoked function expression initialises a const variable with complex logic:

```cpp
#include <string>

// Classic: either/or initialisation
const std::string mode = []() -> std::string {
    const char* env = std::getenv("APP_MODE");
    if (env == nullptr) return "production";
    return env;
}();  // <-- immediately invoked

// Initialise const from switch (impossible otherwise)
const int status_code = [](std::string_view s) {
    if (s == "ok")      return 200;
    if (s == "missing") return 404;
    return 500;
}(get_status());

// Complex initialisation with multiple steps
const auto config = []() {
    Config c;
    c.host = "localhost";
    c.port = 8080;
    c.timeout = load_timeout_from_env().value_or(30);
    return c;
}();
```

---

## Recursive Lambdas

Lambdas don't have a name, so they cannot call themselves directly. Solutions:

### C++23: `this` in lambdas (deducing `this`)

```cpp
// C++23: deducing this — cleanest recursive lambda
auto fibonacci = [](this auto self, int n) -> int {
    if (n <= 1) return n;
    return self(n - 1) + self(n - 2);
};
std::cout << fibonacci(10) << "\n";  // 55
```

### Pre-C++23: std::function capture

```cpp
// Less efficient: std::function overhead
std::function<int(int)> fib;
fib = [&fib](int n) -> int {
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);
};
```

### Pre-C++23: Y-combinator

```cpp
// Efficient: no std::function overhead
auto Y = [](auto f) {
    return [f](auto... args) {
        return f(f, args...);
    };
};

auto fib = Y([](auto self, int n) -> int {
    if (n <= 1) return n;
    return self(self, n - 1) + self(self, n - 2);
});
```

---

## C++20 Lambda Features

### consteval lambdas

```cpp
auto square = []<typename T>(T x) consteval { return x * x; };
static_assert(square(5) == 25);
```

### Lambda in unevaluated contexts

```cpp
// C++20: lambdas allowed in unevaluated contexts
using Callback = decltype([](int){});

// Useful for decltype in member declarations:
struct Widget {
    decltype([](int x, int y){ return x < y; }) comparator;
};
```

### Stateless lambdas are convertible to function pointers

```cpp
// A capture-less lambda has an implicit conversion to function pointer
using IntFunc = int(*)(int);
IntFunc fp = [](int x) { return x * 2; };  // OK: no captures, convertible
// [x](int n){ return n + x; }  // NOT convertible: has capture
```

---

## Practical Examples

### Algorithm composition

```cpp
#include <vector>
#include <algorithm>
#include <ranges>
#include <string>

std::vector<std::string> names{"Alice", "Bob", "Charlie", "Dave", "Eve"};

// Filter and transform with lambdas
auto short_names = names
    | std::views::filter([](const std::string& s){ return s.length() <= 4; })
    | std::views::transform([](const std::string& s){
        std::string upper = s;
        std::ranges::transform(upper, upper.begin(), ::toupper);
        return upper;
      });

// Chained sort with composite comparator
std::vector<std::pair<std::string, int>> scores{
    {"Alice", 90}, {"Bob", 85}, {"Charlie", 90}, {"Dave", 85}
};

std::ranges::sort(scores, [](const auto& a, const auto& b) {
    if (a.second != b.second) return a.second > b.second;  // score desc
    return a.first < b.first;   // name asc on tie
});
```

### Event dispatcher with type-safe callbacks

```cpp
#include <functional>
#include <typeindex>
#include <unordered_map>
#include <vector>
#include <any>

class TypedEventBus {
public:
    template<typename Event>
    void subscribe(std::function<void(const Event&)> handler) {
        auto& handlers = handlers_[std::type_index(typeid(Event))];
        handlers.push_back([h = std::move(handler)](const std::any& e) {
            h(std::any_cast<const Event&>(e));
        });
    }

    template<typename Event>
    void publish(Event event) {
        auto it = handlers_.find(std::type_index(typeid(Event)));
        if (it == handlers_.end()) return;
        std::any wrapped = std::move(event);
        for (auto& handler : it->second) {
            handler(wrapped);
        }
    }

private:
    std::unordered_map<
        std::type_index,
        std::vector<std::function<void(const std::any&)>>
    > handlers_;
};

struct LoginEvent  { std::string user; };
struct LogoutEvent { std::string user; int64_t session_ms; };

int main() {
    TypedEventBus bus;

    bus.subscribe<LoginEvent>([](const LoginEvent& e) {
        std::cout << "Login: " << e.user << "\n";
    });

    bus.subscribe<LogoutEvent>([](const LogoutEvent& e) {
        std::cout << "Logout: " << e.user
                  << " (session: " << e.session_ms << "ms)\n";
    });

    bus.publish(LoginEvent{"alice"});
    bus.publish(LogoutEvent{"alice", 3600000});
}
```

---

## Common Mistakes

### Mistake 1: Dangling reference capture

```cpp
std::function<int()> make_adder(int x) {
    return [&x]{ return x + 1; };  // DANGER: x is a local parameter
    // x destroyed when make_adder returns — dangling reference
}

// Correct:
std::function<int()> make_adder(int x) {
    return [x]{ return x + 1; };  // capture by value
}
```

### Mistake 2: Capturing `this` in async code

```cpp
class Service {
    void schedule_work() {
        // If Service is destroyed before the callback runs:
        timer_.post([this]() {  // DANGER: this may dangle
            do_work();
        });

        // Safe: capture shared_ptr to extend lifetime
        auto self = shared_from_this();
        timer_.post([self]() {
            self->do_work();
        });
    }
};
```

### Mistake 3: `[=]` captures `this` implicitly in member functions

```cpp
class Widget {
    int value_ = 42;
    void f() {
        auto fn = [=]{ return value_; };  // captures 'this', not value_!
        // If Widget is destroyed, fn is dangling
    }
};

// Fix: use [*this] (C++17) or explicitly [value = value_]
void f() {
    auto fn = [v = value_]{ return v; };  // captures by value, safe
}
```

---

## Performance Notes

- Capture-less lambdas: convertible to function pointers, inlined by compiler, zero overhead
- Capture-by-value lambdas: stack-allocated if not stored in `std::function`, overhead is just the captured data
- `std::function<>` storage: SBO avoids heap for small closures (typically ≤32 bytes of captures)
- Generic lambdas generate separate instantiations per type — template overhead at compile time, not runtime
- C++23 `this` deduction in lambdas allows recursion without `std::function` overhead

---

## Interview Questions

**Q: What is a closure?**

A: A closure is a lambda plus its captured environment. The compiler generates a unique anonymous class (closure type) with data members for each captured variable and `operator()` for the body.

**Q: What is the difference between `[=]` and `[&]` capture?**

A: `[=]` captures all used variables by value (copies). `[&]` captures by reference — the lambda holds references to the original variables. `[&]` is more efficient for large objects but dangerous when the lambda outlives the captured variables.

**Q: Can a lambda be constexpr?**

A: Yes. A lambda is implicitly `constexpr` if its body meets `constexpr` requirements (C++17+). Explicit `consteval` is supported in C++20.

**Q: How do you write a recursive lambda before C++23?**

A: Use a Y-combinator pattern (pass self as parameter), or capture `std::function` by reference (slower due to overhead). C++23 `deducing this` (`this auto self`) is the cleanest solution.

---

## Summary

- Lambdas are anonymous function objects; the compiler generates a unique closure type
- Capture by value copies at capture time; capture by reference holds a reference — dangerous when lambda outlives scope
- `mutable` allows modification of captured-by-value variables
- `[*this]` (C++17) captures a copy of the object — safe for async callbacks
- Generic lambdas use `auto` or explicit template params (C++20)
- C++23 `deducing this` enables clean recursive lambdas
- IIFE pattern initialises complex const variables cleanly
- Prefer template parameters over `std::function` for performance-critical callbacks

---

## Further Reading

- Meyers, S. — *Effective Modern C++*, Items 31–34 (lambda expressions)
- cppreference.com — Lambda expressions
- P0847R7 — Deducing `this` (C++23)
- Arthur O'Dwyer — *Lambdas in C++20*
