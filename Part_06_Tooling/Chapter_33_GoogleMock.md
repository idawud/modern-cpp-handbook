# Chapter 33 — GoogleMock

## Learning Objectives
- Create mock classes with MOCK_METHOD
- Set expectations with EXPECT_CALL
- Use matchers, actions, and cardinalities
- Apply the dependency injection pattern to make code testable

---

## Background

GoogleMock (gmock) provides mock objects — fake implementations of interfaces that record how they are called. You set expectations before calling production code, then gmock verifies them. This isolates units under test from their dependencies.

---

## Creating Mock Classes

```cpp
#include <gmock/gmock.h>
#include <string>
#include <vector>

// Interface to mock:
class IDatabase {
public:
    virtual ~IDatabase() = default;
    virtual bool connect(const std::string& host, int port) = 0;
    virtual std::vector<std::string> query(const std::string& sql) = 0;
    virtual void execute(const std::string& sql) = 0;
    virtual int  count(const std::string& table) const = 0;
    virtual bool is_connected() const noexcept = 0;
};

// Mock class:
class MockDatabase : public IDatabase {
public:
    // MOCK_METHOD(ReturnType, MethodName, (ArgTypes...), (Qualifiers))
    MOCK_METHOD(bool, connect, (const std::string& host, int port), (override));
    MOCK_METHOD(std::vector<std::string>, query, (const std::string& sql), (override));
    MOCK_METHOD(void, execute, (const std::string& sql), (override));
    MOCK_METHOD(int,  count, (const std::string& table), (const, override));
    MOCK_METHOD(bool, is_connected, (), (const, noexcept, override));
};

// Class under test — injected with IDatabase:
class UserService {
public:
    explicit UserService(IDatabase& db) : db_{db} {}

    bool create_user(const std::string& name) {
        if (!db_.is_connected()) return false;
        db_.execute("INSERT INTO users (name) VALUES ('" + name + "')");
        return true;
    }

    std::vector<std::string> list_users() {
        return db_.query("SELECT name FROM users");
    }

private:
    IDatabase& db_;
};
```

---

## Setting Expectations: EXPECT_CALL

```cpp
#include <gtest/gtest.h>
#include <gmock/gmock.h>

using ::testing::_;
using ::testing::Return;
using ::testing::ReturnRef;
using ::testing::Invoke;
using ::testing::AtLeast;
using ::testing::Exactly;
using ::testing::Between;
using ::testing::InSequence;
using ::testing::DoAll;
using ::testing::SetArgReferee;
using ::testing::HasSubstr;

class UserServiceTest : public ::testing::Test {
protected:
    MockDatabase db_;
    UserService  service_{db_};
};

TEST_F(UserServiceTest, CreateUserWhenConnected) {
    // Set expectation: is_connected called once, returns true
    EXPECT_CALL(db_, is_connected())
        .Times(1)
        .WillOnce(Return(true));

    // Set expectation: execute called once with a string containing "Alice"
    EXPECT_CALL(db_, execute(HasSubstr("Alice")))
        .Times(1);

    bool ok = service_.create_user("Alice");
    EXPECT_TRUE(ok);
    // At end of test: gmock verifies all expectations were satisfied
}

TEST_F(UserServiceTest, CreateUserWhenDisconnected) {
    EXPECT_CALL(db_, is_connected())
        .WillOnce(Return(false));

    // execute should NOT be called:
    EXPECT_CALL(db_, execute(_)).Times(0);

    bool ok = service_.create_user("Alice");
    EXPECT_FALSE(ok);
}

TEST_F(UserServiceTest, ListUsersReturnsQueryResult) {
    std::vector<std::string> expected{"Alice", "Bob", "Charlie"};

    EXPECT_CALL(db_, query("SELECT name FROM users"))
        .WillOnce(Return(expected));

    auto result = service_.list_users();
    EXPECT_EQ(result, expected);
}
```

---

## Matchers

