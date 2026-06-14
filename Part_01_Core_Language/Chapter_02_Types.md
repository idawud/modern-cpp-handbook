# Chapter 02 — Types

## Learning Objectives

- Understand the C++ type system and its categories
- Use `auto`, `decltype`, and type deduction correctly
- Understand `std::optional`, `std::variant`, and `std::any` (C++17)
- Use fixed-width integer types correctly for portable code
- Understand `constexpr` and compile-time computation
- Apply structured bindings and `if constexpr`

---

## Table of Contents

1. [Background](#background)
2. [Fundamental Types](#fundamental-types)
3. [Type Deduction: auto and decltype](#type-deduction)
4. [Strong Typedefs and Newtype Pattern](#strong-typedefs)
5. [std::optional](#stdoptional)
6. [std::variant](#stdvariant)
7. [std::any](#stdany)
8. [constexpr and Compile-Time Computation](#constexpr)
9. [Structured Bindings](#structured-bindings)
10. [if constexpr](#if-constexpr)
11. [Practical Examples](#practical-examples)
12. [Production Usage](#production-usage)
13. [Common Mistakes](#common-mistakes)
14. [Performance Notes](#performance-notes)
15. [Interview Questions](#interview-questions)
16. [Summary](#summary)
17. [Further Reading](#further-reading)

---

## Background

C++ has a rich, expressive type system that is central to both safety and performance. Unlike dynamic languages where types are runtime properties, C++ types are resolved at compile time — enabling the compiler to generate optimal code and catch errors before the program runs.

Modern C++ (C++17/20) significantly improved the type system with:
- `std::optional`, `std::variant`, `std::any`
- `if constexpr` for compile-time branching
- Structured bindings
- Concept constraints on template parameters (C++20)
- `std::expected` (C++23)

---

## Fundamental Types

### Integer Types — Use Fixed-Width

Do not use `int`, `long`, `short` in systems code. Their widths are implementation-defined.

```cpp
#include <cstdint>
#include <cstddef>

// Fixed-width — always correct
int8_t   a = -1;
uint8_t  b = 255;
int16_t  c = 32767;
uint16_t d = 65535;
int32_t  e = 2'147'483'647;    // digit separators (C++14)
uint32_t f = 4'294'967'295U;
int64_t  g = 9'223'372'036'854'775'807LL;
uint64_t h = 18'446'744'073'709'551'615ULL;

// Sizes and offsets
std::size_t size = sizeof(double);         // for sizes
std::ptrdiff_t diff = ptr2 - ptr1;        // pointer arithmetic
std::intptr_t addr = reinterpret_cast<std::intptr_t>(ptr);  // pointer as int

// Least/fast variants (for when exact width doesn't matter)
int_fast32_t fast = 0;   // fastest int >= 32 bits on this platform
int_least16_t least = 0; // smallest int >= 16 bits
```

### Floating Point

```cpp
float  f32 = 3.14f;          // 32-bit IEEE 754
double f64 = 3.14159265358;  // 64-bit IEEE 754 (prefer this)
long double ld = 3.14L;      // platform-dependent (80-bit on x86)

// C++23: std::float16_t, std::float32_t, std::float64_t (when available)
```

### Character Types

```cpp
char     c  = 'A';          // signedness is implementation-defined
char8_t  u8 = u8'A';        // C++20: UTF-8 character
char16_t u16 = u'A';        // UTF-16
char32_t u32 = U'A';        // UTF-32
wchar_t  wc  = L'A';        // platform wide char (avoid in portable code)

std::string      s8  = "hello";
std::u8string    su8 = u8"hello";   // C++20
std::u16string   su16 = u"hello";
std::u32string   su32 = U"hello";
```

---

## Type Deduction

### `auto`

`auto` deduces the type of an initialiser, **stripping top-level const and references**.

```cpp
#include <vector>
#include <string>
#include <map>

int main() {
    auto i = 42;              // int
    auto d = 3.14;            // double
    auto s = std::string{"x"};// std::string
    auto& ri = i;             // int& — explicit ref

    // In range-for: ALWAYS use const auto& for read-only
    std::vector<std::string> names{"Alice", "Bob"};
    for (const auto& name : names) { /* no copy */ }
    for (auto name : names)        { /* copies each string! */ }

    // auto with maps
    std::map<std::string, int> scores{{"Alice", 95}, {"Bob", 87}};
    for (const auto& [name, score] : scores) {  // structured binding
        // name: const std::string&, score: const int&
    }
}
```

### `auto` return type deduction

```cpp
// C++14: auto return deduction
auto add(int a, int b) { return a + b; }  // deduced as int

// C++11: trailing return type (useful for complex types)
auto make_pair_of(int x) -> std::pair<int, int> {
    return {x, x * 2};
}

// C++20: abbreviated function templates
auto max_val(auto a, auto b) {
    return a > b ? a : b;
}
```

### `decltype`

`decltype` returns the exact declared type of an expression, including references.

```cpp
int x = 5;
int& rx = x;

decltype(x)   a = x;    // int
decltype(rx)  b = x;    // int& — preserves reference
decltype((x)) c = x;    // int& — parenthesised lvalue → ref

// Useful for forwarding return types
template<typename Container>
auto front(Container& c) -> decltype(c.front()) {
    return c.front();
}
```

### `decltype(auto)`

`decltype(auto)` deduces as `decltype` of the return expression — preserving references and const.

```cpp
int value = 42;
int& ref = value;

auto        copy   = ref;          // int — strips ref
decltype(auto) also_ref = ref;     // int& — preserves ref

// Perfect forwarding return
template<typename F, typename... Args>
decltype(auto) call(F&& f, Args&&... args) {
    return std::forward<F>(f)(std::forward<Args>(args)...);
}
```

---

## Strong Typedefs

Raw `typedef` or `using` aliases create weak aliases — the compiler treats them identically. For safety, use the newtype pattern:

```cpp
#include <compare>

// Weak alias — compiler sees them as the same type
using UserId   = uint64_t;
using ProductId = uint64_t;

void ship(UserId user, ProductId product) {}

UserId u{1};
ProductId p{2};
ship(p, u);  // COMPILES — wrong order, no warning

// Strong typedef via CRTP wrapper
template<typename Tag, typename T>
class StrongTypedef {
public:
    explicit StrongTypedef(T v) : value_(v) {}
    T get() const noexcept { return value_; }
    auto operator<=>(const StrongTypedef&) const = default;
private:
    T value_;
};

struct UserIdTag {};
struct ProductIdTag {};
using StrongUserId    = StrongTypedef<UserIdTag,    uint64_t>;
using StrongProductId = StrongTypedef<ProductIdTag, uint64_t>;

void ship_safe(StrongUserId user, StrongProductId product) {}

StrongUserId su{1};
StrongProductId sp{2};
// ship_safe(sp, su);  // COMPILE ERROR — correct!
ship_safe(su, sp);     // fine
```

---

## std::optional

`std::optional<T>` represents a value that may or may not be present. It is the modern replacement for sentinel values, nullable pointers, and `bool` out-params.

```cpp
#include <optional>
#include <string>
#include <charconv>
#include <iostream>

// Instead of: int parse(const std::string& s, bool& ok)
std::optional<int> parse_int(std::string_view s) {
    int result{};
    auto [ptr, ec] = std::from_chars(s.data(), s.data() + s.size(), result);
    if (ec != std::errc{}) return std::nullopt;
    return result;
}

int main() {
    if (auto val = parse_int("42")) {
        std::cout << "Parsed: " << *val << "\n";
    } else {
        std::cout << "Parse failed\n";
    }

    // value_or: provide a default
    auto result = parse_int("bad").value_or(-1);

    // monadic operations (C++23)
    // auto doubled = parse_int("21").transform([](int v){ return v * 2; });
}
```

### `optional` storage

`std::optional<T>` stores `T` **in-place** (no heap allocation) plus a boolean flag. Size is `sizeof(T) + alignment_padding + 1` (roughly).

```cpp
#include <optional>
static_assert(sizeof(std::optional<int>) == 8);  // 4 bytes + 4 padding
```

### When NOT to use optional

- For error types that carry a reason — use `std::expected<T, E>` (C++23) or `std::variant<T, Error>`
- For polymorphic nullable — use `std::unique_ptr<T>`
- Do not use `std::optional<std::reference_wrapper<T>>` — it's confusing; use `T*` or `std::optional<std::reference_wrapper<T>>`

---

## std::variant

`std::variant<Ts...>` is a type-safe union. Exactly one alternative is active at any time.

```cpp
#include <variant>
#include <string>
#include <iostream>

using Result = std::variant<int, std::string, double>;

Result compute(int mode) {
    switch (mode) {
        case 0: return 42;
        case 1: return std::string{"error: bad input"};
        default: return 3.14;
    }
}

int main() {
    auto r = compute(0);

    // std::visit with overloaded lambdas
    std::visit([](auto&& val) {
        using T = std::decay_t<decltype(val)>;
        if constexpr (std::is_same_v<T, int>) {
            std::cout << "int: " << val << "\n";
        } else if constexpr (std::is_same_v<T, std::string>) {
            std::cout << "string: " << val << "\n";
        } else {
            std::cout << "double: " << val << "\n";
        }
    }, r);

    // Index-based check
    if (std::holds_alternative<int>(r)) {
        std::cout << "Got int: " << std::get<int>(r) << "\n";
    }

    // get_if (no-throw)
    if (auto* s = std::get_if<std::string>(&r)) {
        std::cout << "String: " << *s << "\n";
    }
}
```

### Overloaded visitor pattern

```cpp
template<typename... Ts>
struct overloaded : Ts... { using Ts::operator()...; };

// C++17 deduction guide (not needed in C++20+)
template<typename... Ts>
overloaded(Ts...) -> overloaded<Ts...>;

std::variant<int, std::string> v = 42;
std::visit(overloaded{
    [](int i)               { std::cout << "int: " << i; },
    [](const std::string& s){ std::cout << "str: " << s; }
}, v);
```

---

## std::any

`std::any` holds a value of any type with type erasure. Unlike `variant`, the set of types need not be known at compile time.

```cpp
#include <any>
#include <string>
#include <iostream>

std::any config_value = 42;
config_value = std::string{"hello"};    // can change type
config_value = 3.14;

// Type-safe access
try {
    double d = std::any_cast<double>(config_value);
    std::cout << d << "\n";
} catch (const std::bad_any_cast& e) {
    std::cerr << "Wrong type\n";
}

// Non-throwing pointer form
if (auto* p = std::any_cast<double>(&config_value)) {
    std::cout << *p << "\n";
}
```

**When to use `std::any`:** Plugin systems, configuration maps, scripting bridges. Avoid in hot paths — it uses heap allocation for types larger than `void*`.

---

## constexpr and Compile-Time Computation

`constexpr` tells the compiler a function or variable **may** be evaluated at compile time. C++20 greatly expanded `constexpr` to allow dynamic allocation, virtual functions, and `try`/`catch` in constexpr contexts.

```cpp
#include <array>
#include <algorithm>
#include <numeric>

// C++17: constexpr if — branching based on type at compile time
template<typename T>
constexpr T clamp_value(T val, T lo, T hi) {
    return val < lo ? lo : (val > hi ? hi : val);
}

// C++20: consteval — MUST evaluate at compile time
consteval int square(int n) { return n * n; }
static_assert(square(5) == 25);
// int x = 5; square(x);  // ERROR: x not constexpr

// C++20: constinit — guaranteed compile-time initialisation (not const)
constinit int global_counter = 0;

// Complex constexpr (C++20)
constexpr auto compute_lookup() {
    std::array<int, 256> table{};
    for (int i = 0; i < 256; ++i) {
        table[i] = i * i % 97;
    }
    return table;
}
constexpr auto lookup = compute_lookup();

static_assert(lookup[10] == 100 % 97);
```

### constexpr vs runtime performance

```cpp
#include <cmath>

// Evaluated at compile time — zero runtime cost
constexpr double PI = 3.14159265358979323846;
constexpr double TAU = 2.0 * PI;
constexpr double to_radians(double degrees) noexcept {
    return degrees * PI / 180.0;
}
constexpr double ANGLE_45_RAD = to_radians(45.0);

// Lookup table built at compile time, used at runtime
static constexpr auto SIN_TABLE = []() constexpr {
    std::array<float, 360> t{};
    // Note: std::sin is not constexpr in standard, use approximation
    // (or use C++23 <cmath> extensions)
    return t;
}();
```

---

## Structured Bindings

C++17 structured bindings decompose tuples, pairs, arrays, and aggregate structs.

```cpp
#include <map>
#include <string>
#include <tuple>
#include <utility>

// Pair
auto [key, value] = std::make_pair("answer", 42);

// Tuple
auto [x, y, z] = std::make_tuple(1, 2.0, "three");

// Map iteration (most common use)
std::map<std::string, int> scores{{"Alice", 95}, {"Bob", 87}};
for (auto& [name, score] : scores) {
    score += 5;  // mutate via non-const binding
}

// Struct (aggregate)
struct Point3D { float x, y, z; };
Point3D p{1.0f, 2.0f, 3.0f};
auto [px, py, pz] = p;

// From functions returning pair
auto [it, inserted] = scores.insert({"Charlie", 90});
if (!inserted) { /* duplicate */ }

// C++20: structured bindings in lambda captures
auto [a, b] = std::make_pair(1, 2);
auto fn = [a, b]() { return a + b; };
```

---

## if constexpr

`if constexpr` evaluates the condition at compile time. The discarded branch is not instantiated — enabling template specialisation without full specialisation.

```cpp
#include <type_traits>
#include <string>
#include <iostream>

template<typename T>
std::string to_string_smart(const T& val) {
    if constexpr (std::is_integral_v<T>) {
        return std::to_string(val);
    } else if constexpr (std::is_floating_point_v<T>) {
        return std::to_string(val);
    } else if constexpr (std::is_same_v<T, std::string>) {
        return val;
    } else {
        // std::string does not have .to_str(), but this branch
        // is discarded for T=int, so it won't fail
        return val.to_str();
    }
}

// Without if constexpr, you'd need full template specialisations
// or SFINAE — much more verbose

int main() {
    std::cout << to_string_smart(42) << "\n";
    std::cout << to_string_smart(3.14) << "\n";
    std::cout << to_string_smart(std::string{"hello"}) << "\n";
}
```

---

## Practical Examples

### Production-grade result type (pre-C++23)

```cpp
#include <variant>
#include <string>
#include <system_error>

template<typename T>
class Result {
public:
    static Result ok(T value) {
        Result r;
        r.data_ = std::move(value);
        return r;
    }

    static Result err(std::error_code ec) {
        Result r;
        r.data_ = ec;
        return r;
    }

    [[nodiscard]] bool is_ok()  const noexcept { return std::holds_alternative<T>(data_); }
    [[nodiscard]] bool is_err() const noexcept { return !is_ok(); }

    [[nodiscard]] const T& value() const & { return std::get<T>(data_); }
    [[nodiscard]] T        value() &&      { return std::get<T>(std::move(data_)); }

    [[nodiscard]] std::error_code error() const {
        return std::get<std::error_code>(data_);
    }

private:
    std::variant<T, std::error_code> data_;
};

Result<std::string> read_file(const std::string& path) {
    if (path.empty()) {
        return Result<std::string>::err(
            std::make_error_code(std::errc::invalid_argument));
    }
    return Result<std::string>::ok("file contents");
}
```

### Type-safe configuration map

```cpp
#include <unordered_map>
#include <string>
#include <variant>
#include <optional>
#include <stdexcept>

class Config {
public:
    using Value = std::variant<bool, int64_t, double, std::string>;

    void set(std::string key, Value val) {
        store_[std::move(key)] = std::move(val);
    }

    template<typename T>
    [[nodiscard]] std::optional<T> get(const std::string& key) const {
        auto it = store_.find(key);
        if (it == store_.end()) return std::nullopt;
        if (auto* p = std::get_if<T>(&it->second)) return *p;
        return std::nullopt;
    }

    template<typename T>
    [[nodiscard]] T get_or(const std::string& key, T default_val) const {
        return get<T>(key).value_or(std::move(default_val));
    }

private:
    std::unordered_map<std::string, Value> store_;
};

int main() {
    Config cfg;
    cfg.set("max_connections", int64_t{100});
    cfg.set("host", std::string{"localhost"});
    cfg.set("debug", true);

    auto host = cfg.get_or<std::string>("host", "127.0.0.1");
    auto timeout = cfg.get_or<int64_t>("timeout", 30);
}
```

---

## Production Usage

- Use `std::optional` for nullable values — it documents intent better than sentinel values or null pointers
- Use `std::variant` for sum types / tagged unions — avoids inheritance hierarchies for simple discriminated unions
- Use fixed-width integers (`int32_t`, `uint64_t`) in all protocol/network/file code
- Use `constexpr` for lookup tables, mathematical constants, and compile-time validation
- Apply `if constexpr` in templates to avoid explicit specialisations for common type branches
- Prefer `std::expected<T, E>` (C++23) over `std::variant<T, Error>` for function results

---

## Common Mistakes

### Mistake 1: Using `auto` loses const/ref

```cpp
const std::string& get_name() { static std::string n = "Bob"; return n; }

auto name = get_name();         // std::string — COPY (strips const, ref)
const auto& name2 = get_name(); // const std::string& — correct
auto& name3 = get_name();       // const std::string& — auto deduces correctly here
```

### Mistake 2: optional vs pointer confusion

```cpp
std::optional<int> opt = std::nullopt;
int val = *opt;  // UB: accessing value of disengaged optional — use opt.value() which throws
```

### Mistake 3: variant throws on wrong get

```cpp
std::variant<int, std::string> v = 42;
std::get<std::string>(v);  // throws std::bad_variant_access
// Use std::get_if or std::holds_alternative first
```

---

## Performance Notes

- `std::optional<T>`: stack-allocated, zero-overhead when value is present except for the bool flag
- `std::variant<Ts...>`: size = largest Ts + alignment; no heap allocation; `std::visit` can be compiled to a jump table
- `std::any`: heap-allocates types larger than `sizeof(void*)`; use only where type must be unknown at compile time
- `constexpr` tables: move computation from runtime to compile time; large tables increase binary size
- `if constexpr`: zero runtime cost; discarded branches are not compiled

---

## Interview Questions

**Q: What is the difference between `auto` and `decltype(auto)`?**

A: `auto` strips top-level const and references from the deduced type. `decltype(auto)` deduces using `decltype` rules — preserving references and const. Critical for returning references from wrapper functions.

**Q: When would you use `std::variant` over inheritance?**

A: When the set of types is closed (known at compile time), when you want value semantics and stack allocation, when you want exhaustive pattern matching via `std::visit`, or when the types share no meaningful base class. Inheritance suits open hierarchies with runtime extension.

**Q: What is `consteval` and how does it differ from `constexpr`?**

A: `consteval` (C++20) mandates compile-time evaluation — calling a `consteval` function with a non-constant argument is a compile error. `constexpr` functions may be evaluated at compile time or runtime depending on context.

**Q: What does `std::optional<T>` store and what is its size?**

A: It stores `T` in-place (no heap) plus a boolean flag, with appropriate alignment padding. Size is typically `sizeof(T)` rounded up to alignment + 1 byte for the flag, further padded.

---

## Summary

- Use fixed-width integers in systems, protocol, and serialisation code
- `auto` deduces type but strips const/ref; use `const auto&` in range-for loops
- `decltype(auto)` preserves references for perfect forwarding
- `std::optional`: nullable value, stack-allocated, no sentinel hacks
- `std::variant`: type-safe discriminated union, exhaustive visitation
- `std::any`: type-erased value, use sparingly (heap allocation)
- `constexpr` / `consteval`: move computation to compile time
- `if constexpr`: compile-time branching in templates
- Structured bindings: clean decomposition of pairs, tuples, structs

---

## Further Reading

- *cppreference.com* — `std::optional`, `std::variant`, `std::any`
- Stepanov, A. — *Elements of Programming*
- Meyers, S. — *Effective Modern C++*, Items 1–6 (auto and type deduction)
- C++23 `std::expected` — P0323
