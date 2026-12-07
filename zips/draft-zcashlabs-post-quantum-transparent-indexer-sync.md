    ZIP: Unassigned
    Title: Post-Quantum Transparent Indexers and Sync: Rules and Conformance Properties
    Owners: Ryan Quinn Ford <ryan@deltadevs.xyz>
    Status: Draft
    Category: Network / Wallet
    Created: 2026-12-07
    License: MIT


> **Temporary Strategy — Not For Upstream (`zcash/zips`)**
>
> This draft ZIP is a **temporary strategy** on `zcashlabs/zips` to cover Post-Quantum indexer, protocol, and wallet-sync conformance gaps during active development. It is **not intended to ever be opened upstream (`zcash/zips`)**.


# Terminology

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [^BCP14] when, and only when, they appear in all capitals.

This ZIP uses the terms of the signature ZIP [^draft-bonsai] (such as Bonsai, regular profile, high-volume profile, and signing budget), the PQ transparent protocol ZIP [^pq-protocol] (such as PQ output, PQ input, PQ coin, body, and single-key body), and the companion wallet conformance ZIP [^zips-45] (such as window $W$, settled payment, signing unit, copy share, conformance property, negative control, recorded exclusion, and tier). It adds the following terms.

* **Indexer**: a `CompactTxStreamer` light-client server (such as `ztreamer` or `lightwalletd`) and its backing node state, compact block store, address index, UTXO index, and mempool cache.
* **PQ lookup address**: a [ZIP 316 Revision 2](zip-0316.rst) transparent-including Unified Address (`tu`, `tutest`, or `turegtest`) of byte length at most `256` whose sole data item is provisional typecode `0x04` carrying a 33-byte `scheme || commitment` receiver.
* **Shared outpoint index ($n + j$)**: the zero-based position of a v7 PQ output in a transaction's unified transparent outpoint space, where $n$ is the count of legacy `tx_out` entries in that transaction and $j$ is the zero-based index within `pq_out`.
* **Compact PQ sync (Path A)**: wallet synchronization via `GetBlockRange` with `PoolType.PQ_TRANSPARENT = 5`, reconstructing receipts and spends locally from `CompactTx.pqVout` and `CompactTx.pqVin` without disclosing receivers to the indexer.
* **Receiver history sync (Path B)**: wallet synchronization via per-receiver or per-address RPCs (`GetPqReceiverHistory` or `GetTaddressTransactions` paired with `GetAddressUtxos` / `GetAddressUtxosStream`).
* **Pre-range spend**: a transaction inside `[range.start, range.end]` that spends a PQ output created at height $h < \text{range.start}$.
* **Pinned range end**: a `BlockID` specifying both a block `height` and a 32-byte protocol-order block `hash` that certifies every streamed row belongs to the canonical chain terminating at that exact block.
* **Fork-height sentinel**: the `RawTransaction.height` value `0xffffffffffffffff` (`u64::MAX`), representing a transaction mined only on a non-canonical side chain (`height == -1` from node RPC), distinct from `0` (mempool) and `NOT_FOUND`.
* **Torn read**: an observation spanning inconsistent chain tips, forks, or readiness states across multiple index reads or RPC calls (such as `GetLatestBlock`, `GetAddressUtxos`, `GetTaddressTransactions`, `GetTaddressBalanceStream`, and `GetBlockRange`).
* **Conformance property**: a statement about a protocol surface, parser, indexer, or wallet sync engine that a test checks, with a method, a pass condition, a negative control, and a tier.
* **Negative control**: a deliberately broken implementation, build-tag fault, or observed codebase defect on which the test of a property fails, establishing that the test detects the targeted violation.
* **Tier**: the cadence at which a property's test executes: `pull request`, `nightly`, or `release`.


# Abstract

The PQ transparent protocol ZIP [^pq-protocol], ZIP 248 [^zip-0248], and the companion wallet conformance ZIP [^zips-45] define post-quantum (PQ) transparent outputs, v7 transaction bundles, and wallet signer/budget invariants. Light wallets, however, cannot verify on their own whether an indexer omitted PQ-only transactions, misnumbered shared outpoints, served torn blocks during a chain reorganization, or echoed stale UTXO sets—and indexers cannot enforce whether wallets retain complete spend histories, discard aborted streams, or avoid re-issuing spent keys.

This ZIP specifies normative rules and verifiable conformance properties for `lightwallet-protocol` [^lwp-pq], v7 + PQ compact parsers, `CompactTxStreamer` indexers (`ztreamer` and `lightwalletd`), cross-indexer differential parity, and wallet PQ synchronization (`compact` Path A and `history` Path B). Every normative rule maps to one or more conformance properties paired with concrete negative controls derived from audited implementation drifts and adversarial fault models.


# Motivation

An audit of `lightwallet-protocol`, `zips`, `common`, `ztreamer`, `lightwalletd`, `wallet-libraries`, `vizor-wallet`, and experimental `pq-exp/*` wallets uncovered concrete protocol drifts and sync vulnerabilities that silently corrupt balances, break privacy, cause key reuse, or permanently exhaust Bonsai signing budgets:

* **Silent PQ drops and omitted `GetBlock` transparent pools.** `ztreamer` (`origin/master`, `61ffb35`) dropped `PoolType.PQ_TRANSPARENT = 5`, `CompactTx.{pqVin, pqVout}`, and `CompactPqTxOut` in `8933e7e`, advertises `lightwalletProtocolVersion = "v0.6.0"` alongside `pqTransparentSupport = true`, skips transparent bundle `0` in `v7.rs`, drops PQ-only v7 transactions in `CompactTransaction::has_payload()`, rejects `PQ_TRANSPARENT` on `GetBlockRangeNullifiers`, and omits **all** transparent pools (`vin`, `vout`, `pqVin`, `pqVout`) from `GetBlock`. Meanwhile `lightwalletd` (`42d430e`) fails to reject `PQ_TRANSPARENT` on `GetBlockRange` and `GetMempoolTx` when `!PQSupport()`, emits `codes.Unknown` on `POOL_TYPE_INVALID`, and silently ignores unknown `PoolType(99)`.
* **32-byte vs 33-byte receiver and unknown-scheme drift.** `valargroup/zips#42`, `common#812` (`70148e5a`), `lightwalletd` (`989fe2c`), and `ztreamer` (`d8d1e6d`) enforce 33-byte `0x04` receivers (`scheme || commitment`), yet `lightwallet-protocol` (`2535f50`) still documents 32 bytes in `service.proto`, and `ztreamer`'s `PqLock::new` rejects unknown format-0 schemes (`scheme != 1`) with `INVALID_ARGUMENT` before `UNIMPLEMENTED` capability gating.
* **Missed spends causing key reuse, restore fund loss, and burned signing units.** Under `lightwallet-protocol` `origin/pr-1` commit `c6d1f53`, `GetPqReceiverHistory` omits spends of coins created before `range.start`. Any wallet scanning incrementally without full-range or UTXO/compact reconciliation misses spends, attempts double-spends, and permanently burns irreplaceable Bonsai signing units (`budget-10` in [^zips-45]). Similarly, UTXO-only discovery or lowering `highest_used` on reorgs causes key reuse and fails to advance restore windows from settled spent keys, while `zodl-history` single-pass intra-block loops drop same-block spends when `lightwalletd` `e8beb6d` returns unordered `getaddresstxids` entries `[tx_spend, tx_fund]`.
* **Reorganization races, deep-reorg wedges, and torn reads.** `lightwalletd` `e8beb6d` (`GetPqReceiverHistory`) allowed stale `s.cache` reads when tail matches were empty and failed on >100-block `Fork A -> Fork B -> Fork A` double-reorgs (either omitting Fork `A` transactions or streaming foreign Fork `B` rows and exiting `OK`). On `42d430e`, `blockIngestorParallel` misses same-height reorgs and skips `ingestorTreeCache.Reorg`. In `ztreamer`, `poll_canonical_head` wedges deep reorg recovery (`HeadError::Window`) on a 1,000-block reorg extending to `T + 1`, `RemoteBackend` maps `-1` side-chain transactions to `NOT_FOUND` instead of `0xffffffffffffffff`, `address/mod.rs` bypasses `ensure_ready`, and `GetTaddressBalanceStream` runs per-item `.await` queries without tip pinning or alias-flood bounds.
* **Uncertified wallet state and shallow settlement depths.** `vizor-wallet-bonsai-fuzz` reads `pq_transparent_receipts` in `indexed_value`, `rows_on`, and pre-sign `signing_checks::inputs` without verifying `complete_tip()`, while `pq-exp/*` variants set settlement depth to `6` or `10` (instead of `1,000` linked blocks) and skip `chainName` / block-1 `prev_hash` checks before disclosing Mainnet PQ receivers.


# Privacy Implications

* **Receiver disclosure in Path B (`GetAddressUtxos`, `GetTaddressTransactions`, `GetPqReceiverHistory`).** Querying receiver-specific RPCs reveals every watched PQ commitment, the wallet's active window size $W$, and linkage across queried keys to the server. Wallets operating under a private ledger policy (`PrivateRequired`) MUST withhold all Path B calls and use Path A compact scanning (`PoolType.PQ_TRANSPARENT`) or PIR.
* **Zero-address disclosure in Path A (`compact`).** `GetBlockRange` with `PoolType.PQ_TRANSPARENT` reveals no PQ receivers, commitments, addresses, or txids to the server, while still requiring server capability and network-identity verification before accepting chain data.
* **Network-mismatch receiver leakage.** A Mainnet wallet that sends watched PQ receivers to a Testnet or Regtest server before checking `LightdInfo.chainName` and block `1`'s `prevHash` immediately exposes Mainnet commitments to an untrusted network endpoint.
* **Key reuse and address canonicalization.** Re-issuing a previously funded-and-spent PQ key links disparate external payments onto one public commitment. Canonical lowercase metadata-free reply encoding avoids leaking client expiry metadata or UI casing choices across repeated UTXO lookups.
* **Log, trace, and error redaction.** Unredacted `tu` addresses, 32-byte commitments, `txid`s, and raw transaction hex strings MUST NOT appear in server logs, wallet logs, diagnostic error strings, or test trace artifacts (`priv-3`, extending `key-7` in [^zips-45]).


# Requirements

* Indexers and clients MUST advertise and validate PQ protocol capabilities truthfully via `GetLightdInfo`, rejecting unsupported `PQ_TRANSPARENT` requests on `GetBlockRange`/`GetMempoolTx` while ignoring transparent pools on `GetBlockRangeNullifiers`.
* Parsers MUST enforce ZIP 248 (`0x8787A320`) + PQ-amended framing, strict map/variant invariants, conditional `lock_time`, canonical `CompactSize` allocation bounds, shared outpoint indexing `n + j`, safe v7 `CompactTx.fee` extraction, and proto3 `PqOutputData` message-presence semantics.
* PQ address lookup endpoints MUST implement ZIP 316 Revision 2 `tu`/`tutest`/`turegtest` parsing with 33-byte `scheme || commitment` items, BIP 350 case/padding strictness, `<= 256`-byte length bounds, `INVALID_ARGUMENT` precedence over `UNIMPLEMENTED`, and canonical lowercase metadata-free reply strings.
* Indexers MUST maintain atomic single-chain rollback across compact blocks, caches, `ingestorTreeCache`, address indexes, UTXOs, and mempool up to `MAX_BLOCK_REORG_HEIGHT` (`1,000` blocks), certify pinned `range.end` streams (`ABORTED` on reorgs/double-reorgs/stale cache), expose `0xffffffffffffffff` for side-chain transactions, and ensure embedded/remote/cross-indexer parity.
* Wallet sync engines MUST retain complete spend histories, reconcile Path A and Path B to identical state over any chain/reorg sequence, discard partial streams atomically, prevent key reuse across spends and reorgs, gate signing on certified tips, preserve signing-unit counts (`budget-10` [^zips-45]), and redact all sensitive identifiers from logs and traces.
* Every conformance property in this ZIP MUST have at least one executable negative control verifying that the test fails when the targeted requirement is violated.


# Non-Requirements

* Consensus signature script evaluation, Bonsai signature construction, and hardware device release checks, which are specified by the signature ZIP [^draft-bonsai], the PQ transparent protocol ZIP [^pq-protocol], and the companion wallet conformance ZIP [^zips-45].
* Authenticated header proof-of-work and transaction Merkle inclusion proofs (`settlement-6` in [^zips-45]; see "Open questions").
* Side-channel resistance and network-layer packet timing correlation between Tor and clearnet block downloads.


# Specification

Normative requirements below harmonize `lightwallet-protocol` (`v0.7.0-pq.0` `2535f50` and `origin/pr-1` `8602307`), ZIP 248 (`zip-0248.rst` `02f61925`), ZIP 316 Revision 2 (`valargroup/zips#42`, `common#812` `70148e5a`), and the companion wallet conformance ZIP [^zips-45]. Where current implementations or unmerged drafts diverge, protocol variants and open resolutions are explicitly noted.

## Capability Discovery & Protocol Negotiation

1. **`GetLightdInfo` capability flags (`cap-1`):**
   * `LightdInfo.lightwalletProtocolVersion` (field `18`) MUST accurately reflect the served `lightwallet-protocol` schema (e.g., `"v0.7.0-pq.0"` or successor when `PQ_TRANSPARENT`, `CompactPqTxOut`, and Revision 2 PQ address semantics are active; `"v0.6.0"` for pre-PQ baselines). Servers MUST NOT advertise `"v0.6.0"` while enabling PQ extensions, nor advertise `"v0.7.0-pq.*"` while omitting required wire fields.
   * `LightdInfo.pqTransparentSupport` (field `19`) MUST be `true` iff transparent address RPCs accept valid own-network PQ lookup addresses and populate `GetAddressUtxosReply.pq` (`PqOutputData`, field `7`).
   * `LightdInfo.pqReceiverHistorySupport` (field `20`, `origin/pr-1`) MUST be `true` iff `GetPqReceiverHistory` is served. A server MUST NOT set `pqReceiverHistorySupport = true` when `pqTransparentSupport == false`.
   * `LightdInfo.chainName` (field `4`) SHOULD distinguish `"main"`, `"test"`, and `"regtest"` (resolving `"test"` nodes whose genesis hash matches Regtest to `"regtest"` prior to probing PQ support, as in `lightwalletd` `42d430e`). Because legacy `GetBlock(0)` returns `INVALID_ARGUMENT` on `lightwalletd`, clients MUST verify both `chainName` and `GetBlock(1).prevHash == expected_genesis_hash` before sending PQ receivers.
2. **Pool-filter capability gating (`cap-2`..`cap-5`):**
   * A server that does not serve PQ transparent compact data MUST reject `GetBlockRange` and `GetMempoolTx` requests naming `PoolType.PQ_TRANSPARENT` (`5`) with `INVALID_ARGUMENT` or `UNIMPLEMENTED` (even when the requested range contains zero PQ transactions), NEVER returning `OK` with silently omitted PQ fields.
   * `GetBlockRangeNullifiers` MUST ignore `PoolType.TRANSPARENT` (`1`) and `PoolType.PQ_TRANSPARENT` (`5`), even when PQ is unsupported.
   * `POOL_TYPE_INVALID` (`0`) and any unrecognized integer `PoolType` in `BlockRange.poolTypes` or `GetMempoolTxRequest.poolTypes` MUST fail with `INVALID_ARGUMENT` (never `UNKNOWN` and never silent empty streams).
   * `GetBlock` MUST include all pools supported by the server (`vin`/`vout` and, when supported, `pqVin`/`pqVout`; succeeding `OK` with empty PQ lists if PQ compact is unsupported), whereas `GetBlockRange` and `GetMempoolTx` with empty `poolTypes` MUST default to shielded pools (`SAPLING`, `ORCHARD`, `IRONWOOD`).
3. **Address gating precedence & client pre-flight (`cap-6`, `cap-7`, `cap-9`):**
   * Address RPCs MUST validate syntax and active-network membership of **all** input strings before checking `pqTransparentSupport`: any malformed or wrong-network address (alone or mixed with valid addresses) MUST return `INVALID_ARGUMENT`. Only when all inputs are valid for the active network, at least one is a PQ lookup address, and `!pqTransparentSupport`, MUST a `v0.7.0-pq.0+` server return `UNIMPLEMENTED`.
   * Clients MUST verify `LightdInfo` before sending PQ pool flags, PQ addresses, or `GetPqReceiverHistory` requests, and MUST buffer streamed `GetPqReceiverHistory` rows and discard all rows on any non-`OK` termination.

<details>
<summary>

### Rationale for capability discovery and protocol negotiation
</summary>

In protobuf3, an older or non-PQ server deserializes `PQ_TRANSPARENT = 5` as an unknown enum value; if filtered silently to empty, a wallet syncing `[ORCHARD, PQ_TRANSPARENT]` concludes no PQ outputs or spends occurred, risking stale balances and double-spent signing units (`budget-10` [^zips-45]). Conversely, `GetBlockRangeNullifiers` explicitly discards all transparent pools, so rejecting shared default pool lists containing `PQ_TRANSPARENT` breaks shielded-only nullifier scans (`ztreamer` `blocks/mod.rs:76`). Validating all address strings before gating `!pqTransparentSupport` ensures corrupt checksums or cross-network addresses never masquerade as missing server capability, while fixing `lightwalletd` `989fe2c`'s `"tutest"` Regtest probe bug (`42d430e`).
</details>

## v7 & PQ Transaction Parsing

1. **ZIP 248 header and map invariants (`parse-1`, `parse-2`, `parse-10`):**
   * Targeting ZIP 248 [^zip-0248] + PQ (`common-v7-version-group-id` `d47b9892`, `lightwalletd` `989fe2c`), parsers MUST check `header == 0x80000007` (`fOverwintered = 1`, `version = 7`) and `nVersionGroupId == 0x8787A320`, rejecting provisional `0xFFFFFFF7`. Strict ZIP 248 header validators additionally enforce `nConsensusBranchId != 0` and `nExpiryHeight <= 499_999_999` (`0` disables expiry).
   * The three `CompactSize`-counted maps (`mValuePoolDeltas`, `mEffectBundles`, `mAuthBundles`) MUST enforce strictly increasing `bundleType`, nonzero `int64` deltas in `mValuePoolDeltas`, identical `bundleVariant` for any `bundleType` across maps, every `mAuthBundles` key present in `mEffectBundles`, rejection of unrecognized `bundleVariant != 0` on known bundles `0..=4`, opaque skipping of unknown `bundleType >= 7`, and registry bans (`mAuthBundles[1]` forbidden; strict ZIP 248 validators also ban `mEffectBundles[5..=6]` and `mAuthBundles[5..=6]`).
   * Every `CompactSize` MUST be minimal canonical encoding, counts MUST be bounded against remaining unread bytes using minimum element sizes (`10` delta, `3` bundle, `40` legacy in, `9` legacy out, `42` PQ out, `9` lockbox deposit, `2` miner signal, `96` Sapling spend, `756` Sapling output, `820` Orchard action) BEFORE allocation, initial slice pre-allocation MUST be capped (`maxV7MapPrealloc`), shielded bundle counts MUST be `< 2^16`, and bundle payloads and top-level transactions MUST leave zero trailing bytes.
2. **PQ-amended transparent bundle, conditional `lock_time`, and coinbase (`parse-3`..`parse-5`):**
   * `mEffectBundles[0]` (variant `0`) MUST ALWAYS encode `pq_in_count` and `pq_out_count` after `vout`, rejecting unamended ZIP 248 outputs-only transparent bundles lacking them, and rejecting all-zero empty transparent bundles (`tx_in + tx_out + pq_in + pq_out == 0`).
   * The 4-byte `lock_time` at the end of `mEffectBundles[0]` MUST be present if and only if `tx_in_count + pq_in_count > 0`.
   * Block `vtx[0]` MUST carry Coinbase bundle `1` (`mLockboxDeposits`, `vMinerSignals`, and 16B `pollDigest` iff `nMinerSignals > 0`), MAY include `pq_out`, MUST have `tx_in_count == 0` and `pq_in_count == 0`, and MUST NOT appear at `txIndex > 0`.
3. **Shared outpoint index `n + j`, pool separation, v7 `fee`, and proto3 defaults (`parse-6`..`parse-9`):**
   * Legacy outputs occupy indices `0..n-1` (`n = tx_out_count`); PQ output `j` occupies **`n + j`** in `CompactPqTxOut.index` (field `5`) and `GetAddressUtxosReply.index` (field `2`), even when `CompactTx.vout` is pruned (`poolTypes = [PQ_TRANSPARENT]`).
   * `CompactTx.vin` (`7`) / `vout` (`8`) MUST hold legacy I/O only (omitting coinbase null `vin`); `CompactTx.pqVin` (`10`) / `pqVout` (`11`) MUST hold PQ I/O only.
   * For non-coinbase v7 transactions, `CompactTx.fee` (`3`) MUST equal `-mValuePoolDeltas[5]` (`0` when bundle `5` is absent); for coinbase (`index == 0`), `CompactTx.fee` MUST be `0`; if non-coinbase `delta > 0` or `-delta > uint32::MAX` (including `i64::MIN`), `CompactTx.fee` MUST be omitted (`0`) without overflow or wraparound.
   * `PqOutputData.format == 0` is elided on proto3 wire encoding; PQ UTXOs MUST carry empty `script` and present `pq` sub-message, and consumers MUST check message presence (`pq != nil` / `Option::Some`), never `pq.format != 0`.

<details>
<summary>

### Rationale for v7 and PQ transaction parsing
</summary>

Moving `nLockTime` out of the v7 common header (`V7_HEADER_COMMON_BYTES = 8`) and placing `lock_time` inside transparent bundle `0` keyed on `tx_in_count + pq_in_count > 0` ensures PQ-only spends retain timelocks while outputs-only and shielded transactions omit unused bytes. Requiring explicit `0x00` `pq_in_count`/`pq_out_count` bytes prevents heuristic parsing ambiguities, while rejecting unknown `bundleVariant != 0` on wallet-relevant bundles `0..=4` stops silent output loss. Preserving `n + j` server-side lets `PrivateRequired` wallets scan `PQ_TRANSPARENT` alone without downloading legacy `scriptPubKey` outputs, and guarding `index == 0` and `> uint32::MAX` prevents coinbase fee deltas (`+sum_fees`) from wrapping `uint32` to ~`4.29e9`.
</details>

## Compact Blocks & Pool Filtering

1. **`GetBlock` vs `GetBlockRange` (`compact-1`, `compact-2`, `compact-6`, `compact-8`):**
   * `GetBlock` MUST return all active pools (`spends`, `outputs`, `actions`, `ironwoodActions`, `vin`, `vout`, and—when supported—`pqVin`, `pqVout`), across indexed blocks, volatile head, and node fallback above `visible_tip`.
   * `GetBlockRange` MUST treat `[start, end]` inclusively, streaming ascending when `start <= end` and descending when `start > end` with continuous `prevHash == hash` linkage, defaulting empty `poolTypes` to shielded pools, rejecting `POOL_TYPE_INVALID`/`PoolType(99)` with `INVALID_ARGUMENT`, and rejecting `PQ_TRANSPARENT` when PQ compact is unsupported (`UNIMPLEMENTED` or `INVALID_ARGUMENT`).
2. **Pool disjointness, retention, nullifiers, and wire parity (`compact-3`..`compact-5`, `compact-7`, `compact-9`):**
   * `TRANSPARENT` and `PQ_TRANSPARENT` MUST remain strictly disjoint; `CompactPqTxOut.index` MUST equal `n + j` even when `vout` is pruned; PQ-only v7 transactions (including coinbase PQ outputs) MUST be retained whenever `PQ_TRANSPARENT` is requested.
   * `GetBlockRangeNullifiers` MUST ignore `TRANSPARENT` and `PQ_TRANSPARENT` regardless of PQ capability and strip all transparent, PQ, output, ciphertext, and tree-size fields.
   * Any encoded-wire fast projector (`PoolSelection::project_encoded_block`) MUST produce byte-identical output to decode-filter-reencode across all `epk-shift` record versions.

<details>
<summary>

### Rationale for compact block rules
</summary>

`ztreamer` `origin/master` demonstrates four compact-block hazards: `GetBlock` reads shielded-only `EncodedBlockRecord` without calling `add_transparent_txs`, `CompactTransaction::has_payload()` drops PQ-only v7 transactions, `GetBlockRangeNullifiers` validates `PoolSelection::from_request` before pruning transparent pools (breaking wallets sharing one `poolTypes` list), and `v7.rs:81` only checks `bundleVariant == 0` on bundles `2..=4`. Enforcing all nine `compact-*` properties guarantees compact blocks remain complete, disjoint, and safe for zero-disclosure Path A scanning.
</details>

