    ZIP: Unassigned
    Title: On-Chain ML-KEM-1024 Key Registry and PIR Lookup for Ironwood
    Owners: Ryan Quinn Ford <ryan@zcashlabs.com>
    Status: Draft
    Category: Standards / Wallet / Ecosystem
    Created: 2026-12-21
    License: MIT


# Terminology

The key words "MUST", "MUST NOT", "SHOULD", and "MAY" in this document are to
be interpreted as described in BCP 14 [^BCP14] when, and only when, they appear
in all capitals.

The terms "Mainnet" and "Testnet" are to be interpreted as described in
§ 3.12 ‘Mainnet and Testnet’ of the Zcash Protocol Specification
[^protocol-networks]. The term "network upgrade" is to be interpreted as
described in ZIP 200 [^zip-0200]. The terms "v7 transaction", "bundle type",
and "bundle variant" are to be interpreted as described in ZIP 248 [^zip-0248].
The term "*Ironwood pool*" is to be interpreted as described in ZIP 229
[^zip-0229]. The terms "opaque payload", "opaque payload bytes", and
"discovery metadata" are to be interpreted as described in the draft Opaque
Output Payloads for Ironwood ZIP [^opaque-payloads] (Hinoki Ironwood variant 1
`(4, 1)` `IronwoodJoinSplit`).

The notation `||` denotes byte concatenation. For non-negative integers $a$
and $b > 0$, $\lfloor a / b \rfloor$ denotes integer floor division and
$a \bmod b$ denotes the remainder. Fixed-width integer encodings are
little-endian unless stated otherwise. `SHA-256(x)` denotes the 32-byte
SHA-256 digest of byte sequence $x$. `BLAKE2b-256(p, x)` and `BLAKE2b-512(p, x)`
denote unkeyed 32- and 64-byte BLAKE2b digests with 16-byte personalization $p$.

This document defines the following terms:

Ironwood receiver

: The 43-byte canonical Ironwood shielded receiver
  $\underline{\mathsf{d}} \mathbin{\|} \underline{\mathsf{pk_d}}$, consisting
  of an 11-byte diversifier and a 32-byte diversified transmission key as
  defined for the Orchard protocol in § 5.6.4.2 of the Zcash Protocol
  Specification [^protocol-orchard-addr].

Encapsulation key

: A 1,568-byte ML-KEM-1024 public encapsulation key $\underline{\mathsf{ek}}$
  conforming to FIPS 203 [^fips-203], including the § 7.2 input validation
  check that every 12-bit coefficient of $\hat{t}$ (all 1,024 coefficients) is
  strictly less than $q = 3329$.

Key digest

