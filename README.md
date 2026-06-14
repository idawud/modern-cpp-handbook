# Modern C++ Handbook — Senior Engineer Edition

> **A production-grade reference for experienced engineers entering or deepening their mastery of modern C++17/20/23.**

---

## Who This Book Is For

This handbook is written for **senior software engineers** who already understand programming deeply and want a direct, no-fluff path into modern C++. You may be coming from:

- Java / Kotlin
- C# / .NET
- Go
- Rust
- Python
- JavaScript / TypeScript
- Embedded C
- Legacy C++03/11

You will **not** find explanations of what a loop is. You **will** find explanations of:

- Why `std::move` does not move
- When the rule of zero applies vs the rule of five
- How `std::atomic` memory orders affect CPU pipeline behaviour
- What ABI stability means for shared library consumers
- Why `std::unordered_map` is often the wrong choice under high load

---

## Structure

```
Part 1  — Core Language (Chapters 1–6)
Part 2  — Memory & Ownership (Chapters 7–12)
Part 3  — STL (Chapters 13–16)
Part 4  — Generic Programming (Chapters 17–22)
Part 5  — Concurrency (Chapters 23–28)
Part 6  — Tooling (Chapters 29–36)
Part 7  — Production Engineering (Chapters 37–43)
Part 8  — Networking & Serialization (Chapters 44–48)
Part 9  — Advanced C++ (Chapters 49–54)
Appendices — Reference, Cheat Sheets, Interview Prep
```

---

## Standards Covered

| Standard | Status         |
|----------|----------------|
| C++17    | Fully covered  |
| C++20    | Fully covered  |
| C++23    | Covered        |
| C++26    | Selected topics |

---

## How to Use This Book

- **Transitioning from another language?** Start with Part 1 and Part 2.
- **Struggling with performance?** Jump to Part 7, Chapters 37–38.
- **Interview prep?** See Appendix C and the "Interview Questions" section of each chapter.
- **Setting up a C++ project from scratch?** Start with Part 6.

---

## Code Style

All examples use:
- `snake_case` for variables and functions
- `PascalCase` for types and classes
- `SCREAMING_SNAKE_CASE` for macros (minimised)
- `[[nodiscard]]`, `noexcept`, `constexpr` applied where correct
- No raw owning pointers in new code

---

## Building Examples

Most examples compile with:

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -O2 example.cpp -o example
# or
clang++ -std=c++20 -Wall -Wextra -Wpedantic -O2 example.cpp -o example
```

Specific chapters note when C++23 or additional flags are needed.

---

## Recommended Compilers

| Compiler | Minimum Version |
|----------|----------------|
| GCC      | 12+            |
| Clang    | 15+            |
| MSVC     | VS 2022 17.3+  |

---

*This handbook assumes you respect your users, your teammates, and your hardware. Write accordingly.*
