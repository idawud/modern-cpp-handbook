# Chapter 20 — Type Traits

## Learning Objectives
- Use `<type_traits>` for compile-time type introspection
- Write custom type traits
- Understand `std::conditional`, `std::common_type`, `std::invoke_result`
- Apply type traits for policy-based design

---

## Background

Type traits are compile-time predicates and transformations on types. They enable generic code to branch based on type properties — without runtime overhead. The `<type_traits>` header provides ~100+ traits covering every aspect of the C++ type system.

---

## Category Traits

```cpp
#include <type_traits>

// Primary type categories:
static_assert( std::is_integral_v<int>);
static_assert( std::is_floating_point_v<double>);
static_assert( std::is_class_v<std::string>);
static_assert( std::is_enum_v<std::byte>);
static_assert( std::is_pointer_v<int*>);
static_assert( std::is_reference_v<int&>);
static_assert( std::is_array_v<int[5]>);
static_assert( std::is_function_v<void()>);
static_assert( std::is_void_v<void>);

// Compound categories:
static_assert( std::is_arithmetic_v<float>);         // integral || floating_point
static_assert( std::is_fundamental_v<double>);       // arithmetic || void || nullptr_t
static_assert( std::is_scalar_v<int*>);              // arithmetic || enum || pointer || member pointer
static_assert( std::is_object_v<int>);               // not function, reference, or void

// Qualifiers and modifiers:
static_assert( std::is_const_v<const int>);
static_assert( std::is_volatile_v<volatile int>);
static_assert( std::is_lvalue_reference_v<int&>);
static_assert( std::is_rvalue_reference_v<int&&>);
static_assert(!std::is_const_v<const int&>);         // ref, not const ref — note
static_assert( std::is_const_v<std::remove_reference_t<const int&>>);  // correct
```

---

## Property Traits

```cpp
// Constructor/destructor properties:
static_assert(std::is_default_constructible_v<int>);
static_assert(std::is_copy_constructible_v<std::string>);
static_assert(std::is_move_constructible_v<std::unique_ptr<int>>);
static_assert(!std::is_copy_constructible_v<std::unique_ptr<int>>);

// noexcept queries:
static_assert(std::is_nothrow_move_constructible_v<std::vector<int>>);
static_assert(std::is_nothrow_destructible_v<int>);

// Trivial properties (important for memcpy safety):
static_assert(std::is_trivially_copyable_v<int>);
static_assert(std::is_trivially_copyable_v<std::pair<int,float>>);
static_assert(!std::is_trivially_copyable_v<std::string>);

// Standard layout (C-compatibility):
static_assert(std::is_standard_layout_v<int>);
struct StandardPOD { int x; double y; };
static_assert(std::is_standard_layout_v<StandardPOD>);

// Relationships:
static_assert(std::is_same_v<int, int>);
static_assert(std::is_base_of_v<std::exception, std::runtime_error>);
static_assert(std::is_convertible_v<int, double>);
static_assert(std::is_assignable_v<int&, double>);
```

---

## Transformation Traits

```cpp
// Adding/removing qualifiers:
static_assert(std::is_same_v<std::add_const_t<int>,          const int>);
static_assert(std::is_same_v<std::remove_const_t<const int>, int>);
static_assert(std::is_same_v<std::remove_cv_t<const volatile int>, int>);

// References:
static_assert(std::is_same_v<std::add_lvalue_reference_t<int>, int&>);
static_assert(std::is_same_v<std::add_rvalue_reference_t<int>, int&&>);
static_assert(std::is_same_v<std::remove_reference_t<int&&>, int>);

// Pointers:
static_assert(std::is_same_v<std::add_pointer_t<int>,    int*>);
static_assert(std::is_same_v<std::remove_pointer_t<int*>, int>);

// Combined:
static_assert(std::is_same_v<std::decay_t<const int&>, int>);
static_assert(std::is_same_v<std::decay_t<int[5]>,     int*>);

// Conditional type selection:
using IntOrDouble = std::conditional_t<sizeof(int) == 4, int32_t, int64_t>;

template<bool IsConst, typename T>
using maybe_const = std::conditional_t<IsConst, const T, T>;

maybe_const<true, int>  ci = 5;    // const int
maybe_const<false, int> i  = 5;    // int
```

---

## Callable Traits

```cpp
#include <type_traits>
#include <functional>

// invoke_result: deduce return type of a callable with given argument types
auto fn = [](int x, double y) -> std::string { return {}; };
using R = std::invoke_result_t<decltype(fn), int, double>;
static_assert(std::is_same_v<R, std::string>);

// is_invocable: check if callable with those args
static_assert(std::is_invocable_v<decltype(fn), int, double>);
static_assert(!std::is_invocable_v<decltype(fn), int>);  // wrong arg count

// is_invocable_r: also check return type
static_assert(std::is_invocable_r_v<std::string, decltype(fn), int, double>);

// Common use: generic wrapper that returns same type as wrapped callable
template<typename F, typename... Args>
std::invoke_result_t<F, Args...> timed_call(F&& fn, Args&&... args) {
    auto start = std::chrono::steady_clock::now();
    if constexpr (std::is_void_v<std::invoke_result_t<F, Args...>>) {
        std::invoke(std::forward<F>(fn), std::forward<Args>(args)...);
        auto end = std::chrono::steady_clock::now();
        log_duration(end - start);
    } else {
        auto result = std::invoke(std::forward<F>(fn), std::forward<Args>(args)...);
        auto end = std::chrono::steady_clock::now();
        log_duration(end - start);
        return result;
    }
}
```

