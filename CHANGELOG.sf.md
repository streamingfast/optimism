# StreamingFast op-reth Changelog

All notable StreamingFast-specific changes to this fork are documented in this
file. It tracks only the `.sf`-suffixed StreamingFast additions (Firehose
instrumentation, Docker image, release flow) on top of upstream op-reth.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
The `sf-release.yml` workflow publishes the top-most version section here as the
GitHub release notes (via `sfreleaser changelog extract-section`), so keep the
most recent release at the top.

## op-reth-v2.12.0-fh3.1

Bumps the SF op-reth fork to upstream `op-reth/v2.12.0` (70 upstream commits on top of
`op-reth/v2.11.1`). Includes everything in `op-reth-v2.11.1-fh3.1`.

### Changed

* Merged upstream `op-reth/v2.12.0`. On a chain that schedules Lagoon (OP Mainnet and Unichain
  among them), a node started without `--rollup.interop-http` now rejects every interop
  transaction from its pool instead of accepting it unchecked; forwarding with
  `--rollup.sequencer` is unaffected. Interop pool validation is hardened, sequencer-forwarding
  errors are shorter, and the always-zero `reth_flashblock_service_reorg_count` and
  `reth_flashblock_service_stale_builds_discarded` metrics are removed. Block execution and the
  Firehose output are unchanged, and no fork time changes for OP Mainnet or Unichain; Lagoon stays
  scheduled for 2027-01-11 16:00:01 UTC.
* Reth now comes from `streamingfast/reth` `op-reth-v2.12.0-fh3.1`, which merges
  ethereum-optimism/reth `op-v2.8.1-1` into `release/optimism-2.x`: a syncing node no longer bans
  peers for empty header or body responses. It also carries the Firehose hooks of
  `op-reth-v2.11.0-fh3.1-1`, which default to no-op until op-reth implements them. `alloy-evm`
  stays on `streamingfast/evm` `v0.39.0-sf` and `firehose-tracer` on 5.5.1.

## op-reth-v2.11.1-fh3.1

Bumps the SF op-reth fork to upstream `op-reth/v2.11.1` (16 upstream commits on top of
`op-reth/v2.11.0`).

### Changed

* Merged upstream `op-reth/v2.11.1`. op-reth's offline commands (`init-state`, `stage`,
  `re-execute`, `prune`, `db`) now drain metrics samples while they run instead of holding them
  until exit. `op-reth node` and the Firehose output are unchanged, and no fork time changes for
  OP Mainnet or Unichain; Lagoon stays scheduled for 2027-01-11 16:00:01 UTC.
* Reth stays on `streamingfast/reth` `op-reth-v2.11.0-fh3.1`, `alloy-evm` on `streamingfast/evm`
  `v0.39.0-sf` and `firehose-tracer` on 5.5.1. Upstream's OpenSSL update is in its own image only;
  the StreamingFast image is built on the `firehose-ethereum` image and does not change.

## op-reth-v2.11.0-fh3.1

Bumps the SF op-reth fork to upstream `op-reth/v2.11.0` (59 upstream commits on top of
`op-reth/v2.10.0`).

### Changed

* Merged upstream `op-reth/v2.11.0`, which moves reth to ethereum-optimism/reth `op-v2.8.1-0`
  (reth v2.8.1), enforces `--ws.origins`, applies `--txpool.minimum-priority-fee` to legacy and
  EIP-2930 transactions, removes the built-in `--chain` specs for Boba and Celo, evicts expired
  conditional transactions and stops reporting a valid payload as invalid when computing the
  Isthmus withdrawals root fails. No fork time changes for OP Mainnet or Unichain; Lagoon stays
  scheduled for 2027-01-11 16:00:01 UTC.
* Reth now comes from `streamingfast/reth` `op-reth-v2.11.0-fh3.1`, which merges `op-v2.8.1-0` into
  `release/optimism-2.x`. `alloy-evm` stays on `streamingfast/evm` `v0.39.0-sf` and
  `firehose-tracer` on 5.5.1.
* The Firehose engine validator follows reth v2.8's validator changes. It does not take reth's new
  prewarm result reuse, which the OP EVM config never enables.

### Fixed