## Mempool & Broadcast

1. **`GetMempoolTx` (`mempool-1`..`mempool-3`, `mempool-5`):**
   * `GetMempoolTx` MUST classify coinbase via `isCoinbase()` (never `index == 0`), preserving `vin` and `pqVin` (`index == n + j` for `pqVout`), retaining PQ-only v7 mempool transactions iff `PQ_TRANSPARENT` is selected, and rejecting unsupported `PQ_TRANSPARENT` and invalid/unknown `PoolType`s.
   * `exclude_txid_suffixes` MUST exclude a mempool tx iff the suffix uniquely matches one transaction (returning all on collisions), validate `len(suffix) <= 32` and list limits (`20,000` handler / `40,000` codec) pre-RPC, and avoid mutating shared mempool slices.
   * Mined and reorg-evicted transactions MUST be evicted on refresh (never served indefinitely from stale caches or mid-refresh `getrawtransaction <txid> 0` blind spots).
2. **`GetMempoolStream` and `SendTransaction` (`mempool-4`, `mempool-6`):**
   * `GetMempoolStream` MUST include PQ-only v7 unmined transactions (`height == 0`), drop mined entries (`height != 0`), and close with `EOF` whenever `BestBlockHash` changes (including same-height reorgs).
   * `SendTransaction` MUST reject `len == 0` or `> 2,000,000` bytes pre-RPC (`INVALID_ARGUMENT`), forward node rejections as `SendResponse{ErrorCode != 0}`, map outages/warm-up/cancels to gRPC `UNAVAILABLE`/`DEADLINE_EXCEEDED`/`CANCELED` (never `UNKNOWN`), and return `ErrorCode: 0` with unquoted hex txid on acceptance.

<details>
<summary>

### Rationale for mempool and broadcast rules
</summary>

Stripping `vin` / `pqVin` via `index == 0`, dropping PQ-only v7 mempool txs, or failing to evict mined txs from `mempoolMap` prevents wallets from noticing in-flight or conflicted PQ spends—inducing double-spends that irreversibly consume signing units (`budget-10` [^zips-45]). Distinguishing consensus rejections (`SendResponse{ErrorCode != 0}`) from transport outages (`UNAVAILABLE`) ensures broadcast error handlers never leak JSON quotes or misclassify outages as `UNKNOWN`.
</details>

## Indexer PQ Address Parsing & Canonicalization

1. **ZIP 316 Revision 2 envelope and strict BIP 350 rules (`addr-1`..`addr-4`):**
   * Lookup parsing MUST cap strings at `<= 256` bytes, forbid whitespace trimming, enforce Bech32m (`Bech32mZip316`), accept pure lowercase or pure uppercase (`pq_only_uppercase`), reject mixed case and non-zero trailing 5-to-8-bit padding bits, accept ONLY Revision 2 `tu`/`tutest`/`turegtest` HRPs matching the active network (`WrongNetwork` -> `INVALID_ARGUMENT`), enforce `>= 38` raw decoded bytes before `F4Jumble^-1`, verify the trailing 16-byte `hrp || 0x00*` padding, and enforce minimal `CompactSize`, unique strictly ordered TLVs, and zero trailing bytes.
2. **33-byte `0x04` receiver, single-receiver constraint, metadata, and canonical echo (`addr-5`..`addr-8`):**
   * Typecode `0x04` MUST carry exactly **33 bytes** (`1B scheme || 32B commitment`), rejecting 0/20/32/34-byte payloads while retaining unknown format-0 `scheme` bytes (`pq_unknown_scheme`) as `ua_valid = true, lookup_eligible = true` in the address decoder (returning `UNIMPLEMENTED` if the backend indexes only `scheme == 1`, noting the open `origin/pr-1` `INVALID_ARGUMENT` divergence).
   * Lookup strings MUST hold **exact one** data item (`0x04`), rejecting `metadata_only` and multi-receiver UAs (including valid `orchard_and_pq`).
   * Expiry `0xE0` (4B) and `0xE1` (8B) MUST validate lengths, MUST be accepted past expiry and ignored during lookups, `0xC0..=0xDF` MUST be ignored, and `0xE2..=0xFC` MUST be rejected.
   * Replies naming PQ addresses (`GetAddressUtxosReply.address`) MUST echo the canonical lowercase, metadata-free single-receiver `tu`/`tutest`/`turegtest` string, and requests MUST deduplicate equivalent spellings by `(hrp, PqLock)`.
3. **Legacy vs PQ dispatch (`addr-9`):**
   * Legacy t-addresses and PQ `tu` addresses MUST validate without cross-contaminating `INVALID_ARGUMENT` vs `UNIMPLEMENTED`; over ranges without pre-range spends, `GetTaddressTransactions`, `GetPqReceiverHistory`, and `CompactBlock(PQ_TRANSPARENT)` MUST return identical receipt/spend sets.

<details>
<summary>

### Rationale for indexer PQ address rules
</summary>

`F4Jumble` memory/CPU scales with input size, making the `256`-byte cap mandatory against gRPC DoS payloads (`pq_over_length_cap`). Enforcing pure uppercase and zero trailing Bech32m padding bits closes two divergences in upstream `zcash_address 0.14`. Encoding `scheme || commitment` (33 bytes) binds signature scheme identity into every address, keeping unknown schemes intact in UA parsers aligns with `address-3` [^zips-45], and stripping expiry/casing on echo ensures deduplicated matching in light wallets.
</details>

## Transparent UTXO & Balance Queries

1. **Coin representation and outpoint offsets (`utxo-1`..`utxo-3`):**
   * `GetAddressUtxosReply` MUST set `script` empty and `pq` populated (`PqOutputData`) for PQ coins, set `pq == None` for legacy coins, accept mixed legacy+PQ address sets returning their exact union and summed balance, set PQ `index = n + j`, and fail with `OUT_OF_RANGE` if `index > i32::MAX` or `valueZat > i64::MAX`.
2. **Sorting, pagination, limits, and stream parity (`utxo-4`..`utxo-7`):**
   * `GetAddressUtxos` and `GetAddressUtxosStream` MUST return identical height-sorted results (`OutputLocation` order), filtering `height >= startHeight` and slicing `maxEntries`.
   * Servers MUST enforce raw input count limits (preventing duplicate/alias F4Jumble CPU DoS on `GetTaddressBalanceStream` and unbounded unary `GetTaddressBalance`), deduplicate aliases, validate legacy and PQ network membership, and satisfy `GetTaddressBalance == GetTaddressBalanceStream == sum(GetAddressUtxos)` at a shared tip.

<details>
<summary>

### Rationale for UTXO and balance rules
</summary>

Because `RemoteBackend` forwards remote `getaddressutxos` responses without sorting (`ztreamer` `state_backend.rs:200-215`), `GetTaddressBalance` has no address cap, `GetTaddressBalanceStream` counts only distinct `seen` entries (`grpc.rs:152-171`) while lacking cross-iteration tip locks, and `TransparentAddress::parse` omits legacy network validation, enforcing `utxo-1..utxo-7` guarantees deterministic pagination, DoS protection, and balance consistency.
</details>

## Backend Parity & Probing

1. **Embedded vs Remote parity and capability tracking (`backend-1`, `backend-2`):**
   * `InProcessBackend` and `RemoteBackend` MUST return identical outputs and compatible error codes across identical chains (including empty address lists and pruned states).
   * `RemoteBackend` MUST propagate startup transport errors and detect remote node restarts/upgrades changing PQ index availability or Regtest activation heights rather than caching startup `PROBE_LOCK` results forever.
2. **Tip atomicity, consistency, and malformed node guardrails (`backend-3`..`backend-6`):**
   * Mixed legacy+PQ queries (`address_balance`, `address_utxos`, `GetTaddressBalanceStream`) MUST read from one consistent tip (`read_pair_at_one_tip` / pinned tip) or fail closed (`UNAVAILABLE`/`ABORTED`).
   * Address RPCs MUST respect `HeadFollower` `ready` (`begin_recovery()`), check `start <= tx.height <= end` and fail with `ABORTED` on reorgs, match `GetBlock` node fallback with indexed `CompactBlock` bytes, enforce snapshot attestation consistency, and reject malformed scripts, wrong networks, or unrequested addresses from remote nodes (`INTERNAL`).

<details>
<summary>

### Rationale for backend parity and probing
</summary>

`InProcessBackend` and `RemoteBackend` implement separate code paths; without explicit parity rules, `RemoteBackend` can return unsorted UTXOs, cache stale startup PQ support across remote node upgrades, ignore `HeadFollower` recovery readiness, or expose 1-second `visible_tip` vs live Zakura tip skew (`address/mod.rs`).
</details>

## Receiver History Queries

1. **`GetPqReceiverHistory` preconditions, certification, and ordering (`hist-1`..`hist-6`, `hist-8`):**
   * `GetPqReceiverHistory` MUST return `UNIMPLEMENTED` when `!pqReceiverHistorySupport`, enforce `BoundedCodec` limits (`maxDecodedPoolTypes = 1,000`) without imposing `maxTaddrTxBlockSpan`, and reject invalid `receiver`/`range` shapes (`start.hash` non-empty, `end.hash != 32B`, `start > end`, non-empty `poolTypes`, `format != 0`, `commitment != 32B`) with `INVALID_ARGUMENT`.
   * Successful EOF (`OK`) MUST certify single-chain completeness ending at `(range.end.height, range.end.hash)` verified against live node state (never trusting stale `BlockCache` on empty tails), emitting each matching mined tx **at most once** in strict ascending `(height, block_tx_index)` order (`tx_fund` before same-block `tx_spend`) and excluding mempool (`0`) and side-chain (`0xffffffffffffffff`) transactions.
   * Any stale cache, mid-stream reorg, >100-block `A -> B -> A` double-reorg (early or delayed after row emission), missing tx, or out-of-range height MUST terminate with `ABORTED`, and clients MUST discard all rows from non-`OK` streams.
2. **Pre-range spend variants and `GetTaddressTransactions` (`hist-7`, `hist-9`):**
   * `GetPqReceiverHistory` (`c6d1f53`) follows Variant A (`in-range created only`), whereas `GetTaddressTransactions` / `GetTaddressTxids` follow Variant B (`all spends in range`), enforce tip bounding for omitted/`0` `range.end`, reject `start > end` with `INVALID_ARGUMENT`, canonicalize PQ addresses, and abort with `ABORTED` on reorg skew.

<details>
<summary>

### Rationale for receiver history rules
</summary>

Auditing `lightwalletd` `e8beb6d` and `ztreamer` `298e49f` revealed that unpinned `GetTaddressTransactions` suffers TOCTOU fork splits, `pqTailBlocks` trusted `s.cache` without checking `range.end` on the node, `checkPqBoundary` missed >100-block `A -> B -> A` double-reorgs (including streaming foreign `tx_B` before returning `OK`), `pqIndexRows` lacked deduplication and trusted unordered `getaddresstxids` within a height, and `ztreamer` `298e49f` starved `RangeLimit` (`16` slots) with sequential $O(N)$ `getblock` calls. Closing these paths makes `GetPqReceiverHistory` reorg-safe.
</details>

## Chain Reorganizations & Snapshot Atomicity

1. **Atomic server rollback and deep-reorg recovery (`reorg-1`, `reorg-2`, `reorg-6`):**
   * On any reorganization at ancestor $h_a$ (including same-height `BestBlockHash` replacements and deep reorgs up to `MAX_BLOCK_REORG_HEIGHT = 1,000` extending past `old_tip`), indexers MUST atomically replace compact blocks, `hash_to_height`, tree frontiers/`ingestorTreeCache`, address indexes, UTXOs, and mempool state, failing closed (`UNAVAILABLE`) while recovering.
2. **Mid-stream aborts, fork-height sentinel, and multi-RPC torn-read protection (`reorg-3`..`reorg-5`, `reorg-7`, `reorg-8`):**
   * `GetBlockRange`, `GetBlockRangeNullifiers`, `GetPqReceiverHistory`, and `GetTaddressTransactions` MUST verify parent-hash/chain-pin continuity and height bounds, aborting with `ABORTED` (or `UNAVAILABLE` on `GetBlockRange` recovery) before emitting unlinked or out-of-range rows.
   * `GetTransaction` MUST return `0` for mempool, `0xffffffffffffffff` for side-chain (`height = -1`), `0 < h < 0xffffffffffffffff` for best-chain mined, and `NOT_FOUND` iff unknown. Wallets MUST treat `0xffffffffffffffff` as orphaned without confirmation underflow.
   * Multi-RPC sequences (`GetLatestBlock -> GetTaddressTransactions -> GetAddressUtxos -> GetBlockRange`) MUST fail closed on tip skew, `HeadFollower` lag, or `A -> B -> A` UTXO/history mismatch, and interrupted wallet rescans MUST keep balance, history UI, and `signing_checks::inputs` fail-closed.
3. **Wallet reorg rollback and atomic stream discard (`reorg-9`..`reorg-12`):**
   * Reorgs dropping receipts or spends MUST revert UTXOs/settlement atomically without lowering `highest_used` or signing counts, clear sidecar completion caches from birthday, enforce `1,000`-block linked settlement for window expansion, and converge identically across `compact` and `history` sync.

<details>
<summary>

### Rationale for reorganization and snapshot atomicity
</summary>

`ztreamer` `poll_canonical_head` (`crates/sync/src/head/mod.rs:177`) wedges at `height - start == MAX_BLOCK_REORG_HEIGHT` on a 1,000-block reorg extending to `T + 1`, `RemoteBackend` collapses side-chain `-1` to `NOT_FOUND` (`fetched_transaction.rs:34`), `lightwalletd` `blockIngestorParallel` misses same-height reorgs and `ingestorTreeCache.Reorg`, and `vizor-wallet-bonsai-fuzz` leaves `pq_transparent_receipts` readable during interrupted rescans. These rules close every cross-layer reorg seam.
</details>

## Cross-Indexer Differential Parity

1. **Semantic equivalence across `ztreamer` embedded, `ztreamer` remote, and `lightwalletd` (`parity-1`..`parity-6`):**
   * On identical chains, UTXOs, mempools, and capability flags, all three indexers MUST produce identical normalized `CompactBlock` projections, UTXOs/balances, history streams, canonical PQ address validation, `"regtest"` `chainName`, mempool/broadcast outputs, post-reorg `GetTreeState`/chain views, and compatible gRPC error codes (`INVALID_ARGUMENT`, `UNIMPLEMENTED`, `OUT_OF_RANGE`, `NOT_FOUND`, `ABORTED`, `UNAVAILABLE`).
   * Normalization MAY ignore non-semantic metadata (`LightdInfo.{version, vendor, gitCommit, branch, buildDate, buildUser, zcashdBuild, zcashdSubversion}` and optional `CompactOrchardAction.ephemeralKeyShifted`), never chain state, capability flags, or error semantics.

<details>
<summary>

### Rationale for cross-indexer parity
</summary>

Wallets switch transparently across `lightwalletd`, `ztreamer` embedded, and `ztreamer` remote. Any unaligned error code, non-canonical echo, missing pool filter, or reorg blind spot breaks wallets on one indexer while passing on another.
</details>

## Wallet PQ Synchronization & Spend History

1. **Complete spend history, pre-range spends, and intra-block linking (`sync-1`..`sync-3`):**
   * Wallets MUST persist complete funding and spending lifecycles (`txid`, `n + j`, value, mined height, `spent_by`, `spent_height`) for all watched keys `0..discovery_end`, fail closed on auxiliary UTXO mismatches, query Path B non-incrementally from `max(birthday, nu8_activation)` (rejecting incremental `start > max(birthday, nu8_activation)` without silent backfill, and failing explicitly on unresolvable pre-`start` spends), link outputs before spends across same-block and intra-block chains, handle mid-batch gap-limit expansion, and reject duplicate mined spends (`data_loss`).
2. **Atomic commit, fail-closed checks, and Path A/B convergence (`sync-4`..`sync-6`):**
   * Wallets MUST discard partial streams on error, bound `ABORTED` loops at `MAX_ABORTED_RETRIES`, gate balance/issuance/UI history/`signing_checks::inputs` behind unanimous `complete_tip()`, check `blocks[0]` `prev_hash` and `checkpoint.block_hash`, use `BranchId::for_height` and configured wallet network, tolerate sibling unknown PQ schemes (`0x7f`), and converge identically across `compact` (Path A) and `history` (Path B).

<details>
<summary>

### Rationale for wallet synchronization and spend history
</summary>

UTXO-only discovery or silent dropping of pre-`start` spends (`wallet-libraries @ 8e36827:226`) hides historical usage and misses spends, causing both address reuse and double-spend signing-unit loss. Single-pass `zodl-history` loops miss out-of-order same-block spends, hardcoded `BranchId::Nu8` breaks post-NU8 upgrades, strict sibling-scheme parsers crash on `0x7f`, and `PQ_SETTLEMENT_DEPTH = 6` or `10` allows shallow reorgs to strand keys.
</details>

## Key-Reuse Prevention & Budget Preservation

1. **Monotonic non-reuse and settled-only window advancement (`reuse-1`, `reuse-2`):**
   * Wallets MUST treat every key that was ever issued or received an output (even if spent or reorged) as used (`highest_used` / `issued_end` never lowered to re-issue as `Fresh`), gate issuance on `SyncRequired`, propagate explicit `Reused` flags across FFI/UI boundaries, and advance `discovery_end = (highest_settled + 1) + W` strictly from receipts settled by `1,000` parent-linked blocks—including keys whose coins are all spent.
2. **Stale spend protection and exit reserve (`reuse-3`, `reuse-4`):**
   * Proposal and signing MUST fail closed with zero reserved signing units whenever coverage is incomplete or live tip moved; rejected/failed broadcasts MUST retain their reserved signing units (`budget-10` [^zips-45]); pending reserved coins (`retryable_in_flight`) MUST be excluded from new proposals; and receiver issuance and change routing to key `k` MUST halt whenever `C - reserved_units(k) <= unspent_unreserved(k) + retryable_in_flight(k)` (`budget-9` [^zips-45]).

<details>
<summary>

### Rationale for anti-reuse and budget preservation
</summary>

Every wasted signature against a stale UTXO or duplicate in-flight coin burns a finite Bonsai signing unit from the key's copy share (`2^17` regular / `2^24` high-volume), while shrinking `highest_used` on reorg or skipping `SyncRequired` on restore re-exposes previously used addresses.
</details>

## Indexer Disclosure & Sync Privacy

1. **Pre-dispatch gating, Path A zero-disclosure, and log redaction (`priv-1`..`priv-3`):**
   * Before sending any PQ receiver, commitment, address, or txid to an indexer, wallets MUST check durable `TransparentLedgerMode` policy (failing closed on `None` or `PrivateRequired`), `LightdInfo` capability flags, and `chainName` + block `1` `prevHash`.
   * Path A (`PoolType.PQ_TRANSPARENT`) MUST operate under `PrivateRequired` with zero outbound receiver, commitment, or txid disclosures.
   * Logs, tracing spans, debug strings, and error outputs MUST contain zero unredacted `tu` addresses, 32-byte commitments, 33-byte receivers, `txid`s, or raw transaction hex strings.

<details>
<summary>

### Rationale for indexer disclosure and sync privacy
</summary>

Experimental Path B wallets (`vizor-history`, `zkool2-history`, `zodl-history`) omitted `chainName` and block-1 `prev_hash` checks, leaking Mainnet commitments to mismatched Testnet/Regtest servers, while `zkool2-history/net/lwd.rs:128-138` logged `txid` and `raw_hex_first120` in `debug!`. Enforcing `priv-1`..`priv-3` guarantees privacy boundaries hold under faults and network misconfigurations.
</details>

# Conformance properties

## Summary

