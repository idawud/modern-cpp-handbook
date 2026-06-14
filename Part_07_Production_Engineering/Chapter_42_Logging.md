# Chapter 42 — Logging

## Learning Objectives
- Design a production logging system
- Use spdlog for structured, high-performance logging
- Implement log levels, sinks, and async logging
- Avoid common logging performance pitfalls

---

## Background

Logging is essential for production observability. The main engineering challenges: performance (don't slow down the hot path), structure (machine-parseable JSON, not plain text), and reliability (don't lose logs on crash).

---

## spdlog — Production C++ Logging

spdlog is the de facto standard for C++ logging: async, structured, sink-based.

```cpp
#include <spdlog/spdlog.h>
#include <spdlog/sinks/stdout_color_sinks.h>
#include <spdlog/sinks/rotating_file_sink.h>
#include <spdlog/async.h>
#include <spdlog/fmt/ostr.h>

// Basic usage:
spdlog::info("Server started on port {}", 8080);
spdlog::warn("Connection timeout: {} ms", 5000);
spdlog::error("Failed to connect: {}", error_message);
spdlog::debug("Packet received: {} bytes", packet_size);

// Log levels:
// trace < debug < info < warn < error < critical < off
spdlog::set_level(spdlog::level::debug);  // show debug+ in development
```

### Structured Logging Setup

```cpp
#include <spdlog/spdlog.h>
#include <spdlog/sinks/stdout_color_sinks.h>
#include <spdlog/sinks/rotating_file_sink.h>
#include <spdlog/sinks/basic_file_sink.h>
#include <spdlog/async.h>
#include <memory>
#include <vector>

void setup_logging(const std::string& log_dir, spdlog::level::level_enum level) {
    // Multiple sinks: console + rotating file
    auto console_sink = std::make_shared<spdlog::sinks::stdout_color_sink_mt>();
    console_sink->set_level(spdlog::level::info);
    console_sink->set_pattern("[%Y-%m-%d %H:%M:%S.%e] [%^%l%$] [%t] %v");

    auto file_sink = std::make_shared<spdlog::sinks::rotating_file_sink_mt>(
        log_dir + "/app.log",
        10 * 1024 * 1024,  // 10 MB max
        5                  // keep 5 rotated files
    );
    file_sink->set_level(spdlog::level::debug);
    file_sink->set_pattern(
        R"({"time":"%Y-%m-%dT%H:%M:%S.%e","level":"%l","thread":%t,"msg":"%v"})"
    );

    // Async logger: background thread writes to sinks
    spdlog::init_thread_pool(8192, 1);  // queue size, worker threads
    auto logger = std::make_shared<spdlog::async_logger>(
        "main",
        spdlog::sinks_init_list{console_sink, file_sink},
        spdlog::thread_pool(),
        spdlog::async_overflow_policy::block
    );
    logger->set_level(level);
    spdlog::set_default_logger(logger);
    spdlog::flush_every(std::chrono::seconds{3});
}
```

### Per-Module Loggers

```cpp
// Create named loggers for different modules:
auto db_logger = spdlog::stdout_color_mt("database");
auto net_logger = spdlog::stdout_color_mt("network");
auto auth_logger = spdlog::stdout_color_mt("auth");

// Use in each module:
db_logger->info("Connected to {}", host);
net_logger->debug("Received {} bytes from {}", n, peer_addr);
auth_logger->warn("Failed login attempt for user {}", username);

// Retrieve by name anywhere:
auto logger = spdlog::get("database");
if (logger) logger->error("Query failed: {}", query);
```

---

## Avoiding Logging Overhead

```cpp
// BAD: string formatting happens even when log level is disabled
std::string expensive = compute_expensive_context();
logger->debug("Context: {}", expensive);  // expensive() always called

// GOOD: use log check or lazy evaluation
if (logger->should_log(spdlog::level::debug)) {
    logger->debug("Context: {}", compute_expensive_context());
}

// BEST: use fmt lazy evaluation (spdlog does this automatically for its macros)
SPDLOG_LOGGER_DEBUG(logger, "Context: {}", compute_expensive_context());
// The format string is only evaluated if debug level is active
```

---

## Crash-Safe Logging

```cpp
// Flush on signal/crash:
#include <csignal>
void signal_handler(int sig) {
    spdlog::default_logger()->flush();
    spdlog::shutdown();
    std::signal(sig, SIG_DFL);
    std::raise(sig);  // re-raise to get core dump
}

int main() {
    std::signal(SIGSEGV, signal_handler);
    std::signal(SIGABRT, signal_handler);
    std::signal(SIGTERM, signal_handler);
    // ...
}
```

---

## Summary
- spdlog: async, multi-sink, structured logging
- Multiple sinks: console (human-readable) + file (JSON for log aggregators)
- Async logger: background thread drains queue — zero blocking in hot path
- Per-module loggers: filter noise, focus debugging
- Guard expensive operations with `should_log()` check
- Flush on SIGSEGV/SIGTERM to avoid losing last log lines before crash

---
