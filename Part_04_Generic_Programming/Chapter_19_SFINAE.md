# Chapter 19 — SFINAE

## Learning Objectives
- Understand Substitution Failure Is Not An Error
- Use `std::enable_if`, `void_t`, and detection idiom
- Recognise when SFINAE applies vs hard errors
- Know when to replace SFINAE with C++20 Concepts

---

## Table of Contents
1. [Background](#background)
2. [How SFINAE Works](#how-sfinae-works)
3. [std::enable_if](#enable_if)
4. [void_t and Detection Idiom](#void_t)
5. [Tag Dispatch](#tag-dispatch)
6. [SFINAE on Return Types](#return-type-sfinae)
7. [Practical Examples](#practical-examples)
8. [Common Mistakes](#common-mistakes)
9. [Interview Questions](#interview-questions)
10. [Summary](#summary)

---

## Background

SFINAE — Substitution Failure Is Not An Error — is a rule that says: when the compiler tries to substitute template arguments and the result is ill-formed, this is **not a compile error**. Instead, that overload or specialisation is removed from the candidate set (it "fails silently"). SFINAE enables compile-time conditional compilation without explicit specialisations.

In C++20, Concepts (Chapter 22) replace most SFINAE uses with cleaner syntax. Understanding SFINAE remains essential for reading legacy code and library internals.

---

## How SFINAE Works

```cpp
#include <type_traits>
#include <iostream>

// Two overloads — one enabled for integral types, one for floating point:
template<typename T>
std::enable_if_t<std::is_integral_v<T>, std::string>
describe(T val) {
    return "integer: " + std::to_string(val);
}

template<typename T>
std::enable_if_t<std::is_floating_point_v<T>, std::string>
describe(T val) {
    return "float: " + std::to_string(val);
}

// When called with int:
//   - First overload: enable_if<true, string> = string  → valid candidate
//   - Second overload: enable_if<false, string> = SUBSTITUTION FAILURE
//     → removed from set (not an error)
// Result: first overload selected

int main() {
    std::cout << describe(42)   << "\n";  // integer: 42
    std::cout << describe(3.14) << "\n";  // float: 3.140000
    // describe("hello");  // ERROR: no matching overload (both fail SFINAE)
}
```

### What is substitutable vs hard error

SFINAE only applies in the **immediate context** of template argument substitution:

```cpp
template<typename T>
void f(typename T::type x);  // SFINAE: T::type may not exist

template<typename T>
void g(T x) {
    typename T::type y;  // NOT SFINAE: error inside function body = hard error
}
```

---

## std::enable_if

`std::enable_if<Condition, Type>` provides `::type = Type` if Condition is true, otherwise it has no `::type` member (SFINAE).

```cpp
#include <type_traits>

// Pattern 1: enable_if on return type
template<typename T>
std::enable_if_t<std::is_integral_v<T>, T>
abs_val(T x) { return x < 0 ? -x : x; }

// Pattern 2: enable_if as default template parameter (preferred for readability)
template<typename T,
         std::enable_if_t<std::is_integral_v<T>, int> = 0>
T abs_val2(T x) { return x < 0 ? -x : x; }

// Pattern 3: enable_if in parameter list (works for constructors)
template<typename T>
class NumericWrapper {
public:
    template<typename U,
             std::enable_if_t<std::is_convertible_v<U, T>, int> = 0>
    explicit NumericWrapper(U val) : val_(static_cast<T>(val)) {}

private:
    T val_;
};

// Negating conditions:
template<typename T,
         std::enable_if_t<!std::is_pointer_v<T>, int> = 0>
void safe_process(T val) { /* handle non-pointer */ }

// Combining conditions:
template<typename T,
         std::enable_if_t<
             std::is_integral_v<T> && sizeof(T) >= 4,
         int> = 0>
void process_large_int(T val) { /* int32_t or wider */ }
```

---

## void_t and Detection Idiom

`std::void_t<Ts...>` (C++17) maps any valid set of types to `void`. Used to detect whether a type has a certain member or operation.

```cpp
#include <type_traits>

// Primary template: type does NOT have begin() member
template<typename T, typename = void>
struct has_begin : std::false_type {};

// Partial specialisation: activated if T::begin() is well-formed
template<typename T>
struct has_begin<T, std::void_t<decltype(std::declval<T>().begin())>>
    : std::true_type {};

// Tests:
static_assert( has_begin<std::vector<int>>::value);
static_assert(!has_begin<int>::value);

// Detect multiple traits at once:
template<typename T, typename = void>
struct is_iterable : std::false_type {};

template<typename T>
struct is_iterable<T, std::void_t<
    decltype(std::declval<T>().begin()),
    decltype(std::declval<T>().end())
>> : std::true_type {};

// Detect operator<<:
template<typename T, typename = void>
struct is_printable : std::false_type {};

template<typename T>
struct is_printable<T, std::void_t<
    decltype(std::declval<std::ostream&>() << std::declval<T>())
>> : std::true_type {};

// Detection idiom: generic "has property" checker
template<template<typename> class Op, typename T, typename = void>
struct is_detected : std::false_type {};

template<template<typename> class Op, typename T>
struct is_detected<Op, T, std::void_t<Op<T>>> : std::true_type {};

// Usage:
template<typename T> using to_string_t = decltype(std::to_string(std::declval<T>()));
static_assert( is_detected<to_string_t, int>::value);
static_assert(!is_detected<to_string_t, std::vector<int>>::value);
```

---

## Tag Dispatch

Tag dispatch selects overloads based on type traits without `enable_if` — cleaner for algorithm specialisation:

```cpp
#include <iterator>
#include <type_traits>

// Implementation for random access iterators (fast)
template<typename It>
void advance_impl(It& it, int n, std::random_access_iterator_tag) {
    it += n;  // O(1)
}

// Implementation for bidirectional iterators
template<typename It>
void advance_impl(It& it, int n, std::bidirectional_iterator_tag) {
    if (n >= 0) while (n--) ++it;
    else        while (n++) --it;
}

// Implementation for input iterators (forward only)
template<typename It>
void advance_impl(It& it, int n, std::input_iterator_tag) {
    while (n-- > 0) ++it;
}

// Dispatcher: selects based on iterator category
template<typename It>
void my_advance(It& it, int n) {
    advance_impl(it, n, typename std::iterator_traits<It>::iterator_category{});
}

// Usage:
std::vector<int> v{1,2,3,4,5};
auto it = v.begin();
my_advance(it, 3);   // uses random_access_iterator_tag → O(1)

std::list<int> l{1,2,3,4,5};
auto lit = l.begin();
my_advance(lit, 3);  // uses bidirectional_iterator_tag → O(n)
```

---

## SFINAE on Return Types

```cpp
#include <type_traits>
#include <iostream>

// Detect toString() member:
template<typename T>
auto to_string_if_available(const T& val)
    -> decltype(val.toString())  // SFINAE: only participates if .toString() exists
{
    return val.toString();
}

// Fallback:
template<typename T>
std::string to_string_if_available(const T& val, ...) {  // ... lower priority
    return "<no toString>";
}

struct HasToString {
    std::string toString() const { return "custom"; }
};

struct NoToString {};

int main() {
    HasToString h;
    NoToString  n;
    std::cout << to_string_if_available(h) << "\n";  // custom
    std::cout << to_string_if_available(n) << "\n";  // <no toString>
}
```

---

## Practical Examples

### Conditional serialisation

```cpp
#include <type_traits>
#include <string>
#include <sstream>

// Serialise: use toString() if available, else operator<<, else fallback
template<typename T>
auto serialise(const T& val) -> decltype(val.toString()) {
    return val.toString();
}

template<typename T>
auto serialise(const T& val)
    -> std::enable_if_t<!std::is_class_v<T>, std::string>
{
    std::ostringstream oss;
    oss << val;
    return oss.str();
}

// Generic print for containers with begin/end:
template<typename T>
auto print_container(const T& c)
    -> std::void_t<decltype(c.begin()), decltype(c.end())>
{
    for (const auto& item : c) {
        std::cout << item << " ";
    }
    std::cout << "\n";
}
```

### SFINAE-based constructor for heterogeneous types

```cpp
template<typename T>
class SmartBox {
public:
    // Only accept types convertible to T, and not SmartBox<T> itself
    template<typename U,
             std::enable_if_t<
                 std::is_convertible_v<U, T> &&
                 !std::is_same_v<std::decay_t<U>, SmartBox<T>>,
             int> = 0>
    explicit SmartBox(U&& val) : value_(std::forward<U>(val)) {}

    T value_;
};
```

---

## Common Mistakes

### Mistake 1: SFINAE inside function body = hard error

```cpp
// WRONG: error in body is NOT SFINAE
template<typename T>
void f(T x) {
    typename T::value_type v;  // hard error if T has no value_type
}

// CORRECT: SFINAE in immediate context
template<typename T>
void f(T x, typename T::value_type* = nullptr) {
    // only called if T has value_type
}
```

### Mistake 2: Ambiguous enable_if overloads

```cpp
// WRONG: both enabled for float — ambiguity error
template<typename T, std::enable_if_t<std::is_arithmetic_v<T>, int> = 0>
void process(T x);

template<typename T, std::enable_if_t<std::is_floating_point_v<T>, int> = 0>
void process(T x);

// Both match float — compile error: ambiguous
// FIX: make conditions mutually exclusive
template<typename T, std::enable_if_t<std::is_integral_v<T>, int> = 0>
void process(T x);  // integral only

template<typename T, std::enable_if_t<std::is_floating_point_v<T>, int> = 0>
void process(T x);  // floating point only
```

---

## Performance Notes

- SFINAE is purely compile-time — zero runtime overhead
- Heavy SFINAE use significantly increases compile times
- C++20 Concepts (Chapter 22) are cleaner, produce better error messages, and often compile faster
- Use Concepts in new code; understand SFINAE for reading existing libraries

---

## Interview Questions

**Q: What does SFINAE stand for and what does it mean?**
A: Substitution Failure Is Not An Error. When the compiler substitutes template arguments and the result is invalid, instead of a hard compile error, the overload or specialisation is silently excluded from the candidate set.

**Q: What is `std::void_t` used for?**
A: `void_t<Ts...>` maps any valid type list to `void`. It's used with partial template specialisation to detect whether certain type expressions are valid — forming the basis of the detection idiom.

**Q: What is the difference between SFINAE and a hard error?**
A: SFINAE only applies in the immediate context of template argument substitution (return types, parameter types, template parameter lists). Errors inside function bodies are hard errors — they are not SFINAE-able.

**Q: When should you use tag dispatch vs `enable_if`?**
A: Tag dispatch is cleaner for dispatching algorithm variants by iterator/range category — it reads like regular overloading. `enable_if` is better for enabling/disabling a single function based on type traits. In C++20, prefer Concepts for both.

---

## Summary
- SFINAE: substitution failure removes the overload, not a compile error
- `enable_if<Cond, T>`: provides `::type = T` only if Cond is true
- `void_t<Ts...>`: detect validity of type expressions
- Detection idiom: check whether a type has a certain operation/member
- Tag dispatch: dispatch via empty tag types — avoids enable_if verbosity
- C++20 Concepts replace most SFINAE with cleaner, better-error-messaged constraints

---

## Further Reading
- cppreference.com — SFINAE, `std::enable_if`, `std::void_t`
- Vandevoorde/Josuttis — *C++ Templates*, Chapter 8 (SFINAE)
- Marshall Clow — *Detection Idiom* — C++ standard discussion
