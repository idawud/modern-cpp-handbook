# Chapter 22 — Concepts (C++20)

## Learning Objectives
- Define and use concepts to constrain templates
- Use standard library concepts (`std::integral`, `std::ranges::range`, etc.)
- Write `requires` expressions and clauses
- Replace SFINAE with concepts for cleaner error messages

---

## Background

Concepts (C++20) are named boolean predicates on template parameters. They replace SFINAE with readable, composable constraints — and produce dramatically better error messages. A concept violation reports exactly which constraint failed and why, rather than a wall of template instantiation errors.

---

## Defining Concepts

```cpp
#include <concepts>
#include <type_traits>

// Simple concept: is T an integer?
template<typename T>
concept Integral = std::is_integral_v<T>;

// Concept with requires expression:
template<typename T>
concept Printable = requires(T val, std::ostream& os) {
    { os << val } -> std::same_as<std::ostream&>;
};

// Compound concept:
template<typename T>
concept Serialisable = Printable<T> && requires(T val) {
    { val.to_bytes() } -> std::same_as<std::vector<uint8_t>>;
    { T::from_bytes(std::declval<std::vector<uint8_t>>()) } -> std::same_as<T>;
};

// requires expression has four kinds of requirements:
template<typename T>
concept Container = requires(T c, const T cc) {
    // Simple requirement: expression must be valid
    c.begin();
    c.end();

    // Type requirement: nested type must exist
    typename T::value_type;
    typename T::iterator;

    // Compound requirement: expression must be valid AND have given type
    { c.size() }  -> std::convertible_to<std::size_t>;
    { cc.empty() } -> std::same_as<bool>;

    // Nested requirement: additional constraint
    requires std::same_as<decltype(c.begin()), typename T::iterator>;
};
```

---

## Using Concepts

### Constraint methods

```cpp
// Method 1: template parameter list constraint
template<std::integral T>
T double_val(T x) { return x * 2; }

// Method 2: requires clause after parameter list
template<typename T>
T halve(T x) requires std::floating_point<T> {
    return x / T{2};
}

// Method 3: abbreviated function template (C++20)
auto add(std::integral auto a, std::integral auto b) { return a + b; }
// Same as: template<std::integral T, std::integral U> auto add(T a, U b)

// Method 4: concept in class template
template<Container C>
class ContainerWrapper {
    C container_;
public:
    auto size() const { return container_.size(); }
};

// All methods produce clear error messages:
// double_val(3.14);
// error: the constraint 'std::integral<double>' was not satisfied
```

---

## Requires Expressions in Detail

```cpp
#include <concepts>
#include <string>
#include <vector>

// Check: has swap member
template<typename T>
concept HasMemberSwap = requires(T a, T b) {
    a.swap(b);
};

// Check: supports addition with result type
template<typename T, typename U = T>
concept Addable = requires(T a, U b) {
    { a + b } -> std::common_with<T>;
};

// Check: is equality comparable
template<typename T>
concept EqualityComparable = requires(const T& a, const T& b) {
    { a == b } -> std::same_as<bool>;
    { a != b } -> std::same_as<bool>;
};

// Complex concept: sortable element type
template<typename T>
concept SortableElement =
    std::copyable<T> &&
    EqualityComparable<T> &&
    requires(const T& a, const T& b) {
        { a < b } -> std::same_as<bool>;
    };

static_assert(SortableElement<int>);
static_assert(SortableElement<std::string>);
static_assert(!SortableElement<std::vector<int>>);  // no operator<... wait, it has one
```

---

## Standard Library Concepts

```cpp
#include <concepts>
#include <ranges>
#include <iterator>

// Core concepts:
std::same_as<T, U>           // T and U are the same type
std::derived_from<D, B>      // D is derived from B
std::convertible_to<From, To>
std::common_with<T, U>       // T and U share a common type
std::equality_comparable<T>
std::totally_ordered<T>

// Object concepts:
std::movable<T>
std::copyable<T>
std::semiregular<T>          // copyable + default_initializable
std::regular<T>              // semiregular + equality_comparable

// Callable concepts:
std::invocable<F, Args...>
std::predicate<F, Args...>   // invocable returning bool
std::relation<R, T, U>       // binary predicate — reflexive, symmetric, transitive

// Numeric concepts:
std::integral<T>
std::signed_integral<T>
std::unsigned_integral<T>
std::floating_point<T>

// Range concepts (in <ranges>):
std::ranges::range<R>
std::ranges::sized_range<R>
std::ranges::bidirectional_range<R>
std::ranges::random_access_range<R>
std::ranges::contiguous_range<R>

// Iterator concepts (in <iterator>):
std::input_iterator<It>
std::forward_iterator<It>
std::bidirectional_iterator<It>
std::random_access_iterator<It>
std::contiguous_iterator<It>
```

---

## Concept-Constrained Class Templates

```cpp
#include <concepts>
#include <functional>
#include <stdexcept>

// Ordered set that requires comparable elements
template<std::totally_ordered T>
class OrderedSet {
public:
    void insert(T val) {
        auto it = std::lower_bound(data_.begin(), data_.end(), val);
        if (it == data_.end() || *it != val) {
            data_.insert(it, std::move(val));
        }
    }

    bool contains(const T& val) const {
        return std::binary_search(data_.begin(), data_.end(), val);
    }

private:
    std::vector<T> data_;
};

// Typed event handler that requires callable with correct signature
template<typename Event>
concept EventHandler = std::invocable<Event, std::string_view>;

template<EventHandler Handler>
class EventDispatcher {
public:
    explicit EventDispatcher(Handler h) : handler_{std::move(h)} {}
    void dispatch(std::string_view msg) { handler_(msg); }
private:
    Handler handler_;
};
```

