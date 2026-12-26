    ZIP: Unassigned
    Title: Light Client Protocol Extensions for Ironwood Opaque Action Payloads
    Owners: Ryan Quinn Ford <ryan@zcashlabs.com>
    Status: Draft
    Category: Standards / Ecosystem
    Created: 2026-12-23
    License: MIT


# Terminology

The key words "MUST", "MUST NOT", "SHOULD", and "MAY" in this document are to
be interpreted as described in BCP 14 [^BCP14] when, and only when, they appear
in all capitals.

The terms "Mainnet" and "Testnet" are to be interpreted as described in § 3.12
‘Mainnet and Testnet’ of the Zcash Protocol Specification [^protocol-networks].

The term "light client" is to be interpreted as described in ZIP 307
[^zip-0307]. The terms "v7 transaction", "bundle type", and "bundle variant"
are to be interpreted as described in ZIP 248 [^zip-0248]. The term "Ironwood
pool" is to be interpreted as described in ZIP 229 [^zip-0229]. The terms
"opaque payload", "opaque payload bytes", and "Ironwood opaque-payload bundle"
are to be interpreted as described in Opaque Action Payloads for Ironwood
[^opaque-payloads].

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
payloads defined in Opaque Action Payloads for Ironwood [^opaque-payloads]. It
builds on Light Client Protocol Extensions for Post-Quantum Transparent Outputs
[^lwp-pq-transparent], assigning field numbers relative to
`lightwallet-protocol` v0.7.0.

The specification adds `CompactBlock.ironwoodOpaquePayloadsIncluded` (field
`9`), `CompactTx.ironwoodOpaquePayloads` (field `12`),
`CompactTx.ironwoodBundleVariant` (field `13`),
`PoolType.IRONWOOD_OPAQUE_PAYLOADS` (value `6`), and
`LightdInfo.ironwoodOpaquePayloadSupport` (field `21`). Existing clients keep
the empty-filter pool default and see no `ironwoodOpaquePayloads` in default
`GetBlockRange` or unary `GetBlock` responses, while `ironwoodBundleVariant` is
populated as an additive field when supported. Clients that scan opaque-payload
bundles verify `ironwoodOpaquePayloadSupport` and opt into
`PoolType.IRONWOOD_OPAQUE_PAYLOADS` on `GetBlockRange` and `GetMempoolTx`,
receiving one 1,600-byte entry per action aligned 1:1 with
`CompactTx.ironwoodActions`, together with explicit per-block inclusion and
per-transaction variant markers.


# Motivation

Opaque Action Payloads for Ironwood [^opaque-payloads] attaches a fixed
1,600-byte opaque entry to every action of an Ironwood opaque-payload bundle so
wallet standards such as Hybrid ML-KEM-1024 Note Encryption for Ironwood
[^hybrid-mlkem1024] can carry post-quantum key-encapsulation data outside the
zero-knowledge circuit. A compact Ironwood action carries only 148 bytes of raw
field contents (`nullifier`, `cmx`, `ephemeralKey`, and the first 52 bytes of
`encCiphertext`), or 159 bytes after protobuf field encoding. Because it has no
field for the action's 1,600-byte opaque payload, a light client cannot run
compact trial decryption without fetching full transactions.

Attaching 1,600 bytes to every action increases raw compact action contents by
roughly 11.8×, from 148 bytes to 1,748 bytes per action (or from 159 bytes to
1,762 bytes on the protobuf wire before transaction-level metadata). Including
opaque payloads unconditionally in default `GetBlockRange` responses or in unary
`GetBlock` responses would impose that bandwidth cost on clients that do not
scan opaque-payload bundles. Clients therefore need a separate opt-in pool
selector that leaves classical Ironwood sync bandwidth unchanged.

Safe deployment also requires explicit capability discovery and fail-closed
behavior. Servers predating [^lwp-pq-transparent] ignore unknown `PoolType`
values in proto3 and return empty lists with status `OK`, whereas servers
conforming to [^lwp-pq-transparent] reject unrecognized values with
`INVALID_ARGUMENT`. Without a default-false capability flag and an
`UNIMPLEMENTED` rejection rule, a client talking to an older server or an
incomplete index could mistake an empty `ironwoodOpaquePayloads` list for an
absence of opaque-payload transactions.


