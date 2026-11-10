# CLAUDE-csharp.md — C# standards

C#-specific guidance for Claude Code, compiled from per-project CLAUDE.md files. Use alongside CLAUDE-general.md.

## Naming Conventions

- **PascalCase**: Public members, types, static fields
- **camelCase**: Private/protected fields, parameters
- **Interface prefix**: `I` (e.g., `IComponent`)
- **Category-instance prefix**: per CLAUDE-general.md — `SpawnerBurst`, not `BurstSpawner`.
- **Test method names** use `_` to separate distinct phrases — subject, case, expectation (`Sqrt_NegativeInput_Throws`) — and run together when there's only one phrase (`DoesTheThing`). The underscore is standing in for a namespace; it groups a file's tests by what they're about.

## Style

**Always use braces**: Always include `{}` for `if`, `else`, `for`, `foreach`, `while`, etc., even for single-line bodies.
```csharp
// Good
if (condition)
{
    return;
}

// Bad
if (condition) return;
if (condition)
    return;
```

**Avoid expression-bodied members (`=>`)**: Prefer block bodies with explicit `return` statements for methods and properties. Expression bodies obscure control flow.
```csharp
// Good
public int GetValue()
{
    return value;
}

// Bad
public int GetValue() => value;
```

**Usings**: Where implicit usings are disabled, all `using` directives must be explicit and alphabetized at the top of each file.

## Build Settings and Pitfalls

**Member hiding is a build error**: set `<WarningsAsErrors>CS0108;CS0114</WarningsAsErrors>` in each project. A member that meant to override but hides instead is a silent dispatch bug.

**Serialized coroutine/iterator state** (projects that save it): a local whose scope spans a `yield return` can be hoisted into the compiler-generated state machine and then gets serialized with it. Confine locals that must not be captured (component references, handles) to a bare `{ }` block that closes before the `yield`.

**`[ThreadStatic]` doesn't rescue global state** (see CLAUDE-general.md "Global mutable state belongs to no instance"): when one thread serves many instances over its life, thread-local is still cross-instance. It is for scratch buffers cleared on entry and abandoned before returning, never for carrying a value from one top-level call into the next.

## Default Parameters and Overloads

The deciding axis is the *nature of the parameter*, not the mechanism. A default parameter is the right tool for a conceptually optional thing; an overload is for a signature that is genuinely different, not "a default parameter wearing a funny hat."

- **A new parameter the function genuinely needs is mandatory.** Add it without a default and update the call sites. Don't reflexively give every new parameter a default value just to avoid touching callers — that's the main thing this rule exists to prevent.
- **A default value is for a *conceptually optional* parameter** — one with a principled "absent" value: a nullable callback or override (`Action onDone = null`, `Func<T, bool> filter = null`), or a natural identity like `double steepness = 1.0`. It is *not* for an arbitrary tuning constant that merely happens to suit most callers — something like `attemptsPerIteration = 30` should be mandatory or a named constant, not a default.
- **Overloads are for genuinely different signatures** — different parameter *types* or *shapes* that can't collapse into one signature (`Lerp(float …)` vs `Lerp(double …)`; `From(Vector2)` vs `From(float x, float y)`), or a meaningfully different operation. Do not write an overload pair whose only difference is that one omits a trailing optional argument — use a default parameter instead. (For example, `Sigmoid(x)` + `Sigmoid(x, steepness)` should collapse to one `Sigmoid(double x, double steepness = 1.0)` — the natural-identity case above.)
- **A behavior-switching bool may be a default-`false` parameter only when it's a rider on the same operation** — the result is the same kind of thing, the flag just tweaks a side aspect, and it's almost always off ("sweep, *and while you're at it* ignore platforms": `Sweep(…, bool ignorePlatforms = false)`). When the flag changes *what the function fundamentally means* — the question it answers — it shouldn't be a flag: make it a separate, differently-named function, or handle it at the call site. Name any split function category first, per Naming Conventions.
- **Hard exception**: compiler-attribute parameters (`[CallerFilePath]`, `[CallerLineNumber]`, `[CallerMemberName]`) must be default parameters — there is no overload form, so these don't count against the rule.

## Error Handling

Per CLAUDE-general.md, silent error handling is banned. In C# terms: an empty `catch` is a bug. If something fails, it must be reported via the project's logging facility or thrown.

## Testing (NUnit)

- **Fixtures compose; they don't inherit environments.** A heavy per-test environment (a world, a database, a session) is an `IDisposable` acquired with `using var` inside the tests that need it, not a fixture base class — a test that needs one takes one, and a test that doesn't, doesn't. A thin shared base for `[SetUp]` and the logged-errors-fail-the-test hook is fine.
- **Test namespaces don't shadow production ones.** Give test-tree namespace leaves a suffix (`Tests.PhysicsT`, not `Tests.Physics`): C#'s enclosing-namespace lookup means an unsuffixed `Tests.Physics` captures every reference to the production `Physics` namespace inside those files. Shared helpers live in the parent test namespace, which child namespaces see unqualified.
- **`[NonParallelizable]` goes on the method *and* the fixture** when a base class sets `[Parallelizable(ParallelScope.All)]` and the test touches process-global state: neither alone holds back every case, because a parameterized method's cases (`[TestCase]`, `[Values]`) sit in an implicit suite the method attribute doesn't reach ([nunit#3371](https://github.com/nunit/nunit/issues/3371)). Enforce it with a meta-test.
- **Checking what runs**: `dotnet test --list-tests | grep -E '^    ' | sort` gives the listing to diff (per CLAUDE-general.md). It includes `[Explicit]` cases, which the default run skips, so its count legitimately differs from the run's.

## Native Interop (projects with a native ABI boundary)

**Native code is for ABI interop only**: Native-language source (e.g. `native/*.c`) holds only what the C ABI forces — inline stubs that aren't directly P/Invoke-able, listener function-pointer structs, the per-handle state those listeners need to identify their target, one-shot handshake loops that dispatch those listeners (protocol completion, not policy), and lookups from ABI-exposed handles to stable opaque IDs. Everything else — algorithms, thresholds, accumulation, classification, formatting, logging, multi-call decision trees — lives in C# behind trampoline callbacks. Keep identifiers crossing the ABI as stable opaque values (e.g. wire-level names) rather than raw pointers, so consumer lifetime is decoupled from proxy lifetime.
