# Errors as Values vs. Exceptions

When you ask a shop for something they don't stock, one of two things can happen. The clerk hands you a note saying "out of stock", and you decide what to do next. Or an alarm goes off, everything stops, and whoever is responsible for alarms deals with it.

Programs report failure in the same two ways:

- **Errors as values:** a function *returns* the failure, just as it returns a normal result. The caller receives it and decides what to do.
- **Exceptions:** a function *throws* the failure. Normal execution stops, and control jumps to the nearest matching `catch`, which may be many calls away.

## The problem they solve

A function that turns text into a network port can't always succeed. Compare what each version tells its caller:

```csharp
int ParsePort(string text);          // throws: the signature doesn't mention failure
PortResult ParsePort(string text);   // returns: a port, or the reason there isn't one
```

With the first, you must read the documentation or the source to learn that `"abc"` throws. With the second, the possible failures are part of the **signature** (the function's name, parameters, and return type), so the compiler can help you deal with them.

The price is that every caller is expected to do something with the result, even if that is only passing it up.

## Why both exist

C reported failure through return codes. They were easy to ignore, and they mixed error numbers with real results. Exceptions fixed this: a failure is much harder to miss by accident, and the main logic stays free of checks. But exceptions also hid which calls can fail.

Go and Rust went back to returning errors, using richer types than C's plain numbers. C# is built around exceptions, but it supports both styles.

## The short answer

| Situation | Prefer |
| --- | --- |
| Failure is expected, and the direct caller can respond (bad input, not found) | A value |
| Failure is a bug (null argument, broken assumption) | An exception |
| Failure is rare, and only distant code can respond (lost database connection) | An exception, in C# |

## Pages

### Core

Read these in order, or go straight to the C# page if you only need the code.

1. [Kinds of Errors](docs/01-Kinds-of-Errors.md): compile-time, runtime, and logic errors, and which failures are worth recovering from
2. [Comparing the Approaches](docs/02-Comparing-the-Approaches.md): how each works, with pros and cons
3. [Go and Rust](docs/03-Go-and-Rust.md): two languages that chose values, and how their choices differ
4. [Strategies in C#](docs/04-Strategies-in-CSharp.md): exceptions, `Try` methods, nullable returns, Go-style pairs, and result types

### Going further

These pages are optional. They ask how much can be known about a program *before* it runs, so that some errors never happen at all.

5. [Logical Proofs](docs/05-Logical-Proofs.md): what it means to prove code correct, and what a proof can't tell you
6. [Halting and Rice's Theorem](docs/06-Halting-and-Rices-Theorem.md): why no tool can catch every error, and the ways around that
7. [Haskell, Lean, and Rattle](docs/07-Haskell-Lean-and-Rattle.md): three languages that move more errors to build time
8. [Blockchain Costs and Predictability](docs/08-Blockchain-Costs-and-Predictability.md): how Ethereum and Cardano stop runaway programs, charge for computation, and differ in what you can know beforehand
9. [Blockchain Failures and Proofs](docs/09-Blockchain-Failures-and-Proofs.md): what a failed contract costs, how contracts can be proved correct, and bugs the platform doesn't stop
