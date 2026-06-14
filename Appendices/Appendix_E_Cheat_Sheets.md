# Appendix E — Cheat Sheets

## Smart Pointer Cheat Sheet

```cpp
// unique_ptr — single owner, zero overhead
auto p = std::make_unique<Widget>(args...);   // ALWAYS use make_unique
p->method();           // access
*p;                    // dereference
p.get();               // raw non-owning pointer
p.reset();             // delete and null
p.release();           // give up ownership (YOU must delete)
std::move(p);          // transfer ownership

// shared_ptr — shared ownership
auto s = std::make_shared<Widget>(args...);   // ALWAYS use make_shared
s.use_count();         // reference count
s.unique();            // use_count() == 1

// weak_ptr — non-owning observer
std::weak_ptr<Widget> w = s;
if (auto locked = w.lock()) { /* alive */ }
w.expired();           // check without locking

// Custom deleter
auto f = std::unique_ptr<FILE, decltype(&fclose)>(fopen("x","r"), &fclose);
```

---

## Move Semantics Cheat Sheet

```cpp
// std::move: cast to xvalue (does NOT move)
std::string t = std::move(s);     // s now valid-but-unspecified

// std::forward: preserve value category in template
template<typename T>
void wrapper(T&& arg) {
    target(std::forward<T>(arg)); // lvalue → lvalue, rvalue → rvalue
}

// std::exchange: set new value, return old
int old = std::exchange(x, 0);

// Move ctor template:
MyClass(MyClass&& o) noexcept
    : data_{std::exchange(o.data_, nullptr)}
    , size_{std::exchange(o.size_, 0)}
{}

// Return by value (NRVO applies — DON'T move):
Widget make_widget() {
    Widget w{...};
    return w;       // GOOD — NRVO
    // NOT: return std::move(w); — disables NRVO
}
```

---

## Lambda Cheat Sheet

```cpp
// Capture modes:
[]          // no capture
[x]         // copy of x
[&x]        // reference to x
[=]         // copy all used variables
[&]         // reference all used variables
[&, x]      // reference all, copy x
[=, &x]     // copy all, reference x
[*this]     // copy of *this (C++17)
[this]      // pointer to this

// Specifiers:
[x]() mutable { ++x; }    // can modify copy-captured vars
[]() noexcept { }         // noexcept lambda
[]() consteval { }        // must evaluate at compile time (C++20)

// Generic lambda (C++14):
[](auto x, auto y) { return x + y; }

// Explicit template (C++20):
[]<typename T>(T x) { return x * 2; }

// Recursive (C++23):
[](this auto self, int n) -> int {
    return n <= 1 ? n : self(n-1) + self(n-2);
};

// IIFE:
const auto result = [&]() -> int { return compute(); }();
```

---

## Template Cheat Sheet

```cpp
// Function template:
template<typename T>
T max_val(T a, T b) { return a > b ? a : b; }

// Class template:
template<typename T, std::size_t N>
class FixedArray { T data_[N]; };

// Variadic:
template<typename... Ts>
void print(Ts&&... args) { (std::cout << ... << args); }

// Concepts (C++20):
template<std::integral T> T double_it(T x) { return x * 2; }
auto add(std::integral auto a, std::integral auto b) { return a + b; }

// enable_if (pre-C++20):
template<typename T, std::enable_if_t<std::is_integral_v<T>, int> = 0>
T f(T x);

// if constexpr:
template<typename T>
auto to_str(T x) {
    if constexpr (std::is_same_v<T, bool>) return x ? "true" : "false";
    else return std::to_string(x);
}

// Fold expressions (C++17):
(args + ...)        // right fold
(... + args)        // left fold
(args + ... + 0)    // right fold with init
```

---

## Concurrency Cheat Sheet

```cpp
// Thread:
std::jthread t{fn};               // auto-join on destruction
std::jthread t{fn, arg1, arg2};   // pass args
std::jthread t{[&x]{ use(x); }}; // lambda (careful with lifetimes!)

// Mutex:
std::mutex m;
std::lock_guard lock{m};          // simple RAII lock
std::unique_lock lock{m};         // flexible (for condition_variable)
std::scoped_lock lock{m1, m2};    // multi-mutex deadlock-free lock
std::shared_lock slock{rw_mutex}; // reader lock

// Condition variable:
std::condition_variable cv;
cv.wait(lock, [&]{ return !queue.empty(); });  // spurious-wakeup safe
cv.notify_one();
cv.notify_all();

// Atomic:
std::atomic<int> n{0};
n.fetch_add(1, std::memory_order_relaxed);   // counter
n.store(val, std::memory_order_release);     // publish
n.load(std::memory_order_acquire);           // consume published

// Future / Promise:
std::promise<int> p;
std::future<int> f = p.get_future();
// thread: p.set_value(42) or p.set_exception(e)
int result = f.get();  // blocks, rethrows exception

// Async:
auto f = std::async(std::launch::async, fn, args...);
auto result = f.get();
```

