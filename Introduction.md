# Introduction

## Portamical Ecosystem

Portamical is a modular .NET library ecosystem that provides a **universal test data model** consumed by adapters for every major .NET test framework. The ecosystem consists of:

- **Portamical.Core** — Framework-agnostic data model, identity system, factories, validation, and strategy enums
- **Portamical** — Shared converters, assertions, and test base classes used by all adapters
- **Portamical.MSTest** — MSTest 4 adapter (DynamicData integration)
- **Portamical.NUnit** — NUnit 4 adapter (TestCaseSource integration)
- **Portamical.xUnit_v3** — xUnit v3 adapter (TheoryData / ITheoryDataRow integration)
- **Portamical.xUnit** — xUnit v2 legacy adapter

---

## The Problem It Solves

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

## Core Innovation: Identity-Driven Test Cases

Every test data object in Portamical has a **deterministic identity** derived from its `TestCaseName` property:

```
"adding two positive numbers => returns their sum"
 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
 definition                    result prefix + result
```

This identity enables:

1. **Automatic Deduplication** — Duplicate test cases with the same `TestCaseName` are filtered at collection-conversion time via `INamedCase` equality
2. **Self-Documenting Tests** — Test Explorer shows `"TestAdd - adding two positive numbers => returns 5"` instead of `"TestAdd(2, 3)"`
3. **Cross-Framework Portability** — The identity is framework-agnostic; adapters map it to each framework's display name mechanism

---

## When to Use vs. When Not to Use

### Key Features

- ✅ **Multi-framework support** — One data source feeds MSTest, NUnit, xUnit v2, and xUnit v3
- ✅ **Strong typing** — Generic `TestData<T1, ..., T9>` with up to 9 type parameters
- ✅ **Semantic specialization** — `TestDataReturns<TStruct>` for return values, `TestDataThrows<TException>` for exceptions
- ✅ **Thread safety** — Stateless `TestBase`, `init`-only properties, no shared mutable state
- ✅ **T4 code generation** — Change `MaxArity` once, regenerate all generic overloads
- ✅ **Pattern matching** — `IReturns` / `IThrows` marker interfaces enable `is`/`switch` discrimination
- ✅ **Zero test-runtime dependencies** — Core has no external NuGet dependencies

### Tradeoffs and Considerations

- ⚠️ **Learning curve** — The layered architecture requires understanding Identity → TestData → Patterns → Strategy
- ⚠️ **.NET 10 only** — Targets `net10.0`; not usable on older runtimes
- ⚠️ **Indirection cost** — Adapter layers add a small abstraction tax vs. framework-native data
- ⚠️ **Not for trivial tests** — If you have 2-3 inline test cases, `[InlineData]` is simpler
- ⚠️ **T4 tooling** — Requires Visual Studio or `dotnet-t4` CLI for regeneration

**Use Portamical when:**
- You maintain a shared test data library consumed by multiple test projects
- You need to switch or support multiple test frameworks simultaneously
- You want self-documenting, deduplicated test cases at scale
- You have parameterized tests with 3+ arguments or complex expected results

**Don't use Portamical when:**
- You have a single small test project with a few inline cases
- You never plan to switch test frameworks
- You're on .NET < 10