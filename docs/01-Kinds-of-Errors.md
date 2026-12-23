[← Errors as Values vs. Exceptions](../README.md) | [Next: Comparing the Approaches →](02-Comparing-the-Approaches.md)

# Kinds of Errors

"Error" covers several different things. Two questions sort them out: *when is it found?* and *can the program recover?*

## When is it found?

| Kind | Found | Example |
| --- | --- | --- |
| **Compile-time error** | While building. The program never runs | Assigning text to an `int` |
| **Runtime error** | While running, when an operation can't be completed | Parsing `"abc"` as a number |
| **Logic error** | Perhaps never. The program runs, but the answer is wrong | Checking the wrong limit |

```csharp
int a = "8080";              // compile-time: error CS0029, can't convert string to int
int b = int.Parse("abc");    // runtime: compiles, then throws FormatException
bool ok = port <= 65536;     // logic: compiles and runs, but the limit is 65535
```

The earlier an error is found, the cheaper it is to fix. A compile-time error costs seconds. A runtime error may only appear for one customer's input. A logic error gives no signal at all, so tests are the main defense. For critical code, [logical proofs](05-Logical-Proofs.md) can go further.

**Exceptions and error values both deal with runtime errors.** They don't replace the compiler or tests. A logic error reaches them only if some check notices it, such as a guard that throws on an impossible value.

## Can the program recover?

Runtime errors differ in what you can usefully do about them:

| Kind | Example | Sensible response |
| --- | --- | --- |
| **Expected failure** | Invalid input, record not found | Handle it near the call: ask again, use a default |
| **Environmental failure** | Network down, disk full | Retry, or report it from a higher level |
| **Bug** | Null argument, index out of range | Fix the code. Don't catch it and carry on as if nothing happened |
| **Fatal failure** | Stack overflow | None. In .NET the process ends, and `catch` can't stop it |

The first two are **recoverable**: the program is still in a good state, and something outside it went wrong. A bug is usually treated as **unrecoverable**: an assumption in the code was false, so continuing may do damage.

The category can depend on context. A missing file is expected when the user typed its name, but it is a bug if your own installer should have put it there. This is why a low-level function often can't decide for its caller.

## Moving errors earlier

This is the strongest argument for errors as values. The bad input still arrives at runtime, but *forgetting to handle it* can become a compile-time problem.

- With an exception, C# compiles happily when nobody catches it. You find out at runtime.
- With a [result type](04-Strategies-in-CSharp.md#4-return-a-result-type), the C# compiler warns when a `switch` misses a failure case.

C# reports a missed case as a warning (CS8509), not an error. To make it stop the build, add this to the project file:

```xml
<PropertyGroup>
  <WarningsAsErrors>$(WarningsAsErrors);CS8509</WarningsAsErrors>
</PropertyGroup>
```
