# Chapter 47 — JSON

## Learning Objectives
- Parse and generate JSON with nlohmann/json
- Define custom serialisers for user types
- Handle errors gracefully
- Use JSON Schema validation

---

## nlohmann/json — The Standard C++ JSON Library

```cpp
#include <nlohmann/json.hpp>
#include <string>
#include <vector>
#include <optional>
#include <iostream>
#include <fstream>

using json = nlohmann::json;

// Parsing:
json parse_string() {
    json j = json::parse(R"({"name":"Alice","age":30,"scores":[95,87,92]})");
    return j;
}

json parse_file(const std::string& path) {
    std::ifstream f{path};
    return json::parse(f);  // throws json::parse_error on error
}

// Accessing values:
void access_values(const json& j) {
    std::string name = j["name"];             // direct access
    std::string name2 = j.at("name");         // throws if missing
    int age = j.value("age", 0);              // with default
    bool has_email = j.contains("email");     // check existence

    // Iterate array:
    for (const auto& score : j["scores"]) {
        std::cout << score.get<int>() << "\n";
    }

    // Iterate object:
    for (const auto& [key, val] : j.items()) {
        std::cout << key << ": " << val << "\n";
    }
}

// Creating JSON:
json build_response(int status, std::string message) {
    return json{
        {"status",  status},
        {"message", message},
        {"data",    json::array()},
        {"meta",    {{"version", "1.0"}, {"timestamp", get_timestamp()}}}
    };
}

// Serialise to string:
std::string to_string(const json& j) {
    return j.dump();            // compact
    // j.dump(2);               // pretty-printed, 2-space indent
}
```

---

## Custom Type Serialisation

```cpp
#include <nlohmann/json.hpp>

struct Point { double x, y, z; };

// Method 1: free functions (non-intrusive)
void to_json(json& j, const Point& p) {
    j = json{{"x", p.x}, {"y", p.y}, {"z", p.z}};
}

void from_json(const json& j, Point& p) {
    j.at("x").get_to(p.x);
    j.at("y").get_to(p.y);
    j.at("z").get_to(p.z);
}

// Usage:
Point pt{1.0, 2.0, 3.0};
json j = pt;                   // calls to_json
Point pt2 = j.get<Point>();    // calls from_json

// Method 2: NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE macro (for simple structs)
struct Config {
    std::string host;
    int port;
    bool tls;
};
NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE(Config, host, port, tls)

Config cfg{"localhost", 8080, false};
json j2 = cfg;
Config cfg2 = j2.get<Config>();
```

---

## Error Handling

```cpp
#include <nlohmann/json.hpp>

void safe_parse(const std::string& input) {
    try {
        json j = json::parse(input);
        // ...
    } catch (const json::parse_error& e) {
        // e.id: error code
        // e.byte: byte position of error
        std::cerr << "Parse error at byte " << e.byte
                  << ": " << e.what() << "\n";
    } catch (const json::type_error& e) {
        std::cerr << "Type error: " << e.what() << "\n";
    } catch (const json::out_of_range& e) {
        std::cerr << "Key not found: " << e.what() << "\n";
    }
}

// Non-throwing parse:
auto result = json::parse(input, nullptr, false);  // no_throw=false means don't throw
if (result.is_discarded()) {
    std::cerr << "Parse failed\n";
}
```

---

## Performance Notes

- nlohmann/json: convenient but not the fastest (use simdjson for throughput)
- simdjson: SIMD-accelerated parsing — 3–5× faster than nlohmann for large JSON
- For write-heavy paths: consider binary formats (protobuf, msgpack, flatbuffers)
- Avoid repeated `j["key"]` on the same path — use `at()` + reference once

---

## Summary
- nlohmann/json: header-only, feature-rich, excellent ergonomics
- `json::parse`: string → json (throws on error)
- `j.value("key", default)`: safe access with fallback
- `to_json`/`from_json` free functions: non-intrusive custom serialisation
- `NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE`: macro for simple POD-like types
- For high-throughput parsing: simdjson

---
