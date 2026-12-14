# XBT2 Implementation Checklist

## Repository and upstream
- [ ] Import official Bitcoin Knots source tree.
- [ ] Pin exact upstream tag and commit in project documentation.
- [ ] Preserve upstream license and copyright notices.
- [ ] Add XBT2-only patch series and provenance notes.

## Chain parameters
- [ ] Add dedicated XBT2 main, test, and regtest chain parameter sets.
- [ ] Assign unique message-start bytes and ports.
- [ ] Assign unique data directories and network-specific configuration.
- [ ] Assign address, Bech32, and extended-key prefixes.
- [ ] Verify peer and chain-data isolation from Bitcoin networks.

## Consensus and genesis
- [ ] Approve block spacing and difficulty algorithm.
- [ ] Approve subsidy, halving interval, and maximum supply.
- [ ] Define coinbase maturity and activation rules.
- [ ] Generate genesis coinbase transaction and block.
- [ ] Independently verify merkle root, block hash, and proof of work.
- [ ] Add regression tests for every consensus parameter.

## Node and wallet
- [ ] Build node and CLI from a clean supported environment.
- [ ] Run unit and functional test suites.
- [ ] Verify block and transaction relay between XBT2 nodes.
- [ ] Verify wallet creation, address derivation, signing, backup, and restore.
- [ ] Verify CLI and GUI show the correct network and ticker.

## Testnet and release
- [ ] Run multi-node testnet and reorganization tests.
- [ ] Document bootstrap and reset procedures.
- [ ] Complete independent consensus/security review.
- [ ] Produce reproducible, signed release artifacts.
- [ ] Publish mainnet launch parameters only after approval.

## Current milestone

- [x] Create repository bootstrap documentation.
- [ ] Import and pin Bitcoin Knots upstream source.
- [ ] Begin implementation only after upstream baseline is verified.
