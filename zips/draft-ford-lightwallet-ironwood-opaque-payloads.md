    ZIP: Unassigned
    Title: Light Client Protocol Extensions for Ironwood Opaque Output Payloads and Recovery Witnesses
    Owners: Ryan Quinn Ford <ryan@zcashlabs.com>
    Status: Draft
    Category: Standards / Ecosystem
    Created: 2026-12-23
    License: MIT


# Terminology

The key words "MUST", "MUST NOT", "SHOULD", "RECOMMENDED", and "MAY" in this document are to
be interpreted as described in BCP 14 [^BCP14] when, and only when, they appear
in all capitals.

The terms "Mainnet" and "Testnet" are to be interpreted as described in § 3.12
‘Mainnet and Testnet’ of the Zcash Protocol Specification [^protocol-networks].

The term "light client" is to be interpreted as described in ZIP 307
[^zip-0307]. The terms "v7 transaction", "bundle type", and "bundle variant"
are to be interpreted as described in ZIP 248 [^zip-0248]. The term "Ironwood
pool" is to be interpreted as described in ZIP 229 [^zip-0229]. The terms
"opaque payload", "opaque payload bytes", and "Ironwood opaque-payload bundle"
are to be interpreted as described in Opaque Output Payloads for Ironwood
[^opaque-payloads] (v7 Ironwood variant 1 `(4, 1)` `IronwoodJoinSplit`, Hinoki).

This document defines the following terms:

Light wallet server
:   A proxy server (in ZIP 307 [^zip-0307] terminology) implementing the
    `CompactTxStreamer` gRPC service defined in `lightwallet-protocol`
    [^lightwallet-protocol], serving compact blocks, raw transactions, and optionally `ztreamer.recovery.Recovery`.

Opaque payload entry
:   One fixed 1,690-byte entry `vOpaquePayloads[i]` corresponding to encrypted
    output `i` (in JoinSplit order, then output order within each JoinSplit;
    unpaired spends carry no payload) of a v7 Ironwood variant 1 `(4, 1)`
    `IronwoodJoinSplit` bundle [^opaque-payloads] (`1,658`-byte compact Kemeleon
    § 5.1 ciphertext plus `32`-byte discovery tag [^hybrid-mlkem1024]).

Recovery tree
:   Rehashed Merkle tree over a shielded pool's notes `(cmx, nullifier, position)`
    in block order (including coinbase) for Ironwood JoinSplit and recovery proofs.

Recovery witness
:   Merkle path authenticating a wallet's note in its pool's recovery tree against a trusted root.


# Abstract

This ZIP specifies additive extensions to `lightwallet-protocol`
[^lightwallet-protocol] for the fixed 1,690-byte Ironwood opaque output
payloads defined in Opaque Output Payloads for Ironwood [^opaque-payloads]
(v7 Ironwood variant 1 `(4, 1)` `IronwoodJoinSplit`, Hinoki). It
builds on Light Client Protocol Extensions for Post-Quantum Transparent Outputs
[^lwp-pq-transparent], assigning field numbers relative to
`lightwallet-protocol` v0.7.0 and `zcashlabs/lightwallet-protocol` PR #4 [^lwp-pr-4].

The specification adds `CompactBlock.ironwoodOpaquePayloadsIncluded` (field
`9`), `CompactTx.ironwoodOpaquePayloads` (field `14`),
`CompactTx.ironwoodBundleVariant` (field `15`),
`PoolType.IRONWOOD_OPAQUE_PAYLOADS` (value `6`), and
`LightdInfo.ironwoodJoinSplitPayloadSupport` (field `22`). Existing clients keep
the empty-filter pool default and see no `ironwoodOpaquePayloads` in default
`GetBlockRange` or unary `GetBlock` responses, while `ironwoodBundleVariant` is
populated as an additive field when supported. Clients that scan variant 1
JoinSplit bundles verify `ironwoodJoinSplitPayloadSupport` and opt into
`PoolType.IRONWOOD_OPAQUE_PAYLOADS` on `GetBlockRange` and `GetMempoolTx`,
receiving one 1,690-byte entry per encrypted output in JoinSplit-then-output
order aligned 1:1 with `CompactTx.ironwoodActions` (unpaired spends emit no
payload), together with explicit per-block inclusion and per-transaction variant
markers.

It also specifies recovery-witness support via the separate
`ztreamer.recovery.Recovery` gRPC service (`GetRecoveryTreeState`,
`GetRecoverySectionRoots`) and `/recovery-witness/v1` HTTP PIR routes for
private, root-verified retrieval of 256-note Ironwood witness groups.


# Motivation

Opaque Output Payloads for Ironwood [^opaque-payloads] attaches a fixed
1,690-byte opaque entry to every encrypted output of a v7 Ironwood variant 1
`(4, 1)` `IronwoodJoinSplit` bundle so
wallet standards such as Hybrid ML-KEM-1024 Note Encryption for Ironwood
[^hybrid-mlkem1024] can carry post-quantum key-encapsulation data outside the
zero-knowledge circuit. A compact Ironwood output entry in `ironwoodActions`
carries only 148 bytes of raw
field contents (`nullifier`, `cmx`, `ephemeralKey`, and the first 52 bytes of
`encCiphertext`), or 159 bytes after protobuf field encoding. Because it has no
field for the output's 1,690-byte opaque payload, a light client cannot run
compact trial decryption without fetching full transactions.

