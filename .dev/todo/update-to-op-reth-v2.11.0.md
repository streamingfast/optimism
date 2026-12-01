# op-reth bump to upstream `op-reth/v2.11.0` (op-reth-v2.11.0-fh3.1)

## Branch layout

- Work branch `bump/op-reth-2.11.0` starts from `bump/op-reth-2.10.0` (PR #35, not merged yet), so
  it carries both merges and replaces #35.
- `op-reth/v2.10.0` is an ancestor of `op-reth/v2.11.0`: 59 upstream commits. Conflicts only in
  `rust/Cargo.toml` (our reth pin block) and `rust/Cargo.lock`.
- Tag `op-reth-v2.11.0-fh3.1`: newest tag `op-reth-v2.9.0-fh3.1-1` with the version replaced and the
  rebuild counter dropped. The Firehose block model is unchanged, so `fh3.1` stays.

## Dependencies

- `streamingfast/reth`: new branch `bump/op-reth-2.11.0` from `bump/op-reth-2.10.0` (reth PR #109,
  not merged yet), merging ethereum-optimism/reth `op-v2.8.1-0`. That tag is rebased on reth
  v2.8.1 and is not a descendant of `op-v2.7.0-2`, so every file outside the Firehose patch set was
  reset to `op-v2.8.1-0` and only the Firehose files were merged by hand.
- `streamingfast/evm`: unchanged (`alloy-evm` stays 0.39.0, `v0.39.0-sf`).
- `firehose-tracer`: stays 5.5.1 (`cargo update -p firehose-tracer --precise 5.5.1` after taking
  upstream's lock).
- Pinned by: only the deployment repository.

## Reth side (streamingfast/reth)

- `bin/reth/src/main.rs`: kept the Firehose executor and blockchain init, launched with upstream's
  new `launch_with_debug_capabilities_and_backfill(EthereumBackfill)`.
- `payload_validator.rs`: `execute_and_trace_block` takes the new `PayloadHandle` halt-reason
  generic and passes `None` for prewarm results. With `--engine.prewarm-reuse` upstream commits a
  speculative prewarm result instead of executing the transaction, which skips the inspector. The
  regression test `firehose_live_tracing_prewarm_reuse` (ported from `release/reth-2.x`) fails with
  14 of 16 transactions missing if the traced path passes the prewarm results.
- `types.rs`: `ExecutionEnv::without_txpool_prewarming` constructor, because the new crate-private
  `pool_seeds` field stops the OP validator from using a struct literal.

## Optimism side

- `engine_validator.rs` (clone of reth's validator): new `PayloadHandle` generic, the
  `ExecutionEnv` constructor, `SortedTrieData` fields, dropped provider bounds, span parent and
  log fields, slow-block metric fixes. Prewarm result reuse is not cloned: `OpEvmConfig` (and the
  Firehose wrapper, which keeps the trait default) never enables it, and op-reth rejects
  `--engine.prewarm-reuse`.

## Firehose bug patterns

1. Serial order: prewarm result reuse (reth v2.8) found and kept off the traced path, with a
   regression test. Snap sync backfill (`--snap.v2`) downloads state without executing; op-reth
   rejects the flag. Nothing else new on the traced path.
2. Emission after acceptance: the Isthmus withdrawals root provider failure is now an engine error
   instead of INVALID; either way the traced block is dropped before `mark_verified()`. No new
   post-execution check.
3. Activations: no new `OpHardfork`; registry `0b95886b` -> `bfeb4b01` changes no OP Mainnet or
   Unichain fork time. Lagoon stays 2027-01-11 16:00:01 UTC with the open items in `ACTIVATIONS.md`.
   Boba and Celo built-in specs removed (not served).
4. Fields and enums: alloy, op-alloy and revm consensus types unchanged in the lockfile. The failed
   deposit mint now saturates at `U256::MAX` through the same journal balance change.
5. Transactions without a hash: not affected.
