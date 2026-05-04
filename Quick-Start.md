# Quick Start

Get started with Portamical in under 5 minutes. This guide walks you through installation, creating your first test data, and running tests across multiple frameworks.

---

## Prerequisites

- **.NET 10 SDK** or later
- A test project using one of:
  - xUnit v2 (2.9.0+)
  - xUnit v3 (1.0.0+)
  - MSTest 4 (4.0.0+)
  - NUnit 4 (4.0.0+)
  - TUnit (1.28.0+)

---

## Installation

### Install Framework Adapter (One Command)

Install **only** the adapter matching your test framework. It automatically pulls `Portamical` (shared module) and `Portamical.Core` as dependencies:

**xUnit v2:**
```bash
dotnet add package Portamical.xUnit
```

**xUnit v3:**
```bash
dotnet add package Portamical.xUnit_v3
```

**MSTest 4:**
```bash
dotnet add package Portamical.MSTest
```

**NUnit 4:**
```bash
dotnet add package Portamical.NUnit
```

**TUnit:**
```bash
dotnet add package Portamical.TUnit
```

**That's it!** The adapter package brings everything you need:
```
Portamical.[Framework]
  └─> Portamical (shared: converters, assertions, base classes)
      └─> Portamical.Core (domain model: interfaces, DTOs, factory)
```

---

## Your First Test Data

### Step 1: Create a Test Data Source

Create a class to hold your test scenarios:

```csharp
using Portamical.Core.TestDataTypes;
using static Portamical.Core.Factories.TestDataFactory;

namespace MyTests.DataSources;

public class CalculatorTestData
{
    // Addition test cases
    public static IEnumerable<TestData<int, int>> GetAdditionArgs()
    {
        yield return CreateTestData(
            definition: "adding two positive numbers",
            result: "returns their sum",
            arg1: 2,
            arg2: 3);

        yield return CreateTestData(
            definition: "adding positive and negative",
            result: "returns correct result",
            arg1: 5,
            arg2: -3);

        yield return CreateTestData(
            definition: "adding two zeros",
            result: "returns zero",
            arg1: 0,
            arg2: 0);
    }

    // Division test cases (exception testing)
    public static IEnumerable<TestDataThrows<DivideByZeroException, int, int>> GetDivisionExceptionArgs()
    {
        yield return CreateTestDataThrows(
            definition: "dividing by zero",
            expected: new DivideByZeroException(),
            arg1: 10,
            arg2: 0);

        yield return CreateTestDataThrows(
            definition: "dividing zero by zero",
            expected: new DivideByZeroException(),
            arg1: 0,
            arg2: 0);
    }

    // Return-value test cases (with expected results)
    public static IEnumerable<TestDataReturns<int, int, int>> GetMultiplicationArgs()
    {
        yield return CreateTestDataReturns(
            definition: "multiplying two positive numbers",
            expected: 6,
            arg1: 2,
            arg2: 3);

        yield return CreateTestDataReturns(
            definition: "multiplying by zero",
            expected: 0,
            arg1: 5,
            arg2: 0);

        yield return CreateTestDataReturns(
            definition: "multiplying two negative numbers",
            expected: 6,
            arg1: -2,
            arg2: -3);
    }
}
```

**Key Points:**
- ✅ Use `static` factory methods from `TestDataFactory`
- ✅ Define test cases with human-readable `definition` and `result`
- ✅ Choose the right test data type:
  - `TestData<T1, T2, ...>` - General test data (up to 9 args)
  - `TestDataReturns<TStruct, T1, ...>` - Tests with expected return values
  - `TestDataThrows<TException, T1, ...>` - Tests expecting exceptions

---

## Writing Tests (Framework-Specific)

### xUnit v2

