    ZIP: Unassigned
    Title: Light Client Protocol Extensions for Ironwood Opaque Action Payloads
    Owners: Ryan Quinn Ford <ryan@zcashlabs.com>
    Status: Draft
    Category: Standards / Ecosystem
    Created: 2026-12-23
    License: MIT


# Terminology

The key words "MUST", "MUST NOT", "SHOULD", and "MAY" in this document are
to be interpreted as described in BCP 14 [^BCP14] when, and only when, they
appear in all capitals.

The terms "Mainnet" and "Testnet" are to be interpreted as described in
§ 3.12 ‘Mainnet and Testnet’ of the Zcash Protocol Specification
[^protocol-networks].

The term "light client" is to be interpreted as described in ZIP 307
[^zip-0307]. The terms "v7 transaction", "bundle type", and "bundle variant"
are to be interpreted as described in ZIP 248 [^zip-0248]. The term
"Ironwood pool" is to be interpreted as described in ZIP 229 [^zip-0229].
The terms "opaque payload", "opaque payload bytes", and "Ironwood
opaque-payload bundle" are to be interpreted as described in Opaque Action
Payloads for Ironwood [^opaque-payloads].

This document defines the following terms:

Light wallet server
:   A proxy server (in ZIP 307 [^zip-0307] terminology) implementing the
    `CompactTxStreamer` gRPC service defined in `lightwallet-protocol`
    [^lightwallet-protocol], serving compact blocks and raw transactions.

Opaque payload entry
:   One fixed 1,600-byte entry `vOpaquePayloads[i]` corresponding to action
    `i` of an Ironwood opaque-payload bundle [^opaque-payloads].


# Abstract

This ZIP specifies additive extensions to `lightwallet-protocol`
[^lightwallet-protocol] for the fixed 1,600-byte Ironwood opaque action
payloads defined in Opaque Action Payloads for Ironwood [^opaque-payloads].
It builds on Light Client Protocol Extensions for Post-Quantum Transparent
Outputs [^lwp-pq-transparent], assigning field numbers relative to
`lightwallet-protocol` v0.7.0.

This ZIP adds `CompactBlock.ironwoodOpaquePayloadsIncluded` (field `9`),
`CompactTx.ironwoodOpaquePayloads` (field `12`),
`CompactTx.ironwoodBundleVariant` (field `13`),
`PoolType.IRONWOOD_OPAQUE_PAYLOADS` (value `6`), and
`LightdInfo.ironwoodOpaquePayloadSupport` (field `21`). Existing clients keep
the empty-filter pool default and existing fields unchanged, and see no
`ironwoodOpaquePayloads` in default `GetBlockRange` or unary `GetBlock`
responses (`ironwoodBundleVariant` is an additive field populated when
supported). Clients that scan opaque-payload bundles verify
`ironwoodOpaquePayloadSupport` and opt into `PoolType.IRONWOOD_OPAQUE_PAYLOADS`
on `GetBlockRange` and `GetMempoolTx`, receiving one 1,600-byte entry per
action aligned 1:1 with `CompactTx.ironwoodActions`, together with explicit
per-block inclusion and per-transaction variant markers.


# Motivation

Opaque Action Payloads for Ironwood [^opaque-payloads] attaches a fixed
1,600-byte opaque entry to every action of an Ironwood opaque-payload
bundle so wallet standards such as Hybrid ML-KEM-1024 Note Encryption for
Ironwood [^hybrid-mlkem1024] can carry post-quantum key-encapsulation data
outside the zero-knowledge circuit. Existing `CompactTxStreamer` messages
cannot serve these payloads for three reasons:

* A compact Ironwood action contains 148 bytes of raw field contents
  (`nullifier`, `cmx`, `ephemeralKey`, and the first 52 bytes of
  `encCiphertext`), or 159 bytes after protobuf field encoding. It carries no
  field for the action's 1,600-byte opaque payload, so a light client cannot
  run compact trial decryption without fetching full transactions.
