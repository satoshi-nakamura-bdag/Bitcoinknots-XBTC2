# BitcoinKnots XBT2

An independent Bitcoin-based blockchain project using Bitcoin Knots as its intended upstream codebase.

> **Status: bootstrap / design stage.** This repository is not yet a runnable blockchain release. No independent genesis block, consensus changes, network parameters, wallet branding, or mainnet launch are claimed to be implemented.

## Project goals

- Preserve Bitcoin's UTXO model and carefully reviewed consensus foundations.
- Establish a separate XBT2 chain identity and isolated P2P, RPC, data-directory, address, and wallet configuration.
- Define and test a new genesis block before enabling any public network.
- Keep changes auditable, minimal, reproducible, and compatible with upstream security practices.
- Never reuse Bitcoin mainnet parameters or imply compatibility with Bitcoin mainnet.

## Pinned upstream baseline

- Repository: [bitcoinknots/bitcoin](https://github.com/bitcoinknots/bitcoin)
- Release: [v29.5.1.knots20260508](https://github.com/bitcoinknots/bitcoin/releases/tag/v29.5.1.knots20260508)
- Commit: `b4c8f9f4aa5715c98d0d550fc1395c2cc7a416f1`
- License: MIT; upstream notices must be preserved.

The upstream source tree has not yet been imported. See [upstream import notes](doc/UPSTREAM.md).

## Planned implementation sequence

1. **Upstream baseline** — import the pinned Bitcoin Knots source and record its provenance.
2. **Chain identity** — define network magic, ports, address prefixes, extended-key prefixes, and data directories.
3. **Consensus specification** — define block timing, difficulty adjustment, subsidy schedule, halving interval, supply limit, and activation rules.
4. **Genesis** — construct and independently verify the XBT2 genesis block.
5. **Node integration** — implement chain parameters and network isolation; add regression tests.
6. **Wallet and tooling** — update CLI/GUI identity and verify address, transaction, backup, and restore behavior.
7. **Test networks** — run unit, functional, regtest, and multi-node isolation tests.
8. **Release review** — security review, reproducible builds, release signing, and documented launch procedure.

## Development policy

- Do not launch mainnet until consensus and genesis parameters are frozen and independently reviewed.
- Do not invent network or monetary parameters.
- Keep upstream changes isolated and document every consensus-critical modification.
- Never ask users to disclose private keys or seed phrases.

## Current repository state

This is the initial project bootstrap. See [the design specification](doc/XBT2_DESIGN.md), [the implementation checklist](doc/IMPLEMENTATION_CHECKLIST.md), and [the pinned upstream baseline](doc/UPSTREAM.md).
