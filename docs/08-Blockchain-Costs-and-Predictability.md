[← Errors as Values vs. Exceptions](../README.md) | [Next: Blockchain Failures and Proofs →](09-Blockchain-Failures-and-Proofs.md)

# Blockchain Costs and Predictability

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

This page covers the first two, using Ethereum and Cardano as examples. [Blockchain Failures and Proofs](09-Blockchain-Failures-and-Proofs.md) covers the third, along with what happens when a contract fails.

## Stopping runaway programs

[The halting problem](06-Halting-and-Rices-Theorem.md) means no network can inspect every contract and reject the ones that never finish. Both chains **set a limit** instead. Every operation has a cost, and a program that goes over its limit is stopped. Ethereum measures this work in **gas**. Cardano measures it in **execution units**.

| | Ethereum | Cardano |
| --- | --- | --- |
| **What is counted** | Each operation, in one combined number | CPU steps and memory, separately |
| **Who sets the limit** | The sender, up to a cap set by the protocol | The transaction states a budget, up to a cap set by the protocol |
| **Fee** | Gas used × current gas price | Transaction size, plus execution units at a set price, plus the size of any stored scripts it refers to |

So Cardano charges for computation too. Its languages don't remove the need for limits.

## Knowing the result beforehand

You can run a contract on your own computer before submitting it. The question is whether the real run will match.

### Ethereum: shared state

Ethereum works like a bank's database. Contracts read and change shared **accounts**, so the result depends on what the data looks like *when your transaction's turn comes*. Suppose you simulate a token swap:

1. Your computer runs it against current data: 120,000 gas, and you receive 50 tokens.
2. Before your turn, someone else trades in the same pool.
3. The contract now sees different data. You may receive 48 tokens, use a different amount of gas, or fail.

The price of gas also changes from block to block. A simulation is therefore a good estimate, not a promise. Contracts limit the damage with checks such as "fail if I would receive fewer than 49 tokens". In this example, the swap for 48 would then be undone.

### Cardano: everything is in the transaction

Cardano works more like cash. Value sits in separate chunks called **UTXOs** (unspent transaction outputs). A transaction uses up whole chunks and creates new ones, like paying with a banknote and getting change. Cardano's version, **EUTXO** ("extended"), lets chunks carry data and be guarded by a contract.

A contract sees only the transaction itself, including the chunks it uses. Those can't change, so:

1. Your computer runs the contract: it passes, and the fee is known.
2. Someone else trades first.
3. Either your chunks are untouched and the result is *exactly* what you saw, or one was already spent and your transaction is rejected without a fee. It is also rejected without a fee if it waits past its own expiry time.

This is not a way around Turing. Your computer isn't predicting whether some unknown program will finish. It *ran* this program, on these inputs, within a limit. The design guarantees that the network's run will be the same.

**The cost of this design:** two people can't use the same chunk at once. Popular Cardano applications need extra machinery to avoid collisions.

**Where Haskell fits in.** Predictability comes from the ledger design, not from Haskell itself. Haskell's purity suits the design well, because a contract is simply a function from a transaction to "allowed" or "not allowed".

## Sources

- [Ethereum: Gas and fees](https://ethereum.org/developers/docs/gas/)
- [EIP-7825: Transaction gas limit cap](https://eips.ethereum.org/EIPS/eip-7825)
- [Input Output: No-surprises transaction validation on Cardano](https://www.iog.io/news/no-surprises-transaction-validation-on-cardano) and [part 2](https://www.iog.io/news/no-surprises-transaction-validation-part-2)
- [Cardano: Fees](https://developers.cardano.org/docs/developers/curriculum/fundamentals/core-concepts/fees/)