# Privacy Implications

During the bulk compact scan, a light client requesting
`PoolType.IRONWOOD_OPAQUE_PAYLOADS` on `GetBlockRange` or `GetMempoolTx`
downloads every opaque payload across the requested height range and matches
actions locally. For that bulk scan, the server learns that the client
requested opaque payloads, which height ranges it queried, and request timing,
but not which actions matched.

Compact 52-byte trial decryption omits the 16-byte Poly1305 authentication tag
and the memo, so wallets must fetch the full transaction via `GetTransaction`
to confirm a candidate match. Because `GetTransaction` takes an explicit
transaction identifier, ordinary follow-up lookups reveal the requested `txid`
to the responding server. Deferring or batching lookups alters timing
correlation only, and routing through an anonymizing transport hides the
wallet's network identity rather than the queried `txid`.

Private selective retrieval of opaque payloads without downloading every
payload in a scanned range, as well as authenticated inclusion proofs linking
compact payloads to block headers, are outside the scope of this ZIP.


# Requirements

Existing clients must continue to decode responses, keep the empty-filter pool
default, see existing fields unchanged, and see no `ironwoodOpaquePayloads` or
`ironwoodOpaquePayloadsIncluded = true` in default `GetBlockRange` or unary
`GetBlock` responses.

Servers must advertise opaque-payload support explicitly through a
default-false capability flag backed by verified complete coverage, and must
reject unsupported `IRONWOOD_OPAQUE_PAYLOADS` requests rather than silently
omitting payloads.

Every served opaque-payload entry must be exactly 1,600 bytes and align 1:1
with `CompactTx.ironwoodActions` for the same transaction, provisionally
pending Hinoki `IronwoodJoinSplit` compact formatting. Both compact scanning
and mempool streaming must work over existing `CompactTxStreamer` RPC methods,
allowing clients to verify range completeness and confirm candidate matches
against the full v7 transaction.


# Non-requirements

Updating ZIP 307 [^zip-0307] to document pre-NU9 `lightwallet-protocol`
revisions (Orchard, legacy transparent compact data, Ironwood,
`GetStandardFee`, or post-quantum transparent extensions) is out of scope.
Wallet-level cryptography and policy (note encryption, key derivation,
encapsulation key validation, receiver encodings, and downgrade refusal rules
in standards such as [^hybrid-mlkem1024]), consensus validation of
opaque-payload commitments (ZIP 248 [^zip-0248] and [^opaque-payloads]),
Private Information Retrieval (PIR), and authenticated inclusion proofs are
also outside the scope of this ZIP.


# Specification

## Scope and server coverage

This specification defines additive extensions to `compact_formats.proto` and
`service.proto` (package `cash.z.wallet.sdk.rpc`) in `lightwallet-protocol`
[^lightwallet-protocol]. Field numbers are assigned relative to
`lightwallet-protocol` v0.7.0 and Light Client Protocol Extensions for
Post-Quantum Transparent Outputs [^lwp-pq-transparent]. Servers supporting
these extensions target ZIP 248 [^zip-0248] v7 transactions with
`nVersionGroupId = 0x8787A320` and the fixed 1,600-byte Ironwood opaque-payload
layout of [^opaque-payloads]. The 1:1 alignment with
`CompactTx.ironwoodActions` specified below is provisional pending Hinoki
`IronwoodJoinSplit` compact formatting (see [^opaque-payloads] and
[Open questions]).

A server MUST derive `ironwoodOpaquePayloadSupport = true` from verified
complete opaque-payload coverage across every served height where Ironwood
opaque-payload bundles can occur, using either an indexed payload store (for
example, a persisted coverage watermark that advances only when blocks are
indexed with payloads and never advances for snapshot imports or embedded modes
that omit payload rows) or on-demand extraction from the full block with the
same hash. Missing cache data is never evidence that a block or transaction has
no opaque payloads. If any served height lacks payload coverage, the server MUST
keep `ironwoodOpaquePayloadSupport = false` and reject
`IRONWOOD_OPAQUE_PAYLOADS` requests rather than returning empty payload lists.
If payload data is unavailable or on-demand extraction fails while streaming a
served height or a Variant 2 transaction, the server MUST fail the RPC closed
instead of emitting an empty list.

