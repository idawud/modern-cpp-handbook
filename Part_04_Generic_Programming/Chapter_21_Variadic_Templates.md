# Chapter 21 — Variadic Templates

## Learning Objectives
- Write functions and classes with variadic template parameters
- Apply fold expressions (C++17)
- Implement `std::tuple`-like structures
- Use `std::apply` and index sequences

---

## Background

Variadic templates allow a template to accept any number of type arguments. Combined with C++17 fold expressions, they replace recursive template metaprogramming with concise, readable code.

---

## Parameter Packs

```cpp
#include <iostream>
#include <string>
#include <utility>

// Function with variadic parameters
template<typename... Args>
void print_all(Args&&... args) {
    // sizeof...: number of elements in pack
    std::cout << sizeof...(args) << " arguments\n";

    // C++17 fold expression: apply operator to all args
    (std::cout << ... << args);     // left fold: ((cout << a1) << a2) << a3
    std::cout << "\n";
}

// With separator:
template<typename... Args>
void print_sep(Args&&... args) {
    bool first = true;
    auto print_one = [&](const auto& val) {
        if (!first) std::cout << ", ";
        std::cout << val;
        first = false;
    };
    (print_one(args), ...);  // comma fold expression
    std::cout << "\n";
}

int main() {
    print_all(1, "hello", 3.14, true);   // 4 arguments\n1hello3.141\n
    print_sep(1, "hello", 3.14);         // 1, hello, 3.14
}
```

---

## Fold Expressions (C++17)

```cpp
#include <type_traits>

// Unary right fold: (pack op ...)
template<typename... Ts>
auto sum(Ts... vals) {
    return (vals + ...);  // (a + (b + (c + ...)))
}

// Unary left fold: (... op pack)
template<typename... Ts>
auto product(Ts... vals) {
    return (... * vals);  // ((a * b) * c) ...
}

// Binary right fold with init: (pack op ... op init)
template<typename... Ts>
auto sum_with_init(Ts... vals) {
    return (vals + ... + 0);  // handles empty pack
}

// Logical folds:
template<typename... Ts>
bool all_positive(Ts... vals) {
    return (... && (vals > 0));  // short-circuit left fold
}

template<typename... Ts>
bool any_negative(Ts... vals) {
    return (... || (vals < 0));
}

// Comma fold for side effects:
template<typename F, typename... Args>
void for_each_arg(F&& fn, Args&&... args) {
    (fn(std::forward<Args>(args)), ...);  // call fn on each arg
}

for_each_arg([](const auto& x) { std::cout << x << "\n"; },
             1, "hello", 3.14);

// Type trait folds (C++17):
template<typename... Ts>
constexpr bool all_integral = (std::is_integral_v<Ts> && ...);

static_assert(all_integral<int, long, char>);
static_assert(!all_integral<int, double, char>);
```

---

## Variadic Class Templates

```cpp
#include <tuple>
#include <utility>
#include <type_traits>

// Type list at compile time:
template<typename... Ts>
struct TypeList {
    static constexpr std::size_t size = sizeof...(Ts);

    template<std::size_t I>
    using type_at = std::tuple_element_t<I, std::tuple<Ts...>>;
};

using MyTypes = TypeList<int, double, std::string>;
static_assert(MyTypes::size == 3);
static_assert(std::is_same_v<MyTypes::type_at<1>, double>);

// Recursive variadic class (pre-C++17 style, for understanding):
template<typename...>
struct TupleLike;

template<>
struct TupleLike<> {};  // base case: empty

template<typename Head, typename... Tail>
struct TupleLike<Head, Tail...> : TupleLike<Tail...> {
    Head head;
    explicit TupleLike(Head h, Tail... t) 
        : TupleLike<Tail...>(std::move(t)...), head(std::move(h)) {}
};
```

---

## std::tuple and std::apply

```cpp
#include <tuple>
#include <functional>
#include <array>

// Tuple basics:
auto t = std::make_tuple(1, "hello", 3.14);
auto [i, s, d] = t;                     // C++17 structured binding

std::get<0>(t);                          // 1
std::get<double>(t);                     // 3.14 (by type)

// std::apply: call function with tuple as args
auto fn = [](int a, const char* b, double c) {
    std::cout << a << " " << b << " " << c << "\n";
};
std::apply(fn, t);  // equivalent to fn(1, "hello", 3.14)

// Expand tuple into variadic template:
template<typename F, typename Tuple>
auto apply_transform(F&& fn, Tuple&& tup) {
    return std::apply(std::forward<F>(fn), std::forward<Tuple>(tup));
}

// tuple_cat: concatenate tuples
auto a = std::make_tuple(1, 2);
auto b = std::make_tuple("x", "y");
auto combined = std::tuple_cat(a, b);   // tuple<int,int,const char*,const char*>
```

---

## Index Sequences

`std::index_sequence` enables compile-time iteration over tuple indices:

```cpp
#include <tuple>
#include <utility>
#include <array>
#include <iostream>

// Print all tuple elements:
template<typename Tuple, std::size_t... Is>
void print_tuple_impl(const Tuple& t, std::index_sequence<Is...>) {
    ((std::cout << std::get<Is>(t) << " "), ...);  // fold
    std::cout << "\n";
}

template<typename... Ts>
void print_tuple(const std::tuple<Ts...>& t) {
    print_tuple_impl(t, std::make_index_sequence<sizeof...(Ts)>{});
}

// Convert tuple to array (if all elements same type):
template<typename T, typename Tuple, std::size_t... Is>
std::array<T, sizeof...(Is)>
tuple_to_array_impl(const Tuple& t, std::index_sequence<Is...>) {
    return {static_cast<T>(std::get<Is>(t))...};
}

template<typename T, typename... Ts>
auto tuple_to_array(const std::tuple<Ts...>& t) {
    return tuple_to_array_impl<T>(t, std::make_index_sequence<sizeof...(Ts)>{});
}

auto tup = std::make_tuple(1, 2, 3, 4);
auto arr = tuple_to_array<int>(tup);   // std::array<int,4>{1,2,3,4}
```

---

## Practical Examples

### Type-safe event system

```cpp
#include <tuple>
#include <functional>
#include <vector>
#include <typeindex>
#include <unordered_map>
#include <any>

// Variadic dispatcher: subscribe to multiple event types in one call
template<typename... Events>
class MultiSubscriber {
public:
    template<typename Handler>
    MultiSubscriber(Handler& bus, auto&&... handlers)
        requires (sizeof...(handlers) == sizeof...(Events))
    {
        // Fold: subscribe to each event type with corresponding handler
        auto subscribe_one = [&]<typename E, typename H>(H&& h) {
            bus.template subscribe<E>(std::forward<H>(h));
        };
        std::size_t i = 0;
        (subscribe_one.template operator()<Events>(std::forward<decltype(handlers)>(handlers)), ...);
    }
};
```

### Compile-time argument validation

```cpp
#include <type_traits>
#include <stdexcept>
#include <string>

// Enforce all args are strings at compile time
template<typename... Args>
std::string join(std::string_view sep, Args&&... args) {
    static_assert((std::is_convertible_v<Args, std::string_view> && ...),
                  "join: all arguments must be string-convertible");

    std::string result;
    bool first = true;
    auto add = [&](std::string_view sv) {
        if (!first) result += sep;
        result += sv;
        first = false;
    };
    (add(std::forward<Args>(args)), ...);
    return result;
}

auto s = join(", ", "one", "two", "three");  // "one, two, three"
// join(", ", 1, "two");  // compile error
```

---

## Common Mistakes

### Mistake 1: Forgetting to handle empty pack

```cpp
// sum() with no arguments: (... + ) is ill-formed
template<typename... Ts>
auto bad_sum(Ts... vals) {
    return (... + vals);  // ERROR if called with no args
}

// Fix: binary fold with init
template<typename... Ts>
auto good_sum(Ts... vals) {
    return (vals + ... + 0);  // OK: (0) when empty
}
```

### Mistake 2: Order of pack expansion

```cpp
template<typename... Ts>
void f(Ts... args) {
    // Each ... expands the WHOLE preceding pattern:
    auto vec = std::vector{args...};        // vector initialised with all args
    foo(bar(args)...);                      // foo(bar(a1), bar(a2), bar(a3))
    foo(bar(args...));                      // foo(bar(a1, a2, a3)) — different!
}
```

---

## Performance Notes

- Fold expressions: generate optimal code — compiler sees all iterations at compile time
- Variadic templates with many types: each unique parameter pack = separate instantiation
- `std::tuple` access: zero overhead with compile-time indices (get<N>)
- Index sequences: compile-time only, zero runtime cost

---

## Interview Questions

**Q: What is a fold expression?**
A: A C++17 feature that applies a binary operator to all elements of a parameter pack. Forms: unary left `(... op pack)`, unary right `(pack op ...)`, binary left `(init op ... op pack)`, binary right `(pack op ... op init)`.

**Q: How do you iterate over a parameter pack at compile time?**
A: Use a fold expression (C++17) for simple operations, or expand into an initialiser list/array with a comma fold. For index-based access, use `std::index_sequence` with a helper function accepting the sequence as a parameter.

**Q: What is `std::apply`?**
A: It calls a callable with the elements of a tuple as arguments. Equivalent to unpacking the tuple into the function call. Essential for bridging tuple-based generic code with regular functions.

---

## Summary
- Parameter packs: `typename... Ts`, `Ts... args`, `sizeof...(Ts)`
- Fold expressions: apply binary op to all pack elements — no recursion needed
- Binary fold with init handles empty packs safely
- `std::tuple` + `std::apply` + index sequences: tuple manipulation at compile time
- Comma fold for side effects: `(fn(args), ...)`
- C++17 fold expressions replaced most recursive variadic template patterns

---

## Further Reading
- Vandevoorde/Josuttis — *C++ Templates*, Chapter 4 (variadic templates)
- cppreference.com — Parameter pack, Fold expressions
- Arthur O'Dwyer — *Mastering the C++ parameter pack*