---

## STL Algorithm Cheat Sheet

```cpp
// Searching:
std::find(b,e,val)              // O(n) — returns iterator or end
std::find_if(b,e,pred)          // O(n) — first matching predicate
std::binary_search(b,e,val)     // O(log n) — sorted range
std::lower_bound(b,e,val)       // O(log n) — first >= val
std::upper_bound(b,e,val)       // O(log n) — first >  val
std::count(b,e,val)             // O(n) — count occurrences
std::any_of(b,e,pred)           // O(n) — short-circuits
std::all_of(b,e,pred)           // O(n) — short-circuits

// Sorting:
std::sort(b,e)                  // O(n log n) — not stable
std::stable_sort(b,e)           // O(n log n) — stable
std::partial_sort(b,m,e)        // O(n log k) — first k sorted
std::nth_element(b,n,e)         // O(n) — nth in correct position

// Modifying:
std::transform(b,e,out,fn)      // apply fn to each, write to out
std::copy(b,e,out)              // copy range to output
std::fill(b,e,val)              // fill with val
std::reverse(b,e)               // reverse in-place
std::unique(b,e)                // remove consecutive dupes, return new end
std::remove(b,e,val)            // "remove" (move to end), return new end
std::remove_if(b,e,pred)        // remove matching, return new end

// Erase-remove idiom:
v.erase(std::remove_if(v.begin(), v.end(), pred), v.end());
std::erase_if(v, pred);         // C++20 one-liner

// Numeric:
std::accumulate(b,e,init)       // sum (sequential)
std::reduce(b,e,init)           // sum (may be parallel)
std::iota(b,e,start)            // fill with start, start+1, ...
std::partial_sum(b,e,out)       // prefix sum
auto [mn,mx] = std::minmax_element(b,e);
```

---

## Range Adaptors Cheat Sheet (C++20)

```cpp
namespace rv = std::views;

v | rv::filter(pred)             // keep elements where pred(e)
v | rv::transform(fn)            // apply fn to each element
v | rv::take(n)                  // first n elements
v | rv::drop(n)                  // skip first n elements
v | rv::take_while(pred)         // take while pred holds
v | rv::drop_while(pred)         // drop while pred holds
v | rv::reverse                  // reverse iteration
v | rv::keys                     // keys of map/pair range
v | rv::values                   // values of map/pair range
nested | rv::join                // flatten nested ranges

rv::iota(0, 10)                  // [0, 1, ..., 9]
rv::iota(0)                      // infinite: 0, 1, 2, ...
rv::single(42)                   // one-element range

// Materialise:
std::vector<int> v;
std::ranges::copy(view, std::back_inserter(v));
auto v2 = view | std::ranges::to<std::vector>(); // C++23
```

---

## Error Handling Decision Tree

```
Does the function allocate/access resources that can fail?
  Yes → Use exceptions for unrecoverable errors (constructor, operator new)
       Use std::expected<T,E> for recoverable errors (parse, connect, read)
       Use std::optional<T> for "not found" (no error semantics)
  No  → Return the value directly; assert preconditions

Is the error expected in normal usage (e.g., file not found)?
  Yes → std::optional or std::expected (caller should handle it)
  No  → throw exception (caller typically doesn't expect it)

Is this a programming error (bug)?
  Yes → assert() in debug, UB or terminate in release
  No  → return error value or throw
```

---

## CMake Quick Reference

```cmake
cmake_minimum_required(VERSION 3.20)
project(MyApp VERSION 1.0 LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Library:
add_library(mylib STATIC src/a.cpp src/b.cpp)
target_include_directories(mylib PUBLIC include/ PRIVATE src/)
target_compile_options(mylib PRIVATE -Wall -Wextra)
target_link_libraries(mylib PUBLIC dep1 PRIVATE dep2)

# Executable:
add_executable(myapp src/main.cpp)
target_link_libraries(myapp PRIVATE mylib)

# FetchContent:
include(FetchContent)
FetchContent_Declare(dep GIT_REPOSITORY ... GIT_TAG ...)
FetchContent_MakeAvailable(dep)

# Tests:
enable_testing()
add_executable(tests tests/main.cpp)
target_link_libraries(tests PRIVATE mylib GTest::gtest_main)
include(GoogleTest)
gtest_discover_tests(tests)

# Build:
# cmake -B build -DCMAKE_BUILD_TYPE=Release
# cmake --build build --parallel
# ctest --test-dir build -V
```