On chain reorganizations, a server MUST roll back stored opaque-payload entries
atomically alongside compact block rows. If a `GetBlockRange` request asks for
a height above the server's best-chain tip or verified opaque-payload coverage,
or if a chain reorganization invalidates a block mid-stream, the server MUST
fail the stream with a non-`OK` status (even after sending blocks or on a range
with no matching transactions) and MUST NOT clamp or silently shorten the
requested range. For consensus-valid ordinary Variant 2 coinbase transactions
(which inherit Variant 0 coinbase rules in [^opaque-payloads]), the server MUST
index and serve their opaque payloads like any other Variant 2 transaction
rather than failing block ingestion.

## Capability discovery

`LightdInfo` in `service.proto` adds field `21`:

```protobuf
message LightdInfo {
    // Existing fields 1..20 unchanged.
    bool ironwoodOpaquePayloadSupport = 21;
}
```

A server MUST set `ironwoodOpaquePayloadSupport` (field `21`) to `true` if and
only if `GetBlockRange` and `GetMempoolTx` have verified complete coverage and
serve `CompactTx.ironwoodOpaquePayloads` and
`CompactBlock.ironwoodOpaquePayloadsIncluded` for all v7 Ironwood
opaque-payload transactions in the served chain and mempool. The
`lightwalletProtocolVersion` field (field `18`) SHOULD report the version of
`lightwallet-protocol` served by the instance.

Before sending `PoolType.IRONWOOD_OPAQUE_PAYLOADS`, or trusting an empty
`ironwoodOpaquePayloads` list as covering a block range, a client MUST call
`GetLightdInfo`, verify that `ironwoodOpaquePayloadSupport` is `true`, and
confirm that `LightdInfo.chainName` matches its expected network (and when
`chainName` is `"test"`, confirm the genesis block hash via block 1's
`prevHash`, as in [^lwp-pq-transparent]).

## Compact block and transaction fields

### `CompactBlock.ironwoodOpaquePayloadsIncluded`

`CompactBlock` in `compact_formats.proto` adds field `9`:

```protobuf
message CompactBlock {
    // Existing fields 1..8 unchanged.
    bool ironwoodOpaquePayloadsIncluded = 9;
}
```

In `GetBlockRange` responses, a server MUST set
`ironwoodOpaquePayloadsIncluded` (field `9`) to `true` if and only if the
request selected `PoolType.IRONWOOD_OPAQUE_PAYLOADS` and the server held
complete opaque-payload coverage for that block's height. On unary `GetBlock`,
`GetBlockRangeNullifiers`, default `GetBlockRange` requests without
`IRONWOOD_OPAQUE_PAYLOADS`, and legacy replicas without opaque-payload
coverage, `ironwoodOpaquePayloadsIncluded` MUST be `false`.

### `CompactTx.ironwoodOpaquePayloads` and `ironwoodBundleVariant`

`CompactTx` in `compact_formats.proto` adds fields `12` and `13`:

```protobuf
message CompactTx {
    // Existing fields 1..11 unchanged.
    repeated bytes ironwoodOpaquePayloads = 12;
    uint32 ironwoodBundleVariant = 13;
}
```

For a v7 transaction carrying an Ironwood opaque-payload bundle
[^opaque-payloads], when `PoolType.IRONWOOD_OPAQUE_PAYLOADS` is selected and
`ironwoodOpaquePayloadSupport` is `true`, `ironwoodOpaquePayloads` (field `12`)
MUST contain one entry per action of the bundle in action order, aligned 1:1
with `CompactTx.ironwoodActions`. Each entry MUST be exactly `1,600` bytes, and
opaque-payload bundles MUST contain at least one action [^opaque-payloads].
Consensus-valid ordinary Variant 2 coinbase transactions (which inherit Variant
0 coinbase rules in [^opaque-payloads]) are indexed and served like any other
Variant 2 transaction. For a transaction whose Ironwood bundle is not an
opaque-payload bundle (such as Variant 0), for a transaction with no Ironwood
bundle, or when `PoolType.IRONWOOD_OPAQUE_PAYLOADS` is not requested,
`ironwoodOpaquePayloads` MUST be empty.