```cpp
using ::testing::_;           // anything
using ::testing::Eq;          // equals
using ::testing::Ne;          // not equal
using ::testing::Lt;          // less than
using ::testing::Ge;          // greater than or equal
using ::testing::IsNull;      // pointer is null
using ::testing::NotNull;     // pointer is not null
using ::testing::HasSubstr;   // string contains substring
using ::testing::MatchesRegex;
using ::testing::StartsWith;
using ::testing::EndsWith;
using ::testing::ContainerEq; // containers equal
using ::testing::ElementsAre; // container has these elements in order
using ::testing::SizeIs;      // container has this size
using ::testing::Pair;        // pair matches

// Combining matchers:
using ::testing::AllOf;       // all conditions true
using ::testing::AnyOf;       // any condition true
using ::testing::Not;         // negation

EXPECT_CALL(db_, connect(
    AllOf(StartsWith("db."), EndsWith(".internal")),  // host matches pattern
    Ge(1024)                                           // port >= 1024
));

EXPECT_CALL(mock_, process(Not(IsNull()), Gt(0)));

// Field matchers for struct arguments:
using ::testing::Field;
struct Request { std::string url; int timeout; };

EXPECT_CALL(http_, send(
    AllOf(
        Field(&Request::url, HasSubstr("api/v2")),
        Field(&Request::timeout, Gt(0))
    )
));
```

---

## Actions

```cpp
using ::testing::Return;
using ::testing::ReturnRef;
using ::testing::ReturnArg;
using ::testing::ReturnPointee;
using ::testing::Throw;
using ::testing::DoAll;
using ::testing::Invoke;
using ::testing::InvokeWithoutArgs;
using ::testing::SetArgReferee;
using ::testing::SaveArg;

// Return specific value:
EXPECT_CALL(db_, count(_)).WillOnce(Return(42));

// Throw exception:
EXPECT_CALL(db_, connect(_, _)).WillOnce(Throw(std::runtime_error{"timeout"}));

// Multiple calls, different returns:
EXPECT_CALL(db_, is_connected())
    .WillOnce(Return(false))
    .WillOnce(Return(false))
    .WillRepeatedly(Return(true));

// Invoke a lambda:
int call_count = 0;
EXPECT_CALL(db_, execute(_))
    .WillRepeatedly(Invoke([&call_count](const std::string&) {
        ++call_count;
    }));

// DoAll: combine multiple actions
std::string saved_query;
EXPECT_CALL(db_, query(_))
    .WillOnce(DoAll(
        SaveArg<0>(&saved_query),       // save first argument
        Return(std::vector<std::string>{"result"})
    ));

// SetArgReferee: set output parameter via reference
EXPECT_CALL(reader_, read(_, _))
    .WillOnce(DoAll(
        SetArgReferee<1>(42),           // set second arg (ref) to 42
        Return(true)
    ));
```

---

## Cardinalities

```cpp
.Times(0)          // never called
.Times(1)          // exactly once
.Times(2)          // exactly twice
.Times(n)          // exactly n times
.Times(AtLeast(1)) // one or more
.Times(AtMost(3))  // zero, one, two, or three
.Times(Between(2, 5)) // between 2 and 5 inclusive
.Times(AnyNumber()) // any number (including zero)
```

---

## Call Ordering

```cpp
// InSequence: enforce call order
{
    InSequence seq;
    EXPECT_CALL(db_, connect(_, _)).WillOnce(Return(true));
    EXPECT_CALL(db_, execute(_));    // must come AFTER connect
    EXPECT_CALL(db_, is_connected()).WillOnce(Return(true));
}

// After: partial ordering
using ::testing::Sequence;
Sequence s1, s2;

EXPECT_CALL(db_, connect(_, _))
    .InSequence(s1, s2)
    .WillOnce(Return(true));

EXPECT_CALL(db_, query(_))
    .InSequence(s1);   // must come after connect

EXPECT_CALL(db_, execute(_))
    .InSequence(s2);   // must come after connect (independent of query)
```