Attaching 1,690 bytes to every encrypted output increases raw compact contents by
roughly 12.4×, from 148 bytes to 1,838 bytes per output (or from 159 bytes to
1,852 bytes on the protobuf wire before transaction-level metadata). Including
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

Spending or recovering Ironwood notes also requires a recovery-tree Merkle path.
Rebuilding the tree from compact blocks costs linear bandwidth for PIR wallets
[^payment-discovery], while querying a note position directly leaks ownership.
Separating canonical root distribution (`ztreamer.recovery`) from private
256-note group PIR (`/recovery-witness/v1`) avoids both.


# Privacy Implications

During the bulk compact scan, a light client requesting
`PoolType.IRONWOOD_OPAQUE_PAYLOADS` on `GetBlockRange` or `GetMempoolTx`
downloads every opaque payload across the requested height range and matches
actions locally. For that bulk scan, the server learns that the client
requested opaque payloads, which height ranges it queried, and request timing,
but not which actions matched.

Compact 52-byte trial decryption omits the 16-byte Poly1305 authentication tag
and the memo, so wallets must fetch the full transaction via `GetTransaction`
to confirm a candidate match (or privately via Enhance PIR [^payment-discovery]). Because `GetTransaction` takes an explicit
transaction identifier, ordinary follow-up lookups reveal the requested `txid`
to the responding server. Deferring or batching lookups alters timing
correlation only, and routing through an anonymizing transport hides the
wallet's network identity rather than the queried `txid`.

Private selective retrieval of opaque payloads without downloading every
payload in a scanned range, as well as authenticated inclusion proofs linking
compact payloads to block headers, are outside the scope of this ZIP.

## Recovery-witness privacy

`ztreamer.recovery` RPCs take only a block height or hash, revealing sync height
but not individual notes. Under the honest-query-server P8 PIR model, each
`/recovery-witness/v1/query` hides the requested 256-note group `g` within the
served table, and power-of-two batch padding limits batch-size leakage.

* **Metadata and retries.** Servers observe network address, query count,
  `table_id`, timing, and `410 Gone` retries (no-logging rule in [Recovery-witness HTTP routes and error behavior]).
* **Group-fill timing.** Querying on every block leaks ownership in a newly
  filled 256-note group (lazy-fetch recommendation in [Client Merkle verification procedure]).
* **Table-ID fingerprinting.** A dishonest server can serve a unique `table_id`
  per wallet (clients do not verify `data_sha256`), though Merkle verification
  still blocks forged witness paths.


# Requirements

Existing clients must continue to decode responses, keep the empty-filter pool
default, see existing fields unchanged, and see no `ironwoodOpaquePayloads` or
`ironwoodOpaquePayloadsIncluded = true` in default `GetBlockRange` or unary
`GetBlock` responses.

Servers must advertise opaque-payload support explicitly through a
default-false capability flag backed by verified complete coverage, and must
reject unsupported `IRONWOOD_OPAQUE_PAYLOADS` requests rather than silently
omitting payloads.

Every served opaque-payload entry must be exactly 1,690 bytes and align 1:1
with `CompactTx.ironwoodActions` in JoinSplit-then-output order for v7 Ironwood
variant 1 `(4, 1)` `IronwoodJoinSplit` bundles (with nullifier pairing
restarting at 0 per JoinSplit and unpaired spends emitting no outputs or
payloads). Both compact scanning
and mempool streaming must work over existing `CompactTxStreamer` RPC methods,
allowing clients to verify range completeness and confirm candidate matches
against the full v7 transaction.

Recovery-witness support must keep `ztreamer.recovery` outside
`cash.z.wallet.sdk.rpc`, serve canonical roots and finalized section snapshots
over gRPC and 256-note witness groups over `/recovery-witness/v1` (with health
probes off the public listener), and require root-verified checks on all rows.


# Non-requirements

Updating ZIP 307 [^zip-0307] to document pre-NU9 `lightwallet-protocol`
revisions (Orchard, legacy transparent compact data, Ironwood,
`GetStandardFee`, or post-quantum transparent extensions) is out of scope.
Wallet-level cryptography and policy (note encryption, key derivation,
encapsulation key validation, receiver encodings, and downgrade refusal rules
in standards such as [^hybrid-mlkem1024]), consensus validation of
opaque-payload commitments (ZIP 248 [^zip-0248] and [^opaque-payloads]),
PKI [^pki-pir] and Payment Discovery PIR [^payment-discovery], and authenticated inclusion proofs are
also outside the scope of this ZIP.


# Specification

## Scope and server coverage

This specification defines additive extensions to `compact_formats.proto` and
`service.proto` (package `cash.z.wallet.sdk.rpc`) in `lightwallet-protocol`
[^lightwallet-protocol]. Field numbers are assigned relative to
`lightwallet-protocol` v0.7.0 and Light Client Protocol Extensions for
Post-Quantum Transparent Outputs [^lwp-pq-transparent], and `zcashlabs/lightwallet-protocol` PR #4 [^lwp-pr-4] (which assigns `CompactTx.orchardSpendNullifiers = 12`, `ironwoodSpendNullifiers = 13`, and `LightdInfo.pqShieldedSupport = 21`, so this ZIP and PR #3 [^lwp-pr-3] assign `14`/`15` and `22`). Servers supporting
these extensions target ZIP 248 [^zip-0248] v7 transactions with
`nVersionGroupId = 0x8787A320` and Hinoki Ironwood variant 1 `(4, 1)`
`IronwoodJoinSplit` bundles carrying fixed `1,690`-byte opaque output payloads
(`1,658`-byte compact Kemeleon § 5.1 ciphertext plus `32`-byte discovery tag [^hybrid-mlkem1024], matching [^opaque-payloads]). Unpaired spends (such as
inputs `2..9` of a `10×2` `KeySwitch10x2` JoinSplit) emit no outputs or opaque
payloads and are carried in `CompactTx.ironwoodSpendNullifiers` per [^lwp-pr-4].
Legacy variant 0 `(4, 0)` bundles carry no opaque payloads, and the retired
pre-Hinoki variant 2 `(4, 2)` placeholder is not used.

