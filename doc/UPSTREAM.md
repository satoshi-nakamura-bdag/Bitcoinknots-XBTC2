# Bitcoin Knots Upstream Baseline

**Selected upstream:** `https://github.com/bitcoinknots/bitcoin`  
**Release tag:** `v29.5.1.knots20260508`  
**Release commit:** `b4c8f9f4aa5715c98d0d550fc1395c2cc7a416f1`  
**Maintained branch:** `29.x-knots`  
**Branch head observed:** `b4c8f9f4aa5715c98d0d550fc1395c2cc7a416f1`  
**License:** MIT (retain all upstream notices).

The selected tag resolves to the commit above. The upstream repository is maintained by the Bitcoin Knots project. The release tag and commit must be rechecked before importing or building; do not silently move the XBT2 baseline to a later upstream revision.

## Why this baseline

Use the official Bitcoin Knots repository rather than an unofficial mirror. Pinning a release commit makes the source reproducible and allows reviewers to distinguish upstream code from XBT2 changes.

## Import procedure

The current XBT2 GitHub repository was created empty and now contains project documentation commits. The GitHub connector available for this session can create and update individual files, but it does not expose GitHub's repository-fork operation or a bulk Git push. Therefore the full upstream source tree has **not** yet been imported.

From a local Git environment with network access, the repository owner can import the pinned source while preserving this project's documentation:

```sh
git clone https://github.com/satoshi-nakamura-bdag/Bitcoinknots-XBTC2.git
cd Bitcoinknots-XBTC2

git remote add upstream https://github.com/bitcoinknots/bitcoin.git
git fetch upstream refs/tags/v29.5.1.knots20260508

git checkout -b xbt2/upstream-import FETCH_HEAD
git merge main --allow-unrelated-histories
```

Resolve the expected `README.md` conflict by retaining the XBT2 project README and incorporating relevant upstream build and license references. Preserve upstream files and notices, then inspect the complete merge diff before pushing:

```sh
git status
git diff --stat HEAD
git diff --check
git push -u origin xbt2/upstream-import
```

Do not force-push over `main`. After review, make the imported source branch the basis of the XBT2 implementation branch through a normal pull request.

## Verification required after import

- Confirm `git rev-parse HEAD` ancestry includes the pinned release commit.
- Confirm `COPYING` and all upstream copyright/license notices are retained.
- Record the exact import commit and any merge conflict resolutions.
- Build from a clean checkout using upstream documented dependencies.
- Run upstream unit and functional tests before changing consensus parameters.

## Important

The release tag is a source baseline, not a claim that XBT2 has been implemented. No XBT2 genesis block, address prefix, network magic, P2P port, RPC port, subsidy, or difficulty rule is defined by this file.