---

## Writing Custom Type Traits

```cpp
#include <type_traits>
#include <vector>
#include <list>

// Trait: is this type a specialisation of std::vector?
template<typename T>
struct is_vector : std::false_type {};

template<typename T, typename Alloc>
struct is_vector<std::vector<T, Alloc>> : std::true_type {};

template<typename T>
inline constexpr bool is_vector_v = is_vector<T>::value;

static_assert( is_vector_v<std::vector<int>>);
static_assert(!is_vector_v<std::list<int>>);

// Trait: extract value_type if it exists
template<typename T, typename = void>
struct get_value_type { using type = T; };  // fallback: T itself

template<typename T>
struct get_value_type<T, std::void_t<typename T::value_type>> {
    using type = typename T::value_type;
};

template<typename T>
using get_value_type_t = typename get_value_type<T>::type;

static_assert(std::is_same_v<get_value_type_t<std::vector<int>>, int>);
static_assert(std::is_same_v<get_value_type_t<int>, int>);

// Composite trait: is T a container-like type?
template<typename T>
struct is_container : std::conjunction<
    std::bool_constant<requires { std::declval<T>().begin(); }>,
    std::bool_constant<requires { std::declval<T>().end(); }>,
    std::bool_constant<requires { std::declval<T>().size(); }>
> {};
```

---

## Policy-Based Design with Type Traits

```cpp
#include <type_traits>
#include <cstring>

// Copy policy: use memcpy for trivially copyable, element-wise otherwise
template<typename T>
void copy_elements(T* dst, const T* src, std::size_t n) {
    if constexpr (std::is_trivially_copyable_v<T>) {
        std::memcpy(dst, src, n * sizeof(T));  // O(n) memcpy — fast path
    } else {
        for (std::size_t i = 0; i < n; ++i) {
            dst[i] = src[i];  // proper copy semantics
        }
    }
}

// Select optimal integer type based on range needed:
template<std::size_t Max>
using SmallestUInt = std::conditional_t<(Max <= 255),  uint8_t,
                    std::conditional_t<(Max <= 65535), uint16_t,
                    std::conditional_t<(Max <= 4294967295UL), uint32_t,
                    uint64_t>>>;

SmallestUInt<100>  a;  // uint8_t
SmallestUInt<1000> b;  // uint16_t
```

---

## Practical Examples

### Generic min/max with promotion

```cpp
#include <type_traits>

// std::common_type: find the type both T and U promote to
template<typename T, typename U>
auto generic_max(T a, U b) -> std::common_type_t<T, U> {
    using Common = std::common_type_t<T, U>;
    return static_cast<Common>(a) > static_cast<Common>(b)
           ? static_cast<Common>(a) : static_cast<Common>(b);
}

auto x = generic_max(3, 3.14);   // common_type<int,double> = double → 3.14
auto y = generic_max(100L, 50);  // common_type<long,int>  = long   → 100
```

### Compile-time type-safe printf

```cpp
#include <type_traits>
#include <cassert>
#include <cstdio>

template<typename... Args>
void safe_printf(const char* fmt, Args... args) {
    static_assert(
        (std::is_arithmetic_v<Args> && ...),
        "safe_printf: all arguments must be arithmetic"
    );
    std::printf(fmt, args...);
}

safe_printf("%d %f\n", 42, 3.14);           // OK
// safe_printf("%s\n", std::string{"hi"});  // compile error: string not arithmetic
```

---

## Interview Questions

**Q: What is `std::is_trivially_copyable` and why does it matter?**
A: A trivially copyable type can be copied with `memcpy` — its copy/move constructors and assignment operators are trivial (either defaulted or not user-provided, and all bases/members are trivially copyable). This enables optimisations in algorithms and data structures.

**Q: What does `std::decay` do?**
A: Applies: array-to-pointer conversion, function-to-pointer conversion, then removes top-level cv-qualifiers and references. Result is the type you'd get from `auto x = expr;`.

**Q: What is `std::conditional_t`?**
A: `conditional_t<Cond, T, F>` is `T` if `Cond` is true, `F` otherwise. Used for compile-time type selection without template specialisation.

---

## Summary
- Type traits: compile-time predicates and transformations on types
- Category traits: `is_integral`, `is_class`, `is_pointer`, etc.
- Property traits: `is_copy_constructible`, `is_nothrow_move_constructible`, etc.
- Transformation traits: `remove_const`, `add_pointer`, `decay`, `conditional`
- Callable traits: `invoke_result_t`, `is_invocable`
- Write custom traits with `bool_constant` + partial specialisation + `void_t`
- Use `if constexpr` + type traits for zero-overhead compile-time dispatch

---

## Further Reading
- cppreference.com — Type support (`<type_traits>`)
- Alexandrescu, A. — *Modern C++ Design* (policy-based design)
- Vandevoorde/Josuttis — *C++ Templates*, Chapter 19
