# AGENTS.md

This file provides guidance to coding agents working in this repository.

## Project Overview

Inject.NET is a high-performance Dependency Injection library that leverages C# source generators to register types at compile time. By knowing types and scopes upfront, it optimizes creation and retrieval, removing unnecessary function resolutions and making injection significantly faster.

## Project Structure

- **Inject.NET** - Core library (targets .NET 8.0, 9.0, and 10.0)
  - `Attributes/` - All DI attributes (`[ServiceProvider]`, `[Singleton]`, `[Scoped]`, `[Transient]`, `[WithTenant]`, decorators, etc.)
  - `Types.cs`, `ThrowHelpers.cs`, `Pools.cs` - Runtime utilities

- **Inject.NET.SourceGenerator** - Roslyn incremental source generator
  - `DependenciesSourceGenerator.cs` - Main entry point, implements `IIncrementalGenerator`
  - `Writers/` - Code generation for different provider types (ServiceProvider, Scope, Tenant, etc.)
  - `Models/` - Internal models representing services and their dependencies
  - Helpers: `TypeCollector`, `DependencyDictionary`, `DecoratorDictionary`, etc.

- **Inject.NET.Tests** - Integration/runtime tests
  - Uses TUnit framework with async/await patterns
  - Tests cover: singletons, scoped, transient, decorators, generics, tenancy, circular dependencies
  - `EmitCompilerGeneratedFiles` enabled - outputs to `SourceGeneratedViewer/` for inspection

- **Inject.NET.SourceGenerator.Tests** - Generator unit tests
  - Uses Verify snapshot testing with `.verified.txt` files
  - `TestsBase<TGenerator>` - Base class that drives the generator and compares output

- **Inject.NET.SourceGenerator.Sample** - Sample code for generator tests

- **Inject.NET.Pipeline** - Additional utilities (purpose TBD)

- **Benchmarks** - BenchmarkDotNet comparisons with other DI containers (Autofac, DryIoc, MS.DI, etc.)

## Development Commands

### Build
```bash
dotnet build
```

### Run Tests
```bash
# Run all tests
dotnet test

# Run specific test project
dotnet test Inject.NET.Tests/Inject.NET.Tests.csproj
dotnet test Inject.NET.SourceGenerator.Tests/Inject.NET.SourceGenerator.Tests.csproj

# Run with specific filter (TUnit framework)
dotnet test --filter "FullyQualifiedName~TestClassName"

# Run a single test by full method name
dotnet test --filter "FullyQualifiedName~Inject.NET.Tests.Singletons.SameInstanceWhenResolvingMultipleTimes_FromSameScope"
```

### Benchmarks
```bash
cd Benchmarks
dotnet run -c Release
```

### Working with Source Generators

- **Important**: You must rebuild the Inject.NET.SourceGenerator project to see generated code changes in the IDE
- Generated code is output to `SourceGeneratedViewer` folder in test projects
- Use snapshot testing with Verify for source generator tests
- Debug source generators using the launch profile in `Inject.NET.SourceGenerator/Properties/launchSettings.json`

## Key Patterns

### Service Registration
Services are registered using attributes:
- `[ServiceProvider]` - Marks a class as a service provider
- `[Singleton]`, `[Scoped]`, `[Transient]` - Define service lifetimes (supports generic and non-generic forms)
- `[WithTenant]` - Enables multi-tenancy support
- `[Decorator]`, `[SingletonDecorator]`, `[ScopedDecorator]`, `[TransientDecorator]` - Apply decorator pattern to services
- `[ServiceKey]` - Register keyed services for disambiguation

### Advanced Features
- **Open Generics**: Services can be registered as open generic types (e.g., `IRepository<>` implemented by `Repository<>`)
- **Decorators**: Multiple decorators can wrap services with configurable order via the `Order` property
- **Multi-Tenancy**: Tenant-specific service instances with `[WithTenant<T>]` and optional overriding types
- **Keyed Services**: Multiple implementations of same interface distinguished by keys

