# Chapter 54 — C++26 Preview

## Learning Objectives
- Survey major C++26 proposals accepted or likely to be accepted
- Understand `std::expected`, reflection, and pattern matching
- Know what is available now vs what requires C++26

---

## Already In C++23 (Widely Available)

```cpp
// std::expected<T, E> — error handling without exceptions
#include <expected>

std::expected<int, std::string> parse_int(std::string_view s) {
    int result{};
    auto [ptr, ec] = std::from_chars(s.data(), s.data() + s.size(), result);
    if (ec != std::errc{}) {
        return std::unexpected{"parse failed: " + std::string{s}};
    }
    return result;
}

auto result = parse_int("42");
if (result) {
    std::cout << *result << "\n";        // 42
} else {
    std::cerr << result.error() << "\n"; // error message
}

// Monadic operations:
auto doubled = parse_int("21")
    .transform([](int x){ return x * 2; })     // map success
    .or_else([](auto e){ return std::expected<int,std::string>{0}; }); // map error

// std::generator<T> — standard coroutine generator
#include <generator>
std::generator<int> fibonacci() {
    int a = 0, b = 1;
    while (true) {
        co_yield a;
        auto next = a + b;
        a = b;
        b = next;
    }
}

// std::print / std::println — type-safe formatted output
#include <print>
std::println("Hello, {}!", "World");   // no stream, direct to stdout
std::print(stderr, "Error: {}\n", msg);

// std::mdspan — multidimensional span
#include <mdspan>
std::vector<double> data(3 * 4);
std::mdspan<double, std::extents<int, 3, 4>> matrix{data.data()};
matrix[1, 2] = 42.0;  // row 1, col 2
```

---

## C++26 Major Features

### Static Reflection (P2996)

```cpp
// C++26: compile-time reflection (likely, not yet finalised)
#include <meta>

struct Point { int x, y, z; };

// Enumerate members at compile time:
consteval void print_members() {
    [:std::meta::members_of(^Point):] >> [](auto member) {
        std::println("Member: {}", std::meta::name_of(member));
    };
}

// Generate serialisation automatically:
template<typename T>
std::string auto_serialise(const T& obj) {
    std::string result = "{";
    bool first = true;
    [:std::meta::members_of(^T):] >> [&](auto member) {
        if (!first) result += ",";
        result += "\"" + std::string{std::meta::name_of(member)} + "\":";
        result += std::to_string(obj.[:member:]);
        first = false;
    };
    return result + "}";
}

// auto_serialise(Point{1,2,3}) → {"x":1,"y":2,"z":3}
```

### Pattern Matching (P2688)

```cpp
// C++26: inspect expression (proposed)
int x = get_value();
inspect(x) {
    0        => std::println("zero");
    1..=9    => std::println("single digit");
    10..=99  => std::println("two digits");
    _        => std::println("large");
};

// With structured types:
std::variant<int, std::string, double> v = get_variant();
inspect(v) {
    <int> i    => std::println("int: {}", i);
    <std::string> s => std::println("string: {}", s);
    <double> d => std::println("double: {}", d);
};
```

### Contracts (P2900)

```cpp
// C++26: design by contract (likely)
int sqrt_positive(int x)
    pre(x >= 0)    // precondition: caller's responsibility
    post(r: r >= 0) // postcondition: our promise
{
    return static_cast<int>(std::sqrt(x));
}

// Violation: configurable runtime check, assertion, UB, or ignore
```

### Other C++26 Features

```cpp
// Pack indexing (P2662):
template<typename... Ts>
auto first_element(Ts... ts) { return ts...[0]; }

// Structured binding pack (P1061):
auto [first, ...rest] = std::tuple{1, 2, 3, 4};

// std::execution (P2300) — sender/receiver async:
namespace ex = std::execution;
auto result = ex::sync_wait(
    ex::just(42)
    | ex::then([](int x){ return x * 2; })
    | ex::then([](int x){ return std::to_string(x); })
);
// result = std::optional<std::tuple<std::string>>{"84"}

// Hazard pointers (P2530) — safe lock-free memory reclamation
// Flat containers: std::flat_map, std::flat_set (C++23, already landed)
#include <flat_map>
std::flat_map<std::string, int> fm;  // sorted vector pair — cache-friendly
```

---

## Feature Availability Matrix

| Feature | Standard | GCC | Clang | MSVC |
|---|---|---|---|---|
| `std::expected` | C++23 | 12+ | 16+ | VS2022 17.5+ |
| `std::generator` | C++23 | 13+ | 17+ | VS2022 17.7+ |
| `std::print` | C++23 | 14+ | 18+ | VS2022 17.7+ |
| `std::mdspan` | C++23 | 13+ | 17+ | VS2022 17.4+ |
| `std::flat_map` | C++23 | 13+ | 18+ | VS2022 17.8+ |
| Static reflection | C++26 | TBD | TBD | TBD |
| Pattern matching | C++26 | TBD | TBD | TBD |
| Contracts | C++26 | TBD | TBD | TBD |
| `std::execution` | C++26 | TBD | TBD | TBD |

---

## Summary
- C++23: `std::expected`, `std::generator`, `std::print`, `std::mdspan` — available now
- C++26: static reflection (P2996), pattern matching (P2688), contracts (P2900), `std::execution` (P2300)
- Use `std::expected<T, E>` today — cleaner error handling without exceptions or optional
- `std::println` today — type-safe, faster than `printf`, no stream objects
- Follow WG21 (the C++ standards committee) and compiler release notes for C++26 availability