When `ironwoodOpaquePayloadSupport` is `true`, `ironwoodBundleVariant` (field
`13`) MUST report the ZIP 248 bundle variant of the transaction's Ironwood
bundle (`2` for Variant 2 opaque-payload bundles, and `0` for Variant 0, absent
Ironwood bundles, or nullifier streams) on unary `GetBlock`, `GetBlockRange`
(including empty-filter shielded requests), and `GetMempoolTx`.

## Pool selection and RPC behavior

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
`IRONWOOD_OPAQUE_PAYLOADS` MUST NOT select `ironwoodActions`. Unary `GetBlock`
(both by height and, where supported, by hash) MUST NOT include
`ironwoodOpaquePayloads` by default even when `ironwoodOpaquePayloadSupport`
is `true`. Callers that require opaque payloads use `GetBlockRange` with
`poolTypes = [IRONWOOD, IRONWOOD_OPAQUE_PAYLOADS]`.

For `GetBlockRange` and `GetMempoolTx`, an empty `poolTypes` list MUST return
only shielded pools (`SAPLING`, `ORCHARD`, and `IRONWOOD`) and omit
`ironwoodOpaquePayloads`. When `poolTypes` includes `IRONWOOD_OPAQUE_PAYLOADS`
and `ironwoodOpaquePayloadSupport` is `true`, the server MUST populate
`ironwoodOpaquePayloads` and MUST retain transactions carrying Ironwood
opaque-payload bundles even when `IRONWOOD` is omitted. When
`ironwoodOpaquePayloadSupport` is `false`, the server MUST reject any
`GetBlockRange` or `GetMempoolTx` request whose `poolTypes` includes
`IRONWOOD_OPAQUE_PAYLOADS` with gRPC status `UNIMPLEMENTED`, even if no
opaque-payload transactions occur in the requested range, and MUST NOT succeed
with silently omitted payloads. Servers MUST reject `POOL_TYPE_INVALID` (`0`)
and any unrecognized `PoolType` integer value with gRPC status
`INVALID_ARGUMENT`. A request containing both an invalid or unknown `PoolType`
and `IRONWOOD_OPAQUE_PAYLOADS` on a server with
`ironwoodOpaquePayloadSupport = false` MUST be rejected with either
`INVALID_ARGUMENT` or `UNIMPLEMENTED` and MUST NOT return `OK`. On
`GetMempoolTx`, servers MUST apply `exclude_txid_suffixes` before pool
filtering and opaque-payload projection.

`GetBlockRangeNullifiers` (deprecated) returns only shielded nullifiers.
Servers MUST ignore `IRONWOOD_OPAQUE_PAYLOADS` alongside `TRANSPARENT` and
`PQ_TRANSPARENT` even when `ironwoodOpaquePayloadSupport` is `false`, and then
apply the usual shielded-pool default if no pool types remain.

For raw transaction and mempool RPCs, `GetTransaction` MUST return the complete
serialized v7 transaction bytes (including `vOpaquePayloads`) when queried for
a transaction carrying an Ironwood opaque-payload bundle. `SendTransaction`
MUST accept valid serialized v7 transactions carrying Ironwood opaque-payload
bundles and forward them to the backing node. `GetMempoolStream` MUST include
unmined v7 transactions carrying Ironwood opaque-payload bundles with
`RawTransaction.height = 0`. Unmined entries returned by `GetMempoolTx` or
`GetMempoolStream` are tentative and MUST NOT be counted toward settled balance
or discovery coverage.

