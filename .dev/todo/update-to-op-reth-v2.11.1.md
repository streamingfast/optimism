# op-reth bump to upstream `op-reth/v2.11.1` (op-reth-v2.11.1-fh3.1)

## Branch layout

- Work branch `bump/op-reth-2.11.1` from `release/op-reth-2.x` (`op-reth-v2.11.0-fh3.1`).
- `op-reth/v2.11.0` is an ancestor of `op-reth/v2.11.1`: 16 upstream commits. The merge has no
  conflicts.
- Tag `op-reth-v2.11.1-fh3.1`: newest tag `op-reth-v2.11.0-fh3.1` with the version replaced. The
  Firehose block model is unchanged, so `fh3.1` stays.

## Upstream changes that reach op-reth

- `rust/op-reth/crates/cli/src/app.rs`: the Prometheus recorder upkeep is spawned for every CLI
  command, and `op-proofs` no longer spawns its own. Our Firehose `components` closure next to it
  is unchanged.
- `rust/Cargo.lock`: `curve25519-dalek` 5.0.0 -> 5.1.0 (ed25519 3.x users only).
  `rust/Cargo.toml` is unchanged, so the reth, alloy, op-alloy and revm versions stay as they are.
- The rest is kona, Go services, contracts, CI and upstream's Docker image (OpenSSL), none of which
  goes into our image. Our image is `rust/op-reth/Dockerfile.sf` on top of `firehose-ethereum`.

## Dependencies

- `streamingfast/reth`: unchanged (`6e009004`, `op-reth-v2.11.0-fh3.1`). No PR.
- `streamingfast/evm`: unchanged (`v0.39.0-sf`). No PR.
- `firehose-tracer`: stays 5.5.1 (the lock did not move).
- Pinned by: only the deployment repository.

## Firehose bug patterns

1. Serial order: no change to execution; the metrics upkeep task does not touch the EVM.
2. Emission after acceptance: no new validation.
3. Activations: no new `OpHardfork`, registry still `bfeb4b01`. Lagoon stays 2027-01-11 16:00:01
   UTC with the open items in `ACTIVATIONS.md`.
4. Fields and enums: no consensus type moved in the lockfile.
5. Transactions without a hash: not affected.

## Build notes

- The `superchain-registry` submodule must be checked out (`git submodule update --init
  superchain-registry`), or the chainspec build script panics.