| ID | Title | Tier | Changes under |
|----|-------|------|---------------|
| `cap-1` | `LightdInfo` capability invariants and version truthfulness | pull request | v0.6.0, v0.7.0-pq.0, v0.7.0-pq.1, origin/pr-1 |
| `cap-2` | `PQ_TRANSPARENT` refusal when unsupported in `GetBlockRange` and `GetMempoolTx` | pull request | v0.7.0-pq.0 |
| `cap-3` | `GetBlockRangeNullifiers` ignores `TRANSPARENT` and `PQ_TRANSPARENT` | pull request | v0.7.0-pq.0 |
| `cap-4` | Invalid and unknown `PoolType` rejection with `INVALID_ARGUMENT` | pull request | |
| `cap-5` | `GetBlock` vs `GetBlockRange` default pool selection | pull request | v0.6.0, v0.7.0-pq.0 |
| `cap-6` | `UNIMPLEMENTED` on valid PQ address when `pqTransparentSupport` is false | pull request | v0.7.0-pq.0, v0.7.0-pq.1 |
| `cap-7` | `INVALID_ARGUMENT` precedence on malformed or wrong-network PQ strings regardless of PQ support | pull request | |
| `cap-8` | `GetPqReceiverHistory` gating, request validation, and `ABORTED` reorg certification | nightly | history (origin/pr-1), scheme != 1 policy |
| `cap-9` | Client pre-flight checks and partial stream discard | pull request | compact, history |
| `parse-1` | ZIP 248 header constraints (`0x8787A320`), branch ID, expiry range, and `0xFFFFFFF7` rejection | pull request | framing-only vs strict ZIP 248 header |
| `parse-2` | ZIP 248 map ordering, nonzero deltas, variant consistency, auth pairing, and registry bans | pull request | framing-only vs strict ZIP 248 registry |
| `parse-3` | PQ-amended transparent bundle rejects unamended v7 and empty bundles | pull request | |
| `parse-4` | Conditional `lock_time` presence on `tx_in_count + pq_in_count > 0` | pull request | |
| `parse-5` | Coinbase vs non-coinbase v7 PQ rules and `mLockboxDeposits` framing | pull request | |
| `parse-6` | Shared outpoint index `n + j` and invariance under `vout` pruning | pull request | v0.7.0-pq.0 |
| `parse-7` | Strict separation of `vin`/`vout` vs `pqVin`/`pqVout` and coinbase null input omission | pull request | v0.7.0-pq.0 |
| `parse-8` | v7 fee delta negation, coinbase zero fee, and `uint32` bounds | pull request | v0.7.0-pq.0 |
| `parse-9` | Proto3 zero-default `PqOutputData` (`format = 0`) distinction and empty `script` | pull request | v0.7.0-pq.0 |
| `parse-10` | `CompactSize` bounds, non-minimal varints, trailing bytes, and shielded `< 2^16` cap | release | |
| `addr-1` | Network HRP gating, Revision 2 only, and 256-byte length cap | pull request | |
| `addr-2` | Bech32m checksum, BIP 350 case, no whitespace trim, and zero padding bits | pull request | |
| `addr-3` | Minimum 38-byte length and F4Jumble 16-byte HRP padding | pull request | |
| `addr-4` | Minimal `CompactSize` encoding, TLV uniqueness, and canonical item order | pull request | |
| `addr-5` | 33-byte PQ receiver (`scheme \|\| commitment`) and unknown scheme retention | pull request | 32B vs 33B receiver, scheme != 1 policy |
| `addr-6` | Single `0x04` receiver constraint for lookup eligibility | pull request | |
| `addr-7` | Metadata expiry (`0xE0`/`0xE1`) acceptance and `0xE2..0xFC` MUST-understand rejection | pull request | |
| `addr-8` | Lowercase metadata-free reply canonicalization | pull request | |
| `addr-9` | Transparent address dispatch and `compact` vs `history` equivalence | nightly | compact vs history (c6d1f53 pre-range spends) |
| `compact-1` | `GetBlock` includes all pools including PQ inputs and outputs | pull request | v0.6.0 vs v0.7.0-pq.0 |
| `compact-2` | `GetBlockRange` defaults to shielded and filters strictly by `poolTypes` | pull request | v0.7.0-pq.0 |
| `compact-3` | `TRANSPARENT` and `PQ_TRANSPARENT` are strictly disjoint | pull request | v0.7.0-pq.0 |
| `compact-4` | `CompactPqTxOut.index` equals `n + j` even with `vout` pruned | pull request | v0.7.0-pq.0 |
| `compact-5` | PQ-only v7 transactions are retained when `PQ_TRANSPARENT` is requested | pull request | v0.7.0-pq.0 |
| `compact-6` | `GetBlockRange` honors inclusive ascending and descending order and hash linkage | pull request | |
| `compact-7` | `GetBlockRangeNullifiers` ignores `PQ_TRANSPARENT` and strips PQ fields | pull request | v0.7.0-pq.0 |
| `compact-8` | Non-PQ server rejects `PQ_TRANSPARENT` in `GetBlockRange` | pull request | v0.7.0-pq.0 |
| `compact-9` | Encoded wire projection equals decoded protobuf projection | pull request | epk-shift (v1 vs v2 records) |
| `utxo-1` | PQ coins set empty `script` and populated `pq`; legacy coins do the inverse | pull request | |
| `utxo-2` | Mixed legacy and PQ address queries return exact union and summed balance | pull request | |
| `utxo-3` | PQ UTXO `index` equals `n + j` and out-of-range indices fail with `OUT_OF_RANGE` | pull request | |
| `utxo-4` | `GetAddressUtxos` and stream match, sort by chain height, and paginate strictly | pull request | |
| `utxo-5` | PQ replies echo canonical lowercase `tu` address and deduplicate request spellings | pull request | 32B vs 33B receiver |
| `utxo-6` | PQ address validation, `UNIMPLEMENTED` gating, and address limits hold uniformly | pull request | |
| `utxo-7` | `GetTaddressBalance` and stream equal exact UTXO sum at a shared tip | pull request | |
| `backend-1` | Embedded and remote backends agree on all PQ queries and status codes | pull request | |
| `backend-2` | Remote PQ capability probe tracks backend upgrades and rejects downgrades | nightly | |
| `backend-3` | Compact index, node fallback, and snapshot attestation stay consistent with PQ state | nightly | |
| `backend-4` | Mixed legacy/PQ balance and UTXO reads are atomic across tip transitions | nightly | |
| `backend-5` | Remote backend rejects malformed PQ scripts, wrong networks, and unrequested addresses | pull request | |
| `backend-6` | `GetBlock` node fallback matches indexed compact block serialization | pull request | |
| `hist-1` | `GetPqReceiverHistory` certifies completeness to pinned `range.end` | pull request | history (origin/pr-1) |
| `hist-2` | Reorgs, missing/side-chain txs, and deep double-reorgs return `ABORTED` | pull request | history (origin/pr-1) |
| `hist-3` | `GetPqReceiverHistory` rejects malformed/unsupported requests | pull request | 32B vs 33B, scheme != 1 policy |
| `hist-4` | Streaming rows are discarded atomically on any non-`OK` termination | pull request | |
| `hist-5` | History rows are deduplicated and strictly chain-ordered | pull request | |
| `hist-6` | Mempool transactions are excluded and mined heights verified | pull request | |
| `hist-7` | Pre-range spend semantics match variant and protect incremental sync | pull request | in-range created only vs all spends in range |
| `hist-8` | `BoundedCodec` caps `range.poolTypes` without imposing multi-year span caps | pull request | |
| `hist-9` | `GetTaddressTransactions` / `GetTaddressTxids` endpoint, canonicalization, and error parity | pull request | |
| `mempool-1` | `GetMempoolTx` retains legacy `vin` and PQ `pqVin` inputs | pull request | v0.7.0-pq.0 |
| `mempool-2` | `GetMempoolTx` honors `PQ_TRANSPARENT` disjointness and capability gating | pull request | v0.7.0-pq.0 compact vs v0.6.0 |
| `mempool-3` | `GetMempoolTx` suffix exclusion handles collisions and bounds | pull request | |
| `mempool-4` | `GetMempoolStream` includes PQ-only v7 txs and closes on tip change | pull request | |
| `mempool-5` | Mined and reorg-evicted transactions are evicted from mempool RPCs | pull request | |
| `mempool-6` | `SendTransaction` validates sizes and distinguishes rejections from outages | pull request | |
| `parity-1` | `CompactBlock` parity across indexers (`GetBlock`, `GetBlockRange`, nullifiers) | nightly | v0.7.0-pq.0 compact |
| `parity-2` | UTXO and balance parity across indexers (mixed legacy + PQ) | pull request | |
| `parity-3` | Receiver history parity across indexers | nightly | in-range created only vs all spends in range |
| `parity-4` | Canonical PQ address acceptance and `Regtest` naming parity | pull request | 32B vs 33B, scheme != 1 acceptance |
| `parity-5` | Mempool and broadcast parity across indexers | nightly | v0.7.0-pq.0 compact |
| `parity-6` | Reorg recovery and malformed-request status-code parity | nightly | |
| `sync-1` | Complete spend-history retention and UTXO reconciliation | pull request | Path A, Path B |
| `sync-2` | Pre-range spends, non-incremental history, and birthday regression | pull request | Path A incremental vs Path B non-incremental |
| `sync-3` | Same-block receive+spend, intra-block chains, shared outpoints, and duplicate spends | pull request | Path A, Path B |
| `sync-4` | Partial-stream discard, mid-stream `ABORTED`, retry exhaustion, and atomic checkpointing | pull request | Path A, Path B |
| `sync-5` | Reorg consistency, stale-receipt isolation, chain continuity, `BranchId`, and unknown schemes | pull request | Path A, Path B |
| `sync-6` | Compact (Path A) vs History (Path B) differential state-machine equivalence | nightly | Path A vs Path B (W=3/D=4 PR; W=10/D=1000 nightly) |
| `reuse-1` | No receiver re-issuance after historical spend, reorg, or unsynced restore | pull request | |
| `reuse-2` | Restore window advancement from settled spent receipts only | pull request | |
| `reuse-3` | Stale sync / missed spend blocks signing and protects signing-unit copy share | pull request | |
| `reuse-4` | Exit reserve accuracy across unconfirmed, mined, and cancelled spends | pull request | |
| `priv-1` | Capability, network-identity, and privacy-mode gate before PQ receiver disclosure | pull request | Path B |
| `priv-2` | Path A compact sync discloses zero receivers/txids and works under `PrivateRequired` | pull request | Path A |
| `priv-3` | Zero unredacted receiver, commitment, txid, or raw-tx leaks in logs and errors | pull request | |
| `reorg-1` | Atomic rollback across compact cache, address index, UTXO set, and mempool | pull request | |
| `reorg-2` | Deep reorganization (>100 blocks, up to `MAX_BLOCK_REORG_HEIGHT`) recovery and readiness | pull request | |
| `reorg-3` | Mid-stream reorg aborts `GetBlockRange` and `GetBlockRangeNullifiers` without unlinked blocks | pull request | compact, legacy |
| `reorg-4` | Mid-stream, deep (>100), and double-reorg (`A->B->A`) certification in `GetPqReceiverHistory` | pull request | history (origin/pr-1) |
| `reorg-5` | Mid-stream reorg aborts `GetTaddressTransactions` and `GetTaddressTxids` on height or fork change | pull request | taddress |
| `reorg-6` | Tip-consistent `GetAddressUtxos` and `GetTaddressBalance` across mixed legacy and PQ sets | pull request | taddress |
| `reorg-7` | Fork-height sentinel `0xffffffffffffffff` vs mempool `0` vs `NOT_FOUND` in `GetTransaction` | pull request | |
| `reorg-8` | Torn-read detection across `GetLatestBlock -> GetTaddressTransactions -> GetAddressUtxos -> GetBlockRange` | pull request | taddress + compact |
| `reorg-9` | Wallet rollback of unsettled receipts and resurrected spends preserves signing counts | pull request | Path A, Path B |
| `reorg-10` | Pre-range spend reorg consistency across incremental `compact` vs `history` sync | pull request | compact vs history (c6d1f53) |
| `reorg-11` | Client atomically discards partial stream rows on mid-stream reorg abort | pull request | |
| `reorg-12` | Wallet rewind clears completion caches and enforces 1,000-block window settlement depth | nightly | unit subset on PR; full 1,000-block nightly |

## Format

Each property has an identifier made of a lowercase prefix naming its area and a number (such as `cap-1` or `reorg-4`), and carries these fields matching the companion wallet conformance ZIP [^zips-45]:

* **Requirement:** the rule or rules of this ZIP (and cited companion specifications) that the property tests.
* **Property:** the invariant or behavior checked by the test.
* **Method:** how the test constructs inputs, injects faults, or drives state machines.
* **Pass condition:** the exact outcome required from a conforming implementation.
* **Negative control:** a concrete broken implementation, build-tag toggle, or observed drift/attack on which the test fails.
* **Tier:** `pull request`, `nightly`, or `release`.
* **Protocol / Variant:** optional; states when behavior differs across protocol revisions (`v0.6.0` vs `v0.7.0-pq.0`), sync paths (`compact` vs `history`), pre-range spend semantics (`c6d1f53`), or open scheme-rejection variants.

A property run counts as conformance evidence only after running its negative control and observing failure on the exact assertion.

**Distinction from companion wallet ZIP identifiers:** This ZIP defines `96` properties across `13` protocol/indexer/sync prefixes (`cap-*`, `parse-*`, `addr-*`, `compact-*`, `utxo-*`, `backend-*`, `hist-*`, `mempool-*`, `parity-*`, `sync-*`, `reuse-*`, `priv-*`, `reorg-*`). The companion draft wallet ZIP (`valargroup/zips#45`) [^zips-45] separately defines signer, PCZT, UIVK, and hardware-device properties using the prefixes `key-*`, `context-*`, `release-*`, `budget-*`, `transaction-*`, `address-*`, `settlement-*`, and `device-*` (`key-7`, `budget-1..12`, `transaction-5`, `address-1..11`, `settlement-1..6`). Where this ZIP references those companion properties (for instance, explaining how a missed spend burns a signing unit under `budget-10`, how settlement requires linked scanned blocks under `settlement-1` and `settlement-2`, how unknown format-0 schemes align with `address-3`, or how receiver logging aligns with `key-7`), those companion IDs remain scoped to `valargroup/zips#45` and are not duplicated in this ZIP's property catalog.

## Coverage of indexer and sync correctness

Each failure vector in the specification maps to the properties in this catalog that detect and close it:

| Failure | Closing Properties |
|---------|--------------------|
| Capability lie, stale remote probe, or unsupported `PQ_TRANSPARENT` acceptance | `cap-1`, `cap-2`, `cap-3`, `cap-4`, `cap-5`, `cap-6`, `cap-7`, `cap-9`, `compact-8`, `mempool-2`, `backend-2` |
| Silent PQ drops, omitted `GetBlock` transparent pools, or v7 wire skew | `parse-1`, `parse-2`, `parse-3`, `parse-4`, `parse-5`, `parse-7`, `parse-8`, `compact-1`, `compact-2`, `compact-3`, `compact-5`, `compact-6`, `compact-7`, `compact-9`, `mempool-1`, `mempool-4`, `parity-1`, `parity-5` |
| Outpoint index corruption (`n + j` off-by-one under `vout` pruning) or proto3 default trap | `parse-6`, `parse-9`, `compact-4`, `utxo-1`, `utxo-3`, `sync-3` |
| 32-byte vs 33-byte receiver drift, unknown-scheme abort, or non-canonical UA echo | `addr-1`, `addr-2`, `addr-3`, `addr-4`, `addr-5`, `addr-6`, `addr-7`, `addr-8`, `utxo-5`, `parity-4`, `sync-5` |
| Non-atomic rollback, deep reorg wedge, double-reorg `A->B->A`, or mid-stream abort failure | `cap-8`, `hist-1`, `hist-2`, `hist-3`, `hist-4`, `hist-5`, `hist-6`, `hist-9`, `mempool-5`, `parity-3`, `parity-6`, `reorg-1`, `reorg-2`, `reorg-3`, `reorg-4`, `reorg-5`, `reorg-7`, `reorg-11`, `sync-4` |
| Torn multi-RPC reads, unsorted UTXOs, backend divergence, or malformed remote replies | `utxo-2`, `utxo-4`, `utxo-7`, `backend-1`, `backend-3`, `backend-4`, `backend-5`, `backend-6`, `parity-2`, `reorg-6`, `reorg-8` |
| Pre-range spend omission (`c6d1f53`) or Path A vs Path B sync divergence | `addr-9`, `hist-7`, `sync-1`, `sync-2`, `sync-6`, `reorg-10` |
| Key reuse, premature window settlement (< 1,000 blocks), or wasted signing units | `reuse-1`, `reuse-2`, `reuse-3`, `reuse-4`, `reorg-9`, `reorg-12` |
| Plaintext receiver disclosure on mismatched network or unredacted sensitive logs | `priv-1`, `priv-2`, `priv-3` |
| Unbounded codec, DoS inputs, suffix collisions, or oversized payload attacks | `parse-10`, `addr-1`, `utxo-6`, `hist-8`, `mempool-3`, `mempool-6` |

## Capability discovery and protocol negotiation properties

### cap-1: `LightdInfo` capability invariants and version truthfulness

* **Requirement:** "`GetLightdInfo` capability flags".
* **Property:** Across Mainnet, Testnet, and Regtest configurations (embedded and remote, PQ enabled and disabled), `(info.pqReceiverHistorySupport => info.pqTransparentSupport)` holds and `info.lightwalletProtocolVersion` matches the served wire contract.
* **Method:** Query `GetLightdInfo` across Mainnet, Testnet, and Regtest server configs with PQ support toggled and probe one `v0.7.0-pq.0` RPC to verify version truthfulness.
* **Pass condition:** No configuration yields `(pqReceiverHistorySupport && !pqTransparentSupport)`, and advertised wire features behave consistently with `lightwalletProtocolVersion`.
* **Negative control:** Advertising `lightwalletProtocolVersion = "v0.6.0"` alongside `pqTransparentSupport = true` (`ztreamer` `origin/master`), setting `pqReceiverHistorySupport = true` with `pqTransparentSupport = false`, or reporting `"v0.7.0-pq.0"` while diverging on 33-byte receivers (`lightwalletd` `common/common.go:55`).
* **Tier:** pull request.
* **Protocol / Variant:** `v0.6.0`, `v0.7.0-pq.0`, `v0.7.0-pq.1`, `origin/pr-1`.

### cap-2: `PQ_TRANSPARENT` refusal when unsupported in `GetBlockRange` and `GetMempoolTx`

* **Requirement:** "Pool-filter capability gating".
* **Property:** Whenever PQ compact data is unsupported, calling `GetBlockRange` (over populated or 0-tx ranges) or `GetMempoolTx` with `PQ_TRANSPARENT` fails with `INVALID_ARGUMENT` or `UNIMPLEMENTED`, while `GetBlock(h)` returns `OK` with shielded and legacy pools intact.
* **Method:** Send `GetBlockRange` (populated and empty-match ranges) and `GetMempoolTx` with `[PQ_TRANSPARENT]` and `[SAPLING, ORCHARD, PQ_TRANSPARENT]`, plus `GetBlock(h)`, against a server without PQ compact support.
* **Pass condition:** `GetBlockRange` and `GetMempoolTx` return `INVALID_ARGUMENT` or `UNIMPLEMENTED` with zero streamed items; `GetBlock(h)` returns `OK` with non-PQ pools intact and empty PQ lists.
* **Negative control:** `lightwalletd` `v0.7.0-pq.1` (`989fe2c`) when `!PQSupport()`: `GetBlockRange` (`common/common.go:980`) and `GetMempoolTx` (`frontend/service.go:932`) accept `PQ_TRANSPARENT` and return `OK` silently omitting PQ data.
* **Tier:** pull request.
* **Protocol / Variant:** `v0.7.0-pq.0`.

### cap-3: `GetBlockRangeNullifiers` ignores `TRANSPARENT` and `PQ_TRANSPARENT`

* **Requirement:** "Pool-filter capability gating" (`GetBlockRangeNullifiers`).
* **Property:** Calling `GetBlockRangeNullifiers` with `PQ_TRANSPARENT` and/or `TRANSPARENT` alongside shielded pools succeeds and returns the exact same nullifier stream as shielded pools alone, whether PQ is enabled or disabled.
* **Method:** Invoke `GetBlockRangeNullifiers` with `[SAPLING, ORCHARD]` vs `[TRANSPARENT, SAPLING, ORCHARD, PQ_TRANSPARENT]` under both `!pqTransparentSupport` and `pqTransparentSupport` configs.
* **Pass condition:** Both calls complete with gRPC `OK` and byte-identical nullifier `CompactBlock` sequences.
* **Negative control:** `ztreamer` `origin/master` (`61ffb35`, `crates/service/src/compact/blocks/mod.rs:76`): passes `GetBlockRangeNullifiers` through `PoolSelection::from_request`, rejecting `PQ_TRANSPARENT = 5` with `INVALID_ARGUMENT`.
* **Tier:** pull request.
* **Protocol / Variant:** `v0.7.0-pq.0`.

### cap-4: Invalid and unknown `PoolType` rejection with `INVALID_ARGUMENT`

* **Requirement:** "Pool-filter capability gating" (invalid and unknown enum values).
* **Property:** Passing `[0]`, `[SAPLING, 0]`, or `[99]` to `GetBlockRange` or `GetMempoolTx` returns `INVALID_ARGUMENT`, never `UNKNOWN` and never `OK` with an empty result.
* **Method:** Call `GetBlockRange` and `GetMempoolTx` with `poolTypes = [0]`, `[2, 0]`, `[99]`, and `len(poolTypes) > maxDecodedPoolTypes`.
* **Pass condition:** All invalid/unknown enum vectors return `INVALID_ARGUMENT` (and codec overflow bounds fail cleanly without panic).
* **Negative control:** `lightwalletd` `989fe2c`: `GetBlockRange` returns `codes.Unknown` via `fmt.Errorf` on `POOL_TYPE_INVALID` (`common/common.go:982-986`), and `CanonicalPoolTypes` (`common/common.go:893-911`) silently retains `PoolType(99)`.
* **Tier:** pull request.

### cap-5: `GetBlock` vs `GetBlockRange` default pool selection

* **Requirement:** "Pool-filter capability gating" (`GetBlock` vs `GetBlockRange` defaults).
* **Property:** On a block containing legacy transparent, PQ transparent, Sapling, Orchard, and Ironwood elements, `GetBlock(h)` populates `vin`/`vout`/`pqVin`/`pqVout` and shielded actions, while `GetBlockRange(h, h, [])` leaves `vin`, `vout`, `pqVin`, and `pqVout` empty.
* **Method:** Index a block containing legacy I/O, PQ I/O, and Orchard actions; compare `GetBlock(h)` against `GetBlockRange(h, h, poolTypes=[])`.
* **Pass condition:** `GetBlock(h)` includes all active pools (`vin`, `vout`, `pqVin`, `pqVout`, `actions`); `GetBlockRange(h, h, [])` omits all transparent and PQ fields while preserving shielded fields.
* **Negative control:** `ztreamer` `origin/master` (`61ffb35`, `crates/service/src/compact/blocks/mod.rs:21-44`): `GetBlock` returns `EncodedBlockRecord` / `ProtobufBlockRecord` without calling `add_transparent_txs`, dropping `vin`, `vout`, `pqVin`, and `pqVout`.
* **Tier:** pull request.
* **Protocol / Variant:** `v0.6.0`, `v0.7.0-pq.0`.

### cap-6: `UNIMPLEMENTED` on valid PQ address when `pqTransparentSupport` is false

* **Requirement:** "Address gating precedence & client pre-flight".
* **Property:** Across Mainnet (`tu1...`), Testnet (`tutest1...`), and Regtest (`turegtest1...`), when `pqTransparentSupport == false`, all six transparent address RPCs return gRPC `UNIMPLEMENTED` with zero partial results for `[valid_own_network_pq]` and `[valid_taddr, valid_own_network_pq]`.
* **Method:** Run Mainnet, Testnet, and Regtest servers with `pqTransparentSupport = false` and submit active-network `pq_only` UAs alone and mixed with valid legacy t-addresses to all transparent address RPCs.
* **Pass condition:** 100% of calls return `UNIMPLEMENTED`, including on Regtest even if `chainName` is unpatched or Darkside is active.
* **Negative control:** `lightwalletd` `v0.7.0-pq.1` (`989fe2c`, `common/pqsupport.go`): when `!supported && chain == "test"`, stores `hrps[0]` (`"tutest"`), causing Regtest `turegtest1...` to return `INVALID_ARGUMENT` (`WrongNetworkError`) before checking `!PQSupport()`.
* **Tier:** pull request.
* **Protocol / Variant:** `v0.7.0-pq.0`, `v0.7.0-pq.1`.

### cap-7: `INVALID_ARGUMENT` precedence on malformed or wrong-network PQ strings regardless of PQ support

* **Requirement:** "Address gating precedence & client pre-flight".
* **Property:** Under both `pqTransparentSupport == true` and `false`, malformed vectors (`pq_in_zu`, `orchard_and_pq`, `bad_checksum`, `pq_over_length_cap`, `pq_receiver_32_bytes_bare_commitment`) and wrong-network strings (`pq_wrong_network`), alone or mixed with a valid active-network PQ address, return `INVALID_ARGUMENT` rather than `UNIMPLEMENTED`.
* **Method:** Submit malformed, wrong-network, and mixed `[valid_own_network_pq, malformed_pq]` / `[valid_own_network_pq, wrong_network_pq]` batches from `pq_ua_lookup_vectors.json` across Mainnet/Testnet/Regtest with PQ toggled.
* **Pass condition:** Every malformed, wrong-network, and mixed invalid batch yields `INVALID_ARGUMENT`.
* **Negative control:** Prefix-checking `!pqTransparentSupport` before decoding addresses or early-returning `UNIMPLEMENTED` on the first valid PQ string in a mixed batch before validating remaining items.
* **Tier:** pull request.

### cap-8: `GetPqReceiverHistory` gating, request validation, and `ABORTED` reorg certification

* **Requirement:** "Receiver History Queries" and "`GetLightdInfo` capability flags".
* **Property:** 1) `!pqReceiverHistorySupport` -> `UNIMPLEMENTED`; 2) missing `receiver`/`range`/`start`/`end`, `format != 0`, `len(commitment) != 32`, non-empty `start.hash`, `len(end.hash) != 32`, `start.height > end.height`, or non-empty `poolTypes` -> `INVALID_ARGUMENT` (with `format == 0, scheme != 1` per variant); 3) valid streams emit each tx once in `(height, block_tx_index)` order (`tx_0` before same-block `tx_1`) with mined heights and zero mempool entries; 4) stale `BlockCache`, single reorg, or `>100`-block `A -> B -> A` double reorg (even after streaming `tx_B`) terminates with `ABORTED`.
* **Method:** Run the RPC precondition matrix (`pull request` subset), shuffled same-block `getaddresstxids` `[tx_1, tx_0]`, deduplication/mempool fault checks, stale empty-tail `BlockCache`, and active `A -> B -> A` (>100-block) reorgs before and after row emission.
* **Pass condition:** Invalid shapes fail with `INVALID_ARGUMENT`; valid runs emit deduplicated `(height, block_tx_index)` txs and end `OK`; all stale-cache, reorg, and `A -> B -> A` schedules terminate with `ABORTED`.
* **Negative control:** `lightwalletd` `e8beb6d:frontend/pqhistory.go` (preserves unordered `getaddresstxids`, skips node check on empty cache tail, emits `tx_B` before trailing `checkPqBoundary`), reverted `06990c3`, or `ztreamer` `#411` (`298e49f` reverted `62ad813`).
* **Tier:** nightly (`pull request` for RPC precondition matrix).
* **Protocol / Variant:** `history` (`origin/pr-1` `8602307` `scheme == 1` `INVALID_ARGUMENT` vs `address-3`-aligned `UNIMPLEMENTED` for unindexed `format == 0` schemes).

### cap-9: Client pre-flight checks and partial stream discard

* **Requirement:** "Address gating precedence & client pre-flight".
* **Property:** A client connected to a pre-PQ or `!pqTransparentSupport` server sends zero unauthorized PQ RPCs; a client whose `GetPqReceiverHistory` stream yields partial rows then `ABORTED` retains zero rows from that stream before retrying at a fresh tip.
* **Method:** Connect test clients to mock servers reporting `(v0.6.0, false)`, `(v0.7.0-pq.0, true, false)`, and a faulted `GetPqReceiverHistory` server emitting 2 rows then `ABORTED`, capturing RPC traffic and inspecting wallet state.
* **Pass condition:** Zero unauthorized PQ calls hit unsupported servers, and zero partial rows commit before retry succeeds.
* **Negative control:** A client eagerly inserting streamed `GetPqReceiverHistory` rows into SQLite row-by-row prior to stream `OK` EOF, leaving orphaned transactions after `ABORTED`.
* **Tier:** pull request.
* **Protocol / Variant:** `compact` (`PQ_TRANSPARENT`), `history` (`GetPqReceiverHistory`).

## v7 and PQ transaction parsing properties