| RPC | `IRONWOOD_OPAQUE_PAYLOADS` | Payloads served | `Included` flag | Unsupported flag behavior |
| --- | --- | --- | --- | --- |
| Unary `GetBlock` | n/a | Omitted | `false` | Serves block (`variant = 0`) |
| `GetBlockRange` (empty filter) | Not selected | Omitted | `false` | Serves shielded pools |
| `GetBlockRange` / `GetMempoolTx` | Selected | 1,600 B/action | `true` (range) | `UNIMPLEMENTED` (or `INVALID_ARGUMENT` if another pool is invalid) |
| `GetBlockRangeNullifiers` | Ignored | Omitted | `false` | Ignored, returns `OK` |
| `GetTransaction` / `SendTransaction` | n/a | Full raw v7 bytes | n/a | Standard node behavior |
| `GetMempoolStream` | n/a | Full raw v7 (`height = 0`) | n/a | Standard node behavior |

## Client synchronization

### Range scanning and validation

Discovery coverage records which height range a wallet has scanned for
opaque-payload bundles on a particular chain. Before starting a pass, the
client MUST verify `LightdInfo.ironwoodOpaquePayloadSupport == true` and select
an end height $H$ and its intended block hash.

When fetching with `poolTypes = [IRONWOOD, IRONWOOD_OPAQUE_PAYLOADS]` (combined
mode) or `poolTypes = [IRONWOOD_OPAQUE_PAYLOADS]` (payload-only mode), the
client MUST check that `GetBlockRange` returns every requested height in order,
including blocks with no matches, that
`CompactBlock.ironwoodOpaquePayloadsIncluded == true` on every returned block,
and that the blocks form a continuous chain through the intended end block (for
example, verifying 32-byte `hash` and `prevHash` and never skipping continuity
checks on an empty `prevHash` above height `0`). Every returned `CompactTx`
MUST satisfy the mode-specific rules in the table below.

| `ironwoodBundleVariant` | Combined `[IRONWOOD, IRONWOOD_OPAQUE_PAYLOADS]` | Payload-only `[IRONWOOD_OPAQUE_PAYLOADS]` |
| --- | --- | --- |
| `0` | `ironwoodOpaquePayloads` MUST be empty | Transaction MUST NOT appear |
| `2` | `ironwoodActions` and `ironwoodOpaquePayloads` MUST be non-empty, equal length, every payload `1,600` bytes | `ironwoodActions` MUST be empty, `ironwoodOpaquePayloads` MUST be non-empty, every payload `1,600` bytes |
| Any other value | Reject response | Reject response |

On any violation of these block or transaction rules, the client MUST reject
the response and MUST NOT credit notes or record coverage.

### Two-pass scanning, mempool, and coverage

A client that fetches compact actions and opaque payloads in two separate
`GetBlockRange` passes MUST verify both passes against the same height range
and identical per-block `(height, hash, prevHash)` chain view. The payload-only
pass MUST match the exact Variant 2 subset of the action pass by unique
`(height, tx.index, tx.txid)`. Clients MUST reject duplicate keys in either
pass, any missing or extra Variant 2 transaction, any Variant 0 transaction in
the payload-only pass, or any action and payload count mismatch. Variant 0
transactions appear only in the action pass. On any mismatch, the client MUST
reject the response and MUST NOT credit notes or record coverage.

`GetMempoolTx` carries no per-block `ironwoodOpaquePayloadsIncluded` marker,
and servers may emit `index = 0` on every mempool entry. Clients MUST NOT trust
`CompactTx.index == 0` as a coinbase indicator on mempool responses and MUST
NOT record settled discovery coverage from mempool responses.

Before recording coverage, the client MUST receive final `OK` on the stream and
confirm that the server's block at $H$ still has the intended hash (for
example, via `GetBlock` by height). A failed stream, even after delivering
blocks, or a missing or mismatched end-block identity MUST NOT establish
coverage. On a later reorganization, the client MUST rewind affected payload
state and coverage. These checks rely on the server's completeness guarantee and
do not prove that a malicious server included every opaque-payload transaction.

### Full-transaction confirmation

