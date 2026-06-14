# Chapter 32 — GoogleTest

## Learning Objectives
- Write unit and integration tests with GoogleTest
- Use fixtures for shared test state
- Apply parameterised tests
- Measure test coverage

---

## Background

GoogleTest (gtest) is the de facto standard C++ testing framework. It provides assertion macros, test fixtures, parameterised tests, and integrates with CTest and CI systems.

---

## Basic Tests

```cpp
#include <gtest/gtest.h>
#include <stdexcept>
#include <string>

// Standalone test: TEST(SuiteName, TestName)
TEST(MathTest, Addition) {
    EXPECT_EQ(2 + 2, 4);
    EXPECT_NE(2 + 2, 5);
    EXPECT_GT(3.0, 2.0);
    EXPECT_NEAR(3.14159, 3.14, 0.01);  // floating point comparison with tolerance
}

TEST(StringTest, Concatenation) {
    std::string a = "hello";
    std::string b = " world";
    EXPECT_EQ(a + b, "hello world");
    EXPECT_TRUE(a.starts_with("he"));   // C++20
    EXPECT_FALSE(a.empty());
}

// Fatal assertions stop the test on failure:
TEST(FatalTest, Precondition) {
    std::vector<int> v{1, 2, 3};
    ASSERT_FALSE(v.empty());  // ASSERT: stop test if fails
    EXPECT_EQ(v[0], 1);       // EXPECT: continue even on failure
}

// Exception testing:
TEST(ExceptionTest, ThrowsOnBadInput) {
    EXPECT_THROW(parse_int("bad"), std::invalid_argument);
    EXPECT_NO_THROW(parse_int("42"));
    EXPECT_ANY_THROW(divide(1, 0));

    // With value access:
    auto ex = EXPECT_THROW({ parse_int("bad"); }, std::invalid_argument);
    // GTest 1.13+: EXPECT_THROW(expr, ExType) returns the exception
}
```

---

## Test Fixtures

Fixtures provide shared setup/teardown across multiple tests in a suite:

```cpp
#include <gtest/gtest.h>
#include <filesystem>
#include <fstream>

class DatabaseTest : public ::testing::Test {
protected:
    void SetUp() override {
        // Called before EACH test
        db_.connect("test_db");
        db_.execute("CREATE TABLE users (id INT, name TEXT)");
    }

    void TearDown() override {
        // Called after EACH test
        db_.execute("DROP TABLE users");
        db_.disconnect();
    }

    // Shared data available to all tests in this fixture:
    Database db_;
};

// Tests use the fixture:
TEST_F(DatabaseTest, InsertUser) {
    db_.execute("INSERT INTO users VALUES (1, 'Alice')");
    EXPECT_EQ(db_.count("SELECT COUNT(*) FROM users"), 1);
}

TEST_F(DatabaseTest, DeleteUser) {
    db_.execute("INSERT INTO users VALUES (1, 'Alice')");
    db_.execute("DELETE FROM users WHERE id = 1");
    EXPECT_EQ(db_.count("SELECT COUNT(*) FROM users"), 0);
}

// Class-level fixture (SetUpTestSuite/TearDownTestSuite — once per suite):
class ExpensiveFixture : public ::testing::Test {
    static void SetUpTestSuite() {
        // Called ONCE before all tests in this suite
        shared_resource_ = load_large_dataset();
    }
    static void TearDownTestSuite() {
        shared_resource_.clear();
    }
    static std::vector<DataPoint> shared_resource_;
};
```

---

## Parameterised Tests