```csharp
using Portamical.xUnit;
using Xunit;
using MyTests.DataSources;

public class CalculatorTests : TestBase
{
    private readonly Calculator _sut = new();

    [Theory]
    [PortamicalData(nameof(AdditionArgs))]
    public void Add_ValidInputs_ReturnsCorrectSum(TestData<int, int> testData)
    {
        // Arrange
        var (x, y) = (testData.Arg1, testData.Arg2);

        // Act
        var result = _sut.Add(x, y);

        // Assert
        Assert.True(result == x + y);
    }

    [Theory]
    [PortamicalData(nameof(MultiplicationArgs))]
    public void Multiply_ValidInputs_ReturnsExpectedResult(TestDataReturns<int, int, int> testData)
    {
        // Arrange
        var (x, y) = (testData.Arg1, testData.Arg2);

        // Act
        var result = _sut.Multiply(x, y);

        // Assert
        Assert.Equal(testData.Expected, result);
    }

    [Theory]
    [PortamicalData(nameof(DivisionExceptionArgs))]
    public void Divide_ByZero_ThrowsDivideByZeroException(
        TestDataThrows<DivideByZeroException, int, int> testData)
    {
        // Arrange
        var (x, y) = (testData.Arg1, testData.Arg2);

        // Act & Assert
        Assert.Throws<DivideByZeroException>(() => _sut.Divide(x, y));
    }

    // Test data properties - Convert() from TestBase handles xUnit-specific wrapping
    public static IEnumerable<TestData<int, int>> AdditionArgs
        => Convert(CalculatorTestData.GetAdditionArgs());

    public static IEnumerable<TestDataReturns<int, int, int>> MultiplicationArgs
        => Convert(CalculatorTestData.GetMultiplicationArgs());

    public static IEnumerable<TestDataThrows<DivideByZeroException, int, int>> DivisionExceptionArgs
        => Convert(CalculatorTestData.GetDivisionExceptionArgs());
}
```

---

### xUnit v3

```csharp
using Portamical.xUnit_v3;
using Xunit;
using MyTests.DataSources;

public class CalculatorTests : TestBase
{
    private readonly Calculator _sut = new();

    [Theory]
    [PortamicalData(nameof(AdditionArgs))]
    public void Add_ValidInputs_ReturnsCorrectSum(TestData<int, int> testData)
    {
        // Arrange
        var (x, y) = (testData.Arg1, testData.Arg2);

        // Act
        var result = _sut.Add(x, y);

        // Assert
        Assert.True(result == x + y);
    }

    [Theory]
    [PortamicalData(nameof(MultiplicationArgs))]
    public void Multiply_ValidInputs_ReturnsExpectedResult(TestDataReturns<int, int, int> testData)
    {
        // Arrange
        var (x, y) = (testData.Arg1, testData.Arg2);

        // Act
        var result = _sut.Multiply(x, y);

        // Assert
        Assert.Equal(testData.Expected, result);
    }

    // Test data properties - Convert() from TestBase handles xUnit v3-specific wrapping
    public static IEnumerable<TestData<int, int>> AdditionArgs
        => Convert(CalculatorTestData.GetAdditionArgs());

    public static IEnumerable<TestDataReturns<int, int, int>> MultiplicationArgs
        => Convert(CalculatorTestData.GetMultiplicationArgs());
}
```

---

### MSTest 4

```csharp
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Portamical.MSTest;
using MyTests.DataSources;

[TestClass]
public class CalculatorTests : TestBase
{
    private readonly Calculator _sut = new();

    [DataTestMethod]
    [PortamicalData(nameof(AdditionArgs), DynamicDataSourceType.Property)]
    public void Add_ValidInputs_ReturnsCorrectSum(TestData<int, int> testData)
    {
        // Arrange
        var (x, y) = (testData.Arg1, testData.Arg2);

        // Act
        var result = _sut.Add(x, y);

        // Assert
        Assert.IsTrue(result == x + y);
    }

    [DataTestMethod]
    [PortamicalData(nameof(MultiplicationArgs), DynamicDataSourceType.Property)]
    public void Multiply_ValidInputs_ReturnsExpectedResult(TestDataReturns<int, int, int> testData)
    {
        // Arrange
        var (x, y) = (testData.Arg1, testData.Arg2);

        // Act
        var result = _sut.Multiply(x, y);

        // Assert
        Assert.AreEqual(testData.Expected, result);
    }

    [DataTestMethod]
    [PortamicalData(nameof(DivisionExceptionArgs), DynamicDataSourceType.Property)]
    public void Divide_ByZero_ThrowsDivideByZeroException(
        TestDataThrows<DivideByZeroException, int, int> testData)
    {
        // Arrange
        var (x, y) = (testData.Arg1, testData.Arg2);

        // Act & Assert
        Assert.ThrowsException<DivideByZeroException>(() => _sut.Divide(x, y));
    }

    // Test data properties - Convert() from TestBase wraps test data in object[] for MSTest
    public static IEnumerable<object[]> AdditionArgs
        => Convert(CalculatorTestData.GetAdditionArgs());

    public static IEnumerable<object[]> MultiplicationArgs
        => Convert(CalculatorTestData.GetMultiplicationArgs());

    public static IEnumerable<object[]> DivisionExceptionArgs
        => Convert(CalculatorTestData.GetDivisionExceptionArgs());
}
```