### parse-1: ZIP 248 header constraints (`0x8787A320`), branch ID, expiry range, and `0xFFFFFFF7` rejection

* **Requirement:** "ZIP 248 header and map invariants".
* **Property:** Canonical `(0x80000007, 0x8787A320, branchId != 0, expiry <= 499_999_999)` succeeds; mutating `nVersionGroupId -> 0xFFFFFFF7`, clearing `fOverwintered`, or mutating `version -> 6|8` fails all parsers; `branchId == 0` or `expiry >= 500_000_000` fails strict ZIP 248 validators.
* **Method:** Parse canonical v7 transactions, then test mutations: (1) `0xFFFFFFF7`, (2) `header = 0x00000007`, (3) `header = 0x80000006|0x80000008` with `0x8787A320`, (4) `branchId = 0`, (5) `expiry = 500_000_000`.
* **Pass condition:** Canonical fixtures succeed; mutations (1)-(3) fail all parsers; (4)-(5) fail strict ZIP 248 validators (framing-only compact parsers defer (4)-(5) to full nodes).
* **Negative control:** `ztreamer` `origin/master` (`crates/chain/src/parser/mod.rs:22` `V7_GROUP_ID = 0xffff_fff7`), `common-bonsai-nu8` (`15ea544a`), and `lightwalletd` `ec48c79`, all using `0xFFFFFFF7` and 12-byte header `lock_time`.
* **Tier:** pull request.
* **Protocol / Variant:** `framing-only` vs `strict ZIP 248 header`.

### parse-2: ZIP 248 map ordering, nonzero deltas, variant consistency, auth pairing, and registry bans

* **Requirement:** "ZIP 248 header and map invariants".
* **Property:** Violating map ordering, zero delta, cross-map variant consistency, auth-without-effect, `bundleVariant != 0` on `0..=4`, or registry bans fails parsing; adding unknown `bundleType = 7` preserves bundles `0..=4`.
* **Method:** Run crafted byte mutations for each ZIP 248 map rule and `bundleVariant = 1` on bundles `0..=4`, plus an unknown `bundleType = 7` vector, across `common`, `lightwalletd`, and `ztreamer`.
* **Pass condition:** All map/variant violations fail closed; `mEffectBundles[5..=6]` fails strict ZIP 248 validators; `bundleType = 7` parses cleanly.
* **Negative control:** `ztreamer` `origin/master` `crates/chain/src/parser/v7.rs:81` skipping transparent bundle `0` regardless of `bundleVariant != 0` and omitting inner PQ framing.
* **Tier:** pull request.
* **Protocol / Variant:** `framing-only` vs `strict ZIP 248 registry`.

### parse-3: PQ-amended transparent bundle rejects unamended v7 and empty bundles

* **Requirement:** "PQ-amended transparent bundle, conditional `lock_time`, and coinbase".
* **Property:** Removing `pq_in_count`/`pq_out_count` from a legacy-outputs-only transparent bundle fails; encoding `[0, 0, 0, 0]` counts fails; encoding `[0, n>0, 0, 0]` succeeds.
* **Method:** Parse v7 transactions carrying one legacy output with (a) unamended layout lacking `pq_in_count`/`pq_out_count`, (b) `[0x00, 0x00]` PQ counts, and (c) `[0, 0, 0, 0]` all-zero counts.
* **Pass condition:** (a) and (c) fail cleanly; (b) succeeds.
* **Negative control:** Checking `if remaining > 0 { parsePQ }` instead of unconditionally requiring `pq_in_count`/`pq_out_count`, silently accepting unamended v7 or misinterpreting `lock_time`.
* **Tier:** pull request.

### parse-4: Conditional `lock_time` presence on `tx_in_count + pq_in_count > 0`

* **Requirement:** "PQ-amended transparent bundle, conditional `lock_time`, and coinbase".
* **Property:** All four `(tx_in > 0 | == 0, pq_in > 0 | == 0)` combinations parse iff `lock_time` matches `tx_in_count + pq_in_count > 0`, and inverted `lock_time` presence fails.
* **Method:** Test `(>0, 0)`, `(0, >0)`, `(>0, >0)`, and `(0, 0)` with non-empty outputs both with and without the 4-byte `lock_time`.
* **Pass condition:** All 4 matching encodings succeed; all 4 inverted `lock_time` mutations fail cleanly.
* **Negative control:** Putting `nLockTime` in the common v7 header (`ztreamer` `feat/v7-compact-parser` `05e575e`, `common-bonsai-nu8` `15ea544a`, `lightwalletd` `ec48c79`) or checking only `tx_in_count > 0` while forgetting `pq_in_count > 0`.
* **Tier:** pull request.

### parse-5: Coinbase vs non-coinbase v7 PQ rules and `mLockboxDeposits` framing

* **Requirement:** "PQ-amended transparent bundle, conditional `lock_time`, and coinbase".
* **Property:** Valid v7 coinbase transactions with `pq_out` and `mLockboxDeposits` parse; missing coinbase bundle at index `0`, coinbase bundle at `index > 0`, `mAuthBundles[1]`, or `pq_in > 0` in coinbase fails.
* **Method:** Parse v7 blocks exercising `pq_out` coinbase, `nMinerSignals = 0` vs `> 0`, missing coinbase bundle at `0`, coinbase bundle at `1`, `mAuthBundles[1]`, and coinbase `pq_in = 1`.
* **Pass condition:** Valid coinbase with `pq_out` passes; all four violations fail cleanly.
* **Negative control:** `lightwalletd` before `valargroup/pr-14` (`984982f`) omitting required coinbase bundle `1` on `vtx[0]`, or `common-bonsai-nu8` using scalar `lockboxValue`.
* **Tier:** pull request.

### parse-6: Shared outpoint index `n + j` and invariance under `vout` pruning

* **Requirement:** "Shared outpoint index `n + j`, pool separation, v7 `fee`, and proto3 defaults".
* **Property:** For a v7 tx with `n` legacy `vout`s and `q` `pq_out`s, `pqVout[j].index == n + j` across `GetBlock`, `GetBlockRange([TRANSPARENT, PQ_TRANSPARENT])`, `GetBlockRange([PQ_TRANSPARENT])`, and `GetAddressUtxos`.
* **Method:** Mine transactions with `n in {0, 2, 17}` legacy outputs and `q in {1, 2}` PQ outputs plus subsequent spends naming `(txid, n + j)`, inspecting all block and UTXO RPCs.
* **Pass condition:** All block and UTXO outputs report `index == n + j` regardless of `len(CompactTx.vout)`.
* **Negative control:** Assigning `index = j` (ignoring `n`) or computing `index` after pruning `CompactTx.vout` (`0 + j`), breaking subsequent spend linkage.
* **Tier:** pull request.
* **Protocol / Variant:** `v0.7.0-pq.0`.

### parse-7: Strict separation of `vin`/`vout` vs `pqVin`/`pqVout` and coinbase null input omission

* **Requirement:** "Shared outpoint index `n + j`, pool separation, v7 `fee`, and proto3 defaults".
* **Property:** Requesting `[TRANSPARENT]` populates only `vin`/`vout` (omitting `pqVin`/`pqVout`); requesting `[PQ_TRANSPARENT]` populates only `pqVin`/`pqVout` (omitting `vin`/`vout`); coinbase `vin` and `pqVin` are always empty.
* **Method:** Query `GetBlockRange` with `[TRANSPARENT]`, `[PQ_TRANSPARENT]`, and `[TRANSPARENT, PQ_TRANSPARENT]` over a block containing a mixed coinbase (`vout` + `pq_out`) and a mixed spend (`vin`, `pq_in`, `vout`, `pq_out`).
* **Pass condition:** Pool outputs partition strictly with empty coinbase inputs and canonical `CompactPqTxOut` field IDs `1..5`.
* **Negative control:** Merging `pq_out` into `vout` with empty `script`, chaining `spent_outpoints()` into `vin`, or early `4440a73` `CompactPqTxOut.index = 1` tag numbering.
* **Tier:** pull request.
* **Protocol / Variant:** `v0.7.0-pq.0`.

### parse-8: v7 fee delta negation, coinbase zero fee, and `uint32` bounds

* **Requirement:** "Shared outpoint index `n + j`, pool separation, v7 `fee`, and proto3 defaults".
* **Property:** Non-coinbase `delta = -10_000 -> fee = 10_000`; absent delta -> `0`; coinbase `delta = +10_000 -> 0`; `-delta = 4_294_967_296` or `math.MinInt64` -> `0` without overflow/truncation.
* **Method:** Extract `CompactTx.fee` across coinbase, zero-fee non-coinbase, standard non-coinbase, and boundary `4_294_967_296` / `math.MinInt64` deltas.
* **Pass condition:** All fees match ZIP 248 semantics with zero integer overflow or wraparound.
* **Negative control:** `lightwalletd` `parser/transaction.go:443` (`Fee: 0 // TODO`) and `ztreamer` `project/mod.rs:344` (`fee: 0`), or naive `uint32(-delta)` wrapping coinbase `+10_000` or truncating `4_294_967_297` to `1`.
* **Tier:** pull request.
* **Protocol / Variant:** `v0.7.0-pq.0`.

### parse-9: Proto3 zero-default `PqOutputData` (`format = 0`) distinction and empty `script`

* **Requirement:** "Shared outpoint index `n + j`, pool separation, v7 `fee`, and proto3 defaults".
* **Property:** Proto3 wire round-trip preserves `reply.pq.is_some()` with `format == 0, scheme == 1, len(commitment) == 32, script.is_empty()` for PQ UTXOs and `reply.pq.is_none()` for legacy UTXOs.
* **Method:** Serialize and deserialize `GetAddressUtxos` / `GetAddressUtxosStream` messages containing legacy and Format-0 PQ UTXOs through protobuf wire encoding.
* **Pass condition:** 100% of Format-0 PQ coins decode as present PQ UTXOs; 100% of legacy coins decode with `pq == None`.
* **Negative control:** Checking `pq.format != 0` on a default-allocated `PqOutputData` binding to distinguish PQ from legacy, silently dropping every Format-0 Bonsai output.
* **Tier:** pull request.
* **Protocol / Variant:** `v0.7.0-pq.0`.

### parse-10: `CompactSize` bounds, non-minimal varints, trailing bytes, and shielded `< 2^16` cap

* **Requirement:** "ZIP 248 header and map invariants".
* **Property:** Inflated counts (`0xFEFFFFFF00` in 50B), non-minimal varints (`0xFD 01 00`), shielded counts `== 65536`, and trailing bytes past `mAuthBundles` fail in O(1) memory without panicking.
* **Method:** Feed crafted adversarial byte payloads and run `cargo-fuzz` / `go test -fuzz` with allocation profiling across all v7 map and bundle headers.
* **Pass condition:** No oversized allocation (`<= maxV7MapPrealloc` initial alloc) or panic occurs, and all non-minimal, oversized, `>= 2^16`, and trailing-byte inputs fail.
* **Negative control:** `make([]v7BundleID, count)` without remaining-byte check / capped pre-alloc, permissive `ReadCompactSize` accepting `0xFD 01 00`, or parser returning before checking EOF.
* **Tier:** release.

## Indexer PQ address parsing and canonicalization properties

### addr-1: Network HRP gating, Revision 2 only, and 256-byte length cap

* **Requirement:** "ZIP 316 Revision 2 envelope and strict BIP 350 rules".
* **Property:** Across Mainnet, Testnet, and Regtest, `lookup_eligible == true` iff HRP matches server network, is Revision 2 `tu*`, and `len <= 256`; wrong-network `tu*` returns `WrongNetwork` / `INVALID_ARGUMENT`.
* **Method:** Evaluate `pq_only`, `pq_wrong_network`, `pq_in_zu`, `pq_only_revision_0`, `tpq`, and `pq_over_length_cap` from `pq_ua_lookup_vectors.json` across `common`, `lightwalletd`, and `ztreamer`.
* **Pass condition:** Exact match with `pq_ua_lookup_vectors.json` on all three networks; `257+`-byte valid UAs fail lookup.
* **Negative control:** Using generic `UnifiedAddress::decode` without `s.len() <= 256` (`pq_over_length_cap`), accepting `zu1...` with `0x04`, or misconfiguring Regtest HRP as `tutest`.
* **Tier:** pull request.

### addr-2: Bech32m checksum, BIP 350 case, no whitespace trim, and zero padding bits

* **Requirement:** "ZIP 316 Revision 2 envelope and strict BIP 350 rules".
* **Property:** All BIP 350 / Bech32m test vectors in `pq_ua_lookup_vectors.json` match expected verdicts, accepting `pq_only_uppercase` and rejecting `nonzero_padding_bits`, `mixed_case`, `leading_space`, `trailing_newline`, `bech32_checksum`, and `bad_checksum*`.
* **Method:** Execute the BIP 350 subset of `pq_ua_lookup_vectors.json` plus `proptest` case/padding mutators against standalone decoders and gRPC address endpoints.
* **Pass condition:** 100% agreement with `pq_ua_lookup_vectors.json` across uppercase, mixed-case, whitespace, checksum, and padding-bit cases.
* **Negative control:** Upstream `zcash_address 0.14` general `Address::decode` (`GENERAL_DECODER_DIVERGENCES = ["pq_only_uppercase", "nonzero_padding_bits"]`) without `pq_lookup::parse` strictness.
* **Tier:** pull request.

### addr-3: Minimum 38-byte length and F4Jumble 16-byte HRP padding

* **Requirement:** "ZIP 316 Revision 2 envelope and strict BIP 350 rules".
* **Property:** `too_short` (< 38 bytes), `padding_names_other_hrp`, and `padding_nonzero_byte` in `pq_ua_lookup_vectors.json` fail cleanly without panicking inside `F4Jumble^-1`.
* **Method:** Run `too_short`, `padding_names_other_hrp`, and `padding_nonzero_byte` vectors plus <38-byte fuzz inputs against all decoders.
* **Pass condition:** All three vectors reject cleanly with zero `F4Jumble` out-of-bounds panics.
* **Negative control:** Calling `f4jumble_inv` before checking `len >= 38`, or validating only `padding.starts_with(hrp)` without checking trailing zero bytes.
* **Tier:** pull request.

### addr-4: Minimal `CompactSize` encoding, TLV uniqueness, and canonical item order

* **Requirement:** "ZIP 316 Revision 2 envelope and strict BIP 350 rules".
* **Property:** `non_minimal_compact_size_typecode`, `non_minimal_compact_size_length`, `duplicate_pq`, `duplicate_expiry_height`, and `items_out_of_order` all return `ua_valid == false, lookup_eligible == false`.
* **Method:** Run the five TLV structural vectors from `pq_ua_lookup_vectors.json` plus `proptest` TLV order/varint mutators across `common`, `lightwalletd`, and `ztreamer`.
* **Pass condition:** Every non-minimal `CompactSize`, duplicate item, out-of-order item, or truncated/trailing TLV payload fails cleanly.
* **Negative control:** Permissive varint reader accepting 3-byte `0xFD 04 00` for `0x04` or storing TLV items in a map that overwrites duplicate keys.
* **Tier:** pull request.

### addr-5: 33-byte PQ receiver (`scheme || commitment`) and unknown scheme retention

* **Requirement:** "33-byte `0x04` receiver, single-receiver constraint, metadata, and canonical echo".
* **Property:** 1) `pq_receiver_{0,20,32_bytes_bare_commitment,34_bytes_with_format_prefix}` return `false`; 2) `pq_only`, `pq_zero_commitment`, and `pq_unknown_scheme` parse as `true` yielding `{format: 0, scheme, commitment}` (`UNIMPLEMENTED` at backend lookup if unindexed under companion `address-3`-aligned rules, vs `INVALID_ARGUMENT` under unaligned `origin/pr-1`).
* **Method:** Run the full 74-vector `pq_ua_lookup_vectors.json` suite against `common`, `lightwalletd`, and `ztreamer` decoders and gRPC endpoints.
* **Pass condition:** Non-33B payloads fail; 33B payloads including `pq_unknown_scheme` decode intact in the parser.
* **Negative control:** `lightwallet-protocol` `v0.7.0-pq.0` (`2535f50`) 32B doc / `lightwalletd` `ec48c79`, or `ztreamer` `origin/master` `PqLock::new` (`transparent_address/mod.rs:103-109` & `ua.rs:178`) rejecting `pq_unknown_scheme`.
* **Tier:** pull request.
* **Protocol / Variant:** `32B vs 33B receiver`, `scheme != 1` `UNIMPLEMENTED` vs `INVALID_ARGUMENT`.

### addr-6: Single `0x04` receiver constraint for lookup eligibility

* **Requirement:** "33-byte `0x04` receiver, single-receiver constraint, metadata, and canonical echo".
* **Property:** All multi-receiver, legacy-only, unknown-only, and metadata-only vectors in `pq_ua_lookup_vectors.json` fail PQ lookup eligibility and return `INVALID_ARGUMENT` on PQ address RPCs.
* **Method:** Run every `lookup_eligible == false` multi-receiver and metadata-only vector in `pq_ua_lookup_vectors.json` through `pq_lookup::parse` and `GetAddressUtxos` / `GetTaddressBalance`.
* **Pass condition:** 100% of non-single-`0x04` addresses fail lookup eligibility with `INVALID_ARGUMENT`.
* **Negative control:** Calling `find_receiver(0x04)` on a general Revision 2 UA decoder, mistakenly accepting `orchard_and_pq` or `orchard_and_pq_with_metadata`.
* **Tier:** pull request.

### addr-7: Metadata expiry (`0xE0`/`0xE1`) acceptance and `0xE2..0xFC` MUST-understand rejection

* **Requirement:** "33-byte `0x04` receiver, single-receiver constraint, metadata, and canonical echo".
* **Property:** Expired `0xE0`/`0xE1` and `0xC0..=0xDF` addresses resolve identical UTXOs/balances to bare `pq_only`; `expiry_height_3_bytes`, `expiry_time_4_bytes`, and `unknown_must_understand_metadata` fail with `INVALID_ARGUMENT`.
* **Method:** Fund a PQ key at height `H`, query with `pq_only`, past-height `0xE0`, past-time `0xE1`, and `0xC0..=0xDF`, plus negative length and `0xE2..=0xFC` vectors.
* **Pass condition:** Valid metadata spellings yield identical UTXOs/balance; bad expiry lengths and `0xE2..=0xFC` return `INVALID_ARGUMENT`.
* **Negative control:** Rejecting expired addresses during server lookup, ignoring unknown `0xE2..=0xFC` items, or skipping length validation on `0xE0`/`0xE1`.
* **Tier:** pull request.

### addr-8: Lowercase metadata-free reply canonicalization

* **Requirement:** "33-byte `0x04` receiver, single-receiver constraint, metadata, and canonical echo".
* **Property:** Querying with lowercase, uppercase, `0xE0`/`0xE1` expiry, or `0xC0..=0xDF` spellings of key `K` returns `reply.address == canonical(K)` verbatim and deduplicates multi-spelling batches.
* **Method:** Submit `[pq_only, pq_only_uppercase, pq_expiry_height, pq_unknown_should_understand_metadata]` for a funded key `K` to `GetAddressUtxos` and `GetAddressUtxosStream`.
* **Pass condition:** Every reply's `address` equals bare lowercase `canonical(K)` and UTXOs are not duplicated across spellings.
* **Negative control:** `lightwalletd` `frontend/service.go:1225` echoing verbatim `utxo.Address` from backend/darkside when non-canonical strings exist, or deduplicating requests by raw string instead of decoded `(hrp, lock)`.
* **Tier:** pull request.

### addr-9: Transparent address dispatch and `compact` vs `history` equivalence

* **Requirement:** "Legacy vs PQ dispatch".
* **Property:** 1) Legacy syntax failures do not mask PQ `UNIMPLEMENTED`/`WrongNetwork` or vice versa; 2) full-range `[birthday, end]` matches across `GetTaddressTransactions`, `GetPqReceiverHistory`, and `CompactBlock(PQ_TRANSPARENT)`; 3) `[start, end]` with pre-range coin `c_0` spent to a third party omits `tx(spend c_0)` in `GetPqReceiverHistory` per `c6d1f53` while `GetBlockRange([PQ_TRANSPARENT])` + `GetTaddressTransactions` capture it.
* **Method:** Create `c_0` at height `5` spent externally at `10`, plus `c_1` created at `10` and spent at `12`; compare `[8, 15]` and `[5, 15]` across `GetTaddressTransactions`, `GetPqReceiverHistory`, and `GetBlockRange([PQ_TRANSPARENT])`.
* **Pass condition:** `[5, 15]` matches identically across all three paths; `[8, 15]` matches `c6d1f53` omission in `GetPqReceiverHistory` while documenting non-incremental scan / UTXO reconciliation.
* **Negative control:** `ec3dbb1` omitting a tx at height `10` that spends `c_0` AND pays `c_1` to `R`, or an incremental `GetPqReceiverHistory(R, last+1, tip)` wallet missing third-party spends of older coins.
* **Tier:** nightly.
* **Protocol / Variant:** `compact` vs `history` (`c6d1f53` pre-range spend semantics).

## Compact block and pool filtering properties

### compact-1: `GetBlock` includes all pools including PQ inputs and outputs

* **Requirement:** "`GetBlock` vs `GetBlockRange`".
* **Property:** For any block height or hash, `GetBlock` includes every tx with shielded, legacy, or PQ data, populating `vin`, `vout`, `pqVin`, and `pqVout` (omitting coinbase null `vin`, preserving coinbase `pqVout`).
* **Method:** Build blocks with legacy-only, shielded-only, PQ-only, mixed v7, and PQ-output coinbase txs; call `GetBlock` by indexed height, volatile height, node-fallback height, and hash.
* **Pass condition:** Returned `CompactBlock` matches a full-transaction reference extractor field-for-field.
* **Negative control:** `ztreamer` `origin/master` (`61ffb35`, `crates/service/src/compact/blocks/mod.rs:21-44`), which omits `vin`, `vout`, `pqVin`, and `pqVout` from `GetBlock`.
* **Tier:** pull request.
* **Protocol / Variant:** `v0.6.0` (`vin`/`vout`) vs `v0.7.0-pq.0` (`+ pqVin`/`pqVout`).

### compact-2: `GetBlockRange` defaults to shielded and filters strictly by `poolTypes`

* **Requirement:** "`GetBlock` vs `GetBlockRange`".
* **Property:** All `2^5` `PoolType` subsets match a reference filter; empty `poolTypes` equals `{SAPLING, ORCHARD, IRONWOOD}`; `[0]` and `[99]` fail with `INVALID_ARGUMENT`; `bundleVariant != 0` on bundles `0..=4` fails closed.
* **Method:** Test all 32 subsets of `{TRANSPARENT, SAPLING, ORCHARD, IRONWOOD, PQ_TRANSPARENT}` plus `[0]`, `[99]`, and v7 blocks with `(bundleType=0..=4, bundleVariant=1)`.
* **Pass condition:** Exact pool match on all 32 subsets, `INVALID_ARGUMENT` on invalid/unknown enums, and fail-closed parse error on unrecognized bundle variants.
* **Negative control:** `ztreamer` `crates/chain/src/parser/v7.rs:81` skipping bundle `(0, 1)` opaquely, or `lightwalletd` `CanonicalPoolTypes` retaining `PoolType(99)`.
* **Tier:** pull request.
* **Protocol / Variant:** `v0.7.0-pq.0`.

### compact-3: `TRANSPARENT` and `PQ_TRANSPARENT` are strictly disjoint

* **Requirement:** "Pool disjointness, retention, nullifiers, and wire parity".
* **Property:** Even on mixed legacy+PQ v7 txs, `[TRANSPARENT]` yields empty `pqVin`/`pqVout`, and `[PQ_TRANSPARENT]` yields empty `vin`/`vout`.
* **Method:** Construct mixed v7 txs (`m >= 1` legacy in, `n >= 1` legacy out, `p >= 1` PQ in, `q >= 1` PQ out) and query `[TRANSPARENT]`, `[PQ_TRANSPARENT]`, and `[TRANSPARENT, PQ_TRANSPARENT]`.
* **Pass condition:** Counts match `(m, n, 0, 0)`, `(0, 0, p, q)`, and `(m, n, p, q)` respectively.
* **Negative control:** Copying `spent_outpoints()` into `vin` (`crates/service/src/project/mod.rs:280`) or placing PQ outputs into `vout`.
* **Tier:** pull request.
* **Protocol / Variant:** `v0.7.0-pq.0`.

### compact-4: `CompactPqTxOut.index` equals `n + j` even with `vout` pruned