A server MUST derive `ironwoodJoinSplitPayloadSupport = true` from verified
complete opaque-payload coverage across every served height where Ironwood
variant 1 JoinSplit bundles can occur, using either an indexed payload store (for
example, a persisted coverage watermark that advances only when blocks are
indexed with payloads and never advances for snapshot imports or embedded modes
that omit payload rows) or on-demand extraction from the full block with the
same hash. Missing cache data is never evidence that a block or transaction has
no opaque payloads. If any served height lacks payload coverage, the server MUST
keep `ironwoodJoinSplitPayloadSupport = false` and reject
`IRONWOOD_OPAQUE_PAYLOADS` requests rather than returning empty payload lists.
If payload data is unavailable or on-demand extraction fails while streaming a
served height or a Variant 1 transaction, the server MUST fail the RPC closed
instead of emitting an empty list.

On chain reorganizations, a server MUST roll back stored opaque-payload entries
atomically alongside compact block rows. If a `GetBlockRange` request asks for
a height above the server's best-chain tip or verified opaque-payload coverage,
or if a chain reorganization invalidates a block mid-stream, the server MUST
fail the stream with a non-`OK` status (even after sending blocks or on a range
with no matching transactions) and MUST NOT clamp or silently shorten the
requested range. Under Hinoki `(4, 1)` rules, coinbase transactions cannot carry
an `IronwoodJoinSplit` bundle (coinbase transactions with Ironwood outputs
remain Variant 0 with no opaque payloads).

## Capability discovery

`LightdInfo` in `service.proto` adds field `22` (following `pqShieldedSupport = 21` in [^lwp-pr-4]):

```protobuf
message LightdInfo {
    // Existing fields 1..20 unchanged; field 21 is pqShieldedSupport (PR #4).
    bool ironwoodJoinSplitPayloadSupport = 22;
}
```

A server MUST set `ironwoodJoinSplitPayloadSupport` (field `22`) to `true` if and
only if `GetBlockRange` and `GetMempoolTx` have verified complete coverage and
serve `CompactTx.ironwoodOpaquePayloads` and
`CompactBlock.ironwoodOpaquePayloadsIncluded` for all v7 Ironwood variant 1
`(4, 1)` `IronwoodJoinSplit` transactions in the served chain and mempool. The
`lightwalletProtocolVersion` field (field `18`) SHOULD report the version of
`lightwallet-protocol` served by the instance.

Before sending `PoolType.IRONWOOD_OPAQUE_PAYLOADS`, or trusting an empty
`ironwoodOpaquePayloads` list as covering a block range, a client MUST call
`GetLightdInfo`, verify that `ironwoodJoinSplitPayloadSupport` is `true`, and
confirm that `LightdInfo.chainName` matches its expected network (and when
`chainName` is `"test"`, confirm the genesis block hash via block 1's
`prevHash`, as in [^lwp-pq-transparent]). Clients tracking NU9 Orchard or Ironwood spends MUST also verify `LightdInfo.pqShieldedSupport` (field `21`) per [^lwp-pr-4].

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

`CompactTx` in `compact_formats.proto` adds fields `14` and `15` (following `orchardSpendNullifiers = 12` and `ironwoodSpendNullifiers = 13` in [^lwp-pr-4]):

```protobuf
message CompactTx {
    // Existing fields 1..11 unchanged; fields 12..13 are spend nullifiers (PR #4).
    repeated bytes ironwoodOpaquePayloads = 14;
    uint32 ironwoodBundleVariant = 15;
}
```

For a v7 transaction carrying an Ironwood variant 1 `(4, 1)` `IronwoodJoinSplit`
bundle [^opaque-payloads], `CompactTx.ironwoodActions` (field `9`) contains one
entry per encrypted output in JoinSplit order, then output order within each
JoinSplit, where `nullifier` is the input nullifier at the same index within
that JoinSplit (pairing restarts at `0` at each JoinSplit boundary; unpaired
spends such as `KeySwitch10x2` inputs `2..9` emit no `ironwoodActions` entry or
payload and appear in `CompactTx.ironwoodSpendNullifiers` per [^lwp-pr-4]).
When `PoolType.IRONWOOD_OPAQUE_PAYLOADS` is selected and
`ironwoodJoinSplitPayloadSupport` is `true`, `ironwoodOpaquePayloads` (field `14`)
MUST contain one entry per encrypted output of the bundle in `ironwoodActions`
order (even when `ironwoodActions` is filtered out). Each entry MUST be exactly
`1,690` bytes, and every variant 1 bundle MUST contain at least one JoinSplit
(and therefore at least two outputs) [^opaque-payloads]. For a transaction whose
Ironwood bundle is not variant 1 (such as Variant 0), for a transaction with no
Ironwood bundle, or when `PoolType.IRONWOOD_OPAQUE_PAYLOADS` is not requested,
`ironwoodOpaquePayloads` MUST be empty.