* Includes the Firehose staged-sync finality fix from `op-reth-v2.9.0-fh3.1-1`
  (streamingfast/reth#112): blocks replayed by staged sync advertise the node's finalized head as
  the Firehose LIB, or the block itself when it is at or below the finalized block, instead of
  always advertising themselves as final.

## op-reth-v2.10.0-fh3.1

Bumps the SF op-reth fork to upstream `op-reth/v2.10.0` (152 upstream commits on top of
`op-reth/v2.9.0`).

### Changed

* Merged upstream `op-reth/v2.10.0`, which schedules Lagoon on OP Mainnet and Unichain for
  2027-01-11 16:00:01 UTC (`1799683201`) and on their Sepolia networks for 2026-12-10 16:00:01 UTC,
  caps historical `eth_getProof` requests at 1,024 storage keys, fixes historical proofs after an
  unwind and drops several retired chains from the built-in registry. Upstream also removes the
  op-reth node generics; the Firehose EVM config and engine validator are wired into the
  concrete node types the same way as before.
* Reth now comes from `streamingfast/reth` `op-reth-v2.10.0-fh3.1`, which merges `op-v2.7.0-2` into
  `release/optimism-2.x`. `alloy-evm` stays on `streamingfast/evm` `v0.39.0-sf` and
  `firehose-tracer` on 5.5.1.
* `ACTIVATIONS.md` records the Lagoon activation time. The Lagoon items it lists (post-exec
  transaction without a call or receipt, sender `GasRefund` without the operator fee part) are
  unchanged by this release and reach the Firehose output from that date.

## op-reth-v2.9.0-fh3.1-1

Picks up the Firehose staged-sync finality fix from `streamingfast/reth`.

### Changed

* Reth now comes from `streamingfast/reth` `op-reth-v2.9.0-fh3.1-1`, pinned by commit. Nothing else
  changes: upstream op-reth stays at `v2.9.0`.
* Releases are now drafted and published from `CHANGELOG.sf.md` by `sf-draft-release.yml` and
  `sf-publish-release.yml` (`sfreleaser` with `kind: application`). `sf-release.yml` now only
  uploads the `op-reth` binary to that release instead of creating it.

### Fixed

* Blocks replayed by staged sync (the pipeline Execution stage) now advertise the node's finalized
  head as the Firehose LIB, or the block itself when it is at or below the finalized block. Before,
  every replayed block advertised itself as final. On OP Stack the pipeline backfills up to the
  unsafe head, so a reader more than 32 blocks behind reported unsafe, reorgable blocks as final
  (streamingfast/reth#112, port of streamingfast/reth#110).

## op-reth-v2.9.0-fh3.1

Bumps the SF op-reth fork to upstream `op-reth/v2.9.0` (50 upstream commits on top of
`op-reth/v2.8.2`).

### Changed

* Merged upstream `op-reth/v2.9.0`, which moves reth to ethereum-optimism/reth `op-v2.7.0-0`
  (reth v2.7.0) and revm to 43.0.3. Upstream's release notes list breaking RPC changes
  (`--rpc.gascap` now caps `eth_estimateGas`, three RPC limit flags reject `0`, error code `4444`
  for pruned history) and lower RPC cache defaults. The fee vault formulas, deposit handling and
  fork schedule the Firehose hooks depend on are unchanged.
* Reth now comes from `streamingfast/reth` `op-reth-v2.9.0-fh3.1`, which merges `op-v2.7.0-0` into
  `release/optimism-2.x`. `alloy-evm` stays on `streamingfast/evm` `v0.39.0-sf`.
* `firehose-tracer` moves to 5.5.1.
* `ACTIVATIONS.md` records the January 11, 2027 target for Lagoon and what its post-exec
  transaction and gas refunds change in the Firehose block.

### Fixed

* Optimism post-exec transactions (type `0x7D`, enabled by Lagoon) are traced as
  `TRX_TYPE_OPTIMISM_POST_EXEC` instead of stopping the node.
* With `--proofs-history`, the proofs ExEx no longer prints a second `FIRE BLOCK` for each block
  it re-executes to build its proof storage. Blocks it caught up on at startup or after falling
  behind, blocks without precomputed trie data and blocks picked by
  `--proofs-history.verification-interval` appeared twice in the Firehose output, often out of
  order.

## op-reth-v2.8.2-fh3.1

Bumps the SF op-reth fork to upstream `op-reth/v2.8.2` (18 upstream commits on top of
`op-reth/v2.8.1`).

### Changed

* Merged upstream `op-reth/v2.8.2`, which keeps the interop transaction pool's `endpoint.up` gauge
  up when a filter answers `-321100` (out of scope) and shares the operator gas limit with the
  transaction pool. Block execution, the fork schedule and the reth and alloy-evm versions are
  unchanged.
* Reth and `alloy-evm` are pinned by commit instead of by tag, still on `streamingfast/reth`
  `op-reth-v2.8.1-fh3.1` and `streamingfast/evm` `v0.39.0-sf`.
* `ACTIVATIONS.md` records Optimism's mid-December 2026 target for Lagoon, which still has no
  timestamp in the code and still needs Firehose support for the `0x7D` post-exec transaction.

## op-reth-v2.8.1-fh3.1

Bumps the SF op-reth fork to upstream `op-reth/v2.8.1` (307 upstream commits on top of
`op-reth/v2.6.1`).

### Changed

* Merged upstream `op-reth/v2.8.1`, which moves reth to ethereum-optimism/reth `op-v2.6.0-2`
  (reth v2.6.0), revm to 43 and alloy-evm to 0.39. The fee vault formulas, deposit handling and
  fork schedule the Firehose hooks depend on are unchanged. Upstream fixes `eth_capabilities` so it
  no longer advertises history below the Bedrock block.
* Reth now comes from `streamingfast/reth` tag `op-reth-v2.8.1-fh3.1`, which merges `op-v2.6.0-2`
  into `release/optimism-2.x`.
* `alloy-evm` now comes from `streamingfast/evm` tag `v0.39.0-sf`, so block traces keep their
  `systemCalls`.
* The Firehose engine validator follows upstream's payload validator: a block whose transaction
  sender cannot be recovered is now rejected as an invalid block instead of failing with an
  internal error.
* Add `ACTIVATIONS.md`, which lists every OP hardfork with its status on OP Mainnet and Unichain
  and its effect on the Firehose block.

## op-reth-v2.6.1-fh3.1

Bumps the SF op-reth fork to upstream `op-reth/v2.6.1` (68 upstream commits on top of
`op-reth/v2.5.0`).

### Changed

* Merged upstream `op-reth/v2.6.1`, which moves reth to v2.5.2 (ethereum-optimism/reth
  `0fbe4285`), revm to 42 and alloy-evm to 0.38. None of the op-revm, alloy-op-evm or op-reth
  changes in the range alter the fee vault credits, deposit handling or fork schedule the Firehose
  hooks depend on.
* Reth now comes from `streamingfast/reth` tag `op-reth-v2.6.1-fh3.1`, which merges `0fbe4285`
  into `release/optimism-2.x`.
* `alloy-evm` now comes from `streamingfast/evm` tag `v0.38.0-sf`, so block traces keep their
  `systemCalls`.
* Firehose code changes report the previous code hash and code from revm 42's `CodeChange` journal
  entry instead of assuming empty code. A contract creation starts from empty code, so its code
  change is reported as before.
* `FIRE INIT` and the genesis block are emitted from the node builder's `on_component_initialized`
  hook, before the consensus engine exists. The genesis block used to be emitted from
  `on_node_started`, which can run after the engine has traced a block.


Bumps the SF op-reth fork to upstream `op-reth/v2.5.0` (67 upstream commits on top of
`op-reth/v2.4.4`).

### Removed

* The `op-reth import-op` and `op-reth import-receipts-op` commands, removed upstream
  (ethereum-optimism/optimism#22942).

### Changed

* Merged upstream `op-reth/v2.5.0`. No Firehose code changed.
* Reth pin unchanged: upstream `v2.5.0` still pins `op-rs/reth` rev `aef8d3ef`, so
  `streamingfast/reth` tag `op-reth-v2.4.2-fh3.1-3` still applies.
* `alloy-evm` stays locked at `0.37.0` so the `streamingfast/evm` `v0.37.0-sf` patch still
  applies and block traces keep their `systemCalls`.

## op-reth-v2.4.4-fh3.1-3

### Changed

- Firehose `Call.keccak_preimages` now keeps only the preimages that explain a storage slot written by the transaction: the hash is the storage key, the storage key is the hash plus a small offset (a struct field or array position), or the hash appears inside another kept preimage (up to 16 levels). Preimages of hashes that never lead to a written storage slot, and preimages over 256 bytes, are no longer recorded (see streamingfast/reth#57).
- Firehose limits the call input and return data a transaction records: past 50 MiB of internal call input or 25 MiB of return data, later calls keep only the 4-byte selector of their input and no return data, and set `Call.input_truncated` / `Call.return_data_truncated`. The root call is never cut, and a block that would still encode to more than 1 GiB has both limits halved until it fits (see streamingfast/reth#57).

## op-reth-v2.4.4-fh3.1-2

### Changed

- The Docker image now bundles `firehose-ethereum` `v2.23.0`.

## op-reth-v2.4.4-fh3.1-1

### Changed

- Bumped `streamingfast/reth` to `op-reth-v2.4.2-fh3.1-2`, which stops recording keccak preimages
  larger than 256 bytes. `Call.keccak_preimages` exists so a consumer can walk a storage slot back
  to the expression that produced it, and Solidity's slot derivations are small: 32 bytes for a
  dynamic array or a `bytes`/`string` longer than 31 bytes, 64 bytes for a mapping with a
  value-type key, and 32 bytes plus the key for a `mapping(string => V)`. 256 bytes covers all of
  those, with room for a 224-byte dynamic key. The large ones came from contracts hashing their own
  data and could reach 64 KiB each; they are dropped rather than truncated, since a truncated
  preimage no longer hashes back to its key.

## op-reth-v2.4.4-fh3.1

Bumps the SF op-reth fork to upstream `op-reth/v2.4.4` (20 upstream commits on top of
`op-reth/v2.4.3`).

### Changed

* Merged upstream `op-reth/v2.4.4`. The only op-reth change is new canonical-head gas and base
  fee metrics (ethereum-optimism/optimism#22587). No Firehose code changed.
* Reth pin unchanged: upstream `v2.4.4` still pins `op-rs/reth` rev `aef8d3ef`, so
  `streamingfast/reth` tag `op-reth-v2.4.2-fh3.2` still applies.
* `alloy-evm` stays locked at `0.37.0` so the `streamingfast/evm` `v0.37.0-sf` patch still
  applies and block traces keep their `systemCalls`.

## op-reth-v2.4.3-fh3.1

Bumps the SF op-reth fork to upstream `op-reth/v2.4.3`. The world-chain rev `96ffbb2a` is an
ancestor of `v2.4.3`, so this merge carries everything in `world-chain-v2.4.3-fh3.2` plus 51
upstream commits.

### Changed

* Merged upstream `op-reth/v2.4.3`. The consensus-relevant change is that op-reth, op-alloy
  and kona now reject transactions whose EIP-2718 encoding is not canonical
  (ethereum-optimism/optimism#22778). No Firehose code changed.
* Reth pin unchanged: upstream `v2.4.3` still pins `op-rs/reth` rev `aef8d3ef`, so
  `streamingfast/reth` tag `op-reth-v2.4.2-fh3.2` still applies. That tag carries the same
  Firehose fixes as `reth-v2.5.0-fh3.1-1` (genesis block on empty-chain start, finality
  clamped to the emitted block's branch).
* `alloy-evm` stays locked at `0.37.0` against upstream's `0.37.1`, so the
  `streamingfast/evm` `v0.37.0-sf` patch still applies and block traces keep their
  `systemCalls`.

## world-chain-v2.4.3-fh3.2

Re-pins the reth dependency graph onto `streamingfast/reth` `op-reth-v2.4.2-fh3.2`, which stops
a block from advertising a finalized block that is not one of its own ancestors.

### Changed

* Bumped the 74 `streamingfast/reth` pins in `rust/Cargo.toml` from `op-reth-v2.4.2-fh3.1` to
  `op-reth-v2.4.2-fh3.2`. No other dependency moves.

### Fixed

* A block emitted from a side branch no longer carries the canonical chain's finalized head
  (`streamingfast/reth` streamingfast/reth#30). Firehose transmits finality as a bare block
  number, so the consumer resolved it against its own block at that height — a different one —
  and marked it irreversible, then saw the reorg replace it. The advertised block is now clamped
  to the point where the emitted block's branch meets the canonical chain.

## world-chain-v2.4.3-fh3.1

Moves the SF op-reth fork to upstream commit `96ffbb2a`, the untagged `develop` rev that
world-chain `v2.4.3` pins. There is no op-reth release tag on it, hence the world-chain
name on this one: `96ffbb2a` exists to carry the superchain-registry update for the World
Chain Karst activations.

### Changed

- Merged 107 upstream commits (`op-reth/v2.4.2`..`96ffbb2a`). Reth pin is unchanged —
  upstream still pins `op-rs/reth` rev `aef8d3ef`, so `streamingfast/reth` tag
  `op-reth-v2.4.2-fh3.1` still applies.
- `op-reth` now parses its CLI with upstream's `parse_with_denied_args()`. The Firehose
  tracer is still initialized first, before any argument parsing.
- Dropped the `clap` dependency from the `op-reth` binary, matching upstream; nothing in
  the crate used it.

### Notes

- The chainspec build script asserts that the gitignored
  `rust/op-reth/crates/chainspec/res/superchain-configs.tar` matches the committed
  `.sha256`. This merge updates that hash, so an existing checkout needs its
  `superchain-registry` submodule updated and the stale tar removed before it will build.

## v2.4.2-fh3.1

Bumps the SF op-reth fork to upstream `op-reth/v2.4.2`. Upstream `v2.4.1` is an
ancestor of `v2.4.2`, so this one merge brings in its commits too.

### Changed

- Reth pin moved from `streamingfast/reth` tag `v2.3.0-fh-8` to
  **`op-rs-aef8d3e-fh-1`**, the Firehose rebase of the `op-rs/reth` rev
  (`aef8d3ef`) that upstream `op-reth/v2.4.2` pins.
- `[patch.crates-io]` `alloy-evm` moved to `streamingfast/evm` tag `v0.37.0-sf`
  (upstream moved `alloy-evm` 0.36 -> 0.37). The lock pins `alloy-evm` to
  `0.37.0` so the patch actually applies — at `0.37.1` cargo silently drops it
  and the block traces lose all `systemCalls`.
- Firehose engine validator adapted to the new reth payload-validator API: the
  inline multiproof / state-root-task machinery was replaced upstream by a
  `state_root_strategy` framework whose constructors are `pub(crate)`, so the
  validator now computes state roots synchronously. This changes only the
  state-root algorithm; no Firehose event is added, dropped or altered.
- `Dockerfile.sf`: cargo-chef base moved to `rust-1.95` (the workspace
  `rust-version` moved to 1.95), apt fetches retry, and the builder stage now
  receives `GIT_VERSION` / `GIT_COMMIT` / `GIT_DATE` so the new upstream
  `op-version` crate can stamp `op-reth --version`.

## v2.4.0-fh3.1

Bumps the SF op-reth fork to upstream `op-reth/v2.4.0`.

## v2.3.3-fh

Bumps the SF op-reth fork to upstream `op-reth/v2.3.3` (the intervening
`op-reth/v2.3.2` was merged but not separately released). The reth pin is
unchanged (`streamingfast/reth` tag `v2.3.0-fh`), so Firehose tracing behaviour
is identical to `v2.3.1-fh` — validated against the battlefield-ethereum
op-reth-devnet suite.

### Changed

- Updated to upstream `op-reth/v2.3.3`. Enabled the `reth-codec` feature on the
  firehose crate's `reth-optimism-primitives` dependency: upstream made
  `reth-codec` opt-in (#21483), which had dropped the `Compact` impls for
  `OpReceipt`/`OpTxEnvelope`.
- `Dockerfile.sf` / `sf-release.yml`: supply the `superchain-registry` submodule
  to the Docker build as a named build context. Upstream's chainspec `build.rs`
  now generates its chain configs from that submodule (#21397, #21474), which
  lives at the repo root outside the `rust` build context.

## v2.3.1-fh

### Added

- StreamingFast Docker image build, push and release flow (`Dockerfile.sf`,
  `.github/workflows/sf-release.yml`). Pushing a `*-fh*` tag builds the
  Firehose-instrumented `op-reth` binary, publishes a `linux/amd64` image to
  `ghcr.io`, and creates a GitHub release with the binary attached and these
  notes as the body.