### Source Generator Flow
1. Generator identifies classes marked with `[ServiceProvider]`
2. Collects all dependencies and their lifetimes
3. Generates optimized service provider code at compile time
4. Code includes proper disposal patterns and circular dependency detection

### Testing Approach
- Integration tests verify runtime behavior
- Source generator tests use Verify for snapshot testing of generated code
- Test files follow pattern: `TestName.verified.txt` for expected output

## Important Notes

- Core library (Inject.NET) targets .NET 8.0, 9.0, and 10.0
- Test projects and samples use .NET 9.0 with C# preview features
- TUnit is the test framework (not xUnit/NUnit)
- Source generators require rebuilding the Inject.NET.SourceGenerator project to see changes
- Verify snapshot tests auto-generate `.verified.txt` files - these are committed to source control
- When snapshot tests fail, review the `.received.txt` files to see actual vs expected output

## Pull request reviews

- Changes that only edit documentation (including agent instructions and skills), code comments, or both can be pushed straight to `main` without a PR or review cycle. If the `main` ruleset rejects the push, open a PR instead; do not change the ruleset. Read the full diff first: every changed line must be documentation text or a comment. Comments that tools act on (such as `// @ts-ignore` or `// ReSharper disable`), docs-site code, configuration and dependencies, and workflow files are not included. Run the checks that cover the changed files first (for example the docs build, or a compile for XML doc comments), rebase on the latest `origin/main`, and never force-push. A change that also touches anything else goes through a PR.
- Resolve each PR review thread, whether a human or a bot opened it, as soon as you have dispositioned it: the fix is pushed to the PR head and your reply names the commit, or your reply pushes back on the finding with evidence. Leave a thread open only while it has no disposition. If the reviewer replies after your disposition, unresolve the thread and handle the reply.

## Autonomous self-improvement

Treat every problem you notice as work to act on, whether you find it while testing, developing, reading code, reviewing, or doing anything else. Examples include bugs, flaky or failing tests, incorrect docs, misleading comments, broken tooling, and gaps in these instructions.

- If the fix is trivial and low-risk, fix it as part of the current work and mention it in the PR description.
- If the fix is out of scope for the current work, raise a GitHub issue at the point you discover it so it can be fixed later. Include what you saw, where you saw it (file and line, command, or CI run), how to reproduce it, and the expected behavior. Search existing issues first, and add to a matching issue instead of opening a duplicate. Write it as [Writing issues](#writing-issues) describes.
- Do not ignore a problem because it existed before your change or is unrelated to it.

### Writing issues

Every issue must be understood by a reader who has never seen Inject.NET, from its title and first paragraph alone. This matters most in another project's repository: its maintainers do not know our code, terms or constraints, and an issue they cannot follow gets ignored or closed.

- **Title:** the observed problem or the requested capability in that project's own API terms, for example "`BasicPublishAsync` rejects `ReadOnlyMemory<byte>` header values". No Inject.NET names or shorthand.
- **Summary first:** open with two or three plain sentences: what happens, what you expected, and why a user of that project would care. Details come after.
- **Their vocabulary, not ours:** do not use Inject.NET's internal type, component or decision names, or our own targets and budgets; say what the code does instead. Use the project's issue template when it has one.
- **Short sections:** Summary, Reproduction, Expected and actual, Environment (exact versions); for a feature, Proposal instead of Expected and actual. The reproduction is minimal and self-contained, never needs Inject.NET, and source links are pinned to the tag you checked.
- **One ask, stated once:** one problem per issue. End with a direct question or request, not a menu of options.
- **Cut what the maintainer does not need to act:** investigation narrative, hedging, our workarounds, local paths, worktree names, internal CI details. Mention Inject.NET once, at the end, with a link to the tracking issue.
- **Check before filing:** search the project's open and closed issues, and its `main` branch and unreleased release notes, not only the version we use.
- **Reread as the maintainer:** could they tell within 30 seconds what is wrong and what you are asking? If a maintainer says an issue is unclear, rewrite the body in place, then reply with a short plain summary.
