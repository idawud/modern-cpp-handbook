# Chapter 17 — Templates

## Learning Objectives
- Write function and class templates correctly
- Understand template instantiation and specialisation
- Use non-type template parameters (NTTP) including C++20 extensions
- Apply template friends and nested types

---

## Background

Templates are C++'s mechanism for compile-time polymorphism. They generate code at compile time for each distinct set of template arguments — zero runtime overhead. Templates power the STL, Eigen, Boost, and virtually every major C++ library.

---

## Function Templates

```cpp
#include <concepts>
#include <cstring>
#include <string>

// Basic function template
template<typename T>
T max_val(T a, T b) { return a > b ? a : b; }

// Multiple type parameters
template<typename T, typename U>
auto add(T a, U b) -> decltype(a + b) { return a + b; }

// Explicit instantiation (force code generation in this TU)
template int max_val<int>(int, int);
template double max_val<double>(double, double);

// Explicit specialisation (special-case for a type)
template<>
const char* max_val<const char*>(const char* a, const char* b) {
    return std::strcmp(a, b) > 0 ? a : b;
}

// C++20: constrained template
template<std::totally_ordered T>
T clamp(T val, T lo, T hi) {
    return val < lo ? lo : (val > hi ? hi : val);
}
```

---

## Class Templates

```cpp
#include <utility>
#include <stdexcept>

template<typename T, std::size_t N>
class FixedQueue {
public:
    using value_type    = T;
    using size_type     = std::size_t;

    void push(T value) {
        if (size_ == N) throw std::overflow_error{"queue full"};
        data_[(head_ + size_) % N] = std::move(value);
        ++size_;
    }

    T pop() {
        if (size_ == 0) throw std::underflow_error{"queue empty"};
        T result = std::move(data_[head_]);
        head_ = (head_ + 1) % N;
        --size_;
        return result;
    }

    [[nodiscard]] bool      empty()    const noexcept { return size_ == 0; }
    [[nodiscard]] size_type size()     const noexcept { return size_; }
    [[nodiscard]] size_type capacity() const noexcept { return N; }

private:
    T           data_[N]{};
    std::size_t head_ = 0;
    std::size_t size_ = 0;
};

FixedQueue<int, 16> q;
q.push(1); q.push(2);
int x = q.pop();  // 1
```

---

## Non-Type Template Parameters (NTTP)

```cpp
#include <array>
#include <ratio>

// Classic: integer NTTP
template<typename T, std::size_t N>
class Matrix { T data_[N][N]{}; };
Matrix<double, 4> m4;

// C++20: floating point NTTPs
template<double Scale>
double scale(double x) { return x * Scale; }

// C++20: structural class types as NTTP
struct Config { int max_size; bool enable_log; };

template<Config C>
class Service {
    static constexpr int MAX = C.max_size;
public:
    void run() {
        if constexpr (C.enable_log) { /* log */ }
    }
};
Service<Config{100, true}> svc;

// Auto NTTP (C++17): deduce NTTP type
template<auto Value>
struct Constant { static constexpr auto value = Value; };

Constant<42>   c1;  // int NTTP
Constant<3.14> c2;  // double NTTP (C++20)
Constant<true> c3;  // bool NTTP
```

---

## Template Specialisation

```cpp
#include <vector>
#include <string>

// Primary template
template<typename T>
struct Serialiser {
    static std::string to_string(const T& val) { return std::to_string(val); }
};

// Full specialisation for bool
template<>
struct Serialiser<bool> {
    static std::string to_string(bool val) { return val ? "true" : "false"; }
};

// Full specialisation for std::string
template<>
struct Serialiser<std::string> {
    static std::string to_string(const std::string& val) { return '"' + val + '"'; }
};

// Partial specialisation for pointer types
template<typename T>
struct Serialiser<T*> {
    static std::string to_string(const T* ptr) {
        if (!ptr) return "null";
        return "&(" + Serialiser<T>::to_string(*ptr) + ")";
    }
};

// Partial specialisation for std::vector<T>
template<typename T>
struct Serialiser<std::vector<T>> {
    static std::string to_string(const std::vector<T>& v) {
        std::string result = "[";
        for (std::size_t i = 0; i < v.size(); ++i) {
            if (i > 0) result += ", ";
            result += Serialiser<T>::to_string(v[i]);
        }
        return result + "]";
    }
};
```

---

## Practical Example: Compile-Time Unit System

```cpp
#include <ratio>
#include <type_traits>

template<typename Rep, typename Unit>
class Quantity {
public:
    explicit constexpr Quantity(Rep v) : value_{v} {}
    constexpr Rep value() const noexcept { return value_; }

    template<typename OtherUnit>
    constexpr auto to() const {
        using R = std::ratio_divide<Unit, OtherUnit>;
        return Quantity<Rep, OtherUnit>{value_ * R::num / R::den};
    }

    constexpr Quantity operator+(Quantity o) const { return Quantity{value_ + o.value_}; }

private:
    Rep value_;
};

using Metres     = std::ratio<1>;
using Kilometres = std::ratio<1000>;
using Cm         = std::ratio<1, 100>;

using Length_m  = Quantity<double, Metres>;
using Length_km = Quantity<double, Kilometres>;

constexpr Length_km marathon{42.195};
constexpr auto in_m = marathon.to<Metres>();
static_assert(in_m.value() == 42195.0);
```

---

## Common Mistakes

### Mistake 1: Placing template definitions in .cpp files

```cpp
// widget.h
template<typename T>
class Widget {
    void process(T val);  // declaration
};

// widget.cpp
template<typename T>
void Widget<T>::process(T val) { /* definition */ }
// PROBLEM: linker error — other TUs cannot instantiate Widget
// FIX: put definitions in the header (or use explicit instantiation)
```

### Mistake 2: Function template specialisation vs overloading

```cpp
// Prefer overloads for functions — specialisations don't participate in overload resolution
template<typename T> void f(T);    // (1) primary
template<>  void f<int*>(int*);    // (2) specialisation of (1)
template<typename T> void f(T*);   // (3) overload

f((int*)nullptr);  // calls (3) — NOT (2)! Specialisations resolved after overloads.
```

---

## Performance Notes

- Templates generate code per instantiation — many types = larger binary
- Explicit instantiation: control where code is generated, improve link times
- Template metaprogramming: zero runtime cost — all computation at compile time
- Heavy template use increases compile times significantly — profile with `-ftime-report`

---

## Interview Questions

**Q: What is the difference between full and partial template specialisation?**
A: Full specialisation provides an implementation for a completely specified set of template arguments. Partial specialisation provides an implementation for a pattern of template arguments (e.g., any pointer type `T*`). Only class templates support partial specialisation.

**Q: Why do template definitions go in headers?**
A: Templates are instantiated at the point of use. The compiler needs the full definition available in every translation unit that uses the template. Putting definitions in .cpp files means other TUs get linker errors.

**Q: What is NTTP?**
A: Non-Type Template Parameter — a compile-time constant value (not a type) passed as a template argument. C++20 expanded NTTPs to include floating-point values and structural class types.

---

## Summary
- Function templates: compile-time polymorphism, zero overhead per instantiation
- Class templates: parameterise by type and non-type values (NTTP)
- C++20: floats and structural types as NTTPs; `auto` NTTP
- Full specialisation: specific implementation for exact type
- Partial specialisation: type pattern matching (class templates only)
- Template definitions belong in headers (or use explicit instantiation)

---

## Further Reading
- Vandevoorde/Josuttis/Gregor — *C++ Templates: The Complete Guide, 2nd Edition*
- cppreference.com — Templates, Partial template specialisation