: The 32-byte network-separated commitment
  $\underline{\mathsf{D}} = \mathsf{BLAKE2b\text{-}256}(\text{"ZakuraIwDiscTag1"},\; \text{"zcash/ironwood/registry/v1/ek\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}} \mathbin{\|} \underline{\mathsf{ek}})$.

Canonical rank

: The zero-based 32-bit unsigned integer $\mathsf{rank\_index}$ assigned to
  each distinct valid encapsulation key in earliest canonical blockchain
  appearance order $(\mathsf{height}, \mathsf{tx\_index}, \mathsf{action\_index})$,
  where $\mathsf{action\_index}$ is the zero-based JoinSplit output position in
  JoinSplit-then-output order (unpaired spends emit no outputs or payloads).

Short PQ receiver

: A 79-byte receiver payload
  $\underline{\mathsf{d}} \mathbin{\|} \underline{\mathsf{pk_d}} \mathbin{\|} \underline{\mathsf{D}} \mathbin{\|} \mathsf{rank\_index}$,
  carrying the classical Ironwood receiver off-chain together with the key
  digest and canonical rank needed for private retrieval of
  $\underline{\mathsf{ek}}$.

Registry publisher

: Any party that derives deterministic PIR tables and map documents from
  canonical Zcash blocks without coordinating with other publishers.

Query host

: An HTTP server serving prepared PIR tables, public setup parameters, and
  map documents under `/registry/v1` (and optionally `/discovery/v1`).

Companion onboarding specification

: The companion draft ZIP specifying zero-balance payment requests
  (`req-pqek`), sweepable payment links, and self-funded `ZKR1` key
  registration [^pq-onboarding].

Companion payment discovery specification

: The companion draft ZIP specifying Payment Discovery PIR
  (`ironwood-discovery-pir/v1`, `/discovery/v1`, fixed `1,690`-byte payloads
  with `encoded_ct(1,658) || tag(32)` using Kemeleon § 5.1 rejection sampling
  [^kemeleon-02] and opt-in discovery tags for PIR-enabled receivers), `4k8`
  bucket-row segment tables, Enhance PIR handoff,
  post-key-switch payment-FVK-rooted per-diversifier ML-KEM-1024 derivation,
  and offline seed
  restoration with the normative 10-address gap window [^payment-discovery].


# Abstract

Adding post-quantum note confidentiality to the *Ironwood pool* with
ML-KEM-1024 requires senders to obtain a 1,568-byte encapsulation key
$\underline{\mathsf{ek}}$ for each recipient. Base ML-KEM-1024 wallets can
ship immediately with zero registry infrastructure by publishing
$\underline{\mathsf{ek}}$ directly inside the recipient's address or payment
request [^pq-onboarding]. However, embedding $\underline{\mathsf{ek}}$
directly in every static QR code expands a 43-byte Ironwood receiver by roughly
37 times (`1,612`-byte raw hybrid receiver, `~2,620`-character ZIP 316 Unified
Address). Storing keys in an off-chain directory solves address size only by
introducing a trusted singleton writer or an external consensus protocol, and
plain key lookups reveal whom a sender intends to pay.

This ZIP specifies an optional Phase-2 wallet extension: a deterministic,
chain-derived public key registry and single-server Private Information
Retrieval (PIR) lookup protocol (`/registry/v1`) riding on the fixed
`1,690`-byte Opaque Output Payloads for Ironwood [^opaque-payloads] (Hinoki
Ironwood variant 1 `(4, 1)` `IronwoodJoinSplit`, carrying a `1,658`-byte
compact Kemeleon § 5.1 ciphertext plus a `32`-byte tag slot for payments
[^hybrid-mlkem1024]):

* **Chain-derived ek-only publication (ZKR1).** Registration outputs carry
  `"ZKR1"(4) || ek(1,568) || 0x00^118` (`1,690` bytes) inside
  `vOpaquePayloads`. Ironwood receivers
  $(\underline{\mathsf{d}}, \underline{\mathsf{pk_d}})$ are never published
  on-chain. Assuming Hinoki (PQ Ironwood), per-diversifier ML-KEM-1024 keys
  are derived from the account's post-key-switch payment full viewing key
  (`raw_fvk`, committing to the account's Bonsai key [^zip-0274]) rather than
  the pre-switch viewing key or a separate spending-key tree; a legacy
  pre-switch UFVK alone does not supply `raw_fvk`, so watch-only wallets,
  auditors, and hardware-wallet companion apps require the post-key-switch
  payment FVK (or an explicitly exported hybrid UIVK for incoming-only viewing)
  [^hybrid-mlkem1024]. Every
  independent publisher deterministically maps canonical blocks to
  byte-identical PIR tables.
* **Direct-addressed $O(1)$ PIR retrieval.** A 79-byte short PQ receiver
  carries a 4-byte $\mathsf{rank\_index}$ alongside the 32-byte key digest
  $\underline{\mathsf{D}}$. Senders compute the exact `(table, row, slot)`
  coordinates locally, execute a single native P8 PIR query (`38,504` bytes on
  the wire), and authenticate the returned key against $\underline{\mathsf{D}}$.
  There is no sorted directory, boundary index, or multi-level lookup cliff.
  Direct full-key addresses and `req-pqek` URIs remain supported alongside
  short receivers for wallets that do not implement PKI PIR.
* **Finality-aligned sealing.** Tables become immutable once their closing
  block is at least 1,000 blocks below the publication anchor, matching the
  finality depth of current Zcash full nodes and permitting permanent client
  caching of public setup material for finalized tables.
* **Companion Payment Discovery PIR (/discovery/v1).** Optional
  recipient-side ciphertext discovery over fixed `1,690`-byte payloads
  (`encoded_ct(1,658) || tag(32)`), `4k8` bucket-row segment tables, Enhance
  PIR handoff, post-key-switch payment-FVK-rooted per-diversifier ML-KEM-1024
  derivation, and offline
  seed recovery (`10`-address gap window) are specified in the companion
  Payment Discovery PIR ZIP [^payment-discovery].

This ZIP does not change Zcash consensus rules, the Ironwood circuit, or note
commitments. Receiving post-quantum private payments directly with full public
keys (prior to or without on-chain key registration) is specified in the
companion onboarding ZIP [^pq-onboarding].


# Motivation

An adversary capable of computing discrete logarithms on the Pallas curve
(such as a future quantum computer) who learns one of a recipient's Ironwood
addresses can recover the incoming viewing key behind it and retroactively
decrypt every ECDH-only note sent to any diversified address under that key.
ZIP 2005 [^zip-2005] provides quantum recoverability of funds, but does not
protect note confidentiality against such an adversary.

Deriving note encryption keys from a hybrid of ECDH and ML-KEM-1024 [^fips-203]
addresses harvest-now-decrypt-later confidentiality, and Opaque Output Payloads
for Ironwood [^opaque-payloads] provides a fixed `1,690`-byte per-output opaque
payload (`vOpaquePayloads` in Hinoki Variant 1 `(4, 1)` `IronwoodJoinSplit`
bundles, with no per-bundle length prefix) for carrying
Kemeleon § 5.1 obfuscated KEM ciphertexts (`1,658` bytes) plus mandatory
`32`-byte discovery tags without fixing a scheme in consensus. Base ML-KEM-1024
works with zero extra infrastructure by embedding $\underline{\mathsf{ek}}$
directly in full-key addresses and running direct trial decapsulation. As
wallets scale to static printed QR codes and mobile light clients, however,
standard (non-diversified) ML-KEM-1024 introduces three optional UX and
performance challenges:

1. **Key distribution without inflating static addresses or introducing a
   trusted directory.** A static QR code carrying a 1,568-byte ML-KEM-1024
   encapsulation key exceeds practical scan density for printed signage and
   constrained mobile cameras. An off-chain key-value directory forces either
   a single authoritative operator (which creates censorship and availability
   single points of failure) or an external consensus layer to agree on key
   ordering. Using canonical Zcash blocks as the sole write log lets any number
   of independent publishers derive identical PIR databases.
2. **Private lookup without linear downloads or directory complexity.**
   Fetching keys in plaintext (`GET /key/{digest}`) reveals payment recipients
   to the directory host. Downloading the full registry (`~1.57 GB` per million
   keys) is prohibitive for mobile wallets. Placing a 4-byte canonical rank in
   the short receiver eliminates sorted PIR directories altogether: every
   lookup takes exactly one `32 MiB` table query regardless of total registry
   size, up to $2^{32}$ registered keys.
3. **Private payment discovery under independent keys.** Standard ML-KEM does
   not support key diversification; a wallet with hundreds of unlinkable
   addresses would otherwise run hundreds of decapsulations per on-chain
   action. Indexing delivery entries by discovery tag in adaptive count-or-day
   PIR spans lets recipients discover first-contact and follow-up ciphertexts
   privately without scanning every output with every secret key.


# Threat Model

## Adversaries

* A *future discrete-logarithm adversary* archives the blockchain today, learns
  one or more recipient addresses, and later computes discrete logarithms on
  Pallas.
* A *passive chain observer* sees every on-chain transaction, including all
  `ZKR1` registration payloads and payment opaque payloads.
* An *honest-but-curious query host* follows `/registry/v1` and `/discovery/v1`
  correctly while attempting to infer which encapsulation key or discovery tag
  a client requested.
* An *active malicious query host* may serve stale maps, withhold newly
  registered keys, alter table rows or padding, or corrupt selected rows to
  observe whether a client retries.
* A *spam adversary* submits large numbers of valid or invalid `ZKR1` entries
  on-chain to bloat archival storage or force permanent PIR server memory
  growth.

## What this protocol guarantees

* **Key authenticity.** A malicious query host cannot substitute a different
  encapsulation key for an authenticated short PQ receiver: the client checks
  the full 32-byte digest $\underline{\mathsf{D}}$ over the returned key.
* **No on-chain classical receiver disclosure.** Publishing only
  $\underline{\mathsf{ek}}$ keeps
  $(\underline{\mathsf{d}}, \underline{\mathsf{pk_d}})$ off-chain, so the
  public registry never exposes a Pallas discrete-logarithm instance from which
  a future quantum adversary could recover an incoming viewing key, nor a
  harvestable list of payable addresses to dust.
* **Per-table query privacy.** Under the cryptographic security of the native
  P8 `reinspiring` PIR scheme, an honest-but-curious query host does not learn
  which row, slot, digest, or key within `table_index` was retrieved.
* **Cross-publisher verifiability.** Two honest publishers anchored at the same
  canonical block produce byte-identical tables, `rows_sha256` digests,
  `running_hash` commitments, and `session_id` values.

## What this protocol does not guarantee

* **Table-bucket hiding.** A query host observes `table_index` (the
  20,480-key registration-era bucket), client IP address, and query timing.
  An open table with few registrations offers a correspondingly small anonymity
  set until it fills.
* **Completeness without chain verification.** A single malicious query host
  can withhold recent keys by serving an old map or omitting entries; clients
  detect stale maps by checking `anchor_height` and `anchor_hash` against an
  independent chain view, and detect omission by cross-checking `running_hash`
  across independent publishers.
* **Resistance to active corruption-and-retry probing.** A malicious host can
  corrupt chosen rows and observe whether a client issues a retry or abandons
  the lookup.
* **Consensus-level resistance to permanent PIR DRAM spam.** Consensus does
  not inspect `vOpaquePayloads` contents [^opaque-payloads]. Spam resistance
  relies on transaction fees and any companion resource pricing policy (see
  [Permanent PIR memory amplification]).


# Privacy Implications

## Separation of `ek` from `(d, pk_d)`

Because only $\underline{\mathsf{ek}}$ is published on-chain, a chain observer
scraping the registry cannot derive any recipient's Ironwood receiver
$(\underline{\mathsf{d}}, \underline{\mathsf{pk_d}})$ or associate a
registration with a classical address. However, reusing one
$\underline{\mathsf{ek}}$ across multiple short PQ receivers links those
receivers to anyone who encounters two of them (via identical
$\underline{\mathsf{D}}$ and $\mathsf{rank\_index}$). Unlinkable addresses
require independent ML-KEM-1024 keypairs and separate registrations.

## First-contact discovery tags

Because $\underline{\mathsf{ek}}$ is public on-chain, deriving a first-contact
discovery tag from $\underline{\mathsf{ek}}$ alone would allow any chain
observer to link first payments to registered keys globally. This specification
therefore requires first-contact discovery tags to bind the off-chain Ironwood
receiver $(\underline{\mathsf{d}}, \underline{\mathsf{pk_d}})$ in addition to
$\underline{\mathsf{D}}$. A passive observer who sees only the on-chain
registry cannot compute first-contact tags. Anyone who has been given the
recipient's full public address can still compute the first-contact tag for
that address; reusing a public donation address therefore allows holders of
that address to recognize first contacts to it.

## Registration transaction isolation

As noted in Opaque Output Payloads for Ironwood [^opaque-payloads], opaque
payload bytes are public, and cleartext prefixes fingerprint transactions. A
`ZKR1` registration output is intentionally public, whereas payment outputs are
private. Mixing a `ZKR1` registration output into a payment transaction would
link the payment directly to the registered key. Wallets MUST NOT include a
`ZKR1` registration output in a transaction that pays the registrant or spends
notes linked to the registrant (see [^pq-onboarding]).

## Network metadata and reaction attacks

Query hosts observe client network identity and request timing. Wallets SHOULD
route PIR queries over an anonymizing transport (such as Tor) and cache
verified $(\underline{\mathsf{D}} \mapsto \underline{\mathsf{ek}})$ pairs
locally so repeat payments issue zero PIR requests. For Payment Discovery PIR,
an attacker who knows a recipient's address can create actions carrying its
first-contact tag to trigger wallet queries; wallets SHOULD therefore query
discovery spans on a fixed schedule independent of observed traffic.


# Requirements

* Any independent publisher syncing canonical Zcash blocks from activation MUST
  produce byte-identical PIR tables, `rows_sha256` digests, `running_hash`
  values, and `session_id` identifiers for a given canonical anchor height.
* On-chain key registrations MUST NOT publish
  $(\underline{\mathsf{d}}, \underline{\mathsf{pk_d}})$ and MUST NOT require
  a consensus change beyond Opaque Output Payloads for Ironwood
  [^opaque-payloads].
* Resolving an uncached short PQ receiver MUST require exactly one PIR query
  independent of total registry size (up to $2^{32}$ keys).
* A client MUST authenticate every retrieved encapsulation key against the
  32-byte digest in the recipient's address and reject tampered rows, non-zero
  padding, or stale maps fail-closed.
* Once a table has crossed the finality boundary, its contents and `session_id`
  MUST NOT change, permitting permanent client caching of its public setup.
* Companion Payment Discovery PIR spans MUST fit worst-case ZIP 218 block
  throughput (330 Ironwood actions per block [^zip-0218]) within uniform
  `32 MiB` `4k8` PIR segment tables.


# Non-requirements

* Defining a consensus rule that inspects `vOpaquePayloads` contents or enforces
  ML-KEM validity in full-node block validation.
* Requiring PKI Registry PIR for base ML-KEM-1024 payments (direct full-key
  hybrid addresses and `req-pqek` URIs work without this registry).
* Specifying the full hybrid note-encryption AEAD, outgoing viewing key
  recovery format (specified in [^hybrid-mlkem1024]), or ZIP 316 Unified Address typecode assignment (listed in
  [Open Issues]).
* Specifying zero-balance onboarding URIs (`req-pqek`), sweepable gift links,
  or self-funded `ZKR1` registration workflows (specified in [^pq-onboarding]).
* Prescribing internal publisher data structures, programming languages, or
  memory-allocation strategies beyond deterministic externally observable
  behavior.


# Specification

## Key derivation and short PQ receiver

Let $\underline{\mathsf{genesis\_hash}}$ be the 32-byte genesis block hash of
the active Zcash network in protocol byte order. Assuming Hinoki (PQ Ironwood)
and matching [^hybrid-mlkem1024] and [^payment-discovery], wallets derive
independent per-diversifier ML-KEM-1024 key pairs from the account's 96-byte
post-key-switch payment full viewing key
$\underline{\mathsf{raw\_fvk}} = \mathsf{ak} \mathbin{\|} \mathsf{nk} \mathbin{\|} \mathsf{rivk}$
[^protocol-orchard-fvk] (which commits to the account's Bonsai key [^zip-0274]
as defined by the NU9 accounts and key-switch specification, e.g.
`SpendingKeys::payment_viewing_key` in `zakura-client-backend` [^hybrid-delivery];
neither the pre-switch viewing key nor a separate spending-key tree
is used) via a scope-separated KEM incoming root ($\mathsf{scope} = \mathtt{0x00}$ for
external receivers, $\mathtt{0x01}$ for internal):

$$\begin{aligned}
\underline{\mathsf{kem\_ivk\_root}}_{\mathsf{scope}} &= \mathsf{BLAKE2b\text{-}256}(\text{"ZcashIwKemRoot\_\_"},\; \mathtt{0x01} \mathbin{\|} \mathsf{scope} \mathbin{\|} \underline{\mathsf{raw\_fvk}}) \\
\underline{\mathsf{kem\_seed}}(\mathsf{scope}, j) &= \mathsf{BLAKE2b\text{-}512}(\text{"ZcashIwDivKemSd\_"},\; \underline{\mathsf{kem\_ivk\_root}}_{\mathsf{scope}} \mathbin{\|} \mathsf{I2LEOSP}_{88}(j))
\end{aligned}$$

with $(\underline{\mathsf{ek}}_{\mathsf{scope}, j}, \underline{\mathsf{dk}}_{\mathsf{scope}, j}) = \mathsf{ML\text{-}KEM.KeyGen\_internal}(\underline{\mathsf{kem\_seed}}[0..32],\; \underline{\mathsf{kem\_seed}}[32..64])$,
where $j$ is the 88-bit ZIP 32 diversifier index [^zip-0032] of the paired
post-switch Ironwood receiver $(\underline{\mathsf{d}}_{\mathsf{scope}, j}, \underline{\mathsf{pk\_d}}_{\mathsf{scope}, j})$.
Because `raw_fvk` is the post-key-switch payment FVK (committing to the
account's Bonsai key), a legacy (pre-switch) ZIP 316 UFVK alone does NOT supply
it: auditors, watch-only wallets, and hardware-wallet companion apps MUST be
provisioned with the post-key-switch payment FVK to derive every external and
internal `ek` and `dk`; incoming-only watchers carrying the explicitly exported
97-byte hybrid Ironwood UIVK item `scheme || dk_ext || ivk_ext || kem_ivk_root_0`
[^hybrid-mlkem1024] derive every external `(d_j, pk_{d,j}, ek_{0,j})` and its
registration digest without learning `nk`, `ovk`, or internal keys. Each
registered `ek` is the standard 1,568-byte FIPS 203 encapsulation key passing
§ 7.2 input validation [^fips-203].

The 32-byte key digest is:

$$\underline{\mathsf{D}} = \mathsf{BLAKE2b\text{-}256}(\text{"ZakuraIwDiscTag1"},\; \text{"zcash/ironwood/registry/v1/ek\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}} \mathbin{\|} \underline{\mathsf{ek}})$$

Wallets SHOULD derive distinct ML-KEM-1024 keypairs per network (achieved
automatically by per-network derivation of the post-key-switch payment FVK
`raw_fvk` under NU9 accounts) so that raw
$\underline{\mathsf{ek}}$ bytes are not correlated across Mainnet and Testnet.

The 79-byte short PQ receiver payload is:

| Bytes | Field | Type | Description |
|------:|-------|------|-------------|
| 11 | `d` | `byte[11]` | Ironwood receiver diversifier. |
| 32 | `pk_d` | `byte[32]` | Ironwood diversified transmission key. |
| 32 | `digest` | `byte[32]` | Network-separated BLAKE2b-256 key digest $\underline{\mathsf{D}}$. |
| 4 | `rank_index` | `u32` (LE) | Canonical zero-based registry rank of $\underline{\mathsf{ek}}$. |

Short PQ receivers MUST be carried under a registered ZIP 316 Unified Address
receiver typecode (provisional `0x05` / `PQHybridIronwood` in
[^hybrid-mlkem1024], sole item of a Revision 2 shielded-only Unified Address,
carrying a dedicated 1-byte `scheme` at offset `43` for an 80-byte item
`d || pk_d || scheme || digest || rank_index` distinct from inline schemes
`0x00` and `0x01`; see [Open Issues]) so legacy wallets fail closed rather than
downgrading to ECDH-only encryption. Standalone Bech32m encodings (`upq`,
`utestpq`, `uregtestpq`) are temporary prototype and regtest encodings only and
MUST NOT be used as the final mainnet address format. When rendered as a static
QR code, wallets MUST encode the exact UTF-8 textual address string (such as
the uppercase Bech32m Unified Address matching clipboard export, `164`
characters) rather than raw 79-byte binary octets, ensuring stock mobile
cameras and QR alphanumeric mode decode it reliably.

External Ironwood receivers $(\underline{\mathsf{d}}_{0, j}, \underline{\mathsf{pk\_d}}_{0, j})$
and $\underline{\mathsf{ek}}_{0, j}$ carried in a short PQ receiver MUST be
derived at the same external diversifier index $j$ from the account's
post-key-switch payment FVK (or hybrid UIVK) per [^hybrid-mlkem1024], and
wallets MUST record issued
hybrid diversifier indices (or enforce an account-level hybrid-only policy) so
classical ECDH-only downgrades to hybrid receivers are refused. During offline
restoration, wallets scan ahead the normative `10` consecutive unused external
diversifier indices (matching ZIP 333's external window $W_{\text{external}} = 10$
[^zip-0333]).

A wallet MUST NOT present a short PQ receiver containing `rank_index` until its
registration transaction has reached sufficient confirmations on the canonical
chain and the wallet has verified its key via a private PIR self-lookup against
`/registry/v1` (see [^pq-onboarding]).

Wallets MUST NOT downgrade to classical ECDH-only note encryption or trial
decryption when `/registry/v1` lookup, map verification, or ML-KEM-1024
encapsulation fails.

## On-chain registration encoding (`ZKR1`)

Key registrations are carried in non-coinbase NU9 Hinoki Ironwood Variant 1
`(4, 1)` `IronwoodJoinSplit` bundles [^opaque-payloads] (`bundleType = 4`,
`bundleVariant = 1`, branch ID `0x3d9f4c21`), where every JoinSplit output
carries a fixed `1,690`-byte entry in `vOpaquePayloads` in JoinSplit-then-output
order with no bundle-level length prefix (matching compact Kemeleon § 5.1
`1,658`-byte ciphertexts plus `32`-byte tag slots in [^hybrid-mlkem1024];
unpaired spends such as inputs `2..9` of a `10×2`
`KeySwitch10x2` JoinSplit emit no outputs or payloads). Each registration
output encodes one key:

| Bytes | Field | Value / Type | Description |
|------:|-------|--------------|-------------|
| 4 | `magic` | `0x5A 0x4B 0x52 0x31` | ASCII `"ZKR1"`. |
| 1,568 | `ek` | `byte[1568]` | Standard FIPS 203 ML-KEM-1024 encapsulation key. |
| 118 | `padding` | `0x00^118` | Mandatory zero trailer (`1,690 - 4 - 1,568`). |

The strict 118-byte trailing zero check separates `ZKR1` registrations from
uniform `1,690`-byte payment discovery payloads (`encoded_ct(1,658) || tag(32)`)
with a $2^{-976}$ random collision probability (combined with the 4-byte
`"ZKR1"` magic). A batch registration transaction carries $1 \le k \le 8$ `ZKR1`
outputs across `2×2` or `5×5` payment JoinSplits in a single dedicated bundle
(any unused padding outputs carry uniform dummy payloads). Wallets SHOULD sort keys in ascending
lexicographical order of $\underline{\mathsf{D}}$ to avoid leaking submission
arrival order.

Publishers scan every non-coinbase Hinoki Ironwood Variant 1 `(4, 1)`
`IronwoodJoinSplit` bundle starting at `activation_height` in canonical
`(height, tx_index, action_index)` order—where `action_index` is the zero-based
JoinSplit output position in JoinSplit-then-output order and unpaired spends
emit no outputs or payloads (skipping coinbase transactions cleanly without
stalling block ingestion)—and apply the following deterministic rules to each
`1,690`-byte entry `vOpaquePayloads[i]`:

1. If `vOpaquePayloads[i]` does not begin with `"ZKR1"`, ignore it silently.
2. If its first 4 bytes equal `"ZKR1"` and trailing bytes `1572..1690` are not
   all `0x00`, skip it and continue processing the block (and do NOT index it as
   a discovery payload).
3. Validate `ek = vOpaquePayloads[i][4..1572]` under FIPS 203 § 7.2 [^fips-203]:
   interpret bytes `0..1536` as 1,024 little-endian 12-bit unsigned integers
   and require every coefficient $c < 3329$. Bytes `1536..1568` ($\rho$) are
   unconstrained. If validation fails, skip the entry and continue (and do NOT
   index it as a discovery payload).
4. Compute $\underline{\mathsf{D}}$. If $\underline{\mathsf{D}}$ has already
   been assigned a canonical rank at an earlier canonical position on the
   current chain, ignore the duplicate; the earliest canonical occurrence
   retains its `rank_index`.
5. Otherwise, assign the next contiguous `rank_index` (starting from `0`) and
   update the sequential registry commitment:

$$\underline{\mathsf{running\_hash}}_{n+1} = \mathsf{SHA\text{-}256}(\text{"zcash/ironwood/registry/v1/hash\textbackslash0"} \mathbin{\|} \underline{\mathsf{running\_hash}}_n \mathbin{\|} \underline{\mathsf{D}})$$

with $\underline{\mathsf{running\_hash}}_0 = \mathtt{0x00}^{32}$.

Publishers MUST index every valid canonical `ZKR1` entry mined on-chain
irrespective of mempool fee policy. Any future registration version (`ZKR2`)
MUST specify an explicit activation height so independent publishers cannot
diverge.

## Publication cadence, finality, and reorganizations

Let `CONFIRMATION_DEPTH_BLOCKS = 2` (50 seconds at ZIP 218's 25-second target
block spacing [^zip-0218]), `PUBLISH_INTERVAL_BLOCKS = 4` (100 seconds), and
`FINALITY_DEPTH_BLOCKS = 1000` (about 6.9 hours).

* **Anchor height.** Given chain tip height $h_{\text{tip}} \ge \mathsf{activation\_height} + 2$,
  the anchor height is $h_{\text{anchor}} = h_{\text{tip}} - 2$. Because a block
  at height $h$ is included once $h \le h_{\text{anchor}}$ ($h_{\text{tip}} - h \ge 2$),
  first publication occurs at **3 inclusive confirmations** (two blocks mined
  after inclusion), aligned to the next 4-block tick.
* **Unconditional tick publication.** A publisher MUST emit a canonical
  publication at every anchor height satisfying
  $(h_{\text{anchor}} - \mathsf{activation\_height}) \bmod 4 = 0$, whether or
  not new registrations arrived since the previous tick.
* **Archival block source.** Because full nodes MAY prune `vOpaquePayloads`
  bytes after validation [^opaque-payloads] or bound historical tree-replay
  depth, a publisher syncing from `activation_height` MUST read canonical
  blocks from an unpruned archival node or block archive that retains
  `vOpaquePayloads` bytes for every block since `activation_height`.
* **Catch-up behavior.** While catching up after startup or a chain
  reorganization, a query host MUST return HTTP `503 Service Unavailable`
  for `/registry/v1/*` rather than serving a partial or intermediate-replay
  publication. The Registry catch-up gate (`registry_catching_up`) MUST remain
  independent of any co-located Payment Discovery gate (`discovery_catching_up`)
  so that a Discovery replay or error does not take `/registry/v1/*` offline.
  The Registry gate MUST remain closed until replay reaches the target
  canonical anchor and all active Registry artifacts for that anchor are
  committed and verified.
* **Reorganization handling.** On a chain reorganization to common ancestor
  height $h_{\text{common}} \ge h_{\text{anchor}} - 1000$, the publisher MUST
  retain all canonical registrations at heights $\le h_{\text{common}}$
  (inclusively), discard registrations from heights $> h_{\text{common}}$,
  restore `running_hash` to its value after block $h_{\text{common}}$, and
  replay the canonical replacement chain before resuming publication. If the
  reorganization rolls back past `activation_height`, the publisher MUST reset
  to its pre-activation state cleanly rather than latching in an error state.
* **Table lifecycle states vs. rank confirmation finality.** Let `close_height`
  be the height of the block that filled the 20,480th entry of a table
  (`entries_count == 20480`). A key's `rank_index` becomes finalized once its
  *registration block* reaches `FINALITY_DEPTH_BLOCKS = 1000` confirmations
  ($h_{\text{anchor}} - h_{\text{reg}} \ge 1000$), whereas the enclosing table
  becomes immutable (`"final"`) only once its *closing block* reaches
  `FINALITY_DEPTH_BLOCKS = 1000`:
  * `"open"`: `entries_count < 20480` (only the highest-indexed table MAY be
    open, and only when the registry is non-empty).
  * `"closed"`: `entries_count == 20480` and
    $h_{\text{anchor}} - \mathsf{close\_height} < 1000$.
  * `"final"`: `entries_count == 20480` and
    $h_{\text{anchor}} - \mathsf{close\_height} \ge 1000$.

Once a table reaches `"final"`, its table bytes, `rows_sha256`, and
`session_id` MUST NOT change. A query host MUST reject any publication attempt
that mutates a `"final"` table.

Publishers and query hosts MUST grow the table list dynamically up to the
32-bit rank limit ($2^{32}$ distinct keys, `209,716` tables) rather than
imposing a fixed table-count cap. Query hosts SHOULD maintain a bounded LRU
cache of prepared PIR tables and execute cold-table disk reads and PIR
preprocessing outside the publication-state lock.

## Direct-addressed PIR table geometry

The registry uses the production native P8 `reinspiring` single-server PIR
profile (`reinspiring-two-mask-p8-g27x1-m22-dq28-r10-v1`). Implementations MAY
use the distinct non-production profile `mock-insecure-test-p8-v1` solely for
local testing; production clients and query hosts MUST reject maps or engines
whose profile does not match `reinspiring-two-mask-p8-g27x1-m22-dq28-r10-v1`.

For the production native P8 profile, deterministic data-independent seeds are
derived per network as:

$$\begin{aligned}
\mathsf{query\_masks\_seed} &= \mathsf{SHA\text{-}256}(\text{"zcash/ironwood/registry/v1/native-p8/query-masks\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}}) \\
\mathsf{packing\_setup\_seed} &= \mathsf{SHA\text{-}256}(\text{"zcash/ironwood/registry/v1/native-p8/packing-setup\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}})
\end{aligned}$$

* `TABLE_ROWS_COUNT = 4096` rows per table.
* `ROW_BYTES = 8192` bytes per row (`TABLE_BYTES = 33,554,432` = `32 MiB` raw).
* `P8_PUBLIC_SETUP_BYTES = 45,056` bytes per table.
* `P8_QUERY_REQUEST_BYTES = 28,212` bytes (52-byte header + 28,160-byte PIR
  query payload).
* `P8_QUERY_REPLY_BYTES = 10,292` bytes (52-byte echoed header + 10,240-byte
  PIR reply payload).

Each registry entry (`DataEntry`, 1,604 bytes) is encoded as:

| Bytes | Field | Type | Description |
|------:|-------|------|-------------|
| 32 | `digest` | `byte[32]` | Key digest $\underline{\mathsf{D}}$. |
| 1,568 | `ek` | `byte[1568]` | ML-KEM-1024 encapsulation key. |
| 4 | `rank_index` | `u32` (LE) | Canonical rank of this entry. |

Five entries occupy each 8,192-byte row (`DATA_ROW_ENTRIES_COUNT_MAX = 5`,
`DATA_TABLE_ENTRIES_COUNT_MAX = 20,480`):

* Bytes `0..8020`: five consecutive 1,604-byte slots (`slot_index` `0..4`).
* Bytes `8020..8192`: 172 bytes of mandatory `0x00` padding.

Every `rank_index` maps deterministically to a unique physical coordinate:

$$\begin{aligned}
\mathsf{table\_index} &= \lfloor \mathsf{rank\_index} / 20480 \rfloor \\
r_{\text{local}} &= \mathsf{rank\_index} \bmod 20480 \\
\mathsf{row\_index} &= \lfloor r_{\text{local}} / 5 \rfloor \\
\mathsf{slot\_index} &= r_{\text{local}} \bmod 5
\end{aligned}$$

Existing entries never move when new keys are appended. Every unoccupied slot
(where the corresponding global rank is $\ge \mathsf{total\_entries\_count}$)
and all 172 trailing bytes of every row MUST be `0x00`. Both the publisher
(before computing `rows_sha256`) and the query host / client MUST verify this
zero-padding invariant.

## HTTP query protocol (`/registry/v1`)

A query host MUST retain at least the active and immediately preceding
publications (`[active, previous]`) so in-flight client queries across a
4-block tick boundary do not fail unnecessarily.

### `GET /registry/v1/map`

Uses a Head + Chunks representation (`MAP_CHUNK_DESCRIPTORS_MAX = 256` table
descriptors per chunk) so the map head stays bounded as the registry grows up
to $2^{32}$ entries. Returns HTTP `200 OK` with `Cache-Control: no-store`,
header `X-Map-Sha256` containing the 64-character lowercase hex SHA-256 of the
response body, and a compact canonical JSON body (no insignificant whitespace)
with keys emitted in the exact order listed below:

* `protocol`: `"ironwood-registry-pir-v1"`
* `profile`: `"reinspiring-two-mask-p8-g27x1-m22-dq28-r10-v1"` (or
  `"mock-insecure-test-p8-v1"` in non-production tests only)
* `network`: network identifier string (e.g. `"mainnet"`, `"testnet"`, `"regtest"`)
* `genesis_hash`: 64-char lowercase hex
* `activation_height`: `u32`
* `anchor_height`: `u32`
* `anchor_hash`: 64-char lowercase hex
* `total_entries_count`: `u64` (up to $2^{32}$ distinct registered keys)
* `running_hash`: 64-char lowercase hex
* `chunk_size`: `u32` (`256`)
* `chunks_count`: `u32` (number of chunks covering all tables)
* `chunk_sha256s`: array of `chunks_count` 64-char lowercase hex SHA-256
  digests ordered by `chunk_id = 0, 1, ...`
* `tail_chunk_id`: `u32` or `null` (`chunks_count - 1`, or `null` when empty)
* `tables`: inline array of descriptors for the tail chunk (at most `256`
  entries, empty iff `chunks_count == 0`), ordered by `table_index`. Each
  descriptor emits keys in the exact order: `table_index`, `entries_count`,
  `state` (`"open"`, `"closed"`, or `"final"`), `rows_sha256`, `public_sha256`,
  and `session_id`.

Each table's 32-byte `session_id` is content-addressed and domain-separated by
`PROTOCOL_ID || 0x00` (`"ironwood-registry-pir-v1\0"`):

$$\mathsf{session\_id} = \mathsf{SHA\text{-}256}(\text{"zcash/ironwood/registry/v1/session\textbackslash0"} \mathbin{\|} \text{"ironwood-registry-pir-v1\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}} \mathbin{\|} \mathsf{table\_index}_{\text{LE}} \mathbin{\|} \underline{\mathsf{rows\_sha256}} \mathbin{\|} \underline{\mathsf{public\_sha256}})$$

### `GET /registry/v1/map/chunks/{chunk_id}`

Accepts a canonical unsigned decimal `chunk_id` (no leading zeros except `"0"`,
no signs; HTTP `400` otherwise) and returns the compact canonical JSON chunk
document with keys in the exact order `protocol`, `genesis_hash`, `chunk_id`,
`chunk_size` (`256`), and `tables` (up to `256` contiguous descriptors covering
`table_index` from `chunk_id * 256`). Returns `Cache-Control: public, max-age=31536000, immutable`
when every table in the chunk has state `"final"`, or `Cache-Control: no-store`
otherwise. Returns HTTP `404` if `chunk_id >= chunks_count`, or HTTP `503`
while `registry_catching_up` is set. Clients MUST verify the chunk's SHA-256
against `chunk_sha256s[chunk_id]` from the verified map head.

### `GET /registry/v1/rank/{digest}`

Accepts a 64-character lowercase hex key digest $\underline{\mathsf{D}}$
(HTTP `400` otherwise) and queries the active publication's sorted 36-byte
`(digest(32) || rank_index(u32 LE))` rank index. Returns HTTP `200 OK` with
`Cache-Control: no-store` and JSON fields `digest`, `rank_index`,
`table_index`, `anchor_height`, and `anchor_hash`, HTTP `404` if the digest is
not confirmed in the active publication, or HTTP `503` while
`registry_catching_up` is set.

Because this endpoint is unencrypted and reveals which digest the caller asked
about, it is intended for self-registration confirmation only. After receiving
a candidate `rank_index`, a wallet MUST execute a private PIR lookup on
`/registry/v1/query` verifying `entry.ek == own_ek` and
`entry.rank_index == rank_index` before minting or displaying a short PQ
receiver.

### `GET /registry/v1/public/{session_id}`

Returns the exact 45,056-byte native P8 public setup for `session_id` with
`Cache-Control: public, max-age=31536000, immutable`, or HTTP `409 Conflict`
if `session_id` is not in the retained publications.

### `POST /registry/v1/query`

Accepts an exact 28,212-byte `application/octet-stream` body consisting of a
52-byte header (`"ZKP1" || session_id(32) || nonce(16)`) followed by a
28,160-byte P8 encrypted query payload. Returns HTTP `200 OK` with an exact
10,292-byte reply (echoing the 52-byte header followed by the 10,240-byte
encrypted reply), HTTP `409 Conflict` for unknown `session_id`, HTTP `413` or
`400` for malformed framing, HTTP `429 Too Many Requests` under overload, or
HTTP `503 Service Unavailable` while `registry_catching_up` is set.

## Client lookup procedure

Given an uncached short PQ receiver
$(\underline{\mathsf{d}}, \underline{\mathsf{pk_d}}, \underline{\mathsf{D}}, \mathsf{rank\_index})$
and an independently trusted chain view $(h_{\text{tip}}, \underline{\mathsf{anchor\_hash}})$:

1. Fetch `GET /registry/v1/map` with a bounded response read. Verify
   `X-Map-Sha256`, `profile == "reinspiring-two-mask-p8-g27x1-m22-dq28-r10-v1"`
   (rejecting test-only profiles), compact canonical JSON round-trip,
   `genesis_hash`, `anchor_hash`, and tick-aligned freshness:
   `anchor_height` MUST equal
   `latest_publish_anchor(tip_height - 2, activation_height)` (the latest
   4-block publication tick at or below $h_{\text{tip}} - 2$, allowing at most
   one 4-block tick of lag).
2. Verify `rank_index < total_entries_count`. If not, fail cleanly (the key is
   not yet confirmed at this tick).
3. Compute `(table_index, row_index, slot_index)` from `rank_index`. If
   `table_index` lies outside the inline tail chunk in `tables`, fetch
   `GET /registry/v1/map/chunks/{floor(table_index / 256)}` and verify its
   SHA-256 against `chunk_sha256s`.
4. Obtain the 45,056-byte public setup for the target table's `session_id`
   (from local cache if `"final"`, otherwise via `GET /registry/v1/public/{session_id}`),
   and verify its exact length and `public_sha256`.
5. Send one encrypted `POST /registry/v1/query` for `row_index`. On HTTP `409`
   across a publication boundary, refetch the map and retry at most once.
6. Decrypt the 8,192-byte row, verify strict `0x00` padding on all unoccupied
   slots and trailing bytes `8020..8192`, extract `slot_index`, and verify:
   * `entry.rank_index == rank_index`,
   * `entry.digest == D`,
   * `entry.ek` passes FIPS 203 § 7.2 validation (all 1,024 coefficients `< 3329`),
   * $\mathsf{BLAKE2b\text{-}256}(\text{"ZakuraIwDiscTag1"},\; \text{"zcash/ironwood/registry/v1/ek\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}} \mathbin{\|} \mathsf{entry.ek}) = \underline{\mathsf{D}}$.
7. Cache $(\underline{\mathsf{D}} \mapsto \mathsf{entry.ek})$ locally.

If any step fails, the client MUST report an error rather than downgrading to
classical ECDH-only encryption.

## Companion Payment Discovery PIR (`/discovery/v1`)

Optional recipient-side discovery of Kemeleon § 5.1 encoded ML-KEM-1024
ciphertexts over fixed `1,690`-byte payloads (`encoded_ct(1,658) || tag(32)`),
post-key-switch payment-FVK-rooted per-diversifier ML-KEM-1024 keypair
derivation and UIVK support,
adaptive count-or-day spans (`2,048` indexed actions or `3,456` blocks), `4k8`
bucket-row segment tables (`1,858`-byte `DiscoveryEntry`, 4 slots/row), trusted
map freshness verification, canonical `ironwood-hybrid-mlkem1024-v1` KDF,
Enhance PIR handoff, and offline/archival seed restoration (`10`-address gap
window) are specified normatively in the companion Payment Discovery PIR ZIP
[^payment-discovery].

PKI Registry PIR hosts MAY co-locate `/discovery/v1` endpoints alongside
`/registry/v1`, sharing the same native P8 `reinspiring` engine and static
2-slot publication ring model while keeping `ZKR1` registrations and payment
discovery entries strictly isolated.


# Rationale

## Payment-FVK-rooted per-diversifier keys and raw FIPS 203 `ek`

Assuming Hinoki (PQ Ironwood), deriving per-diversifier ML-KEM-1024 keys from
the account's post-key-switch payment FVK (`raw_fvk`) instead of the pre-switch
viewing key or a separate spending-key subtree keeps one post-switch balance per
NU9 account and lets watch-only wallets, auditors, and hardware-wallet
companion apps that import the post-key-switch payment FVK view all hybrid and
ordinary post-switch activity (a legacy pre-switch UFVK alone does not supply
`raw_fvk`, because `raw_fvk` commits to the account's Bonsai key), while
supporting incoming-only viewing through the explicitly exported 97-byte hybrid
Ironwood UIVK item (`scheme || dk_ext || ivk_ext || kem_ivk_root_0`). Because each
external diversifier index $j$ produces an independent `ek_{0,j}`, wallets can
register independent short PQ receivers without cross-address linkability. The
trade-off is that ECDH-only downgrade refusal relies on tracking hybrid
diversifier indices (or account-level policy) rather than a separate spending
tree, and compromising the post-key-switch payment FVK `raw_fvk` compromises
ML-KEM decryption (though breaking Pallas discrete logarithms on public
post-switch addresses yields only `ivk`, not `raw_fvk` or `kem_ivk_root_scope`).

Registration actions and PIR table entries retain raw 1,568-byte FIPS 203 `ek`
rather than applying `Kemeleon.EncodeEkR` (`1,530` bytes, `~0.62` keygen
success probability in § 5.1 of [^kemeleon-02]): `ZKR1` registrations are
explicitly prefixed and public (never obfuscated as uniform bytes), keeping
raw `ek` avoids keygen rejection retries and 1,500-byte big-integer decoding
on address parsing, and `1,530`-byte `ek` (`1,566`-byte `DataEntry`) would
still pack at most 5 entries per 8,192-byte row (`6 * 1,566 = 9,396 > 8,192`).

## Direct rank addressing instead of a PIR directory

An alternative design omits `rank_index` from the 79-byte receiver and uses a
sorted PIR directory (`D -> rank_index`) to locate keys before querying the
dense data table. While that allows a wallet to print its short address prior
to on-chain confirmation, it introduces a second PIR table family, public
boundary-index downloads, linear directory-query growth as the registry scales,
and continuous rebuild churn on the open directory.

Including a 4-byte `rank_index` in the short receiver eliminates the directory
entirely: every uncached lookup takes exactly one PIR query across up to
$2^{32}$ keys, and every server holds only one uniform table structure. The
cost—waiting until registration confirms before displaying the static 79-byte
QR code—is absorbed cleanly by full-key `req-pqek` payment requests for
immediate zero-balance receipt [^pq-onboarding].

## Publishing `ek` alone instead of `(d, pk_d, ek)`

Row packing strongly favors publishing `ek` alone under ML-KEM-1024:

* `ek`-only `DataEntry`: $32 + 1{,}568 + 4 = 1{,}604\text{ B}$. Five entries
  occupy $5 \times 1{,}604 = 8{,}020 \le 8{,}192\text{ B}$ (**5 slots/row**,
  `20,480` keys/table).
* `(d, pk_d, ek)` `DataEntry`: $43 + 32 + 1{,}568 + 4 = 1{,}647\text{ B}$.
  Five entries need $5 \times 1{,}647 = 8{,}235 > 8{,}192\text{ B}$, dropping
  capacity to **4 slots/row** (`16,384` keys/table).

Publishing `ek` alone therefore yields **25% higher table density** (20% less
permanent PIR server RAM per key) while keeping Pallas discrete-logarithm
instances off-chain and preventing public registry scrapers from learning
payable receivers.

## Adaptive count-or-day Discovery PIR spans under ZIP 218

Under ZIP 218 [^zip-0218], a block contains at most 330 Ironwood actions at a
25-second target block spacing (3,456 blocks and 1,140,480 actions per day).
Sealing each Discovery span adaptively at `2,048` accepted entries or `3,456`
blocks (whichever occurs first at a block boundary) keeps mean row load at
`0.50` entries per row inside 4-slot `4k8` bucket-row segment tables
(64-seed overflow probability $1.15 \times 10^{-19}$ for uniform tags) while
preserving deterministic chain-derived span boundaries across independent
publishers and reorgs.

## Unconditional tick publication and finality-aligned sealing

Publishing unconditionally every 4 blocks ensures that the map document is a
pure function of canonical chain state independent of local publisher restart
history, and lets wallets enforce a strict freshness bound against stale-map
replay. Aligning table sealing (`FINALITY_DEPTH_BLOCKS = 1000`) with Zebra's
`MAX_BLOCK_REORG_HEIGHT` ensures that `"final"` tables never rewind, so no
reorg-invalidation flow is needed.

## Permanent PIR memory amplification

Each prepared `32 MiB` native P8 `reinspiring` table occupies approximately
`160.17 MiB` of resident server memory (`~8.01 KiB` per registered key across
`20,480` keys, a `5.23x` amplification over the 1,568-byte key). Under the
fixed `1,690`-byte ZIP 317 fee policy in [^opaque-payloads] (`+4` additional
logical actions per JoinSplit output from $\lceil 1690 / 500 \rceil = 4$,
yielding `5` marginal logical actions per output including `1` base unit per
output), the fee depends on
the active marginal fee per logical action (`1,000 zat/LA` under ZIP 2009
[^zip-2009], vs. `5,000 zat/LA` under currently active ZIP 317 prior to
ZIP 2009 activation):

* **Per `ZKR1` output (marginal):** `5 LA` = `5,000` zatoshis (ZIP 2009)
  or `25,000` zatoshis (active ZIP 317).
* **Solo self-funded `ZKR1` transaction (one `2×2` JoinSplit: funding/change
  plus registration):** `10 LA` = `10,000` zatoshis (ZIP 2009) or `50,000`
  zatoshis (active ZIP 317).
* **8-output `ZKR1` batch (excluding JoinSplit shape rounding):** `40 LA` =
  `40,000` zatoshis (ZIP 2009) or `200,000` zatoshis (active ZIP 317); with one
  additional shielded funding/change output, `45 LA` = `45,000` / `225,000`
  zatoshis (in practice packed into `2×2` and `5×5` JoinSplits, e.g., two `5×5`
  JoinSplits = `10` outputs = `50 LA`).
* **1,000,000 spam keys (`+7.64 GiB` of permanent PIR server RAM):** `50 ZEC`
  (ZIP 2009) or `250 ZEC` (active ZIP 317) under conventional fee policy (`5 ZEC`
  / `25 ZEC` per 100,000 users), or `0 ZEC` for a colluding miner because
  ZIP 317 is not enforced by consensus.
* **ZIP 218 saturation (330 Ironwood outputs/block at 25 s spacing):** up to
  1,140,480 keys per day (`~8.71 GiB/day`, `~3.10 TiB/year` of permanent PKI
  PIR RAM) at `57.02 ZEC/day` (ZIP 2009) or `285.12 ZEC/day` (active ZIP 317).

By contrast, Payment Discovery PIR spans are ephemeral and can be expired once
old spans fall outside the wallet sync window. Relying on ZIP 317 directly
requires no additional consensus rule beyond Opaque Output Payloads for
Ironwood. Whether miner-bypassed stuffing warrants any future consensus-level
bound remains an open operational question (see [Open Issues]).


# Security Considerations

* **Untrusted chain and HTTP inputs.** Publishers MUST treat all on-chain
  `vOpaquePayloads` bytes as untrusted: malformed `"ZKR1"` trailing bytes,
  invalid FIPS 203 coefficients, and duplicates MUST be handled
  deterministically without aborting ingestion. Clients MUST cap HTTP response
  body sizes while streaming (`4 MiB` for maps, `45,056` bytes for setups,
  `10,292` bytes for query replies) before allocation or JSON parsing, and MUST
  treat any non-200 HTTP status or malformed map semantics as a recoverable error
  rather than panicking.
* **Keyed deduplication against offline key grinding.** Because an adversary
  can grind arbitrary valid ML-KEM-1024 keys offline to trigger hash-table
  collisions, publishers SHOULD use a startup-keyed hash function with bounded
  lookup work for in-memory deduplication.
* **Archival availability under vOpaquePayloads pruning.** Because
  [^opaque-payloads] permits full nodes to prune opaque payloads after
  validation, a new PKI registry publisher syncing from activation MUST sync
  from an unpruned archival node or verify downloaded `"final"` table snapshots
  against canonical `rows_sha256` and `running_hash` commitments.
* **Payment-FVK viewing-key boundary.** Because per-diversifier ML-KEM-1024
  keys are derived from the post-key-switch payment FVK `raw_fvk` (never from
  the pre-switch viewing key), disclosure of `raw_fvk` grants both ordinary
  post-switch and ML-KEM decryption for the account, whereas a legacy
  pre-switch UFVK alone supplies neither; incoming-only delegates SHOULD
  receive the explicitly exported 97-byte hybrid Ironwood UIVK item
  (`scheme || dk_ext || ivk_ext || kem_ivk_root_0`) rather than `raw_fvk`.
* **Downstream KEM anonymity.** Because $\underline{\mathsf{ek}}$ is public
  on-chain, the companion hybrid note-encryption scheme MUST ensure ciphertext
  key-privacy and uniformity (via Kemeleon § 5.1 [^kemeleon-02] in
  [^hybrid-mlkem1024]) so that an observer holding every registered
  $\underline{\mathsf{ek}}$ cannot test whether a ciphertext was encapsulated
  to a particular key.


# Deployment

This optional Phase-2 extension requires activation of Opaque Output Payloads
for Ironwood [^opaque-payloads] (Hinoki Variant 1 `(4, 1)` `IronwoodJoinSplit`
on ZIP 248 v7 transactions [^zip-0248]). Base ML-KEM-1024 wallets using full public keys in addresses can
deploy ahead of PKI Registry PIR without waiting for `/registry/v1` hosts. No
additional consensus upgrade is required to deploy `/registry/v1` and
`/discovery/v1` on regtest or Testnet once NU9 Variant 1 JoinSplit bundles are
available, unless a consensus-enforced registration burn or cap is adopted
separately. Wallets MUST NOT display short PQ receivers before at least one
independent query host is operational on the target network and a ZIP 316
receiver typecode is assigned.


# Reference implementation

The PKI Registry (`/registry/v1`), Payment Discovery PIR (`/discovery/v1`,
`ironwood-discovery-pir/v1`), NU9 `BLAKE2b-256` opaque payload commitments
(`ZTxIdIrnPaylLeaf` / `ZTxIdIrnPaylList`, without length prefix), native P8
`reinspiring` HTTP hosts/clients, and `ironwood-shared/store` publication store
are implemented for fixed `1,690`-byte Hinoki Variant 1 `(4, 1)`
`IronwoodJoinSplit` payloads and `0x00^118` `ZKR1` trailers as Draft PRs in
`valargroup/wallet-pir`:

* <https://github.com/valargroup/wallet-pir/pull/497> (`zakura-server-chain` NU9 Variant 1 JoinSplit decoding)
* <https://github.com/valargroup/wallet-pir/pull/498> (`ironwood-shared` protocol and `store`)
* <https://github.com/valargroup/wallet-pir/pull/499> (`ironwood-publisher` PKI and Discovery publisher)
* <https://github.com/valargroup/wallet-pir/pull/500> (`pir-publisher` and `pir-query-server` host integration)


# Test Vectors

The reference implementation includes deterministic test coverage for:

* Fixed `1,690`-byte opaque-payload digest vectors (`ZTxIdIrnPaylLeaf` /
  `ZTxIdIrnPaylList` without length prefix, verified against
  `zakura-core/common#1456` frozen Variant 1 JoinSplit vectors), plus
  single-payload authentication via sibling individual payload hashes.
* FIPS 203 § 7.2 modulus boundary checks across all 1,024 coefficients
  ($c = 3328$ accepted, $c = 3329$ rejected) and `ZKR1` (`0x00^118` trailer) /
  prefix-free payment discovery action codecs.
* Direct-addressed slot bijection across row (`4 -> 5`) and table
  (`20,479 -> 20,480`) boundaries, strict `0x00` negative-space padding,
  depth-1,000 reorg truncation/replay, and live native P8 HTTP round-trips.

Frozen cross-implementation hex vectors below depend only on the 1,568-byte
FIPS 203 `ek` and 1,604-byte `DataEntry` (generated from `ironwood-shared`
with `genesis_hash = 0x10^32`, `ek`
constructed by `make_valid_ek(1)` where 12-bit coefficient pairs use
`c0 = (i * 7 + 13) mod 3329`, `c1 = (i * 11 + 18) mod 3329` for pair
`i in 0..512` and `rho = 0x04^32`, `table_index = 0`, `entries_count = 1`,
`state = "open"`, `rows_sha256 = 0x20^32`, `public_sha256 = 0x30^32`,
`network = "mainnet"`, `activation_height = 100`, `anchor_height = 104`,
`anchor_hash = 0x40^32`,
`running_hash = SHA-256("zcash/ironwood/registry/v1/hash\0" || 0x00^32 || digest)`):

| Field | Hex value |
| --- | --- |
| `digest` | `dcc2c98b591889661ef465542b06bbcd868a1a3dfbe1010d894cdde4c378425f` |
| `session_id` | `f8248b9b9f7e67ba69714beee84d0a342e8ef55044320d577beb1cb20d282eee` |
| `map_sha256` (`X-Map-Sha256`) | `afb0976390a01baaa6d9190269d43d2750f0ae8b4724ea9e6991f2589d47afcf` |


# Open Issues

* **Miner-bypassed PKI DRAM stuffing.** The `+4` additional logical-action
  payload fee policy (`5` marginal LA/output) in [^opaque-payloads] prices each
  marginal `ZKR1` output at `5,000`
  zatoshis (`50 ZEC` per million spam keys) under ZIP 2009 (`1,000 zat/LA`), or
  `25,000` zatoshis (`250 ZEC` per million spam keys) under currently active
  ZIP 317 (`5,000 zat/LA`), with zero extra consensus changes. Evaluate whether
  a colluding miner bypassing conventional fees poses a practical operational
  risk at deployment scale.
* **Archival availability of pruned vOpaquePayloads entries.** Decide whether
  `ZKR1` registrations remain in prunable `vOpaquePayloads` (relying on
  archival nodes and verified `"final"` table snapshots) or require a
  non-prunable on-chain facility.
* **ZIP 316 Unified Address receiver typecode (provisional `0x05` / `PQHybridIronwood`).**
  ZIP 316 [^zip-0316] currently assigns receiver typecodes `0x00` through
  `0x04`; provisional typecode `0x05` (`PQHybridIronwood`) is **unassigned**
  and MUST NOT be assigned unilaterally by this draft. Coordinate formal
  ZIP 316 registration for typecode `0x05` covering a dedicated short-receiver
  scheme byte for the 79-byte short PQ receiver payload (80-byte item
  `d || pk_d || scheme || digest || rank_index`) alongside inline schemes
  `0x00` and `0x01` and the 97-byte hybrid UIVK item in [^hybrid-mlkem1024],
  retaining the sole-item rule in Revision 2 shielded-only Unified Addresses.
* **PIR profile agility.** Specify how a future PIR profile or registration
  version (`ZKR2`) activates at an explicit block height without invalidating
  existing `"final"` v1 tables.
* **Self-funded `ZKR1` change-output privacy.** Coordinate with
  [^pq-onboarding] on how wallets handle leftover value from a self-funded
  shielded `ZKR1` registration transaction without mixing a payment payload
  into a dedicated registration bundle or degrading payload uniformity.


# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol-networks]: [Zcash Protocol Specification. Section 3.12: Mainnet and Testnet](protocol/protocol.pdf#networks)

[^protocol-orchard-addr]: [Zcash Protocol Specification. Section 5.6.4.2: Orchard Raw Payment Addresses](protocol/protocol.pdf#orchardpaymentaddrencoding)

[^protocol-orchard-fvk]: [Zcash Protocol Specification. Section 5.6.4.4: Orchard Full Viewing Keys](protocol/protocol.pdf#orchardfvkencoding)

[^fips-203]: [NIST FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard. August 2024.](https://doi.org/10.6028/NIST.FIPS.203)

[^kemeleon-02]: [Felix Günther, Douglas Stebila, and Shannon Veitch. "Kemeleon Encodings", draft-irtf-cfrg-kemeleon-02. July 2026.](https://www.ietf.org/archive/id/draft-irtf-cfrg-kemeleon-02.html)

[^zip-0032]: [ZIP 32: Shielded Hierarchical Deterministic Wallets](zip-0032.rst)

[^zip-0200]: [ZIP 200: Network Upgrade Mechanism](zip-0200.rst)

[^zip-0218]: [ZIP 218: 25-second Block Target Spacing](zip-0218.md)

[^zip-0229]: [ZIP 229: Version 6 Transaction Format](zip-0229.md)

[^zip-0248]: [ZIP 248: Extensible Transaction Format](zip-0248.rst)

[^zip-0274]: [ZIP 274: Bonsai: A Post-Quantum Transparent Signature Scheme](zip-0274.md)

[^zip-0316]: [ZIP 316: Unified Addresses and Unified Viewing Keys](zip-0316.rst)

[^zip-0333]: [ZIP 333: Account-Level Receiver Discovery](zip-0333.md)

[^zip-2005]: [ZIP 2005: Ironwood Quantum Recoverability](zip-2005.md)

[^zip-2009]: [ZIP 2009: Reduce Marginal Fee to 1000 Zatoshis and Raise the Weight Ratio Cap to 10](zip-2009.md)

[^opaque-payloads]: [Draft ZIP: Opaque Output Payloads for Ironwood](https://github.com/zcash/zips/pull/1605)

[^hybrid-mlkem1024]: [Draft ZIP: Hybrid ML-KEM-1024 Note Encryption for Ironwood](draft-ford-ironwood-hybrid-mlkem1024.md)

[^pq-onboarding]: [Draft ZIP: Zero-Balance Post-Quantum Onboarding and Self-Funded Key Registration](draft-ford-pq-onboarding.md)

[^payment-discovery]: [Draft ZIP: Private Payment Discovery PIR, Bucket-Row Segments, and Seed Recovery for Ironwood](draft-ford-ironwood-mlkem-payment-discovery-pir.md)

[^hybrid-delivery]: [Hybrid note delivery (experimental) and test vectors (`docs/hybrid-delivery.md`, `docs/hybrid-delivery-vectors.json`). `zakura-core/wallet-libraries` (`main`).](https://github.com/zakura-core/wallet-libraries/blob/main/docs/hybrid-delivery.md)