Compact 52-byte matches are unauthenticated candidates only, and clients MUST
NOT trust `CompactTx.index == 0` alone to grant a coinbase exemption. Before
displaying a compact-detected note as final, classifying it as refused, or
spending it (including sweeping a refused note), the client MUST fetch the full
transaction via `GetTransaction` and verify all of the following:

1. Decode `RawTransaction.data` completely and recompute the v7 `txid`,
   confirming equality with `CompactTx.txid` (which binds the bundle's
   `ZTxIdIrnPaylList` commitment).
2. Confirm that `RawTransaction.height` is canonically mined (`height != 0` and
   `height != 2^64 - 1`) and equals the scanned compact block height.
3. Confirm that the full transaction's Ironwood bundle variant matches
   `CompactTx.ironwoodBundleVariant`, that the candidate action index is in
   bounds, that the full action's compact fields match the compact candidate,
   and (for Variant 2) that `vOpaquePayloads[i]` equals the compact payload
   entry.
4. Derive coinbase status from the full transaction's ZIP 248 coinbase
   effecting bundle (never from `CompactTx.index == 0`), and verify the memo
   and full ChaCha20-Poly1305 authentication tag.

If a compact 52-byte candidate fails full ChaCha20-Poly1305 authentication, the
client MUST treat that as a terminal authentication failure and reject the
candidate, neither crediting it nor treating it as a refused ECDH-only note.


# Rationale

## Separate capability flag

As in [^lwp-pq-transparent], a protocol version string identifies a schema
revision, whereas a default-false capability flag identifies what a running
server actually indexes and serves. Because servers predating
[^lwp-pq-transparent] ignore unknown `PoolType` values in proto3 and return an
empty list with status `OK` (while servers conforming to [^lwp-pq-transparent]
return `INVALID_ARGUMENT`), `ironwoodOpaquePayloadSupport` prevents a client
from mistaking an older or incomplete server's empty response for complete
coverage.

## Disjoint pool selector and unary `GetBlock`

Adding 1,600 bytes per action raises raw compact Ironwood contents from 148
bytes to 1,748 bytes per action (roughly 11.8×, or from 159 bytes to 1,762
bytes on the protobuf wire before transaction-level metadata). Keeping
`IRONWOOD_OPAQUE_PAYLOADS` disjoint from `IRONWOOD` leaves classical Ironwood
compact sync bandwidth unchanged while letting opaque-payload wallets opt in
explicitly.

Unlike `pqVin` and `pqVout` in [^lwp-pq-transparent], every opaque-payload
action carries 1,600 bytes. Existing callers of unary `GetBlock` include
tip-checking and header-oriented clients that do not scan opaque payloads, so
omitting `ironwoodOpaquePayloads` from unary `GetBlock` by default avoids
inflating those responses while still exposing the 2-byte
`ironwoodBundleVariant` marker when supported.

## Flat payload field and uncompressed storage

Placing `ironwoodOpaquePayloads` directly on `CompactTx` rather than inside
`CompactOrchardAction` leaves the 148-byte compact action layout unchanged,
avoids empty payload fields on non-opaque actions, and lets servers project
compact blocks for classical clients without copying payload bytes. Because
cryptographic payloads such as ML-KEM-1024 ciphertexts do not compress
meaningfully, servers SHOULD store entries uncompressed (for example, keyed by
height and transaction index) beside compact block rows so reorgs unwind both
atomically.


# Test vectors

## Fixture

In a synthetic mixed-variant projection fixture, let `T` be a non-coinbase v7
transaction mined at $H$ with `index = 1` and a 2-action Ironwood
opaque-payload bundle carrying two deterministic 1,600-byte payloads,
`P0 = [0xaa]x1600` (1,600 bytes of `0xaa`) and `P1 = [0xbb]x1600` (1,600 bytes
of `0xbb`), and let its synthetic txid be the 32 successive bytes `00` through
`1f` in protocol order. Let `V` be a mined v7 transaction at $H + 1$ carrying a
Variant 0 Ironwood bundle with no opaque payloads. This fixture tests
projection behavior across both variants, independent of whether NU9 retires
Variant 0 under [^opaque-payloads]. Unless noted otherwise,
`ironwoodOpaquePayloadSupport` is enabled.

