# Chapter 43 — Configuration

## Learning Objectives
- Load configuration from files, environment, and command line
- Use type-safe configuration with validation
- Apply layered config (defaults → file → env → CLI)
- Use nlohmann/json and TOML++ for config file parsing

---

## Background

Production systems need flexible, validated configuration. Best practice: layered config with clear precedence — defaults are lowest, CLI args are highest. Validate eagerly at startup to fail fast with clear error messages.

---

## nlohmann/json for Configuration

```cpp
#include <nlohmann/json.hpp>
#include <fstream>
#include <stdexcept>
#include <string>

using json = nlohmann::json;

struct ServerConfig {
    std::string host      = "0.0.0.0";
    uint16_t    port      = 8080;
    int         workers   = 4;
    bool        tls       = false;
    std::string cert_path;
    std::string key_path;
    int         timeout_ms = 30000;
};

ServerConfig load_config(const std::string& path) {
    std::ifstream f{path};
    if (!f) throw std::runtime_error{"Cannot open config: " + path};

    json j;
    try {
        f >> j;
    } catch (const json::parse_error& e) {
        throw std::runtime_error{"Config parse error: " + std::string{e.what()}};
    }

    ServerConfig cfg;

    // Type-safe access with default fallback:
    cfg.host       = j.value("host",       cfg.host);
    cfg.port       = j.value("port",       cfg.port);
    cfg.workers    = j.value("workers",    cfg.workers);
    cfg.tls        = j.value("tls",        cfg.tls);
    cfg.cert_path  = j.value("cert_path",  cfg.cert_path);
    cfg.key_path   = j.value("key_path",   cfg.key_path);
    cfg.timeout_ms = j.value("timeout_ms", cfg.timeout_ms);

    // Validation:
    if (cfg.port == 0) throw std::runtime_error{"port cannot be 0"};
    if (cfg.workers < 1) throw std::runtime_error{"workers must be >= 1"};
    if (cfg.tls && cfg.cert_path.empty()) {
        throw std::runtime_error{"tls enabled but cert_path not set"};
    }

    return cfg;
}
```

---

## TOML++ for TOML Configuration

```cpp
// config.toml:
// [server]
// host = "0.0.0.0"
// port = 8080
// workers = 4
//
// [tls]
// enabled = false
// cert = "/etc/ssl/certs/server.crt"

#include <toml++/toml.hpp>
#include <stdexcept>

ServerConfig load_toml_config(const std::string& path) {
    toml::table tbl;
    try {
        tbl = toml::parse_file(path);
    } catch (const toml::parse_error& e) {
        throw std::runtime_error{
            std::string{"TOML parse error: "} + e.what()};
    }

    ServerConfig cfg;
    auto& server = tbl["server"];
    cfg.host    = server["host"].value_or(cfg.host);
    cfg.port    = server["port"].value_or(cfg.port);
    cfg.workers = server["workers"].value_or(cfg.workers);

    auto& tls = tbl["tls"];
    cfg.tls       = tls["enabled"].value_or(false);
    cfg.cert_path = tls["cert"].value_or(std::string{});

    return cfg;
}
```

---

## Layered Configuration

```cpp
#include <optional>
#include <string>
#include <cstdlib>
#include <span>

class ConfigBuilder {
public:
    // Layer 1: defaults (set in struct definition)
    ConfigBuilder() = default;

    // Layer 2: load from file
    ConfigBuilder& from_file(const std::string& path) {
        if (std::filesystem::exists(path)) {
            file_config_ = load_config(path);
        }
        return *this;
    }

    // Layer 3: override from environment variables
    ConfigBuilder& from_env() {
        if (auto* h = std::getenv("SERVER_HOST")) env_host_ = h;
        if (auto* p = std::getenv("SERVER_PORT")) {
            env_port_ = static_cast<uint16_t>(std::stoi(p));
        }
        if (auto* w = std::getenv("SERVER_WORKERS")) {
            env_workers_ = std::stoi(w);
        }
        return *this;
    }

    // Layer 4: override from CLI args (highest priority)
    ConfigBuilder& from_args(std::span<const char* const> args) {
        for (std::size_t i = 0; i + 1 < args.size(); ++i) {
            if (args[i] == std::string_view{"--port"}) {
                cli_port_ = static_cast<uint16_t>(std::stoi(args[i+1]));
            }
        }
        return *this;
    }

    ServerConfig build() const {
        ServerConfig cfg;
        if (file_config_) cfg = *file_config_;
        if (env_host_)    cfg.host    = *env_host_;
        if (env_port_)    cfg.port    = *env_port_;
        if (env_workers_) cfg.workers = *env_workers_;
        if (cli_port_)    cfg.port    = *cli_port_;
        return cfg;
    }

private:
    std::optional<ServerConfig> file_config_;
    std::optional<std::string>  env_host_;
    std::optional<uint16_t>     env_port_;
    std::optional<int>          env_workers_;
    std::optional<uint16_t>     cli_port_;
};

// Usage:
int main(int argc, const char* argv[]) {
    auto cfg = ConfigBuilder{}
        .from_file("/etc/myapp/config.json")
        .from_env()
        .from_args({argv, static_cast<std::size_t>(argc)})
        .build();

    // cfg.port: CLI wins > ENV > file > defaults
}
```

---

## Hot Reloading Configuration

```cpp
#include <atomic>
#include <shared_mutex>
#include <filesystem>
#include <thread>

class HotConfig {
public:
    explicit HotConfig(std::string path)
        : path_{std::move(path)}
        , config_{load_config(path_)}
    {
        watcher_ = std::jthread{[this](std::stop_token st) {
            auto last_write = std::filesystem::last_write_time(path_);
            while (!st.stop_requested()) {
                std::this_thread::sleep_for(std::chrono::seconds{5});
                auto new_write = std::filesystem::last_write_time(path_);
                if (new_write != last_write) {
                    last_write = new_write;
                    try {
                        auto new_cfg = load_config(path_);
                        std::unique_lock lock{mutex_};
                        config_ = new_cfg;
                        spdlog::info("Config reloaded");
                    } catch (const std::exception& e) {
                        spdlog::error("Config reload failed: {}", e.what());
                    }
                }
            }
        }};
    }

    ServerConfig get() const {
        std::shared_lock lock{mutex_};
        return config_;
    }

private:
    std::string            path_;
    ServerConfig           config_;
    mutable std::shared_mutex mutex_;
    std::jthread           watcher_;
};
```

---

## Interview Questions

**Q: What is layered configuration and why is it useful?**
A: Config values come from multiple sources with defined precedence: defaults < config file < environment variables < command-line args. Higher layers override lower ones. This enables sensible defaults for development, environment-specific overrides in deployment, and per-run CLI overrides for testing — without changing code.

**Q: How do you validate configuration at startup?**
A: Check invariants immediately after parsing — before starting any servers, threads, or connections. Throw or log-and-exit with a clear message. Example: port > 0, TLS requires cert/key, worker count >= 1. "Fail fast" on bad config prevents subtle runtime failures.

---

## Summary
- nlohmann/json: `j.value("key", default)` for type-safe access with fallback
- TOML++: human-friendly config format; better for complex nested config
- Layered config: defaults → file → env → CLI (highest wins)
- Validate eagerly at startup: fail fast with clear messages
- Hot reloading: `jthread` + `shared_mutex` + filesystem mtime polling
