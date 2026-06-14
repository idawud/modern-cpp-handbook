# Chapter 45 — gRPC

## Learning Objectives
- Define services with Protocol Buffers
- Implement gRPC servers and clients in C++
- Use streaming RPCs
- Handle errors with gRPC status codes

---

## Background

gRPC is Google's RPC framework built on HTTP/2. Services are defined in `.proto` files; the code generator produces type-safe C++ stubs. gRPC supports four call types: unary, server-streaming, client-streaming, bidirectional-streaming.

---

## Service Definition

```protobuf
// user_service.proto
syntax = "proto3";
package user;

service UserService {
  rpc GetUser(GetUserRequest) returns (User);
  rpc ListUsers(ListUsersRequest) returns (stream User);
  rpc CreateUser(stream CreateUserRequest) returns (CreateUserResponse);
  rpc Chat(stream ChatMessage) returns (stream ChatMessage);
}

message User {
  int64  id    = 1;
  string name  = 2;
  string email = 3;
}

message GetUserRequest  { int64 id   = 1; }
message ListUsersRequest { string filter = 1; }
message CreateUserRequest { string name = 1; string email = 2; }
message CreateUserResponse { int64 created_count = 1; }
message ChatMessage { string text = 1; }
```

---

## Server Implementation

```cpp
#include <grpcpp/grpcpp.h>
#include "user_service.grpc.pb.h"

class UserServiceImpl : public user::UserService::Service {
public:
    grpc::Status GetUser(grpc::ServerContext* ctx,
                         const user::GetUserRequest* req,
                         user::User* resp) override {
        if (req->id() <= 0) {
            return grpc::Status{grpc::StatusCode::INVALID_ARGUMENT,
                                "id must be positive"};
        }

        // Look up user:
        auto it = users_.find(req->id());
        if (it == users_.end()) {
            return grpc::Status{grpc::StatusCode::NOT_FOUND,
                                "user not found"};
        }

        resp->set_id(it->second.id);
        resp->set_name(it->second.name);
        resp->set_email(it->second.email);
        return grpc::Status::OK;
    }

    grpc::Status ListUsers(grpc::ServerContext* ctx,
                           const user::ListUsersRequest* req,
                           grpc::ServerWriter<user::User>* writer) override {
        for (const auto& [id, u] : users_) {
            if (req->filter().empty() ||
                u.name.find(req->filter()) != std::string::npos) {
                user::User msg;
                msg.set_id(id);
                msg.set_name(u.name);
                if (!writer->Write(msg)) break;  // client disconnected
            }
        }
        return grpc::Status::OK;
    }

private:
    struct UserData { int64_t id; std::string name; std::string email; };
    std::map<int64_t, UserData> users_{{1, {1, "Alice", "alice@example.com"}}};
};

int main() {
    UserServiceImpl service;
    grpc::ServerBuilder builder;
    builder.AddListeningPort("0.0.0.0:50051", grpc::InsecureServerCredentials());
    builder.RegisterService(&service);
    auto server = builder.BuildAndStart();
    std::cout << "Server listening on port 50051\n";
    server->Wait();
}
```

---

## Client Implementation

```cpp
#include <grpcpp/grpcpp.h>
#include "user_service.grpc.pb.h"
#include <memory>

class UserClient {
public:
    explicit UserClient(std::shared_ptr<grpc::Channel> channel)
        : stub_{user::UserService::NewStub(channel)} {}

    std::optional<user::User> get_user(int64_t id) {
        user::GetUserRequest req;
        req.set_id(id);

        user::User resp;
        grpc::ClientContext ctx;
        ctx.set_deadline(std::chrono::system_clock::now() +
                         std::chrono::seconds{5});

        grpc::Status status = stub_->GetUser(&ctx, req, &resp);
        if (!status.ok()) {
            std::cerr << "RPC failed: " << status.error_message() << "\n";
            return std::nullopt;
        }
        return resp;
    }

    std::vector<user::User> list_users(const std::string& filter = "") {
        user::ListUsersRequest req;
        req.set_filter(filter);

        grpc::ClientContext ctx;
        auto reader = stub_->ListUsers(&ctx, req);

        std::vector<user::User> users;
        user::User u;
        while (reader->Read(&u)) {
            users.push_back(u);
        }

        grpc::Status status = reader->Finish();
        if (!status.ok()) {
            std::cerr << "Stream failed: " << status.error_message() << "\n";
        }
        return users;
    }

private:
    std::unique_ptr<user::UserService::Stub> stub_;
};

int main() {
    UserClient client{grpc::CreateChannel("localhost:50051",
                      grpc::InsecureChannelCredentials())};

    if (auto user = client.get_user(1)) {
        std::cout << "Found: " << user->name() << "\n";
    }

    auto all = client.list_users();
    for (const auto& u : all) {
        std::cout << u.id() << ": " << u.name() << "\n";
    }
}
```

---

## Summary
- Proto files define the contract; protoc generates type-safe C++ stubs
- Four RPC types: unary, server-streaming, client-streaming, bidirectional
- Use deadlines on every client call: `ctx.set_deadline(now + timeout)`
- Check `status.ok()` before using response
- gRPC status codes: NOT_FOUND, INVALID_ARGUMENT, INTERNAL, UNAVAILABLE, etc.