## Wire encodings

Field `9` on `CompactBlock` (`ironwoodOpaquePayloadsIncluded`, wire type `0`
varint) has tag byte `(9 << 3) | 0 = 0x48`, so `true` encodes on the wire as:

```
48 01
```

Field `12` on `CompactTx` (`ironwoodOpaquePayloads`, wire type `2`
length-delimited) has tag byte `(12 << 3) | 2 = 0x62`. Length `1,600` encodes
as varint `0xc0 0x0c` (`64 + 12 * 128 = 1600`), so each entry of
`CompactTx.ironwoodOpaquePayloads` encodes on the wire as:

```
62 c00c <1,600 payload bytes>
```

Field `13` on `CompactTx` (`ironwoodBundleVariant`, wire type `0` varint) has
tag byte `(13 << 3) | 0 = 0x68`, so Variant `2` encodes on the wire as:

```
68 02
```

For fixture transaction `T` (`index = 1`, `txid = 00..1f`, `P0 = [0xaa]x1600`,
`P1 = [0xbb]x1600`), the `CompactTx` protobuf prefix (`index` and `txid`) and
the deterministic `BLAKE2b-256` payload commitment digests from
[^opaque-payloads] are:

```
CompactTx prefix (index = 1, txid = 00..1f):
08011220000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f

D0 = BLAKE2b-256("ZTxIdIrnPaylLeaf", P0):
1a38c8cc518ef596349027b9c17f9cb3d6da0cdf240f73f9d5000d9c4e5eab74

D1 = BLAKE2b-256("ZTxIdIrnPaylLeaf", P1):
5856d1bf47cd3281e741691e275f857f0dc8e2cb5e4e7076a5d51dd11cd6e67c

ZTxIdIrnPaylList = BLAKE2b-256("ZTxIdIrnPaylList", D0 || D1):
cea8616b07728cd46f0cee5bc85c89b19d618530c3ae3fc10c609e0dbfe6692b
```

## Projection and capability responses

The table below gives the expected responses over the fixture for both chain
and mempool RPCs. The same pool-selection and error-precedence rules apply to
`GetMempoolTx` when `T` is unmined.

| Request | Support flag | Expected response |
| --- | --- | --- |
| Unary `GetBlock` at $H$ | Enabled | `Included = false`, `T.ironwoodActions` (2), empty payloads, `T.variant = 2` |
| Unary `GetBlock` at $H$ | Disabled | `Included = false`, `T.ironwoodActions` (2), empty payloads, `T.variant = 0` |
| `GetBlockRange` $[H, H + 1]$, empty or `[IRONWOOD]` | Enabled | `Included = false`, actions for `T` and `V`, empty payloads for both |
| `GetBlockRange` $[H, H + 1]$, `[IRONWOOD, IRONWOOD_OPAQUE_PAYLOADS]` | Enabled | `Included = true` on both blocks; `T` has actions, `variant = 2`, `[P0, P1]`; `V` has actions, `variant = 0`, empty payloads |
| `GetBlockRange` $[H, H + 1]$, `[IRONWOOD_OPAQUE_PAYLOADS]` | Enabled | `Included = true` on both blocks; `T` retained with empty actions, `variant = 2`, `[P0, P1]`; `V` omitted |
| `GetBlockRange` or `GetMempoolTx` with `IRONWOOD_OPAQUE_PAYLOADS` | Disabled | `UNIMPLEMENTED`, both on $[H, H]$ and on an empty range |
| Any request with `POOL_TYPE_INVALID` (`0`) or `99` (unless paired with unsupported `IRONWOOD_OPAQUE_PAYLOADS`) | Disabled or Enabled | `INVALID_ARGUMENT` |
| Any request with `POOL_TYPE_INVALID` (`0`) or `99` alongside `IRONWOOD_OPAQUE_PAYLOADS` | Disabled | `INVALID_ARGUMENT` or `UNIMPLEMENTED` (never `OK`) |
| `GetBlockRangeNullifiers` with `[IRONWOOD_OPAQUE_PAYLOADS]` | Disabled or Enabled | `OK`, shielded nullifiers only, `Included = false`, `variant = 0` |

