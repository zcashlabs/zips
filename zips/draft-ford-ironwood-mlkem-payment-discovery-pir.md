    ZIP: Unassigned
    Title: Private Payment Discovery PIR, Bucket-Row Segments, and Seed Recovery for Ironwood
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
`(4, 1)` `IronwoodJoinSplit`). The terms "Ironwood
receiver", "encapsulation key", "key digest", "short PQ receiver", and "query
host" are to be interpreted as described in the companion ML-KEM-1024 Key
Registry ZIP [^pki-pir].

The notation `||` denotes byte concatenation. Fixed-width integer encodings are
little-endian unless stated otherwise. `SHA-256(x)` denotes the 32-byte SHA-256
digest of byte sequence $x$. `BLAKE2b-256(p, x)` and `BLAKE2b-512(p, x)` denote
unkeyed BLAKE2b digests of output length 32 and 64 bytes respectively with
16-byte personalization $p$.

This document defines the following terms:

Payment full viewing key (`raw_fvk`)

: The canonical 96-byte encoding $\mathsf{ak} \mathbin{\|} \mathsf{nk} \mathbin{\|} \mathsf{rivk}$
  [^protocol-orchard-fvk] of an account's post-key-switch Hinoki (PQ Ironwood)
  payment full viewing key under NU9 accounts (committing to the account's
  Bonsai key [^zip-0274]; never the pre-switch viewing key), from which
  diversifier keys, incoming and outgoing viewing keys, scope-separated KEM
  incoming roots, per-diversifier ML-KEM-1024 key pairs, and self-change
  discovery tag keys are deterministically derived [^hybrid-mlkem1024]. A
  legacy pre-switch UFVK alone does not supply `raw_fvk`.

KEM incoming root (`kem_ivk_root_scope`)

: A 32-byte scope-separated secret derived from the post-key-switch payment FVK
  `raw_fvk` (`scope = 0x00` for external, `0x01` for internal). Exporting
  `scheme || dk_ext || ivk_ext || kem_ivk_root_0` (97 bytes) as an explicit
  ZIP 316 UIVK item [^zip-0316] enables incoming-only payment discovery and decryption
  without revealing `nk`, `ovk`, or internal change.

Discovery tag

: A 32-byte (256-bit) tag carried in bytes `1658..1690` of a hybrid payment's
  fixed `1,690`-byte opaque payload when paying a PIR-enabled receiver
  (typecode `0x05` scheme `0x01` or short PKI-PIR receiver; standard scheme
  `0x00` receivers carry 32 uniform random bytes per [^hybrid-mlkem1024]),
  allowing the recipient to retrieve its Kemeleon § 5.1 ciphertext and compact
  action fields privately via PIR without scanning compact blocks or running
  blind trial decapsulation. Its leading 16 bytes (`lookup = tag[0..16]`,
  `DISCOVERY_LOOKUP_BYTES = 16`) key PIR placement and the `K = 4` cap; for
  channel and change tags, `tag[16..32]` binds to `cmx`.

Adaptive discovery span

: A contiguous inclusive block range
  $[\mathsf{start\_height}, \mathsf{end\_height}]$ indexed into deterministic
  bucket-row segment tables (`4k8`, `4,096` rows of `8,192` bytes, `4` entries
  per row), sealed when its total indexed action count reaches `2,048` or its
  block length reaches `3,456` (one day at 25-second spacing).

Bucket-row segment

: One `32 MiB` raw (`~160.17 MiB` prepared) native P8 `reinspiring` table
  identified by `(bucket, segment, seed)` within an adaptive discovery span.
  Every bucket contains between `1` and `8` segments; hits, misses, and dummy
  lookups emit identical query transcripts.

Discovery publisher

: Any party that derives deterministic Discovery PIR bucket-row tables
  and `/discovery/v1/map` documents from canonical Zcash blocks without
  coordinating with other publishers.


# Abstract

Adding ML-KEM-1024 post-quantum confidentiality to *Ironwood pool* note
encryption requires recipients to obtain a `1,658`-byte Kemeleon § 5.1 encoded
ML-KEM-1024 ciphertext $\underline{\mathsf{encoded\_ct}}$ [^kemeleon-02] for
each incoming payment before they can decode the FIPS 203 ciphertext, derive
the symmetric note-encryption key, and decrypt `encCiphertext`. Base
ML-KEM-1024 wallets that do not use PIR remain fully supported at outset via
direct `Kemeleon.DecodeCtxtR` and trial decapsulation over
`vOpaquePayloads[i][0..1658]` from fixed `1,690`-byte opaque payloads. However,
as shielded volume or per-wallet address counts grow, downloading compact
blocks and opaque payloads for every action (`1,838` bytes per action raw)
imposes heavy bandwidth and CPU costs—and recovering a sent note's memo without
leaking interest requires avoiding plain `GetTransaction` fetches.

This ZIP specifies Payment Discovery PIR (`ironwood-discovery-pir/v1`,
`/discovery/v1`), post-key-switch payment-FVK-rooted per-diversifier
ML-KEM-1024 key derivation aligned with [^hybrid-mlkem1024], and offline seed
recovery riding on the fixed
`1,690`-byte Opaque Output Payloads for Ironwood [^opaque-payloads] (Hinoki
Ironwood variant 1 `(4, 1)` `IronwoodJoinSplit`):

* **Trial-decryption-compatible fixed payload layout (`1,690` bytes).**
  Each hybrid payment payload (including self-change) places the Kemeleon § 5.1
  rejection-sampling encoded ML-KEM-1024 ciphertext first, followed by a 32-byte
  tag slot: `encoded_ct(1,658) || tag(32)` (`1,498` B `VectorEncodeR(u)` +
  `160` B `c_2` + `32` B `tag`). Standard scheme `0x00` addresses carry 32
  uniform random bytes for compact scanning and trial decryption, while every
  conforming sender (including non-PIR wallets that only issue scheme `0x00`
  addresses) populates `tag_0` and `tag_c` when paying an opt-in PIR scheme
  `0x01` address [^hybrid-mlkem1024], guaranteeing PIR recipients never miss
  payments. Non-hybrid actions carry `1,690` uniform random bytes (no throwaway
  encapsulation required).
* **Self-contained `1,858`-byte DiscoveryEntry (zero compact blocks, zero GetTransaction).** Each PIR slot packs the `1,690`-byte opaque payload,
  chain coordinates `(height, tx_index, action_index)`, global Ironwood
  commitment-tree position `action_pos`, and the `148`-byte compact action
  prefix (`nullifier || cmx || ephemeral_key || encCiphertext[0..52]`), fitting
  `4` entries per `8,192`-byte row (`7,432` bytes + `760` bytes zero padding).
  Clients perform compact `52`-byte hybrid trial decryption locally and hand
  matched `action_pos` values to `wallet-pir` Enhance PIR (`/enhance/v1/query`,
  `653 B`) to retrieve full notes, memos, and `outCiphertext` privately—with
  zero compact-block scans and zero `GetTransaction` calls.
* **Per-lookup-prefix capped 4k8 bucket-row segments plus lossless public spill.**
  Spans partition entries into exact `n_buckets` power-of-two buckets
  (`1..=64`), admit at most `K = 4` entries per 16-byte `lookup` into primary PIR tables
  (`DISCOVERY_TAG_CAP_PER_SPAN = 4`), search placement seeds `0..64` for
  collision-free packing (`<= 4` entries per row, mean load $\lambda = 0.50$,
  64-seed overflow probability $1.15 \times 10^{-19}$), pack up to `8`
  segments per bucket (`MAX_SEGMENTS = 8`, smallest-seed min-spill
  tie-breaking), and place any excess (5th+ matching 16-byte `lookup` or post-segment-7
  overflow) into a canonical, bounded Public Spill File (`<= 4,416,466 B`)
  served at `GET /discovery/v1/spill/{spill_sha256}` and fetched uniformly by
  every wallet whenever `spill_entries_count > 0`. Every accepted entry is
  always recoverable regardless of tag distribution, and hits, misses, and
  dummy lookups produce identical query transcripts.