**MSTest Notes:**
- ✅ Use `[DataTestMethod]` instead of `[TestMethod]`
- ✅ `Convert()` from `TestBase` wraps test data in `object[]` for MSTest compatibility
- ✅ Enhanced display names show test case identity in Test Explorer

---

### NUnit 4

```csharp
using NUnit.Framework;
using Portamical.NUnit;
using MyTests.DataSources;

[TestFixture]
public class CalculatorTests : TestBase
{
    private Calculator _sut = null!;

    [SetUp]
    public void SetUp()
    {
        _sut = new Calculator();
    }

    [Test]
    [PortamicalData(nameof(AdditionArgs))]
    public void Add_ValidInputs_ReturnsCorrectSum(TestData<int, int> testData)
    {
        // Arrange
        var (x, y) = (testData.Arg1, testData.Arg2);

        // Act
        var result = _sut.Add(x, y);

        // Assert
        Assert.That(result, Is.EqualTo(x + y));
    }

    [Test]
    [PortamicalData(nameof(MultiplicationArgs))]
    public void Multiply_ValidInputs_ReturnsExpectedResult(TestDataReturns<int, int, int> testData)
    {
        // Arrange
        var (x, y) = (testData.Arg1, testData.Arg2);

        // Act
        var result = _sut.Multiply(x, y);

        // Assert
        Assert.That(result, Is.EqualTo(testData.Expected));
    }

    [Test]
    [PortamicalData(nameof(DivisionExceptionArgs))]
    public void Divide_ByZero_ThrowsDivideByZeroException(
        TestDataThrows<DivideByZeroException, int, int> testData)
    {
        // Arrange
        var (x, y) = (testData.Arg1, testData.Arg2);

        // Act & Assert
        Assert.Throws<DivideByZeroException>(() => _sut.Divide(x, y));
    }

    // Test data properties - Convert() from TestBase handles NUnit-specific wrapping
    public static IEnumerable<TestData<int, int>> AdditionArgs
        => Convert(CalculatorTestData.GetAdditionArgs());

    public static IEnumerable<TestDataReturns<int, int, int>> MultiplicationArgs
        => Convert(CalculatorTestData.GetMultiplicationArgs());

    public static IEnumerable<TestDataThrows<DivideByZeroException, int, int>> DivisionExceptionArgs
        => Convert(CalculatorTestData.GetDivisionExceptionArgs());
}
```

---

### TUnit (Async-First)

```csharp
using TUnit.Core;
using Portamical.TUnit;
using MyTests.DataSources;

public class CalculatorTests : TestBase
{
    private readonly Calculator _sut = new();

    [Test]
    [PortamicalData(() => Convert(CalculatorTestData.GetAdditionArgs()).Result)]
    public async Task Add_ValidInputs_ReturnsCorrectSum(TestData<int, int> testData)
    {
        // Arrange
        var (x, y) = (testData.Arg1, testData.Arg2);

        // Act
        var result = _sut.Add(x, y);

        // Assert
        await Assert.That(result).IsEqualTo(x + y);
    }

    [Test]
    [PortamicalData(() => Convert(CalculatorTestData.GetMultiplicationArgs()).Result)]
    public async Task Multiply_ValidInputs_ReturnsExpectedResult(TestDataReturns<int, int, int> testData)
    {
        // Arrange
        var (x, y) = (testData.Arg1, testData.Arg2);

        // Act
        var result = _sut.Multiply(x, y);

        // Assert
        await Assert.That(result).IsEqualTo(testData.Expected);
    }

    [Test]
    [PortamicalData(() => Convert(CalculatorTestData.GetDivisionExceptionArgs()).Result)]
    public async Task Divide_ByZero_ThrowsDivideByZeroException(
        TestDataThrows<DivideByZeroException, int, int> testData)
    {
        // Arrange
        var (x, y) = (testData.Arg1, testData.Arg2);

        // Act & Assert
        await Assert.That(() => _sut.Divide(x, y))
            .ThrowsException()
            .OfType<DivideByZeroException>();
    }
}
```

