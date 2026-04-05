# Portamical Ecosystem

Portamical is a modular .NET library ecosystem that provides a **universal test data model** consumed by adapters for every major .NET test framework. The ecosystem consists of:

- **Portamical.Core** - Framework-agnostic data model, identity system, factories, validation, and strategy enums
- **Portamical** - Shared converters, assertions, and test base classes used by all adapters
- **Portamical.MSTest** - MSTest 4 adapter (DynamicData integration)
- **Portamical.NUnit** - NUnit 4 adapter (TestCaseData / TestCaseSource integration)
- **Portamical.xUnit** - xUnit v2 legacy adapter (MemberData integration)
- **Portamical.xUnit_v3** - xUnit v3 adapter (TheoryData / ITheoryDataRow / MemberData integration)

![Portamical_Namespaces_Hierarchy](https://raw.githubusercontent.com/CsabaDu/Portamical/refs/heads/master/_Images/Portamical_Namespaces_Hierarchy.svg)

---

# The Problem It Solves

| Traditional Approach | Portamical Approach |
|---------------------|---------------------|
| 🔴 Duplicate test data per framework | ✅ Write once, consume everywhere |
| 🔴 Fragile `object[]` arrays | ✅ Strongly typed generics (up to 9 args) |
| 🔴 Cryptic test names in runners | ✅ Human-readable `"definition => result"` |
| 🔴 Duplicate test cases slip through | ✅ Built-in identity-based deduplication |
| 🔴 Exception assertions differ by framework | ✅ Unified `PortamicalAssert` with delegate injection |
| 🔴 Boilerplate test data setup | ✅ `TestDataFactory` with fluent creation |
| 🔴 Mutable test state causes race conditions | ✅ `init`-only properties throughout |

---

# Key Features

## **Identity-Driven Test Cases (Core Innovation)**

- **Self-documenting, human-readable test names**
```test
"definition => result"
```

- **Equality by Name**
```csharp
testData1.Equals(testData2)  // true if TestCaseName matches
```

- **Automatic Deduplication**  
```csharp
var set = new HashSet<INamedCase>(NamedCase.Comparer);
set.Add(testData1);  // Added
set.Add(testData1);  // Ignored (duplicate)
```

- **Test Runner Integration**
```
✅ Validate_validInput_passes(input is valid email => validates successfully)
```

---

## **Immutability and thread safety**

- **Strongly-typed test data** with IntelliSense support

Generic `TestData<T1, ..., T9>` up to 9 generic arguments with compile-time safety:

```csharp
TestData<int>                                  // 1 arg
TestData<int, string>                          // 2 args
TestData<int, string, DateTime>                // 3 args
// ... up to TestData<T1, T2, T3, T4, T5, T6, T7, T8, T9>
```

- **No shared mutable state**:
  - `init`-only properties
  - Stateless `TestBase`

---

## **Framework-Agnostic Core**  

- **Zero dependencies** on test frameworks:  
```csharp
// Define once in Portamical.Core
public static IEnumerable<TestData<int, int>> AddCases()
{
    yield return CreateTestData(
        definition: "adding positives",
        result: "returns sum",
        arg1: 2, arg2: 3);
}
```

---

## **Multi-framework support**

- **Consume everywhere:** - cross-framework test data portability (switching between MSTest, NUnit, xUnit v2, and xUnit v3)
```csharp
// xUnit v3
[Theory, PortamicalData(nameof(Args))]
public void Test(TestData<int, int> testData) { ... }

// MSTest
[TestMethod, PortamicalData(nameof(Args))]
public void Test(TestData<int, int> testData) { ... }

// NUnit
[Test, PortamicalData(nameof(Args))]
public void Test(TestData<int, int> testData) { ... }
```

---

## **Semantic specialization**

- **Specialized types for result expectations:**
```csharp
TestData<T1, T2, T3>                // For general test purposes
TestDataReturns<TStruct, T1, T2>    // For methods returning values
TestDataThrows<TException, T1>      // For exception tests
```

- **Pattern Matching**:
```csharp
if (testData is IReturns returns) { ... }
```
![Portamical_Core_Markers_Choice](https://raw.githubusercontent.com/CsabaDu/Portamical/refs/heads/master/_Images/Portamical_Core_Markers_Choice.svg)

---

## **T4 code generation** - Change `MaxArity` once, regenerate all generic overloads
  - **Single source of truth** for arity configuration:
    ```csharp
    // Portamical.Core/T4/SharedHelpers.ttinclude
    const int MaxArity = 9;
    ```
  - **Regenerates**:
    - `TestDataFactory.generated.cs` - 27 factory methods (9 × 3 types)
    - `TestData.generated.cs` - 9 generic overloads
    - `TestDataReturns.generated.cs` - 9 generic overloads
    - `TestDataThrows.generated.cs` - 9 generic overloads

---

# When to Use vs. When Not to Use

## ⚠️ **Tradeoffs and Considerations**
  - **Learning curve** - The layered architecture requires understanding Identity → TestData → Patterns → Strategy
  - **.NET 10 only** - Targets `net10.0`; not usable on older runtimes
  - **Indirection cost** - Adapter layers add a small abstraction tax vs. framework-native data
  - **Not for trivial tests** - If you have 2-3 inline test cases, `[InlineData]` is simpler
  - **T4 tooling** - Requires Visual Studio or `dotnet-t4` CLI for regeneration

---

## ✅ **Use Portamical when:**
- You maintain a shared test data library consumed by multiple test projects
- You need to switch or support multiple test frameworks simultaneously
- You want self-documenting, deduplicated test cases at scale
- You have parameterized tests with 3+ arguments or complex expected results

---

## ❌ **Don't use Portamical when:**
- You have a single small test project with a few inline cases
- You never plan to switch test frameworks
- You're on .NET < 10

---