* **Requirement:** "Pool disjointness, retention, nullifiers, and wire parity".
* **Property:** `pqVout[j].index == n + j` across `n in {0, 1, 2, 17}` both when `vout` is present and when `vout` is pruned under `[PQ_TRANSPARENT]`.
* **Method:** Generate v7 txs with `n` legacy outputs and `q` PQ outputs plus spending txs; query `GetBlockRange([PQ_TRANSPARENT])` and verify `pqVout[j].index == pqVin[*].prevoutIndex`.
* **Pass condition:** Every `pqVout[j].index == n + j` independently of `CompactTx.vout.len()`.
* **Negative control:** Setting `index = j` relative to `pqVout` or pruned `vout.len() == 0`.
* **Tier:** pull request.
* **Protocol / Variant:** `v0.7.0-pq.0`.

### compact-5: PQ-only v7 transactions are retained when `PQ_TRANSPARENT` is requested

* **Requirement:** "Pool disjointness, retention, nullifiers, and wire parity".
* **Property:** PQ-only coinbase (`pqVout.len() == 1`) and PQ-only transfer (`pqVin.len() == 1, pqVout.len() == 1`) are emitted under `[PQ_TRANSPARENT]` and `GetBlock`, and omitted under `[]`.
* **Method:** Mine a block with a PQ-only v7 coinbase, a PQ-only v7 transfer, and a shielded-only tx; compare `GetBlockRange([PQ_TRANSPARENT])`, `GetBlockRange([])`, and `GetBlock`.
* **Pass condition:** `[PQ_TRANSPARENT]` returns both PQ-only txs and omits the shielded tx; `[]` returns only the shielded tx; `GetBlock` returns all three.
* **Negative control:** `ztreamer` `origin/master` `CompactTransaction::has_payload()` (`crates/chain/src/types.rs:137-143`) and `add_transparent_txs` (`project/mod.rs:198-201`), which drop PQ-only v7 txs.
* **Tier:** pull request.
* **Protocol / Variant:** `v0.7.0-pq.0`.

### compact-6: `GetBlockRange` honors inclusive ascending and descending order and hash linkage

* **Requirement:** "`GetBlock` vs `GetBlockRange`".
* **Property:** For `0 <= start, end <= visible_tip`, `blocks.len() == |end - start| + 1`, heights equal `start..=end` or `(end..=start).rev()`, and adjacent blocks link by `prevHash`.
* **Method:** Run `proptest` over `(tip, start, end)` spanning sealed, mutable, and volatile regions including `start == end`, `start < end`, and `start > end` with `PQ_TRANSPARENT` toggled.
* **Pass condition:** Exact inclusive heights, length, and contiguous `prevHash` chain on every run.
* **Negative control:** Swapping endpoints when `start > end`, omitting `end`, or breaking `prevHash` continuity across durable-to-volatile transitions.
* **Tier:** pull request.

### compact-7: `GetBlockRangeNullifiers` ignores `PQ_TRANSPARENT` and strips PQ fields

* **Requirement:** "Pool disjointness, retention, nullifiers, and wire parity".
* **Property:** `GetBlockRangeNullifiers` with `[TRANSPARENT, PQ_TRANSPARENT, ORCHARD]` is byte-identical to `[ORCHARD]`; `[PQ_TRANSPARENT]` succeeds without error and clears `pqVin`/`pqVout`.
* **Method:** Query `GetBlockRangeNullifiers` and `GetBlockNullifiers` on PQ-enabled and PQ-disabled servers with `[PQ_TRANSPARENT]`, `[TRANSPARENT, PQ_TRANSPARENT, ORCHARD]`, and `[ORCHARD]`.
* **Pass condition:** All calls succeed `OK`, match `[ORCHARD]`, and have empty `pqVin`, `pqVout`, `vin`, `vout`, `outputs`, and zeroed `chainMetadata`.
* **Negative control:** `ztreamer` `origin/master` `PoolSelection::from_request` rejecting `PoolType = 5` inside `encoded_range(request, true)` (`crates/service/src/compact/blocks/mod.rs:76`).
* **Tier:** pull request.
* **Protocol / Variant:** `v0.7.0-pq.0`.

### compact-8: Non-PQ server rejects `PQ_TRANSPARENT` in `GetBlockRange`

* **Requirement:** "`GetBlock` vs `GetBlockRange`".
* **Property:** Across both populated ranges and 0-PQ-tx ranges, `[PQ_TRANSPARENT]` and `[ORCHARD, PQ_TRANSPARENT]` fail before emitting any blocks when PQ compact data is unsupported.
* **Method:** Configure servers with `pqTransparentSupport = false` (Mainnet, pruned embedded, or non-PQ remote node) and call `GetBlockRange` with `[PQ_TRANSPARENT]` and `[ORCHARD, PQ_TRANSPARENT]`.
* **Pass condition:** Every call fails with `UNIMPLEMENTED` or `INVALID_ARGUMENT` and emits zero blocks.
* **Negative control:** `lightwalletd` `989fe2c` ignoring `PQSupport()` in `GetBlockRange` and returning `OK` with empty `pqVin`/`pqVout`.
* **Tier:** pull request.
* **Protocol / Variant:** `v0.7.0-pq.0`.

### compact-9: Encoded wire projection equals decoded protobuf projection

* **Requirement:** "Pool disjointness, retention, nullifiers, and wire parity".
* **Property:** For any `CompactBlockRecord` (including `epk-shift` `BLOCK_FORMAT_VERSION = 2`), `project_encoded_block(&encoded, nullifiers)` equals `project_block(decoded, pools, nullifiers).encode_to_vec()` across all shielded subsets and `nullifiers` flags.
* **Method:** Run `proptest` and `fuzz_wire_project_block` over generated `CompactBlockRecord` payloads under default and `--features epk-shift` builds.
* **Pass condition:** 100% byte-identical wire slices; corrupt records fail with `INTERNAL` without panicking.
* **Negative control:** Omitting `ephemeral_key_shifted` (field 5) or retaining `outputs` when `nullifiers == true` in `project_transaction_fields` (`crates/service/src/project/mod.rs:111-149`).
* **Tier:** pull request.
* **Protocol / Variant:** `epk-shift` (`v1` vs `v2` records).

## Transparent UTXO and balance properties

### utxo-1: PQ coins set empty `script` and populated `pq`; legacy coins do the inverse

* **Requirement:** "Coin representation and outpoint offsets".
* **Property:** Every reply satisfies `(pq.is_some() && script.is_empty()) ^ pq.is_none()`, and `pq.{format, scheme, commitment}` matches the mined PQ output.
* **Method:** Populate blocks with P2PKH, P2SH, empty-script legacy (if constructible), and v7 PQ outputs; query `GetAddressUtxos` and `GetAddressUtxosStream`.
* **Pass condition:** All PQ UTXOs carry empty `script` and exact `pq`; all legacy UTXOs carry `pq == None`.
* **Negative control:** Populating synthetic bytes into `script` on PQ coins or setting `pq: Some(PqOutputData::default())` on legacy coins.
* **Tier:** pull request.

### utxo-2: Mixed legacy and PQ address queries return exact union and summed balance

* **Requirement:** "Coin representation and outpoint offsets".
* **Property:** For `A = L union P` (including empty `L` or empty `P`), `UTXOs(A)` equals the height-sorted union of `UTXOs(L)` and `UTXOs(P)`, and `Balance(A) == Balance(L) + Balance(P)`.
* **Method:** Run differential `proptest` over chains moving value between legacy and PQ addresses (`L -> P` and `P -> L`), comparing mixed queries to single-pool queries.
* **Pass condition:** Exact UTXO union and summed balance across every `(L, P)` partition.
* **Negative control:** Dispatching a batch by inspecting only `addresses[0]` and dropping or rejecting the other address family.
* **Tier:** pull request.

### utxo-3: PQ UTXO `index` equals `n + j` and out-of-range indices fail with `OUT_OF_RANGE`

* **Requirement:** "Coin representation and outpoint offsets".
* **Property:** Mined PQ UTXOs report `index == n + j` matching spent outpoints; mock entries at `i32::MAX` succeed while `i32::MAX + 1` fail with `OUT_OF_RANGE`.
* **Method:** Mine v7 txs with `n in {0, 1, 5}` legacy outputs before PQ output `j`, and inject boundary mock UTXOs at `i32::MAX` and `i32::MAX + 1`.
* **Pass condition:** All valid outputs report `n + j`; `i32::MAX + 1` returns `OUT_OF_RANGE`.
* **Negative control:** Reporting `j` instead of `n + j`, or unchecked `u32 as i32` cast wrapping `i32::MAX + 1` negative.
* **Tier:** pull request.

### utxo-4: `GetAddressUtxos` and stream match, sort by chain height, and paginate strictly

* **Requirement:** "Sorting, pagination, limits, and stream parity".
* **Property:** For all `(addresses, startHeight, maxEntries)`, unary and stream responses match, heights are non-decreasing, and pagination slices exact prefixes of `(startHeight=0, maxEntries=0)`.
* **Method:** Run `proptest` over multi-height mixed legacy+PQ UTXOs varying `startHeight` (`0`, exact heights, gaps, `> u32::MAX`) and `maxEntries` (`0`, `1`, `len-1`, `len`, `> len`).
* **Pass condition:** Unary equals stream; heights never decrease; pagination matches strict suffix+prefix slicing.
* **Negative control:** `ztreamer` `RemoteBackend` forwarding unsorted node `getaddressutxos` responses or concatenating `legacy_utxos` before `pq_utxos` without `OutputLocation` sort.
* **Tier:** pull request.

### utxo-5: PQ replies echo canonical lowercase `tu` address and deduplicate request spellings

* **Requirement:** "Sorting, pagination, limits, and stream parity".
* **Property:** Submitting `[bare_lower, bare_upper, with_expiry_height, with_expiry_time, with_should_understand]` returns only canonical lowercase bare `tu` strings and identical UTXO/balance counts to a single spelling.
* **Method:** Generate random `PqLock` keys per network and query `GetAddressUtxos`, `GetAddressUtxosStream`, `GetTaddressBalance`, and `GetTaddressBalanceStream` with all 5 spellings combined.
* **Pass condition:** Every reply's `address` is bare lowercase canonical `tu*` and counts/balances equal single-spelling queries.
* **Negative control:** Deduplicating by raw request string (5x balance inflation) or echoing uppercase/expiry strings (`lightwalletd` `frontend/service.go:1225`).
* **Tier:** pull request.
* **Protocol / Variant:** `32B vs 33B receiver`.

### utxo-6: PQ address validation, `UNIMPLEMENTED` gating, and address limits hold uniformly

* **Requirement:** "Sorting, pagination, limits, and stream parity".
* **Property:** Invalid UAs, wrong-network PQ (`tu`/`tutest`/`turegtest`) AND legacy (`t1`/`t3`/`tm`/`t2`) strings yield `INVALID_ARGUMENT`; valid PQ on `!pqTransparentSupport` yields `UNIMPLEMENTED`; over-limit distinct OR duplicate/alias lists (including `>10,000` raw aliases in `GetTaddressBalanceStream` and unary `GetTaddressBalance`) fail cleanly without unbounded CPU/memory work.
* **Method:** Run `proptest` and boundary tests across all 6 address RPCs covering empty lists, wrong-network legacy t-addrs, `1,000`/`1,001` UTXO addrs, `10,000`/`10,001` distinct stream addrs, and `>10,000` duplicate/alias spellings of 1 PQ key.
* **Pass condition:** Uniform status codes (`INVALID_ARGUMENT` vs `UNIMPLEMENTED` vs `RESOURCE_EXHAUSTED`) and bounded CPU/alloc on alias floods.
* **Negative control:** `ztreamer` `origin/master`: unbounded unary `GetTaddressBalance` (`address/mod.rs:77-82`), `GetTaddressBalanceStream` capping only `seen.len()` (`grpc.rs:157-164`, permitting >100k F4Jumble CPU DoS), missing legacy network check (`transparent_address/mod.rs:47-49`), and `ua.rs:178` returning `InvalidArgument` before `UNIMPLEMENTED` on scheme `0x7f`.
* **Tier:** pull request.

### utxo-7: `GetTaddressBalance` and stream equal exact UTXO sum at a shared tip

* **Requirement:** "Sorting, pagination, limits, and stream parity".
* **Property:** `GetTaddressBalance(A) == GetTaddressBalanceStream(A) == sum(u.valueZat for u in GetAddressUtxos(A))`.
* **Method:** Run `proptest` over multi-block sequences of coinbase + legacy + PQ outputs and spends, querying all three RPCs after each step.
* **Pass condition:** Exact numeric equality across unary balance, streamed balance, and summed UTXOs.
* **Negative control:** Omitting deduplication across `seen` aliases in `GetTaddressBalanceStream` (`grpc.rs:157-166`) or dropping PQ coins in one handler.
* **Tier:** pull request.

## Backend parity and probing properties

### backend-1: Embedded and remote backends agree on all PQ queries and status codes

* **Requirement:** "Embedded vs Remote parity and capability tracking".
* **Property:** Running identical command sequences on `CompactService` backed by `InProcessBackend` vs `RemoteBackend` yields matching outputs and error variants.
* **Method:** Execute `proptest` chains (`mine`, `spend_legacy`, `spend_pq`, `reorg`, `query_*`) against paired `InProcessBackend` and `RemoteBackend` instances (including pruned/non-indexed configs).
* **Pass condition:** All replies match semantically (and byte-for-byte on canonical addresses, outpoints, values, heights, `PqOutputData`), and errors match across backends.
* **Negative control:** `RemoteBackend` returning unsorted `getaddressutxos` while `InProcessBackend` sorts by `OutputLocation`, or `InProcessBackend` returning `Unavailable` on empty `HashSet` in pruned mode (`embedded/tests/pq_transparent.rs:293-303`) while `RemoteBackend` sends `addresses: []`.
* **Tier:** pull request.

### backend-2: Remote PQ capability probe tracks backend upgrades and rejects downgrades

* **Requirement:** "Embedded vs Remote parity and capability tracking".
* **Property:** Startup transport errors fail `connect()`; non-PQ nodes return `UNIMPLEMENTED` without leaking user addresses; mid-run remote node restarts toggling `PROBE_LOCK` or activation heights update capability gating safely.
* **Method:** Drive `MockNode` with (a) warm-up/transport error at `connect()`, (b) non-retryable JSON-RPC error at `connect()`, and (c) mid-run restart flipping `getaddressbalance(PROBE_LOCK)` and `getblockchaininfo` activation height.
* **Pass condition:** Transport failures propagate; disabled nodes never see user PQ addresses; capability transitions are reflected or cleanly surface reset/unavailable.
* **Negative control:** `ztreamer` `origin/master` `RemoteBackend::connect` (`crates/remote/src/backend/mod.rs:96`) and `daemon/src/remote/mod.rs:212-215`, probing `pq_address_index` and Regtest heights once at startup.
* **Tier:** nightly.

### backend-3: Compact index, node fallback, and snapshot attestation stay consistent with PQ state

* **Requirement:** "Tip atomicity, consistency, and malformed node guardrails".
* **Property:** 1) `begin_recovery()` blocks address and compact RPCs with `UNAVAILABLE`; 2) `address` RPCs do not diverge silently during 1s `HeadFollower` lag; 3) mid-query reorgs evicting or moving a tx outside `[start, end]` in `GetTaddressTransactions` terminate with `ABORTED`; 4) `EpochProof`/`SamplePlan` reject mutated v7 blobs.
* **Method:** Test `HeadFollower` 1s lag (`visible_tip < node_tip`), trigger `begin_recovery()`, inject reorgs moving `tx` out of `[start, end]` between `address_transaction_ids` and `mined_transaction`, and run `EpochProof`/`SamplePlan` on mutated range blobs.
* **Pass condition:** Recovery blocks reads with `UNAVAILABLE`; reorged `taddress_transactions` terminates with `ABORTED` (never emitting out-of-range rows); mutated snapshots fail verification.
* **Negative control:** `ztreamer` `origin/master` `crates/service/src/compact/address/mod.rs:18-130` bypassing `ensure_ready`, emitting txs re-mined outside `start..=end`, and returning `UNAVAILABLE` instead of `ABORTED`.
* **Tier:** nightly.

### backend-4: Mixed legacy/PQ balance and UTXO reads are atomic across tip transitions

* **Requirement:** "Tip atomicity, consistency, and malformed node guardrails".
* **Property:** Moving value `V` from legacy `L` to PQ `P` between pool reads or between streamed items of `GetTaddressBalanceStream` always yields `V` (never `0` and never `2V`) or fails closed after `ONE_TIP_ATTEMPTS`.
* **Method:** Instrument `InProcessBackend::read_pair_at_one_tip`, `RemoteBackend`, and `GetTaddressBalanceStream` to advance the chain `L -> P` between reads/items and across >4 consecutive tip shifts.
* **Pass condition:** Balance equals `V` or fails closed with `UNAVAILABLE`/`ABORTED`, and UTXOs never hold both spent `L` and created `P`.
* **Negative control:** `ztreamer` `origin/master` `get_taddress_balance_stream` (`crates/service/src/grpc.rs:150-175`) reading per address across `.await` without tip pinning, or joining `AddressBalance(L)` and `PqKeyBalance(P)` without `read_pair_at_one_tip`.
* **Tier:** nightly.

### backend-5: Remote backend rejects malformed PQ scripts, wrong networks, and unrequested addresses

* **Requirement:** "Tip atomicity, consistency, and malformed node guardrails".
* **Property:** Corrupted JSON-RPC UTXO replies never leak bogus scripts or foreign coins to callers.
* **Method:** Feed `MockNode` mutations (hex `"51"` script on PQ entry, `tu1...` on Regtest, invalid scheme, unrequested `turegtest1...`) into `RemoteBackend::address_utxos` and `fuzz_remote_pq_utxo_json`.
* **Pass condition:** 100% of malformed replies return `BackendError::Unexpected` (`INTERNAL`) without panics.
* **Negative control:** Trusting JSON-RPC `getaddressutxos` `address` and `script` fields without validation.
* **Tier:** pull request.

### backend-6: `GetBlock` node fallback matches indexed compact block serialization

* **Requirement:** "Tip atomicity, consistency, and malformed node guardrails".
* **Property:** Node-fallback `EncodedCompactBlock::to_bytes()` equals indexed `EncodedCompactBlock::to_bytes()` across Sapling, Orchard, Ironwood, legacy, and PQ elements.
* **Method:** Serve constructed v7 blocks at `visible_tip + 1` via `NodeBlocks`, record `GetBlock(h)`, ingest into `Index`, and compare `GetBlock(h)` again.
* **Pass condition:** Serialized bytes match byte-for-byte before and after index ingestion.
* **Negative control:** Miscomputing `before` tree sizes in `node_record` (`blocks/node.rs:52-54`) or calling `add_transparent_txs` on only one path.
* **Tier:** pull request.

## Receiver history properties

### hist-1: `GetPqReceiverHistory` certifies completeness to pinned `range.end`

* **Requirement:** "`GetPqReceiverHistory` preconditions, certification, and ordering".
* **Property:** Stale `BlockCache` entries holding orphaned Fork `A` while the node is on Fork `B`—even when zero tail transactions touch `receiver`—or a mismatched `range.end.hash` in the tail MUST terminate with `ABORTED`, never `OK`.
* **Method:** Query `GetPqReceiverHistory` for unused and funded receivers under: (a) synchronized node+cache, (b) stale `BlockCache` at Fork `A` `[151, 250]` while node switched to Fork `B` at `240` with zero tail matches, (c) mismatched `range.end.hash` inside `[200, 250]`.
* **Pass condition:** (a) ends `OK` with exact rows; (b) and (c) terminate with `ABORTED`.
* **Negative control:** `lightwalletd` `e8beb6d:frontend/pqhistory.go:78-152` (`pqTailBlocks` calling `s.cache` via `common.GetBlock` without checking `range.end` on the node), returning `OK` with 0 rows in case (b).
* **Tier:** pull request.
* **Protocol / Variant:** `history` (`origin/pr-1`).

### hist-2: Reorgs, missing/side-chain txs, and deep double-reorgs return `ABORTED`

* **Requirement:** "`GetPqReceiverHistory` preconditions, certification, and ordering".
* **Property:** No chain mutation or double-reorg causes `GetPqReceiverHistory` to omit canonical Fork `A` rows, emit foreign Fork `B` rows and exit `OK`, or emit `NotFound` instead of `ABORTED`.
* **Method:** Inject RPC fault schedules: (1) tail reorg; (2) >100-block single reorg; (3a) early `A -> B -> A` around `getaddresstxids` omitting `tx_A`; (3b) delayed `A -> B -> A` emitting foreign `tx_B` before trailing boundary check; (4) `getrawtransaction` returning `-5`, `height: -1`, or `height > end` (plus nightly randomized `rapid` state machine).
* **Pass condition:** All fault cases terminate with `codes.Aborted`; zero silent omissions in (3a); any streamed row on delayed `B -> A` ends in `ABORTED` (for `hist-4` client discard).
* **Negative control:** `lightwalletd` `e8beb6d:frontend/pqhistory.go:170-225` failing both (3a) (omitting `tx_A` with `OK`) and (3b) (streaming `tx_B` at `line 218` and exiting `OK` at `line 224`), plus `GetTaddressTransactions` returning `NotFound` on `-5` (`frontend/service.go:267`).
* **Tier:** pull request (cases 1–4 at pull request; randomized `A -> B -> A` state machine at nightly).
* **Protocol / Variant:** `history` (`origin/pr-1`).

### hist-3: `GetPqReceiverHistory` rejects malformed/unsupported requests

* **Requirement:** "`GetPqReceiverHistory` preconditions, certification, and ordering".
* **Property:** Invalid request geometries and disabled capability flags fail immediately before querying the node/index, emitting zero rows.
* **Method:** Test all invalid field permutations (`scheme = 0`, `scheme = 0x7f`, `format = 1`, bad `range` fields) and `!pqReceiverHistorySupport` / `DarksideEnabled`.
* **Pass condition:** 100% of malformed shapes return `INVALID_ARGUMENT`; disabled endpoint returns `UNIMPLEMENTED`; `scheme != 1` follows selected variant (`INVALID_ARGUMENT` under `8602307` vs `UNIMPLEMENTED`/indexed under aligned companion `address-3`).
* **Negative control:** Removing `len(req.Range.PoolTypes) != 0` or `len(req.Range.Start.Hash) != 0` precondition checks.
* **Tier:** pull request.
* **Protocol / Variant:** `32B vs 33B`, `scheme == 1` `INVALID_ARGUMENT` (`origin/pr-1` `8602307`) vs `UNIMPLEMENTED` (`address-3`-aligned).

### hist-4: Streaming rows are discarded atomically on any non-`OK` termination

* **Requirement:** "`GetPqReceiverHistory` preconditions, certification, and ordering".
* **Property:** Wallet DB and signing counts remain bit-for-bit identical before vs after an aborted stream; subsequent retry commits only the winning branch.
* **Method:** Stream valid rows from `[10, 50]` followed by `ABORTED` at height `160`, inspect SQLite and budget state, then retry on the winning chain.
* **Pass condition:** Zero orphaned rows persist after `ABORTED`; retry converges cleanly.
* **Negative control:** Inserting streamed `RawTransaction` rows eagerly into SQLite row-by-row prior to EOF `OK`.
* **Tier:** pull request.

### hist-5: History rows are deduplicated and strictly chain-ordered

* **Requirement:** "`GetPqReceiverHistory` preconditions, certification, and ordering".
* **Property:** Multi-output txs, self-spend+pay txs, same-block receive+spend (`tx_fund` then `tx_spend`), index-to-tail spends, duplicate `getaddresstxids` returns, and unordered same-height index pairs all emit each matching tx once in exact `(height, block_tx_index)` order (or fail loudly rather than dropping `tx_spend`).
* **Method:** Construct cases (a)-(d) plus mock `getaddresstxids` returning duplicate txid (e) and unordered same-height `[tx_spend, tx_fund]` (f).
* **Pass condition:** Every tx emits once in `(height, block_tx_index)` order; case (f) emits `[tx_fund, tx_spend]` or fails loudly (`Internal`/`Aborted`) without dropping `tx_spend`.
* **Negative control:** `lightwalletd` `e8beb6d:frontend/pqhistory.go:197-222, 257-278` (lacking `seenTxid` dedup and trusting `getaddresstxids` order while `pqTouch` deletes `unspent` before inserting outputs), emitting duplicates in (e) and silently dropping `tx_spend` in (f).
* **Tier:** pull request.

### hist-6: Mempool transactions are excluded and mined heights verified

