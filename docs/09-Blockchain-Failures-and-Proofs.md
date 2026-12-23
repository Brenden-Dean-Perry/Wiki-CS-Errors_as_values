[← Errors as Values vs. Exceptions](../README.md)

# Blockchain Failures and Proofs

[Blockchain Costs and Predictability](08-Blockchain-Costs-and-Predictability.md) showed how Ethereum and Cardano limit computation, and how far you can know a result in advance. This page asks what happens when a contract fails, and how to show that it does the right thing.

## What happens on failure

Cardano checks a transaction in two phases. **Phase 1** covers the basics, such as whether the inputs exist and the fee is right. **Phase 2** runs the contracts.

| | Ethereum | Cardano |
| --- | --- | --- |
| **Rejected early** | For example, too little gas to start: no fee | Phase 1, such as an input already spent: no fee |
| **Fails while running** | Changes are undone, but gas used is still paid | Phase 2: the transaction is ignored, and a deposit called **collateral** is taken |
| **How often you'd see it** | A normal risk, since data can change | Rare, since wallets run the script first |

Someone has to pay in both cases, or attackers could make the network do endless work for free.

### The same two styles of error handling

Ethereum's main contract language, Solidity, has both approaches from this wiki:

- **Like exceptions:** `revert` stops the contract, undoes its changes, and passes the failure up to the calling contract automatically, unless that contract uses `try`/`catch`.
- **Like error values:** a low-level `call` returns a success flag. As in Go, the caller can ignore it, and forgetting to check it is a well-known bug.

A Cardano contract mostly *approves or refuses* a transaction built elsewhere. Failure means "no", and there are no half-made changes to undo.

## Proving contracts correct

Fees and predictability don't make a contract correct. A buggy contract can be cheap, predictable, and wrong.

**Cardano** builds formal methods into its core software. The rules of its ledger are specified in **Agda**, a proof assistant related to Lean. Important properties are proved there, such as that value isn't created or lost. The production software, written in Haskell, is then *tested* against that specification. That is strong evidence, but not a proof of the Haskell code.

**Ethereum** offers formal verification as a recommended option for contract authors. Tools include Solidity's built-in SMTChecker, the Certora Prover, and KEVM, a formal model of Ethereum's virtual machine.

On **both** chains, proving your own contract is optional, takes expertise, and is only as good as the specification.

### Bugs that the platform doesn't stop

**Ethereum: reentrancy.** In 2016, a contract called The DAO sent money out *before* recording the withdrawal. An attacker's contract asked for another withdrawal in the middle of the first, again and again, and took about $60 million. Gas was paid correctly throughout.

**Cardano: double satisfaction.** Alice lists two items for 100 ada (Cardano's currency) each. Each listing's contract checks, "does this transaction pay Alice at least 100?"

1. Eve buys both in one transaction and pays Alice 100 once.
2. The first contract sees a payment of 100 and approves.
3. The second sees *the same* payment and approves.

Eve gets both items for the price of one. Each contract did exactly what its code said, and the outcome was fully predictable. The mistake was in the specification: it should have asked for a *separate* payment for each item.

These are [logic errors](01-Kinds-of-Errors.md#when-is-it-found). No exception is thrown and no error value is returned.

## Summary

This table covers both blockchain pages.

| | Ethereum | Cardano |
| --- | --- | --- |
| Limits computation | Yes | Yes |
| Charges for computation | Yes | Yes |
| Result known before submitting | An estimate | Yes, unless it is rejected first (input spent, or expired) |
| Contracts proved correct automatically | No | No |
| Main trade-off | Flexible shared data, less predictable | Predictable, harder to share data |

## Sources

- [Ethereum: Gas and fees](https://ethereum.org/developers/docs/gas/)
- [Ethereum: Formal verification of smart contracts](https://ethereum.org/developers/docs/smart-contracts/formal-verification/)
- [Solidity: Error handling](https://docs.soliditylang.org/en/latest/control-structures.html)
- [Input Output: No-surprises transaction validation on Cardano](https://www.iog.io/news/no-surprises-transaction-validation-on-cardano) and [part 2](https://www.iog.io/news/no-surprises-transaction-validation-part-2)
- [Formal specification of the Cardano ledger in Agda](https://drops.dagstuhl.de/storage/01oasics/oasics-vol118-fmbc2024/OASIcs.FMBC.2024.2/OASIcs.FMBC.2024.2.pdf)
- [Validity, Liquidity, and Fidelity: Formal Verification for Smart Contracts in Cardano](https://omelkonian.github.io/data/publications/agda2plinth.pdf), which also covers The DAO
- [Cardano: Double satisfaction](https://developers.cardano.org/docs/developers/curriculum/smart-contracts/security/vulnerabilities/double-satisfaction/)
