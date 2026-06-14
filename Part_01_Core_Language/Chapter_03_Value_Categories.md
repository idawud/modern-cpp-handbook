# Chapter 03 — Value Categories

## Learning Objectives

- Understand lvalue, rvalue, xvalue, glvalue, and prvalue precisely
- Know when and why value categories matter
- Understand reference collapsing and perfect forwarding
- Apply `std::forward` correctly
- Understand NRVO and when not to std::move on return

---

## Table of Contents

1. [Background](#background)
2. [The Value Category Taxonomy](#taxonomy)
3. [lvalues](#lvalues)
4. [rvalues, prvalues, xvalues](#rvalues)
5. [Reference Types: lvalue, rvalue, forwarding](#references)
6. [Reference Collapsing](#reference-collapsing)
7. [std::forward and Perfect Forwarding](#perfect-forwarding)
8. [Return Value Optimisation (RVO/NRVO)](#rvo)
9. [Practical Examples](#practical-examples)
10. [Common Mistakes](#common-mistakes)
11. [Performance Notes](#performance-notes)
12. [Interview Questions](#interview-questions)
13. [Summary](#summary)
14. [Further Reading](#further-reading)

---

## Background

Value categories are one of the most misunderstood aspects of C++. Most engineers learn "lvalue = has address, rvalue = temporary" and stop there. This is insufficient to understand move semantics, perfect forwarding, or why `std::move` on a return statement is often wrong.

The value category of an expression determines:
- Whether it can appear on the left side of assignment
- Whether it can bind to an lvalue or rvalue reference
- Whether it can be moved from

---

## The Value Category Taxonomy

```
             Expression
                 |
         ┌───────┴───────┐
       glvalue         rvalue
         |                |
    ┌────┴────┐      ┌────┴────┐
  lvalue    xvalue  xvalue  prvalue

Simplified:
  lvalue  = "generalised lvalue with identity, not movable by default"
  prvalue = "pure rvalue — no identity, movable"
  xvalue  = "expiring value — has identity, but movable"
  glvalue = lvalue | xvalue
  rvalue  = prvalue | xvalue
```

| Category | Has Identity | Can be Moved From |
|---|---|---|
| lvalue   | Yes | No (by default) |
| prvalue  | No  | Yes |
| xvalue   | Yes | Yes |

**Identity** means the expression refers to a persistent object with an address you can take.

---

## lvalues

An lvalue is any expression that refers to an object with a persistent location in memory.

```cpp
int x = 5;
x;            // lvalue — x has an address
x = 10;       // lvalue on left of assignment — valid

int arr[3]{};
arr[0];       // lvalue — array element has address

std::string s = "hello";
s[0];         // lvalue — char has address

// Functions returning lvalue references produce lvalues:
int& ref_to_x = x;
ref_to_x;     // lvalue

// Prefix ++ returns lvalue:
int i = 0;
++i;          // lvalue — refers to i
```

---

## rvalues, prvalues, xvalues

### prvalue (pure rvalue)
A temporary with no persistent identity. Cannot take its address.

```cpp
42;                         // prvalue — integer literal
3.14;                       // prvalue
std::string{"hello"};       // prvalue — temporary string
x + 1;                      // prvalue — arithmetic result
i++;                        // prvalue — postfix returns old value copy
[](){ return 1; };          // prvalue — lambda
```

### xvalue (expiring value)
An object that has identity (address) but is declared to be "expirable" — its resources may be moved.

```cpp
std::string s = "hello";
std::move(s);               // xvalue — s is named, but declared movable
static_cast<std::string&&>(s);  // xvalue — same as above

// Returning a named local by value triggers NRVO, not xvalue;
// but calling std::move on it produces an xvalue:
std::string produce() {
    std::string result = "data";
    return result;           // NRVO — not an xvalue, compiler constructs in-place
    // return std::move(result);  // xvalue — but PREVENTS NRVO — BAD
}
```

---

## Reference Types

### lvalue reference `T&`

Binds to lvalues only (unless `const`).

```cpp
int x = 5;
int& r = x;       // OK: x is lvalue
// int& r2 = 5;   // ERROR: 5 is prvalue, cannot bind to non-const lvalue ref

const int& cr = 5;  // OK: const lvalue ref extends lifetime of temporary
```

### rvalue reference `T&&`

Binds to rvalues (prvalues and xvalues). Enables move semantics.

```cpp
int&& rr = 5;          // binds to prvalue 5
std::string&& sr = std::string{"hello"};  // binds to prvalue temp

// rvalue ref parameter:
void process(std::string&& s) {
    // s is an lvalue INSIDE this function (it has a name!)
    // must std::move to forward its rvalue-ness:
    store(std::move(s));
}

std::string name = "Alice";
process(std::move(name));  // move name into process
// name is now in a valid-but-unspecified state
```

**Critical insight:** A named rvalue reference is an lvalue inside the function body.

```cpp
void sink(std::string&& s) {
    // s is an LVALUE here because it has a name
    std::string copy = s;           // COPIES — s is lvalue
    std::string moved = std::move(s); // MOVES — we explicitly cast to xvalue
}
```

---

## Reference Collapsing

When forming a reference to a reference (which happens in templates), reference collapsing rules apply:

| Outer | Inner | Result |
|---|---|---|
| T&  | T&  | T&  |
| T&  | T&& | T&  |
| T&& | T&  | T&  |
| T&& | T&& | T&& |

*"Any lvalue ref wins."*

```cpp
template<typename T>
void f(T&& param) {
    // T&& with deduction is a "forwarding reference" (universal reference)
    // If called with lvalue int x: T deduced as int&, param is int& && = int&
    // If called with rvalue 5:     T deduced as int,  param is int&&
}
```

---

## Perfect Forwarding

`std::forward<T>` conditionally casts to an rvalue reference based on `T`:
- If `T` is an lvalue reference type (`int&`): forward as lvalue (no-op cast)
- If `T` is a non-reference type (`int`): forward as rvalue (cast to `T&&`)

```cpp
#include <utility>
#include <string>
#include <iostream>

void process(std::string& s) {
    std::cout << "lvalue: " << s << "\n";
}

void process(std::string&& s) {
    std::cout << "rvalue: " << s << "\n";
}

// Perfect forwarding wrapper
template<typename T>
void wrapper(T&& arg) {
    // WITHOUT forward: always calls lvalue overload (arg is named = lvalue)
    // WITH forward: preserves original value category
    process(std::forward<T>(arg));
}

int main() {
    std::string s = "hello";
    wrapper(s);              // calls process(std::string&)   — lvalue preserved
    wrapper(std::move(s));   // calls process(std::string&&)  — rvalue preserved
    wrapper("temporary");    // calls process(std::string&&)  — prvalue = rvalue
}
```

### Variadic perfect forwarding

```cpp
template<typename... Args>
void log_and_forward(Args&&... args) {
    // ... log ...
    some_function(std::forward<Args>(args)...);
}
```

---

## Return Value Optimisation (RVO/NRVO)

The compiler may construct the return value directly in the caller's storage, eliminating the copy/move entirely.

**RVO** (unnamed): always applied for prvalues  
**NRVO** (named): applied when a named local variable is returned — compiler may construct it in-place

```cpp
std::string make_string() {
    return std::string{"hello"};  // RVO: constructs directly in caller
}

std::string make_named() {
    std::string result;
    result = "hello";
    return result;  // NRVO: compiler may construct 'result' in caller's slot
}

// WRONG: std::move PREVENTS NRVO by turning the expression into an xvalue
// The compiler cannot apply NRVO to an xvalue
std::string make_moved() {
    std::string result;
    result = "hello";
    return std::move(result);  // PREVENTS NRVO — may be SLOWER
}
```

### C++17: guaranteed copy elision for prvalues

In C++17, copy elision for prvalues is **mandatory**, not optional.

```cpp
// In C++17, this is guaranteed to construct exactly once,
// even if copy/move constructor is deleted:
struct NonMovable {
    NonMovable() = default;
    NonMovable(const NonMovable&) = delete;
    NonMovable(NonMovable&&) = delete;
};

NonMovable make() {
    return NonMovable{};  // guaranteed RVO in C++17+
}

auto nm = make();  // zero copies — guaranteed
```

---

## Practical Examples

### Example 1: Move-aware container

```cpp
#include <vector>
#include <string>
#include <utility>

class EventQueue {
public:
    // Accept by value — let the caller decide copy vs move
    void push(std::string event) {
        events_.push_back(std::move(event));
    }

    // Return by value — NRVO will handle it
    [[nodiscard]] std::string pop() {
        if (events_.empty()) return {};
        std::string result = std::move(events_.back());
        events_.pop_back();
        return result;  // NRVO
    }

private:
    std::vector<std::string> events_;
};

int main() {
    EventQueue q;
    std::string e = "login";
    q.push(e);             // copy (e still valid)
    q.push(std::move(e));  // move (e in unspecified state)
    q.push("logout");      // temporary — one move into vector
}
```

### Example 2: Factory with perfect forwarding

```cpp
#include <memory>
#include <utility>

template<typename T, typename... Args>
[[nodiscard]] std::unique_ptr<T> make(Args&&... args) {
    return std::make_unique<T>(std::forward<Args>(args)...);
}

struct Server {
    Server(std::string host, uint16_t port, bool tls)
        : host_(std::move(host)), port_(port), tls_(tls) {}
    std::string host_;
    uint16_t port_;
    bool tls_;
};

auto s = make<Server>("localhost", uint16_t{8080}, true);
// Args deduced as std::string&&, uint16_t&&, bool&&
// Perfect forwarding passes them to Server's constructor
```

### Example 3: Forwarding references vs rvalue references

```cpp
// rvalue reference parameter — NOT a forwarding reference
// T is fixed; && is always rvalue
void sink(std::string&& s);      // binds only to rvalues

// forwarding reference — T is deduced; may bind to anything
template<typename T>
void forward_it(T&& t);          // binds to lvalues AND rvalues

// NOT a forwarding reference — T is specified, not deduced
template<typename T>
void not_forwarding(std::vector<T>&& v);  // rvalue ref only
```

---

## Common Mistakes

### Mistake 1: Moving from a named rvalue reference

```cpp
void f(std::string&& s) {
    g(s);           // COPY — s is lvalue inside f
    g(std::move(s)); // MOVE — correct if you're done with s
}
```

### Mistake 2: std::move on return

```cpp
// WRONG: prevents NRVO, adds unnecessary move
std::vector<int> build() {
    std::vector<int> v;
    // ... fill v ...
    return std::move(v);  // BAD: disables NRVO
}

// CORRECT:
std::vector<int> build() {
    std::vector<int> v;
    // ... fill v ...
    return v;  // NRVO applies
}
```

### Mistake 3: Forgetting to forward in a variadic template

```cpp
template<typename... Args>
void bad_wrapper(Args&&... args) {
    target(args...);            // WRONG: always passes as lvalues
}

template<typename... Args>
void good_wrapper(Args&&... args) {
    target(std::forward<Args>(args)...);  // CORRECT
}
```

### Mistake 4: Using std::forward on an lvalue ref parameter

```cpp
void f(int& x) {
    // std::forward<int&>(x) = std::forward on lvalue ref
    // Equivalent to static_cast<int&>(x) — correct but unusual
    // std::forward should only be used with deduced T
}
```

---

## Performance Notes

- RVO/NRVO eliminate copy/move for local variables returned by value — trust the compiler
- Passing large objects by value + `std::move` inside is often correct — one move vs one copy
- `std::move` is a cast — it has no runtime cost itself; the move constructor/assignment has cost
- Forwarding references avoid copies across wrapper layers at zero runtime cost
- `std::string_view`, `std::span` are non-owning views — pass by value (they're cheap to copy)

---

## Interview Questions

**Q: What is the difference between an rvalue reference parameter and a forwarding reference?**

A: A forwarding reference is `T&&` where `T` is a **deduced** template parameter. It can bind to both lvalues and rvalues due to reference collapsing. An rvalue reference `T&&` where `T` is fixed (not deduced) only binds to rvalues.

**Q: Is a named rvalue reference an lvalue or rvalue inside the function?**

A: It is an lvalue. Once you name something, it has identity. To pass its rvalue-ness forward, you must explicitly use `std::move` or `std::forward`.

**Q: Why should you not `std::move` a return statement?**

A: `return local_var;` enables NRVO — the compiler constructs the object directly in the caller's return slot. `return std::move(local_var);` produces an xvalue, which disables NRVO. The compiler then performs a move construction, which is slower than NRVO (zero construction).

**Q: What does reference collapsing mean?**

A: When a reference to a reference is formed (in template instantiation), the rules collapse them: T& + any = T&; T&& + T&& = T&&. Any lvalue reference wins.

---

## Summary

- lvalue: has identity, persistent address, not movable by default
- prvalue: no identity, temporary, movable
- xvalue: has identity, but declared movable (`std::move`)
- `T&&` on a deduced parameter is a forwarding reference, not just an rvalue reference
- Named rvalue references are lvalues inside the function body
- Use `std::forward<T>` to preserve value category through wrapper functions
- Do not `std::move` on return — you disable NRVO
- C++17 guarantees copy elision for prvalues

---

## Further Reading

- Meyers, S. — *Effective Modern C++*, Items 23–30 (move semantics and forwarding)
- Thomas Becker — *C++ Rvalue References Explained*
- cppreference.com — "Value categories"
- P1949 — C++20 value category interactions