---

## Nice, Strict, and Naggy Mocks

```cpp
// NiceMock: suppress warnings for unexpected calls
::testing::NiceMock<MockDatabase> nice_db;

// StrictMock: fail on ANY unexpected call
::testing::StrictMock<MockDatabase> strict_db;

// NaggyMock (default): warn (not fail) on unexpected calls
MockDatabase naggy_db;
```

---

## Practical Example: HTTP Client Test

```cpp
class IHttpClient {
public:
    virtual ~IHttpClient() = default;
    virtual std::string get(const std::string& url) = 0;
    virtual std::string post(const std::string& url, const std::string& body) = 0;
};

class MockHttpClient : public IHttpClient {
public:
    MOCK_METHOD(std::string, get, (const std::string& url), (override));
    MOCK_METHOD(std::string, post, (const std::string&, const std::string&), (override));
};

class ApiService {
public:
    explicit ApiService(IHttpClient& http) : http_{http} {}

    std::optional<User> get_user(int id) {
        auto response = http_.get("/api/users/" + std::to_string(id));
        if (response.empty()) return std::nullopt;
        return parse_user(response);
    }

private:
    IHttpClient& http_;
};

TEST(ApiServiceTest, GetUserSuccess) {
    MockHttpClient http;
    ApiService service{http};

    EXPECT_CALL(http, get("/api/users/42"))
        .WillOnce(Return(R"({"id":42,"name":"Alice"})"));

    auto user = service.get_user(42);
    ASSERT_TRUE(user.has_value());
    EXPECT_EQ(user->name, "Alice");
}

TEST(ApiServiceTest, GetUserNotFound) {
    MockHttpClient http;
    ApiService service{http};

    EXPECT_CALL(http, get(_)).WillOnce(Return(""));

    auto user = service.get_user(999);
    EXPECT_FALSE(user.has_value());
}
```

---

## Common Mistakes

### Mistake 1: Setting expectations after calling production code

```cpp
// WRONG: expectations must be set BEFORE calls
service_.create_user("Alice");
EXPECT_CALL(db_, execute(_)).Times(1);  // too late — call already happened

// CORRECT:
EXPECT_CALL(db_, execute(_)).Times(1);
service_.create_user("Alice");
```

### Mistake 2: Missing virtual destructor in interface

```cpp
class IService {
    ~IService() {}  // non-virtual: MockService destructor may not run → UB
};
// Always: virtual ~IService() = default;
```

---

## Interview Questions

**Q: What is the difference between a mock and a stub?**
A: A stub provides canned answers (returns values, throws exceptions) but doesn't verify behaviour. A mock both provides answers AND verifies expected calls were made — `EXPECT_CALL` sets up both. GoogleMock provides both behaviours in one class.

**Q: What is `NiceMock` used for?**
A: By default (NaggyMock), unexpected calls print warnings. `NiceMock` suppresses those warnings — useful for tests that only care about specific interactions and don't want noise from incidental calls. `StrictMock` goes the other direction — any unexpected call fails the test.

**Q: Why do interfaces need virtual destructors?**
A: If you delete a derived class object through a base class pointer (common with mocks), the derived destructor only runs if the destructor is virtual. Without it, mock object cleanup is skipped, potentially leaking resources or missing gmock's verification.

---

## Summary
- `MOCK_METHOD(ReturnType, Name, (Args), (Qualifiers))`: generate a mock method
- `EXPECT_CALL(obj, method(matchers)).Times(n).WillOnce/WillRepeatedly(action)`
- Matchers: `_`, `Eq`, `HasSubstr`, `Gt`, `AllOf`, `Field`, etc.
- Actions: `Return`, `Invoke`, `Throw`, `DoAll`, `SaveArg`, `SetArgReferee`
- Cardinalities: `Times(n)`, `AtLeast(n)`, `Between(lo, hi)`
- `InSequence`: enforce call ordering
- `NiceMock`/`StrictMock`: control unexpected call behaviour