**TUnit Notes:**
- ✅ Use lambda expressions with `Convert()` from `TestBase` in `[PortamicalData]`
- ✅ `Convert()` returns `Task<TTestData[]>`, access with `.Result` in lambda
- ✅ All test methods are `async Task` (async-first design)
- ✅ TUnit assertions use fluent async API

---

## Running Your Tests

### Command Line

```bash
# Run all tests
dotnet test

# Run specific test class
dotnet test --filter FullyQualifiedName~CalculatorTests

# Run with detailed output
dotnet test --logger "console;verbosity=detailed"
```

### Test Explorer Output

When you run tests, you'll see human-readable test names:

```
✓ Add_ValidInputs_ReturnsCorrectSum - adding two positive numbers => returns their sum
✓ Add_ValidInputs_ReturnsCorrectSum - adding positive and negative => returns correct result
✓ Add_ValidInputs_ReturnsCorrectSum - adding two zeros => returns zero
✓ Multiply_ValidInputs_ReturnsExpectedResult - multiplying two positive numbers
✓ Multiply_ValidInputs_ReturnsExpectedResult - multiplying by zero
✓ Divide_ByZero_ThrowsDivideByZeroException - dividing by zero
```

---

## Key Concepts Recap

### 1. Test Data Identity

Every test case has a unique identity:
```
"<definition> => <result>"
```

Example:
```
"adding two positive numbers => returns their sum"
```

This identity is used for:
- Automatic deduplication
- Self-documenting test names
- Traceability

---

### 2. Three Test Data Types

| Type | Use Case | Example |
|------|----------|---------|
| `TestData<T1, T2, ...>` | General test data | Testing business logic without explicit expected values |
| `TestDataReturns<TStruct, T1, ...>` | Return-value tests | Testing pure functions with expected results |
| `TestDataThrows<TException, T1, ...>` | Exception tests | Testing guard clauses and error handling |

---

### 3. Factory Methods

All test data is created via `TestDataFactory`:

```csharp
using static Portamical.Core.Factories.TestDataFactory;

// General test data
CreateTestData(definition: "...", result: "...", arg1: ..., arg2: ...);

// Return-value test data
CreateTestDataReturns(definition: "...", expected: ..., arg1: ..., arg2: ...);

// Exception test data
CreateTestDataThrows(definition: "...", expected: new Exception(), arg1: ...);
```

---

### 4. TestBase Helper Class

Each framework adapter provides a `TestBase` class with `Convert()` helper:

```csharp
public class MyTests : TestBase
{
    // xUnit v2/v3, NUnit - Returns framework-wrapped collection
    public static IEnumerable<TestData<int>> Args
        => Convert(CalculatorTestData.GetArgs());

    // MSTest - Returns object[] for DynamicData
    public static IEnumerable<object[]> Args
        => Convert(CalculatorTestData.GetArgs());

    // TUnit - Returns Task<TestData[]> for async data sources
    public static Task<TestData<int>[]> Args
        => Convert(CalculatorTestData.GetArgs());
}
```

**Why use `Convert()`?**
- ✅ **Automatic deduplication** - Removes duplicate test cases based on identity
- ✅ **Framework-specific wrapping** - Adapts test data to each framework's requirements
- ✅ **Consistent API** - Same method name across all adapters

---

## Common Patterns

### Pattern 1: Centralized Test Data

Keep all test data in dedicated classes:

```
MyProject.Tests/
├── DataSources/
│   ├── CalculatorTestData.cs
│   ├── ValidationTestData.cs
│   └── IntegrationTestData.cs
├── UnitTests/
│   ├── CalculatorTests.cs
│   └── ValidatorTests.cs
└── IntegrationTests/
    └── ApiTests.cs
```

---

### Pattern 2: Reusable Test Data Across Frameworks

Write test data **once**, use in multiple frameworks:

