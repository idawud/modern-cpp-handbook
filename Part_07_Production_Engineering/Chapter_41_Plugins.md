# Chapter 41 — Plugin Systems

## Learning Objectives
- Implement a dynamic plugin loading system using dlopen/dlsym
- Design a stable plugin API with `extern "C"`
- Handle plugin versioning and lifecycle
- Use virtual interfaces for type-safe plugin dispatch

---

## Background

Plugin systems allow loading new functionality at runtime without recompiling. They are used in game engines (Unreal, Unity), IDEs (VSCode, CLion), servers (Nginx modules, Apache modules), and media pipelines (GStreamer, FFmpeg). The fundamental mechanism: `dlopen` (POSIX) / `LoadLibrary` (Windows) loads a `.so`/`.dll`, and `dlsym`/`GetProcAddress` retrieves function pointers.

---

## The Plugin Contract

```cpp
// plugin_api.h — the STABLE interface shared between host and plugins
// This is the ABI contract. Never break it without version bumping.

#pragma once
#include <cstdint>

#define PLUGIN_API_VERSION 2

// Opaque handle — host manages allocation
struct PluginContext;

// C linkage — no name mangling, stable ABI
extern "C" {
    // Required entry points every plugin must export:
    struct PluginInfo {
        uint32_t    api_version;    // must match PLUGIN_API_VERSION
        const char* name;
        const char* version;
        const char* description;
    };

    // Called once on load:
    typedef PluginInfo* (*fn_get_info)();
    typedef bool        (*fn_init)(PluginContext* ctx);
    typedef void        (*fn_shutdown)(PluginContext* ctx);
    typedef int         (*fn_process)(PluginContext* ctx, const void* in,
                                      void* out, uint32_t len);
}
```

---

## Plugin Implementation

```cpp
// my_plugin.cpp — compiled to libmyplugin.so
#include "plugin_api.h"
#include <cstring>
#include <algorithm>

namespace {
    PluginInfo INFO = {
        .api_version = PLUGIN_API_VERSION,
        .name        = "uppercase",
        .version     = "1.0.0",
        .description = "Converts text to uppercase"
    };
}

extern "C" {
    PluginInfo* get_info() { return &INFO; }

    bool init(PluginContext* /*ctx*/) {
        // initialise plugin state, allocate resources
        return true;
    }

    void shutdown(PluginContext* /*ctx*/) {
        // cleanup
    }

    int process(PluginContext* /*ctx*/, const void* in, void* out, uint32_t len) {
        const char* src = static_cast<const char*>(in);
        char*       dst = static_cast<char*>(out);
        std::transform(src, src + len, dst, ::toupper);
        return static_cast<int>(len);
    }
}
```

```cmake
add_library(myplugin SHARED my_plugin.cpp)
target_compile_options(myplugin PRIVATE -fvisibility=hidden)
# Only extern "C" symbols exported; everything else hidden
```

---

## Plugin Host / Loader

```cpp
// plugin_loader.h
#pragma once
#include "plugin_api.h"
#include <string>
#include <filesystem>
#include <stdexcept>
#include <memory>

class Plugin {
public:
    explicit Plugin(const std::filesystem::path& path);
    ~Plugin() noexcept;

    Plugin(const Plugin&) = delete;
    Plugin& operator=(const Plugin&) = delete;
    Plugin(Plugin&&) noexcept;
    Plugin& operator=(Plugin&&) noexcept;

    [[nodiscard]] const PluginInfo& info() const noexcept { return *info_fn_(); }
    [[nodiscard]] bool init()  { return init_fn_(ctx_.get()); }
    void shutdown()            { shutdown_fn_(ctx_.get()); }

    [[nodiscard]] int process(const void* in, void* out, uint32_t len) {
        return process_fn_(ctx_.get(), in, out, len);
    }

private:
    void* handle_ = nullptr;     // dlopen handle
    std::unique_ptr<PluginContext> ctx_;

    fn_get_info  info_fn_     = nullptr;
    fn_init      init_fn_     = nullptr;
    fn_shutdown  shutdown_fn_ = nullptr;
    fn_process   process_fn_  = nullptr;

    template<typename FnPtr>
    FnPtr load_symbol(const char* name);
};

// plugin_loader.cpp
#include "plugin_loader.h"
#include <dlfcn.h>
#include <stdexcept>
#include <utility>

Plugin::Plugin(const std::filesystem::path& path) {
    handle_ = dlopen(path.c_str(), RTLD_NOW | RTLD_LOCAL);
    if (!handle_) {
        throw std::runtime_error{
            "dlopen failed: " + std::string{dlerror()}};
    }

    info_fn_     = load_symbol<fn_get_info>("get_info");
    init_fn_     = load_symbol<fn_init>("init");
    shutdown_fn_ = load_symbol<fn_shutdown>("shutdown");
    process_fn_  = load_symbol<fn_process>("process");

    // Verify API version:
    auto* info = info_fn_();
    if (info->api_version != PLUGIN_API_VERSION) {
        dlclose(handle_);
        throw std::runtime_error{
            "Plugin API version mismatch: expected " +
            std::to_string(PLUGIN_API_VERSION) + ", got " +
            std::to_string(info->api_version)};
    }

    ctx_ = std::make_unique<PluginContext>();
}

Plugin::~Plugin() noexcept {
    if (handle_) {
        if (shutdown_fn_ && ctx_) shutdown_fn_(ctx_.get());
        dlclose(handle_);
    }
}

template<typename FnPtr>
FnPtr Plugin::load_symbol(const char* name) {
    dlerror();  // clear any existing error
    void* sym = dlsym(handle_, name);
    const char* err = dlerror();
    if (err) {
        dlclose(handle_);
        throw std::runtime_error{
            "dlsym('" + std::string{name} + "') failed: " + err};
    }
    FnPtr fp;
    std::memcpy(&fp, &sym, sizeof(fp));  // avoid strict-aliasing UB
    return fp;
}
```