When `ironwoodJoinSplitPayloadSupport` is `true`, `ironwoodBundleVariant` (field
`15`) MUST report `1` for Hinoki Variant 1 `(4, 1)` `IronwoodJoinSplit` bundles
on unary `GetBlock` and on `GetBlockRange` or `GetMempoolTx` requests selecting
`IRONWOOD` (including empty-filter default shielded requests) or
`IRONWOOD_OPAQUE_PAYLOADS` or both, and `0` for Variant 0, absent Ironwood
bundles, other selections, or nullifier streams.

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
`ironwoodOpaquePayloads` by default even when `ironwoodJoinSplitPayloadSupport`
is `true`. Callers that require opaque payloads use `GetBlockRange` with
`poolTypes = [IRONWOOD, IRONWOOD_OPAQUE_PAYLOADS]`.

For `GetBlockRange` and `GetMempoolTx`, an empty `poolTypes` list MUST return
only shielded pools (`SAPLING`, `ORCHARD`, and `IRONWOOD`) and omit
`ironwoodOpaquePayloads`. When `poolTypes` includes `IRONWOOD_OPAQUE_PAYLOADS`
and `ironwoodJoinSplitPayloadSupport` is `true`, the server MUST populate
`ironwoodOpaquePayloads` and MUST retain transactions carrying Ironwood
variant 1 JoinSplit bundles even when `IRONWOOD` is omitted. When
`ironwoodJoinSplitPayloadSupport` is `false`, the server MUST reject any
`GetBlockRange` or `GetMempoolTx` request whose `poolTypes` includes
`IRONWOOD_OPAQUE_PAYLOADS` with gRPC status `UNIMPLEMENTED`, even if no
variant 1 transactions occur in the requested range, and MUST NOT succeed
with silently omitted payloads. Servers MUST reject `POOL_TYPE_INVALID` (`0`)
and any unrecognized `PoolType` integer value with gRPC status
`INVALID_ARGUMENT`. A request containing both an invalid or unknown `PoolType`
and `IRONWOOD_OPAQUE_PAYLOADS` on a server with
`ironwoodJoinSplitPayloadSupport = false` MUST be rejected with either
`INVALID_ARGUMENT` or `UNIMPLEMENTED` and MUST NOT return `OK`. On
`GetMempoolTx`, servers MUST apply `exclude_txid_suffixes` before pool
filtering and opaque-payload projection.

`GetBlockRangeNullifiers` (deprecated) returns only shielded nullifiers.
Servers MUST ignore `IRONWOOD_OPAQUE_PAYLOADS` alongside `TRANSPARENT` and
`PQ_TRANSPARENT` even when `ironwoodJoinSplitPayloadSupport` is `false`, and then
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
| `GetBlockRange` / `GetMempoolTx` | Selected | 1,690 B/output | `true` (range) | `UNIMPLEMENTED` (or `INVALID_ARGUMENT` if another pool is invalid) |
| `GetBlockRangeNullifiers` | Ignored | Omitted | `false` | Ignored, returns `OK` |
| `GetTransaction` / `SendTransaction` | n/a | Full raw v7 bytes | n/a | Standard node behavior |
| `GetMempoolStream` | n/a | Full raw v7 (`height = 0`) | n/a | Standard node behavior |

## Client synchronization

### Range scanning and validation

Discovery coverage records which height range a wallet has scanned for
variant 1 JoinSplit bundles on a particular chain. Before starting a pass, the
client MUST verify `LightdInfo.ironwoodJoinSplitPayloadSupport == true` and select
an end height $H$ and its intended block hash. Offline seed restoration of hybrid receivers follows the normative 10-address gap window (ZIP 333 $W_{\text{external}} = 10$ [^zip-0333], [^hybrid-mlkem1024], [^payment-discovery]).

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
| `1` | `ironwoodActions` and `ironwoodOpaquePayloads` MUST be non-empty, equal length, every payload `1,690` bytes | `ironwoodActions` MUST be empty, `ironwoodOpaquePayloads` MUST be non-empty, every payload `1,690` bytes |
| Any other value | Reject response | Reject response |

On any violation of these block or transaction rules, the client MUST reject
the response and MUST NOT credit notes or record coverage.

### Two-pass scanning, mempool, and coverage

A client that fetches compact actions and opaque payloads in two separate
`GetBlockRange` passes MUST verify both passes against the same height range
and identical per-block `(height, hash, prevHash)` chain view. The payload-only
pass MUST match the exact Variant 1 subset of the action pass by unique
`(height, tx.index, tx.txid)`. Clients MUST reject duplicate keys in either
pass, any missing or extra Variant 1 transaction, any Variant 0 transaction in
the payload-only pass, or any output and payload count mismatch. Variant 0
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
   `CompactTx.ironwoodBundleVariant`, that the candidate output index (in
   JoinSplit-then-output order) is in bounds, that the full output's compact
   fields and paired JoinSplit input nullifier match the compact candidate, and
   (for Variant 1) that `vOpaquePayloads[i]` equals the compact payload entry.
4. Derive coinbase status from the full transaction's ZIP 248 coinbase
   effecting bundle (never from `CompactTx.index == 0`), and verify the memo
   and full ChaCha20-Poly1305 authentication tag.

