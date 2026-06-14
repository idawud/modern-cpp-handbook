# Chapter 44 — Asio (Networking)

## Learning Objectives
- Use Asio (standalone or Boost) for async I/O
- Write TCP clients and servers with coroutines
- Apply executor model and thread pools
- Handle timeouts and cancellation

---

## Background

Asio (Asynchronous I/O) is the standard C++ async I/O library — available as standalone (`asio`) or as `boost::asio`. It implements the Proactor pattern: you initiate an async operation and provide a completion handler. In C++20 mode, async operations integrate with coroutines via `co_await`.

---

## Async TCP Server (Coroutine Style)

```cpp
#include <asio.hpp>
#include <asio/co_spawn.hpp>
#include <asio/detached.hpp>
#include <iostream>
#include <string>

using asio::ip::tcp;
using asio::awaitable;
using asio::co_spawn;
using asio::detached;
using asio::use_awaitable;

// Handle one client connection as a coroutine:
awaitable<void> handle_client(tcp::socket socket) {
    try {
        std::array<char, 1024> buf;
        for (;;) {
            // co_await suspends here until data arrives:
            std::size_t n = co_await socket.async_read_some(
                asio::buffer(buf), use_awaitable);

            // Echo back:
            co_await async_write(socket,
                asio::buffer(buf.data(), n), use_awaitable);
        }
    } catch (const std::exception& e) {
        // Connection closed or error — silently end coroutine
    }
}

// Accept loop — accepts connections indefinitely:
awaitable<void> accept_loop(tcp::acceptor& acceptor) {
    for (;;) {
        tcp::socket socket = co_await acceptor.async_accept(use_awaitable);
        // Spawn a new coroutine for each client — independent lifetimes:
        co_spawn(acceptor.get_executor(),
                 handle_client(std::move(socket)),
                 detached);
    }
}

int main() {
    asio::io_context io;

    tcp::acceptor acceptor{io, {tcp::v4(), 8080}};
    acceptor.set_option(tcp::acceptor::reuse_address{true});

    co_spawn(io, accept_loop(acceptor), detached);

    // Run the event loop (blocks until io.stop() called):
    io.run();
}
```

---

## Async TCP Client

```cpp
#include <asio.hpp>
#include <asio/co_spawn.hpp>
#include <iostream>
#include <string>

awaitable<std::string> fetch(std::string host, std::string port,
                              std::string request) {
    auto executor = co_await asio::this_coro::executor;
    tcp::resolver resolver{executor};
    tcp::socket   socket{executor};

    // Resolve hostname:
    auto endpoints = co_await resolver.async_resolve(
        host, port, asio::use_awaitable);

    // Connect:
    co_await asio::async_connect(socket, endpoints, asio::use_awaitable);

    // Send request:
    co_await asio::async_write(socket,
        asio::buffer(request), asio::use_awaitable);

    // Read response:
    std::string response;
    asio::streambuf buf;
    co_await asio::async_read_until(socket, buf, "\r\n\r\n",
                                    asio::use_awaitable);
    std::istream is{&buf};
    std::getline(is, response);

    co_return response;
}

int main() {
    asio::io_context io;
    co_spawn(io,
        [&]() -> awaitable<void> {
            auto response = co_await fetch("example.com", "80",
                "GET / HTTP/1.0\r\nHost: example.com\r\n\r\n");
            std::cout << response << "\n";
        }(),
        asio::detached
    );
    io.run();
}
```

---

## Thread Pool + Strand

```cpp
#include <asio.hpp>
#include <thread>
#include <vector>

// Multi-threaded event loop:
asio::io_context io;
asio::executor_work_guard guard{io.get_executor()};

std::vector<std::jthread> threads;
for (unsigned i = 0; i < std::thread::hardware_concurrency(); ++i) {
    threads.emplace_back([&io]{ io.run(); });
}

// Strand: serialise handlers from multiple threads (no mutex needed):
asio::strand<asio::io_context::executor_type> strand{io.get_executor()};

// Handlers posted on the same strand are serialised:
asio::post(strand, [&]{ update_shared_state(); });
asio::post(strand, [&]{ read_shared_state(); });
// These two handlers will never run concurrently — safe without mutex
```

---

## Timers

```cpp
#include <asio.hpp>
#include <chrono>

awaitable<void> timeout_example() {
    auto executor = co_await asio::this_coro::executor;
    asio::steady_timer timer{executor};

    // Simple delay:
    timer.expires_after(std::chrono::seconds{5});
    co_await timer.async_wait(asio::use_awaitable);
    std::cout << "5 seconds elapsed\n";
}

// Operation with timeout using cancellation:
awaitable<void> read_with_timeout(tcp::socket& socket) {
    auto executor = co_await asio::this_coro::executor;
    asio::steady_timer timer{executor};
    timer.expires_after(std::chrono::seconds{10});

    std::array<char, 1024> buf;
    auto [timer_ec, read_ec, n] = co_await (
        timer.async_wait(asio::as_tuple(asio::use_awaitable)) &&
        socket.async_read_some(asio::buffer(buf),
                               asio::as_tuple(asio::use_awaitable))
    );
    // Handle whichever completed first
}
```

---

## Summary
- Asio: proactor pattern — initiate async op, get completion callback/coroutine resume
- `co_await op(use_awaitable)`: suspend coroutine until async op completes
- `co_spawn(..., detached)`: launch independent coroutine per connection
- Strand: serialise handlers from a thread pool without explicit mutex
- `io.run()`: drives the event loop (blocks calling thread)

---