* **Requirement:** "`GetPqReceiverHistory` preconditions, certification, and ordering".
* **Property:** Even when `range.start == 0` or `getaddresstxids` leaks a mempool/side-chain tx, no row with `height == 0` or `0xffffffffffffffff` is emitted (aborting with `ABORTED`).
* **Method:** Inject a mempool tx (`height: 0`) and a side-chain tx (`height: -1`) into mock `getaddresstxids`, and test `GetTaddressTransactions` with `range.start = 0, range.end = 10`.
* **Pass condition:** Zero rows emit with `height == 0` or `0xffffffffffffffff`; leaked index entries terminate with `ABORTED`.
* **Negative control:** Skipping the `tx.Height == 0` check when `start == 0` (`zero_start_still_excludes_mempool`), emitting a mempool tx as mined at height 0.
* **Tier:** pull request.

### hist-7: Pre-range spend semantics match variant and protect incremental sync

* **Requirement:** "Pre-range spend variants and `GetTaddressTransactions`".
* **Property:** For `T_1` funding `c` at `10`, `T_2` spending `c` externally at `30`, and `T_3` spending `c` and paying `receiver` at `40`: Variant A (`in-range created only`) on `[20, 250]` emits `[T_3]`; Variant B (`all spends in range`) emits `[T_2, T_3]`; incremental wallets detect `c` spent without attempting a double-spend.
* **Method:** Mine `T_1` (h=10), `T_2` (h=30 / tail h=160), `T_3` (h=40); query `GetPqReceiverHistory(R, [20, 250])` and `GetTaddressTransactions(addr, [20, 250])`, and execute incremental wallet spend planning.
* **Pass condition:** Variant A emits `[T_3]`; Variant B emits `[T_2, T_3]`; incremental wallet reserves `0` signing units for spent coin `c`.
* **Negative control:** A wallet performing incremental `GetPqReceiverHistory` under `c6d1f53` without UTXO/compact reconciliation leaves `c` spendable after `T_2`, signing a double-spend and burning 1 Bonsai signing unit (companion `budget-10`).
* **Tier:** pull request.
* **Protocol / Variant:** `in-range created only` (`origin/pr-1` `c6d1f53`, `e8beb6d`, `ztreamer` `298e49f`) vs `all spends in range` (`GetTaddressTransactions`).

### hist-8: `BoundedCodec` caps `range.poolTypes` without imposing multi-year span caps

* **Requirement:** "`GetPqReceiverHistory` preconditions, certification, and ordering".
* **Property:** < 2 MiB payloads carrying `> 1,000` `poolTypes` varints fail pre-unmarshal with `< 16 MiB` heap allocation, whereas `GetPqReceiverHistory` over `[1, 20_000_000]` succeeds.
* **Method:** Send `1,001`-varint and `2,000,000`-varint packed `range.poolTypes` payloads with `runtime.MemStats`, plus `[1, 20_000_000]` to `GetPqReceiverHistory`.
* **Pass condition:** Oversized `poolTypes` fails in `BoundedCodec` with `< 16 MiB` alloc; `20_000_000`-block history range succeeds without span-cap rejection.
* **Negative control:** Omitting `*walletrpc.PqReceiverHistoryRequest` from `frontend/codec.go:requestBounds` (allowing hundreds of MiB alloc), or applying `maxTaddrTxBlockSpan` to `GetPqReceiverHistory`.
* **Tier:** pull request.

### hist-9: `GetTaddressTransactions` / `GetTaddressTxids` endpoint, canonicalization, and error parity

* **Requirement:** "Pre-range spend variants and `GetTaddressTransactions`".
* **Property:** Both methods agree across uppercase/expiry PQ inputs, `end == nil|0`, `start > end`, `maxTaddrTxBlockSpan + 1`, and post-index height changes (`0`, `-1`, `start-1`, `end+1`).
* **Method:** Run request matrix over both `GetTaddressTransactions` and `GetTaddressTxids` on both `lightwalletd` and `ztreamer`.
* **Pass condition:** Identical results and standardized status codes (`INVALID_ARGUMENT` for `start > end`, `ABORTED` for post-index reorg skew), with `end == 0` never sent to JSON-RPC `getaddresstxids`.
* **Negative control:** Forwarding `end: 0` to `zcashd` (`TestGetTaddressTransactionsZeroEndIsBounded`), or `ztreamer` `address/mod.rs:44` swapping `start > end`, skipping `start <= tx.height <= end`, and returning `UNAVAILABLE` on missing tx.
* **Tier:** pull request.

## Mempool and broadcast properties

### mempool-1: `GetMempoolTx` retains legacy `vin` and PQ `pqVin` inputs

* **Requirement:** "`GetMempoolTx`".
* **Property:** Mempool v4/v5 and mixed v7 txs preserve `vin` under `[TRANSPARENT]` and `pqVin`/`pqVout` (`index = n + j`) under `[PQ_TRANSPARENT]`.
* **Method:** Populate mempool with v4/v5 and mixed v7 (`1` legacy in, `2` legacy out, `2` PQ in, `2` PQ out) txs and query `[TRANSPARENT]`, `[PQ_TRANSPARENT]`, and `[TRANSPARENT, PQ_TRANSPARENT]`.
* **Pass condition:** Legacy `vin` retained under `TRANSPARENT`; `pqVin` and `pqVout` (`index = 2, 3`) retained under `PQ_TRANSPARENT`; both retained together.
* **Negative control:** Pre-`275696e` `ToCompact(0)` treating `index == 0` as coinbase and stripping all `vin` and `pqVin` entries.
* **Tier:** pull request.
* **Protocol / Variant:** `v0.7.0-pq.0`.

### mempool-2: `GetMempoolTx` honors `PQ_TRANSPARENT` disjointness and capability gating

* **Requirement:** "`GetMempoolTx`".
* **Property:** PQ-only v7 mempool tx appears iff `PQ_TRANSPARENT` is selected; `POOL_TYPE_INVALID`, `PoolType(99)`, and unsupported `PQ_TRANSPARENT` fail cleanly.
* **Method:** Populate mempool with PQ-only v7, legacy-only, and Orchard-only txs; query `[]`, `[TRANSPARENT]`, `[PQ_TRANSPARENT]`, `[TRANSPARENT, PQ_TRANSPARENT]`, `[0]`, `[99]`, and with PQ disabled.
* **Pass condition:** Exact pool partitioning and rejection of `[0]`, `[99]`, and unsupported `[PQ_TRANSPARENT]`.
* **Negative control:** `lightwalletd` `42d430e` silently accepting `PoolType(99)` (`CanonicalPoolTypes`) and failing to reject `PQ_TRANSPARENT` when `!PQSupport()`, or `TestGetMempoolTxV7PQOnlyDroppedByPoolFilter` omitting `PQ_TRANSPARENT` tests.
* **Tier:** pull request.
* **Protocol / Variant:** `v0.7.0-pq.0` compact vs `v0.6.0`.

### mempool-3: `GetMempoolTx` suffix exclusion handles collisions and bounds

* **Requirement:** "`GetMempoolTx`".
* **Property:** Colliding suffixes exclude neither matching tx; unique suffixes exclude their match; 33B suffixes and >20,000-element lists fail with `INVALID_ARGUMENT`; concurrent queries pass `-race`.
* **Method:** Seed 2 colliding-suffix txs + 1 unique tx; test colliding 2B suffix, unique 1B suffix, 33B suffix, `20,001` list, and concurrent readers under `go test -race`.
* **Pass condition:** Colliding pair retained, unique excluded, oversized arguments fail pre-RPC, and zero data races.
* **Negative control:** Excluding on first match when two mempool txids share a suffix, dropping one transaction.
* **Tier:** pull request.

### mempool-4: `GetMempoolStream` includes PQ-only v7 txs and closes on tip change

* **Requirement:** "`GetMempoolStream` and `SendTransaction`".
* **Property:** PQ-only v7 mempool txs arrive with `height == 0`; `height != 0` txs are dropped; height+1 and same-height `BestBlockHash` changes terminate the stream cleanly.
* **Method:** Submit a PQ-only v7 tx to mempool, read `GetMempoolStream`, trigger height+1 block and same-height tip hash replacement, plus inject a `height > 0` response.
* **Pass condition:** PQ-only tx streamed with `height == 0`; mined entry skipped; both tip hash changes close stream with `EOF`.
* **Negative control:** Polling `Blocks` height instead of `BestBlockHash` (leaving stream open across same-height reorgs) or filtering mempool via shielded-only parsing.
* **Tier:** pull request.

### mempool-5: Mined and reorg-evicted transactions are evicted from mempool RPCs

* **Requirement:** "`GetMempoolTx`".
* **Property:** Mined or reorg-conflicted txs disappear after cache refresh (including after partial timeout) and txs mined between `getrawmempool` and `getrawtransaction` are excluded.
* **Method:** Cache mempool `T_1`, mine/reorg-evict it, advance clock past 2s TTL (including after a timed-out partial refresh), and simulate `T_2` mined mid-refresh.
* **Pass condition:** `T_1` absent after refresh; `T_2` not served as unmined if node reports mined height.
* **Negative control:** `lightwalletd` `frontend/service.go:960, 1067` calling `getrawtransaction <txid> 0` (no `height` field) and leaving mined `T_2` cached up to 2s TTL (plus `BlockCache.Reorg` not invalidating `mempoolMap`).
* **Tier:** pull request.

### mempool-6: `SendTransaction` validates sizes and distinguishes rejections from outages

* **Requirement:** "`GetMempoolStream` and `SendTransaction`".
* **Property:** Size violations fail `INVALID_ARGUMENT` pre-RPC; rejections yield non-zero `ErrorCode`; outages yield gRPC transport errors (never `OK` or `UNKNOWN`); acceptance yields clean unquoted txid.
* **Method:** Send `nil`, `[]byte{}`, `2_000_000`B, `2_000_001`B, accepted v7 tx, `-26` rejected tx, `-28` warm-up, HTTP 503, `connection refused`, and cancelled context.
* **Pass condition:** Every class maps cleanly as specified without JSON string quote wrapping or `codes.Unknown` leaks.
* **Negative control:** `lightwalletd` `42d430e` (`frontend/service.go:710,743-760`) returning `codes.Unknown` on transport errors, checking `rawtx.Data == nil` only, and wrapping txid in literal quotes `"\"<txid>\""`.
* **Tier:** pull request.

## Cross-indexer differential parity properties

### parity-1: `CompactBlock` parity across indexers (`GetBlock`, `GetBlockRange`, nullifiers)

* **Requirement:** "Semantic equivalence across `ztreamer` embedded, `ztreamer` remote, and `lightwalletd`".
* **Property:** All normalized `CompactBlock` fields (`height`, `hash`, `prevHash`, `time`, `chainMetadata`, `vtx` order, `txid`, `vin`, `vout`, `pqVin`, `pqVout` with `n + j`, and v7 `fee`) match byte-for-byte across all three servers.
* **Method:** Drive a shared 50-block chain (v4/v5/v6 + v7 PQ coinbase, mixed legacy+PQ, PQ-only, shielded txs) into all three targets and compare normalized responses across all pool subsets and range directions.
* **Pass condition:** Zero semantic deltas across all normalized `CompactBlock` responses.
* **Negative control:** Comparing `ztreamer` `origin/master` (`61ffb35`) against `lightwalletd` `42d430e` detects missing `GetBlock` transparent fields, missing `PQ_TRANSPARENT`/`pqVin`/`pqVout`, and `PoolType(5)` rejection on nullifiers (plus unpopulated v7 `fee = 0` on both).
* **Tier:** nightly.
* **Protocol / Variant:** `v0.7.0-pq.0` compact.

### parity-2: UTXO and balance parity across indexers (mixed legacy + PQ)

* **Requirement:** "Semantic equivalence across `ztreamer` embedded, `ztreamer` remote, and `lightwalletd`".
* **Property:** Mixed legacy+PQ queries with duplicates, uppercase/expiry aliases (`>10,000` raw alias flood), wrong-network legacy t-addrs, pagination, and mid-stream tip moves agree across all three servers.
* **Method:** Execute identical mixed queries, alias floods, wrong-network legacy strings, pagination parameters, and tip shifts against `ztreamer` embedded, `ztreamer` remote, and `lightwalletd`.
* **Pass condition:** Identical balances and height-ordered UTXO sets, uniform cap rejections pre-F4Jumble, and atomic stream balances.
* **Negative control:** `lightwalletd` echoing uppercase/metadata `Address` (`service.go:1225`), or `ztreamer` `RemoteBackend` returning unsorted UTXOs, unbounded unary `GetTaddressBalance`, alias-flood vulnerability in `GetTaddressBalanceStream`, unpinned stream `.await`, and missing legacy network check.
* **Tier:** pull request.

### parity-3: Receiver history parity across indexers

* **Requirement:** "Semantic equivalence across `ztreamer` embedded, `ztreamer` remote, and `lightwalletd`".
* **Property:** All indexers emit matching deduplicated chain-ordered transaction sequences across coinbase PQ, same-block receive+spend, multi-output, and empty ranges.
* **Method:** Run differential queries over shared chains across `lightwalletd`, `ztreamer` embedded, and `ztreamer` remote.
* **Pass condition:** Returned `(height, data)` slices match byte-for-byte under their respective variant.
* **Negative control:** Omitting txid dedup (`hist-5`) or `n + j` outpoint offset causes one server to duplicate or miss a spend row.
* **Tier:** nightly.
* **Protocol / Variant:** `in-range created only` (`c6d1f53`) vs `all spends in range`.

### parity-4: Canonical PQ address acceptance and `Regtest` naming parity

* **Requirement:** "Semantic equivalence across `ztreamer` embedded, `ztreamer` remote, and `lightwalletd`".
* **Property:** `LightdInfo.chainName == "regtest"` on Regtest, and all 74 vectors in `pq_ua_lookup_vectors.json` yield identical verdicts.
* **Method:** Run `pq_ua_lookup_vectors.json` plus scheme `0x7f` / metadata / padding cases against `lightwalletd` `42d430e`, `ztreamer` embedded, and `ztreamer` remote on Regtest.
* **Pass condition:** `chainName == "regtest"` and 100% vector agreement across all three targets.
* **Negative control:** `lightwalletd` before `42d430e` reporting `"test"` on Regtest, or `ztreamer` `origin/master` rejecting scheme `0x7f` that `lightwalletd` `42d430e` accepts.
* **Tier:** pull request.
* **Protocol / Variant:** `32B vs 33B`, `scheme != 1` acceptance.

### parity-5: Mempool and broadcast parity across indexers

* **Requirement:** "Semantic equivalence across `ztreamer` embedded, `ztreamer` remote, and `lightwalletd`".
* **Property:** Accepted txids, rejection codes, unexcluded mempool sets, and `0`/`0xffffffffffffffff` height values match across `ztreamer` and `lightwalletd`.
* **Method:** Submit valid, consensus-rejected, unparseable, and oversized txs; compare `GetMempoolTx`, `GetMempoolStream`, `GetTransaction`, and `SendTransaction` across all three targets.
* **Pass condition:** Semantic parity on mempool txs, broadcast responses, and error codes.
* **Negative control:** Unparseable mempool entry causing `lightwalletd` to skip (`service.go:1080`) while `ztreamer` returns `Internal` (`project/mod.rs:85`), JSON quotes in `SendTransaction` (`service.go:759`), or `ztreamer` collapsing `-1` side-chain height to `NOT_FOUND` (`fetched_transaction.rs:34`).
* **Tier:** nightly.
* **Protocol / Variant:** `v0.7.0-pq.0` compact.

### parity-6: Reorg recovery and malformed-request status-code parity

* **Requirement:** "Semantic equivalence across `ztreamer` embedded, `ztreamer` remote, and `lightwalletd`".
* **Property:** Post-reorg chain views (including exact `GetTreeState` commitments) and error codes (`INVALID_ARGUMENT`, `UNIMPLEMENTED`, `OUT_OF_RANGE`, `NOT_FOUND`, `ABORTED`, `UNAVAILABLE`) agree across all three indexers.
* **Method:** Trigger same-height, 5-block, and 120-block reorgs, mid-reorg `GetTaddressTransactions` height shifts, and remote node restarts, plus send the malformed-request matrix to all three targets.
* **Pass condition:** Identical post-reorg chain/tree state and matching status codes.
* **Negative control:** `lightwalletd` `blockIngestorParallel` missing same-height reorg and `ingestorTreeCache.Reorg` (`common/common.go:684,753`), `Unknown` on `POOL_TYPE_INVALID`, `NotFound` on reorged `taddr` tx; `ztreamer` swapping `start > end`, skipping `tx.height` range checks, bypassing `ensure_ready`, and caching `pq_address_index` statically.
* **Tier:** nightly.

## Wallet PQ synchronization and spend-history properties

### sync-1: Complete spend-history retention and UTXO reconciliation

* **Requirement:** "Complete spend history, pre-range spends, and intra-block linking".
* **Property:** After funding and completely spending key `0` while keeping key `2` unspent, key `0` retains non-null `(spent_by, spent_height)` and `highest_used >= 2`; injecting a mismatched `GetAddressUtxos` stream fails closed.
* **Method:** Fund keys `0` and `2`, spend key `0` completely, sync Path A and Path B wallets, and inject an inconsistent auxiliary `GetAddressUtxos` response.
* **Pass condition:** Spent receipts keep `(spent_by, spent_height)`, balance equals key `2`, `highest_used >= 2`, and mismatched UTXO/history states return `SyncRequired` / error.
* **Negative control:** UTXO-only discovery leaving key `0` unmarked as used, or `wallet-libraries @ 8e36827` (`pq_transparent/history.rs:159-233`) omitting the `GetAddressUtxosStream` cross-check.
* **Tier:** pull request.
* **Protocol / Variant:** Path A (`compact`), Path B (`history` / `taddress`).

### sync-2: Pre-range spends, non-incremental history, and birthday regression

* **Requirement:** "Complete spend history, pre-range spends, and intra-block linking".
* **Property:** Incremental Path A and full-range Path B detect spends of pre-cursor coins; incremental `start > max(birthday, nu8_activation)` fails explicitly on Path B; `invalidate_birthday` recovers earlier coins and spends; unresolvable pre-`start` spends error rather than dropping silently.
* **Method:** Fund key `0` at `nu8 + 5`, sync to `nu8 + 20`, spend at `nu8 + 25`; run incremental Path A, full-range Path B, invalid incremental Path B `start = nu8 + 21`, earlier `invalidate_birthday`, and unresolvable pre-`start` spend injection.
* **Pass condition:** Both valid paths mark the coin spent at `nu8 + 25`; invalid incremental Path B and unresolvable pre-`start` spend error explicitly; birthday regression resets coverage and discovers all coins/spends.
* **Negative control:** Incremental Path B `[h_2+1..h_3]` under `c6d1f53` missing the spend (or masking cursor bugs via backfill), or `wallet-libraries @ 8e36827:pq_transparent/history.rs:226` silently dropping pre-`start` spends via `transactions.retain`.
* **Tier:** pull request.
* **Protocol / Variant:** Path A incremental vs Path B non-incremental (`c6d1f53`).

### sync-3: Same-block receive+spend, intra-block chains, shared outpoints, and duplicate spends

* **Requirement:** "Complete spend history, pre-range spends, and intra-block linking".
* **Property:** Mixed `L + j` outpoints, `tx_A -> tx_B -> tx_C` same-block chains (even if rows arrive unordered within height `h`), mid-batch window expansion (`h_k` settling key `9`, `h_k+2` funding key `15`), and duplicate mined spends all resolve cleanly or fail closed (`data_loss`).
* **Method:** Execute (1) `L=2, j=1` outpoint `3`, (2) same-block 3-hop chain with unordered rows, (3) mid-batch gap expansion, and (4) duplicate mined spend injection.
* **Pass condition:** Exact spend links and zero unspent balance on spent intermediates; key `15` discovered in one pass; duplicate mined spends return error and commit zero rows.
* **Negative control:** `zodl-history/pq_history.rs:801-861` single-pass output+spend loop losing `tx_spend` when `[tx_spend, tx_fund]` arrives out of order (`e8beb6d:pqIndexRows`), `vizor-compact:1027`/`zkool2-compact:1195`/`zodl-history:845` ignoring or overwriting duplicate spends, or `0`-based PQ outpoint indexing.
* **Tier:** pull request.
* **Protocol / Variant:** Path A (`compact`), Path B (`history`).

### sync-4: Partial-stream discard, mid-stream `ABORTED`, retry exhaustion, and atomic checkpointing

* **Requirement:** "Atomic commit, fail-closed checks, and Path A/B convergence".
* **Property:** Mid-stream `ABORTED`, persistent churn exceeding `MAX_ABORTED_RETRIES`, connection drops, `height=0`, trailing tx bytes, and inter-key crashes commit zero partial state and enforce `SyncRequired` until all watched keys share one tip.
* **Method:** Inject `ABORTED`, persistent churn past `MAX_ABORTED_RETRIES`, disconnect, `height=0`, trailing byte, and crash between key `0` and key `1` commits; query balance/issuance mid-recovery and after tip-refreshed retry.
* **Pass condition:** Zero partial rows persist; balance/issuance return `SyncRequired` on partial coverage; `MAX_ABORTED_RETRIES` halts cleanly; clean retry converges all keys to `(tip_B, hash_B)`.
* **Negative control:** Streaming rows directly into SQLite pre-EOF, unbounded `ABORTED` retry loops, or reporting balance while key `0` is at `tip_A` and key `1` is at `tip_B`.
* **Tier:** pull request.
* **Protocol / Variant:** Path A (`compact`), Path B (`history`).

### sync-5: Reorg consistency, stale-receipt isolation, chain continuity, `BranchId`, and unknown schemes

* **Requirement:** "Atomic commit, fail-closed checks, and Path A/B convergence".
* **Property:** Interrupted rescans hide stale `pq_transparent_receipts` across balance, UI history, AND `signing_checks::inputs`; `blocks[0]` bad `prev_hash` fails; Testnet/Mainnet change checks and post-NU8 `BranchId` + sibling `scheme = 0x7f` txs work cleanly.
* **Method:** Trigger a 3-block reorg, interrupt rescan after `invalidate_above` and probe `indexed_value`, `rows_on`, `balance`, and `signing_checks::inputs`; inject bad `blocks[0].prev_hash` at `checkpoint == None`; run Testnet change checks, post-NU8 `BranchId`, and sibling `scheme = 0x7f` outputs.
* **Pass condition:** All uncertified reads/pre-sign checks fail closed; continuity checks catch bad `blocks[0]`; non-Regtest networks, post-NU8 `BranchId`, and sibling `0x7f` outputs succeed.
* **Negative control:** `vizor-wallet-bonsai-fuzz` `indexed_value` (`bonsai.rs:51-55`), `rows_on` (`bonsai/history.rs:31-46`), and `signing_checks::inputs` (`signing_checks.rs:4-30`, plus hardcoded `&WalletNetwork::Regtest` at `L51`) bypassing `complete_tip()`; `vizor-compact:939,606` skipping `blocks[0]`/`checkpoint.block_hash`; `8e36827:173` hardcoding `BranchId::Nu8`; `vizor-history/v7_parser.rs:322` aborting on sibling `0x7f`.
* **Tier:** pull request.
* **Protocol / Variant:** Path A (`compact`), Path B (`history`).

### sync-6: Compact (Path A) vs History (Path B) differential state-machine equivalence

* **Requirement:** "Atomic commit, fail-closed checks, and Path A/B convergence".
* **Property:** `CompactWallet` projection == `HistoryWallet` projection == `ChainOracle` projection after every clean sync step across 256+ randomized DAG/reorg histories.
* **Method:** Execute the dual-driver stateful `proptest` state machine (`W=3, D=4` fast check on pull request; `W=10, D=1000` full differential fuzz on nightly).
* **Pass condition:** Zero state divergences across all runs.
* **Negative control:** Observed `pq-exp/*` drifts (`PQ_SETTLEMENT_DEPTH = 6` vs `10` vs `1,000`, `zodl-history` vs `zodl-compact` off-by-1 depth, `zodl-history:429` unsettled expansion, `8e36827` dropped pre-range spends) immediately produce shrunk counterexamples.
* **Tier:** nightly (fast `W=3, D=4` subset runs on pull request).
* **Protocol / Variant:** Path A vs Path B (`W=3/D=4` PR; `W=10/D=1000` nightly).

## Key-reuse prevention and budget preservation properties

### reuse-1: No receiver re-issuance after historical spend, reorg, or unsynced restore

