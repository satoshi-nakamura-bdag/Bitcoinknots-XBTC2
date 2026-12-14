# XBT2 Design Specification

**Status:** Draft — chain parameters are intentionally not finalized.

## 1. Scope

XBT2 is intended to be an independent Bitcoin-derived blockchain based on the pinned Bitcoin Knots source release. A repository name or configuration change alone does not create an independent chain. Independence requires consensus parameters, genesis, network identifiers, wallet encodings, and operational isolation to be implemented and tested together.

## 2. Upstream provenance

The selected baseline is documented in [UPSTREAM.md](UPSTREAM.md):

- Official repository: https://github.com/bitcoinknots/bitcoin
- Release tag: `v29.5.1.knots20260508`
- Commit: `b4c8f9f4aa5715c98d0d550fc1395c2cc7a416f1`

The upstream Git tag object was checked and GitHub reports its signature as valid. This verifies the tag object, not the authenticity of any locally imported source archive or future build. Re-verify the tag and source before import.

Before modifying consensus code:

- Import the pinned official source release.
- Record the upstream release tag, source commit, and retrieval date.
- Preserve upstream copyright and license notices.
- Keep XBT2-specific changes in reviewable commits.
- Identify every modified consensus-critical source file.

The upstream source tree is not yet present in this repository.

## 3. Network separation

The implementation must define unique values for all applicable items:

- P2P message-start bytes (network magic).
- P2P and RPC ports.
- Default data-directory name.
- Genesis block and genesis hash.
- Base58 address prefixes and Bech32 HRP.
- Extended public/private key prefixes.
- DNS seeds and fixed seeds (must remain empty until operated and verified).
- Checkpoint and chain transaction parameters where applicable.

All XBT2 nodes must reject peers and chain data from Bitcoin mainnet and other networks unless an explicitly designed bridge or import mechanism exists. No bridge is part of this initial scope.

## 4. Consensus parameters requiring an explicit decision

The following are unresolved and must not be silently guessed:

| Parameter | Required decision |
|---|---|
| Target block spacing | Select and justify |
| Difficulty adjustment | Select algorithm and retarget constraints |
| Initial subsidy | Define in base units |
| Halving interval | Define in blocks |
| Maximum supply | Define and verify mathematically |
| Coinbase maturity | Define |
| Minimum chain work | Define for each network |
| Activation / deployment rules | Define versionbits or equivalent policy |
| Genesis timestamp | Select reproducibly |
| Genesis output | Define allocation and key custody policy |
| Genesis nonce and bits | Derive and verify by mining/search |

Consensus values must be constants in chain parameters, covered by tests, and documented with rationale.

## 5. Genesis block requirements

The genesis block must be generated from an explicit, reviewed specification. Record:

- Header version, previous-block hash, merkle root, timestamp, nBits, and nonce.
- Full coinbase transaction serialization and transaction ID.
- Resulting block hash and merkle root.
- Proof-of-work target and verification result.
- Any genesis output and its ownership/custody policy.

Tests must independently recompute the transaction ID, merkle root, header hash, and proof-of-work validity. Do not claim a genesis block exists until these checks pass against the actual implementation.

## 6. Wallet and user-facing behavior

- Use XBT2-specific address and extended-key encodings.
- Ensure wallet network selection follows the selected chain parameters.
- Verify signing, transaction construction, fee estimation, coin selection, backup, restore, and descriptor behavior.
- Clearly label network and ticker in CLI and GUI.
- Never expose private keys, seed phrases, or signing material to remote services.

## 7. Security and release gates

A public testnet requires successful unit and functional tests, at least two independently configured nodes, peer isolation checks, block/transaction relay, reorg tests, wallet round trips, and documented reset/recovery procedures.

Mainnet requires a frozen consensus specification, reproducible builds, independent review of consensus changes, release signatures, bootstrap infrastructure review, and an incident-response plan.

## 8. Non-goals for the initial fork

No claim is made for smart contracts, privacy extensions, post-quantum cryptography, merged mining, bridges, or exchange integrations. Such features require separate threat models and specifications and must not be represented as implemented.
