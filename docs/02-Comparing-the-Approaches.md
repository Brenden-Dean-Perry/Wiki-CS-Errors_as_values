[← Errors as Values vs. Exceptions](../README.md) | [Next: Go and Rust →](03-Go-and-Rust.md)

# Comparing the Approaches

Suppose `Main` calls `LoadConfig`, which calls `ParsePort`, and `ParsePort` receives `"abc"`.

## How exceptions travel

1. `ParsePort` throws. Its remaining lines don't run.
2. The runtime looks for a matching `catch` in `ParsePort`, then `LoadConfig`, then `Main`. This is the **call stack**: the chain of calls currently in progress.
3. `Main` has a matching `catch`. The runtime leaves `ParsePort` and `LoadConfig`, running their `finally` blocks on the way out. This is called **stack unwinding**.
4. The `catch` block in `Main` runs. If no method had one, the program would crash.

`LoadConfig` contains no error-handling code. That is both the main benefit and the main risk: the author of `LoadConfig` may never realize it can be cut short.

## How error values travel

1. `ParsePort` returns an error value. This is an ordinary `return`.
2. `LoadConfig` receives it and is expected to do something: handle it, or return it to `Main`.
3. `Main` receives it and handles it.

Passing an error up is called **propagation**. It is automatic with exceptions and explicit with values.

## Exceptions: pros and cons

| Pros | Cons |
| --- | --- |
| The main logic stays uncluttered | The signature doesn't show what can fail |
| An unhandled failure is loud: it crashes instead of continuing with bad data | Any call might exit the method, which makes the flow harder to follow |
| Only the code that can respond needs handling code | A broad `catch` can hide real bugs |
| Carries a **stack trace**, the list of calls that led to the failure | Throwing is slow compared with returning |
| Works where there is no return value, such as constructors | Half-finished work must be undone with `finally`, `using`, or a rollback |

## Errors as values: pros and cons

| Pros | Cons |
| --- | --- |
| Failure is visible in the signature | Every level must handle or pass on the error |
| The compiler can check that cases are handled, if the language supports it | Without language support, propagation is repetitive |
| Control flow is ordinary `if`, `switch`, and `return` | In some languages an error can be silently ignored |
| Cheap, so it suits failures that happen often | Usually no stack trace, so you must add context yourself |
| Errors can be stored, combined, or collected, such as listing every invalid form field | Return types spread: when a method becomes fallible, its callers change too |

## Two common misunderstandings

**"Exceptions are slow, so avoid them."** Only *throwing* is slow. A `try` block that doesn't throw costs almost nothing. In a small .NET 11 test, a throw and catch took roughly 1,500 to 3,000 ns, against 70 to 200 ns for returning an error value. Results vary by machine, but the gap is large. That matters in a loop over a million bad rows. It doesn't matter for a lost database connection.

**"Errors as values can't be ignored."** That depends on the language. Rust warns about an unused result. C# does not, as [Strategies in C#](04-Strategies-in-CSharp.md#5-return-a-result-type) shows.

## Choosing

Ask **who can do something about this failure?**

- **The direct caller:** return a value.
- **Something far up the stack,** such as a handler that logs the error and shows a message: throw.
- **Nobody, because it's a bug:** throw, and let it surface.

Most codebases mix the two. What hurts is inconsistency, such as a method that returns an error for one kind of bad input and throws for another.
