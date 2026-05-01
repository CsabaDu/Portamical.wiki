# Portamical
A Universal, Identity-Driven Test Data Modeling Framework for .NET

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-purple.svg)](https://dotnet.microsoft.com/)
[![Version](https://img.shields.io/badge/version-3.0.0-orange.svg)](https://github.com/CsabaDu/Portamical/releases)
[![C#](https://img.shields.io/badge/language-C%23-239120.svg)](https://docs.microsoft.com/dotnet/csharp/)

> **Write test data once. Run it on xUnit v2, xUnit v3, MSTest 4, NUnit 4 and TUnit - without rewriting tests or losing strong typing.**

Portamical is the **test data abstraction layer** missing from the .NET testing ecosystem. It treats test data as **first-class domain objects** with deterministic identity, enabling automatic deduplication, framework portability, and self-documenting test names.  It provides **async-first**, **framework-agnostic** assertion methods with delegate injection, complemented by **native framework adapters** that integrate seamlessly with xUnit, MSTest, NUnit, and TUnit.

---

## Table of Contents

### Getting Started  
- **[Introduction](./Introduction)** - Core concepts, problem statement, and when to use Portamical  
- **[Quick Start](./Quick-Start)** - Install, create test data, and run your first tests  

### Architecture & Design  
- **[Portamical Ecosystem](./Portamical-Ecosystem)** - Architecture overview, modules, and design patterns  
- **[Portamical.Core](./Portamical.Core)** - Four-layered test data model, factories, and T4 code generation  

### Framework Adapters  
- **[Portamical (Shared Module)](./Portamical-Shared)** - Converters, assertions, and base classes  
- **[Portamical.MSTest](./Portamical.MSTest)** - MSTest 4 integration  
- **[Portamical.NUnit](./Portamical.NUnit)** - NUnit 4 integration  
- **[Portamical.xUnit_v3](./Portamical.xUnit_v3)** - xUnit v3 integration  
- **[Portamical.xUnit](./Portamical.xUnit)** - xUnit v2 integration  
- **[Portamical.TUnit](./Portamical.TUnit)** - TUnit integration  

---

## Links

- **GitHub:** https://github.com/CsabaDu/Portamical
- **Documentation:** https://github.com/CsabaDu/Portamical/blob/master/README.md
- **Issues:** https://github.com/CsabaDu/Portamical/issues
- **NuGet:** https://www.nuget.org/packages/Portamical.Core
- **License:** [MIT](https://github.com/CsabaDu/Portamical/blob/master/LICENSE.txt)

---

**Key Features:**
- Identity-driven test data with automatic deduplication
- Strongly typed,  immutable generic DTOs (T4-generated, up to 9 arguments)
- Framework-agnostic design
- Async-first architecture with zero-allocation `ValueTask`
- Test-framework native adapters (xUnit, MSTest, NUnit, TUnit)

See [Changelog](https://github.com/CsabaDu/Portamical/blob/master/README.md#changelog) for version history.

---

## Project Lineage

`Portamical` is the **continuation and successor** of `CsabaDu.DynamicTestData` and `CsabaDu.DynamicTestData.Light` (both MIT-licensed, now legacy/unsupported).

---

**Made by [CsabaDu](https://github.com/CsabaDu)**

*Portamical: Test data as a domain, not an afterthought.*

---