* **Payment-FVK-rooted per-diversifier keys, UIVK viewing, and canonical KDF.**
  Assuming Hinoki (PQ Ironwood), derives independent per-diversifier
  ML-KEM-1024 keys from the account's post-key-switch payment full viewing key
  (`raw_fvk -> kem_ivk_root_scope -> kem_seed(scope, j)`, committing to the
  account's Bonsai key [^zip-0274]) rather than the pre-switch viewing key or a
  separate spending-key tree; a legacy pre-switch UFVK alone does not supply
  `raw_fvk`, so watch-only wallets, auditors, and hardware-wallet companion
  apps require the post-key-switch payment FVK (or an explicitly exported
  97-byte hybrid UIVK item for incoming-only viewing). Uses `ZTxIdIrnPaylLeaf` / `ZTxIdIrnPaylList` (fixed `1,690` bytes,
  no length prefix), canonical `ironwood-hybrid-mlkem1024-v1` KDF
  personalizations, and the normative `DISCOVERY_GAP_LIMIT = 10` recovery
  window aligned with ZIP 333 [^zip-0333].
* **Independent of PKI Registry PIR.** Discovery PIR works identically whether
  senders obtain $\underline{\mathsf{ek}}$ from a full-key hybrid address /
  `req-pqek` URI (Phase 1) or from a 79-byte short PQ receiver via PKI Registry
  PIR (Phase 2) [^pki-pir].

This ZIP does not change Zcash consensus rules or the Ironwood circuit.


# Motivation

Post-quantum note confidentiality works at outset without any PIR
infrastructure: a wallet can publish its full encapsulation key in its address
and directly trial-decapsulate every on-chain ML-KEM-1024 ciphertext. Scaling
post-quantum receipt to mobile light wallets and multi-address accounts poses
four design challenges:

1. **Zero compact-block downloads and zero GetTransaction leakage.** Fetching
   `1,690`-byte opaque payloads plus `148`-byte compact actions (`1,838` bytes
   per action) imposes up to `2.10 GB/day` (`1.95 GiB/day`) under ZIP 218
   saturation. Even after a discovery match, calling `GetTransaction` reveals
   which exact transaction belongs to the wallet. Packing `action_pos` and the
   `148`-byte compact prefix directly inside each `1,858`-byte `DiscoveryEntry`
   eliminates both compact-block scanning and `GetTransaction`: wallets hand
   matched `action_pos` values to `wallet-pir` Enhance PIR (`/enhance/v1/query`),
   recover mixed-transaction ids via Transparent Txid Display PIR when needed,
   and resolve spend state/witnesses via Nullifier PIR or recovery-witness PIR
   [^lwp-opaque-payloads].
2. **Bounding per-lookup table occupancy without dropping entries or halting.**
   An unbounded flood against a single 16-byte lookup prefix would exhaust an
   8-segment bucket and halt publication for every wallet. Enforcing a per-lookup
   primary admission cap of `K = 4` inside `4k8` bucket-row segment tables
   (`n_buckets <= 64`, `MAX_SEEDS = 64`, `MAX_SEGMENTS = 8`) paired with a
   lossless, bounded Public Spill File (`<= 4,416,466 B`) fetched uniformly by
   all wallets whenever non-empty guarantees that publication succeeds for
   arbitrary tag distributions without losing a single payment or revealing
   whether a wallet matched a spilled tag.
3. **Adaptive sealing at 25-second block spacing.** Under ZIP 218 [^zip-0218],
   330 Ironwood actions per block can occur every 25 seconds (`3,456`
   blocks/day). Sealing spans at `2,048` indexed actions (mean load `0.50`
   entries/row on a `4,096`-row, `4`-slot table) or `3,456` blocks keeps
   low-traffic overhead to one span per day while splitting cleanly under
   sustained saturation.
4. **Offline and seed-restoring wallets.** Because hybrid note encryption binds
   the ML-KEM shared secret into the note key, `encCiphertext` cannot be
   decrypted without `encoded_ct`. Deterministic FVK-rooted key derivation plus archival
   `"final"` Discovery PIR spans (or direct ML-KEM trial decapsulation over an
   archival full node) guarantee complete seed recovery.


# Threat Model

## Adversaries

* A *curious or malicious discovery query host* observes all incoming PIR
  requests, setup fetches, timing, and client IP addresses, and may attempt to
  withhold spans, replay stale maps, serve tampered rows, or induce retries.
* A *passive chain observer* archives every on-chain transaction, any public
  `ZKR1` encapsulation key from [^pki-pir], and every fixed `1,690`-byte
  opaque payload, and may hold a future cryptographically relevant quantum
  computer (CRQC) capable of breaking Pallas discrete logarithms.
* A *spam or targeted-collision adversary* pays transaction fees to flood one
  discovery tag or random tags with Variant 1 `(4, 1)` outputs to force bucket
  segmentation or increase span count.
* A *network reorg or copy-paste adversary* triggers reorganizations up to node
  finality depth or copies a valid `vOpaquePayloads[i]` entry into an unrelated
  transaction action.

## What this protocol guarantees

* **Private single-server retrieval:** Under the security of the native P8
  `reinspiring` PIR scheme, a query host cannot determine which of the 4,096
  rows in a `(bucket, segment)` table a client queried.
* **Uniform hit/miss transcripts with bounded uniform spill fetch:** Every
  client scans all segments in its bucket (issuing one query per segment and
  sending dummy lookups to preserve equal query counts when desired). Whenever
  a span has `spill_entries_count > 0`, every wallet fetches the canonical
  public spill file uniformly regardless of its watched tags, so hits, misses,
  and duplicate-tag floods reveal no recipient-dependent round-trip.
* **Zero GetTransaction metadata leak on matches:** Matching entries already
  contain `action_pos`, `nullifier`, `cmx`, `ephemeral_key`, and
  `encCiphertext[0..52]`. Full note/memo/outCiphertext recovery proceeds via
  `wallet-pir` Enhance PIR (`/enhance/v1/query`, `653 B`), never raw
  `GetTransaction`.
* **Cross-span unlinkability:** Mixing `epoch_id` into the placement hash
  ensures that polling the same 16-byte `lookup` across different spans maps to unrelated
  buckets and row indices.
* **Deterministic cross-publisher agreement:** Independent publishers following
  canonical Zcash blocks derive byte-identical segment tables, `running_hash`
  commitments, and `session_id` values with zero coordination.

## What this protocol does not guarantee

* **Network-layer anonymity:** A query host observes client IP addresses, query
  counts, timing, and which span/segment IDs a client polls. Wallets SHOULD
  use Tor or an equivalent anonymizing transport and SHOULD batch/pad polling
  schedules.
* **Protection against an adversary holding the recipient's full public
  address:** Anyone who obtains the complete receiver
  $(\underline{\mathsf{d}}, \underline{\mathsf{pk\_d}}, \underline{\mathsf{D}})$
  can compute `tag_0` and observe first-contact actions directed to that
  address. Subsequent payments using bilateral `tag_c` ($c \ge 1$) are
  unlinkable to third parties.
* **Availability if all archival copies of vOpaquePayloads are pruned:** If
  every full node and archival Discovery PIR host discards historical
  `vOpaquePayloads` data, wallets that were offline throughout that window
  cannot recover the affected `encoded_ct` from the chain alone.


# Privacy Implications

## First-contact tag binding

Because encapsulation keys $\underline{\mathsf{ek}}$ may be published on-chain
by [^pki-pir], deriving a first-contact tag solely from
$\underline{\mathsf{ek}}$ or $\underline{\mathsf{D}}$ would allow passive
observers to link first-contact payments to registrations. Binding the
off-chain Ironwood receiver $(\underline{\mathsf{d}}, \underline{\mathsf{pk\_d}})$
into `tag_0` prevents chain observers who lack the recipient's out-of-band
address from computing `tag_0`.

## Fixed-length bundles and Kemeleon § 5.1 uniform payloads

Under [^opaque-payloads] and [^hybrid-mlkem1024], every Variant 1 `(4, 1)`
`IronwoodJoinSplit` output carries a fixed `1,690`-byte opaque payload with no
bundle-level length prefix (unpaired spends, such as inputs `2..9` of a `10×2`
`KeySwitch10x2` JoinSplit, emit no outputs or payloads). Because raw FIPS 203 ML-KEM-1024 ciphertexts (`1,568` B) are
statistically distinguishable from uniform random bytes due to compression
modulo $q = 3{,}329$, hybrid outputs encode their ciphertext with Kemeleon
§ 5.1 rejection sampling (`Kemeleon.EncodeCtxtR`, `1,658` B [^kemeleon-02]),
making genuine hybrid ciphertexts computationally indistinguishable from uniform
bytes under Module-LWE. Non-hybrid outputs (classical ECDH-only payments,
padding, and zero-value dummies) therefore carry `1,690` fresh CSPRNG uniform
random bytes, requiring no throwaway ML-KEM encapsulation and no reserved
prefix or tag values.

## Prefix-free uniform payloads, opt-in tags, and shared anonymity set

Aligned with [^opaque-payloads] and [^hybrid-mlkem1024], every hybrid payment
payload—including self-change—carries no cleartext magic prefix and consists
solely of `encoded_ct(1,658) || tag(32)`. Receivers opt into Discovery PIR by
issuing typecode `0x05` scheme `0x01` addresses (or short PKI-PIR receivers),
while standard scheme `0x00` addresses carry 32 random bytes. Requiring every
conforming sender (including non-PIR wallets that only issue scheme `0x00`
addresses) to populate `tag_0` and `tag_c` for scheme `0x01` receivers ensures
PIR recipients never miss payments. Placing `encoded_ct` at byte offset `0`
lets non-PIR wallets decode and trial-decapsulate `vOpaquePayloads[i][0..1658]`
directly. Under the `+4` additional logical-action payload fee per output of
[^opaque-payloads] ($\lceil 1690 / 500 \rceil = 4$, `5` marginal LA/output),
PIR and non-PIR
payments share one exact `1,690`-byte anonymity set. Optional `ZKR1` key
registrations use `"ZKR1"(4) || ek(1,568) || 0x00^118` [^pki-pir] inside the
same fixed `1,690`-byte slot; discovery indexers carry all Variant 1
`1,690`-byte outputs uniformly without skipping `"ZKR1"` prefixes or all-zero
tags, avoiding any sender-side value reservations.

## Scope-salted placement and duplicate-tag preservation

Because `epoch_id` enters `zcash/ironwood/discovery/v1/place\0`, a repeated
16-byte `lookup` (such as a public donation address `tag_0[0..16]`) maps to unrelated buckets
and rows in each span, preventing bucket-correlation across spans. All
duplicate-tag entries are preserved in strictly non-decreasing
`(height, tx_index, action_index)` order so zero legitimate payments are
silently overwritten.


# Requirements

1. **Deterministic payment-FVK-rooted derivation and UIVK viewing:** A wallet
   restored from its seed phrase, post-key-switch payment FVK, or hybrid UIVK
   and network identifier MUST regenerate the exact same per-diversifier
   ML-KEM-1024 keypairs, outgoing viewing keys (for seed or payment FVK), and
   discovery tags (a legacy pre-switch UFVK alone does not supply the payment
   FVK).
2. **Trial-decryption compatibility at outset:** Placing the `1,658`-byte
   Kemeleon § 5.1 encoded ciphertext at bytes `0..1658` MUST allow non-PIR
   wallets to decode and trial-decapsulate fixed `1,690`-byte payloads
   directly, while requiring all conforming senders to populate 32-byte
   discovery tags (`tag_0` and `tag_c`) for opt-in PIR receivers (scheme
   `0x01`) guarantees PIR discovery regardless of sender type.
3. **Self-contained entries:** Every `1,858`-byte `DiscoveryEntry` MUST carry
   `action_pos`, `nullifier`, `cmx`, `ephemeral_key`, and
   `encCiphertext[0..52]` so wallets execute zero compact-block scans and zero
   `GetTransaction` calls on matches.
4. **Lossless bounded bucket-row plus spill placement:** Publishers MUST place
   every valid entry into deterministic `4k8` bucket-row segment tables
   (`K = 4` per 16-byte `lookup` in primary tables, `MAX_BUCKETS = 64`, `MAX_SEEDS = 64`,
   `MAX_SEGMENTS = 8`) or the span's canonical Public Spill File
   (`<= 4,416,466 B`), preserving `entries_count == pir_entries_count + spill_entries_count`
   so publication never drops an entry or halts on adversarial tag distributions.
5. **Fail-closed untrusted I/O:** Publishers and clients MUST bound HTTP
   response sizes, verify `X-Map-Sha256`, `public_sha256`, strict `0x00` PIR
   row padding, canonical `(bucket, segment)` contiguity, and trusted chain
   freshness without panicking.
6. **Canonical ironwood-hybrid-mlkem1024-v1 KDF:** Note-key and
   outgoing-cipher-key derivation MUST bind `ZTxIdIrnPaylLeaf` (`leaf_hash`)
   and `context_hash` using the exact `ironwood-hybrid-mlkem1024-v1`
   personalizations.


# Non-requirements

* Replacing classical Ironwood note commitments, nullifiers, or zero-knowledge
  circuits.
* Requiring PKI Registry PIR [^pki-pir] or Discovery PIR to send or receive
  base ML-KEM-1024 payments (specified in [^hybrid-mlkem1024]).
* Providing consensus-enforced archival storage of `vOpaquePayloads` across
  pruned full nodes.
* Providing a multi-server PIR protocol or hiding which span IDs a wallet polls.


# Specification

## Deterministic payment-FVK-rooted per-diversifier ML-KEM-1024 key derivation

Assuming Hinoki (PQ Ironwood) and matching [^hybrid-mlkem1024] and [^pki-pir],
wallets derive independent per-diversifier ML-KEM-1024 key pairs from the
account's 96-byte post-key-switch payment full viewing key
$\underline{\mathsf{raw\_fvk}} = \mathsf{ak} \mathbin{\|} \mathsf{nk} \mathbin{\|} \mathsf{rivk}$
[^protocol-orchard-fvk] (which commits to the account's Bonsai key [^zip-0274]
as defined by the NU9 accounts and key-switch specification, e.g.
`SpendingKeys::payment_viewing_key` in `zakura-client-backend` [^hybrid-delivery];
neither the pre-switch viewing key nor a separate spending-key tree
is used). Because `raw_fvk` commits to the account's Bonsai key, a legacy
(pre-switch) UFVK alone does NOT supply it: auditors, watch-only wallets, and
hardware-wallet companion apps MUST be provisioned with the post-key-switch
payment FVK to obtain full incoming and outgoing visibility.

For `scope` $\in \{\mathtt{0x00}\;\text{(external)},\; \mathtt{0x01}\;\text{(internal)}\}$
and 88-bit ZIP 32 diversifier index $j \in \{0, \dots, 2^{88} - 1\}$ (encoded
as the 11-byte little-endian integer $\mathsf{I2LEOSP}_{88}(j)$; a 32-bit index
embeds with seven trailing `0x00` bytes):

$$\underline{\mathsf{kem\_ivk\_root}}_{\mathsf{scope}} = \mathsf{BLAKE2b\text{-}256}(\text{"ZcashIwKemRoot\_\_"},\; \mathtt{0x01} \mathbin{\|} \mathsf{scope} \mathbin{\|} \underline{\mathsf{raw\_fvk}})$$

$$\underline{\mathsf{kem\_seed}}(\mathsf{scope}, j) = \mathsf{BLAKE2b\text{-}512}(\text{"ZcashIwDivKemSd\_"},\; \underline{\mathsf{kem\_ivk\_root}}_{\mathsf{scope}} \mathbin{\|} \mathsf{I2LEOSP}_{88}(j))$$

Pass `d = kem_seed[0..32]` and `z = kem_seed[32..64]` to FIPS 203
`ML-KEM.KeyGen_internal(d, z)` [^fips-203] to obtain
$(\underline{\mathsf{ek}}_{\mathsf{scope}, j}, \underline{\mathsf{dk}}_{\mathsf{scope}, j})$
(`ek = 1,568` bytes). Wallets MUST NOT persist raw random ML-KEM keypairs
without payment-FVK-rooted derivation for any seed-recoverable address.

For incoming-only viewing via ZIP 316 UIVK [^zip-0316], wallets explicitly
export the 97-byte hybrid Ironwood IVK item
`scheme || dk_ext || ivk_ext || kem_ivk_root_0` derived from the post-key-switch payment
FVK [^hybrid-mlkem1024] (ordinary legacy UFVK-to-UIVK conversion does not
produce it). A UIVK holder derives every external receiver
$(\underline{\mathsf{d}}_{0, j}, \underline{\mathsf{pk\_d}}_{0, j}, \underline{\mathsf{ek}}_{0, j})$,
its matching $\underline{\mathsf{dk}}_{0, j}$, and its `tag_0` for Discovery
PIR without learning `nk`, `ovk`, `ovk_internal`, `kem_ivk_root_1`, or
`change_tag_key`. Outgoing recovery uses the scoped Ironwood outgoing viewing
keys `ovk` (external) and `ovk_internal` (internal) derived from the
post-key-switch payment FVK `raw_fvk` as for any Orchard FVK [^zip-0032] (never
from the pre-switch viewing key).

## On-chain opaque payload encoding (fixed `1,690` bytes)

Discovery-enabled payment outputs ride in the NU9 Hinoki Ironwood Variant 1
`(4, 1)` `IronwoodJoinSplit` opaque payload vector `vOpaquePayloads`
[^opaque-payloads] (fixed `1,690` bytes per JoinSplit output in
JoinSplit-then-output order, no bundle-level length prefix, `ZTxIdIrnPaylLeaf`
/ `ZTxIdIrnPaylList` digest commitments without a list length prefix; unpaired
spends such as inputs `2..9` of a `10×2` `KeySwitch10x2` JoinSplit emit no
outputs or payloads)
with no cleartext type prefix:

| Offset | Field | Length (bytes) | Encoding |
| --- | --- | ---: | --- |
| `0..1498` | `r` | 1,498 | Kemeleon § 5.1 `VectorEncodeR(u, 4)` (11,981-bit big-endian integer, top 3 bits of byte `0` randomized) [^kemeleon-02] |
| `1498..1658` | `c_2` | 160 | `ByteEncode_5(Compress_5(v))` (256 5-bit coefficients, $1/105$ rejection on zeros) |
| `1658..1690` | `tag` | 32 | 256-bit tag slot (`DiscoveryTag` for scheme `0x01` / change; 32 random bytes for scheme `0x00`) |
| **Total** | | **1,690** | Fixed JoinSplit output `vOpaquePayloads[i]` length (`1,658` B encoded ciphertext + `32` B tag) |

Every discovery publisher tracks each block's starting global Ironwood
commitment-tree size `trees.ironwood.size` and advances `action_pos` (the
global JoinSplit/output commitment-tree position) across
coinbase (skipped for indexing while advancing `action_pos`), Variant 0
`(4, 0)` Actions, Variant 1 `(4, 1)` `IronwoodJoinSplit` outputs (in
JoinSplit-then-output order, with unpaired spends emitting no outputs or
payloads), and any unknown future `bundleVariant` bundles (skipped while
advancing `action_pos` rather than stalling block ingestion) in strict
`(tx_index, action_index)` order, where `action_index` is the zero-based
JoinSplit output position within the bundle. For Variant 1 `(4, 1)` wire
framing (`n * 1,690` bytes for `n` total JoinSplit outputs with no length
prefix), publishers and Enhance-compatible readers validate outer ZIP 248 maps,
and recompute the Variant 1 `txid` commitment
using `ZTxIdIrnPaylLeaf`, `ZTxIdIrnPaylList`, and `ZTxIdIrnJSpl_Hsh`
[^opaque-payloads]. For each non-coinbase Variant 1 JoinSplit output:

1. Reject any Variant 1 bundle whose remaining payload bytes do not equal
   `n * 1,690` bytes (`1,690` bytes per output).
2. Extract `encoded_kem_ct` (`0..1658`), `tag` (`1658..1690`),
   `(height, tx_index, action_index)`, global `action_pos`, paired JoinSplit
   input `nullifier` (restarting at `0` per JoinSplit), `cmx`,
   `ephemeral_key`, and `encCiphertext[0..52]` into a `1,858`-byte
   `DiscoveryEntry`.

**Sender Kemeleon § 5.1 retry rule.** Every conforming sender constructing a
hybrid payment MUST populate `payload[1658..1690]` according to the receiver's
typecode `0x05` delivery scheme in [^hybrid-mlkem1024] (`tag_0` / `tag_c` for
scheme `0x01`, `change_tag_k` for PIR self-change, 32 uniform random bytes for
scheme `0x00`) and run the Kemeleon § 5.1 encapsulation retry loop specified in
[^hybrid-mlkem1024] (per-attempt encoding success probability $\approx 0.57$;
expected `1.75` attempts; sanity cap `64` attempts). On any
`Kemeleon.EncodeCtxtR` rejection, the sender MUST discard the candidate and
re-encapsulate with fresh CSPRNG randomness before writing the opaque payload.
Non-hybrid actions carry `1,690` unfiltered uniform random bytes.

## Discovery tag derivation

Discovery tags (`tag_0`, `channel_secret`, `tag_c`, and `change_tag_k`) are
normatively defined in [^hybrid-mlkem1024] and summarized here for PIR table
placement and lookup:

### First-contact tag (`tag_0`)

For the initial payment to a recipient's PIR-enabled receiver (scheme `0x01` or
short PKI-PIR receiver)
$(\underline{\mathsf{d}}, \underline{\mathsf{pk\_d}}, \underline{\mathsf{D}})$:

$$\mathsf{tag}_0 = \mathsf{BLAKE2b\text{-}256}(\text{"ZakuraIwDiscTag1"},\; \text{"zcash/ironwood/discovery/v1/first-contact\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}} \mathbin{\|} \underline{\mathsf{d}} \mathbin{\|} \underline{\mathsf{pk\_d}} \mathbin{\|} \underline{\mathsf{D}})$$

### Bilateral follow-up channel tag (`tag_c`)

From the first-contact 32-byte hybrid $\underline{\mathsf{note\_key}}$ (learned on decryption or
recovered via `ovk`), derive $\underline{\mathsf{channel\_secret}} = \mathsf{BLAKE2b\text{-}256}(\text{"ZakuraIwChanSec1"},\; \underline{\mathsf{note\_key}})$.
Stateful senders paying a scheme `0x01` receiver MUST advance monotonic counter
$c \ge 1$ on subsequent payments along that channel [^hybrid-mlkem1024]:

$$\begin{aligned}
\mathsf{lookup}_c &= \mathsf{BLAKE2b\text{-}256}(\text{"ZakuraIwDiscTag1"},\; \text{"zcash/ironwood/discovery/v1/channel\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}} \mathbin{\|} \underline{\mathsf{channel\_secret}} \mathbin{\|} c_{\text{u64 LE}})[0..16] \\
\mathsf{bind}_c &= \mathsf{BLAKE2b\text{-}256}(\text{"ZakuraIwDiscTag1"},\; \text{"zcash/ironwood/discovery/v1/channel-bind\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}} \mathbin{\|} \underline{\mathsf{channel\_secret}} \mathbin{\|} c_{\text{u64 LE}} \mathbin{\|} \underline{\mathsf{cmx}})[0..16] \\
\mathsf{tag}_c &= \mathsf{lookup}_c \mathbin{\|} \mathsf{bind}_c
\end{aligned}$$

### Private self-change tag (`change_tag`)

PIR-enabled wallets MUST tag hybrid self-change outputs with `change_tag_k` so
that PIR wallets (and watch-only full-viewing-key wallets) discover change via
PIR (non-PIR wallets MAY emit `change_tag_k` or 32 uniform random bytes per [^hybrid-mlkem1024]). Wallets derive a
dedicated change-tag key from the internal KEM incoming root
$\underline{\mathsf{kem\_ivk\_root}}_{1}$ (accessible to post-switch
payment-FVK holders, but NOT to external-only UIVK or legacy pre-switch UFVK
holders) using personalization `"ZcashIwChgTagKy_"`:

$$\underline{\mathsf{change\_tag\_key}} = \mathsf{BLAKE2b\text{-}256}(\text{"ZcashIwChgTagKy\_"},\; \underline{\mathsf{kem\_ivk\_root}}_{1})$$

and assign monotonic counter $k \ge 0$ to each self-change output:

$$\begin{aligned}
\mathsf{change\_lookup}_k &= \mathsf{BLAKE2b\text{-}256}(\text{"ZakuraIwDiscTag1"},\; \text{"zcash/ironwood/discovery/v1/change\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}} \mathbin{\|} \underline{\mathsf{change\_tag\_key}} \mathbin{\|} k_{\text{u64 LE}})[0..16] \\
\mathsf{change\_bind}_k &= \mathsf{BLAKE2b\text{-}256}(\text{"ZakuraIwDiscTag1"},\; \text{"zcash/ironwood/discovery/v1/change-bind\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}} \mathbin{\|} \underline{\mathsf{change\_tag\_key}} \mathbin{\|} k_{\text{u64 LE}} \mathbin{\|} \underline{\mathsf{cmx}})[0..16] \\
\mathsf{change\_tag}_k &= \mathsf{change\_lookup}_k \mathbin{\|} \mathsf{change\_bind}_k
\end{aligned}$$

During seed or post-switch payment-FVK restoration, wallets MUST scan
`change_lookup_k` sequentially (verifying full `change_tag_k` against `entry.cmx`)
with the normative gap window `DISCOVERY_GAP_LIMIT = 10` consecutive unused
counters (matching ZIP 333's external window $W_{\text{external}} = 10$
[^zip-0333]), advancing the window whenever a match authenticates under the
wallet's own keys.

## Adaptive count-or-day span sealing and reorganizations

A discovery publisher partitions canonical blocks from `activation_height`
onward into contiguous, non-overlapping adaptive spans indexed by zero-based
`epoch_id`:

| Parameter | Value | Meaning |
| --- | ---: | --- |
| `DISCOVERY_SPAN_ENTRIES_TARGET` | `2,048` | Indexed discovery actions sealing a span ($\lambda = 0.50$ over 4,096 rows) |
| `DISCOVERY_SPAN_BLOCKS_MAX` | `3,456` | Maximum blocks per span (1 day at 25 s spacing) |
| `DISCOVERY_SPAN_ENTRIES_HARD_MAX` | `2,377` | Hard cap (`2,048 + 330 - 1` actions in closing block) |
| `DISCOVERY_MAX_BUCKETS` | `64` | Maximum power-of-two buckets per span |
| `DISCOVERY_MAX_SEEDS` | `64` | Placement seeds searched per scope / segment (`0..64`) |
| `DISCOVERY_MAX_SEGMENTS` | `8` | Maximum segments per bucket before spilling to public spill file |
| `DISCOVERY_LOOKUP_BYTES` | `16` | Leading predictable lookup prefix (`tag[0..16]`) used for PIR placement and matching |
| `DISCOVERY_TAG_CAP_PER_SPAN` | `4` | Per-16-byte-`lookup` primary PIR table admission cap (`K = 4`) |
| `DISCOVERY_SPILL_BYTES_MAX` | `4,416,466` | Upper bound on one span's public spill file (`2,377 * 1,858 B`) |
| `DISCOVERY_GAP_LIMIT` | `10` | Normative consecutive unused address / `change_tag_k` restoration window (aligned with ZIP 333 $W_{\text{external}} = 10$) |
| `FINALITY_DEPTH_BLOCKS` | `1,000` | Finality depth matching node rollback ceiling |

### Deterministic close-after-ingest rule

Blocks are NEVER split across two spans:

1. Block `height = activation_height` opens span `epoch_id = 0` with
   `closed = false`.
2. Each subsequent block either opens `epoch_id + 1` (if the previous span is
   closed) or extends `end_height = h`.
3. After ingesting all valid discovery actions of block `h`, set
   `closed = true` iff `entries_count >= 2,048` or
   (`entries_count > 0` and `(h - start_height + 1) >= 3,456`). Empty spans do
   NOT seal on the 1-day (`3,456`-block) timer, preventing idle chains from
   accumulating empty span descriptors indefinitely.

### Span lifecycle states

Every span descriptor's state is a pure function of
`(start_height, end_height, entries_count, anchor_height)`:

* `"open"`: unsealed (`entries_count < 2,048` and length `< 3,456`); MUST be
  the last span with `end_height == anchor_height`.
* `"closed"`: sealed and `end_height + 1,000 > anchor_height`.
* `"final"`: sealed and `end_height + 1,000 <= anchor_height` (immutable
  forever).

### Sequential commitment and reorg recovery

The publisher maintains a sequential commitment over every accepted
`1,858`-byte `DiscoveryEntry` in canonical chain order:

$$\underline{\mathsf{H}}_0 = 0^{32}, \qquad \underline{\mathsf{H}}_{k+1} = \mathsf{SHA\text{-}256}(\text{"zcash/ironwood/discovery/v1/hash\textbackslash0"} \mathbin{\|} \underline{\mathsf{H}}_k \mathbin{\|} \mathsf{encode}(\mathsf{entry}_k))$$

A fixed 1,001-slot finality ring buffer indexed by `height mod 1001` enables
exact rollback and replay for reorganizations up to `FINALITY_DEPTH_BLOCKS`
while keeping `discovery_catching_up = true` (HTTP `503` on `/discovery/v1/*`
only, independent of `registry_catching_up` on `/registry/v1/*`) until replay
completes and all segment tables for `anchor_height = tip - 2` (3 inclusive
confirmations) are prepared. If a reorganization rolls back past
`activation_height`, the publisher resets to its pre-activation state cleanly.

Publishers and query hosts grow the span list dynamically (with no fixed
span-count cap) using a Head + Chunks map layout (`256` descriptors per chunk)
and maintain a bounded LRU cache of prepared segment tables with off-lock
preprocessing. Multi-year span compaction into a cold v2 archive tier is noted
as future work outside this specification.

## `DiscoveryEntry` and `4k8` bucket-row segment tables

Each segment table uses the native P8 `reinspiring` `4k8` geometry:
`4,096` rows of `8,192` bytes (`33,554,432` bytes raw, `~160.17 MiB` prepared).

### `DiscoveryEntry` layout (1,858 bytes)

| Offset | Field | Length (bytes) | Encoding |
| --- | --- | ---: | --- |
| `0..1658` | `encoded_kem_ciphertext` | 1,658 | Kemeleon § 5.1 encoded ML-KEM-1024 ciphertext (`1,498` B `r` + `160` B `c_2`) [^kemeleon-02] |
| `1658..1690` | `tag` | 32 | 256-bit `DiscoveryTag` (or 32 random bytes for scheme `0x00` / dummy outputs) |
| `1690..1694` | `height` | 4 | `u32` LE block height |
| `1694..1698` | `tx_index` | 4 | `u32` LE non-coinbase transaction index |
| `1698..1702` | `action_index` | 4 | `u32` LE Ironwood JoinSplit output index in bundle (JoinSplit-then-output order) |
| `1702..1710` | `action_pos` | 8 | `u64` LE global Ironwood note commitment-tree output position |
| `1710..1742` | `nullifier` | 32 | Paired JoinSplit input nullifier (restarting at `0` per JoinSplit) |
| `1742..1774` | `cmx` | 32 | Extracted note commitment |
| `1774..1806` | `ephemeral_key` | 32 | Ephemeral public key `ephemeralKey` |
| `1806..1858` | `enc_ciphertext_prefix` | 52 | Compact `encCiphertext[0..52]` prefix |
| **Total** | | **1,858** | Fixed slot size |

Each `8,192`-byte row holds up to **4** contiguous entries
(`4 * 1,858 = 7,432` bytes), followed by **760** bytes of mandatory `0x00`
padding (`7,432..8,192`). An unoccupied slot is all-zero (`0x00^1858`), which
cannot collide with any indexed entry because every indexed entry has
`height >= activation_height > 0`. Clients MUST reject any decrypted row with
non-zero padding bytes or gaps between occupied slots.

### Scope-salted bucket-row placement

For a span with `entries_count` valid entries (in canonical
`(height, tx_index, action_index)` order):

1. If `entries_count == 0`, publish `n_buckets = 1`, `scope_seed = 0`,
   `pir_entries_count = 0`, `spill_entries_count = 0`,
   `spill_sha256 = SHA-256("")`, and `tables = []`.
2. Enforce `entries_count <= DISCOVERY_SPAN_ENTRIES_HARD_MAX (2,377)`.
3. **Per-lookup admission cap (`K = 4`).** Admit the first `4` entries per
   16-byte `lookup = entry.tag[0..16]` into primary PIR placement; route the 5th
   and subsequent entries for that `lookup` to the canonical Public Spill File.
4. Choose `n_buckets` as the exact smallest power of two in `1..=64` such that
   `ceil(entries_count / 2,048) <= n_buckets` (`discovery_n_buckets_for(entries_count)`).
   Clients and verifiers MUST reject any descriptor whose `n_buckets` does not
   equal this exact value.
5. Define the placement hash:
   $$\mathsf{h}(\mathsf{seed}, \mathsf{lookup}) = \mathsf{SHA\text{-}256}(\text{"zcash/ironwood/discovery/v1/place\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}} \mathbin{\|} \mathsf{epoch\_id}_{\text{LE}} \mathbin{\|} \mathsf{seed}_{\text{LE}} \mathbin{\|} \mathsf{lookup})$$
   $$\mathsf{bucket} = \mathsf{u32\_LE}(h[4..8]) \bmod \mathsf{n\_buckets}, \qquad \mathsf{row} = \mathsf{u32\_LE}(h[0..4]) \bmod 4096$$
6. Search `seed` in `0..64` (smallest seed wins) for a placement of all
   primary entries where every `(bucket, row)` holds at most `4` entries. If
   found, set `scope_seed = seed` and emit one segment (`segment = 0, seed`)
   per bucket `0..n_buckets`.
7. Otherwise fix `scope_seed = 0`, partition primary entries into buckets
   under seed `0`, and inside each bucket pack up to `DISCOVERY_MAX_SEGMENTS = 8`
   segments:
   * Segment `0` uses fixed seed `0`.
   * Spill segments `1..=7` pick the smallest `seed in 0..64` that fits all
     remaining entries, or else the smallest `seed` minimizing leftover spill
     count.
   * Any entries still remaining after segment `7` move to the Public Spill
     File (never halting publication).
8. Sort all spilled entries canonically by `(tag, height, tx_index, action_index)`,
   encode contiguous `1,858`-byte `DiscoveryEntry` records (at most
   `4,416,466` bytes), and compute `spill_sha256` (`SHA-256("")` when empty).
   Enforce `entries_count == pir_entries_count + spill_entries_count`.

### Native P8 deterministic seeds and profile

Production maps report `profile = "reinspiring-two-mask-p8-g27x1-m22-dq28-r10-v1"`.
Test-only mock engines report `"mock-insecure-test-p8-v1"` and MUST be rejected
by production clients and query hosts. For the production native P8 profile,
data-independent seeds are derived as:

$$\mathsf{seed}(\mathsf{purpose}) = \mathsf{SHA\text{-}256}(\text{"zcash/ironwood/discovery/v1/native-p8\textbackslash0"} \mathbin{\|} \text{"ironwood-discovery-pir/v1\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}} \mathbin{\|} \mathsf{purpose})$$

with `purpose` equal to `"query-masks"` or `"packing-setup"`.

### Content-addressed segment `session_id`

Each `(bucket, segment)` table has a deterministic content-addressed identifier:

$$\mathsf{session\_id} = \mathsf{SHA\text{-}256}(\text{"zcash/ironwood/discovery/v1/session\textbackslash0"} \mathbin{\|} \text{"ironwood-discovery-pir/v1\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}} \mathbin{\|} \mathsf{epoch\_id}_{\text{LE}} \mathbin{\|} \mathsf{bucket}_{\text{LE}} \mathbin{\|} \mathsf{segment}_{\text{LE}} \mathbin{\|} \mathsf{seed}_{\text{LE}} \mathbin{\|} \underline{\mathsf{rows\_sha256}} \mathbin{\|} \underline{\mathsf{public\_sha256}})$$

## HTTP wire protocol (`/discovery/v1`)

Query hosts retain a static 2-slot publication ring (`[active, previous]`) and
MUST return HTTP `503 Service Unavailable` on `/discovery/v1/*` before the
first Discovery publication or while `discovery_catching_up` is set (leaving
`/registry/v1/*` unaffected).

### `GET /discovery/v1/map`

Uses a Head + Chunks representation (`MAP_CHUNK_DESCRIPTORS_MAX = 256` span
descriptors per chunk) so the map head stays bounded as spans accumulate.
Returns canonical compact JSON (`Cache-Control: no-store`,
`X-Map-Sha256: <64-char lowercase hex>`) with keys emitted in the exact order:

* `protocol`: `"ironwood-discovery-pir/v1"`
* `profile`: `"reinspiring-two-mask-p8-g27x1-m22-dq28-r10-v1"` (or
  `"mock-insecure-test-p8-v1"` in non-production tests only)
* `genesis_hash`, `activation_height`, `span_blocks_max` (`3456`),
  `span_entries_target` (`2048`)
* `anchor_height`, `anchor_hash`, `total_entries_count` (`u64`), `running_hash`
* `chunk_size` (`256`), `chunks_count`, `chunk_sha256s` (ordered by
  `chunk_id = 0, 1, ...`), `tail_chunk_id` (`u32` or `null`)
* `epochs`: inline array of span descriptors for the tail chunk (at most `256`
  entries, empty iff `chunks_count == 0`). Each descriptor emits keys in the
  exact order: `epoch_id`, `start_height`, `end_height`, `entries_count`,
  `pir_entries_count`, `spill_entries_count`, `spill_sha256`, `state`,
  `n_buckets`, `scope_seed`, and `tables` (sorted strictly by contiguous
  `(bucket, segment)`, each containing `bucket`, `segment`, `seed`,
  `entries_count`, `rows_sha256`, `public_sha256`, and `session_id`).

### `GET /discovery/v1/map/chunks/{chunk_id}`

Accepts a canonical unsigned decimal `chunk_id` (HTTP `400` otherwise) and
returns compact canonical JSON with keys in the exact order `protocol`,
`genesis_hash`, `chunk_id`, `chunk_size` (`256`), and `epochs` (up to `256`
contiguous span descriptors). Returns
`Cache-Control: public, max-age=31536000, immutable` when every span in the
chunk is `"final"`, or `Cache-Control: no-store` otherwise. Returns HTTP `404`
if `chunk_id >= chunks_count`, or HTTP `503` while `discovery_catching_up` is
set. Clients MUST verify the SHA-256 against `chunk_sha256s[chunk_id]`.

### `GET /discovery/v1/spill/{spill_sha256}`

Accepts a 64-character lowercase hex `spill_sha256` (HTTP `400` otherwise) and
returns the exact `spill_entries_count * 1,858`-byte canonical Public Spill
File (`application/octet-stream`, `Cache-Control: public, max-age=31536000, immutable`),
HTTP `409 Conflict` if unknown or evicted from the `[active, previous]` ring,
or HTTP `503` while `discovery_catching_up` is set.

### `GET /discovery/v1/setup/{session_id}`

Returns the exact `45,056`-byte native P8 public setup for `session_id`
(`Cache-Control: public, max-age=31536000, immutable`), HTTP `400` on invalid
hex, HTTP `409 Conflict` if unknown/evicted, or HTTP `503` while
`discovery_catching_up` is set.

### `POST /discovery/v1/query/{session_id}`

Accepts an exact `28,212`-byte `application/octet-stream` body
(`"ZDQ1"(4) || session_id(32) || nonce(16) || p8_query(28,160)`). Returns HTTP
`200 OK` with an exact `10,292`-byte reply echoing the 52-byte header followed
by the `10,240`-byte encrypted reply, HTTP `409` for evicted `session_id`, HTTP
`400`/`413` for malformed framing, HTTP `429` under overload, or HTTP `503`
while `discovery_catching_up` is set.

## Client scanning, Enhance PIR handoff, and canonical hybrid KDF

Given watched tags and an independently trusted chain view
$(h_{\text{tip}}, \underline{\mathsf{anchor\_hash}})$:

1. **Map and freshness verification.** Fetch `GET /discovery/v1/map` (bounded
   at `4 MiB`). Verify `X-Map-Sha256`, `profile == "reinspiring-two-mask-p8-g27x1-m22-dq28-r10-v1"`
   (rejecting test-only profiles), canonical compact JSON round-trip, span
   contiguity, exact `n_buckets == discovery_n_buckets_for(entries_count)`,
   `entries_count == pir_entries_count + spill_entries_count`,
   `(bucket, segment)` contiguity, `session_id` derivations, `genesis_hash`,
   `anchor_hash`, and freshness (`anchor_height` within one tick lag of
   `tip - 2`). Fetch any needed older chunks from
   `GET /discovery/v1/map/chunks/{chunk_id}` and verify against
   `chunk_sha256s`.
2. **Bucket-row segment queries and uniform spill fetch.** For each unscanned
   non-empty span and each watched 16-byte `lookup`, compute `bucket` using `scope_seed`
   and `n_buckets`. For every segment in that bucket, compute `row_index` using
   that segment's `seed`, fetch/verify the `45,056`-byte public setup, send one
   `POST /discovery/v1/query/{session_id}`, verify strict `0x00` row padding
   (`760` trailing bytes), and collect candidate entries with `entry.tag[0..16] == lookup`.
   Whenever `spill_entries_count > 0`, wallets MUST uniformly fetch
   `GET /discovery/v1/spill/{spill_sha256}` (bounded at `4,416,466 B`), verify
   its exact byte length, SHA-256, canonical sort order, and height bounds
   `[start_height, end_height]`, and collect candidates with `entry.tag[0..16] == lookup`. Wallets
   send dummy bucket lookups when padding query counts across spans or clients.
3. **Local compact 52-byte trial decryption (zero compact blocks).** For
   each candidate `DiscoveryEntry`, verify full 32-byte `entry.tag` in constant time
   using `entry.cmx` (bytes `1742..1774`) before decapsulation; for verified entries, decode
   `c = Kemeleon.DecodeCtxtR(entry.encoded_kem_ciphertext)` (`0..1658`) per
   [^kemeleon-02], decapsulate `c` with the per-diversifier
   $\underline{\mathsf{dk}}_{\mathsf{scope}, j}$ bound to the matched tag,
   compute the classical note key `native_key` from `(ivk, ephemeral_key)`,
   compute the leaf hash (over all `1,690` bytes of `opaque_payload = encoded_kem_ciphertext || tag`) and context hash:
   $$\mathsf{leaf\_hash} = \mathsf{BLAKE2b\text{-}256}(\text{"ZTxIdIrnPaylLeaf"},\; \mathsf{opaque\_payload})$$
   $$\mathsf{context\_hash} = \mathsf{BLAKE2b\text{-}256}(\text{"ZcashIwDlvHybCtx"},\; \text{"ironwood-hybrid-mlkem1024-v1"})$$
   $$\underline{\mathsf{note\_key}} = \mathsf{BLAKE2b\text{-}256}(\text{"ZcashIwDlvHybKDF"},\; \mathsf{native\_key} \mathbin{\|} \mathsf{ephemeral\_key} \mathbin{\|} \underline{\mathsf{ss}} \mathbin{\|} \mathsf{cmx} \mathbin{\|} \mathsf{leaf\_hash} \mathbin{\|} \mathsf{context\_hash})$$
   and trial-decrypt the embedded `52`-byte `enc_ciphertext_prefix` locally.
4. **Mandatory full 580 B Poly1305 authentication (Enhance PIR or `GetTransaction`).**
   The compact `52`-byte prefix is a fast filter only and is NOT authenticated.
   Before accepting a matched note, updating wallet balances, or advancing
   ratchet state, a wallet MUST retrieve the full `580`-byte `encCiphertext`
   (together with memo and `outCiphertext`) and verify its Poly1305
   authentication tag via *either*:
   * `wallet-pir` Enhance PIR (`/enhance/v1/query`, `653 B`) keyed by
     `entry.action_pos` (recommended private path, zero `GetTransaction`
     leakage), or
   * `GetTransaction` (when privacy against the lightwalletd/node operator is
     not required), verifying the retrieved opaque payload matches
     `ZTxIdIrnPaylList` in the transaction ID commitment.
   For mixed transparent+shielded transactions needing a display txid, use
   `wallet-pir` Transparent Txid Display PIR; on spend, resolve nullifier status
   and commitment witness via Nullifier PIR or recovery-witness PIR
   [^lwp-opaque-payloads].
5. **Sender outgoing recovery (`outCiphertext`).** Using the post-key-switch
   payment FVK's scoped outgoing viewing key `ovk` (external payments) or
   `ovk_internal` (change), derive `ock'` from the classical `ock`, `leaf_hash`,
   and `context_hash`:
   $$\underline{\mathsf{ock}}' = \mathsf{BLAKE2b\text{-}256}(\text{"ZcashIwDlvHybOck"},\; \mathsf{ock} \mathbin{\|} \mathsf{leaf\_hash} \mathbin{\|} \mathsf{context\_hash})$$
   and decrypt `(pk_d || note_key)` from `outCiphertext` without decapsulating
   `encoded_kem_ciphertext`. (Indexers retain `vOpaquePayloads` for Enhance PIR
   and discovery lookups, so `leaf_hash` stays available across sender
   recovery.)
6. **Follow-up chaining.** After authenticated `tag_0` decryption, derive
   `channel_secret = BLAKE2b-256("ZakuraIwChanSec1", note_key)` and watch `lookup_1`; after authenticated `tag_c`, watch `lookup_{c+1}`.

## Offline recovery, archival retention, and seed restoration

Once a span reaches `"final"`, its raw `32 MiB` segment tables are immutable.
Cold archival Discovery PIR hosts retain `"final"` spans on NVMe or object
storage and serve them over the identical `/discovery/v1` protocol. If no
archival Discovery PIR host holds a historical span, any wallet can fall back
to direct `Kemeleon.DecodeCtxtR` + ML-KEM-1024 trial decapsulation over an
archival full node retaining `vOpaquePayloads`. Seed, post-switch payment-FVK,
and hybrid-UIVK restoration MUST initialize the external diversifier gap window
to the normative `DISCOVERY_GAP_LIMIT = 10` consecutive unused addresses
(matching ZIP 333's external window $W_{\text{external}} = 10$ [^zip-0333] and
aligned across [^hybrid-mlkem1024] and [^lwp-opaque-payloads]), and for seed or
payment-FVK restoration MUST likewise initialize the internal `change_tag_k`
gap window to `10` consecutive unused counters. Wallets derive
payment-FVK-rooted per-diversifier keypairs, `tag_0`, and (for seed or payment
FVK) `change_lookup_k`, scan all spans from birthday height onward, advance the
corresponding gap window on authenticated hits, and chain `tag_c` forward until
a full pass finds no new matches.


# Rationale

## Why payment-FVK derivation and `DISCOVERY_GAP_LIMIT = 10`

Assuming Hinoki (PQ Ironwood), deriving per-diversifier ML-KEM-1024 keys from
the account's post-key-switch payment FVK (`raw_fvk`) rather than the
pre-switch viewing key or a separate spending-key tree keeps one
post-switch balance per NU9 account and lets watch-only wallets, auditors, and
hardware-wallet companion apps that import the post-key-switch payment FVK
discover and decrypt incoming hybrid payments and internal change without a
separate hybrid viewing-key tree. Because `raw_fvk` commits to the account's
Bonsai key, a legacy (pre-switch) UFVK alone does not supply it, and ordinary
UFVK-to-UIVK conversion does not produce the hybrid UIVK. Splitting
`kem_ivk_root_0` (external) from `kem_ivk_root_1` (internal) enables
incoming-only viewing via the explicitly exported 97-byte hybrid Ironwood UIVK
item (`scheme || dk_ext || ivk_ext || kem_ivk_root_0`) without exposing `nk`, `ovk`, or
`change_tag_key`. The accepted trade-offs are stateful/policy ECDH downgrade
refusal (shared post-switch payment FVK with ordinary post-switch receivers),
shared viewing-key compromise boundary on `raw_fvk` (while public-address DLP
still yields only `ivk`, not `raw_fvk`), and bounded gap-window restoration.
`DISCOVERY_GAP_LIMIT = 10` matches ZIP 333's normative external discovery window
$W_{\text{external}} = 10$ [^zip-0333].

## Why bucket-row segments

Separate public overflow files add traffic spikes during collisions and grow
under targeted single-tag flooding. Bucket-row segment tables
(`n_buckets <= 64`, `MAX_SEEDS = 64`, `MAX_SEGMENTS = 8`) eliminate separate
public overflow downloads, keep duplicate tags intact in canonical ordinal
order, and enforce identical query counts across hits, misses, and dummy
lookups.

## Why `1,858`-byte entries and a `2,048` span target

Each `1,858`-byte `DiscoveryEntry` packs the `1,690`-byte opaque payload
(`1,658`-byte Kemeleon § 5.1 ciphertext + `32`-byte tag slot),
`12`-byte coordinates, `8`-byte `action_pos`, and `148`-byte compact action
prefix. Four entries fit inside one `8,192`-byte row
(`4 * 1,858 = 7,432` bytes plus `760` bytes of mandatory `0x00` padding),
eliminating both compact-block downloads and `GetTransaction` leakage via
`wallet-pir` Enhance PIR (`/enhance/v1/query`). By contrast, the `1,952`-byte
non-rejecting Kemeleon § 4 layout would produce a `2,120`-byte `DiscoveryEntry`
(`4 * 2,120 = 8,480 > 8,192`), dropping `4k8` row capacity from 4 slots to 3
slots (a 25% capacity loss).

Sealing each span at `DISCOVERY_SPAN_ENTRIES_TARGET = 2,048` sets mean row load
to $\lambda = 2{,}048 / 4{,}096 = 0.50$ entries/row. Under a Poisson
approximation for uniform tags:

* $P(X \ge 5 \mid \lambda = 0.50) = 1.72 \times 10^{-4}$ per row.
* Expected overflowing rows across 4,096 rows: `0.705` rows per seed.
* Single-seed collision-free probability: $e^{-0.705} = 49.4\%$.
* Probability all `MAX_SEEDS = 64` seeds fail:
  $(1 - 0.494)^{64} = 1.15 \times 10^{-19}$.

Setting the target to `2,048` keeps almost every honest span in a
single segment (`segment = 0`) while keeping hard cap
`2,048 + 330 - 1 = 2,377` well below table capacity.

## High-volume RAM scaling trade-off

Each `4k8` ReInSPIRing table consumes `~160.17 MiB` of prepared server RAM.
Because every Ironwood discovery entry embeds a full `1,658`-byte Kemeleon
§ 5.1 encoded ML-KEM-1024 ciphertext (`1,858 B` total slot), a span seals at
`2,048` entries (`12.5%` raw slot fill across `16,384` slots, `~80.1 KiB`
prepared RAM per entry) to keep 64-seed overflow negligible. Under the fixed
`1,690`-byte ZIP 317 fee policy in [^opaque-payloads] (`+4` additional logical
actions per JoinSplit output from $\lceil 1690 / 500 \rceil = 4$, `5` marginal
LA/output),
each payment output costs `5,000` zatoshis under ZIP 2009 (`1,000 zat/LA`) or
`25,000` zatoshis under currently active ZIP 317 (`5,000 zat/LA`). At sustained
high shielded volume (`557` spans/day at ZIP 218 saturation, `57.02 ZEC/day`
under ZIP 2009 or `285.12 ZEC/day` under active ZIP 317), Ironwood Discovery
PIR without ratcheting uses substantially more server RAM per action than
compact repeat-channel entries. Future reductions—such as pairing a
Receiver-style directory with compact companion tables, or ratcheting repeat
bilateral payments to omit `encoded_kem_ct`—and compacting older spans into a
v2 archive tier remain open optimizations outside this draft.

## Why classical ECDH-only trial decryption is never used

Because `note_key` binds both `native_key` and `ml_kem_ss`, an ECDH-only
fallback would break harvest-now-decrypt-later security. Non-PIR wallets run
direct `Kemeleon.DecodeCtxtR` and **ML-KEM-1024 trial decapsulation** over
`vOpaquePayloads[i][0..1658]`, while PIR wallets run Discovery PIR + Enhance
PIR with zero compact blocks and zero `GetTransaction`.


# Security Considerations

* **Untrusted inputs and streaming bounds.** Publishers MUST reject all-zero
  `1,858`-byte entries (`height == 0`), enforce `K = 4` per-16-byte-`lookup`
  primary admission with lossless bounded spilling (`<= 4,416,466 B`), and
  preserve
  `entries_count == pir_entries_count + spill_entries_count`. Clients MUST
  bound HTTP reads (`4 MiB` map/chunks, `4,416,466 B` spill file, `45,056 B`
  setup, `10,292 B` query reply), verify strict `0x00` row padding (`760`
  trailing bytes), verify `session_id`, `spill_sha256`, and full 32-byte `cmx`-bound tags, and
  fail closed on any mismatch.
* **Mandatory full-ciphertext authentication.** Because `encCiphertext[0..52]`
  carries no Poly1305 tag, wallets MUST authenticate the full `580`-byte note
  via Enhance PIR (`/enhance/v1/query` by `action_pos`, recommended to avoid
  `GetTransaction` correlation) or `GetTransaction` (checking
  `ZTxIdIrnPaylList`) before accepting funds or updating wallet state.
* **Payment-FVK viewing-key boundary and secret redaction.** Compromising the
  post-key-switch payment FVK `raw_fvk` exposes both external and internal
  `kem_ivk_root_scope` and `change_tag_key` (whereas solving Pallas discrete
  logarithms on public post-switch addresses recovers only `ivk`, not
  `raw_fvk`, and a legacy pre-switch UFVK alone supplies neither post-switch
  addresses nor ML-KEM keys); incoming-only viewers SHOULD receive only the
  explicitly exported 97-byte hybrid UIVK item
  (`scheme || dk_ext || ivk_ext || kem_ivk_root_0`). Wallet
  implementations MUST NOT log or serialize `raw_fvk`, `kem_ivk_root_scope`,
  `kem_seed`, `dk`, `ss`, `channel_secret`, or `change_tag_key` in debug output, and MUST follow
  the Kemeleon § 5.1 constant-time and secret-randomness requirements of
  [^hybrid-mlkem1024].


# Deployment

This optional wallet extension requires activation of Opaque Output Payloads
for Ironwood [^opaque-payloads] (Hinoki Variant 1 `(4, 1)` `IronwoodJoinSplit`). Base ML-KEM-1024 wallets using direct trial
decapsulation work immediately without Discovery PIR. Hosts MAY be co-located
with PKI Registry PIR (`/registry/v1`) and Enhance PIR (`/enhance/v1`) inside
`pir-query-server`.


# Reference implementation

The `ironwood-discovery-pir/v1` protocol, `4k8` bucket-row segment publisher,
canonical `ironwood-hybrid-mlkem1024-v1` KDF, `ironwood-shared/store`
publication store, and unified `pir-publisher` / `pir-query-server` host wiring
are implemented for fixed `1,690`-byte Hinoki Variant 1 `(4, 1)`
`IronwoodJoinSplit` outputs (`1,858`-byte `DiscoveryEntry`) as Draft PRs in
`valargroup/wallet-pir`:

* <https://github.com/valargroup/wallet-pir/pull/497> (`zakura-server-chain` NU9 Variant 1 JoinSplit decoding + `action_pos`)
* <https://github.com/valargroup/wallet-pir/pull/498> (`ironwood-shared` protocol + `store`)
* <https://github.com/valargroup/wallet-pir/pull/499> (`ironwood-publisher` bucket-row & PKI publisher)
* <https://github.com/valargroup/wallet-pir/pull/500> (`pir-publisher` & `pir-query-server` host integration)


# Test Vectors

The reference implementation (`valargroup/wallet-pir` PRs #497–#500, targeting
fixed `1,690`-byte Hinoki Variant 1 `(4, 1)` `IronwoodJoinSplit` payloads and
`1,858`-byte `DiscoveryEntry`) includes
deterministic test coverage for:

* Fixed `1,690`-byte `ZTxIdIrnPaylLeaf` / `ZTxIdIrnPaylList` (no length
  prefix) digest checks and `ironwood-hybrid-mlkem1024-v1` KDF / `ock'`
  outgoing recovery (see [^hybrid-mlkem1024] for verified FVK derivation and
  KDF BLAKE2b vectors).
* `1,858`-byte `DiscoveryEntry` encoding/decoding, `4`-slot row packing with
  strict `760`-byte `0x00` padding, and `EnhancePirHandoff` field preservation.
* Deterministic `4k8` bucket-row placement with per-16-byte-`lookup` cap `K = 4` and
  lossless bounded Public Spill File (`n_buckets <= 64`, `MAX_SEEDS = 64`,
  `MAX_SEGMENTS = 8`, `DISCOVERY_SPAN_ENTRIES_TARGET = 2,048`,
  `DISCOVERY_SPILL_BYTES_MAX = 4,416,466 B`), duplicate-tag stress tests
  (including 33, 340, and 2,377 entries), reorg rollback/genesis-replay parity,
  and live native P8 HTTP round-trips inside `pir-query-server` verifying
  `200 OK` on map, chunk, spill, setup, and query routes.

Frozen cross-implementation hex vectors (16-byte `lookup = 0x55^16`) in
`ironwood-shared` for the `1,858`-byte `DiscoveryEntry` layout
(`encoded_kem_ct = 0x56^1658`, `tag = 0x55^32`, `760`-byte row padding) with
`genesis_hash = 0x10^32`, `epoch_id = 0`, `public_sha256 = 0x30^32`, and 10
entries at `height = 100`, `tx_index = 0..10`, `action_index = 0`,
`action_pos = 1000 + 2 * tx_index`, `nullifier = 0x58^32`, `cmx = 0x59^32`,
`ephemeral_key = 0x5a^32`, `enc_ciphertext_prefix = 0x5b^52`:

| Field | Value |
| --- | --- |
| Placement summary | `n_buckets = 1`, `scope_seed = 0`, `seg0_seed = 0`, `row = 3880`, `pir = 4`, `spill = 6` |
| `seg0.rows_sha256` | `8597cd177d1fc30a3dbe9528b7dda22f364b6563478950dbf582e2e5772eed32` |
| `spill_sha256` | `8d7a8c5275713a5b043e273015adc50469bd0f3bd10c11e9e9d59802915bb5b9` |
| `seg0.session_id` | `bc88206c82b25d6089cbcb75842e9e1066781f6cd8bb00bd3a0a81e3c34cfec6` |

Tag vectors (`common@7876b5ae` `hybrid-delivery-vectors.json`, `genesis_hash = 382c4a332661c7ed0671f32a34d724619f086c61873bce7c99859dd9920aa605`, `secret = 0x03^32`, `cmx = 0x04^32`):

| Vector | Hex value |
| --- | --- |
| `ek_digest` (acct 0, ext 0) | `ea4c1a55320dcb9374111f5fd14af33b7c315fad72e575f77d8e8ede821df128` |
| `first_tag` (acct 0, ext 0) | `7a51f5c62e84b2711d7c3a0369416dd84d46193bf31d8e6c9fce2f78b3db7c1f` |
| `channel_secret` (`note_key = 30f07f0088013c5f0e2ea3b38d1e8534ea94d42930f2d6a3498c9872519faa4f`) | `d8d7d7a6724bf468a88213fd790e2268277b5616800298e29e48d7ec49e36db2` |
| `change_tag` (`k = 0` / `2^40`) | `b36dabb1ac03f7925b903c823ec52c056009064bb7f81745aea1876b06709e05` / `4b3d6da04a1ad29d9294429e788c2a2221b8d195803f5217cebae31fe0965693` |
| `channel` `tag_c` (`c = 1` / `2^40`) | `9f8eafca1b790eb6e8156ad9a95584ed1a82d71ff6380603a9064db989acb3d6` / `6f4b91a4a1614646c05d92bdab3ac3f9760853296f1cf7126ea7ef7ab566f710` |


# Open Issues

* **Bilateral follow-up channel (`tag_c`) design hazards.** The current
  bilateral follow-up tag construction (`tag_c` from `channel_secret(note_key)`) remains an
  open design problem prior to standardization across four areas:
  1. *Dust-driven watched-tag inflation:* Any sender with a recipient's address
     can send small dust payments using `tag_0` to force the wallet to expand
     its watched `tag_c` set across counterparties.
  2. *Query-count leakage and per-span query budgets:* Varying the number of
     watched `tag_c` values leaks wallet activity unless wallets enforce a fixed
     per-span query budget padded with dummy queries.
  3. *Lookahead and fixed-point rescanning:* Out-of-order confirmations or
     missing intermediate payments require bounded lookahead windows and
     multi-pass fixed-point rescanning across spans.
  4. *Decrypt-gated ratcheting:* Advancing `c` only after full `580`-byte
     Poly1305 authentication (never on an unauthenticated `52`-byte prefix) is
     required to prevent spoofed tags from desynchronizing channel state.
* **Repeat-channel ratcheting and RAM efficiency.** Evaluate separating tag
  lookup from ciphertext fetch via a Receiver-style directory + companion table
  (or introducing a future compact repeat-channel bundle variant) to lower
  prepared server RAM at high daily volume.
* **Multi-year v2 archive tier.** Define a compact cold-tier archive format for
  compacting large numbers of `"final"` spans once map chunks grow beyond
  convenient mobile sync budgets.
* **Prefix-free `1,690`-byte payment payloads vs. ZKR1 magic.**
  Evaluate reserving `"ZKR1"` with `0x00^118` trailer versus explicit namespace
  separation as future opaque payload schemes emerge inside the fixed
  `1,690`-byte Variant 1 JoinSplit payloads of [^opaque-payloads].
* **ZIP 316 receiver and UIVK typecode registration (provisional `0x05` / `PQHybridIronwood`).**
  Provisional receiver typecode `0x05` (`PQHybridIronwood`) is currently
  unassigned in ZIP 316 [^zip-0316] and is NOT assigned unilaterally here;
  coordinate formal ZIP 316 registration for typecode `0x05` (inline schemes
  `0x00` and `0x01`, future short PKI-PIR receiver scheme, and the 97-byte
  hybrid Ironwood UIVK item) alongside [^hybrid-mlkem1024] and [^pki-pir].
* **Static first-contact `tag_0` reuse on public scheme `0x01` addresses.**
  While standard scheme `0x00` addresses carry uniform random tag bytes and
  follow-up payments to scheme `0x01` addresses switch to uniform `tag_c`
  [^hybrid-mlkem1024], multiple first-contact payments to the same public
  scheme `0x01` address still share static `tag_0`. Evaluate candidate
  mitigations (such as per-donor diversified payment links or blinded
  first-contact discovery tags) before standardization.
* **Archival retention for vOpaquePayloads and "final" spans.** Coordinate
  minimum retention windows for indexers and cold-tier archival Discovery PIR
  hosts.


# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol-networks]: [Zcash Protocol Specification. Section 3.12: Mainnet and Testnet](protocol/protocol.pdf#networks)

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

[^opaque-payloads]: [Draft ZIP: Opaque Output Payloads for Ironwood](https://github.com/zcash/zips/pull/1605)

[^lwp-opaque-payloads]: [Draft ZIP: Light Client Protocol Extensions for Ironwood Opaque Output Payloads and Recovery Witnesses](draft-ford-lightwallet-ironwood-opaque-payloads.md)

[^hybrid-mlkem1024]: [Draft ZIP: Hybrid ML-KEM-1024 Note Encryption for Ironwood](draft-ford-ironwood-hybrid-mlkem1024.md)

[^pki-pir]: [Draft ZIP: On-Chain ML-KEM-1024 Key Registry and PIR Lookup for Ironwood](draft-ford-ironwood-mlkem-pki-pir.md)

[^hybrid-delivery]: [Hybrid note delivery (experimental) and test vectors (`docs/hybrid-delivery.md`, `docs/hybrid-delivery-vectors.json`). `zakura-core/wallet-libraries` (`main`).](https://github.com/zakura-core/wallet-libraries/blob/main/docs/hybrid-delivery.md)
