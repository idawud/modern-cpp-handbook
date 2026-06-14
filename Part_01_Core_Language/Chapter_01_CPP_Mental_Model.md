# Chapter 01 — C++ Mental Model

## Learning Objectives

- Understand how C++ differs fundamentally from managed runtimes
- Build an accurate mental model of the abstract machine
- Understand the "zero-cost abstractions" philosophy
- Map C++ semantics to hardware behaviour
- Understand undefined behaviour and why it is not merely "unpredictable"

---

## Table of Contents

1. [Background](#background)
2. [The Abstract Machine](#the-abstract-machine)
3. [The Value Semantics Model](#the-value-semantics-model)
4. [Zero-Cost Abstractions](#zero-cost-abstractions)
5. [Undefined Behaviour](#undefined-behaviour)
6. [The As-If Rule](#the-as-if-rule)
7. [Translation Units and Linkage](#translation-units-and-linkage)
8. [Practical Examples](#practical-examples)
9. [Production Usage](#production-usage)
10. [Common Mistakes](#common-mistakes)
11. [Performance Notes](#performance-notes)
12. [Interview Questions](#interview-questions)
13. [Summary](#summary)
14. [Further Reading](#further-reading)

---

## Background

Engineers arriving from Java, C#, Go, or Python carry mental models shaped by garbage-collected, managed runtimes. These models are incorrect for C++ and will cause bugs, performance problems, and security vulnerabilities.

The core difference: **C++ gives you direct control of, and direct responsibility for, the machine.** There is no safety net. The language specification defines a hypothetical "abstract machine" and the compiler's job is to implement that machine on real hardware — no more, no less.

---

## The Abstract Machine

The C++ standard does not describe hardware. It describes an **abstract machine** with:

- **Sequence points / sequenced-before relationships** — define evaluation order
- **Memory model** — defines what threads can observe
- **Object lifetime** — defines when constructors and destructors run
- **Value categories** — define what can be moved, copied, or referred to

The compiler is free to implement this abstract machine in any way that produces the same observable behaviour (the **as-if rule**). This is why the compiler can:

- Reorder instructions
- Eliminate dead stores
- Fold constants across translation units with LTO
- Vectorise loops you wrote as scalar code

```
Abstract Machine (C++ Standard)
        |
        | Compiler translates preserving observable behaviour
        |
Real Hardware (x86-64, ARM64, RISC-V, ...)
```

### What "observable behaviour" means

The standard defines observable behaviour as:

1. Reads/writes to `volatile` objects in the specified order
2. I/O operations
3. Calls to `std::abort`, `std::exit`, etc.

**Nothing else is guaranteed to be observable.** The compiler can delete, reorder, or transform any other operation freely.

---

## The Value Semantics Model

C++ defaults to **value semantics**: objects are copied by default. This is the opposite of most managed languages where variables hold references.

```cpp
// Java mental model (incorrect for C++)
// MyObject a = new MyObject();
// MyObject b = a; // b and a refer to the SAME object

// C++ reality
struct Point { int x, y; };

Point a{1, 2};
Point b = a;   // b is an INDEPENDENT copy
b.x = 99;
// a.x is still 1
```

This has profound implications:

- Passing objects to functions by value copies them
- Storing objects in containers copies them
- Returning objects from functions historically copied them (now NRVO/RVO eliminates this)

**Reference semantics in C++** is opt-in via:
- Raw pointers `T*`
- References `T&` / `const T&`
- Smart pointers `std::unique_ptr<T>`, `std::shared_ptr<T>`

```cpp
#include <iostream>
#include <string>

struct Config {
    std::string name;
    int value;
};

void modify_by_value(Config c) {       // copy — caller unchanged
    c.value = 999;
}

void modify_by_ref(Config& c) {        // reference — caller sees change
    c.value = 999;
}

void observe(const Config& c) {        // const ref — no copy, no mutation
    std::cout << c.name << ": " << c.value << "\n";
}

int main() {
    Config cfg{"timeout", 30};
    modify_by_value(cfg);
    observe(cfg);    // timeout: 30  (unchanged)

    modify_by_ref(cfg);
    observe(cfg);    // timeout: 999 (changed)
}
```

---

## Zero-Cost Abstractions

Bjarne Stroustrup's principle: *"What you don't use, you don't pay for. What you do use, you couldn't hand-code any better."*

This means:

- A `std::vector<int>` with no elements has zero heap allocation
- A virtual function costs one indirect call — the minimum possible for runtime polymorphism
- A `unique_ptr<T>` with a default deleter compiles to the same code as a raw pointer
- A template function instantiated for `int` is the same as hand-writing it for `int`

```cpp
#include <memory>

// These two functions produce identical assembly with optimisations enabled:

void raw_pointer_version(int n) {
    int* p = new int(n);
    // ... use p ...
    delete p;
}

void smart_pointer_version(int n) {
    auto p = std::make_unique<int>(n);
    // ... use p ...
    // automatic delete at end of scope
}
```

Verify this yourself at [Compiler Explorer (godbolt.org)](https://godbolt.org).

---

## Undefined Behaviour

Undefined behaviour (UB) is not "it might crash." It means **the compiler is permitted to assume it never happens**, and will optimise accordingly. This leads to security vulnerabilities and silent data corruption that may not manifest in debug builds.

### Classic UB categories

| Category | Example |
|---|---|
| Signed integer overflow | `INT_MAX + 1` |
| Null pointer dereference | `*(int*)nullptr` |
| Out-of-bounds access | `arr[arr.size()]` |
| Use after free | accessing freed memory |
| Data race | two threads, one write, no sync |
| Unsequenced modification | `i = ++i + i++` |
| Strict aliasing violation | reading `int` through `char*` (mostly safe) or `float*` through `int*` (UB) |

### Why UB is dangerous (not just "crashes")

```cpp
// The compiler KNOWS signed overflow is UB.
// Therefore it can ASSUME i+1 > i is always true.
// This "optimisation" removes the overflow check entirely:

bool will_overflow(int i) {
    return i + 1 > i;  // compiler may optimise to: return true;
}

// Real-world consequence: security checks removed by the compiler
void process_data(int size) {
    if (size + HEADER_SIZE < size) {  // integer overflow check — removed!
        throw std::runtime_error("size overflow");
    }
    // proceed with potentially overflowed size
}
```

### Sanitisers

Use `-fsanitize=address,undefined` during development. See Chapter 34.

---

## The As-If Rule

The compiler may transform your code in any way that preserves observable behaviour.

```cpp
// You write:
int compute(int x) {
    int a = x * 2;
    int b = a + 0;
    int c = b * 1;
    return c;
}

// Compiler emits (effectively):
int compute(int x) {
    return x * 2;
}
```

More importantly: the compiler may **reorder memory operations** across threads if no synchronisation is present. This is why `std::atomic` and proper mutexes exist. See Chapter 27.

---

## Translation Units and Linkage

A **translation unit** (TU) is a `.cpp` file after preprocessing. The linker combines them.

```
file_a.cpp  ──→  file_a.o  ──┐
file_b.cpp  ──→  file_b.o  ──┼──→  linker  ──→  executable / .so / .lib
file_c.cpp  ──→  file_c.o  ──┘
```

### Linkage types

| Linkage | Meaning | Keyword |
|---|---|---|
| External | visible across TUs | (default for non-const globals) |
| Internal | visible only in this TU | `static` or anonymous namespace |
| No linkage | local variables | — |

```cpp
// header.h
inline int shared_func() { return 42; }   // inline = defined in multiple TUs, OK
extern int external_var;                   // declaration only

// file_a.cpp
int external_var = 10;                     // definition — one TU only
static int internal_var = 5;              // only visible in this TU

namespace {
    int also_internal = 7;                // anonymous namespace = internal linkage
}
```

### The One Definition Rule (ODR)

Every entity must be **defined exactly once** across the entire program. Templates and `inline` functions are exceptions — they may be defined in multiple TUs as long as all definitions are identical.

Violating ODR is undefined behaviour and the linker may not catch it.

---

## Practical Examples

### Example 1: Lifetime and scope

```cpp
#include <iostream>
#include <string>
#include <vector>

class Resource {
public:
    explicit Resource(std::string name) : name_(std::move(name)) {
        std::cout << "Acquired: " << name_ << "\n";
    }
    ~Resource() {
        std::cout << "Released: " << name_ << "\n";
    }
private:
    std::string name_;
};

int main() {
    std::cout << "--- outer scope ---\n";
    Resource outer{"file_handle"};

    {
        std::cout << "--- inner scope ---\n";
        Resource inner{"db_connection"};
        // inner destroyed here
    }

    std::cout << "--- still in outer ---\n";
    // outer destroyed here
}
// Output:
// --- outer scope ---
// Acquired: file_handle
// --- inner scope ---
// Acquired: db_connection
// Released: db_connection
// --- still in outer ---
// Released: file_handle
```

### Example 2: Value vs reference semantics in containers

```cpp
#include <vector>
#include <string>
#include <iostream>

int main() {
    std::vector<std::string> names;
    names.push_back("Alice");
    names.push_back("Bob");

    // This is a COPY — changes don't affect the vector
    std::string copy = names[0];
    copy = "Charlie";

    // This is a REFERENCE — but dangerous if the vector reallocates!
    std::string& ref = names[0];
    names.push_back("Dave");  // may invalidate ref (reallocation)
    // ref is now potentially dangling — UB if accessed

    // Safe: index again after mutation
    names[0] = "Eve";
    std::cout << names[0] << "\n";  // Eve
}
```

### Example 3: Const correctness as documentation and optimisation

```cpp
#include <string>
#include <vector>

class Database {
public:
    // const method: promise to not modify *this
    // Allows calling on const Database& parameters
    [[nodiscard]] std::size_t record_count() const noexcept {
        return records_.size();
    }

    // Non-const: modifies state
    void insert(std::string record) {
        records_.push_back(std::move(record));
    }

    // const ref parameter: no copy, no mutation
    [[nodiscard]] bool contains(const std::string& key) const {
        for (const auto& r : records_) {
            if (r == key) return true;
        }
        return false;
    }

private:
    std::vector<std::string> records_;
};
```

---

## Production Usage

In production C++ codebases:

- **Every string parameter** that is not mutated should be `const std::string&` or `std::string_view`
- **Every output parameter** should prefer return value over `T&` out-params
- **Every class method** that doesn't modify state must be `const`
- **`[[nodiscard]]`** should be applied to functions whose return value represents a resource or error code
- **`noexcept`** should be applied to functions that genuinely cannot throw — enabling move operations and enabling the compiler to elide exception table entries

```cpp
// Production-grade function signature conventions
class ConnectionPool {
public:
    // nodiscard: caller must handle the connection
    [[nodiscard]] Connection acquire(std::string_view host, uint16_t port);

    // noexcept: cleanup never throws
    void release(Connection conn) noexcept;

    // const + nodiscard: pure query
    [[nodiscard]] std::size_t active_connections() const noexcept;
};
```

---

## Common Mistakes

### Mistake 1: Dangling references

```cpp
// WRONG: returns reference to local
const std::string& get_name() {
    std::string name = "local";
    return name;  // UB: name destroyed at function exit
}

// CORRECT: return by value (NRVO will optimise)
std::string get_name() {
    return "local";
}
```

### Mistake 2: Copying when you should move

```cpp
#include <vector>
#include <string>

std::vector<std::string> build_list() {
    std::vector<std::string> result;
    result.push_back("item1");
    result.push_back("item2");
    return result;  // NRVO: no copy — compiler constructs in-place
}

void process(std::vector<std::string> data) { /* ... */ }

int main() {
    auto list = build_list();
    process(std::move(list));   // explicit move: list is now valid-but-unspecified
    // Don't use list after move
}
```

### Mistake 3: Ignoring `[[nodiscard]]`

```cpp
[[nodiscard]] bool connect(const std::string& host);

int main() {
    connect("db.internal");  // Warning: discarding nodiscard value
    // If connect fails, we proceed anyway — silent bug
}
```

---

## Performance Notes

- **Value semantics enables stack allocation.** Small objects that fit on the stack are dramatically cheaper than heap allocation (no `malloc`, no pointer indirection, cache-friendly).
- **The compiler understands value semantics.** NRVO (Named Return Value Optimisation) and RVO eliminate copies on return. Don't fight this with `std::move` on return statements.
- **`const` enables optimisations.** A `const` reference allows the compiler to cache the value in a register across calls to pure/const functions.
- **Undefined behaviour enables optimisations.** The compiler uses UB assumptions aggressively. Enable sanitisers in debug/CI to catch UB before it becomes a security issue.

---

## Interview Questions

**Q: What is the difference between undefined behaviour and unspecified behaviour?**

A: *Undefined behaviour* (UB) means the standard places no requirements on the program — the implementation may do anything, including deleting your files or producing wrong results silently. *Unspecified behaviour* means the standard allows multiple valid outcomes but the implementation must choose one. Example: evaluation order of function arguments is unspecified (but not UB unless there's a side effect dependency).

**Q: What is the as-if rule?**

A: The compiler may transform code in any way that preserves the observable behaviour of the abstract machine. Observable behaviour includes: volatile reads/writes, I/O, and program termination. The compiler is free to reorder, eliminate, or restructure anything else.

**Q: What is the ODR and what happens when you violate it?**

A: The One Definition Rule states each entity must be defined exactly once across the program. Violation is undefined behaviour; the linker may silently link the wrong definition, causing hard-to-debug runtime errors or security vulnerabilities.

**Q: Why does C++ use value semantics by default, unlike Java?**

A: Value semantics maps directly to hardware: copying a struct is one `memcpy`. It enables stack allocation, eliminates pointer indirection, enables cache-friendly data layouts, and makes ownership clear. Java's reference semantics requires the runtime to manage object lifetimes via GC, adding overhead and non-determinism.

---

## Summary

- C++ describes an abstract machine; the compiler implements it on real hardware with maximum freedom
- Value semantics is the default; reference semantics is opt-in
- Undefined behaviour is not "might crash" — it is a compiler optimisation licence
- The as-if rule permits any transformation that preserves observable behaviour
- Translation units and linkage control visibility across the compiled program
- `const`, `[[nodiscard]]`, and `noexcept` are production-grade tools, not optional niceties

---

## Further Reading

- Stroustrup, B. — *The C++ Programming Language, 4th Edition*, Chapter 1
- *C++ Core Guidelines* — <https://isocpp.github.io/CppCoreGuidelines>
- Lattner, C. — *What Every C Programmer Should Know About Undefined Behavior* — LLVM Blog
- *cppreference.com* — "Undefined behavior" article
- Compiler Explorer — <https://godbolt.org>
