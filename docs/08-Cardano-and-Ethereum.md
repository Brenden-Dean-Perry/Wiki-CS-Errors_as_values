[← Errors as Values vs. Exceptions](../README.md)

# Cardano and Ethereum

A **smart contract** is a program stored on a blockchain. When someone uses it, computers all over the network run it and must agree on the result. That makes errors unusually serious:

- **Endless loops** would tie up every computer on the network.
- **Bugs** can lose real money, and deployed code is hard or impossible to change.
- **Failures** use up computing time that somebody has to pay for.

So blockchains need answers to three separate questions, which are easy to mix up:

| Question | Tool |
| --- | --- |
| How do we stop runaway programs? | Limits and fees |
| Can I know the result before I submit? | Predictable execution |
| Does the contract do the right thing? | Specifications, tests, and proofs |

## Stopping runaway programs

[The halting problem](06-Halting-and-Rices-Theorem.md) means no network can inspect every contract and reject the ones that never finish. Both chains **set a limit** instead. Every operation has a cost, and a program that goes over its limit is stopped.

| | Ethereum | Cardano |
| --- | --- | --- |
| **Unit** | Gas | Execution units (CPU steps and memory) |
| **Who sets the limit** | The sender, up to a cap set by the protocol | The transaction states a budget, up to a cap set by the protocol |
| **Fee** | Gas used × current gas price | Transaction size, plus execution units at a set price |

So Cardano charges for computation too. Its languages don't remove the need for limits.

## Knowing the result beforehand

You can run a contract on your own computer before submitting it. The question is whether the real run will match.

### Ethereum: shared state

Ethereum works like a bank's database. Contracts read and change shared **accounts**, so the result depends on what the data looks like *when your transaction's turn comes*. Suppose you simulate a token swap:

1. Your computer runs it against current data: 120,000 gas, and you receive 50 tokens.
2. Before your turn, someone else trades in the same pool.
3. The contract now sees different data. You may receive 48 tokens, use a different amount of gas, or fail.

The price of gas also changes from block to block. A simulation is therefore a good estimate, not a promise. Contracts limit the damage with checks such as "fail if I would receive fewer than 49 tokens".

### Cardano: everything is in the transaction

Cardano works more like cash. Value sits in separate chunks called **UTXOs** (unspent transaction outputs). A transaction uses up whole chunks and creates new ones, like paying with a banknote and getting change. Cardano's version, **EUTXO** ("extended"), lets chunks carry data and be guarded by a contract.

A contract sees only the transaction itself, including the chunks it uses. Those can't change, so:

1. Your computer runs the contract: it passes, and the fee is known.
2. Someone else trades first.
3. Either your chunks are untouched and the result is *exactly* what you saw, or one was already spent and your transaction is rejected without a fee.

This is not a way around Turing. Your computer isn't predicting whether some unknown program will finish. It *ran* this program, on these inputs, within a limit. The design guarantees that the network's run will be the same.

**The cost of this design:** two people can't use the same chunk at once. Popular Cardano applications need extra machinery to avoid collisions.

**Where Haskell fits in.** Predictability comes from the ledger design, not from Haskell itself. Haskell's purity suits the design well, because a contract is simply a function from a transaction to "allowed" or "not allowed".

## What happens on failure

| | Ethereum | Cardano |
| --- | --- | --- |
| **Rejected early** | For example, too little gas to start: no fee | Phase 1, such as an input already spent: no fee |
| **Fails while running** | Changes are undone, but gas used is still paid | Phase 2: the transaction is ignored, and a deposit called **collateral** is taken |
| **How often you'd see it** | A normal risk, since data can change | Rare, since wallets run the script first |

Someone has to pay in both cases, or attackers could make the network do endless work for free.

### The same two styles of error handling

Ethereum's main contract language, Solidity, has both approaches from this wiki:

- **Like exceptions:** `revert` stops the contract, undoes its changes, and passes the failure up to the calling contract automatically.
- **Like error values:** a low-level `call` returns a success flag. As in Go, the caller can ignore it, and forgetting to check it is a well-known bug.

A Cardano contract mostly *approves or refuses* a transaction built elsewhere. Failure means "no", and there are no half-made changes to undo.

## Proving contracts correct

Fees and predictability don't make a contract correct. A buggy contract can be cheap, predictable, and wrong.

**Cardano** builds formal methods into its core software. The rules of its ledger are specified in **Agda**, a proof assistant related to Lean. Important properties are proved there, such as that value isn't created or lost. The production software, written in Haskell, is then *tested* against that specification. That is strong evidence, but not a proof of the Haskell code.

**Ethereum** offers formal verification as a recommended option for contract authors. Tools include Solidity's built-in SMTChecker, the Certora Prover, and KEVM, a formal model of Ethereum's virtual machine.

On **both** chains, proving your own contract is optional, takes expertise, and is only as good as the specification.

### Bugs that the platform doesn't stop

**Ethereum: reentrancy.** In 2016, a contract called The DAO sent money out *before* recording the withdrawal. An attacker's contract asked for another withdrawal in the middle of the first, again and again, and took about $60 million. Gas was paid correctly throughout.

**Cardano: double satisfaction.** Alice lists two items for 100 ada each. Each listing's contract checks, "does this transaction pay Alice at least 100?"

1. Eve buys both in one transaction and pays Alice 100 once.
2. The first contract sees a payment of 100 and approves.
3. The second sees *the same* payment and approves.

Eve gets both items for the price of one. Each contract did exactly what its code said, and the outcome was fully predictable. The mistake was in the specification: it should have asked for a *separate* payment for each item.

These are [logic errors](01-Kinds-of-Errors.md#when-is-it-found). No exception is thrown and no error value is returned.

## Summary

| | Ethereum | Cardano |
| --- | --- | --- |
| Limits computation | Yes | Yes |
| Charges for computation | Yes | Yes |
| Result known before submitting | An estimate | Yes, unless an input is already spent |
| Contracts proved correct automatically | No | No |
| Main trade-off | Flexible shared data, less predictable | Predictable, harder to share data |

## Sources

- [Ethereum: Gas and fees](https://ethereum.org/developers/docs/gas/)
- [Ethereum: Formal verification of smart contracts](https://ethereum.org/developers/docs/smart-contracts/formal-verification/)
- [EIP-7825: Transaction gas limit cap](https://eips.ethereum.org/EIPS/eip-7825)
- [Solidity: Error handling](https://docs.soliditylang.org/en/latest/control-structures.html)
- [Input Output: No-surprises transaction validation on Cardano](https://www.iog.io/news/no-surprises-transaction-validation-on-cardano) and [part 2](https://www.iog.io/news/no-surprises-transaction-validation-part-2)
- [Formal specification of the Cardano ledger in Agda](https://drops.dagstuhl.de/storage/01oasics/oasics-vol118-fmbc2024/OASIcs.FMBC.2024.2/OASIcs.FMBC.2024.2.pdf)
- [Cardano: Double satisfaction](https://developers.cardano.org/docs/developers/curriculum/smart-contracts/security/vulnerabilities/double-satisfaction/)
