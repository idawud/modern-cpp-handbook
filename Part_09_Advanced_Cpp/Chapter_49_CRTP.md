# Chapter 49 — CRTP (Curiously Recurring Template Pattern)

## Learning Objectives
- Understand CRTP and its use cases
- Implement static polymorphism with CRTP
- Use CRTP for mixins and policy classes
- Compare CRTP performance vs virtual dispatch

---

## Background

CRTP (Curiously Recurring Template Pattern) is a C++ idiom where a class inherits from a template instantiation of itself:

```cpp
template<typename Derived>
class Base {
    // can call Derived methods via static_cast<Derived*>(this)
};

class MyClass : public Base<MyClass> {};
```

This gives compile-time polymorphism: the compiler knows the exact derived type at compile time, enabling full inlining and devirtualisation — without the runtime cost of virtual dispatch.

---

## Static Polymorphism

```cpp
#include <iostream>
#include <cmath>

// CRTP base: defines the polymorphic interface
template<typename Derived>
class Shape {
public:
    // Calls derived implementation — resolved at compile time
    double area() const {
        return static_cast<const Derived*>(this)->area_impl();
    }

    double perimeter() const {
        return static_cast<const Derived*>(this)->perimeter_impl();
    }

    void describe() const {
        std::cout << "Area: " << area()
                  << " Perimeter: " << perimeter() << "\n";
    }
};

class Circle : public Shape<Circle> {
public:
    explicit Circle(double r) : r_{r} {}
    double area_impl()      const { return M_PI * r_ * r_; }
    double perimeter_impl() const { return 2.0 * M_PI * r_; }
private:
    double r_;
};

class Rectangle : public Shape<Rectangle> {
public:
    Rectangle(double w, double h) : w_{w}, h_{h} {}
    double area_impl()      const { return w_ * h_; }
    double perimeter_impl() const { return 2.0 * (w_ + h_); }
private:
    double w_, h_;
};

// Generic algorithm — works with any Shape<Derived>:
template<typename S>
void print_shape_info(const Shape<S>& shape) {
    shape.describe();  // fully inlined — no virtual dispatch
}

int main() {
    Circle c{5.0};
    Rectangle r{3.0, 4.0};
    print_shape_info(c);
    print_shape_info(r);
}
```

---

## CRTP Mixins

CRTP mixins add reusable functionality to classes without virtual overhead:

```cpp
#include <ostream>
#include <sstream>
#include <string>

// Mixin 1: adds comparison operators from operator<
template<typename Derived>
class Comparable {
public:
    bool operator<=(const Derived& o) const { return !(static_cast<const Derived&>(*this) > o); }
    bool operator>=(const Derived& o) const { return !(static_cast<const Derived&>(*this) < o); }
    bool operator> (const Derived& o) const { return o < static_cast<const Derived&>(*this); }
    bool operator==(const Derived& o) const {
        return !(static_cast<const Derived&>(*this) < o) &&
               !(o < static_cast<const Derived&>(*this));
    }
    bool operator!=(const Derived& o) const { return !(*this == o); }
};

// Mixin 2: adds to_string and stream output from describe()
template<typename Derived>
class Printable {
public:
    std::string to_string() const {
        std::ostringstream oss;
        static_cast<const Derived*>(this)->describe(oss);
        return oss.str();
    }
    friend std::ostream& operator<<(std::ostream& os, const Derived& d) {
        d.describe(os);
        return os;
    }
};

// Mixin 3: adds cloning capability
template<typename Derived>
class Cloneable {
public:
    [[nodiscard]] std::unique_ptr<Derived> clone() const {
        return std::make_unique<Derived>(static_cast<const Derived&>(*this));
    }
};

// Use multiple mixins:
class Temperature
    : public Comparable<Temperature>
    , public Printable<Temperature>
    , public Cloneable<Temperature>
{
public:
    explicit Temperature(double celsius) : celsius_{celsius} {}
    bool operator<(const Temperature& o) const { return celsius_ < o.celsius_; }
    void describe(std::ostream& os) const { os << celsius_ << "°C"; }

private:
    double celsius_;
};

Temperature t1{20.0}, t2{25.0};
std::cout << (t1 < t2) << "\n";     // true
std::cout << t1 << "\n";            // 20°C (via Printable mixin)
auto t3 = t1.clone();               // unique_ptr<Temperature>
```

---

## CRTP for Policy-Based Design