```cpp
#include <gtest/gtest.h>

// Value-parameterised test:
class PrimeTest : public ::testing::TestWithParam<int> {};

TEST_P(PrimeTest, IsPrime) {
    EXPECT_TRUE(is_prime(GetParam()));
}

INSTANTIATE_TEST_SUITE_P(PrimeNumbers, PrimeTest,
    ::testing::Values(2, 3, 5, 7, 11, 13, 17, 19));

// Type-parameterised test:
template<typename Container>
class ContainerTest : public ::testing::Test {};

using ContainerTypes = ::testing::Types<
    std::vector<int>,
    std::list<int>,
    std::deque<int>
>;

TYPED_TEST_SUITE(ContainerTest, ContainerTypes);

TYPED_TEST(ContainerTest, IsEmptyOnConstruct) {
    TypeParam container;
    EXPECT_TRUE(container.empty());
}

// Combined value + type parameterisation:
class ParseTest : public ::testing::TestWithParam<std::pair<std::string, int>> {};

TEST_P(ParseTest, ParsesCorrectly) {
    auto [input, expected] = GetParam();
    EXPECT_EQ(parse_int(input), expected);
}

INSTANTIATE_TEST_SUITE_P(ValidInputs, ParseTest, ::testing::Values(
    std::make_pair("0",   0),
    std::make_pair("42",  42),
    std::make_pair("-1", -1),
    std::make_pair("100", 100)
));
```

---

## Custom Matchers

```cpp
#include <gtest/gtest.h>
#include <gmock/gmock.h>

using ::testing::AllOf;
using ::testing::Each;
using ::testing::ElementsAre;
using ::testing::Gt;
using ::testing::HasSubstr;
using ::testing::Lt;
using ::testing::UnorderedElementsAre;

TEST(MatcherTest, VectorMatchers) {
    std::vector<int> v{1, 2, 3, 4, 5};

    EXPECT_THAT(v, ElementsAre(1, 2, 3, 4, 5));
    EXPECT_THAT(v, Each(Gt(0)));
    EXPECT_THAT(v, AllOf(testing::SizeIs(5), Each(Lt(10))));

    std::vector<int> unordered{3, 1, 4, 1, 5};
    EXPECT_THAT(unordered, UnorderedElementsAre(1, 1, 3, 4, 5));
}

TEST(MatcherTest, StringMatchers) {
    std::string msg = "Error: connection refused";
    EXPECT_THAT(msg, HasSubstr("connection"));
    EXPECT_THAT(msg, ::testing::StartsWith("Error"));
    EXPECT_THAT(msg, ::testing::MatchesRegex("Error: .*"));
}

// Custom matcher:
MATCHER_P(IsDivisibleBy, n, "is divisible by " + std::to_string(n)) {
    return arg % n == 0;
}

TEST(CustomMatcher, Divisibility) {
    EXPECT_THAT(12, IsDivisibleBy(4));
    EXPECT_THAT(15, IsDivisibleBy(5));
}
```

---

## Test Output and Running

```bash
# Build and run:
cmake --build build
./build/tests

# Filtering:
./tests --gtest_filter="DatabaseTest.*"         # all DatabaseTest tests
./tests --gtest_filter="*Insert*"               # any test with Insert
./tests --gtest_filter="-*SlowTest*"            # exclude SlowTest

# Output:
./tests --gtest_output=xml:test_results.xml     # JUnit XML for CI

# Repeat for flakiness:
./tests --gtest_repeat=10 --gtest_shuffle
```

---

## Coverage

```bash
# Build with coverage:
cmake -B build -DCMAKE_CXX_FLAGS="--coverage" -DCMAKE_BUILD_TYPE=Debug
cmake --build build
./build/tests

# Generate report:
gcovr --root . --html-details coverage.html
lcov --capture --directory . --output-file coverage.info
genhtml coverage.info --output-directory coverage_html/
```

---

## Summary
- `TEST(Suite, Name)`: standalone test
- `TEST_F(Fixture, Name)`: test with shared setup/teardown
- `TEST_P(Fixture, Name)` + `INSTANTIATE_TEST_SUITE_P`: run test with multiple values
- `TYPED_TEST_SUITE` + `TYPED_TEST`: run test for multiple types
- `EXPECT_*`: non-fatal assertion; `ASSERT_*`: fatal (stops test)
- Matchers (`EXPECT_THAT`) enable expressive assertions on containers and strings