* Attaching 1,600 bytes to every action raises raw compact action contents by
  roughly 11.8× (from 148 bytes to 1,748 bytes per action, or from 159 bytes
  to 1,762 bytes on the protobuf wire before transaction-level metadata).
  Including payloads unconditionally in default `GetBlockRange` responses or in
  unary `GetBlock` responses would impose that bandwidth cost on clients that
  do not scan opaque-payload bundles.
* Deployed servers predating [^lwp-pq-transparent] ignore unknown `PoolType`
  values in proto3 and return empty fields with status `OK` (servers
  conforming to [^lwp-pq-transparent] reject unrecognized values with
  `INVALID_ARGUMENT`). Without a default-false capability flag and an
  `UNIMPLEMENTED` rejection rule, a client talking to an older server could
  mistake an empty `ironwoodOpaquePayloads` list for an absence of
  opaque-payload transactions.


# Privacy Implications

* During the bulk compact scan, when a light client requests opaque payloads
  through `GetBlockRange` or `GetMempoolTx` with
  `PoolType.IRONWOOD_OPAQUE_PAYLOADS`, it downloads every payload across the
  requested height range and matches locally. For that bulk scan, the server
  learns that the client requested opaque payloads, which height ranges it
  requested, and request timing, but not which actions matched.
* Compact 52-byte trial decryption omits the 16-byte Poly1305 authentication
  tag and the memo. Because `GetTransaction` takes an explicit transaction
  identifier, ordinary follow-up lookups reveal the requested `txid` to the
  responding server. Deferring or batching lookups only alters timing
  correlation, and an anonymizing transport hides the wallet's network
  identity rather than the queried `txid`.
* Private retrieval of opaque payloads without downloading every payload in
  a scanned range is outside the scope of this ZIP.


# Requirements

* Existing clients continue to decode responses, keep the empty-filter pool
  default, see existing fields unchanged, and see no `ironwoodOpaquePayloads`
  or `ironwoodOpaquePayloadsIncluded = true` in default `GetBlockRange` or
  unary `GetBlock` responses.
* Servers advertise opaque-payload support explicitly with a default-false
  capability flag, and reject unsupported `IRONWOOD_OPAQUE_PAYLOADS`
  requests rather than silently omitting payloads.
* Every served opaque-payload entry is exactly 1,600 bytes and aligns 1:1
  with `CompactTx.ironwoodActions` for the same transaction (provisionally,
  pending Hinoki `IronwoodJoinSplit` compact formatting).
* Both compact scanning and mempool streaming work over existing
  `CompactTxStreamer` RPC methods, and clients can verify range completeness
  and confirm candidate matches against the full v7 transaction.


# Non-requirements

* Updating ZIP 307 [^zip-0307] to document pre-NU9 `lightwallet-protocol`
  revisions (Orchard, legacy transparent compact data, Ironwood,
  `GetStandardFee`, or post-quantum transparent extensions).
* Note encryption, key derivation, encapsulation key validation, receiver
  encodings, or downgrade refusal rules (specified in wallet standards such
  as [^hybrid-mlkem1024]), and consensus validation of opaque-payload
  commitments (specified in ZIP 248 [^zip-0248] and [^opaque-payloads]).
* Private Information Retrieval (PIR) for selective payload retrieval, or
  authenticated inclusion proofs linking compact payloads to block headers.


# Specification

This specification defines additions to `compact_formats.proto` and
`service.proto` (package `cash.z.wallet.sdk.rpc`) in `lightwallet-protocol`
[^lightwallet-protocol]. Field numbers are assigned relative to
`lightwallet-protocol` v0.7.0 and Light Client Protocol Extensions for
Post-Quantum Transparent Outputs [^lwp-pq-transparent].

Servers supporting these extensions target ZIP 248 [^zip-0248] v7
transactions with `nVersionGroupId = 0x8787A320` and the fixed 1,600-byte
Ironwood opaque-payload layout of [^opaque-payloads]. The 1:1 alignment with
`CompactTx.ironwoodActions` specified here is provisional pending Hinoki
`IronwoodJoinSplit` compact formatting (see [^opaque-payloads] and
Open questions). Servers MUST enforce these coverage and ingestion rules:

