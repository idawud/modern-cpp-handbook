# Appendix D — Best Practices

## Code Organisation

- One class per header file; match filename to class name
- Implementation in `.cpp` files; templates in headers or `.tpp` files
- Use anonymous namespaces for TU-local functions (replaces `static`)
- Prefer `inline` variables (C++17) over `extern` + definition for global constants in headers
- Organise includes: own headers first, then system headers; use `#pragma once`

## Type System

- Use `int32_t`, `uint64_t`, etc. for all protocol, network, and file I/O code
- Use `std::string_view` for read-only string parameters; never `const std::string&` in new APIs
- Use `std::span<T>` for contiguous range parameters; replaces `(T* ptr, size_t len)`
- Use `std::optional<T>` for nullable values; never sentinel `-1` or `nullptr` in logic
- Apply `[[nodiscard]]` to any function returning a resource or error code
- Apply `noexcept` to all move constructors, swap functions, and destructors
- Apply `explicit` to single-argument constructors and conversion operators

## Ownership

- Default: `std::unique_ptr<T>` for all heap objects
- Shared ownership: `std::shared_ptr<T>` only when genuinely required
- Non-owning observers: raw pointer `T*` or reference `T&` — never `shared_ptr` just to share
- Factory functions return `std::unique_ptr<T>` — ownership is explicit
- Never use `new`/`delete` in application code; use `make_unique`/`make_shared`

## Classes

- Follow Rule of Zero: if members manage their own resources, declare no special members
- Follow Rule of Five: if you define any special member, define all five
- Mark move ops `noexcept` — required for `std::vector` to use moves on reallocation
- Mark virtual destructors in all base classes with virtual functions
- Use `override` on every overridden virtual function; use `final` to prevent further overriding
- Prefer composition over inheritance for code reuse
- Keep class interfaces minimal; every public method is a contract

## Error Handling

- Use exceptions for unrecoverable errors that violate preconditions
- Use `std::optional<T>` for expected absent values (e.g., `find()`)
- Use `std::expected<T, E>` (C++23) for recoverable errors (e.g., parse, network)
- Never use return codes without `[[nodiscard]]`
- Destructors must be `noexcept` — catch and log, never propagate

## Concurrency

- All shared mutable state must be synchronised: `std::mutex`, `std::atomic`, or message-passing
- Use `std::jthread` (C++20) instead of `std::thread` for RAII joining
- Mark move constructors `noexcept` — required for `std::vector` thread safety with moves
- Use `std::scoped_lock` for locking multiple mutexes — prevents deadlock
- Pad concurrent data to 64 bytes with `alignas(64)` — prevents false sharing
- Use `std::atomic<T>` with explicit memory orders; avoid default `seq_cst` when `acquire/release` suffices

## Performance

- Profile before optimising — never guess where the bottleneck is
- Prefer `std::vector` over all other containers by default — cache-friendly
- `emplace_back` > `push_back(T{...})` — constructs in-place, avoids temporary
- `reserve()` before filling vector with known size — avoids reallocations
- Avoid `std::function` in hot paths — use template parameters for zero-overhead callables
- Avoid virtual dispatch in inner loops — devirtualise with `final` or templates
- Enable LTO in release builds: `set(CMAKE_INTERPROCEDURAL_OPTIMIZATION TRUE)`

## Testing

- Write tests first (or alongside) production code — not after
- Use GoogleTest fixtures (`TEST_F`) for shared setup/teardown
- Use GoogleMock for isolating units from their dependencies (dependency injection)
- Run ASan + UBSan on every PR: `cmake -DENABLE_SANITIZERS=ON`
- Run TSan in a separate CI job for multithreaded code
- Use `EXPECT_*` for non-fatal; `ASSERT_*` for fatal (stops test on failure)

## Tooling

- Use CMake 3.20+ with target-based configuration — no global variables
- Use vcpkg or Conan for dependency management — reproducible builds
- Enable `-Wall -Wextra -Wpedantic -Werror` in CI
- Use `clang-format` for consistent formatting; configure via `.clang-format`
- Use `clang-tidy` for static analysis in CI
- Use `ccache` or `sccache` to speed up CI builds

## C++ Core Guidelines Highlights

- `C.21`: If you define or delete any special member, define or delete them all
- `R.3`: A raw pointer is non-owning
- `R.11`: Avoid calling `new` and `delete` explicitly
- `ES.28`: Use lambdas for complex initialisation, especially of `const` variables
- `CP.1`: Assume your code will run as part of a multi-threaded program
- `I.13`: Do not pass an array as a single pointer — use `span`
