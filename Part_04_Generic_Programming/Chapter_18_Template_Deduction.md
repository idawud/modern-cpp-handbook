# Chapter 18 — Template Deduction

## Learning Objectives
- Understand template argument deduction rules fully
- Master deduction guides (CTAD)
- Understand `std::decay` and deduction edge cases

---

## Template Argument Deduction Rules

The compiler deduces template arguments from function call arguments. Deduction strips references and top-level cv-qualifiers from the parameter:

```cpp
template<typename T>
void f(T param);         // T deduced by value — strips const, ref

template<typename T>
void g(T& param);        // T deduced as reference (preserves const)

template<typename T>
void h(T&& param);       // forwarding reference — deduces as ref or value

int x = 42;
const int cx = x;
const int& rx = x;

f(x);   // T = int
f(cx);  // T = int  (const stripped)
f(rx);  // T = int  (const and ref stripped)

g(x);   // T = int,       param: int&
g(cx);  // T = const int, param: const int&
g(rx);  // T = const int, param: const int&

h(x);   // T = int&,  param: int&   (lvalue: T deduced as ref)
h(cx);  // T = const int&, param: const int&
h(42);  // T = int,   param: int&&  (rvalue: T deduced as non-ref)
```

### Array and function decay

```cpp
template<typename T>
void by_value(T param);   // arrays and functions decay to pointer

template<typename T>
void by_ref(T& param);    // arrays and functions do NOT decay

int arr[5]{};
by_value(arr);   // T = int* (decays)
by_ref(arr);     // T = int[5] (no decay — full type preserved)

// Get array size:
template<typename T, std::size_t N>
constexpr std::size_t array_size(T (&)[N]) noexcept { return N; }
int data[] = {1, 2, 3, 4, 5};
static_assert(array_size(data) == 5);
```

---

## Class Template Argument Deduction (CTAD)

CTAD (C++17) deduces class template arguments from constructor arguments.

```cpp
#include <utility>
#include <vector>
#include <memory>

// C++17 CTAD — built-in deduction guides:
std::vector v{1, 2, 3};           // vector<int>
std::pair   p{1, 3.14};           // pair<int, double>
std::optional o{42};              // optional<int>

// Custom deduction guide:
template<typename T>
class Wrapper {
public:
    explicit Wrapper(T val) : val_{val} {}
    T val_;
};

// Guide: deduce T from constructor argument
template<typename T>
Wrapper(T) -> Wrapper<T>;

Wrapper w1{42};         // Wrapper<int>
Wrapper w2{3.14};       // Wrapper<double>
Wrapper w3{"hello"};    // Wrapper<const char*>

// Guide for type transformation:
template<typename T>
Wrapper(std::reference_wrapper<T>) -> Wrapper<T&>;
```

---

## `std::decay` and Related Traits

```cpp
#include <type_traits>

// decay: applies array-to-pointer, function-to-pointer, removes cv-qual + ref
// Useful when you want "the type you'd get from auto x = expr"
static_assert(std::is_same_v<std::decay_t<int&>,        int>);
static_assert(std::is_same_v<std::decay_t<const int>,   int>);
static_assert(std::is_same_v<std::decay_t<int[3]>,      int*>);
static_assert(std::is_same_v<std::decay_t<int(double)>, int(*)(double)>);

// remove_reference:
static_assert(std::is_same_v<std::remove_reference_t<int&>,  int>);
static_assert(std::is_same_v<std::remove_reference_t<int&&>, int>);

// remove_cv:
static_assert(std::is_same_v<std::remove_cv_t<const volatile int>, int>);

// Common pattern: capture exact type in generic lambda:
auto fn = [](auto&& val) {
    using T = std::decay_t<decltype(val)>;  // T = "clean" type
    static_assert(!std::is_reference_v<T>);
};
```

---

## Deduction Failure and `std::enable_if`

When deduction fails, SFINAE kicks in (see Chapter 19). But with C++20 Concepts (Chapter 22), this is cleaner:

```cpp
// Pre-C++20: enable_if to constrain
template<typename T,
         typename = std::enable_if_t<std::is_integral_v<T>>>
T double_it(T x) { return x * 2; }

// C++20: Concepts (preferred)
template<std::integral T>
T double_it(T x) { return x * 2; }
```

---

## Interview Questions

**Q: What is the difference between deduction for `T` vs `T&` vs `T&&` parameters?**
A: `T` strips reference and top-level const — deduces the "value type". `T&` preserves const but not reference — deduces `const T` or `T`. `T&&` (forwarding reference) deduces as `T&` for lvalues and `T` (non-ref) for rvalues — enabling perfect forwarding.

**Q: What is CTAD and when was it added?**
A: Class Template Argument Deduction (C++17) allows omitting template arguments when they can be deduced from constructor arguments, with optional explicit deduction guides.

---

## Summary
- `T` param: strips const and ref (value semantics)
- `T&` param: preserves const, no ref (lvalue only)
- `T&&` param: forwarding reference — deduces full type including ref-ness
- `std::decay_t<T>`: get the "auto copy" type
- CTAD: deduce class template args from constructors (C++17)
- Deduction guides: explicit rules for CTAD
