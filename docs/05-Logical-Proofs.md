[← Errors as Values vs. Exceptions](../README.md) | [Next: Halting and Rice's Theorem →](06-Halting-and-Rices-Theorem.md)

# Logical Proofs

Exceptions and error values respond to failures. A **proof** goes further: it shows, before the program runs, that a certain kind of failure can't happen.

## What "correct" means

A program is only correct *compared with something*. That something is a **specification**: a precise statement of what the code must do.

```csharp
static int Max(int a, int b) => a >= b ? a : b;
```

A specification for `Max`: the result is at least `a`, at least `b`, and equal to one of them.

**Proving `Max` correct** means showing that this holds for every input. Follow each path through the code:

1. **If `a >= b`,** the result is `a`. It is at least `a`, it is at least `b` by the condition, and it equals `a`.
2. **Otherwise `b > a`,** and the result is `b`. The same reasoning applies.

There is no third path, so the proof is complete. It covers all 2⁶⁴ pairs of `int` values, about 18 quintillion. A test covers only the pairs you try.

## Contracts

Specifications are often written as a **contract** with two parts:

- **Precondition:** what the caller must guarantee before the call.
- **Postcondition:** what the function guarantees when it returns.

A broken precondition is the caller's bug. A broken postcondition is the function's bug. This is the same split as in [Kinds of Errors](01-Kinds-of-Errors.md#can-the-program-recover), stated precisely enough to check.

## Loops: invariants

You can't follow every path through a loop, because there may be billions. Instead you find an **invariant**: a fact that is true before the loop starts and stays true after each pass.

```csharp
static int SumTo(int n)
{
    int sum = 0;
    for (int i = 1; i <= n; i++)
        sum += i;       // invariant: after this line, sum == i * (i + 1) / 2
    return sum;
}
```

1. **It starts true.** After the first pass, `i` is 1 and `sum` is 1. The formula gives 1 × 2 / 2 = 1.
2. **Each pass keeps it true.** If `sum` was right for `i - 1`, adding `i` makes it right for `i`.
3. **So it is true at the end.** After the last pass `i` was `n`, so `sum` is `n * (n + 1) / 2`.

This is **mathematical induction**. It works like a row of dominoes: show that the first one falls, and that each one knocks over the next, and you know they all fall.

### The proof finds a bug

That argument used ordinary whole numbers, but a C# `int` stops at 2,147,483,647:

```csharp
Console.WriteLine(SumTo(65535));   // 2147450880
Console.WriteLine(SumTo(65536));   // -2147450880, overflowed
```

`SumTo` is correct only with a precondition: `n` is at most 65,535. Being forced to notice assumptions like this is a large part of what proofs are good for.

### Does it finish?

The invariant shows the answer is right *if* the loop ends. Showing that it does end needs a **measure**: a whole number that gets smaller on every pass and can't go below zero. Here it is `n - i + 1`, the number of passes left.

Correct if it finishes is called **partial correctness**. Correct *and* certain to finish is **total correctness**.

## Finding a proof and checking one

- **Finding** a proof can be very hard. It may take a person, a search tool, or an AI.
- **Checking** a finished proof is mechanical: confirm that every step follows the rules.

It is like a Sudoku, which is hard to solve but easy to check. So it doesn't matter who wrote the proof. You only need to trust the checker, called a **proof checker** or **proof assistant**. [Haskell, Lean, and Rattle](07-Haskell-Lean-and-Rattle.md) shows one at work.

## Tests, types, and proofs

| | Covers | Effort | Can miss |
| --- | --- | --- | --- |
| **Tests** | The inputs you try | Low | Any input you didn't try |
| **Ordinary types** | Every input, for simple facts such as "this is an `int`" | Low | Wrong values of the right type |
| **Proofs** | Every input, for any fact you can state and prove | High | Mistakes in the specification |

They work together. A result type from [Strategies in C#](04-Strategies-in-CSharp.md#5-return-a-result-type) is a small step along this line: the compiler checks that every case is covered, though not that you handled each one sensibly.

## What a proof doesn't tell you

- **Whether the specification is right.** Require only that `Max` returns something at least as large as `a` and `b`, and a version that always returns the largest possible `int` passes.
- **Anything outside the model.** Proofs assume that the hardware, operating system, and proof checker work as described.
- **That the outside world cooperates.** No proof stops a network cable from being unplugged. Proven programs still need error handling. A proof can show that every error *is* handled.
