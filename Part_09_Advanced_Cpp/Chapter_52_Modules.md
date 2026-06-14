# Chapter 52 — Modules (C++20)

## Learning Objectives
- Understand C++20 modules and how they differ from headers
- Write module interface units and implementation units
- Import standard library modules
- Integrate modules with CMake

---

## Background

C++20 Modules replace the textual inclusion (`#include`) model with a semantic import model. Benefits:
- **Faster compilation**: parse once, import many times (no re-parsing headers)
- **No ODR issues from include order**
- **Better encapsulation**: only explicitly exported names are visible
- **No macro leakage** between modules

---

## Module Interface Unit

```cpp
// math.cppm — module interface unit (exported API)
export module math;

import <cmath>;    // import standard header unit
import <stdexcept>;

// Export individual declarations:
export double sqrt_safe(double x) {
    if (x < 0) throw std::domain_error{"sqrt of negative"};
    return std::sqrt(x);
}

export constexpr double PI = 3.14159265358979323846;

// Export a class:
export class Vector2D {
public:
    double x, y;
    Vector2D(double x, double y) : x{x}, y{y} {}
    double length() const { return std::sqrt(x*x + y*y); }
    Vector2D operator+(const Vector2D& o) const { return {x+o.x, y+o.y}; }
};

// Non-exported: visible only within this module
double internal_helper(double x) { return x * x; }

// Export a namespace:
export namespace geometry {
    double circle_area(double r) { return PI * r * r; }
    double circle_perimeter(double r) { return 2.0 * PI * r; }
}
```

---

## Module Implementation Unit

```cpp
// math_impl.cpp — implementation unit (not exported)
module math;  // contributes to 'math' module

// Can access all of math module's internals
// Implementation details live here — separate from interface
```

---

## Importing Modules

```cpp
// main.cpp
import math;  // import module (not #include!)
import <iostream>;

int main() {
    std::cout << math::PI << "\n";  // works if PI is in 'math' namespace
    std::cout << PI << "\n";        // works if exported into global namespace
    std::cout << sqrt_safe(2.0) << "\n";

    Vector2D v{3.0, 4.0};
    std::cout << v.length() << "\n";  // 5.0

    std::cout << geometry::circle_area(5.0) << "\n";
}
```

---

## Module Partitions

```cpp
// Large module split into partitions:

// math-core.cppm — partition
export module math:core;
export double add(double a, double b) { return a + b; }

// math-trig.cppm — partition
export module math:trig;
import <cmath>;
export double sin_deg(double deg) { return std::sin(deg * 3.14159 / 180.0); }

// math.cppm — primary interface re-exports partitions
export module math;
export import :core;   // re-export partition
export import :trig;
```

---

## CMake Integration

```cmake
# CMake 3.28+ has first-class module support:
cmake_minimum_required(VERSION 3.28)
project(MyApp CXX)

set(CMAKE_CXX_STANDARD 20)

add_library(math_module)
target_sources(math_module
    PUBLIC FILE_SET CXX_MODULES FILES
        math.cppm
        math_impl.cpp
)

add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE math_module)
```

---

## Summary
- Modules: semantic import vs textual inclusion → faster builds, no ODR issues
- `export module name`: declares a module interface unit
- `export`: makes a declaration visible to importers
- `import module_name`: import instead of `#include`
- Module partitions: split large modules into sub-units
- CMake 3.28+: `FILE_SET CXX_MODULES` for module source files

---
