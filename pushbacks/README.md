# Pushbacks — study notes, not facts

> **Not a source of truth.** This folder is **not** part of the facts-only master file.
> We do not claim to hold the truth or to be right. These are study questions, observations and pushback notes written while reading Kaspa code and pull requests. We may be misreading code, missing context, or looking at work in progress that will change. Corrections are always welcome.

The rest of `kaspa-master-file` stays strictly facts-only, with every line sourced. This folder holds dated pushback notes from 20 Dec 2026 onward. Each note links the public code or PR it refers to, so anyone can check it.

## Index

| Date | Items | Topics |
|---|---|---|
| [2026-12-20](2026-12-20.md) | O52–O55 | DAGKnight PR #1200 reroute / rank saving; mempool minimum relay fee vs. feerate mass basis; P2P replace-by-fee; safe-RPC `allow_orphan` |
| [2026-12-21](2026-12-21.md) | O56–O57 | Active KIP-4 constants & 11-sample trimmed-mean PMT vs. live code; `estimate_network_hashes_per_second` silent `Uint192` → `u64` truncation |
| [2026-12-25](2026-12-25.md) | O58–O59 | Unbounded GHOSTDAG before pruning/difficulty/mergeset-limit checks in ordinary `validate_header`; `SortableBlock` `PartialEq` vs. `Ord` mismatch |
| [2026-12-26](2026-12-26.md) | O60–O61 | `serialize_coinbase_payload` / `modify_coinbase_payload` not enforcing `max_coinbase_payload_len` (+ late RPC length check); `check_transaction_outputs_count` reporting `max_tx_inputs` |
| [2026-12-27](2026-12-27.md) | O62–O63 | Address manager: a full store of successful peers drops newly learned addresses; `getPeerAddresses` lists expired bans |
| [2026-12-28](2026-12-28.md) | O64 | Open #1234: after the PQ fork, `OpZkPrecompile` skips ZK argument encoding checks and the tag cost |
| [2026-12-29](2026-12-29.md) | O65 | Draft only: Kaspa as an extra security layer beside existing locks. PQAI is not a Schnorr receipt. Not a pin. |
