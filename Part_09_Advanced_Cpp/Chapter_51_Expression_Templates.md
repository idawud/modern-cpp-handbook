# Chapter 51 — Expression Templates

## Learning Objectives
- Understand expression templates and lazy evaluation
- Implement a simple vector expression template library
- Understand how Eigen and Blaze use expression templates
- Know the trade-offs: compile time vs runtime performance

---

## Background

Expression templates are a compile-time technique where arithmetic expressions are represented as types. Instead of evaluating `a + b + c` immediately (creating temporaries), the entire expression is captured as a type, then evaluated in a single pass when assigned. This eliminates temporary objects and enables loop fusion.

Used in: Eigen (linear algebra), Blaze, Boost.uBLAS, C++ numeric libraries.

---

## The Problem: Temporaries in Arithmetic

```cpp
// Naive vector addition:
class Vec {
    std::vector<double> data_;
public:
    Vec operator+(const Vec& o) const {
        Vec result(data_.size());
        for (size_t i = 0; i < data_.size(); ++i)
            result.data_[i] = data_[i] + o.data_[i];
        return result;  // temporary!
    }
};

// This expression: a + b + c + d
// Creates 3 temporaries, makes 3 passes over the data
// For N=1,000,000 doubles: 3 heap allocs + 3×N reads + 3×N writes
```

---

## Expression Template Solution

```cpp
#include <cstddef>
#include <vector>
#include <cassert>

// Expression: holds a reference to the original vector
template<typename E>
class VecExpr {
public:
    double operator[](std::size_t i) const {
        return static_cast<const E&>(*this)[i];
    }
    std::size_t size() const {
        return static_cast<const E&>(*this).size();
    }
};

// Terminal: actual vector storage
class Vec : public VecExpr<Vec> {
    std::vector<double> data_;
public:
    explicit Vec(std::size_t n, double val = 0.0) : data_(n, val) {}

    // Evaluate from any expression:
    template<typename E>
    Vec(const VecExpr<E>& expr) : data_(expr.size()) {
        for (std::size_t i = 0; i < data_.size(); ++i)
            data_[i] = expr[i];  // single-pass evaluation!
    }

    template<typename E>
    Vec& operator=(const VecExpr<E>& expr) {
        assert(data_.size() == expr.size());
        for (std::size_t i = 0; i < data_.size(); ++i)
            data_[i] = expr[i];
        return *this;
    }

    double operator[](std::size_t i) const { return data_[i]; }
    double& operator[](std::size_t i)      { return data_[i]; }
    std::size_t size() const               { return data_.size(); }
};

// Expression node: addition (lazy — stores references, no evaluation)
template<typename LHS, typename RHS>
class VecAdd : public VecExpr<VecAdd<LHS, RHS>> {
    const LHS& lhs_;
    const RHS& rhs_;
public:
    VecAdd(const LHS& l, const RHS& r) : lhs_{l}, rhs_{r} {}
    double      operator[](std::size_t i) const { return lhs_[i] + rhs_[i]; }
    std::size_t size()                    const { return lhs_.size(); }
};

// Operator+ builds the expression tree without evaluating:
template<typename LHS, typename RHS>
VecAdd<LHS, RHS> operator+(const VecExpr<LHS>& l, const VecExpr<RHS>& r) {
    return {static_cast<const LHS&>(l), static_cast<const RHS&>(r)};
}

// Usage:
Vec a(1000, 1.0), b(1000, 2.0), c(1000, 3.0);

// a + b + c builds a type:
// VecAdd<VecAdd<Vec, Vec>, Vec>
// No temporaries created yet!
Vec result = a + b + c;  // single-pass evaluation in Vec constructor
// Only ONE pass over the data: result[i] = a[i] + b[i] + c[i]
```

---

## Adding More Operations

```cpp
// Scalar multiply
template<typename E>
class VecScale : public VecExpr<VecScale<E>> {
    const E& expr_;
    double   factor_;
public:
    VecScale(const E& e, double f) : expr_{e}, factor_{f} {}
    double      operator[](std::size_t i) const { return expr_[i] * factor_; }
    std::size_t size()                    const { return expr_.size(); }
};

template<typename E>
VecScale<E> operator*(const VecExpr<E>& e, double s) {
    return {static_cast<const E&>(e), s};
}
template<typename E>
VecScale<E> operator*(double s, const VecExpr<E>& e) { return e * s; }

// Now: result = 2.0 * a + b - 3.0 * c
// Type: VecAdd<VecScale<Vec>, VecAdd<Vec, VecScale<Vec>>>
// Evaluation: single pass, zero temporaries
```

---

## Real-World Usage: Eigen

```cpp
#include <Eigen/Dense>

Eigen::VectorXd a(1000), b(1000), c(1000), result(1000);
// Expression templates: zero temporaries, single pass
result = 2.0 * a + b - 3.0 * c;

Eigen::MatrixXd A(100, 100), B(100, 100), C(100, 100);
// This builds a lazy expression, evaluated on assignment:
Eigen::MatrixXd R = A * B + C;
// Eigen fuses the multiply and add into a single pass where possible
```

---

## Interview Questions

**Q: What is the key benefit of expression templates?**
A: They eliminate temporaries and enable loop fusion. Instead of `a + b + c` creating two intermediate vectors, the entire expression is represented as a type and evaluated in a single pass during assignment.

**Q: What are the downsides of expression templates?**
A: Significantly increased compile times (deep type nesting), complex error messages, and potential for dangling references (if expression outlives its operands).

---

## Summary
- Expression templates: represent arithmetic as types, defer evaluation to assignment
- Eliminates temporaries: `result = a + b + c` — one pass, zero heap allocations
- Used in: Eigen, Blaze, Boost.uBLAS
- Trade-off: zero runtime overhead vs significant compile-time cost and complex types

---