---

## Concept Subsumption

When multiple overloads are constrained, the more specific (more constrained) one wins:

```cpp
#include <concepts>
#include <iostream>

// More general:
template<std::integral T>
void process(T x) { std::cout << "integral: " << x << "\n"; }

// More specific (signed integral implies integral):
template<std::signed_integral T>
void process(T x) { std::cout << "signed integral: " << x << "\n"; }

process(42);           // signed integral — more specific
process(42u);          // integral — unsigned, only first matches
process(int8_t{-1});   // signed integral

// Rule: A subsumes B if every type satisfying A also satisfies B
// signed_integral subsumes integral → signed_integral overload preferred for signed types
```

---

## Practical Examples

### Generic numeric algorithm with clear constraints

```cpp
#include <concepts>
#include <vector>
#include <numeric>
#include <cmath>

template<std::floating_point T>
struct Stats {
    T mean;
    T variance;
    T stddev;
};

template<std::ranges::input_range R>
requires std::floating_point<std::ranges::range_value_t<R>>
auto compute_stats(const R& data) {
    using T = std::ranges::range_value_t<R>;

    auto n = static_cast<T>(std::ranges::distance(data));
    if (n == 0) throw std::invalid_argument{"empty range"};

    T mean = std::reduce(std::ranges::begin(data), std::ranges::end(data)) / n;

    T variance = std::transform_reduce(
        std::ranges::begin(data), std::ranges::end(data),
        T{0}, std::plus<T>{},
        [mean](T x) { return (x - mean) * (x - mean); }
    ) / n;

    return Stats<T>{mean, variance, std::sqrt(variance)};
}

std::vector<double> samples{1.0, 2.0, 3.0, 4.0, 5.0};
auto stats = compute_stats(samples);
```

### Protocol interface via concepts

```cpp
// Concept defines what a "serialisable" type must provide
template<typename T>
concept Serialisable = requires(const T& val, std::vector<uint8_t>& buf) {
    { val.serialise(buf) } -> std::same_as<void>;
    { T::deserialise(std::span<const uint8_t>{}) } -> std::same_as<T>;
    { val.size_hint() } -> std::convertible_to<std::size_t>;
};

template<Serialisable T>
std::vector<uint8_t> to_wire(const T& obj) {
    std::vector<uint8_t> buf;
    buf.reserve(obj.size_hint());
    obj.serialise(buf);
    return buf;
}

// Any type implementing the concept works — no inheritance required
struct Message {
    uint32_t id;
    std::string body;

    void serialise(std::vector<uint8_t>& buf) const;
    static Message deserialise(std::span<const uint8_t> data);
    std::size_t size_hint() const { return 4 + body.size(); }
};

static_assert(Serialisable<Message>);
```

---

## Common Mistakes

### Mistake 1: Using `requires requires` unnecessarily

```cpp
// Verbose:
template<typename T>
requires requires(T x) { x.size(); }
void f(T x);

// Cleaner: define a named concept
template<typename T>
concept HasSize = requires(T x) { x.size(); };

template<HasSize T>
void f(T x);
```

### Mistake 2: Concept check doesn't verify semantics

```cpp
// This compiles but doesn't check correctness of the operation:
template<typename T>
concept HasAdd = requires(T a, T b) { a + b; };

struct WeirdType {
    WeirdType operator+(const WeirdType&) { /* returns garbage */ }
};
static_assert(HasAdd<WeirdType>);  // true — syntax correct, semantics wrong
// Concepts check syntax, not semantics
```

---

## Performance Notes

- Concepts are purely compile-time — zero runtime overhead
- Better error messages: the constraint check is reported, not the full instantiation stack
- Concept subsumption: the compiler resolves the most constrained overload without ambiguity
- Compile time: concepts can reduce compile time vs SFINAE by failing earlier

---

## Interview Questions

**Q: What are concepts and how do they improve on SFINAE?**
A: Concepts are named, composable boolean predicates on template parameters. They produce clear error messages (which constraint failed), support subsumption for overload ranking, and are more readable than `enable_if`. SFINAE failures produce inscrutable template instantiation errors; concept failures say "constraint X not satisfied."

**Q: What is concept subsumption?**
A: When multiple constrained overloads are candidates, the compiler selects the one whose constraints subsume others — i.e., are strictly more specific. `std::signed_integral<T>` subsumes `std::integral<T>`, so the signed overload is preferred for signed integer arguments.

**Q: What is a `requires` expression vs a `requires` clause?**
A: A `requires` expression (`requires(T x) { x.size(); }`) checks validity of expressions — it's part of a concept definition. A `requires` clause (`template<T> requires Concept<T>`) applies constraints to a template declaration.

---

## Summary
- Concepts: named boolean predicates on template parameters
- Four requirement kinds: simple, type, compound (`{ expr } -> type`), nested
- Standard concepts: `integral`, `floating_point`, `regular`, `invocable`, `range`, etc.
- Abbreviated templates: `auto f(std::integral auto x)` — concise constraint syntax
- Subsumption: more constrained overload wins — type-safe dispatch without `enable_if`
- Concepts check syntax validity, not semantic correctness

---

## Further Reading
- cppreference.com — Constraints and concepts
- Stroustrup, B. — *A Tour of C++, 3rd Edition*, Chapter 8
- P0557 — Concepts TS (original proposal)
- Andrew Sutton — *Concepts Lite* talk