---

## Plugin Manager (Discovery + Lifecycle)

```cpp
#include <filesystem>
#include <vector>
#include <string>
#include <iostream>

class PluginManager {
public:
    void discover(const std::filesystem::path& dir) {
        for (const auto& entry : std::filesystem::directory_iterator{dir}) {
            if (entry.path().extension() == ".so" ||
                entry.path().extension() == ".dll") {
                try {
                    auto& plugin = plugins_.emplace_back(entry.path());
                    plugin.init();
                    std::cout << "Loaded plugin: " << plugin.info().name << " "
                              << plugin.info().version << "\n";
                } catch (const std::exception& e) {
                    std::cerr << "Failed to load " << entry.path() << ": "
                              << e.what() << "\n";
                    plugins_.pop_back();
                }
            }
        }
    }

    int process_all(const void* in, void* out, uint32_t len) {
        int processed = 0;
        for (auto& plugin : plugins_) {
            processed = plugin.process(in, out, len);
        }
        return processed;
    }

    std::size_t count() const noexcept { return plugins_.size(); }

private:
    std::vector<Plugin> plugins_;
};

// Usage:
int main() {
    PluginManager mgr;
    mgr.discover("./plugins");

    std::string input = "hello world";
    std::string output(input.size(), '\0');
    mgr.process_all(input.data(), output.data(),
                    static_cast<uint32_t>(input.size()));
    std::cout << output << "\n";  // HELLO WORLD
}
```

---

## Virtual Interface Pattern (Alternative)

For type-safe, C++-native plugin dispatch without function pointers:

```cpp
// Abstract base class — the plugin interface
class ITransformer {
public:
    virtual ~ITransformer() = default;
    [[nodiscard]] virtual std::string name() const = 0;
    virtual std::string transform(std::string_view input) const = 0;
};

// Export factory via C linkage:
extern "C" ITransformer* create_transformer();
extern "C" void          destroy_transformer(ITransformer*);

// Plugin implementation:
class UppercaseTransformer : public ITransformer {
public:
    std::string name() const override { return "uppercase"; }
    std::string transform(std::string_view input) const override {
        std::string result{input};
        std::ranges::transform(result, result.begin(), ::toupper);
        return result;
    }
};

extern "C" ITransformer* create_transformer() {
    return new UppercaseTransformer{};
}
extern "C" void destroy_transformer(ITransformer* p) {
    delete p;
}
```

**Note**: Virtual interface plugins require that the host and plugin use compatible ABIs (same compiler, same stdlib). For cross-compiler plugins, stick to pure C interfaces.

---

## Common Mistakes

### Mistake 1: Not using RTLD_LOCAL

```cpp
// RTLD_GLOBAL makes plugin symbols visible globally — causes ODR violations
// between plugins that both define common::log()
dlopen(path, RTLD_NOW | RTLD_GLOBAL);  // BAD

dlopen(path, RTLD_NOW | RTLD_LOCAL);   // GOOD: isolated symbol namespace
```

### Mistake 2: Forgetting to dlclose on error

```cpp
void* handle = dlopen(path, RTLD_NOW);
// ... load symbols ...
fn_init fn = load_symbol<fn_init>("init");  // throws on error
// If throw: handle is leaked! Always RAII-wrap dlopen handle
```

### Mistake 3: C++ ABI across compiler boundaries

```cpp
// Plugin compiled with GCC, host with Clang — different vtable ABIs
// SOLUTION: use pure C interface (extern "C") for the boundary
// Use C++ internally, but only expose C at the .so boundary
```

---

## Performance Notes

- `dlopen`: O(ms) — called once at startup, not in hot path
- `dlsym`: O(µs) — cache function pointers, don't call repeatedly
- Function pointer call: one indirect branch — slightly slower than direct call
- `RTLD_NOW` vs `RTLD_LAZY`: RTLD_NOW resolves all symbols at load time (fail fast)

---

## Interview Questions

**Q: What is the difference between `RTLD_NOW` and `RTLD_LAZY`?**
A: `RTLD_NOW` resolves all symbols in the shared library immediately at `dlopen` time — failures are detected at load. `RTLD_LAZY` defers symbol resolution until the symbol is first called. Prefer `RTLD_NOW` to fail fast on missing symbols.

**Q: Why use `extern "C"` for plugin entry points?**
A: C++ name mangling is compiler-specific. `extern "C"` disables mangling, producing a stable, predictable symbol name. A plugin compiled with GCC can then be loaded by a host compiled with Clang.

**Q: What is `RTLD_LOCAL` and why is it important?**
A: `RTLD_LOCAL` (default) keeps the plugin's symbols private to it — not visible to other plugins or the host. This prevents ODR violations when multiple plugins define the same internal symbol names.

---

## Summary
- Plugin API in `extern "C"`: stable, compiler-independent entry points
- `dlopen` + `dlsym` (POSIX) / `LoadLibrary` + `GetProcAddress` (Windows)
- API versioning: compare `api_version` on load, reject mismatches
- `RTLD_LOCAL`: isolate symbols between plugins
- RAII-wrap `dlopen` handle — close on destruction
- Virtual interface pattern: type-safe dispatch, but requires ABI-compatible compiler
