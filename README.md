# BitcoinKnots XBT2

An independent Bitcoin-based blockchain project using Bitcoin Knots as its intended upstream codebase.

> **Status: bootstrap / design stage.** This repository is not yet a runnable blockchain release. No independent genesis block, consensus changes, network parameters, wallet branding, or mainnet launch are claimed to be implemented.

## Project goals

- Preserve Bitcoin's UTXO model and carefully reviewed consensus foundations.
- Establish a separate XBT2 chain identity and isolated P2P, RPC, data-directory, address, and wallet configuration.
- Define and test a new genesis block before enabling any public network.
- Keep changes auditable, minimal, reproducible, and compatible with upstream security practices.
- Never reuse Bitcoin mainnet parameters or imply compatibility with Bitcoin mainnet.

## Planned implementation sequence

1. **Upstream baseline** — import a pinned Bitcoin Knots source release and record its exact tag and commit.
2. **Chain identity** — define network magic, ports, address prefixes, extended-key prefixes, message start strings, and data directories.
3. **Consensus specification** — document block timing, difficulty adjustment, subsidy schedule, halving interval, supply limit, and activation rules.
4. **Genesis** — construct and independently verify the XBT2 genesis block and its merkle root, header hash, timestamp, nonce, and difficulty.
5. **Node integration** — implement chain parameters and network isolation in the node; add regression tests.
6. **Wallet and tooling** — update CLI/GUI identity and verify address, transaction, backup, and restore behavior.
7. **Test networks** — run unit, functional, regtest, and multi-node isolation tests before any public testnet.
8. **Release review** — security review, reproducible builds, release signing, and documented launch procedure.

## Development policy

- Do not launch mainnet until consensus and genesis parameters are frozen and independently reviewed.
- Do not promise a hashrate, block interval, supply, or launch date until the implementation and tests establish it.
- Keep upstream changes isolated and document every consensus-critical modification.
- Never ask users to disclose private keys or seed phrases.

## Current repository state

This is the initial project bootstrap. The upstream Bitcoin Knots source tree still needs to be imported and pinned. See [the design specification](doc/XBT2_DESIGN.md) and [the implementation checklist](doc/IMPLEMENTATION_CHECKLIST.md).
