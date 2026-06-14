# Chapter 46 — Protocol Buffers

## Learning Objectives
- Define schemas with proto3
- Serialise and deserialise C++ objects
- Use well-known types and field options
- Apply proto evolution rules for backward compatibility

---

## Background

Protocol Buffers (protobuf) is Google's language-neutral, binary serialisation format. It is compact, fast, and schema-driven. Used in gRPC, Kubernetes, Google internal systems, and hundreds of open-source projects.

---

## Proto3 Schema

```protobuf
// order.proto
syntax = "proto3";
package commerce;
import "google/protobuf/timestamp.proto";

enum OrderStatus {
  ORDER_STATUS_UNSPECIFIED = 0;
  ORDER_STATUS_PENDING     = 1;
  ORDER_STATUS_CONFIRMED   = 2;
  ORDER_STATUS_SHIPPED     = 3;
  ORDER_STATUS_DELIVERED   = 4;
}

message Address {
  string street  = 1;
  string city    = 2;
  string country = 3;
  string postcode = 4;
}

message OrderItem {
  string  product_id = 1;
  int32   quantity   = 2;
  double  unit_price = 3;
}

message Order {
  string                      order_id    = 1;
  repeated OrderItem          items       = 2;
  Address                     shipping    = 3;
  OrderStatus                 status      = 4;
  google.protobuf.Timestamp   created_at  = 5;
  map<string, string>         metadata    = 6;
  oneof payment {
    string credit_card_token = 7;
    string bank_transfer_ref = 8;
  }
}
```

---

## C++ Usage

```cpp
#include "order.pb.h"
#include <google/protobuf/util/time_util.h>
#include <string>
#include <fstream>

// Create a message:
commerce::Order create_order() {
    commerce::Order order;
    order.set_order_id("ORD-001");
    order.set_status(commerce::ORDER_STATUS_PENDING);

    // Add items:
    auto* item = order.add_items();
    item->set_product_id("PROD-42");
    item->set_quantity(2);
    item->set_unit_price(19.99);

    // Set nested message:
    order.mutable_shipping()->set_street("123 Main St");
    order.mutable_shipping()->set_city("London");
    order.mutable_shipping()->set_country("UK");

    // Set timestamp:
    *order.mutable_created_at() =
        google::protobuf::util::TimeUtil::GetCurrentTime();

    // Oneof:
    order.set_credit_card_token("tok_abc123");

    // Map field:
    (*order.mutable_metadata())["source"] = "web";

    return order;
}

// Serialise to bytes:
std::string serialise(const commerce::Order& order) {
    std::string buf;
    if (!order.SerializeToString(&buf)) {
        throw std::runtime_error{"Serialisation failed"};
    }
    return buf;
}

// Deserialise from bytes:
commerce::Order deserialise(const std::string& buf) {
    commerce::Order order;
    if (!order.ParseFromString(buf)) {
        throw std::runtime_error{"Deserialisation failed"};
    }
    return order;
}

// File I/O:
void write_to_file(const commerce::Order& order, const std::string& path) {
    std::ofstream f{path, std::ios::binary};
    order.SerializeToOstream(&f);
}

commerce::Order read_from_file(const std::string& path) {
    std::ifstream f{path, std::ios::binary};
    commerce::Order order;
    order.ParseFromIstream(&f);
    return order;
}

// JSON serialisation (useful for debugging):
#include <google/protobuf/util/json_util.h>
std::string to_json(const commerce::Order& order) {
    std::string json;
    google::protobuf::util::JsonPrintOptions opts;
    opts.add_whitespace = true;
    google::protobuf::util::MessageToJsonString(order, &json, opts);
    return json;
}
```

---

## Evolution Rules (Backward Compatibility)

```
SAFE changes (backward/forward compatible):
  - Add new fields (existing code ignores unknown fields)
  - Change field names (only numbers matter in binary format)
  - Remove optional fields (treat as default value on read)

UNSAFE changes (break compatibility):
  - Change field number
  - Change field type (int32 → int64 may work but is risky)
  - Reuse a deleted field number (use 'reserved' to prevent)
  - Change repeated ↔ singular

Best practice:
  message MyMessage {
    reserved 3, 5;           // numbers of deleted fields
    reserved "old_name";     // names of deleted fields
    // Cannot accidentally reuse these
  }
```

---

## Summary
- Proto3: all fields optional, default zero/empty, no required fields
- Serialise: `SerializeToString`, `SerializeToOstream`
- Parse: `ParseFromString`, `ParseFromIstream`
- JSON interop: `MessageToJsonString` / `JsonStringToMessage` for debugging
- Evolution: safe = add fields; unsafe = change numbers/types
- Use `reserved` to prevent accidental reuse of deleted field numbers

---
