[← Errors as Values vs. Exceptions](../README.md) | [Next: Blockchain Costs and Predictability →](08-Blockchain-Costs-and-Predictability.md)

# Haskell, Lean, and Rattle

These three languages all move errors from runtime to build time. Haskell does it with strong types. Lean and Rattle add proofs. You don't need to know any of them to follow the examples.

| | Haskell | Lean | Rattle |
| --- | --- | --- | --- |
| **What it is** | General-purpose functional language | Proof assistant and functional language | Rust-like systems language with built-in proofs |
| **The compiler can check** | Types, and which functions have side effects | Any statement you can prove | Contracts, down to the compiled program |
| **Must functions finish?** | No | Yes, by default | Only if you ask for it |
| **Maturity** | Decades of production use | Widely used in mathematics and verification | Research preview, not for production |

## Haskell: errors and effects in the types

Haskell handles expected failures as values. `Either` holds a `Left` (by custom, the error) or a `Right` (the result):

```haskell
import Text.Read (readMaybe)

data PortError = NotANumber String | OutOfRange Int
  deriving Show

parsePort :: String -> Either PortError Int
parsePort text = case readMaybe text of
  Nothing -> Left (NotANumber text)
  Just port
    | port < 1 || port > 65535 -> Left (OutOfRange port)
    | otherwise                -> Right port
```

Read `parsePort :: String -> Either PortError Int` as "`parsePort` takes a `String` and returns either a `PortError` or an `Int`". `readMaybe` tries to turn text into a number and gives `Nothing` if it can't.

`do` notation passes errors up automatically, like Rust's `?`:

```haskell
parsePorts :: String -> String -> Either PortError (Int, Int)
parsePorts http admin = do
  httpPort  <- parsePort http
  adminPort <- parsePort admin
  return (httpPort, adminPort)
```

```haskell
print (parsePorts "8080" "443")     -- Right (8080,443)
print (parsePorts "8080" "99999")   -- Left (OutOfRange 99999)
```

Haskell functions are also **pure**: the same inputs always give the same output, with no hidden effects. A function that reads a file must say so with `IO` in its type. Purity makes code much easier to reason about, because nothing outside the function can change its result.

**What it doesn't do.** Haskell's types don't prove that your logic is right. This compiles without complaint:

```haskell
maxWrong :: Int -> Int -> Int
maxWrong a b = if a >= b then b else a
```

Haskell programs can also run forever, and they can throw exceptions. `head []` crashes at runtime.

## Lean: types that state facts

Lean is **dependently typed**: a type can mention *values*. So a type can say not just "a number" but "a number less than the length of this array".

```lean
def at' (xs : Array Nat) (i : Nat) (h : i < xs.size) : Nat := xs[i]

#eval at' #[80, 443] 1 (by decide)   -- 443
```

The third parameter, `h`, is a *proof* that the index is in range. The caller must supply one, and `by decide` asks Lean to work it out. Ask for index 5 and it won't compile, because Lean finds that `5 < 2` is false. An index-out-of-range exception has become a build error.

Lean can also state and prove a whole specification. This is `Max` from [Logical Proofs](05-Logical-Proofs.md#what-correct-means):

```lean
def max2 (a b : Int) : Int := if a ≥ b then a else b

theorem max2_correct (a b : Int) :
    max2 a b ≥ a ∧ max2 a b ≥ b ∧ (max2 a b = a ∨ max2 a b = b) := by
  unfold max2
  split <;> omega
```

- The `theorem` line is the specification. `∧` means "and", and `∨` means "or".
- `split` makes one case for each branch of the `if`, just like the proof by hand.
- `omega` is a tool that settles arithmetic facts like these. `<;>` runs it on every case.

Swap `a` and `b` in the `if`, and Lean refuses the proof. For the first case it reports that `a - b ≥ 1` could be a **counterexample**: when `a` is larger, the result is too small.

**A proof is a program.** In Lean, a statement is a type, and a proof is a value of that type. Checking a proof is therefore just type checking. This link is called the **Curry–Howard correspondence**.

**Functions must finish.** Lean rejects a recursive function unless it can see that it ends. It refuses the `Collatz` function from [Halting and Rice's Theorem](06-Halting-and-Rices-Theorem.md#setting-a-limit), because nobody knows how to prove that. You can mark it `partial` to run it anyway, but then you can't prove facts about what it computes. This is the "restrict the language" way around the halting problem.

## Rattle: proofs down to the machine code

Lean proves facts about Lean programs. But a compiler still turns source code into machine code, and a compiler bug can break a correct program. Rattle, which Anthropic published in December 2026, aims to close that gap.

It looks like Rust, with contracts added. This `max` is from its guide:

```rattle
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}
```

`ensures` is the postcondition. Here it says the result equals (`≡`) `specs.larger x y`, a definition of "the larger one" written separately as part of the specification. Other functions use `requires` for a precondition. `#[total]` asks for proof that the function finishes and never panics. Contracts and proofs are written in **AnTT**, a proof assistant that ships with Rattle.

**Errors become proof obligations.** Plain Rattle doesn't check for these at runtime. You prove that they can't happen:

| You write | You must prove |
| --- | --- |
| `a + b` | It doesn't overflow |
| `a / b` | `b` isn't zero, and the result doesn't overflow |
| `a[i]` | `i` is in range |

With this rule, the `SumTo` overflow in [Logical Proofs](05-Logical-Proofs.md#the-proof-finds-a-bug) would stop the build until you added the missing precondition.

**How it relates to the others.** The syntax and type system follow Rust. Dependent types and proofs put it in Lean's family, and most of Lean's mathematics library has been translated into AnTT. Haskell is a more distant relative.

**Limits, as its authors state them:**

- It is a research preview: not security audited, not maintained, and with known holes.
- Some parts are trusted rather than proved, including the step from source code to the compiler's internal form.
- The proofs rest on a model of x86 processors and Linux that was tested, not proved.
- It can't rule out running out of memory, and calls into C are taken on trust.

## The trade-off

Proofs catch more errors than types alone, and cost more work. For most business software, C# with result types and good tests is a sensible place to stop. Proofs make sense where a bug is very expensive or hard to fix later: operating systems, cryptography, aircraft, and blockchains.

## Sources

- [Haskell documentation](https://www.haskell.org/documentation/)
- [Lean](https://lean-lang.org/)
- [Rattle repository](https://github.com/anthropics/rattle)