```csharp
// Shared library: MyApp.TestData (only needs Portamical.Core)
// Install: dotnet add package Portamical.Core
using Portamical.Core.TestDataTypes;
using static Portamical.Core.Factories.TestDataFactory;

public class SharedTestData
{
    public static IEnumerable<TestData<string>> GetEmailValidationArgs()
    {
        yield return CreateTestData(
            definition: "valid email",
            result: "validates successfully",
            arg1: "user@example.com");
        // ... more cases
    }
}

// xUnit project (install: dotnet add package Portamical.xUnit)
public class xUnitTests : Portamical.xUnit.TestBase
{
    [Theory, PortamicalData(nameof(Args))]
    public void Test(TestData<string> data) { /* ... */ }

    public static IEnumerable<TestData<string>> Args
        => Convert(SharedTestData.GetEmailValidationArgs());
}

// MSTest project (install: dotnet add package Portamical.MSTest)
[TestClass]
public class MSTestTests : Portamical.MSTest.TestBase
{
    [DataTestMethod, PortamicalData(nameof(Args), DynamicDataSourceType.Property)]
    public void Test(TestData<string> data) { /* ... */ }

    public static IEnumerable<object[]> Args
        => Convert(SharedTestData.GetEmailValidationArgs());
}
```

**Key Point:** Shared test data libraries only need `Portamical.Core` (no framework dependencies).

---

### Pattern 3: Deduplication in Action

Portamical automatically removes duplicates based on test case identity:

```csharp
public static IEnumerable<TestData<int>> GetArgs()
{
    yield return CreateTestData(
        definition: "positive number",
        result: "succeeds",
        arg1: 5);

    yield return CreateTestData(
        definition: "positive number",  // ← Same identity
        result: "succeeds",
        arg1: 10);  // ← Different argument, but identity matches

    // Only ONE test case will be generated!
}

// In test class
public static IEnumerable<TestData<int>> Args
    => Convert(GetArgs());  // ← Convert() performs deduplication
```

**Result:** Only the **first** test case with identity `"positive number => succeeds"` is included.

---

## Next Steps

Now that you've completed the Quick Start:

1. **Learn the Architecture** - [Portamical Ecosystem](./Portamical-Ecosystem)
2. **Explore Core Features** - [Portamical.Core](./Portamical.Core)
3. **Framework-Specific Details**:
   - [xUnit v2 Adapter](./Portamical.xUnit)
   - [xUnit v3 Adapter](./Portamical.xUnit_v3)
   - [MSTest Adapter](./Portamical.MSTest)
   - [NUnit Adapter](./Portamical.NUnit)
   - [TUnit Adapter](./Portamical.TUnit)
4. **Advanced Topics** - [Shared Module (Assertions, Converters)](./Portamical-Shared)

---

## Troubleshooting

### Issue: Test data not appearing in Test Explorer

**Solution:**
- Ensure test data property/method is `public static`
- Verify you're calling `Convert()` from `TestBase`
- For MSTest, verify `DynamicDataSourceType` is specified
- For TUnit, use lambda expression `() => Convert(...).Result` in attribute

---

### Issue: Duplicate test cases appearing

**Check:**
- Ensure you're using `Convert()` from `TestBase` (it performs deduplication)
- Test case `definition` and `result` create unique identities
- If duplicates intended, vary the `definition` or `result` text

---

### Issue: xUnit v2 vs xUnit v3 confusion

**Remember:**
- **xUnit v2** → Package: `Portamical.xUnit`
- **xUnit v3** → Package: `Portamical.xUnit_v3`

Check your project's xUnit package version:
```xml
<PackageReference Include="xunit" Version="2.x.x" /> <!-- Use Portamical.xUnit -->
<PackageReference Include="xunit" Version="3.x.x" /> <!-- Use Portamical.xUnit_v3 -->
```

---

### Issue: Missing dependencies

**If you see errors about missing `Portamical` or `Portamical.Core`:**

This shouldn't happen if you installed a framework adapter. Verify:
```bash
dotnet list package
```

You should see:
```
Portamical.[Framework]  → [version]
  └─> Portamical        → [version]
      └─> Portamical.Core → [version]
```

If missing, reinstall:
```bash
dotnet remove package Portamical.[Framework]
dotnet add package Portamical.[Framework]
```

---

**You're ready to use Portamical! 🚀**

*Next: [Portamical Ecosystem](./Portamical-Ecosystem) - Deep dive into architecture and design*

---
