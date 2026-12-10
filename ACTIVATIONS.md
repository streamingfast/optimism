# Network activations

Every `OpHardfork` the op-reth of this fork defines, with its status on the networks the Firehose
op-reth image serves and its effect on the Firehose block. Review the entries that are new or whose
status changed at every upstream bump, and when an activation is announced between bumps.

Statuses come from the timestamps compiled into `op-reth-v2.12.0-fh3.1`: OP Mainnet and Unichain
both from the `superchain-registry` submodule (`bfeb4b01`) that the chainspec embeds at build time.
Checked 2026-12-09. op-reth v2.12.0 defines no new fork and keeps the registry of v2.11.0 and
v2.11.1, so no fork time changes for OP Mainnet or Unichain. The built-in Boba and Celo chain specs,
removed in v2.11.0, are not served by this image. "Not scheduled" means the fork has no timestamp in
the code: it reaches the tracer only once a later release, or a registry update picked up by a later
release, schedules it.

World Chain runs from the `release/world-chain-2.x` line and is not covered here.

| Fork | OP Mainnet | Unichain | Effect on the Firehose block |
|------|------------|----------|------------------------------|
| Bedrock, Regolith | Active (Bedrock at block 105235063) | Active (genesis) | Deposit transactions (type 126) are traced with the sender's pre-execution nonce and an `IncreaseMint` balance change (`OpPreTxAdjust`). |
| Canyon, Ecotone, Fjord, Granite, Holocene | Active (2024-01-11 to 2025-01-09) | Active (genesis to 2025-01-09) | Covered by the Firehose releases before this file existed; not re-reviewed for this file. Ecotone adds the EIP-4788 beacon root system call, traced in `systemCalls` through the `alloy-op-evm` inspector patch. |
| Isthmus | Active (2025-05-09) | Active (2025-05-09) | EIP-2935 parent hash system call; EIP-7702 transactions; the OperatorFeeVault (`0x4200…001b`) credit, emitted by `OpPostTxExtras` through upstream `operator_fee_charge`. |
| Jovian | Active (2025-12-02) | Active (2025-12-02) | Operator fee formula change, followed because `OpPostTxExtras` calls upstream `operator_fee_charge` with the active spec rather than a copy. Header `blobGasUsed` carries the DA footprint and is mapped as any header value. |
| Karst | Active (2026-07-08) | Active (2026-07-08) | Osaka EVM rules (EIP-7825 transaction gas cap with deposits exempt, MODEXP and P256VERIFY changes, BN254 pairing input cap). No new transaction type, fee vault or system call. |
| Lagoon | **Scheduled 2027-01-11 16:00:01 UTC** (`lagoon_time = 1799683201`) | **Scheduled 2027-01-11 16:00:01 UTC** (`1799683201`) | **Value diffs to review before activation.** Enables the trailing `0x7D` post-exec transaction (`OpTxEnvelope::PostExec`) and post-exec gas refunds (SDM settlement). Since `op-reth-v2.9.0-fh3.1`, `firehose-tracer` 5.5.1 maps `0x7D` to `TRX_TYPE_OPTIMISM_POST_EXEC`, so the node no longer panics on it. The block executor short-circuits that transaction without running the EVM, so its trace has no call, and the tracer then drops its receipt (status unknown). `OpPostTxExtras` still runs for it, reading the previous transaction's environment; the fee vault change it computes is discarded with the empty transaction but uses up a block ordinal. Settlement refunds are applied before the Firehose hooks, which see the settled gas: the coinbase and fee vault credits match the net state change, but the sender's `GasRefund` leaves out the operator fee part of the refund when operator fees are nonzero. op-reth v2.10.0 through v2.12.0 do not change the post-exec execution or refund code, so these items stand as written. Interop transactions (executing messages through `CrossL2Inbox`) are ordinary typed transactions with access lists: v2.12.0 changes only how the pool admits them, not how blocks carry them. `streamingfast/reth` `op-reth-v2.11.0-fh3.1-1` added the `PreTxAdjust::is_non_evm_tx` and `PostTxExtras::extra_sender_refund` hooks for the first and third items; op-reth does not implement them yet, so they default to no-op. No Battlefield devnet activates Lagoon. |