* Derive `ironwoodOpaquePayloadSupport = true` from verified complete
  opaque-payload coverage across every served height where Ironwood
  opaque-payload bundles can occur (for example, using a persisted coverage
  watermark that advances only when blocks are indexed with payloads and never
  advances for snapshot imports or embedded modes that omit payload rows).
* If any served height lacks payload coverage, keep
  `ironwoodOpaquePayloadSupport = false` and reject `IRONWOOD_OPAQUE_PAYLOADS`
  requests rather than returning empty payload lists.
* If a missing payload row is encountered while streaming a Variant 2
  transaction, fail the stream closed instead of emitting an empty list.
* Roll back stored opaque-payload entries atomically alongside compact block
  rows on chain reorganizations.
* For consensus-valid ordinary Variant 2 coinbase transactions (which inherit
  Variant 0 coinbase rules in [^opaque-payloads]), index and serve their
  opaque payloads like any other Variant 2 transaction rather than failing
  block ingestion.

## Capability Discovery

`LightdInfo` in `service.proto` adds field `21`:

```protobuf
message LightdInfo {
    // Existing fields 1..20 unchanged.
    bool ironwoodOpaquePayloadSupport = 21;
}
```

* A server MUST set `ironwoodOpaquePayloadSupport` (field `21`) to `true` if
  and only if `GetBlockRange` and `GetMempoolTx` have verified complete
  coverage and serve `CompactTx.ironwoodOpaquePayloads` and
  `CompactBlock.ironwoodOpaquePayloadsIncluded` for all v7 Ironwood
  opaque-payload transactions in the served chain and mempool.
* `lightwalletProtocolVersion` (field `18`) SHOULD report the version of
  `lightwallet-protocol` served by the instance.
* Before sending `PoolType.IRONWOOD_OPAQUE_PAYLOADS`, or trusting an empty
  `ironwoodOpaquePayloads` list as covering a block range, a client MUST
  call `GetLightdInfo` and verify that `ironwoodOpaquePayloadSupport` is
  `true`.

## Compact Block and Transaction Extensions

### `CompactBlock.ironwoodOpaquePayloadsIncluded`

`CompactBlock` in `compact_formats.proto` adds field `9`:

```protobuf
message CompactBlock {
    // Existing fields 1..8 unchanged.
    bool ironwoodOpaquePayloadsIncluded = 9;
}
```

* In `GetBlockRange` responses, a server MUST set
  `ironwoodOpaquePayloadsIncluded` (field `9`) to `true` if and only if the
  request selected `PoolType.IRONWOOD_OPAQUE_PAYLOADS` and the server held
  complete opaque-payload coverage for that block's height.
* On unary `GetBlock`, `GetBlockRangeNullifiers`, default `GetBlockRange`
  requests without `IRONWOOD_OPAQUE_PAYLOADS`, and legacy replicas without
  opaque-payload coverage, `ironwoodOpaquePayloadsIncluded` MUST be `false`.

### `CompactTx` Extensions

`CompactTx` in `compact_formats.proto` adds fields `12` and `13`:

```protobuf
message CompactTx {
    // Existing fields 1..11 unchanged.
    repeated bytes ironwoodOpaquePayloads = 12;
    uint32 ironwoodBundleVariant = 13;
}
```

For a v7 transaction carrying an Ironwood opaque-payload bundle
[^opaque-payloads]:

* When `PoolType.IRONWOOD_OPAQUE_PAYLOADS` is selected and
  `ironwoodOpaquePayloadSupport` is `true`, `ironwoodOpaquePayloads` (field
  `12`) MUST contain one entry per action of the bundle, in action order,
  aligned 1:1 with `CompactTx.ironwoodActions`.
* Each entry MUST be exactly `1,600` bytes. Opaque-payload bundles MUST
  contain at least one action [^opaque-payloads].