## Validation, confirmation, and reorg cases

For compact response validation, mutate one field of `T` or `V`: drop `P1` so
`ironwoodOpaquePayloads` has length 1 while `ironwoodActions` has length 2,
drop `T.ironwoodActions` in combined mode while keeping `[P0, P1]`, attach a
1,600-byte payload to Variant 0 transaction `V`, clear `ironwoodOpaquePayloads`
while leaving `ironwoodBundleVariant = 2` in a block with
`ironwoodOpaquePayloadsIncluded = true`, clear `ironwoodOpaquePayloadsIncluded`
on any block, or replace `P0` with `0`, `1,599`, or `1,601` bytes (including in
payload-only mode where `ironwoodActions` is empty). Each mutated response MUST
be rejected with no credit and no coverage update.

For two-pass scanning over $[H, H + 1]$, joining an `[IRONWOOD]` pass
containing `T` and `V` with an `[IRONWOOD_OPAQUE_PAYLOADS]` pass containing
only `T` succeeds. Duplicating `(height, tx.index, tx.txid)` in either pass,
omitting `T` from the payload-only pass, or including `V` in the payload-only
pass MUST be rejected with no credit and no coverage update.

For full-transaction confirmation via `GetTransaction`, reject any
`RawTransaction` whose `height` is `0` (mempool/unmined), `2^64 - 1`
(non-canonical/fork), or not equal to the scanned height $H$, or whose
recomputed v7 `txid` differs from `CompactTx.txid`. If a non-coinbase Variant 0
transaction is reported with `CompactTx.index = 0`, full-transaction
verification finds no ZIP 248 coinbase effecting bundle and MUST NOT grant a
coinbase exemption. For a transaction whose committed `txid` already covers a
flipped byte inside the trailing 16-byte Poly1305 tag of a compact-matched
action's `encCiphertext`, compact scanning matches a candidate, `txid`
verification succeeds, and full ChaCha20-Poly1305 verification rejects it as a
terminal authentication failure (altering the tag byte after `txid` computation
fails earlier at `txid` verification).

For end-block confirmation and reorganizations, removing block $H + 1$ (which
has no opaque-payload match) after sending `T`, or altering the block hash at
$H + 1$ after final `OK`, MUST leave coverage unrecorded. On the server side, a
`GetBlockRange` request extending past the best-chain tip or verified
opaque-payload coverage, or encountering a chain reorganization mid-stream,
MUST fail with a non-`OK` status rather than clamping the range. Reorganizing
the chain to remove `T` at $H$ while a scan is in flight or after coverage was
recorded causes the server to roll back stored payload rows atomically and the
client to rewind affected payload state and coverage.


# Open questions

## ZIP number coordination

Coordinate a 300-series ZIP number with [^lwp-pq-transparent] and the ZIP 307
cleanup pull request (`zcash/zips#1202` [^zips-pr-1202]).

## Filtered single-block lookup

Decide whether a future opt-in filtered `GetBlock` request is needed for
clients that fetch opaque payloads for a single known height.

## Hinoki `IronwoodJoinSplit` projection

Define how compact payload projection maps to `IronwoodJoinSplit` under the
joint-activation plan in [^opaque-payloads], including output-indexed
payloads, compact nullifiers and `rho` values, flattened output indices, and
payload ordering (see `zakura-core/common` pull request #1039).


# Reference implementation

These examples illustrate individual features. Inclusion here does not imply
conformance to every requirement of this ZIP.

* Protobuf schema: `lightwallet-protocol`
  <https://github.com/zcashlabs/lightwallet-protocol/pull/3> (branch
  `feat/ironwood-opaque-payloads`, `408d9da`, MIT)
* `ztreamer`: <https://github.com/zcashlabs/ztreamer/pull/479> (branch
  `feat/ironwood-opaque-payloads`, `ab31a18`, MIT or Apache-2.0)

A public light-client reference implementation has not yet been published. The
client rules in this draft are exercised by an internal Rust prototype.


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
