# 🧪 Testing Guide

Voltra Engine uses [Google Test](https://github.com/google/googletest) (GTest) as its testing framework. This guide will help you write and run tests for the engine.

## 🎯 Overview

Testing is crucial for maintaining code quality and preventing regressions. Voltra Engine's test suite includes:

- **Unit Tests**: Test individual components in isolation
- **Integration Tests**: Test how components work together
- **Automated Testing**: Run tests automatically via CMake/CTest

## 🚀 Quick Start

### Running Tests

```bash
# Build the project first
cmake -S . -B build
cmake --build build --config Release

# Run tests via CTest
cd build
ctest --output-on-failure

# Or run the test executable directly
.\Release\VoltraTests.exe  # Windows
./VoltraTests              # Linux/macOS
```

### Expected Output

```
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from BasicTest
[ RUN      ] BasicTest.AssertionTrue
[       OK ] BasicTest.AssertionTrue (0 ms)
[----------] 1 test from BasicTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 1 test.
```

## 📁 Test Structure

Tests are located in the `tests/` directory:

```
Voltra-Engine/
├── tests/
│   ├── main_test.cpp    # Main test entry & sanity checks
│   ├── EventTest.cpp    # Event system tests
│   ├── BufferTest.cpp   # Renderer buffer tests
│   ├── LayerStackTest.cpp # Layer system tests
│   ├── TimestepTest.cpp   # Timestep tests
│   └── CMakeLists.txt   # Test configuration
```

### Current Test File

The `tests/main_test.cpp` file contains a basic test to verify the testing framework is working:

```cpp
#include <gtest/gtest.h>

// Basic test to verify Google Test is working
TEST(BasicTest, AssertionTrue) {
    EXPECT_TRUE(true);
}
```

## ✍️ Writing Tests

### Basic Test Structure

```cpp
#include <gtest/gtest.h>

// Test syntax: TEST(TestSuiteName, TestName)
TEST(MathTest, Addition) {
    EXPECT_EQ(2 + 2, 4);
    EXPECT_EQ(10 + 5, 15);
}

TEST(MathTest, Subtraction) {
    EXPECT_EQ(10 - 5, 5);
    EXPECT_EQ(0 - 5, -5);
}
```

### Testing Engine Components

To test engine components, include the necessary headers:

```cpp
#include <gtest/gtest.h>
#include "Core/Window.hpp"

TEST(WindowTest, DefaultProperties) {
    Voltra::Window::Properties props;
    
    EXPECT_EQ(props.Title, "Voltra Engine");
    EXPECT_EQ(props.Width, 1280);
    EXPECT_EQ(props.Height, 720);
}

TEST(WindowTest, CustomProperties) {
    Voltra::Window::Properties props("Test Window", 800, 600);
    
    EXPECT_EQ(props.Title, "Test Window");
    EXPECT_EQ(props.Width, 800);
    EXPECT_EQ(props.Height, 600);
}
```

### Test Fixtures

For more complex tests that require setup and teardown:

```cpp
#include <gtest/gtest.h>
#include "Core/Application.hpp"

class ApplicationTest : public ::testing::Test {
protected:
    // Setup: Called before each test
    void SetUp() override {
        // Initialize resources
        Voltra::Log::Init();
    }

    // Teardown: Called after each test
    void TearDown() override {
        // Clean up resources
    }

    // Helper methods
    void HelperFunction() {
        // Shared test logic
    }
};

// Use TEST_F for fixture-based tests
TEST_F(ApplicationTest, Initialization) {
    // Test code here
    EXPECT_TRUE(true);
}

TEST_F(ApplicationTest, AnotherTest) {
    HelperFunction();
    EXPECT_TRUE(true);
}
```

### Testing Renderer Components

The renderer system includes tests for buffer abstractions in `tests/BufferTest.cpp`:

```cpp
#include <gtest/gtest.h>
#include "Renderer/Buffer.hpp"

// Test ShaderDataType size calculations
TEST(BufferLayout, ShaderDataTypeSize) {
    EXPECT_EQ(Voltra::ShaderDataTypeSize(Voltra::ShaderDataType::Float), 4);
    EXPECT_EQ(Voltra::ShaderDataTypeSize(Voltra::ShaderDataType::Float3), 12);
    EXPECT_EQ(Voltra::ShaderDataTypeSize(Voltra::ShaderDataType::Mat4), 64);
}

// Test BufferElement component counts
TEST(BufferLayout, ElementComponentCount) {
    Voltra::BufferElement element(Voltra::ShaderDataType::Float3, "Position");
    EXPECT_EQ(element.GetComponentCount(), 3);
}

// Test BufferLayout stride and offset calculations
TEST(BufferLayout, LayoutStrideAndOffsets) {
    Voltra::BufferLayout layout = {
        { Voltra::ShaderDataType::Float3, "Position" },  // Size: 12, Offset: 0
        { Voltra::ShaderDataType::Float4, "Color" },     // Size: 16, Offset: 12
        { Voltra::ShaderDataType::Float2, "TexCoord" }   // Size: 8,  Offset: 28
    };
    
    const auto& elements = layout.GetElements();
    ASSERT_EQ(elements.size(), 3);
    
    EXPECT_EQ(elements[0].Size, 12);
    EXPECT_EQ(elements[0].Offset, 0);
    
    EXPECT_EQ(elements[1].Size, 16);
    EXPECT_EQ(elements[1].Offset, 12);
    
    EXPECT_EQ(elements[2].Size, 8);
    EXPECT_EQ(elements[2].Offset, 28);
    
    EXPECT_EQ(layout.GetStride(), 36);  // Total: 12 + 16 + 8
}
```

**Running Renderer Tests:**
```bash
# Run all buffer tests
./VoltraTests --gtest_filter=BufferLayout.*

# Run specific test
./VoltraTests --gtest_filter=BufferLayout.LayoutStrideAndOffsets
```

## 🔍 Assertion Macros

### Basic Assertions

| Macro | Description |
|-------|-------------|
| `EXPECT_TRUE(condition)` | Expects condition to be true |
| `EXPECT_FALSE(condition)` | Expects condition to be false |
| `EXPECT_EQ(val1, val2)` | Expects val1 == val2 |
| `EXPECT_NE(val1, val2)` | Expects val1 != val2 |
| `EXPECT_LT(val1, val2)` | Expects val1 < val2 |
| `EXPECT_LE(val1, val2)` | Expects val1 <= val2 |
| `EXPECT_GT(val1, val2)` | Expects val1 > val2 |
| `EXPECT_GE(val1, val2)` | Expects val1 >= val2 |

### String Assertions

```cpp
TEST(StringTest, Comparison) {
    std::string str = "Hello";
    
    EXPECT_STREQ("Hello", str.c_str());
    EXPECT_STRNE("World", str.c_str());
}
```

### Floating Point Assertions

```cpp
TEST(FloatTest, Comparison) {
    float a = 0.1f + 0.2f;
    float b = 0.3f;
    
    // Use EXPECT_FLOAT_EQ for floating point comparison
    EXPECT_FLOAT_EQ(a, b);
    
    // Or use EXPECT_NEAR with tolerance
    EXPECT_NEAR(a, b, 0.0001f);
}
```

### Exception Assertions

```cpp
TEST(ExceptionTest, ThrowsException) {
    EXPECT_THROW({
        throw std::runtime_error("Error");
    }, std::runtime_error);
    
    EXPECT_NO_THROW({
        int x = 5 + 5;
    });
}
```

### Fatal vs Non-Fatal

- `EXPECT_*`: Non-fatal - test continues even if assertion fails
- `ASSERT_*`: Fatal - test stops if assertion fails

```cpp
TEST(AssertionTest, FatalVsNonFatal) {
    EXPECT_EQ(1, 2);  // Fails, but test continues
    EXPECT_EQ(3, 3);  // This will still run
    
    ASSERT_EQ(1, 2);  // Fails and stops test
    EXPECT_EQ(3, 3);  // This will NOT run
}
```

## 📋 Test Organization

### Naming Conventions

```cpp
// ✅ GOOD: Descriptive names
TEST(WindowTest, CreatesWindowWithDefaultSize)
TEST(WindowTest, HandlesInvalidDimensions)
TEST(LoggerTest, FormatsMessageCorrectly)

// ❌ BAD: Vague names
TEST(Test1, Test)
TEST(WindowTest, Test2)
```

### Grouping Tests

Group related tests in the same test suite:

```cpp
// Window creation tests
TEST(WindowTest, DefaultCreation) { /* ... */ }
TEST(WindowTest, CustomCreation) { /* ... */ }
TEST(WindowTest, InvalidCreation) { /* ... */ }

// Window behavior tests
TEST(WindowTest, ShouldCloseInitiallyFalse) { /* ... */ }
TEST(WindowTest, GetWidthReturnsCorrectValue) { /* ... */ }
```

## 🎯 Best Practices

### 1. Test One Thing at a Time

```cpp
// ❌ BAD: Testing multiple things
TEST(WindowTest, Everything) {
    Voltra::Window::Properties props;
    EXPECT_EQ(props.Width, 1280);
    EXPECT_EQ(props.Height, 720);
    EXPECT_EQ(props.Title, "Voltra Engine");
    // ... many more assertions
}

// ✅ GOOD: Separate tests
TEST(WindowTest, DefaultWidth) {
    Voltra::Window::Properties props;
    EXPECT_EQ(props.Width, 1280);
}

TEST(WindowTest, DefaultHeight) {
    Voltra::Window::Properties props;
    EXPECT_EQ(props.Height, 720);
}
```

### 2. Use Descriptive Messages

```cpp
// ✅ GOOD: Custom failure message
EXPECT_EQ(width, 1280) << "Window width should be 1280 by default";

// Output on failure:
// Expected equality of these values:
//   width
//     Which is: 800
//   1280
// Window width should be 1280 by default
```

### 3. Test Edge Cases

```cpp
TEST(WindowTest, HandlesZeroWidth) {
    Voltra::Window::Properties props("Test", 0, 720);
    // Test how the engine handles invalid input
}

TEST(WindowTest, HandlesNegativeHeight) {
    Voltra::Window::Properties props("Test", 1280, -100);
    // Test how the engine handles invalid input
}

TEST(WindowTest, HandlesVeryLargeSize) {
    Voltra::Window::Properties props("Test", 100000, 100000);
    // Test how the engine handles extreme values
}
```

### 4. Keep Tests Fast

```cpp
// ❌ BAD: Slow test
TEST(SlowTest, WaitsForever) {
    std::this_thread::sleep_for(std::chrono::seconds(10));
    EXPECT_TRUE(true);
}

// ✅ GOOD: Fast test
TEST(FastTest, QuickCheck) {
    EXPECT_TRUE(true);
}
```

### 5. Make Tests Independent

```cpp
// ❌ BAD: Tests depend on each other
int globalCounter = 0;

TEST(DependentTest, First) {
    globalCounter = 5;
}

TEST(DependentTest, Second) {
    EXPECT_EQ(globalCounter, 5);  // Depends on First running!
}

// ✅ GOOD: Independent tests
TEST(IndependentTest, First) {
    int counter = 5;
    EXPECT_EQ(counter, 5);
}

TEST(IndependentTest, Second) {
    int counter = 10;
    EXPECT_EQ(counter, 10);
}
```

## 🔧 Adding New Tests

### 1. Edit `tests/main_test.cpp`

Add your tests to the existing file:

```cpp
#include <gtest/gtest.h>
#include "Core/Window.hpp"

// Existing test
TEST(BasicTest, AssertionTrue) {
    EXPECT_TRUE(true);
}

// Your new test
TEST(WindowTest, DefaultProperties) {
    Voltra::Window::Properties props;
    EXPECT_EQ(props.Width, 1280);
    EXPECT_EQ(props.Height, 720);
}
```

### 2. Create New Test Files (Optional)

For larger test suites, create separate files:

```cpp
// tests/window_test.cpp
#include <gtest/gtest.h>
#include "Core/Window.hpp"

TEST(WindowTest, DefaultProperties) {
    // Test code
}

TEST(WindowTest, CustomProperties) {
    // Test code
}
```

Then update `CMakeLists.txt`:

```cmake
# Add new test file
add_executable(VoltraTests 
    tests/main_test.cpp
    tests/window_test.cpp  # Add your new file
)
```

### 3. Rebuild and Run

```bash
cmake --build build --config Release
cd build
ctest --output-on-failure
```

## 📊 Test Coverage

While Google Test doesn't provide built-in coverage tools, you can use external tools:

### On Linux/macOS (with GCC/Clang)

```bash
# Build with coverage flags
cmake -S . -B build -DCMAKE_CXX_FLAGS="--coverage"
cmake --build build

# Run tests
cd build
ctest

# Generate coverage report (requires lcov)
lcov --capture --directory . --output-file coverage.info
genhtml coverage.info --output-directory coverage_report
```

### On Windows (with Visual Studio)

Use Visual Studio's built-in code coverage tools or third-party tools like OpenCppCoverage.

## 🐛 Debugging Tests

### Running Specific Tests

```bash
# Run only tests matching a filter
.\Release\VoltraTests.exe --gtest_filter=WindowTest.*

# Run a specific test
.\Release\VoltraTests.exe --gtest_filter=WindowTest.DefaultProperties
```

### Verbose Output

```bash
# Show detailed output
.\Release\VoltraTests.exe --gtest_verbose
```

### Debugging in IDE

1. **Visual Studio**: Set `VoltraTests` as startup project and press F5
2. **VS Code**: Add a launch configuration for the test executable
3. **CLion**: Right-click on a test and select "Debug"

## 📚 Further Reading

- [Google Test Primer](https://google.github.io/googletest/primer.html)
- [Google Test Advanced Guide](https://google.github.io/googletest/advanced.html)
- [Google Test FAQ](https://google.github.io/googletest/faq.html)

---

For more information on the engine's architecture, see the [Architecture](https://github.com/Voltra-Labs/Voltra-Engine/wiki/Architecture) page.