* Consensus-valid ordinary Variant 2 coinbase transactions (which inherit
  Variant 0 coinbase rules in [^opaque-payloads]) are indexed and served like
  any other Variant 2 transaction.
* For a transaction whose Ironwood bundle is not an opaque-payload bundle
  (for example, Variant 0), for a transaction with no Ironwood bundle, or
  when `PoolType.IRONWOOD_OPAQUE_PAYLOADS` is not requested,
  `ironwoodOpaquePayloads` MUST be empty.
* When `ironwoodOpaquePayloadSupport` is `true`, `ironwoodBundleVariant`
  (field `13`) MUST report the ZIP 248 bundle variant of the transaction's
  Ironwood bundle (`2` for Variant 2 opaque-payload bundles, and `0` for
  Variant 0, absent Ironwood bundles, or nullifier streams) on unary
  `GetBlock`, `GetBlockRange` (including empty-filter shielded requests), and
  `GetMempoolTx`.

## Pool Selection and Compact Block RPCs

`PoolType` in `service.proto` adds value `6`:

```protobuf
enum PoolType {
    POOL_TYPE_INVALID = 0;
    TRANSPARENT = 1;
    SAPLING = 2;
    ORCHARD = 3;
    IRONWOOD = 4;
    PQ_TRANSPARENT = 5;
    IRONWOOD_OPAQUE_PAYLOADS = 6;
}
```

`IRONWOOD_OPAQUE_PAYLOADS` selects `CompactTx.ironwoodOpaquePayloads` only.
`IRONWOOD` MUST NOT select `ironwoodOpaquePayloads`, and
`IRONWOOD_OPAQUE_PAYLOADS` MUST NOT select `ironwoodActions`.

* Unary `GetBlock` MUST NOT include `ironwoodOpaquePayloads` by default,
  even when `ironwoodOpaquePayloadSupport` is `true`. Callers that require
  opaque payloads use `GetBlockRange` with
  `poolTypes = [IRONWOOD, IRONWOOD_OPAQUE_PAYLOADS]`.
* For `GetBlockRange` and `GetMempoolTx`:
    * When `poolTypes` is empty, the server MUST return only shielded pools
      (`SAPLING`, `ORCHARD`, and `IRONWOOD`), omitting
      `ironwoodOpaquePayloads`.
    * When `poolTypes` includes `IRONWOOD_OPAQUE_PAYLOADS` and
      `ironwoodOpaquePayloadSupport` is `true`, the server MUST populate
      `ironwoodOpaquePayloads` and MUST retain transactions carrying Ironwood
      opaque-payload bundles even when `IRONWOOD` is omitted from `poolTypes`.
    * When `ironwoodOpaquePayloadSupport` is `false`, the server MUST reject
      any `GetBlockRange` or `GetMempoolTx` request whose `poolTypes` includes
      `IRONWOOD_OPAQUE_PAYLOADS` with gRPC status `UNIMPLEMENTED`, even if no
      opaque-payload transactions occur in the requested range. It MUST NOT
      succeed with silently omitted payloads.
    * Servers MUST reject `POOL_TYPE_INVALID` (`0`) and any unrecognized
      `PoolType` integer value with gRPC status `INVALID_ARGUMENT`. Pool
      argument validation takes precedence over capability checks: a request
      containing both an invalid or unknown `PoolType` and
      `IRONWOOD_OPAQUE_PAYLOADS` on a server with
      `ironwoodOpaquePayloadSupport = false` MUST return `INVALID_ARGUMENT`
      rather than `UNIMPLEMENTED`.
    * For `GetMempoolTx`, servers MUST apply `exclude_txid_suffixes` before
      pool filtering and opaque-payload projection.
* `GetBlockRangeNullifiers` (deprecated) returns only shielded nullifiers.
  Servers MUST ignore `IRONWOOD_OPAQUE_PAYLOADS` alongside `TRANSPARENT`
  and `PQ_TRANSPARENT` (even when `ironwoodOpaquePayloadSupport` is
  `false`), and then apply the usual shielded-pool default if no pool types
  remain.