If a compact 52-byte candidate fails full ChaCha20-Poly1305 authentication, the
client MUST treat that as a terminal authentication failure and reject the
candidate, neither crediting it nor treating it as a refused ECDH-only note.

## Recovery-witness service support

### Recovery gRPC service (`ztreamer.recovery`)

Package `ztreamer.recovery` is separate from `cash.z.wallet.sdk.rpc` (servers
MAY multiplex both on one listener). All block and tree hashes use 32-byte
internal byte order.

```protobuf
syntax = "proto3";
package ztreamer.recovery;

service Recovery {
    rpc GetRecoveryTreeState(Block) returns (TreeState);
    rpc GetRecoverySectionRoots(SectionRequest) returns (stream SectionChunk);
}
message Block { oneof selector { uint32 height = 1; bytes hash = 2; } }
message TreeState {
    string network = 1; uint32 height = 2; bytes hash = 3;
    PoolState sapling = 4; PoolState orchard = 5; PoolState ironwood = 6; // absent=unavailable
}
message PoolState {
    uint64 notes = 1;
    optional bytes root = 2;  // absent when notes == 0 (empty tree)
    bytes frontier = 3;       // LE count, last leaf hash, left subtrees smallest-to-largest
}
message SectionRequest { bytes hash = 1; }
message SectionChunk { bytes data = 1; }
```

* **Semantics and status codes.** Each RPC MUST read one consistent canonical
  view; `GetRecoverySectionRoots` streams one versioned section file (bounded
  chunks, e.g., 64 KiB) for a finalized block hash. Servers MUST return
  `INVALID_ARGUMENT` (unset selector or hash != 32 B), `NOT_FOUND` (block not
  in indexed canonical chain), `FAILED_PRECONDITION` (`GetRecoverySectionRoots`
  on a volatile block within sealing depth), `ABORTED` (concurrent reorg during
  read), or `UNAVAILABLE` (index catching up or snapshot unavailable).
* **Root trust.** Neither a `GetRecoveryTreeState` root nor a scanned block
  hash alone establishes spend eligibility or authenticates a recovery tree.
  Clients MUST establish trust in `(height, hash, notes, root)` explicitly
  (e.g., via a second source or authenticated-operator policy, including
  emptiness when `notes == 0`).

### Recovery-witness PIR geometry, head, manifest, and table ID

Publishers index canonical blocks from Ironwood activation (no confirmation
delay), hashing each action's `(cmx, nullifier, global position)` (including
coinbase) into 32-byte leaves under schema `"zakura-recovery-witness-v1"`:

* **Layout (v1).** Group level `8` (`256` notes/group), section level `16`
  (`65,536` notes/section), max `MAX_ROWS = 65,536` full groups (`16,777,216`
  notes/pool). Above `16,777,216` notes, the publisher MUST reject the block,
  retain the last canonical publication, and report `capacity_exceeded` on its
  health probe; clients MUST reject heads above v1 capacity.
* **Rows (`ROW_BYTES = 10,240`, five 2,048 B P8 blocks).** Row `g` = `GroupRow`
  (`8,448` B: 256×32 B leaves + 8×32 B upper siblings to section root, all
  `0x00^32` if the enclosing section is open) + `1,792` B mandatory `0x00`
  padding. Allocated in `QUERY_BLOCK_ROWS = 2,048` quanta up to `65,536`;
  trailing unused rows are all `0x00`.
* **Head (`ZRNH`, v1, `<= 32 KiB`, LE).** `"ZRNH"(4) || ver(1)=1 ||
  net_len(1, 1..=64) || net || pool(1, 'S'|'O'|'I') || grp_lvl(1)=8 ||
  sec_lvl(1)=16 || height(4) || block_hash(32) || notes(8) || table_id(32) ||
  full_sec_roots(32*S) || open_sec_grp_roots(32*G) || trailing_leaves(32*L)`
  (counts fixed by `notes`). For `notes < 256` (`groups == 0`), head MUST set
  `table_id = NO_TABLE_ID = 0x00^32`; clients MUST reject `0x00^32` with
  `groups > 0` or non-zero `table_id` with `groups == 0`.
* **Manifest (`ZRWT`, v1, `<= 140 B`, LE), `table_id`, and session file.**
  `"ZRWT"(4) || ver(1)=1 || lp(schema) || lp(net) || pool(1) || grp_lvl(1)=8 ||
  sec_lvl(1)=16 || groups(4) || rows(4) || data_sha256(32)` (`lp` =
  length-prefixed; block-independent). Session file = `encoded_manifest ||
  public_setup` (`PUBLIC_BYTES = 56,320` B).

$$\mathsf{table\_id} = \mathsf{SHA\text{-}256}(\text{"zakura-recovery-witness-pir/v1/table\textbackslash0"} \mathbin{\|} \mathsf{encoded\_manifest} \mathbin{\|} \mathsf{SHA\text{-}256}(\mathsf{public\_setup}))$$

### Recovery-witness HTTP routes and error behavior

Replicas serve `/recovery-witness/v1`, MUST keep provider/management health
routes off the public listener, and (with edge proxies) MUST NOT log request
contents or client network addresses:

| Route | Listener | Response / Error behavior |
| --- | --- | --- |
| `GET /recovery-witness/v1/head` | Public wallet | `200 OK` (`application/octet-stream`, `Head`, `<= 32 KiB`); `503` if unavailable. |
| `GET /recovery-witness/v1/public/{table}` | Public wallet | `{table}` = 64-char hex `table_id`. `200 OK` (`SessionFile`); `410 Gone` if malformed/expired/withdrawn. |
| `POST /recovery-witness/v1/query` | Public wallet | Req: 52 B header (`"RWQ1"(4) \|\| table_id(32) \|\| nonce(16)`) + `13,824` B P8 packing key + `ceil(rows * 28 / 8)` B query (`21,044`/`42,548`/`243,252` B at 2,048/8,192/65,536 rows). `200 OK`: exact `12,852` B (52 B header echo + `12,800` B encrypted row). Errors: `400` malformed, `408` timeout, `410` expired/withdrawn `table_id`, `413` `> query_bytes(65,536)`, `429` saturated, `500` execution error. |
| `GET /recovery-witness/v1/health` | Replica mgmt only | `200 OK` JSON `{"height": u32, "notes": u64}`; `503` if unavailable. |
| `GET /provider/recovery-witness/v1/health` | Publisher origin only | `200 OK` healthy; `503` with `capacity_exceeded`, rejected height, limit `16,777,216`. MUST NOT be on public listener. |

Replicas SHOULD retain previous tables for a grace window (10 min in
`wallet-pir`) and on a reorg withdrawing full groups MUST invalidate withdrawn
tables immediately (including in-flight queries) with `410 Gone`.

### Client Merkle verification procedure

Wallets SHOULD fetch witnesses lazily (e.g., before spending or on a decoupled
schedule) and MUST run this fail-closed sequence before storing siblings:

1. **Authenticate head.** Fetch `GET /head` (`<= 32 KiB`), parse `ZRNH`, check
   network, pool `'I'`, and layout `(8, 16)`. Against a trusted `TreeState` for
   the scanned tip, verify `height`, `block_hash`, `notes`, and folded root (or
   emptiness). If `head.height` differs from the scanned tip, MUST stop before
   any PIR query; nothing MAY use an unverified head.
2. **Select missing groups.** Trailing-group notes derive paths from `Head`
   directly. Collect distinct `g = floor(position / 256)` for full-group notes
   needing siblings; skip PIR if none.
3. **Bind session file.** Fetch `GET /public/{table_id}` (lowercase hex, `<=
   SessionFile::MAX_BYTES`). Verify `ZRWT` v1, schema, network, pool, `groups ==
   floor(head.notes / 256)`, valid `rows`, `56,320` B `public_setup`, and
   `table_id == head.table_id`.
4. **Padded, shuffled batch.** Pad to
   $\max(\text{needed},\; \mathsf{min\_queries})$ rounded up to a power of two
   (default `1`; `>= 4` RECOMMENDED) with uniform random cover groups in
   `0..groups` (with replacement), shuffle, and send all `POST /query` requests
   before inspecting any response. On `410 Gone` or error, abort and store
   nothing.
5. **Verify every row (wanted and cover).** Check length `12,852` B, 52 B
   header echo, `1,792` trailing `0x00` bytes, non-zero upper siblings iff `g`
   is in a full section, and recomputed 256-leaf root (folded through 8 upper
   siblings if full section) equal to `Head`. Any wanted or cover failure MUST
   reject the entire batch atomically.
