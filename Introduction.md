Portamical is a **universal, identity-driven test data modeling framework** for .NET that solves the fragmentation problem in parameterized testing. It provides a single, strongly-typed abstraction layer for test data with native framework adapters that works seamlessly across xUnit v2, xUnit v3, MSTest 4, NUnit 4, and TUnit.

---

## Table of Contents

- [Portamical Ecosystem](#Portamical-Ecosystem)  
- [The Problem It Solves](#The-Problem-It-Solves)  
- [Key Features](#Key-Features)  
  - [Identity-Driven Test Data (Core Innovation)](#Identity-Driven-Test-Data-Core-Innovation)  
  - [Four-Layered Test Data Model](#Four-Layered-Test-Data-Model)  
  - [T4 Code Generation: Single Source of Truth](#T4-Code-Generation-Single-Source-of-Truth)
  - [Factory Pattern (with T4 Code Generation)](#Factory-Pattern-with-T4-Code-Generation)  
  - [Strategy Pattern for Data Materialization](#Strategy-Pattern-for-Data-Materialization)  
  - [Async-First Architecture (v2.2.0+)](#Async-First-Architecture-v220)  
  - [Framework-Agnostic Assertions with Delegate Injection](#Framework-Agnostic-Assertions-with-Delegate-Injection)  
  - [Native Framework Adapters](#Native-Framework-Adapters)  
- [Core Innovation: Identity-Driven Test Cases](#Core-Innovation-Identity-Driven-Test-Cases)  
  - [Self-Documenting Test Output](#Self-Documenting-Test-Output)  
  - [Value-Based Equality](#Value-Based-Equality)  
  - [Automatic Deduplication](#Automatic-Deduplication)  
  - [Cross-Framework Consistency](#Cross-Framework-Consistency)  
- [When to Use vs. When Not to Use](#When-to-Use-vs-When-Not-to-Use)  
  - [Use Portamical When](#Use-Portamical-When)  
  - [Consider Alternatives When](#Consider-Alternatives-When)  
- [Tradeoffs and Considerations](#Tradeoffs-and-Considerations)  
  - [Learning Curve](#Learning-Curve)  
  - [Arity Limit](#Arity-Limit)  
  - [Performance Overhead](#Performance-Overhead)  
  - [Framework Integration Notes](#Framework-Integration-Notes)  
- [Summary](#Summary)  

---

## Portamical Ecosystem

The Portamical ecosystem consists of:

1. **Portamical.Core** - Framework‑agnostic domain kernel containing the full immutable data model and its contracts and factories, with zero external dependencies.
2. **Portamical (Shared Module)** - Framework‑independent converters, base assertions, data providers, and foundational test classes built strictly on the Core.
3. **Framework Adapters** - Thin integration layers for each supported test framework, extending the Shared Module and binding it to the corresponding MSTest, NUnit, xUnit, xUnit v3, or TUnit packages.

![Portamical_Packages_Dependencies](https://raw.githubusercontent.com/CsabaDu/Portamical/refs/heads/master/_Images/Portamical_Packages_Dependencies.svg)  

All components - and the ecosystem as a whole - adhere to the principles of **Onion Architecture**, while collectively forming a **Hexagonal Architecture**. This ensures that the core domain remains stable and insulated, with all framework‑specific or infrastructure‑level concerns pushed to the outer layers.

---

## The Problem It Solves

**Traditional Parameterized Testing Pain Points**

| Challenge | Impact |
|-----------|--------|
| ⚠️ **Framework Lock-In** | Test data tightly coupled to xUnit/MSTest/NUnit/TUnit-specific attributes and types |
| ⚠️ **Duplication Across Projects** | Same test scenarios rewritten for each framework |
| ⚠️ **Fragile `object[]` Arrays** | No compile-time safety, runtime casting errors, poor debugging |
| ⚠️ **Manual Test Naming** | Cryptic test output like `Test(1, "foo", true)` instead of meaningful descriptions |
| ⚠️ **Hidden Duplicates** | Identical test cases with different parameters slip through |
| ⚠️ **Boilerplate Setup** | Verbose data source classes with framework-specific wiring |
| ⚠️ **Mutable State** | Test data objects that can be accidentally modified |
| ⚠️ **Sync-Only Assertions** | No first-class async support for modern .NET testing |

**Portamical's Solution**

| Feature | Benefit |
|---------|---------|
| ✅ **Identity-Driven Model** | Every test case has a deterministic `TestCaseName` for deduplication and traceability |
| ✅ **Framework Portability** | Write test data once, consume in any framework via thin adapters |
| ✅ **Strong Typing** | Generic DTOs with up to 9 arguments and compile-time safety |
| ✅ **Self-Documenting Names** | Automatic `"definition => result"` format in test runners |
| ✅ **Built-In Deduplication** | Hash-based identity comparison eliminates duplicates |
| ✅ **Factory Pattern** | `TestDataFactory` with fluent named parameters |
| ✅ **Immutability** | All DTOs use `init`-only properties |
| ✅ **Async-First** | `ValueTask`-based assertions with zero-allocation success paths |

---

## Key Features

### Identity-Driven Test Data (Core Innovation)

Every test case is an immutable value object with deterministic identity based on `TestCaseName`.

```csharp
public interface INamedCase : IEquatable<INamedCase>
{
    string TestCaseName { get; init; }
    static abstract IEqualityComparer<INamedCase> Comparer { get; }
}
```

**Benefits:**
- Stable, predictable equality semantics
- Deduplication without manual comparison
- Human-readable test output

This identity‑driven model is the foundation of the entire ecosystem. A dedicated section later will introduce the full **Core Innovation** in detail, including how identity, immutability, and type‑safety propagate through all layers of Portamical.

---

### Four-Layered Test Data Model

Portamical provides progressively specialized access to test data via a four-layered test data model:

1. **Identity Layer** - Semantic identification and deduplication (`INamedCase`).

2. **Core Abstraction Layer** - Non‑generic contract for framework adapters (`ITestData`).

3. **Pattern Markers Layer** - Expected‑outcome categorization  
   Marker interfaces: `IExpected`, `IReturns`, `IThrows`  
   Constrained contracts: `IExpected<T>`, `IReturns<TStruct>`, `IThrows<TException>`.

4. **Specialization Layer** - Fully typed implementations  
   - `TestData<T1..T9>` - general test data  
   - `TestDataReturns<TStruct, T1..T9>` - return‑value tests  
   - `TestDataThrows<TException, T1..T9>` - exception tests


![Portamical_Core_TestDataLayers](https://raw.githubusercontent.com/CsabaDu/Portamical/refs/heads/master/_Images/Portamical_Core_TestDataLayers.svg)  

**Example:**
```csharp
// Layer 4: Fully typed
TestData<string, int> testData = CreateTestData(...);

// Layer 3: Semantic pattern matching
if (testData is IReturns returns)
{
    Assert.Equal(expected, returns.GetExpected());
}

// Layer 2: Non-generic access
ITestData genericAccess = testData;
object?[] args = genericAccess.ToArgs(ArgsCode.Properties);

// Layer 1: Identity
INamedCase identity = testData;
string name = identity.TestCaseName;  // "definition => result"
```

---

### T4 Code Generation: Single Source of Truth

Portamical uses **T4 (Text Template Transformation Toolkit)** to generate all test data types and factory methods from a single configuration constant:

```csharp
// T4/SharedHelpers.ttinclude
const int MaxArity = 9;  // ← Change once, regenerate everything
```

**What gets generated:**

| Generated Artifact | Count |
|-------------------|-------|
| **Test data types** (general, returns, throws) | 27 |
| **Factory methods** (all variants) | 27 |
| **Total** | **54** |

**Type-Factory Alignment Example:**
```csharp
// Generated type (Arity 3)
public sealed record TestData<T1, T2, T3> : TestData, ITestData
{
    public required T1 Arg1 { get; init; }
    public required T2 Arg2 { get; init; }
    public required T3 Arg3 { get; init; }
}

// Generated factory method (Arity 3)
public static TestData<T1, T2, T3> CreateTestData<T1, T2, T3>(
    string definition,
    string result,
    T1 arg1,
    T2 arg2,
    T3 arg3)
=> new() { TestCaseName = ..., Arg1 = arg1, Arg2 = arg2, Arg3 = arg3 };
```

**Benefits:**
- **Compile-time correctness** - Type-factory mismatches impossible
- **Zero boilerplate** - No manual DTO coding
- **Easy evolution** - Change `MaxArity`, regenerate, done
- **Consistent API** - Same patterns across all 27 type families

**Evolution Example:**
```csharp
const int MaxArity = 12;  // ← One line change
// Regenerate → 36 types + 36 factories
// Existing 1-9 arity code unaffected
```

---

### Factory Pattern (with T4 Code Generation)

All test data types are created via `TestDataFactory`, which is T4-generated from the single source of truth discussed above.

**Generated factory methods:**
```csharp
using static Portamical.Core.Factories.TestDataFactory;

// General test data (up to 9 args)
yield return CreateTestData(
    definition: "Valid input",
    result: "creates instance",
    arg1: "valid name",
    arg2: DateOnly.FromDateTime(DateTime.Now));

// Return-value test data (value type constraint)
yield return CreateTestDataReturns(
    definition: "other is null",
    expected: -1,  // ← TStruct (value type)
    arg1: dateOfBirth,
    arg2: (BirthDay?)null);

// Exception test data (exception constraint)
yield return CreateTestDataThrows(
    definition: "name is null",
    expected: new ArgumentNullException("name"),
    arg1: (string?)null);
```

**Benefits:**
- Single source of truth for arity
- Compile-time type safety
- Zero boilerplate
- Consistent API across all specializations

---

### Strategy Pattern for Data Materialization

The **Strategy Pattern** (`ArgsCode` + `PropsCode`) controls how test data transforms into framework-consumable rows:

**ArgsCode Strategy**

| Strategy | Produces | Test Method Signature | Use Case |
|----------|----------|----------------------|----------|
| `Instance` | `object?[] { testData }` | `void Test(TestData<T> data)` | Access full test data object |
| `Properties` | `object?[] { arg1, arg2, ... }` | `void Test(T arg1, T arg2, ...)` | Flattened parameters |

**PropsCode Strategy** (Properties Mode Only)

| Strategy | Includes | Use Case |
|----------|----------|----------|
| `All` | `TestCaseName` + all properties | MSTest with `DynamicDataDisplayName` |
| `TrimTestCaseName` | All properties except `TestCaseName` | Default - test runner provides naming |
| `TrimReturnsExpected` | Also excludes `Expected` if `IReturns` | NUnit return-value tests |
| `TrimThrowsExpected` | Also excludes `Expected` if `IThrows` | Exception tests |

**Example:**
```csharp
// Instance mode - pass entire object
var args = Convert(dataSource.GetArgs(), ArgsCode.Instance);
[TestMethod, DynamicData(nameof(args))]
public void Test(TestData<int> testData) { ... }

// Properties mode - flatten arguments
var args = Convert(dataSource.GetArgs(), ArgsCode.Properties, PropsCode.TrimTestCaseName);
[TestMethod, DynamicData(nameof(args))]
public void Test(int arg1, int arg2) { ... }
```

---

### Async-First Architecture (v2.2.0+)

Starting with version 2.2.0, Portamical follows modern .NET async-first design:

**Design Principles**

- **Primary Implementation:** All assertion logic in async methods returning `ValueTask`
- **Sync Wrappers:** Synchronous methods delegate to async implementations
- **Zero Allocation:** Async methods complete synchronously when possible using `default(ValueTask)`
- **Thread Safety:** All sync wrappers use `ConfigureAwait(false)` via `ThreadSafeSyncAssertion`

**Architecture Example**

```csharp
// Primary implementation (async)
public static async ValueTask DoesNotThrowAsync(
    Func<Task> attempt,
    Func<string, ValueTask> assertFailAsync)
{
    var exception = await CatchExceptionAsync(attempt).ConfigureAwait(false);
    
    if (exception is not null)
    {
        await assertFailAsync(GetNotExpectedExceptionMessage(exception))
            .ConfigureAwait(false);
    }
}

// Sync wrapper (delegates to async)
public static void DoesNotThrow(Action attempt, Action<string> assertFail)
{
    ThreadSafeSyncAssertion(DoesNotThrowAsync(() =>
    {
        attempt();
        return Task.CompletedTask;
    },
    msg =>
    {
        assertFail(msg);
        return new ValueTask();
    }));
}
```

**Performance Characteristics**

| Operation | Allocations | Overhead |
|-----------|-------------|----------|
| Async assertions (success) | 0 bytes | ~0 ns |
| Sync wrappers | 0 bytes | ~5 ns |

---

### Framework-Agnostic Assertions with Delegate Injection

Portamical assertions use **Command Pattern** - framework-specific logic is injected as delegates:

```csharp
// xUnit
// All required delegates are provided directly by the test framework
PortamicalAssert.ThrowsDetails(
    attempt: () => Sut.Method(null),
    expected: new ArgumentNullException("paramName"),
    catchException: Record.Exception,
    assertIsType: Assert.IsType,
    assertEquality: Assert.Equal,
    assertFail: Assert.Fail);

// MSTest
// Portamical supplies the missing delegates through helper methods
PortamicalAssert.ThrowsDetails(
    attempt: () => Sut.Method(null),
    expected: new ArgumentNullException("paramName"),
    catchException: CatchException,           // Portamical helper for framework‑agnostic exception capture
    assertIsType: IsTypeOf,                   // MSTest adapter for exact type checking
    assertEquality: AssertEquality<string>(), // Factory for an Assert.AreEqual-compatible delegate
    assertFail: Assert.Fail);
```

**Benefits:**
- Zero coupling to specific test frameworks
- Same assertion API across all frameworks
- Framework adapters provide simplified convenience methods

---

### Native Framework Adapters

Each framework adapter is a thin layer (typically <350 lines of code):

| Adapter | Complexity | Lines of Code | Key Integration |
|---------|------------|---------------|-----------------|
| **MSTest** | Simple | ~150 | `PortamicalDataAttribute` decorates `DynamicDataAttribute` with `DynamicDataDisplayName` |
| **xUnit v2** | Moderate | ~180 | `TestDataProvider<T> : TheoryData<T>` with Portamical population |
| **NUnit** | Moderate | ~190 | `TestCaseTestData : TestCaseData` with `.SetDescription()`, `.SetName()`, `.Returns()` |
| **TUnit** | Complex | ~300 | `PortamicalDataAttribute<T> : DataSourceGeneratorAttribute<T>` (sync) and `PortamicalAsyncDataAttribute<T> : AsyncDataSourceGeneratorAttribute<T>` (async) |
| **xUnit v3** | Complex | ~250 | Implements `ITheoryTestDataRow`, wraps in `TheoryTestData<T>` |

**Example (TUnit - Async-First):**
```csharp
[Test, PortamicalData(() => TestDataSource.GetArgs())]
public async Task Test(TestData<int> testData)
{
    // Async-first assertions with zero-allocation success paths
    await PortamicalAssert.DoesNotThrow(() => Sut.Method(testData.Arg1));
}
```

**Example (MSTest):**
```csharp
[TestMethod, PortamicalData(nameof(Args))]
public void Test(TestData<int> testData)
{
    // Automatic display name: "Test(testData: definition => result)"
}
```

---

## Core Innovation: Identity-Driven Test Cases

At the heart of Portamical is the concept of **test case identity**. Every test data instance implements `INamedCase` and exposes a canonical `TestCaseName`:

```
"<definition> => <result>"
```

**Real-World Examples**

```csharp
"Valid name and dateOfBirth is equal with the current day => creates BirthDay instance"
"name is null => throws ArgumentNullException"
"other is null => returns -1"
```

**What Identity Enables**

#### Self-Documenting Test Output

**Test runners display:**
```
✓ Validate_validInput_returnsTrue(testData: input is a valid email => validates successfully)
✓ Validate_validInput_returnsTrue(testData: input is a valid name => validates successfully)
```

**Instead of:**
```
✓ Validate_validInput_returnsTrue("user@example.com")
✓ Validate_validInput_returnsTrue("John Doe")
```

#### Value-Based Equality

```csharp
public static IEqualityComparer<INamedCase> Comparer { get; } =
    new NamedCaseEqualityComparer();

public bool Equals(INamedCase? x, INamedCase? y)
    => StringComparer.Ordinal.Equals(x?.TestCaseName, y?.TestCaseName);
```

Two test data instances are equal if their `TestCaseName` properties match, regardless of object reference.

---

#### Automatic Deduplication

```csharp
// Built into all converters
private readonly HashSet<INamedCase> _namedCases = new(NamedCase.Comparer);

public override void Add(ITestData testData)
{
    if (_namedCases.Add(testData))  // Identity-based uniqueness
    {
        base.Add(testData);
    }
}
```

**Before Portamical:**
```csharp
// Manual duplicate detection required
var testCases = new List<TestData>();
foreach (var data in source)
{
    if (!testCases.Any(x => x.Input == data.Input && x.Expected == data.Expected))
    {
        testCases.Add(data);
    }
}
```

**With Portamical:**
```csharp
// Automatic - just convert
var testCases = dataSource.GetArgs().ToDistinctReadOnly();
```

#### Cross-Framework Consistency

The same `TestCaseName` appears in xUnit, MSTest, NUnit, and TUnit test explorers, enabling:
- Traceability from requirement → test data → execution
- Consistent reporting across CI/CD pipelines
- Easy identification of failing scenarios

---

## When to Use vs. When Not to Use

### Use Portamical When

- **Multi-framework projects** - Testing the same logic across xUnit, MSTest, NUnit, or TUnit
- **Large test suites** - 100+ parameterized test cases requiring organization and maintenance
- **Complex test data** - Multiple arguments (up to 9) with different types
- **Exception testing** - Need to validate exception type, message, and properties consistently
- **Return-value testing** - Explicit expected outcomes with value-type constraints
- **Cross-team consistency** - Standardizing test data modeling across teams or organizations
- **Async testing** - Modern async/await patterns with zero-allocation assertions
- **Self-documenting tests** - Requirement for human-readable test names in test explorers and CI/CD reports
- **Test data reusability** - Same test scenarios used across multiple test classes or projects
- **Deduplication requirements** - Need to eliminate duplicate test cases automatically
- **Type safety is critical** - Compile-time guarantees prevent runtime casting errors
- **Framework migration planned** - Anticipating future switch between test frameworks

### Consider Alternatives When

- **Simple inline data** - 1-3 test cases with primitive arguments
  ```csharp
  [InlineData(1, 2, 3)]  // Simple enough - no abstraction needed
  [InlineData(5, 7, 12)]
  ```
- **Single framework** - No plans to port tests or support multiple frameworks  
- **Learning curve concerns** - Team unfamiliar with layered architecture patterns  
- **Minimal test data** - Only a handful of test methods with simple inputs  

---

## Tradeoffs and Considerations

### Learning Curve

**Initial Investment:**
- Understanding four-layer model (Identity → Core → Specialization → DTOs)
- Grasping Strategy Pattern (`ArgsCode` + `PropsCode`)
- Learning factory method conventions
- Familiarizing with delegate injection pattern

**Long-Term Payoff:**
- Consistent patterns across all test data
- Reduced boilerplate
- Fewer bugs from manual test data management
- Easier onboarding (self-documenting code)

---

### Arity Limit

**Limitation:** Maximum 9 arguments per test data instance

**Rationale:**
- T4 templates generate 27 classes (9 general + 9 returns + 9 throws)
- Balance between flexibility and maintainability
- Most tests use 1-4 arguments

**Workaround:**
```csharp
// For >9 arguments, use a parameter object
public record ComplexInput(int A, int B, int C, ...);

yield return CreateTestData(
    definition: "complex scenario",
    result: "succeeds",
    arg1: new ComplexInput(...));
```

---

### Performance Overhead

**Cost:**
- Identity comparison: ~2 CPU cycles (string comparison)
- Deduplication: ~5 CPU cycles per item (HashSet operations)
- Conversion: ~10-50 CPU cycles depending on strategy

**Optimization:**
- Hot path methods use `AggressiveInlining`
- Zero allocation on success paths
- Lazy enumeration avoids upfront costs

**Real-World Impact:**
Creating 1000 test data objects: ~10 microseconds total overhead (negligible).

---

### Framework Integration Notes

**Portamical adapters integrate with framework-specific types:**

| Framework | Integration Pattern | Details |
|-----------|-------------------|---------|
| **xUnit v3** | Implements interface | Custom types implement `ITheoryTestDataRow`, wrap in `TheoryTestData<T>` |
| **NUnit** | Extends base class | `TestCaseTestData : TestCaseData`, configures with `.SetDescription()`, `.SetName()`, `.Returns()` |
| **MSTest** | Decorates attribute | `PortamicalDataAttribute` wraps `DynamicDataAttribute`, enhances `DynamicDataDisplayName` |
| **xUnit v2** | Extends data container | `TestDataProvider<T> : TheoryData<T>` with Portamical-specific population |
| **TUnit** | Extends attributes | `PortamicalDataAttribute<T> : DataSourceGeneratorAttribute<T>` (sync) and `PortamicalAsyncDataAttribute<T> : AsyncDataSourceGeneratorAttribute<T>` (async) |

**This is intentional architecture:**
- Adapters translate Portamical's domain model into framework-native types and patterns
- Enables rich framework features (NUnit's `Returns()`, MSTest's `DynamicDataDisplayName`, TUnit's async data sources)
- Keeps core (`Portamical.Core`) framework-agnostic with zero dependencies
- You get both portability (core) and native integration (adapters)

**What this means:**
- Portamical's value is portability + identity, not feature access alone
- Test data source is portable (write once)
- Framework features are fully accessible (via adapters)
- No vendor lock-in at the data model level
- Switching frameworks requires changing adapter package, not test data

---

## Summary

Portamical solves the **test data fragmentation problem** in .NET by providing:

1. **Identity-driven model** - Deterministic test case names for deduplication and traceability
2. **Framework portability** - Write once, run on xUnit, MSTest, NUnit, TUnit
3. **Strong typing** - Compile-time safety with generic DTOs (up to 9 arguments)
4. **Async-first architecture** - Modern .NET patterns with zero-allocation `ValueTask`
5. **Layered design** - Clean separation of concerns following Onion/Hexagonal Architecture
6. **T4 code generation** - Single source of truth for type-safe factories
7. **Strategy pattern** - Flexible data materialization (Instance vs Properties)
8. **Native adapters** - Thin integration layers for each framework

**Best for:**
- Multi-framework projects
- Large test suites (100+ cases)
- Complex test data scenarios
- Teams valuing consistency and maintainability

**Consider alternatives for:**
- Simple inline data (1-3 primitive cases)
- Single-framework projects
- Teams unfamiliar with architectural patterns

---

**Next:** [Quick Start](./Quick-Start) - Install Portamical and create your first test data

---