## Raw Transaction and Mempool RPCs

* `GetTransaction` MUST return the complete serialized v7 transaction bytes
  (including `vOpaquePayloads`) when queried for a transaction carrying an
  Ironwood opaque-payload bundle.
* `SendTransaction` MUST accept valid serialized v7 transactions carrying
  Ironwood opaque-payload bundles and forward them to the backing node.
* `GetMempoolStream` MUST include unmined v7 transactions carrying Ironwood
  opaque-payload bundles with `RawTransaction.height = 0`.
* Unmined entries returned by `GetMempoolTx` or `GetMempoolStream` are
  tentative and MUST NOT be counted toward settled balance or discovery
  coverage.

## Client Synchronization

Discovery coverage records which height range a wallet has scanned for
opaque-payload bundles on a particular chain. Before starting a pass, the
client MUST verify `LightdInfo.ironwoodOpaquePayloadSupport == true` and
select an end height $H$ and its intended block hash.

With `poolTypes = [IRONWOOD, IRONWOOD_OPAQUE_PAYLOADS]`, the client checks
that `GetBlockRange` returns every requested height, including blocks with
no matches, in the requested order, checks
`CompactBlock.ironwoodOpaquePayloadsIncluded == true` on every returned
block, and verifies chain continuity through the intended block (for example,
using 32-byte `hash` and `prevHash`, never skipping continuity checks on an
empty `prevHash` above height `0`). For every returned `CompactTx`:

* If `ironwoodBundleVariant` is neither `0` nor `2`, reject the response.
* If `ironwoodBundleVariant == 0`, `ironwoodOpaquePayloads` MUST be empty,
  and the transaction MUST NOT appear in a payload-only
  `[IRONWOOD_OPAQUE_PAYLOADS]` response.
* If `ironwoodBundleVariant == 2` in a block with
  `ironwoodOpaquePayloadsIncluded == true`:
    * `ironwoodOpaquePayloads` MUST be non-empty, and every entry MUST have
      length exactly `1,600` bytes.
    * In combined `[IRONWOOD, IRONWOOD_OPAQUE_PAYLOADS]` mode,
      `ironwoodActions` MUST be non-empty and
      `ironwoodOpaquePayloads.len() == ironwoodActions.len()`.
    * In payload-only `[IRONWOOD_OPAQUE_PAYLOADS]` mode, `ironwoodActions`
      MUST be empty.

If a client instead fetches compact actions and opaque payloads in two
separate `GetBlockRange` passes, both passes MUST verify the same height
range and identical per-block `(height, hash, prevHash)` chain view. The
payload-only pass MUST match the exact Variant 2 subset of the action pass by
unique `(height, tx.index, tx.txid)`. Clients MUST reject duplicate keys in
either pass, any missing or extra Variant 2 transaction, any Variant 0
transaction in the payload-only pass, or any action and payload count
mismatch. Variant 0 transactions appear only in the action pass. On any
mismatch, the client MUST reject the response and MUST NOT credit notes or
record coverage.

`GetMempoolTx` carries no per-block `ironwoodOpaquePayloadsIncluded` marker,
and servers may report `index = 0` on every mempool entry. Clients MUST NOT
trust `CompactTx.index == 0` as a coinbase indicator on mempool responses and
MUST NOT record settled discovery coverage from mempool responses.

Before recording coverage, the client MUST receive final `OK` and confirm
that the server's block at $H$ still has the intended hash (for example,
with `GetBlock` by height). A failed stream, even after rows, or a missing
or mismatched end-block identity MUST NOT establish coverage. On a later
reorganization, the client MUST rewind affected payload state and coverage.
These checks rely on the server's completeness guarantee and do not prove
that a malicious server included every opaque-payload transaction.

Compact 52-byte matches are unauthenticated candidates only. Clients MUST NOT
trust `CompactTx.index == 0` alone to grant a coinbase exemption before
fetching and inspecting the full transaction. Before displaying a
compact-detected note as final, classifying it as refused, or spending it
(including sweeping a refused note), the client MUST fetch the full
transaction via `GetTransaction` and verify:

* Complete decoding of `RawTransaction.data` and recomputation of the v7
  `txid`, confirming equality with `CompactTx.txid` (which binds the bundle's
  `ZTxIdIrnPaylList` commitment).
* `RawTransaction.height` is canonically mined (`height != 0` and
  `height != 2^64 - 1`) and equals the scanned compact block height.
* The full transaction's Ironwood bundle variant matches
  `CompactTx.ironwoodBundleVariant`, the candidate action index is in bounds,
  the full action's compact fields match the compact candidate, and (for
  Variant 2) `vOpaquePayloads[i]` equals the compact payload entry.
* Coinbase status derived from the full transaction's ZIP 248 coinbase
  effecting bundle (never from `CompactTx.index == 0`), the memo, and the
  full ChaCha20-Poly1305 authentication tag are valid.

If a compact 52-byte candidate fails full ChaCha20-Poly1305 authentication,
the client MUST treat that as a terminal authentication failure and reject
the candidate (neither crediting it nor treating it as a refused ECDH-only
note).


# Rationale

* **Separate capability flag.** As in [^lwp-pq-transparent], a protocol version
  identifies a schema, whereas a default-false capability bit identifies
  what a running server actually serves. Servers predating
  [^lwp-pq-transparent] ignore unknown `PoolType` values in proto3 and return
  an empty list with status `OK`, while servers conforming to
  [^lwp-pq-transparent] return `INVALID_ARGUMENT`.
  `ironwoodOpaquePayloadSupport` prevents a client from trusting an older
  server's empty scan as complete.
* **Disjoint pool selector.** Adding 1,600 bytes per action raises raw compact
  Ironwood contents from 148 bytes to 1,748 bytes per action (roughly 11.8×,
  or from 159 bytes to 1,762 bytes on the protobuf wire before
  transaction-level metadata). Keeping `IRONWOOD_OPAQUE_PAYLOADS` disjoint
  from `IRONWOOD` leaves classical Ironwood compact sync bandwidth unchanged
  while opaque-payload clients opt in explicitly.
* **Omitting payloads from unary** `GetBlock`. Unlike `pqVin` and `pqVout` in
  [^lwp-pq-transparent], every opaque-payload action carries 1,600 bytes.
  Existing callers of unary `GetBlock` include tip-checking and
  header-oriented clients that do not scan opaque payloads. Omitting
  `ironwoodOpaquePayloads` by default avoids inflating those responses.
* **Flat** `repeated bytes` **field on** `CompactTx`. Placing
  `ironwoodOpaquePayloads` on `CompactTx` rather than inside
  `CompactIronwoodAction` leaves the 148-byte compact action layout
  unchanged, avoids empty payload fields on non-opaque actions, and lets
  servers project compact blocks for classical clients without copying
  payload bytes.
* **Uncompressed server storage.** Cryptographic payloads such as ML-KEM-1024
  ciphertexts do not compress meaningfully. Servers SHOULD store entries
  uncompressed (for example, keyed by height and transaction index) and
  roll them back atomically on chain reorganizations alongside compact
  action rows.


# Test vectors

## Transactions and payloads

In a synthetic mixed-variant projection fixture, let `T` be a non-coinbase
v7 transaction mined at $H$ with a 2-action Ironwood opaque-payload bundle
carrying two distinct 1,600-byte payloads `P0` and `P1`. Use the 32
successive bytes `00` through `1f` in protocol order as its synthetic txid.
Let `V` be a mined v7 transaction at $H + 1$ carrying a Variant 0 Ironwood
bundle with no opaque payloads. This fixture exercises projection behavior
across both variants, independent of whether NU9 retires Variant 0 under
[^opaque-payloads]. Unless specified, `ironwoodOpaquePayloadSupport` is
enabled.

## Compact projection and capabilities

Field `9` on `CompactBlock` (`ironwoodOpaquePayloadsIncluded`, wire type `0`
varint) has tag byte `(9 << 3) | 0 = 0x48`, so `true` encodes on the wire
as:

```
48 01
```

Field `12` on `CompactTx` (`ironwoodOpaquePayloads`, wire type `2`
length-delimited) has tag byte `(12 << 3) | 2 = 0x62`. Length `1,600` encodes
as varint `0xc0 0x0c` (`64 + 12 * 128 = 1600`). Each entry of
`CompactTx.ironwoodOpaquePayloads` therefore encodes on the wire, including
field tag and length prefix, as:

```
62 c00c <1,600 payload bytes>
```

Field `13` on `CompactTx` (`ironwoodBundleVariant`, wire type `0` varint) has
tag byte `(13 << 3) | 0 = 0x68`, so Variant `2` encodes on the wire as:

```
68 02
```

* Unary `GetBlock` at $H$ returns `ironwoodOpaquePayloadsIncluded = false`,
  `T.ironwoodActions` (2 entries), empty `T.ironwoodOpaquePayloads`, and
  `T.ironwoodBundleVariant = 2` when `ironwoodOpaquePayloadSupport` is
  enabled (or `0` when disabled).
* In `GetBlockRange` over $[H, H + 1]$, an empty filter or `[IRONWOOD]`
  returns `ironwoodOpaquePayloadsIncluded = false`, `ironwoodActions` for both
  `T` and `V`, and empty `ironwoodOpaquePayloads` for both. Selecting
  `[IRONWOOD, IRONWOOD_OPAQUE_PAYLOADS]` returns
  `ironwoodOpaquePayloadsIncluded = true` on both blocks, `T.ironwoodActions`
  with `T.ironwoodBundleVariant = 2` and `T.ironwoodOpaquePayloads = [P0, P1]`,
  and `V.ironwoodActions` with `V.ironwoodBundleVariant = 0` and empty
  `V.ironwoodOpaquePayloads`. Selecting `[IRONWOOD_OPAQUE_PAYLOADS]` alone
  retains `T` with `T.ironwoodBundleVariant = 2`, `[P0, P1]`, and empty
  `T.ironwoodActions`, and omits `V`.
* The same selection rules apply to `GetMempoolTx` when `T` is unmined.
* With `ironwoodOpaquePayloadSupport` disabled, requesting
  `IRONWOOD_OPAQUE_PAYLOADS` in `GetBlockRange` or `GetMempoolTx` yields
  `UNIMPLEMENTED`, both for $[H, H]$ and for a range with no opaque-payload
  transactions. Passing `POOL_TYPE_INVALID` (`0`) or an unrecognized value
  such as `99` yields `INVALID_ARGUMENT`, even when combined with
  `IRONWOOD_OPAQUE_PAYLOADS` on a server with
  `ironwoodOpaquePayloadSupport = false`.
* `GetBlockRangeNullifiers` with `poolTypes = [IRONWOOD_OPAQUE_PAYLOADS]`
  ignores that value and returns shielded nullifiers with
  `ironwoodOpaquePayloadsIncluded = false`, `ironwoodBundleVariant = 0`, and
  status `OK` whether `ironwoodOpaquePayloadSupport` is enabled or disabled.

## Validation and discovery

* Vary one field of `T` or `V` in a compact response: drop `P1` so
  `ironwoodOpaquePayloads` has length 1 while `ironwoodActions` has length
  2, drop `T.ironwoodActions` in combined mode while keeping `[P0, P1]`,
  attach a 1,600-byte payload to Variant 0 transaction `V`, clear
  `ironwoodOpaquePayloads` while leaving `ironwoodBundleVariant = 2` in a
  block with `ironwoodOpaquePayloadsIncluded = true`, clear
  `ironwoodOpaquePayloadsIncluded` on any block, or replace `P0` with `0`,
  `1,599`, or `1,601` bytes (including in payload-only mode where
  `ironwoodActions` is empty). Each response is rejected with no credit and
  no coverage update.