6. **Bind notes and commit.** Match each wallet note's leaf hash `(cmx,
   nullifier, position)` to `row.leaves[position mod 256]`, extract 8 (open) or
   16 (full) siblings, commit head + siblings atomically after re-checking
   chain membership and active account, and combine with `Head` upper roots for
   the 32-level path.


# Rationale

## Separate capability flag

As in [^lwp-pq-transparent], a protocol version string identifies a schema
revision, whereas a default-false capability flag identifies what a running
server actually indexes and serves. Because servers predating
[^lwp-pq-transparent] ignore unknown `PoolType` values in proto3 and return an
empty list with status `OK` (while servers conforming to [^lwp-pq-transparent]
return `INVALID_ARGUMENT`), `ironwoodJoinSplitPayloadSupport` prevents a client
from mistaking an older or incomplete server's empty response for complete
coverage. Assigning `CompactTx` `14`/`15` and `LightdInfo` `22` avoids
colliding with [^lwp-pr-4] (`12`/`13`/`21`).

## Disjoint pool selector and unary `GetBlock`

Adding `1,690` bytes per encrypted output raises raw compact Ironwood contents from 148
bytes to 1,838 bytes per output (roughly 12.4×, or from 159 bytes to 1,852
bytes on the protobuf wire before transaction-level metadata). Keeping
`IRONWOOD_OPAQUE_PAYLOADS` disjoint from `IRONWOOD` leaves classical Ironwood
compact sync bandwidth unchanged while letting opaque-payload wallets opt in
explicitly.

Unlike `pqVin` and `pqVout` in [^lwp-pq-transparent], every variant 1 JoinSplit
output carries `1,690` bytes. Existing callers of unary `GetBlock` include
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

## Separate `ztreamer.recovery` package and HTTP PIR

Keeping `ztreamer.recovery` outside `cash.z.wallet.sdk.rpc` isolates recovery
schema evolution from `CompactTxStreamer` while allowing multiplexed hosting.
Splitting root/section gRPC from `/recovery-witness/v1` HTTP PIR lets replicas
run without full-node RPC access, reuse block-independent P8 tables across ~40
blocks, and rely on client Merkle verification against trusted roots.


# Test vectors

## Fixture

In a synthetic mixed-variant projection fixture, let `T` be a non-coinbase v7
transaction mined at $H$ with `index = 1` and a single `2×2` Variant 1 `(4, 1)`
`IronwoodJoinSplit` payment bundle (2 encrypted outputs) carrying two deterministic
`1,690`-byte payloads,
`P0 = [0xaa]x1690` (1,690 bytes of `0xaa`) and `P1 = [0xbb]x1690` (1,690 bytes
of `0xbb`), and let its synthetic txid be the 32 successive bytes `00` through
`1f` in protocol order. Let `V` be a mined v7 transaction at $H + 1$ carrying a
Variant 0 Ironwood bundle with no opaque payloads. This fixture tests
projection behavior across both variants, independent of whether NU9 retires
Variant 0 under [^opaque-payloads]. Unless noted otherwise,
`ironwoodJoinSplitPayloadSupport` is enabled.

## Wire encodings

Field `9` on `CompactBlock` (`ironwoodOpaquePayloadsIncluded`, wire type `0`
varint) has tag byte `(9 << 3) | 0 = 0x48`, so `true` encodes on the wire as:

```
48 01
```

Field `14` on `CompactTx` (`ironwoodOpaquePayloads`, wire type `2`
length-delimited) has tag byte `(14 << 3) | 2 = 0x72`. Length `1,690` encodes
as varint `0x9a 0x0d` (`26 + 13 * 128 = 1690`), so each entry of
`CompactTx.ironwoodOpaquePayloads` encodes on the wire as:

```
72 9a0d <1,690 payload bytes>
```

Field `15` on `CompactTx` (`ironwoodBundleVariant`, wire type `0` varint) has
tag byte `(15 << 3) | 0 = 0x78`, so Variant `1` encodes on the wire as:

```
78 01
```

Field `22` on `LightdInfo` (`ironwoodJoinSplitPayloadSupport`, wire type `0`) has
tag varint `(22 << 3) | 0 = 0xb0 0x01`, encoding `true` as `b001 01`.

For fixture transaction `T` (`index = 1`, `txid = 00..1f`, `P0 = [0xaa]x1690`,
`P1 = [0xbb]x1690`), the `CompactTx` protobuf prefix (`index` and `txid`) and
the deterministic `BLAKE2b-256` payload commitment digests from
[^opaque-payloads] are:

```
CompactTx prefix (index = 1, txid = 00..1f):
08011220000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f

D0 = BLAKE2b-256("ZTxIdIrnPaylLeaf", P0):
69f593f12ca2eefd87596f37305e643899103eb94cdd63eba3c4042cde653e1d

D1 = BLAKE2b-256("ZTxIdIrnPaylLeaf", P1):
a49d9f2149b5c471155cf0543d0dc468fee07d3dcf3663d8bc988525a4b2596d

ZTxIdIrnPaylList = BLAKE2b-256("ZTxIdIrnPaylList", D0 || D1):
92984cf6d826df5c0be4aa7fceb2bb336329bc0ceb33003eb9c19af1ecec6678
```

## Projection and capability responses

The table below gives the expected responses over the fixture for both chain
and mempool RPCs. The same pool-selection and error-precedence rules apply to
`GetMempoolTx` when `T` is unmined.

| Request | Support flag | Expected response |
| --- | --- | --- |
| Unary `GetBlock` at $H$ | Enabled | `Included = false`, `T.ironwoodActions` (2), empty payloads, `T.variant = 1` |
| Unary `GetBlock` at $H$ | Disabled | `Included = false`, `T.ironwoodActions` (2), empty payloads, `T.variant = 0` |
| `GetBlockRange` $[H, H + 1]$, empty or `[IRONWOOD]` | Enabled | `Included = false`, actions for `T` and `V`, empty payloads for both |
| `GetBlockRange` $[H, H + 1]$, `[IRONWOOD, IRONWOOD_OPAQUE_PAYLOADS]` | Enabled | `Included = true` on both blocks; `T` has actions, `variant = 1`, `[P0, P1]`; `V` has actions, `variant = 0`, empty payloads |
| `GetBlockRange` $[H, H + 1]$, `[IRONWOOD_OPAQUE_PAYLOADS]` | Enabled | `Included = true` on both blocks; `T` retained with empty actions, `variant = 1`, `[P0, P1]`; `V` omitted |
| `GetBlockRange` or `GetMempoolTx` with `IRONWOOD_OPAQUE_PAYLOADS` | Disabled | `UNIMPLEMENTED`, both on $[H, H]$ and on an empty range |
| Any request with `POOL_TYPE_INVALID` (`0`) or `99` (unless paired with unsupported `IRONWOOD_OPAQUE_PAYLOADS`) | Disabled or Enabled | `INVALID_ARGUMENT` |
| Any request with `POOL_TYPE_INVALID` (`0`) or `99` alongside `IRONWOOD_OPAQUE_PAYLOADS` | Disabled | `INVALID_ARGUMENT` or `UNIMPLEMENTED` (never `OK`) |
| `GetBlockRangeNullifiers` with `[IRONWOOD_OPAQUE_PAYLOADS]` | Disabled or Enabled | `OK`, shielded nullifiers only, `Included = false`, `variant = 0` |

## Validation, confirmation, and reorg cases

For compact response validation, mutate one field of `T` or `V`: drop `P1` so
`ironwoodOpaquePayloads` has length 1 while `ironwoodActions` has length 2,
drop `T.ironwoodActions` in combined mode while keeping `[P0, P1]`, attach a
`1,690`-byte payload to Variant 0 transaction `V`, clear `ironwoodOpaquePayloads`
while leaving `ironwoodBundleVariant = 1` in a block with
`ironwoodOpaquePayloadsIncluded = true`, clear `ironwoodOpaquePayloadsIncluded`
on any block, or replace `P0` with `0`, `1,689`, or `1,691` bytes (including in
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

## Recovery-witness conformance cases

* `GET /head` returns `503` before initial publication; `groups == 0` uses
  `table_id = 0x00^32`, and any mismatch (`0x00^32` with `groups > 0` or
  non-zero with `groups == 0`) is rejected.
* `GET /public/{table}` and `POST /query` return `410 Gone` for malformed hex,
  expired, or withdrawn tables.
* A lagging `head.height` stops before any PIR query; a mismatched folded root
  against trusted `TreeState` is rejected.
* Flipping any byte in a wanted or cover row (or making any of the `1,792`
  padding bytes non-zero) rejects the entire batch atomically.
* `GetRecoverySectionRoots` on a volatile block returns `FAILED_PRECONDITION`;
  empty `Block` selector or non-32-byte hash returns `INVALID_ARGUMENT`.


# Open questions

## ZIP number coordination

Coordinate a 300-series ZIP number with [^lwp-pq-transparent] and the ZIP 307
cleanup pull request (`zcash/zips#1202` [^zips-pr-1202]).