* **Requirement:** "Monotonic non-reuse and settled-only window advancement".
* **Property:** Spent keys never re-issue; reorgs of externally funded keys never shrink next index below monotonic usage; unsynced restored wallets refuse issuance with `SyncRequired`; `Reused` fallback emits explicit reuse metadata.
* **Method:** (1) Fund & spend index `0`, request next key; (2) externally fund unissued `2`, reorg out, request next key; (3) fill window `0..W` unpaid, trigger `Reused`, inspect FFI result; (4) restore seed and call `issue` pre-sync.
* **Pass condition:** (1) Next index `>= 1`; (2) `2` not re-issued as `Fresh`; (3) `Reused` carries explicit warning flag; (4) unsynced restore returns `SyncRequired`.
* **Negative control:** Checking only UTXOs for `is_paid`, lowering `highest_used` on reorg (`vizor-compact:1220`, `vizor-history:809/888`, `zodl-history:1145`), omitting `SyncRequired` (`vizor-history:669`, `zkool2-history:455`, `zodl-history:1011`), or FFI collapsing `Fresh | Reused` (`vizor-wallet-bonsai-fuzz/keys/bonsai.rs:47`).
* **Tier:** pull request.

### reuse-2: Restore window advancement from settled spent receipts only

* **Requirement:** "Monotonic non-reuse and settled-only window advancement".
* **Property:** Funding key `5`, spending all its coins at `H + 5`, and restoring at `H + 999` keeps `discovery_end = 10`; restoring at `H + 1002` (with key `12` funded) advances `highest_settled = 5, discovery_end = 16` and discovers key `12`.
* **Method:** Fund key `5` at `H`, spend all of key `5` at `H + 5`, fund key `12` at `H + 1002`, and restore from seed at `H + 999` and `H + 1002`.
* **Pass condition:** `H + 999` stops at `discovery_end = 10`; `H + 1002` advances `discovery_end = 16` and recovers key `12` despite key `5` having `0` UTXOs.
* **Negative control:** UTXO-only restore missing key `12`, `zodl-history:427-431` expanding on unsettled `highest_used`/`issued_end`, or `vizor-*` (`6`)/`zkool2-*` (`10`) settling prematurely.
* **Tier:** pull request.

### reuse-3: Stale sync / missed spend blocks signing and protects signing-unit copy share

* **Requirement:** "Stale spend protection and exit reserve".
* **Property:** Pre-sign stale/tip-mismatched paths reserve `0` signing units and make `0` signer calls; a rejected signed broadcast keeps `count` incremented, and re-sync removes the spent coin before any rebuild.
* **Method:** Spend coin `c` on chain or invalidate coverage/advance live tip without syncing, call `propose` + `execute`; separately reject a stale signed broadcast via `SendTransaction` error, re-sync, and rebuild.
* **Pass condition:** `0` units reserved on stale pre-sign checks; rejected broadcast retains `count == 1`; post-sync rebuild omits `c`.
* **Negative control:** Skipping `complete_tip` (`vizor-wallet-bonsai-fuzz/signing_checks.rs:4-30`) or live-tip gating reserves and signs an unmineable double-spend, or returning the unit on `SendTransaction` failure violates companion `budget-10`.
* **Tier:** pull request.

### reuse-4: Exit reserve accuracy across unconfirmed, mined, and cancelled spends

* **Requirement:** "Stale spend protection and exit reserve".
* **Property:** With test copy share `C = 4`, reserved pending `c1` cannot be double-selected, and issuance/change to `k` stops at the exact boundary so every unspent coin remains spendable within `C`.
* **Method:** Set `C = 4`, fund `c1, c2`, sign pending spend of `c1` (`reserved=1, unspent_unreserved=1, retryable_in_flight=1`), attempt concurrent proposal over `c1`, fund `c3` (triggering `3 <= 3` halt), mine `c1` (allowing `c4`, then halting again), and spend `c2..c4` plus cancel/replace `c1`.
* **Pass condition:** `c1` never re-proposed while pending; issuance/change halts whenever `C - reserved <= unspent_unreserved + retryable_in_flight`; all coins spend to `0` within `C = 4`.
* **Negative control:** Allowing duplicate selection of pending `c1`, omitting exit reserve (`wallet-libraries @ 8e36827`), or omitting `retryable_in_flight(k)` from the reserve inequality.
* **Tier:** pull request.

## Indexer disclosure and sync privacy properties

### priv-1: Capability, network-identity, and privacy-mode gate before PQ receiver disclosure

* **Requirement:** "Pre-dispatch gating, Path A zero-disclosure, and log redaction".
* **Property:** On capability mismatch, wrong `chainName`, wrong block-1 `prev_hash` under `"test"`, or `PrivateRequired` (pre-sync or flipped mid-sync), zero receiver-identifying RPCs leave the wallet.
* **Method:** Use a capturing mock server testing false capability flags, Mainnet vs `"test"`, Testnet vs `"test"` + Regtest genesis `prev_hash`, and `PrivateRequired` pre-sync and mid-sync flips.
* **Pass condition:** Every check fails closed and server captures `0` `GetPqReceiverHistory`/`GetTaddress*`/`GetAddressUtxos*` calls after refusal/toggle.
* **Negative control:** `pq-exp/vizor-history:122-126`, `zkool2-history:1064-1067`, and `zodl-history:1260-1267` omitting `chain_name` and block-1 `prev_hash` checks (`8e36827/history.rs:55-96` `check_index`).
* **Tier:** pull request.
* **Protocol / Variant:** Path B (`history` / `taddress`).

### priv-2: Path A compact sync discloses zero receivers/txids and works under `PrivateRequired`

* **Requirement:** "Pre-dispatch gating, Path A zero-disclosure, and log redaction".
* **Property:** Captured outbound RPCs contain only `GetLightdInfo`, `GetLatestBlock`, `GetBlock` (genesis check), and `GetBlockRange(..., PQ_TRANSPARENT)`; `PrivateRequired` completes; wrong `chainName` fails closed.
* **Method:** Inspect `CapturingLwd` RPC logs over full gap-limit expansion + reorg under `PrivateRequired` and mismatched `chainName`.
* **Pass condition:** Zero receiver/txid RPCs sent; `PrivateRequired` succeeds; mismatched `chainName` fails closed.
* **Negative control:** Silently falling back from `GetBlockRange` to `GetPqReceiverHistory` under `PrivateRequired`, or skipping `chain_name` verification (`pq-exp/vizor-compact/lwd.rs:184`).
* **Tier:** pull request.
* **Protocol / Variant:** Path A (`PQ_TRANSPARENT`).

### priv-3: Zero unredacted receiver, commitment, txid, or raw-tx leaks in logs and errors

* **Requirement:** "Pre-dispatch gating, Path A zero-disclosure, and log redaction".
* **Property:** Across all `tracing` / `log` levels (`trace`+) and error paths during sync, issuance, reorgs, and RPC failures, zero unredacted identifiers or raw hex prefixes appear.
* **Method:** Attach a memory log/tracing subscriber (`capture_spans` / `log_redaction.rs` pattern) over full sync, error, and reorg runs and scan emitted strings for test `tu` addresses, commitments, txids, and raw tx bytes.
* **Pass condition:** Zero unredacted occurrences across all captured logs, spans, and formatted errors.
* **Negative control:** `pq-exp/zkool2-history/rust/src/net/lwd.rs:128-138` (`debug!("LWD raw_tx: ... txid={} ... raw_hex_first120={}")`).
* **Tier:** pull request.

## Chain reorganization and snapshot atomicity properties

### reorg-1: Atomic rollback across compact cache, address index, UTXO set, and mempool

* **Requirement:** "Atomic server rollback and deep-reorg recovery".
* **Property:** After both a same-height tip replacement and a multi-block reorg dropping a receipt, resurrecting a spent coin, mining a mempool tx (even mid-refresh), and evicting an orphan conflict, all RPCs reflect the winning fork immediately.
* **Method:** Build chain to `h_a + 12`, trigger same-height replacement (`BestBlockHash` changed at `Blocks` unchanged) and multi-block fork at `h_a`, and query all RPCs under parallel block ingestion and mid-refresh mempool polling.
* **Pass condition:** All compact, tree-state, UTXO, balance, history, and mempool views match a fresh indexer on the winning chain; orphaned `GetBlock` by hash returns `NOT_FOUND`.
* **Negative control:** `lightwalletd` `blockIngestorParallel` (`common/common.go:684, 753`) missing same-height reorgs and omitting `ingestorTreeCache.Reorg(height - 1)`, `GetMempoolTx` (`frontend/service.go:960, 1067`) serving stale/mid-refresh mined txs, or `IndexWriter` leaving orphaned `hash_to_height` entries.
* **Tier:** pull request.

### reorg-2: Deep reorganization (>100 blocks, up to `MAX_BLOCK_REORG_HEIGHT`) recovery and readiness

* **Requirement:** "Atomic server rollback and deep-reorg recovery".
* **Property:** Reorg depths `{101, 251, 999, 1000}` (with `d=1000` extending to `T+1`, 1,001 replacement blocks) fail closed with `UNAVAILABLE` during recovery and converge to `ready = true` matching a fresh winning-fork index.
* **Method:** Sync indexer to `T = 1,250`, inject reorg depths `{101, 251, 999, 1000}` (+ extension to `1,251`), poll readiness and all compact/address RPCs during and after recovery.
* **Pass condition:** Zero stale reads during recovery (`UNAVAILABLE` across all RPCs); full convergence and `verify_continuity()` pass for `d = 1000` extending to `T+1`.
* **Negative control:** `ztreamer` `poll_canonical_head` (`crates/sync/src/head/mod.rs:177`) wedging `recover_deep_reorg` with `HeadError::Window` on `d = 1000` + `T+1` (`ready = false` permanently), and `address/mod.rs:98` bypassing `ensure_ready`.
* **Tier:** pull request.

### reorg-3: Mid-stream reorg aborts `GetBlockRange` and `GetBlockRangeNullifiers` without unlinked blocks

* **Requirement:** "Mid-stream aborts, fork-height sentinel, and multi-RPC torn-read protection".
* **Property:** Injecting a reorg below or ahead of the cursor mid-stream (or between compact chunk read and `backend.block(hash)`) yields a valid hash-linked prefix followed by `ABORTED`/`UNAVAILABLE`, never `OK`.
* **Method:** Stream `[0, 200]` and `[200, 0]` (`[]`, `[TRANSPARENT]`, `[PQ_TRANSPARENT]`), pause after chunk 1, inject reorgs at `30` and `150` and during `backend.block(hash)`.
* **Pass condition:** Every emitted block links continuously by `prevHash`; stream terminates with `ABORTED`/`UNAVAILABLE` and emits zero orphaned transparent txs post-switch.
* **Negative control:** Chunk readers skipping `first.previous_hash == last_hash`, or `CompactService::range` (`blocks/mod.rs:126`) fetching orphaned `backend.block(hash)` before chunk boundary verification.
* **Tier:** pull request.
* **Protocol / Variant:** `compact`, `legacy`.

### reorg-4: Mid-stream, deep (>100), and double-reorg (`A->B->A`) certification in `GetPqReceiverHistory`

* **Requirement:** "Receiver History Queries" and "Mid-stream aborts, fork-height sentinel, and multi-RPC torn-read protection".
* **Property:** Across stale empty-tail cache, tail reorg, >100-block reorg, early `A -> B -> A`, delayed `A -> B -> A` (after emitting `tx_B`), and duplicate/unordered `getaddresstxids` (`[tx_spend, tx_fund]`), no uncertified or out-of-order response exits `OK`.
* **Method:** Drive the six adversarial fault schedules (`a`–`f`) against `GetPqReceiverHistory(1, (250, hash_A_250))` for both funded and zero-match receivers.
* **Pass condition:** Every uncertified/reorged schedule terminates `ABORTED`; snapshot-isolated canonical responses emit each tx at most once in `(height, tx_index)` order without dropping same-block spends.
* **Negative control:** `lightwalletd` `e8beb6d:frontend/pqhistory.go`: `pqTailBlocks` (`127-149`), `checkPqBoundary` (`169-225`) failing both early and delayed `A -> B -> A`, and `pqIndexRows` + `pqTouch` (`199-278`) duplicating/dropping unordered `[tx_spend, tx_fund]`.
* **Tier:** pull request.
* **Protocol / Variant:** `history` (`origin/pr-1`).

### reorg-5: Mid-stream reorg aborts `GetTaddressTransactions` and `GetTaddressTxids` on height or fork change

* **Requirement:** "Mid-stream aborts, fork-height sentinel, and multi-RPC torn-read protection".
* **Property:** Reorg shifting `tx_1` to `end+1`, `start-1`, `0`, `-1`, or `-5` between index read and tx lookup aborts cleanly without emitting `tx_1`; `start > end` returns `INVALID_ARGUMENT`.
* **Method:** Mirror and extend `transparent_range_reorg_test.go` for PQ `tu` and mixed batches across `[419200, 419210]`, omitted `end`, and `start > end`.
* **Pass condition:** Zero out-of-range/orphaned rows emitted; stream ends `ABORTED` (or `NOT_FOUND` for purged); `start > end` returns `INVALID_ARGUMENT`.
* **Negative control:** `ztreamer` `taddress_transactions` (`crates/service/src/compact/address/mod.rs:43-68`) swapping `start > end`, skipping `start <= tx.height <= end` (emitting `419211` / `419199`), and returning `UNAVAILABLE` on missing tx.
* **Tier:** pull request.
* **Protocol / Variant:** `taddress`.

### reorg-6: Tip-consistent `GetAddressUtxos` and `GetTaddressBalance` across mixed legacy and PQ sets

* **Requirement:** "Atomic server rollback and deep-reorg recovery".
* **Property:** Injecting a block or reorg moving `V` from legacy `L` to PQ `P` between reads or stream iterations returns `V` at a single tip or fails closed (`UNAVAILABLE`/`ABORTED`), never `0` or `2V`.
* **Method:** Trigger `L -> P` block and reorg transitions mid-execution across `GetAddressUtxos`, `GetAddressUtxosStream`, `GetTaddressBalance`, and `GetTaddressBalanceStream`.
* **Pass condition:** Returned UTXOs and balances represent one atomic tip (`V`) or fail closed (`UNAVAILABLE`/`ABORTED`).
* **Negative control:** Omitting `read_pair_at_one_tip` (`embedded/src/backend.rs:80-96`), or `ztreamer`'s `get_taddress_balance_stream` (`crates/service/src/grpc.rs:150-175`) summing per address across `.await` without tip pinning.
* **Tier:** pull request.
* **Protocol / Variant:** `taddress`.

### reorg-7: Fork-height sentinel `0xffffffffffffffff` vs mempool `0` vs `NOT_FOUND` in `GetTransaction`

* **Requirement:** "Mid-stream aborts, fork-height sentinel, and multi-RPC torn-read protection".
* **Property:** Mined best-chain (`150`), mempool (`0`), orphaned side-chain (`0xffffffffffffffff`), and unknown (`NOT_FOUND`) transactions map accurately across server RPCs and wallet handlers.
* **Method:** Construct all four tx states, query `GetTransaction`, `GetTaddressTransactions`, and `GetPqReceiverHistory`, and feed `RawTransaction { height: 0xffffffffffffffff }` into wallet sync/reorg handlers.
* **Pass condition:** Exact height/status codes on `GetTransaction`; exclusion from mined RPCs; wallet treats `0xffffffffffffffff` as orphaned (`confirmations = 0`, UTXO reverted, signing count preserved).
* **Negative control:** `ztreamer` `RemoteBackend` `FetchedTransaction::height()` (`crates/remote/src/backend/fetched_transaction.rs:32-35`) returning `NOT_FOUND` for `-1` side-chain txs because `u32::try_from(-1)` collapses `-1` to `None`, or a wallet treating `u64::MAX >= birthday` as confirmed.
* **Tier:** pull request.

### reorg-8: Torn-read detection across `GetLatestBlock -> GetTaddressTransactions -> GetAddressUtxos -> GetBlockRange`

* **Requirement:** "Mid-stream aborts, fork-height sentinel, and multi-RPC torn-read protection".
* **Property:** All six torn/stale scenarios `(a)`–`(f)` fail closed with `ABORTED`/`UNAVAILABLE`/`DATA_LOSS`/`SyncRequired`, committing zero partial checkpoints and reserving zero signing units.
* **Method:** Inject (a) 1s `HeadFollower` lag (`visible_tip = N`, `UTXOs = N+1`), (b)/(c) `A -> B` reorg mid-sequence, (d) `A -> B -> A` across `GetTaddressTransactions` vs `GetAddressUtxos`, (e) remote node restart disabling PQ indexing while cached `true`, and (f) interrupted rescan followed by `indexed_value`, `rows_on`, and `signing_checks::inputs`.
* **Pass condition:** Zero torn checkpoints commit, `GetAddressUtxos` never leads `HeadFollower`, and interrupted rescans fail closed across all wallet gates.
* **Negative control:** Skipping closing `GetLatestBlock`/UTXO cross-check, `ztreamer` `address/mod.rs` lag & `RemoteBackend` stale startup probe (`remote/src/backend/mod.rs:96`), and `vizor-wallet-bonsai-fuzz` `indexed_value`/`rows_on`/`signing_checks::inputs` (`signing_checks.rs:4-30`) missing `complete_tip()`.
* **Tier:** pull request.
* **Protocol / Variant:** `taddress + compact`.

### reorg-9: Wallet rollback of unsettled receipts and resurrected spends preserves signing counts

* **Requirement:** "Wallet reorg rollback and atomic stream discard".
* **Property:** Post-reorg UTXOs, resurrected coins, `spent_by` links, and `highest_settled` match the surviving chain while `highest_used` and signing counts remain monotonically non-decreasing.
* **Method:** Execute (1) receive + spend at `h`/`h+1` then reorg at `h-1` dropping spend only, (2) receive + spend both dropped after wallet signed a spend, and (3) receipt shifted to `h+2` with changed `n + j` outpoint index.
* **Pass condition:** Exact surviving-chain UTXO/spend state, resurrected coins spendable after confirmation depth, monotonic `highest_used` and signing counts, and linked 1,000-block settlement.
* **Negative control:** Retaining orphaned `pq_transparent_receipts`, failing to clear `spent_by` on resurrected coins, or decrementing signing count when a signed spend is orphaned.
* **Tier:** pull request.
* **Protocol / Variant:** Path A (`compact`), Path B (`history`).

### reorg-10: Pre-range spend reorg consistency across incremental `compact` vs `history` sync

* **Requirement:** "Wallet reorg rollback and atomic stream discard".
* **Property:** Both engines record `c` spent at `h_2`, resurrected at `h_a`, and spent at `h_2'`, whereas calling `GetPqReceiverHistory` incrementally over `[h_1+11, 70]` omits the spend per `c6d1f53`.
* **Method:** Fund `c` at `50`, sync to `60`, spend `c` at `65`, sync to `70`, reorg at `62` dropping spend and mining new spend at `68`, re-sync both wallets; also verify incremental `GetPqReceiverHistory([61, 70])` omission.
* **Pass condition:** Path A and non-incremental Path B match at heights `60`, `70`, and post-reorg `68`; incremental `GetPqReceiverHistory` demonstrates why `birthday` scan or UTXO check is mandatory.
* **Negative control:** Path B wallet querying `GetPqReceiverHistory` incrementally from `last_checkpoint + 1` under `c6d1f53`, missing the spend at `65` and double-spending `c` (burning a signing unit).
* **Tier:** pull request.
* **Protocol / Variant:** `compact` vs `history` (`c6d1f53`).

### reorg-11: Client atomically discards partial stream rows on mid-stream reorg abort

* **Requirement:** "Wallet reorg rollback and atomic stream discard".
* **Property:** SQLite DB state and `PqPoolState` remain identical to pre-stream state after any mid-stream abort, and retry against a clean fork omitting those prefix rows commits only the clean fork.
* **Method:** Emit valid receipt row 1 + valid spend row 2 then terminate with `ABORTED`/`UNAVAILABLE`/reset across each streaming RPC; inspect SQLite before and after retry on a competing fork.
* **Pass condition:** Zero orphaned prefix rows or checkpoint mutations persist after error; clean-fork retry matches winning chain exclusively.
* **Negative control:** Inserting each `RawTransaction` or `CompactBlock` into SQLite inside `while let Some(row) = stream.message().await?` prior to stream `EOF`.
* **Tier:** pull request.

### reorg-12: Wallet rewind clears completion caches and enforces 1,000-block window settlement depth

* **Requirement:** "Wallet reorg rollback and atomic stream discard".
* **Property:** (a) Rewinding past a spend of a coin funded before `rewind_height` clears completion cache from birthday and recovers the coin; (b) receipts shallower than `1,000` linked blocks keep `highest_settled = None` and `discovery_end = W` (`10`).
* **Method:** (a) Fund at `5`, spend at `15`, sync to `20`, reorg at `10` dropping spend and rewind; (b) fund key `0` at `10`, advance to `20` (10 confs), issue `0..9`, verify index `10` fails with `AwaitingSettlement` (plus full 1,000-block test at nightly).
* **Pass condition:** Resurrected height-`5` coin is rediscovered; `discovery_end` stays at `10` until 1,000 linked blocks settle.
* **Negative control:** `pq-exp/vizor-compact:pq_compact.rs:29` and `vizor-history:pq_transparent.rs:27` using `PQ_SETTLEMENT_DEPTH = 6`, or clearing completion cache only down to `rewind_height` (`10`) and missing the resurrected coin at `5`.
* **Tier:** nightly (`pull request` for unit model subset).
* **Protocol / Variant:** unit subset on pull request; full `1,000`-block on nightly.

# Test interfaces

This section is informative. It defines the test instrumentation, adversarial fault selector, reference state-machine model, negative control registry, and evidence format used to run all conformance properties across `ztreamer`, `lightwalletd`, and wallet sync engines (`wallet-libraries`, `vizor-wallet`, `pq-exp/*`), patterned after the companion wallet conformance ZIP [^zips-45] and `bonsai-props.py`.

## Event trace

A test-only trace sink captures structured JSON events at the gRPC server boundary, indexer/backend seam, and wallet-sync/database seam:

* `request_received`: `rpc`, `range_start`, `range_end`, `pool_types`, keyed opaque `address_tag` (never raw receiver or commitment).
* `capability_check`: `lightwallet_protocol_version`, `chain_name`, `pq_transparent_support`, `pq_receiver_history_support`, `decision` (`proceed | fail_closed_unimplemented | fail_closed_network_mismatch | fail_closed_privacy_policy`).
* `snapshot_or_tip_lock`: `pinned_tip_height`, `pinned_tip_hash`, `generation`, `durable_tip`, `ready`, `tip_fresh`.
* `parser_decision`: `tx_version`, `txid`, `legacy_vin_count`, `legacy_vout_count`, `pq_vin_count`, `pq_vout_count`, `v7_fee_delta`, `accepted_or_reason`.
* `index_or_cache_read`: `store` (`lmdb_sealed | lmdb_mutable | volatile_head | address_index | utxo_set | mempool_cache | block_cache | tree_state_cache`), `read_generation`, `height_or_range`, `cache_hit`.
* `reorg_event`: `old_tip_height`, `old_tip_hash`, `common_ancestor_height`, `common_ancestor_hash`, `new_tip_height`, `new_tip_hash`, `reorg_depth`, `is_deep`.
* `stream_row_emitted`: `row_index`, `height`, `block_hash_or_txid`, `bytes_encoded`.
* `stream_aborted_or_completed`: `terminal_status`, `rows_emitted`, `end_hash_verified`.
* `wallet_checkpoint_committed`: `account_tag`, `checkpoint_height`, `checkpoint_hash`, `highest_used`, `highest_settled`, `discovery_end`, `txs_committed`, `receipts_committed`, `spends_committed`.
* `receiver_issued`: `account_tag`, `key_index`, `issue_kind` (`fresh | reused | refused_awaiting_settlement | refused_no_pq_server`), `pool_persisted_before_return`.
* `signing_unit_reserved`: `account_tag`, `key_index`, `unit_number`, `txid`, `sighash_digest`, `from_saved_reply`.

**Zero-disclosure & trace sequence invariants:** Trace records, error messages, metric labels, and logs MUST contain zero raw `tu`/`t1`/`t3` addresses, 32-byte commitments, 33-byte receivers, secrets, or candidate signature bytes (`priv-3`, companion `key-7`). Furthermore, `receiver_issued` never precedes `capability_check(proceed)`, `wallet_checkpoint_committed` never follows `stream_aborted_or_completed(terminal_status != ok)`, and zero receiver-disclosing `request_received` events occur under `PrivateRequired`.