* In a two-pass join over $[H, H + 1]$, an `[IRONWOOD]` pass containing `T`
  and `V` joined with an `[IRONWOOD_OPAQUE_PAYLOADS]` pass containing only
  `T` succeeds. Duplicating `(height, tx.index, tx.txid)` in either pass,
  omitting `T` from the payload-only pass, or including `V` in the
  payload-only pass is rejected with no credit and no coverage update.
* After `GetTransaction`, reject any `RawTransaction` whose `height` is `0`
  (mempool/unmined), `2^64 - 1` (non-canonical/fork), or not equal to the
  scanned height $H$, or whose recomputed v7 `txid` differs from
  `CompactTx.txid`. If a non-coinbase Variant 0 transaction is reported with
  `CompactTx.index = 0`, full-transaction verification finds no ZIP 248
  coinbase effecting bundle and MUST NOT grant a coinbase exemption.
* For a transaction whose committed `txid` already covers a flipped byte
  inside the trailing 16-byte Poly1305 tag of a compact-matched action's
  `encCiphertext`, compact scanning matches a candidate, `txid` verification
  succeeds, and full ChaCha20-Poly1305 verification rejects it as a
  terminal authentication failure. Altering the tag byte after `txid`
  computation fails earlier at `txid` verification.
* After sending `T` for $[H, H + 1]$, remove $H + 1$ (which has no
  opaque-payload match) or alter the block hash at $H + 1$ after final
  `OK`. No coverage is recorded.
* Reorganize the chain to remove `T` at $H$ while a scan is in flight or
  after coverage was recorded: the server rolls back the stored payload
  rows atomically, and the client rewinds affected payload state and
  coverage.


# Open questions

* Coordinate a 300-series ZIP number with [^lwp-pq-transparent] and the ZIP
  307 cleanup pull request (`zcash/zips#1202` [^zips-pr-1202]).
* Decide whether a future opt-in filtered `GetBlock` request is needed for
  clients that fetch opaque payloads for a single known height.
* Define how compact payload projection maps to `IronwoodJoinSplit` under
  the joint-activation plan in [^opaque-payloads], including output-indexed
  payloads, compact nullifiers and `rho` values, flattened output indices,
  and payload ordering (see `zakura-core/common` pull request #1039).


# Reference implementation

These examples illustrate individual features. Inclusion here does not imply
conformance to every requirement of this ZIP.

* Protobuf schema: `lightwallet-protocol`
  <https://github.com/zcashlabs/lightwallet-protocol/pull/3> (branch
  `feat/ironwood-opaque-payloads`, `dcbc6ea`, MIT)
* `ztreamer`: <https://github.com/zcashlabs/ztreamer/pull/479> (branch
  `feat/ironwood-opaque-payloads`, `3f51fe9`, MIT or Apache-2.0)

A public light-client reference implementation has not yet been published.
The client rules in this draft are exercised by an internal Rust prototype.


# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol-networks]: [Zcash Protocol Specification. Section 3.12: Mainnet and Testnet](protocol/protocol.pdf#networks)

[^zip-0229]: [ZIP 229: Version 6 Transaction Format](zip-0229.md)

[^zip-0248]: [ZIP 248: Extensible Transaction Format](zip-0248.rst)

[^zip-0307]: [ZIP 307: Light Client Protocol for Payment Detection](zip-0307.rst)

[^zips-pr-1202]: [zcash/zips PR #1202: Update out-of-date light client protocol definition (ZIP 307)](https://github.com/zcash/zips/pull/1202)

[^lightwallet-protocol]: [Zcash Light Client Protocol (lightwallet-protocol)](https://github.com/zcash/lightwallet-protocol)

[^opaque-payloads]: [Draft ZIP: Opaque Action Payloads for Ironwood](https://github.com/zcash/zips/pull/1605)

[^lwp-pq-transparent]: [Draft ZIP: Light Client Protocol Extensions for Post-Quantum Transparent Outputs](https://github.com/zcash/zips/pull/1530)

[^hybrid-mlkem1024]: [Draft ZIP: Hybrid ML-KEM-1024 Note Encryption for Ironwood](https://github.com/zcash/zips/pull/1627)
