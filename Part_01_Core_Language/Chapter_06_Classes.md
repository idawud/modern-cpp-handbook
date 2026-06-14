# Chapter 06 — Classes

## Learning Objectives

- Apply modern class design: explicit, = default, = delete
- Understand inheritance vs composition vs CRTP
- Use virtual functions, override, final correctly
- Apply aggregate initialisation and designated initialisers (C++20)
- Understand member initialisation order
- Use `[[no_unique_address]]` for space-efficient composition

---

## Table of Contents

1. [Background](#background)
2. [Class Design Principles](#design-principles)
3. [Constructors and Initialisation](#constructors)
4. [Special Member Functions](#special-members)
5. [Inheritance, override, final](#inheritance)
6. [Aggregate Types and Designated Initialisers](#aggregates)
7. [Class Templates and CTAD](#class-templates)
8. [Mixin Pattern and Multiple Inheritance](#mixins)
9. [[[no_unique_address]]](#no-unique-address)
10. [Practical Examples](#practical-examples)
11. [Common Mistakes](#common-mistakes)
12. [Performance Notes](#performance-notes)
13. [Interview Questions](#interview-questions)
14. [Summary](#summary)
15. [Further Reading](#further-reading)

---

## Background

Modern C++ class design is radically cleaner than C++03/11. The rule of zero (see Chapter 10), `= default`, `= delete`, `override`, `final`, and aggregate improvements mean that well-designed classes express intent clearly and have fewer hidden bugs.

---

## Class Design Principles

### Prefer composition over inheritance

```cpp
// BAD: inheritance for code reuse
class TimestampedWidget : public Widget, public Timestamp { ... };

// GOOD: composition
class TimestampedWidget {
    Widget widget_;
    Timestamp timestamp_;
};
```

### Minimise the interface

Expose only what is needed. Every public function is a commitment you must maintain.

```cpp
class Queue {
public:
    void push(int value);
    [[nodiscard]] int pop();
    [[nodiscard]] bool empty() const noexcept;
    [[nodiscard]] std::size_t size() const noexcept;
    // NOT: begin(), end(), data(), capacity() — expose internals only if needed
private:
    std::queue<int> impl_;
};
```

### Invariant maintenance

A class invariant is a condition that must always hold when no method is executing.

```cpp
class BoundedBuffer {
public:
    explicit BoundedBuffer(std::size_t capacity)
        : capacity_{capacity}
    {
        if (capacity_ == 0) throw std::invalid_argument{"capacity must be > 0"};
        // Invariant: capacity_ > 0 && data_.size() <= capacity_
    }

    void push(int value) {
        if (data_.size() >= capacity_) throw std::overflow_error{"buffer full"};
        data_.push_back(value);
        // Invariant maintained
    }

private:
    std::size_t capacity_;
    std::vector<int> data_;
};
```

---

## Constructors and Initialisation

### Constructor delegation (C++11)

```cpp
class Config {
public:
    Config() : Config("localhost", 8080) {}
    Config(std::string host, uint16_t port)
        : host_{std::move(host)}, port_{port}
    {
        validate();
    }
private:
    std::string host_;
    uint16_t port_;
    void validate();
};
```

### Member initialiser list ordering

**Members are initialised in declaration order**, not initialiser list order.

```cpp
class Hazard {
    int size_;     // declared first
    int* data_;    // declared second

    Hazard(int n)
        : data_(new int[size_])  // BUG: size_ not yet initialised!
        , size_(n)
    {}
};

class Safe {
    int size_;     // declared first
    int* data_;

    Safe(int n)
        : size_(n)                // size_ first
        , data_(new int[size_])   // now safe
    {}
};
```

### `explicit` constructors and conversions

```cpp
class Buffer {
public:
    // Without explicit: Buffer buf = 1024; looks like assignment — confusing
    explicit Buffer(std::size_t capacity);

    // Explicit conversion operator — prevents implicit bool from being used as int
    explicit operator bool() const noexcept { return !data_.empty(); }
};

Buffer b{1024};    // OK: direct initialisation
// Buffer b = 1024;  // ERROR with explicit: no implicit conversion

if (b) { /* OK: explicit bool in boolean context is fine */ }
// int x = b;  // ERROR with explicit operator bool
```

### In-class member initialisers

```cpp
class Server {
    // Defaults defined here; constructors may override
    std::string host_    = "localhost";
    uint16_t    port_    = 8080;
    int         timeout_ = 30;
    bool        tls_     = true;

public:
    Server() = default;  // uses all defaults
    explicit Server(std::string host)
        : host_(std::move(host))  // overrides; others use defaults
    {}
};
```

---

## Special Member Functions

The compiler implicitly generates six special member functions (see Chapter 10 for full detail):

| Function | Signature |
|---|---|
| Default constructor | `T()` |
| Copy constructor | `T(const T&)` |
| Move constructor | `T(T&&)` |
| Copy assignment | `T& operator=(const T&)` |
| Move assignment | `T& operator=(T&&)` |
| Destructor | `~T()` |

### `= default` and `= delete`

```cpp
class NonCopyable {
public:
    NonCopyable()                            = default;
    ~NonCopyable()                           = default;
    NonCopyable(const NonCopyable&)          = delete;
    NonCopyable& operator=(const NonCopyable&) = delete;
    NonCopyable(NonCopyable&&)               = default;
    NonCopyable& operator=(NonCopyable&&)    = default;
};

// Rule of zero: if your members handle their own resources, declare nothing
class Modern {
    std::unique_ptr<Resource> res_;
    std::string name_;
    std::vector<int> data_;
    // All three own their memory; destructor, copy, move all implicitly correct
    // (copy is deleted because unique_ptr is non-copyable — correct!)
};
```

---

## Inheritance, override, final

### Always use `override` and `virtual`

```cpp
class Shape {
public:
    virtual ~Shape() = default;                    // virtual destructor — ALWAYS
    [[nodiscard]] virtual double area() const = 0; // pure virtual
    virtual void draw() const;                     // virtual with default impl
};

class Circle : public Shape {
public:
    explicit Circle(double r) : radius_{r} {}

    [[nodiscard]] double area() const override {   // override: compile-time check
        return 3.14159 * radius_ * radius_;
    }

    void draw() const override final;  // final: no further override allowed
private:
    double radius_;
};

class Ellipse : public Circle {
    // void draw() const override;  // ERROR: Circle::draw is final
};
```

### `final` class

```cpp
class Singleton final {
    // No class can inherit from Singleton
    // Compiler can devirtualise all virtual calls
};
```

### Virtual dispatch cost and devirtualisation

```cpp
// Without final: compiler must assume dynamic type — cannot inline
virtual void process(Data& d);

// With final OR non-virtual: compiler can inline
void process(Data& d) final;

// With concrete type: compiler devirtualises automatically
Circle c{5.0};
c.area();  // compiler knows exact type — devirtualised, potentially inlined
```

### Avoid deep inheritance hierarchies

```cpp
// AVOID: 6 levels of inheritance
class A { virtual void f(); };
class B : A { void f() override; };
class C : B { void f() override; };
// ...

// PREFER: flat hierarchy + composition
class Behaviour { virtual void execute() = 0; };
class Entity {
    std::unique_ptr<Behaviour> behaviour_;
    void update() { behaviour_->execute(); }
};
```

---

## Aggregate Types and Designated Initialisers

An aggregate is a class/struct with no user-provided constructors, no private/protected non-static data members, no virtual functions, and no base classes with private/protected members.

```cpp
// C++20 aggregate: may have base class (if aggregate base)
struct Point { double x, y; };
struct Point3D : Point { double z; };  // C++20: aggregate inheritance

// Aggregate initialisation
Point p{1.0, 2.0};
Point3D p3{{1.0, 2.0}, 3.0};

// C++20: designated initialisers
struct Config {
    std::string host   = "localhost";
    uint16_t    port   = 8080;
    int         timeout = 30;
    bool        tls     = true;
};

Config cfg{
    .host    = "api.example.com",
    .port    = 443,
    // timeout and tls use defaults
};

// Designated initialisers MUST be in declaration order
// Config cfg2{ .port = 80, .host = "x" };  // ERROR: wrong order
```

---

## Class Templates and CTAD

Class Template Argument Deduction (CTAD) allows omitting template arguments when they can be deduced.

```cpp
#include <vector>
#include <pair>
#include <optional>

// C++17 CTAD
std::vector v{1, 2, 3};          // deduces vector<int>
std::pair p{1, 3.14};             // deduces pair<int, double>
std::optional opt{42};            // deduces optional<int>

// Custom class with deduction guide
template<typename T>
class Wrapper {
public:
    explicit Wrapper(T val) : val_(std::move(val)) {}
    T val_;
};

// Deduction guide (C++17)
template<typename T>
Wrapper(T) -> Wrapper<T>;

Wrapper w{42};         // deduces Wrapper<int>
Wrapper w2{3.14};      // deduces Wrapper<double>

// C++20: abbreviated template syntax in class
template<typename T>
requires std::integral<T>
class IntWrapper {
    T value_;
public:
    explicit IntWrapper(T v) : value_(v) {}
};
```

---

## Mixin Pattern and Multiple Inheritance

```cpp
// Mixin: adds functionality via inheritance without conceptual "is-a"
template<typename Derived>
class Printable {
public:
    void print() const {
        static_cast<const Derived*>(this)->to_stream(std::cout);
    }
    std::string to_string() const {
        std::ostringstream oss;
        static_cast<const Derived*>(this)->to_stream(oss);
        return oss.str();
    }
};

template<typename Derived>
class Serialisable {
public:
    std::vector<uint8_t> serialise() const {
        // ... uses Derived's members via CRTP
    }
};

class Config
    : public Printable<Config>
    , public Serialisable<Config>
{
public:
    void to_stream(std::ostream& os) const {
        os << "host=" << host_ << " port=" << port_;
    }
    std::string host_ = "localhost";
    uint16_t port_ = 8080;
};

Config c;
c.print();                      // uses Printable mixin
auto bytes = c.serialise();     // uses Serialisable mixin
```

---

## [[no_unique_address]]

Empty base optimisation (EBO) avoids wasting space for empty base classes. `[[no_unique_address]]` extends this to member variables.

```cpp
#include <memory>

struct EmptyDeleter {
    void operator()(int* p) const { delete p; }
};

// Without [[no_unique_address]]: sizeof includes empty member
struct Wasteful {
    int* ptr;
    EmptyDeleter deleter;  // adds at least 1 byte + padding
};

struct Efficient {
    int* ptr;
    [[no_unique_address]] EmptyDeleter deleter;  // zero size overhead
};

static_assert(sizeof(Efficient) == sizeof(int*));

// This is how std::unique_ptr stores custom deleters efficiently:
template<typename T, typename Deleter = std::default_delete<T>>
class unique_ptr_impl {
    T* ptr;
    [[no_unique_address]] Deleter deleter;
    // If Deleter is stateless (empty), no extra space
};
```

---

## Practical Examples

### Production: value object with full operator set

```cpp
#include <compare>
#include <string>
#include <ostream>
#include <stdexcept>

class Money {
public:
    Money() = default;
    explicit Money(int64_t cents) : cents_{cents} {}

    static Money from_pounds(double pounds) {
        return Money{static_cast<int64_t>(pounds * 100)};
    }

    [[nodiscard]] int64_t cents() const noexcept { return cents_; }
    [[nodiscard]] double  pounds() const noexcept { return cents_ / 100.0; }

    // C++20: spaceship operator generates all comparisons
    auto operator<=>(const Money&) const = default;

    Money operator+(const Money& other) const { return Money{cents_ + other.cents_}; }
    Money operator-(const Money& other) const { return Money{cents_ - other.cents_}; }

    Money& operator+=(const Money& other) { cents_ += other.cents_; return *this; }
    Money& operator-=(const Money& other) { cents_ -= other.cents_; return *this; }

    Money operator*(int64_t factor) const { return Money{cents_ * factor}; }

    friend std::ostream& operator<<(std::ostream& os, const Money& m) {
        return os << "£" << m.pounds();
    }

private:
    int64_t cents_ = 0;
};
```

### Production: RAII handle class

```cpp
#include <utility>
#include <stdexcept>

// Thin RAII wrapper around a C-style resource handle
class FileDescriptor {
public:
    explicit FileDescriptor(int fd) : fd_{fd} {
        if (fd_ < 0) throw std::runtime_error{"invalid fd"};
    }

    ~FileDescriptor() noexcept {
        if (fd_ >= 0) ::close(fd_);
    }

    // Non-copyable: unique ownership
    FileDescriptor(const FileDescriptor&) = delete;
    FileDescriptor& operator=(const FileDescriptor&) = delete;

    // Movable: transfer ownership
    FileDescriptor(FileDescriptor&& other) noexcept
        : fd_{std::exchange(other.fd_, -1)} {}

    FileDescriptor& operator=(FileDescriptor&& other) noexcept {
        if (this != &other) {
            if (fd_ >= 0) ::close(fd_);
            fd_ = std::exchange(other.fd_, -1);
        }
        return *this;
    }

    [[nodiscard]] int get() const noexcept { return fd_; }
    [[nodiscard]] explicit operator bool() const noexcept { return fd_ >= 0; }

private:
    int fd_ = -1;
};
```

---

## Common Mistakes

### Mistake 1: Forgetting virtual destructor in base class

```cpp
class Base {
public:
    virtual void process() {}
    // Missing: virtual ~Base() — memory leak when deleting via base pointer
};

class Derived : public Base {
    std::vector<int> data_;  // leaked!
};

Base* b = new Derived();
delete b;  // UB: ~Base() called, not ~Derived()
```

### Mistake 2: Member initialisation order

```cpp
class Bug {
    int size_ = 10;
    std::vector<int> data_;

    Bug() : data_(size_) {}  // OK: size_ declared first
};

class BadOrder {
    std::vector<int> data_;  // declared FIRST
    int size_ = 10;          // declared second

    BadOrder() : data_(size_) {}  // BUG: data_ initialised before size_!
};
```

### Mistake 3: Slicing

```cpp
void process(Shape s) { /* s is sliced — derived parts lost */ }

Circle c{5.0};
process(c);  // SLICING: Circle copied as Shape

// Correct: use reference or pointer
void process(const Shape& s) { s.area(); /* virtual dispatch works */ }
```

---

## Performance Notes

- Virtual dispatch: ~1–5 ns per call vs direct call; avoid in tight loops
- `final` allows compiler devirtualisation — can reduce to direct call or inline
- Empty base optimisation: inherited empty types take no space
- `[[no_unique_address]]`: member empty types take no space
- In-class member initialisers: zero overhead vs constructor initialiser list
- Aggregate types: no constructor overhead; efficiently initialised with braced init

---

## Interview Questions

**Q: What is the difference between struct and class in C++?**

A: Only default access: `struct` members are `public` by default; `class` members are `private`. Default inheritance is also `public` for struct and `private` for class. Stylistically: use `struct` for POD/aggregate types, `class` for types with invariants.

**Q: Why does a base class with virtual functions need a virtual destructor?**

A: Deleting a derived object via a base pointer calls only the base destructor if it's non-virtual. The derived class's destructor never runs, leaking resources. Making it virtual ensures `delete base_ptr` dispatches to the correct destructor chain.

**Q: What is object slicing?**

A: When a derived object is copied into a base type variable (not a reference/pointer), the derived parts are sliced off. Only the base sub-object is copied. Passing by reference prevents slicing.

**Q: What is CTAD?**

A: Class Template Argument Deduction — C++17 feature allowing template arguments to be deduced from constructor arguments, similar to how function templates deduce their arguments.

---

## Summary

- Use `= default` and `= delete` to clearly express class capabilities
- Prefer composition over inheritance; use `final` to prevent further derivation
- Always add `virtual ~Base() = default` to base classes with virtual functions
- `override` catches typos and signature mismatches at compile time
- Member initialisation order follows declaration order — not initialiser list order
- C++20 designated initialisers make aggregate construction self-documenting
- `[[no_unique_address]]` enables zero-overhead empty member composition
- CTAD reduces template boilerplate in C++17+

---

## Further Reading

- Stroustrup, B. — *A Tour of C++, 3rd Edition*, Chapters 4–5
- *C++ Core Guidelines* — C: Classes section
- Meyers, S. — *Effective C++*, Items 36–40 (inheritance design)
- cppreference.com — Aggregate initialization, CTAD