## Filtered single-block lookup

Decide whether a future opt-in filtered `GetBlock` request is needed for
clients that fetch opaque payloads for a single known height.

## Recovery-witness Version 2 capacity

Define a Version 2 table layout before Ironwood approaches the v1 ceiling of
`16,777,216` notes (`65,536` groups of `256`).


# Reference implementation

These examples illustrate individual features. Inclusion here does not imply
conformance to every requirement of this ZIP.

* Protobuf schema: `lightwallet-protocol` PR #4 (<https://github.com/zcashlabs/lightwallet-protocol/pull/4>, MIT) and PR #3 (Variant 1 JoinSplit `1,690` B, fields `14`/`15`/`22`: <https://github.com/zcashlabs/lightwallet-protocol/pull/3>, `aacaa96`, MIT)
* `ztreamer` (opaque payloads & `ztreamer.recovery`): PRs #479 (<https://github.com/zcashlabs/ztreamer/pull/479>), #483 (<https://github.com/zcashlabs/ztreamer/pull/483>), and #486 (<https://github.com/zcashlabs/ztreamer/pull/486>) (MIT or Apache-2.0)
* Recovery-witness PIR & client libraries: `valargroup/wallet-pir` (`src/recovery-witness/`, `src/pir-query-server/src/recovery_witness/`) and `zakura-core/wallet-libraries` (`zakura/recovery-tree`, `zakura/pir-protocol/src/recovery_witness`, `zakura/pir-client`, PRs #661 and #673)


# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol-networks]: [Zcash Protocol Specification. Section 3.12: Mainnet and Testnet](protocol/protocol.pdf#networks)

[^zip-0229]: [ZIP 229: Version 6 Transaction Format](zip-0229.md)

[^zip-0248]: [ZIP 248: Extensible Transaction Format](zip-0248.rst)

[^zip-0307]: [ZIP 307: Light Client Protocol for Payment Detection](zip-0307.rst)

[^zip-0333]: [ZIP 333: Account-Level Receiver Discovery](zip-0333.md)

[^zips-pr-1202]: [zcash/zips PR #1202: Update out-of-date light client protocol definition (ZIP 307)](https://github.com/zcash/zips/pull/1202)

[^lightwallet-protocol]: [Zcash Light Client Protocol (lightwallet-protocol)](https://github.com/zcash/lightwallet-protocol)

[^lwp-pr-3]: [zcashlabs/lightwallet-protocol PR #3: Add opt-in Ironwood variant 1 JoinSplit opaque payload fields (1,690 B)](https://github.com/zcashlabs/lightwallet-protocol/pull/3)

[^lwp-pr-4]: [zcashlabs/lightwallet-protocol PR #4: Add unpaired Orchard/Ironwood spend nullifiers and pqShieldedSupport](https://github.com/zcashlabs/lightwallet-protocol/pull/4)

[^opaque-payloads]: [Draft ZIP: Opaque Output Payloads for Ironwood](https://github.com/zcash/zips/pull/1605)

[^lwp-pq-transparent]: [Draft ZIP: Light Client Protocol Extensions for Post-Quantum Transparent Outputs](https://github.com/zcash/zips/pull/1530)

[^hybrid-mlkem1024]: [Draft ZIP: Hybrid ML-KEM-1024 Note Encryption for Ironwood](draft-ford-ironwood-hybrid-mlkem1024.md)

[^pki-pir]: [Draft ZIP: On-Chain ML-KEM-1024 Key Registry and PIR Lookup for Ironwood](draft-ford-ironwood-mlkem-pki-pir.md)

[^payment-discovery]: [Draft ZIP: Private Payment Discovery PIR, Bucket-Row Segments, and Seed Recovery for Ironwood](draft-ford-ironwood-mlkem-payment-discovery-pir.md)