```cpp
// Serialisation policy via CRTP:
template<typename Derived, typename Serialiser>
class Persistable {
public:
    std::vector<uint8_t> serialise() const {
        return Serialiser::serialise(static_cast<const Derived&>(*this));
    }

    static Derived deserialise(const std::vector<uint8_t>& data) {
        return Serialiser::template deserialise<Derived>(data);
    }
};

struct JsonSerialiser {
    template<typename T>
    static std::vector<uint8_t> serialise(const T& obj) { /* JSON encode */ return {}; }

    template<typename T>
    static T deserialise(const std::vector<uint8_t>& data) { /* JSON decode */ return {}; }
};

class Config : public Persistable<Config, JsonSerialiser> {
    std::string host_ = "localhost";
    uint16_t    port_ = 8080;
    // ...
};
```

---

## CRTP Counter (Instance Counting)

```cpp
// Count instances of any class — zero overhead per class:
template<typename T>
class InstanceCounter {
public:
    InstanceCounter()           noexcept { ++count_; }
    InstanceCounter(const InstanceCounter&) noexcept { ++count_; }
    ~InstanceCounter()          noexcept { --count_; }

    static int instance_count() noexcept { return count_; }

private:
    inline static int count_ = 0;
};

class Widget : public InstanceCounter<Widget> {
    // ...
};

class Gadget : public InstanceCounter<Gadget> {
    // ...
};

Widget w1, w2;
Gadget g1;
std::cout << Widget::instance_count() << "\n";  // 2
std::cout << Gadget::instance_count() << "\n";  // 1
// Separate counters for each class via separate instantiations
```

---

## CRTP vs Virtual: When to Use Each

| Criterion | CRTP | Virtual |
|---|---|---|
| Types known at compile time | ✓ | — |
| Runtime type selection | — | ✓ |
| Container of mixed types | — | ✓ |
| Zero overhead | ✓ | — |
| Inlining | ✓ (full) | — (only with devirtualisation) |
| Code size | ↑ (per instantiation) | ↓ (shared vtable) |
| Compile time | ↑ | ↓ |

**Rule**: Use CRTP when the set of types is closed (known at compile time) and performance is critical. Use virtual dispatch when you need runtime extensibility (plugins, user-defined subclasses).

In C++20, **Concepts** often replace CRTP for interface constraints:

```cpp
// C++20: concept-constrained template — often cleaner than CRTP
template<typename T>
concept HasArea = requires(const T& s) {
    { s.area() } -> std::convertible_to<double>;
};

template<HasArea S>
void print_area(const S& shape) {
    std::cout << "Area: " << shape.area() << "\n";
}
```

---

## Common Mistakes

### Mistake 1: Calling derived method before object is fully constructed

```cpp
template<typename D>
class Base {
    Base() {
        static_cast<D*>(this)->init();  // DANGER: D not yet constructed
    }
};
// Fix: use a factory function or two-phase init
```

### Mistake 2: Slicing with CRTP base

```cpp
template<typename D> class Base { /* ... */ };
class Derived : public Base<Derived> { int extra_; };

Base<Derived> copy = derived;  // slice: extra_ lost
// CRTP classes are typically non-copyable as base
```

---

## Interview Questions

**Q: What is CRTP and what problem does it solve?**
A: CRTP (Curiously Recurring Template Pattern) — a class inherits from a template of itself. It enables static polymorphism: the base class can call derived class methods without virtual dispatch, enabling full inlining and zero runtime overhead.

**Q: How does CRTP compare to virtual functions?**
A: CRTP resolves dispatch at compile time (zero overhead, fully inlinable) but requires the type to be known at compile time. Virtual functions resolve at runtime (vtable overhead, ~1–5 ns) but allow runtime extensibility and heterogeneous containers.

**Q: When would you use Concepts instead of CRTP in C++20?**
A: Concepts are cleaner for interface constraints on template parameters — they give better error messages and don't require inheritance. Use CRTP when you need the base class to call derived methods with access to the derived object's state.

---

## Summary
- CRTP: `class D : public Base<D>` — compile-time polymorphism
- Access derived from base: `static_cast<const Derived*>(this)->method()`
- Zero overhead vs virtual: no vtable, fully inlined, devirtualised
- Mixins: add reusable functionality via multiple CRTP base classes
- C++20 Concepts: often cleaner than CRTP for constraint-only use cases
- Use virtual dispatch for runtime extensibility; CRTP for performance-critical static dispatch
