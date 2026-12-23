[← Errors as Values vs. Exceptions](../README.md) | [Next (optional): Logical Proofs →](05-Logical-Proofs.md)

# Strategies in C#

| Strategy | Use it when | Caller learns why it failed? |
| --- | --- | --- |
| [1. Throw and catch](#1-throw-and-catch) | It's a bug, or distant code should respond | Yes |
| [2. `Try` method](#2-try-method) | Failure is common and the reason is obvious | No |
| [3. Nullable return](#3-nullable-return) | "Nothing there" is a normal answer | No |
| [4. Result type](#4-return-a-result-type) | The caller should respond differently to each failure | Yes |
| [5. Chained results](#5-chain-results) | Several steps can fail in a row | Yes |

## 1. Throw and catch

```csharp
static int ParsePort(string text)
{
    if (!int.TryParse(text, out int port))
        throw new FormatException($"'{text}' is not a number");
    if (port is < 1 or > 65535)
        throw new FormatException($"{port} is not between 1 and 65535");
    return port;
}
```

```csharp
try
{
    Console.WriteLine($"Listening on {ParsePort("99999")}");
}
catch (FormatException ex)
{
    Console.WriteLine($"Invalid port: {ex.Message}");
}
// Invalid port: 99999 is not between 1 and 65535
```

Catch the most specific type you can, and only where you can respond. `catch (Exception)` also catches bugs, so keep it for the outermost level, where you log and stop.

**Add context** by wrapping the original as an **inner exception**, so that no detail is lost:

```csharp
catch (FormatException ex)
{
    throw new InvalidOperationException($"Bad port in {path}", ex);
}
```

**Rethrow with `throw;`**, not `throw ex;`:

```csharp
catch (FormatException ex)
{
    Log(ex);
    throw;      // keeps the original stack trace
    // throw ex;   resets the stack trace to this line
}
```

## 2. `Try` method

The standard .NET pattern: return `bool` for success, and hand back the value through an `out` parameter. `int.TryParse` and `Dictionary.TryGetValue` work this way.

```csharp
static bool TryParsePort(string text, out int port) =>
    int.TryParse(text, out port) && port is >= 1 and <= 65535;
```

```csharp
if (TryParsePort("8080", out int port))
    Console.WriteLine($"Listening on {port}");   // Listening on 8080
else
    Console.WriteLine("Invalid port");
```

It is fast and familiar, but it doesn't say *why* it failed, and `async` methods can't have `out` parameters.

## 3. Nullable return

When the only "failure" is absence, return `null` and say so in the type with `?`.

```csharp
static int? FindPort(Dictionary<string, int> ports, string service) =>
    ports.TryGetValue(service, out int port) ? port : null;
```

```csharp
var ports = new Dictionary<string, int> { ["http"] = 80 };
int port = FindPort(ports, "admin") ?? 9000;
Console.WriteLine(port);   // 9000
```

Don't use `null` for "something went wrong". The caller can't tell a missing record from a failed query.

## 4. Return a result type

A C# **union** is a value that is exactly one of a fixed list of types, much like Rust's `enum`. Give each outcome its own type:

```csharp
public sealed record Port(int Value);
public sealed record NotANumber(string Text);
public sealed record OutOfRange(int Value);

public union PortResult(Port, NotANumber, OutOfRange);
```

Each case converts to the union automatically, so you can return it directly:

```csharp
static PortResult ParsePort(string text)
{
    if (!int.TryParse(text, out int port))
        return new NotANumber(text);
    if (port is < 1 or > 65535)
        return new OutOfRange(port);
    return new Port(port);
}
```

```csharp
string message = ParsePort("99999") switch
{
    Port p       => $"Listening on {p.Value}",
    NotANumber e => $"'{e.Text}' is not a number",
    OutOfRange e => $"{e.Value} is not between 1 and 65535",
};
Console.WriteLine(message);   // 99999 is not between 1 and 65535
```

This `switch` is **exhaustive**: it covers every case. Remove one, or add a new case to the union later, and the compiler gives warning CS8509. Leave out a catch-all `_` arm, because it would silence that warning.

Two gaps to know about:

- **C# lets you ignore a result.** By default, there is no warning here:

  ```csharp
  ParsePort("oops");   // compiles, and the error is lost
  ```

- **A union can be empty.** `default(PortResult)`, including an unset array element, holds `null` and makes the `switch` above throw. Add a `null` arm if that can happen.

> Unions need C# 15 and .NET 11. On older versions, use an abstract base record with one sealed record per case. The pattern matching looks the same, but the compiler can't tell that the list is complete.

## 5. Chain results

When several steps can fail, a reusable result type saves defining a union for each method:

```csharp
public sealed record Ok<T>(T Value);
public sealed record Error(string Message);

public union Result<T>(Ok<T>, Error);
```

These two steps can each fail:

```csharp
static Result<int> ParsePort(string text) =>
    int.TryParse(text, out int port) && port is >= 1 and <= 65535
        ? new Ok<int>(port)
        : new Error($"'{text}' is not a valid port");

static Result<int> RequireUnprivileged(int port) =>
    port >= 1024
        ? new Ok<int>(port)
        : new Error($"Port {port} needs admin rights");
```

**Propagating by hand** is explicit, like Go:

```csharp
static Result<int> ParseUserPort(string text) => ParsePort(text) switch
{
    Ok<int> ok  => RequireUnprivileged(ok.Value),
    Error error => error,   // pass the failure up unchanged
};
```

**Propagating with a helper** is closer to Rust's `?`. Every step repeats the same `switch`, so move it into the union:

```csharp
public union Result<T>(Ok<T>, Error)
{
    public Result<TNext> Then<TNext>(Func<T, Result<TNext>> next) => this switch
    {
        Ok<T> ok    => next(ok.Value),
        Error error => error,
        null        => throw new InvalidOperationException("Result was never set"),
    };
}
```

```csharp
Result<int> result = ParsePort(text).Then(RequireUnprivileged);
```

| `text` | `ParsePort` | `RequireUnprivileged` | `result` |
| --- | --- | --- | --- |
| `"8080"` | Ok 8080 | Ok 8080 | Ok 8080 |
| `"80"` | Ok 80 | Error | Port 80 needs admin rights |
| `"abc"` | Error | *skipped* | 'abc' is not a valid port |

Picture two parallel tracks: the first error switches you to the error track, and the remaining steps are passed by. This style is often called **railway-oriented programming**. In functional programming, `Then` is known as **bind**.

`Then` suits a straight line of steps. When a step needs several earlier values, the lambdas start to nest, and exceptions or a plain `switch` read better.

## Converting between the two

.NET libraries throw, so code that uses results needs a **boundary**: a place where one style becomes the other.

**Exception to value.** Catch only the failures you expect. Everything else, including bugs and cancellation (`OperationCanceledException`), should keep going up.

```csharp
static Result<string> ReadSetting(string path)
{
    try
    {
        return new Ok<string>(File.ReadAllText(path));
    }
    catch (Exception ex) when (ex is IOException or UnauthorizedAccessException)
    {
        return new Error($"Cannot read {path}: {ex.Message}");
    }
}
```

**Value to exception.** Do this when the program can't continue, such as at startup:

```csharp
int port = ReadSetting("port.txt").Then(ParsePort) switch
{
    Ok<int> ok  => ok.Value,
    Error error => throw new InvalidOperationException(error.Message),
};
```

## A sensible default

1. Throw for bugs and for failures that only distant code can handle.
2. Offer a `Try` method or a nullable return when failure is common and needs no explanation.
3. Use a result type when callers need to respond to specific failures.
4. Don't wrap everything in `Result<T>`. If every caller just passes the error up, an exception does that job with less code.

## Sources

- [Best practices for exceptions](https://learn.microsoft.com/dotnet/standard/exceptions/best-practices-for-exceptions)
- [Exceptions and performance](https://learn.microsoft.com/dotnet/standard/design-guidelines/exceptions-and-performance)
- [Union types](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/union)
