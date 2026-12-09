# op-reth bump to upstream `op-reth/v2.12.0` (op-reth-v2.12.0-fh3.1)

## Branch layout

- Work branch `bump/op-reth-2.12.0` from `bump/op-reth-2.11.1` (PR #39, not merged yet), so this
  branch carries both merges. It replaces #39.
- Upstream `op-reth/v2.11.1` and `op-reth/v2.12.0` share `9d19e7e98e`: 70 upstream commits.
- Tag `op-reth-v2.12.0-fh3.1`: newest tag on `release/op-reth-2.x`, `op-reth-v2.11.0-fh3.1`, with the
  version replaced. The Firehose block model is unchanged, so `fh3.1` stays.

## Conflicts

- `rust/Cargo.toml`: upstream moved the reth git deps to ethereum-optimism/reth `op-v2.8.1-1` and
  dropped the entries it no longer uses (`reth-downloaders`, `reth-ethereum-cli`,
  `reth-node-ethereum`, `reth-node-events`, `reth-prune`, `reth-static-file`,
  `reth-static-file-types`). Resolved by keeping our `streamingfast/reth` block, moving it to
  `e0f2a369` (`op-reth-v2.12.0-fh3.1`, streamingfast/reth `bump/op-reth-2.12.0`), and dropping the
  same entries. The Firehose additions (`reth-execution-cache`, `reth-firehose`,
  `reth-trie-parallel`, `firehose-tracer`) stay.
- Upstream also removed `alloy-eip7928` from the workspace dependencies (#24514). Our
  `reth-optimism-firehose` crate uses it (`engine_validator.rs`), so its `Cargo.toml` now declares
  the version itself instead of touching the upstream workspace list.
- `rust/Cargo.lock`: took upstream's, let cargo re-resolve the reth source, and re-pinned
  `firehose-tracer` to 5.5.1 (cargo picked 5.7.0). The lock now differs from upstream only by the
  reth source and the Firehose crates.

## Upstream changes that reach op-reth

- txpool: interop filter hardening, and a node without `--rollup.interop-http` rejects interop
  transactions on chains that schedule Lagoon. Pool only; block execution is unchanged.
- rpc: shorter sequencer-forwarding errors.
- flashblocks: dead code and two always-zero metrics removed. Firehose does not hook flashblocks.
- reth `op-v2.8.1-1`: peer penalty fixes in `reth-network` and `reth-downloaders`.
- evm, consensus, payload, hardforks: doc-comment version bumps only. op-revm, alloy-op-evm and
  op-alloy consensus are unchanged, so the fee vault formulas `OpPostTxExtras` follows are too.
- Lockfile: only `snow` 0.10.3 and its crypto crates move, plus `kona-serde` removed.

## Dependencies

- `streamingfast/reth` `release/optimism-2.x`: PR on `bump/op-reth-2.12.0` merging `op-v2.8.1-1`
  (tag `op-reth-v2.12.0-fh3.1`). It also brings `op-reth-v2.11.0-fh3.1-1`'s non-EVM tx and
  operator-fee refund hooks, which default to no-op until op-reth implements them.
- `streamingfast/evm`: unchanged (`v0.39.0-sf`, upstream stays on alloy-evm 0.39.0).
- Pinned by: only the deployment repository.

## Firehose bug patterns

1. Serial order: no change to block execution.
2. Emission after acceptance: no new validation step; consensus validation only changed doc
   comments.
3. Activations: no new `OpHardfork`, registry still `bfeb4b01`. Lagoon stays 2027-01-11
   16:00:01 UTC with the open items in `ACTIVATIONS.md`.
4. Fields and enums: no consensus type moved.
5. Transactions without a hash: not affected.

## Build notes

- `git submodule update --init superchain-registry` before building.
- `LLVM_SYS_221_PREFIX=/usr/lib/llvm-23` with LLVM 23's `llvm-config` first on `PATH`.
- Battlefield needs builder-playground `v0.3.3-sf2` (`--enable-karst`), built from source.
