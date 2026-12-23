[← Errors as Values vs. Exceptions](../README.md) | [Next: Haskell, Lean, and Rattle →](07-Haskell-Lean-and-Rattle.md)

# Halting and Rice's Theorem

If a compiler can catch some errors before a program runs, why not all of them? Two results from mathematics say it can't. What they *don't* say matters just as much.

## The halting problem

**The question:** given any program and its input, will it finish, or run forever?

In 1936, Alan Turing showed that no single method can answer this correctly for *every* program and input. The question is **undecidable**.

### Why

Suppose someone claims to have written `Halts`, which always answers correctly. Use it to build this:

```csharp
static void Contrary(string program)
{
    if (Halts(program, program))    // would it finish, given its own source code?
        while (true) { }            // then run forever
}                                   // otherwise, finish
```

Now give `Contrary` its own source code:

1. If `Halts` says "it finishes", `Contrary` runs forever. `Halts` was wrong.
2. If `Halts` says "it runs forever", `Contrary` finishes. `Halts` was wrong.

Either answer is wrong, so a `Halts` that is always right can't exist. It is like a fortune teller predicting what you'll do next, when you have decided to do the opposite of whatever they say.

## Rice's theorem

Halting is not a special case. In the early 1950s, Henry Gordon Rice proved a much broader result:

> Every **non-trivial semantic property** of programs is undecidable.

- **Semantic** means about what the program *does*, not how its text looks. "Always returns a positive number" is semantic. "Contains an `if`" isn't, and is easy to check.
- **Non-trivial** means true of some programs and false of others.

So no tool can take any program and always answer correctly: does it ever crash? Does it throw? Does it meet this specification?

## What these results don't say

Both are about one method that works for **every** program. Drop that demand and a lot becomes possible.

| Way around it | How | Example |
| --- | --- | --- |
| **Answer for one program** | A person or tool finds a proof for this case | The `SumTo` proof in [Logical Proofs](05-Logical-Proofs.md#loops-invariants) |
| **Say "I don't know"** | Give up on hard cases | A prover that times out |
| **Reject some good programs** | Accept only what can be verified | C#'s compiler, Rust's borrow checker |
| **Miss some bad programs** | Report only likely problems | Many code analyzers |
| **Restrict the language** | Allow only programs that clearly finish | Lean's default functions |
| **Set a limit** | Stop after a fixed number of steps | Timeouts, blockchain fees |

### Rejecting good programs

You have probably met this in C#:

```csharp
int port;
if (useDefault) port = 8080;
if (useDefault) Console.WriteLine(port);   // error CS0165: use of unassigned variable
```

This code is safe, because both `if` statements test the same thing. The compiler uses a simpler rule and doesn't work that out. It accepts a false alarm in exchange for never missing a real unassigned variable.

### Setting a limit

"Will it finish?" is undecidable. "Will it finish within 1,000 steps?" is easy: run it for 1,000 steps and look.

```csharp
static int? StepsToFinish(IEnumerable<int> program, int limit)
{
    int steps = 0;
    foreach (int _ in program)
        if (++steps > limit) return null;   // stopped: over the limit
    return steps;
}
```

Here each `yield return` counts as one step of a pretend program:

```csharp
static IEnumerable<int> Collatz(long n)
{
    while (n != 1)
    {
        n = n % 2 == 0 ? n / 2 : 3 * n + 1;
        yield return 1;
    }
}

static IEnumerable<int> Forever()
{
    while (true) yield return 1;
}
```

```csharp
Console.WriteLine(StepsToFinish(Collatz(27), 1000));               // 111
Console.WriteLine(StepsToFinish(Forever(), 1000)?.ToString() ?? "stopped");   // stopped
```

`Collatz` is a famous case. Nobody has proved that it finishes for every starting number, yet for any one number you can run it and count.

This idea is how blockchains can charge for computation, as [Cardano and Ethereum](08-Cardano-and-Ethereum.md) explains.

## What this means for error handling

No tool can remove every runtime error from every program. So languages choose where to stand: reject more programs up front, as Rust does, or allow more and handle failures at runtime, as C# does with exceptions. Every language needs some runtime error handling.

## Sources

- [Stanford Encyclopedia of Philosophy: Computability and Complexity](https://plato.stanford.edu/entries/computability/)
- [Rice's theorem](https://en.wikipedia.org/wiki/Rice%27s_theorem)