## Adversarial indexer and chain fault selector

Mirroring the companion ZIP's `Fault selector`, tests drive a 7-dimension selector:

```text
protocol_variant, backend_mode, sync_mode, rpc, reorg_pattern, fault_site, mutation
```

* **`protocol_variant`:** `compact_pq_v0_7_0`, `history_pr1`, `taddress_txs`, `legacy_v0_6_0`.
* **`backend_mode`:** `ztreamer_embedded` (`InProcessBackend`), `ztreamer_remote` (`RemoteBackend` + `MockNode`), `lightwalletd_zcashd` (`lwdStreamer` + HTTP stub), `darkside_mock` (`DarksideStreamer`), `adversarial_shim`.
* **`sync_mode`:** `compact_inline`, `compact_catchup`, `history_full_range`, `taddress_incremental_utxo_crosscheck`, `restore_from_seed`, `crash_resume`.
* **`rpc`:** `GetLightdInfo`, `GetLatestBlock`, `GetBlock`, `GetBlockNullifiers`, `GetBlockRange`, `GetBlockRangeNullifiers`, `GetPqReceiverHistory`, `GetTaddressTransactions`, `GetTaddressTxids`, `GetAddressUtxos`, `GetAddressUtxosStream`, `GetTaddressBalance`, `GetTaddressBalanceStream`, `GetTransaction`, `GetMempoolTx`, `GetMempoolStream`, `SendTransaction`.
* **`reorg_pattern`:** `none`, `same_height_reorg`, `shallow_volatile_1_to_10`, `durable_mutable_11_to_100`, `deep_sealed_101_to_999`, `deep_max_1000_plus_extend`, `deep_double_reorg_gt_100`, `reorg_to_shorter_chain`, `mid_stream_chunk_boundary`, `coin_resurrection_spend_dropped`, `same_block_spend_fork`, `mempool_evict_or_remine`.
* **`fault_site`:** `capability_handshake`, `v7_parser`, `outpoint_indexing`, `compact_projection`, `address_codec`, `snapshot_tip_pin`, `tail_walk_boundary`, `address_index_lookup`, `utxo_set_lookup`, `tx_lookup`, `mempool_cache`, `stream_framing`, `codec_dos_guard`, `wallet_checkpoint`, `wallet_settlement`.
* **`mutation`:** `silent_pq_drop`, `outpoint_index_off_by_one`, `omitted_spend`, `omitted_receipt`, `pre_range_spend_drop`, `torn_tip_snapshot_skew`, `duplicate_txid`, `out_of_range_height`, `mempool_leak_into_mined_rpc`, `non_canonical_address`, `capability_lie`, `partial_stream_error_without_abort`, `dos_payload`, `misstated_mined_height`, `side_chain_height_collapsed_to_not_found`, `cache_lag_at_end_hash`, `same_height_reorg_blind_spot`, `missing_tree_cache_reorg`, `mid_refresh_mined_mempool_tx`, `stale_remote_capability_probe`, `unordered_intra_block_index`, `sibling_unknown_scheme_parser_abort`, `aborted_retry_exhaustion_and_stale_signing_check`, `unamended_v7_or_varint_or_fee_wrap`.

Existing test seams extended by this harness include `ztreamer`'s `EphemeralService`, `HeadFollower`, and `MockNode` (`crates/service/src/test_utils.rs`, `crates/remote/src/test_utils.rs`), and `lightwalletd`'s `DarksideStreamer` (`common/darkside.go`) and `transparentRangeBackend` (`frontend/transparent_range_reorg_test.go`).

## Reference indexer and wallet-sync state machine model

An independent ground-truth oracle maintains:

```text
ModelState = (
    ChainDAG,        // full block fork tree (coinbase, legacy, v7 PQ, shielded)
    ActiveTip,       // (height, hash) of best chain
    Mempool,         // unmined valid txs
    SideChainTxs,    // non-canonical txs (0xffffffffffffffff oracle)
    IndexerSnapshot, // (durable_tip, sealed_through, volatile_head, generation, ready, tip_fresh)
    WalletDB,        // scanned blocks, receipts, spends, checkpoints, sidecar caches, window W
    BudgetState,     // per-key monotonic signing counts and saved replies
)
```

Generated operation sequences (`MineBlock`, `SubmitTx`, `Reorg`, `IndexerStep`, `QueryRPC`, `WalletSync`, `WalletIssueReceiver`, `WalletRestoreFromSeed`) assert twelve invariants after every step:
1. Synced blocks `[0..=visible_tip]` are hash-linked and equal `ChainDAG.canonical`.
2. Deep recovery (`ready == false`) fails closed (`UNAVAILABLE`) across tip-sensitive and address RPCs.
3. Reorged streams never emit unlinked blocks, out-of-range heights, `0`, or `0xffffffffffffffff` as mined, and never exit `OK` when uncertified.
4. `GetTransaction.height` distinguishes `0` (mempool), `0xffffffffffffffff` (side chain), `0 < h < u64::MAX` (best chain), and `NOT_FOUND`.
5. Compact (`PQ_TRANSPARENT`), `GetPqReceiverHistory([birthday, tip])`, and `GetTaddressTransactions` + `GetAddressUtxos` agree at `ActiveTip` (modulo `c6d1f53` pre-range semantics).
6. `CompactPqTxOut.index == n + j` and `GetAddressUtxosReply.index == n + j` even with `vout` pruned.
7. Wallet DB unspent outputs, `spent_by` links, and balances match `ChainDAG.canonical` after every completed sync.
8. Aborted streams or mid-sync crashes leave zero partial rows or checkpoint changes in `WalletDB`.
9. `highest_used` never decreases on reorgs; `highest_settled` advances only with 1,000 parent-linked descendant blocks and active tip.
10. `issued_end <= discovery_end(W)` and seed restore at any step watches every key index ever issued or funded.
11. Signing-unit counts never decrease across reorgs, failed broadcasts, or rewinds (`budget-10` [^zips-45]).
12. Zero raw receivers, commitments, txids, or secret bytes appear in `EventTrace` or log sinks.

## Negative control registry

Every property test must confirm failure against its registered observed defect or synthetic `FaultSelector` / build-tag control before passing:

| Negative Control ID | Kind | Concrete Defect / Mutation | Properties Gated |
|---------------------|------|----------------------------|------------------|
| `NC-ZTR-COMPACT-DROP` | Observed (`ztreamer` `61ffb35`) | Missing `PQ_TRANSPARENT`/`pqVin`/`pqVout`, `GetBlock` transparent omission, `has_payload()` drop, `Nullifiers` rejection | `cap-1`, `cap-3`, `cap-5`, `compact-1`, `compact-5`, `compact-7`, `parity-1` |
| `NC-ZTR-V7-SKEW` | Observed (`ztreamer` `05e575e` & `61ffb35`) | `V7_GROUP_ID = 0xffff_fff7`, `v7.rs:81` opaque `(0, 1)`, 12B header `05e575e`, hardcoded `fee = 0` | `parse-1`, `parse-2`, `parse-4`, `parse-8`, `compact-2` |
| `NC-ZTR-WINDOW-1000` | Observed (`ztreamer` `head/mod.rs:177`) | `HeadError::Window` wedge on 1,000-block reorg extending to `T+1` | `reorg-2` |
| `NC-ZTR-ADDR-BYPASS` | Observed (`ztreamer` `address/mod.rs`, `grpc.rs:152-171`, `ua.rs:178`) | Skips `ensure_ready`, swaps `start > end`, skips `tx.height` bounds, missing balance cap & alias-flood DoS, unpinned stream, `scheme != 1` `INVALID_ARGUMENT` | `addr-5`, `utxo-6`, `backend-3`, `backend-4`, `hist-9`, `parity-2`, `reorg-2`, `reorg-5`, `reorg-6`, `reorg-8` |
| `NC-ZTR-SIDECHAIN-404` | Observed (`ztreamer` `fetched_transaction.rs:34`) | `u32::try_from(-1)` maps side-chain `-1` to `None` -> `NOT_FOUND` | `reorg-7`, `parity-5`, `parity-6` |
| `NC-ZTR-STALE-PROBE` | Observed (`ztreamer` `remote/mod.rs:96`) | One-shot `PROBE_LOCK` / activation height cache across remote node restarts | `backend-2`, `reorg-8`, `parity-6` |
| `NC-LWD-POOL-CAPS` | Observed (`lightwalletd` `989fe2c`/`42d430e`) | Missing `PQSupport()` check in `GetBlockRange`/`GetMempoolTx`, `codes.Unknown` on `POOL_TYPE_INVALID`, silent `PoolType(99)`, `tutest` Regtest fallback (`989fe2c`) | `cap-2`, `cap-4`, `cap-6`, `compact-8`, `mempool-2` |
| `NC-LWD-ABA-101` | Observed (`lightwalletd` `e8beb6d:pqhistory.go:169-225`) | `>100`-block `A -> B -> A` omits Fork `A` rows or streams foreign `tx_B` and exits `OK` | `cap-8`, `hist-2`, `reorg-4` |
| `NC-LWD-CACHE-LAG` | Observed (`lightwalletd` `e8beb6d:pqhistory.go:127-149`) | `pqTailBlocks` trusts stale `s.cache` without checking `range.end` on node | `cap-8`, `hist-1`, `reorg-4` |
| `NC-LWD-SAME-HEIGHT` | Observed (`lightwalletd` `common/common.go:684,753`) | `blockIngestorParallel` polls `ci.Blocks` instead of `BestBlockHash` and omits `ingestorTreeCache.Reorg` | `reorg-1`, `mempool-4`, `parity-6` |
| `NC-LWD-MEMPOOL-STALE` | Observed (`lightwalletd` `service.go:710,743,960,1067`) | 2s `mempoolMap` lag, `getrawtransaction 0` blind spot, `SendTransaction` JSON quotes & `codes.Unknown` | `mempool-5`, `mempool-6`, `reorg-1` |
| `NC-LWD-INDEX-ORDER` | Observed (`lightwalletd` `e8beb6d:pqhistory.go:199-278`) | Missing txid dedup and unordered `getaddresstxids` `[tx_spend, tx_fund]` dropping spend in `pqTouch` | `hist-5`, `sync-3`, `reorg-4` |
| `NC-EXP-SETTLE-6` | Observed (`pq-exp/vizor-*` `PQ_SETTLEMENT_DEPTH = 6`, `zodl-history:429`) | Shallow settlement (`6`/`10`) and unsettled window expansion | `reuse-2`, `reorg-12`, `sync-6` |
| `NC-EXP-SCHEME-7F-ABORT` | Observed (`vizor-history/v7_parser.rs:322`, `vizor-wallet/signing_checks.rs:4-30`) | Strict single-scheme abort on sibling `0x7f`; uncertified `indexed_value`/`rows_on`/`signing_checks::inputs` | `sync-5`, `reuse-3`, `reorg-8` |
| `NC-WL-PRE-RANGE-DROP` | Observed (`wallet-libraries@8e36827:history.rs:226`, `c6d1f53`) | Incremental `GetPqReceiverHistory` or `transactions.retain` drops pre-range spends, causing double-spend unit loss | `addr-9`, `hist-7`, `sync-2`, `reorg-10` |
| `NC-WL-SINGLE-PASS-REUSE` | Observed (`zodl-history:801-861,1011,1145`, `vizor-compact:1220`, `zkool2-history:128`) | Single-pass intra-block spend loss, lowering `highest_used` on reorg, missing `SyncRequired`, raw tx debug logging | `sync-3`, `reuse-1`, `priv-1`, `priv-3` |
| `NC-SYN-FAULTS` | Synthetic (`FaultSelector` / build tags) | `pq_index_zero_based`, `commit_partial_stream_rows`, `skip_blocks0_prevhash`, `skip_header_bounds`, `skip_ua_padding_bits`, `skip_codec_bounds` | `parse-3..10`, `addr-1..8`, `compact-3..9`, `utxo-1..7`, `hist-3..8`, `mempool-1..3`, `sync-1..4`, `reorg-3..11` |

## Evidence record

Each verification run emits a `catalog.json` snapshot (pinning property definitions) and per-case `results.jsonl` records containing `property`, `status`, `layer`, `protocol_variant`, `backend_mode`, `sync_mode`, `negative_control` (`id`, `ran`, `failed_as_expected`), `commit`, `toolchain`, `seed`, `cases`, `fault_selector`, `shrunk_case_path`, `trace_sha256`, `trace_scrub_clean`, `budget_counts_before/after`, and `raw_output_sha256`.


# Limits of testing

* **Default branch unmerged features.** Neither `ztreamer` `origin/master` (`61ffb35`) nor `lightwalletd` `main` (`42d430e`) currently ships `GetPqReceiverHistory`, and `ztreamer` lacks `PQ_TRANSPARENT` / `pqVin` / `pqVout`. Properties targeting those surfaces execute against feature branches, prototype branches, or adversarial stubs until upstream converges.
* **Mock and Darkside node fidelity.** `MockNode`, `NodeBlocks`, and `DarksideStreamer` (`darksideSetTxID` double-SHA256 limitation in `lightwalletd/common/darkside.go:125`) omit full Equihash proof-of-work and real LMDB/`tokio` lock contention; live regtest differential runs remain necessary at the `release` tier.
* **Bounded state-machine exploration.** Property tests cover bounded heights (e.g., `0..2,500`) and generated faults; passing shows no counterexample was generated within the configured case budget, not mathematical absence of bugs at multi-million-block mainnet scales.
* **Misstated mined heights (`settlement-6` in [^zips-45]).** Current light-client protocols do not authenticate `RawTransaction.height` against a header proof-of-work chain with Merkle transaction inclusion proofs.
* **Filesystem crash and side-channel timing.** In-process simulated crashes cannot verify OS `fsync` behavior or sidecar database atomicity across power loss, and trace scrubbers do not prevent packet-timing correlation across Tor and direct block streams.
* **Provisional constants and Regtest gating.** Provisional `0x04` encodings, placeholder ZIP 32 derivation constants, and `ztreamer`'s Regtest-only PQ indexing gates prevent live Mainnet/Testnet integration testing before NU8 activation.


# Open questions

1. **Canonical PQ sync protocol (`PQ_TRANSPARENT` vs `GetPqReceiverHistory` vs `GetTaddressTransactions`).** Should `lightwallet-protocol` mandate both `PoolType.PQ_TRANSPARENT = 5` compact blocks (needed for `PrivateRequired` zero-disclosure wallets) and block-pinned `GetPqReceiverHistory` (`origin/pr-1`), or deprecate one? Must mid-stream reorgs standardize on `ABORTED` across both `GetPqReceiverHistory` and `GetTaddressTransactions` (vs `ztreamer`'s `UNAVAILABLE`)?
2. **32-byte vs 33-byte `lightwallet-protocol` schema alignment and `LightdInfo` version bump.** `lightwallet-protocol` (`2535f50` / `8602307`) still documents typecode `0x04` as 32 bytes in `service.proto` and `"main"` or `"test"` in `chainName`, while `ztreamer` (`61ffb35`) reports `"v0.6.0"` with `pqTransparentSupport = true` and `lightwalletd` (`989fe2c` / `42d430e`) reports `"v0.7.0-pq.0"` while parsing 33 bytes. Should `lightwallet-protocol` update `service.proto` to 33 bytes (`scheme || commitment`), add `"regtest"` to `chainName`, and bump `lightwalletProtocolVersion` (e.g., `"v0.7.0-pq.1"`)?
3. **Unknown format-0 scheme policy on `GetPqReceiverHistory` (`scheme != 1`).** Should `GetPqReceiverHistory` follow companion `address-3` / `lightwalletd` `pqaddress.go` (`UNIMPLEMENTED` from an unindexed backend while staying valid in address decoding), or follow `origin/pr-1` (`8602307`) returning `INVALID_ARGUMENT` for `scheme != 1`?
4. **Pre-range spend semantics (`c6d1f53`).** Under `c6d1f53` (`in-range created only`), `GetPqReceiverHistory` forces wallets into full `[max(birthday, nu8), tip]` scans or UTXO reconciliation to avoid missing spends of older coins and burning `budget-10` signing units. Should `GetPqReceiverHistory` remain explicitly non-incremental or move to `all spends in range`?
5. **`CompactTx.fee` `uint32` saturation vs omission.** When `-mValuePoolDeltas[5] > uint32::MAX` (or non-coinbase `delta >= 0`), should servers leave `CompactTx.fee` omitted (`0`, matching "present if server can provide") or saturate to `uint32::MAX`? (This specification requires omission/`0` and `0` on coinbase.)
6. **Header proof-of-work and inclusion proofs (`settlement-6` in [^zips-45]).** Whether NU8 light wallets must fetch block headers / inclusion proofs to verify `RawTransaction.height` against forged server heights remains open.
7. **Mempool spend visibility vs `budget-10` and `6` vs `1,000` settlement depth.** Should wallets consult `GetMempoolTx([PQ_TRANSPARENT])` before proposing spends to prevent duplicate proposals over reorg-evicted mempool spends, and should `pq-exp/*` unify explicitly on `6` confirmations for coin spendability vs `1,000` parent-linked blocks for window advancement?
8. **Privacy vs restore speed (`PrivateRequired` + $W = 10$ + PIR).** How PIR transparent recovery, $W = 10$ gap-limit expansion, and `PQ_TRANSPARENT` compact scanning compose under `PrivateRequired` without timing correlation remains open.


# Current implementation audit and drift findings

Direct read-only inspection across the audited repositories recorded the following concrete drifts and bugs as of `2026-12-07`:

| Component / Repo | Commit / Ref | Observed Drift or Bug | Affected Properties |
|---|---|---|---|
| `lightwallet-protocol` | `2535f50` (`v0.7.0-pq.0`), `8602307` (`origin/pr-1`) | Stale 32-byte `0x04` doc comment (vs 33B in `valargroup/zips#42` & `common#812`); stale `chainName` comment omitting `"regtest"`; `c6d1f53` omits pre-range spends in `GetPqReceiverHistory`; `scheme == 1` restriction vs `address-3` | `cap-1`, `cap-8`, `addr-5`, `addr-9`, `hist-3`, `hist-7` |
| `ztreamer` (working tree) | `feat/v7-compact-parser` (`05e575e`) | 13 commits behind `origin/master`; stale `V7_HEADER_COMMON_BYTES = 12` (header `nLockTime`) and lacks PRs `#402`, `#407`, `#413`, `#414`, `#418` | `parse-1`, `parse-4` |
| `ztreamer` (`origin/master`) | `61ffb35` (plus `#402` `8933e7e`, `#416` `62ad813`) | Dropped `PQ_TRANSPARENT`, `CompactPqTxOut`, `pqVin`, `pqVout`; reverted `GetPqReceiverHistory`; advertises `"v0.6.0"` with `pqTransparentSupport = true`; `GetBlock` omits all transparent/PQ pools; `GetBlockRangeNullifiers` rejects `PoolType = 5`; `v7.rs` uses `0xffff_fff7` (vs ZIP 248 `0x8787A320`), skips bundle `(0, 1)`, drops PQ-only v7 txs, hardcodes `fee = 0` | `cap-1`, `cap-3`, `cap-5`, `parse-1`, `parse-2`, `parse-8`, `compact-1`, `compact-2`, `compact-5`, `compact-7`, `parity-1` |
| `ztreamer` (addresses, UTXOs, backends, sync) | `61ffb35` | `PqLock::new` rejects `scheme != 1` before `UNIMPLEMENTED`; legacy t-addrs skip network check; `GetTaddressBalance` uncapped & `GetTaddressBalanceStream` caps only distinct `seen` keys (alias CPU DoS) without tip pinning; `RemoteBackend::address_utxos` unsorted; `RemoteBackend::connect` caches `pq_address_index` once; `FetchedTransaction::height()` maps `-1` to `NOT_FOUND`; `taddress_transactions` bypasses `ensure_ready`, swaps `start > end`, skips `tx.height` range checks, maps missing tx to `UNAVAILABLE`; `poll_canonical_head` wedges `HeadError::Window` at 1,000-block reorg extending to `T+1` | `addr-5`, `utxo-4`, `utxo-6`, `backend-1..4`, `hist-9`, `parity-2`, `parity-5`, `parity-6`, `reorg-2`, `reorg-5..8` |
| `lightwalletd` | `989fe2c` (`v0.7.0-pq.1`), `42d430e` (`main`), `e8beb6d` (reverted `06990c3`), `1c5de96` (`master`) | `upstream/master` (`1c5de96`) has no PQ/v7 commits; `main` (`42d430e`) lacks `GetPqReceiverHistory`, leaves v7 `Fee: 0`, omits `PQSupport()` checks in `GetBlockRange`/`GetMempoolTx`, returns `codes.Unknown` on `POOL_TYPE_INVALID` and ignores `PoolType(99)`, echoes raw `utxo.Address`, `blockIngestorParallel` misses same-height reorgs & `ingestorTreeCache.Reorg`, `fetchMempoolTx` uses `getrawtransaction 0` with 2s `mempoolMap` TTL, `SendTransaction` emits JSON quotes & `codes.Unknown`; `e8beb6d` trusted stale `s.cache` on empty tails, failed `A -> B -> A` >100-block double-reorgs, lacked `seenTxid` dedup, trusted unordered `getaddresstxids`, and hit 30s timeout over unbounded spans | `cap-1`, `cap-2`, `cap-4`, `cap-6`, `parse-8`, `addr-8`, `utxo-5`, `hist-1`, `hist-2`, `hist-5`, `mempool-2`, `mempool-5`, `mempool-6`, `parity-1..6`, `reorg-1`, `reorg-4` |
| `wallet-libraries` & `vizor-wallet` | `8e36827` (Vizor pin), `a7d5be0ef` / `3f574321c` | Drops UTXO cross-check; `history.rs:226` drops pre-`start` spends; hardcodes `BranchId::Nu8`; unpinned post-stream tip check; unlinked scalar settlement; `coverage.rs` keeps stale receipts while `indexed_value`, `rows_on`, and `signing_checks::inputs` bypass `complete_tip()` (and `signing_checks.rs:51` hardcodes `Regtest`, `L55` uses `.any()`); `keys/bonsai.rs:47` suppresses `Reused`; no exit reserve (`budget-9`) | `sync-1`, `sync-2`, `sync-5`, `reuse-1`, `reuse-3`, `reuse-4`, `reorg-8` |
| `pq-exp/*` | `vizor-compact` `0b2675f3e`, `vizor-history` `d220aedfd`, `zkool2-*`, `zodl-*` | `PQ_SETTLEMENT_DEPTH = 6` (`vizor-*`) or `10` (`zkool2-*`/`zodl-*`) with off-by-1 mismatch; `zodl-history:429` expands window on unsettled `highest_used`/`issued_end`; `vizor-compact`/`vizor-history`/`zodl-history` lower `highest_used` on reorg; `vizor-history`/`zkool2-history`/`zodl-history` omit `SyncRequired` on issuance; `zodl-history:801-861` single-pass intra-block loop loses out-of-order spends; `vizor-history/v7_parser.rs:322` aborts on sibling `0x7f`; `vizor-compact:939,606` skips `blocks[0]` check & hash check; `*-history` & `vizor-compact` skip `chainName`/genesis check; `zkool2-history:128` logs `txid` & raw tx hex | `sync-3`, `sync-5`, `sync-6`, `reuse-1`, `reuse-2`, `priv-1..3`, `reorg-12` |


# References

[^BCP14]: [BCP 14 — RFC 2119 and RFC 8174 Key Words](https://www.rfc-editor.org/info/bcp14)

[^draft-bonsai]: [Draft ZIP: Bonsai: A Post-Quantum Transparent Signature Scheme (`valargroup/zips#25`)](https://github.com/valargroup/zips/pull/25)

[^pq-protocol]: [Draft ZIP: Post-Quantum Transparent Protocol (`zcash/zips#1518`)](https://github.com/zcash/zips/pull/1518)

[^zips-45]: [Draft ZIP: Post-Quantum Transparent Wallets: Rules and Conformance Properties (`valargroup/zips#45`)](https://github.com/valargroup/zips/pull/45)

[^zip-0248]: [ZIP 248: Version 7 Transaction Format](zip-0248.rst)

[^zip-0316]: [ZIP 316: Unified Addresses and Unified Viewing Keys](zip-0316.rst)

[^lwp-pq]: [Lightwallet Protocol PQ Transparent (`feat/pq-transparent` `2535f50` / `v0.7.0-pq.0`, `origin/pr-1` `8602307`)](https://github.com/zcash/lightwallet-protocol)
