    ZIP: Unassigned
    Title: Hybrid ML-KEM-1024 Note Encryption for Ironwood
    Owners: Ryan Quinn Ford <ryan@zcashlabs.com>
            Roman Akhtariev <roman@valargroup.dev>
    Status: Draft
    Category: Standards / Wallet
    Created: 2026-12-23
    License: MIT


# Terminology

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT", and "MAY" in this
document are to be interpreted as described in BCP 14 [^BCP14] when, and only
when, they appear in all capitals.

This ZIP uses the terminology of the Zcash Protocol Specification
[^protocol-networks], ZIP 248 [^zip-0248], ZIP 229 [^zip-0229], ZIP 32
[^zip-0032], ZIP 316 [^zip-0316], ZIP 333 [^zip-0333], and Opaque Output Payloads for Ironwood [^opaque-payloads].

Definitions:

ML-KEM-1024
: FIPS 203 [^fips-203] KEM at parameter set 1024 (1,568-byte encapsulation key
  `ek`, 1,568-byte ciphertext, 32-byte shared secret), with
  `ML-KEM.KeyGen_internal(d, z)`, `ML-KEM.Encaps(ek)`, and
  `ML-KEM.Decaps(dk, c)`.

Kemeleon rejection-sampling ciphertext encoding
: `Kemeleon.EncodeCtxtR` and `Kemeleon.DecodeCtxtR` (`draft-irtf-cfrg-kemeleon-02`
  § 5.1 [^kemeleon-02]), mapping a 1,568-byte ML-KEM-1024 ciphertext to 1,658
  bytes indistinguishable from uniform under Module-LWE (success $\approx 0.57$).

Discovery tag
: A 32-byte value in `payload[1658..1690]` of every hybrid output: 32 uniform
  random bytes for standard shielded-only `zu` hybrid addresses, a structured
  external tag (`tag_0` or `tag_c`) for addresses opting into a future Private
  Information Retrieval (PIR) payment discovery service via the Revision 2
  `zpir` address prefix (`zpir` / `zpirtest` / `zpirregtest`)
  [^zip-316-pq-hybrid] [^payment-discovery], or an internal self-change tag
  (`change_tag_k`, or 32 uniform random bytes) controlled by wallet policy on
  internal index `j = 0`.

Refused note
: An ECDH-only note found on a diversifier index designated as hybrid-only
  (including Variant 0 coinbase outputs to that diversifier). It is not
  spendable balance.

Uniform dummy payload
: A 1,690-byte opaque payload of fresh CSPRNG uniform bytes attached to
  non-hybrid JoinSplit outputs.

Notation: `||` is concatenation, `BLAKE2b-256(p, x)` and `BLAKE2b-512(p, x)` use 16-byte personalization `p` (unpersonalized `BLAKE2b-256(x)` omits `p`), `SHA-256(x)` is 32-byte SHA-256, `I2LEOSP_88(j)` is the 11-byte little-endian encoding of an 88-bit ZIP 32 diversifier index `j`, `[a]xN` is `N` bytes of `a`, and `KA^Orchard` and `KDF^Orchard` are from [^protocol-ibsd].


# Abstract

Ironwood notes are currently encrypted using elliptic-curve Diffie-Hellman
(ECDH) on the Pallas curve, leaving payments sent to any exposed address
vulnerable to harvest-now, decrypt-later attacks. This ZIP specifies a hybrid
note encryption standard for the Ironwood pool that combines the Pallas ECDH
shared secret with an ML-KEM-1024 key encapsulation [^fips-203]. Because each
hybrid note key depends on both shared secrets, breaking elliptic-curve key
agreement alone cannot decrypt a note without also breaking ML-KEM-1024.

The resulting ML-KEM-1024 ciphertexts are encoded with Kemeleon [^kemeleon-02]
to be indistinguishable from uniform random bytes and carried in the fixed
1,690-byte payloads of Opaque Output Payloads for Ironwood [^opaque-payloads],
so wallets can adopt this standard with no further consensus changes. Wallets
derive an independent ML-KEM-1024 key pair for each diversifier from the
account's full viewing key, preserving receiver unlinkability and supporting
incoming-only viewing. Senders can recover outgoing notes using an outgoing
viewing key together with either the full payload or its 32-byte commitment
digest. Light clients can trial-decrypt hybrid notes using the opt-in
extensions in [^lwp-opaque-payloads]. Recipients can also opt into payment
discovery tags by issuing Revision 2 `zpir` Unified Addresses (`zpir` /
`zpirtest` / `zpirregtest`) [^zip-316-pq-hybrid] to enable private payment
discovery without scanning the chain, while standard `zu` hybrid addresses use
compact scanning and trial decryption.


# Motivation

Ironwood encrypts each note to its recipient under a key derived from Pallas
ECDH key agreement [^protocol-ibsd]. Anyone who can compute discrete logarithms
on Pallas can recover the incoming viewing key of any known address and decrypt
every incoming note sent to that account's external
addresses. In ordinary use, shielded addresses are routinely exposed. Users
post them for donations and invoices, share them with counterparties, and
publish them on transparent blockchains through cross-chain swap protocols such
as NEAR Intents.

Rapid progress in AI-assisted research has driven the Zcash community to
accelerate its post-quantum roadmap. Spend authorization and value balance integrity also
depend on discrete logarithms, with ZIP 2005 [^zip-2005] addressing quantum
recoverability of Ironwood funds. Those consensus rules can be upgraded to
protect funds held on chain, whereas note confidentiality cannot wait.
Ciphertexts already recorded on the blockchain remain public forever and cannot
be re-encrypted retroactively.

Opaque Output Payloads for Ironwood [^opaque-payloads] reserves a fixed
1,690-byte opaque payload for every output in a Variant 1 `(4, 1)`
`IronwoodJoinSplit` bundle [^ironwood-joinsplit] and commits to it in consensus.
Separating on-chain transport from the encryption protocol lets wallets adopt
or replace post-quantum KEMs without another network upgrade. Building directly
on that transport, this ZIP specifies an interoperable ML-KEM-1024 wallet
standard covering key derivation, payload encoding, sending, scanning, and
outgoing recovery.

ML-KEM-1024 is already standardized in FIPS 203 [^fips-203], but unlike Pallas
ECDH it does not support public-key diversification under a single scanning
secret, and its raw ciphertexts are distinguishable from uniform random bytes.
Rather than sharing one key per account, this ZIP derives an independent
ML-KEM-1024 key pair for each diversifier from the account's Ironwood full
viewing key, encodes ciphertexts with Kemeleon [^kemeleon-02] for uniform-byte
indistinguishability, and appends a 32-byte discovery tag so scanning remains
practical. Proposals such as Xiphos [^xiphos] in the Full Post-Quantum Privacy
draft [^full-pq-privacy] target unlinkable diversified addresses with flat
scanning cost, but rely on newer cryptography whose security has not yet been
established. This ZIP provides standardized post-quantum note confidentiality
that wallets can deploy now, while leaving the shared 1,690-byte payload format
ready for a natively diversifiable scheme later.


# Privacy Implications

Under this ZIP's threat model, when a hybrid receiver is known to an adversary
that can compute discrete logarithms on Pallas, incoming hybrid notes and outgoing ciphertexts under
the account's outgoing viewing keys stay confidential unless ML-KEM-1024,
BLAKE2b, or ChaCha20-Poly1305 is broken. Solving Pallas discrete logarithms on
an exposed address recovers only its `ivk` (a one-way `CommitIvk` output), not
`raw_fvk` or `kem_ivk_root_scope`.

Remaining privacy boundaries:

* **Per-diversifier receiver unlinkability.** Each `(scope, j)` gets an
  independent `(ek, dk)`, so distinct receivers do not link by `ek`. Standard
  `zu` hybrid addresses (Typecode `0x05`) carry 32 random bytes in
  `payload[1658..1690]`, preserving unlinkability even across repeated
  payments to the same address. Addresses opting into PIR discovery (`zpir`
  with Typecode `0x05` [^zip-316-pq-hybrid]) link repeated first-contact
  payments—and all repeat payments from stateless senders—via static `tag_0`
  (allowing both address-aware detection on a single payment and
  address-blind clustering of two or more `tag_0` payments) until stateful
  senders advance to `tag_c`. Because `channel_secret` derives from the
  first-contact note key `K_0`, any holder of the sender's `ovk`, the
  recipient's `raw_fvk`, the recipient's external UIVK, or a disclosed
  single-note `K_0` can compute `channel_secret` and link subsequent `tag_c`
  payments on that channel. Similarly, internal `change_tag_k` uses a
  deterministic 16-byte lookup prefix (`change_lookup_k`); if two mined
  transactions reuse the same counter `k` (for example, when multiple
  uncoordinated devices spend from one shared seed), they emit identical
  128-bit prefixes that link both transactions to any passive observer, so
  uncoordinated multi-device wallets should emit 32 uniform random tag bytes
  for self-change instead.
* **Bundle visibility and payload uniformity.** Among conforming wallets using
  honestly generated encapsulation keys, every Variant 1 `(4, 1)`
  `IronwoodJoinSplit` hybrid output carries a 1,658-byte compact Kemeleon § 5.1
  ciphertext plus 32-byte tag (`1,690` B), and non-hybrid outputs (including
  padding) carry `1,690` uniform random bytes. A malicious payee who constructs
  a degenerate `ek` (for example, `t = [0x00]x1536`, which passes FIPS 203 § 7.2)
  can watermark `c_2` (`payload[1498..1658]`) to distinguish outputs from
  dummies and downgrade ML-KEM to ECDH-only; parsers reject trivially degenerate
  keys as defense in depth. Parent consensus [^opaque-payloads] allows arbitrary
  bytes, so non-conforming (or active Variant 0) bundles remain distinguishable.
* **Address stripping, `zu`/`zpir` rewriting, coinbase exposure, and sweeping.**
  Because typecode `0x05` carries raw `(d, pk_d)` in plaintext, an active
  intermediary can strip `scheme || ek` and re-encode `(d, pk_d)` as a
  classical Ironwood/Orchard receiver (`0x03`), or re-encode the same `0x05`
  receiver between `zu` and `zpir`. Issuing the same external diversifier index
  `j` as both `zu` and `zpir` would also link both addresses via identical
  `(d, pk_d, ek)`, so wallets draw external indices monotonically across modes.
  Mining to a receiver publishes its address via ZIP 213's all-zero `ovk`
  [^zip-0213], exposing that scope's classical `ivk` and ECDH-only notes to
  anyone who can solve discrete logarithms on Pallas (hybrid notes stay
  confidential because `kem_ivk_root_scope` derives from `raw_fvk`). Sweeping
  a refused dust note by co-spending it with a spendable private note would
  correlate private funds with an attacker-originated note, and sweeping a
  refused note to a `zpir` address would emit static `tag_0`, linking the sweep
  directly back to the published address; safe sweeps must therefore self-fund
  fees without co-spending spendable notes, avoid `tag_0` destinations, and
  remain subject to timing and amount correlation.


# Requirements

* Interoperable hybrid payments in the Ironwood pool using fixed `1,690`-byte
  entries in Opaque Output Payloads for Ironwood [^opaque-payloads] and no other consensus change.
* Hybrid note confidentiality against an adversary that knows hybrid receivers and
  can compute Pallas discrete logarithms, with Kemeleon § 5.1 payloads (except
  opt-in `tag_0` tags on `zpir` addresses) indistinguishable from uniform dummy
  payloads among conforming wallets.
* Deterministic per-diversifier ML-KEM-1024 derivation from the account's NU9
  Ironwood full viewing key (supporting FVK viewing and a 97-byte UIVK item),
  with seed restoration over the normative 10-address gap window (ZIP 333
  [^zip-0333]).
* Opt-in 32-byte external discovery tags (`tag_0` and bilateral `tag_c`) for
  `zpir` PIR-discovery addresses, uniform random bytes for standard `zu` hybrid
  addresses, wallet-controlled `change_tag_k` (or uniform random bytes) for
  internal self-change, and sender recovery from scoped `ovk` / `ovk_internal`
  given either the `1,690`-byte payload or its 32-byte `ZTxIdIrnPaylLeaf`
  digest.


# Non-requirements

* Retroactive confidentiality for existing ECDH-only addresses or previously
  mined notes. Recipients must rotate to hybrid receivers.
* Stateless account-level refusal of ECDH-only payments without tracking hybrid
  diversifier indices or an account-level hybrid-only policy (see
  [Unbound receivers and policy-based ECDH refusal]).
* Unilateral ZIP 316 typecode assignment (see [Open Issues]), light-client RPCs
  [^lwp-opaque-payloads], PIR server protocols [^pki-pir] [^payment-discovery],
  PCZTs, and discovery by legacy wallets.


# Specification

## Applicability

This ZIP applies to NU9 Ironwood Variant 1 `(4, 1)` `IronwoodJoinSplit`
bundles [^ironwood-joinsplit] [^opaque-payloads] with fixed `1,690`-byte entries `vOpaquePayloads[i]`
in JoinSplit-then-output order (unpaired spends, such as inputs `2..9` of a
`10×2` `KeySwitch10x2` JoinSplit, emit no outputs or payloads; within each
JoinSplit, output `j` pairs with input nullifier `j` as its `rho`, restarting
at `0` per JoinSplit). Wallets scan other Ironwood
bundles (such as historical Variant 0 `(4, 0)` bundles) with the same keys, where only ordinary trial decryption can succeed.
Scanning covers Ironwood only. Under ZIP 2006 [^zip-2006], third parties
cannot create new Orchard outputs to an account's addresses, and Sapling uses
separate keys (deposits proposed disabled in NU9).

Every hybrid payment payload (including self-change) has the fixed `1,690`-byte
layout `encoded_ct || tag`:

| Offset | Field | Length (bytes) | Contents |
| --- | --- | ---: | --- |
| `0..1498` | `r` | `1,498` | `VectorEncodeR(u, 4)`: 11,981-bit big-endian integer, top 3 bits of byte `0` randomized [^kemeleon-02] |
| `1498..1658` | `c_2` | `160` | `ByteEncode_5(Compress_5(v))` (256 5-bit coefficients, $1/105$ rejection on zeros) |
| `1658..1690` | `tag` | `32` | 32-byte tag slot (32 random bytes for `zu` external outputs; `tag_0` or `tag_c` for `zpir` external outputs; `change_tag_k` or 32 random bytes for internal self-change) |
| **Total** | | **`1,690`** | Fixed `vOpaquePayloads[i]` (`1,658` B Kemeleon § 5.1 ciphertext + `32` B tag) |

## Constants

* `OPAQUE_PAYLOAD_LEN = 1,690` (`1,658` B Kemeleon § 5.1 ciphertext + `32` B tag)
* `MLKEM1024_K = 4`, `MLKEM1024_N = 256`, `MLKEM1024_Q = 3,329`, `MLKEM1024_DU = 11`, `MLKEM1024_DV = 5`
* `MLKEM1024_EK_LEN = 1,568` (raw FIPS 203 `ek`; `Kemeleon.EncodeEkR` is `1,530` B, not used on the wire)
* `MLKEM1024_RAW_CT_LEN = 1,568` (`1,408` B `c_1` + `160` B `c_2`)
* `MLKEM1024_KEMELEON_CT_LEN = 1,658` (`1,498` B `r` + `160` B `c_2`, Kemeleon § 5.1)
* `MLKEM1024_SS_LEN = 32`
* `MLKEM1024_SEED_LEN = 64` (`d || z`)
* `DISCOVERY_TAG_LEN = 32` (`OPAQUE_PAYLOAD_LEN - MLKEM1024_KEMELEON_CT_LEN`)
* `DISCOVERY_LOOKUP_LEN = 16` (leading predictable PIR lookup prefix `tag[0..16]`)
* `KEM_DERIVATION_VERSION = 0x01`, `SCOPE_EXTERNAL = 0x00`, `SCOPE_INTERNAL = 0x01`
* `RECOVERY_GAP_WINDOW = 10` (ZIP 333 external window $W_{\text{external}} = 10$ [^zip-0333])
* `CHANNEL_GAP_WINDOW = 20` (lookahead and skipped-counter window per `tag_c` channel and for `change_tag_k`)
* `MAX_ENCAPS_ATTEMPTS = 64` (Kemeleon § 5.1 encapsulation retry ceiling)
* `HybridContext = "ironwood-hybrid-mlkem1024-v1"`
* `genesis_hash` (32 bytes): the network genesis block hash in internal
  `SHA256d` block-header wire byte order (matching `hashPrevBlock`,
  byte-reversed from RPC/explorer display hex [^protocol-networks]):
  * Mainnet: `08ce3d9731b000c08338455c8a4a6bd05da16e26b11daa1b917184ece80f0400`
  * Testnet: `382c4a332661c7ed0671f32a34d724619f086c61873bce7c99859dd9920aa605`
  * Regtest: the 32-byte internal `SHA256d` wire-order hash of the configured
    Regtest genesis block.

| Personalization (16 B) | Out | Use |
| --- | ---: | --- |
| `"ZcashIwKemRoot__"` | 32 B | Scope-separated KEM incoming root `kem_ivk_root_scope` |
| `"ZcashIwDivKemSd_"` | 64 B | Per-diversifier ML-KEM-1024 seed `d || z` |
| `"ZcashIwChgTagKy_"` | 32 B | Internal self-change discovery tag key `change_tag_key` |
| `"ZakuraIwDiscTag1"` | 32 B | Key digest `D` and discovery tags / lookup prefixes / `cmx`-bound suffixes |
| `"ZakuraIwChanSec1"` | 32 B | Bilateral channel secret derived from first-contact `note_key` |
| `"ZTxIdIrnPaylLeaf"` | 32 B | Entry hash [^opaque-payloads] |
| `"Zcash_IrnJSplOck"` | 32 B | Variant 1 `IronwoodJoinSplit` base outgoing cipher key `ock` |
| `"ZcashIwDlvHybCtx"` | 32 B | Context hash |
| `"ZcashIwDlvHybKDF"` | 32 B | Hybrid note key `K` |
| `"ZcashIwDlvHybOck"` | 32 B | Hybrid outgoing cipher key `ock'` |

`HybridContext` and personalizations are provisional until ZIP number assignment (see [Open Issues]).

## Keys

### Ironwood full viewing key

Every hybrid key MUST derive from the account's 96-byte NU9 Ironwood full
viewing key `raw_fvk = ak || nk || rivk` (§ 5.6.4.4 [^protocol-orchard-fvk]),
which commits to the account's Bonsai key [^zip-0274] as defined by the NU9
Ironwood account specification [^ironwood-joinsplit]. Its diversifier key,
incoming viewing keys, and outgoing viewing keys derive from `raw_fvk` as for
any Orchard full viewing key (§ 4.2.3 [^protocol-orchard-keys], ZIP 32
[^zip-0032]).

Derivation of `raw_fvk` from the wallet seed is defined by the Ironwood account
specification [^ironwood-joinsplit] and ZIP 32 [^zip-0032]. Because `raw_fvk`
must commit to the account's Bonsai key [^zip-0274], wallets MUST only derive
hybrid keys, addresses, and outgoing recovery keys from a `raw_fvk` derived
directly from an Ironwood Bonsai-committed seed or imported from an explicitly
typed Ironwood UFVK container, and MUST reject classical Orchard (`0x03`)
UFVK or UIVK exports regardless of export date.

### Scope-separated KEM incoming root

For `scope` $\in \{\mathtt{0x00}\;\text{(external)},\; \mathtt{0x01}\;\text{(internal)}\}$
(98-byte input `KEM_DERIVATION_VERSION || scope || raw_fvk`):

$$\underline{\mathsf{kem\_ivk\_root}}_{\mathsf{scope}} = \mathsf{BLAKE2b\text{-}256}(\text{"ZcashIwKemRoot\_\_"},\; \mathtt{0x01} \mathbin{\|} \mathsf{scope} \mathbin{\|} \underline{\mathsf{raw\_fvk}})$$

### Per-diversifier ML-KEM-1024 key pair

For `scope` and 88-bit ZIP 32 diversifier index $j \in \{0, \dots, 2^{88}-1\}$
(encoded as 11-byte LE $\mathsf{I2LEOSP}_{88}(j)$; 32-bit indices pad with
seven `0x00` bytes), set `d = kem_seed[0..32]` and `z = kem_seed[32..64]`:

$$\begin{aligned}
\underline{\mathsf{kem\_seed}}(\mathsf{scope}, j) &= \mathsf{BLAKE2b\text{-}512}(\text{"ZcashIwDivKemSd\_"},\; \underline{\mathsf{kem\_ivk\_root}}_{\mathsf{scope}} \mathbin{\|} \mathsf{I2LEOSP}_{88}(j)) \\
(\underline{\mathsf{ek}}_{\mathsf{scope}, j},\; \underline{\mathsf{dk}}_{\mathsf{scope}, j}) &= \mathsf{ML\text{-}KEM.KeyGen\_internal}(d, z)
\end{aligned}$$

The paired classical Ironwood receiver $(\underline{\mathsf{d}}_{\mathsf{scope}, j}, \underline{\mathsf{pk\_d}}_{\mathsf{scope}, j})$
derives at the same `(scope, j)` per [^zip-0032] [^protocol-orchard-keys].
Encapsulation keys use raw 1,568-byte FIPS 203 encoding (not Kemeleon-encoded).

### Incoming-only viewing key (UIVK)

```text
hybrid_ironwood_ivk = scheme(1) || dk_ext(32) || ivk_ext(32) || kem_ivk_root_0(32)   (97 bytes)
```

For inline ML-KEM-1024, `scheme` is `0x00`, and `dk_ext || ivk_ext` is the
64-byte external Ironwood IVK derived from `raw_fvk` [^protocol-orchard-keys]
[^zip-0316]. Wallets parsing a Typecode `0x05` `uvi` UIVK item MUST verify
that `scheme == 0x00`, the item length is `97` bytes, and `dk_ext || ivk_ext`
parses canonically with
$\mathsf{LEOS2IP}_{256}(\underline{\mathsf{ivk}}_{\mathsf{ext}}) \in \{1, \dots, q_{\mathbb{P}} - 1\}$,
rejecting any unrecognized `scheme`, malformed length, or non-canonical IVK.
Container rules, Revision 2 `uvi` (`uvi` / `uvitest` / `uviregtest`) sole
non-Metadata Item enforcement, optional ZIP 316 Viewing Key Birthday Height
(`0xC0` [^zip-0316]) Metadata Items, UIVK account deduplication, and reserved
UFVK handling under Typecode `0x05` are specified normatively in
[^zip-316-pq-hybrid]. A watch-only wallet importing a Typecode `0x05` `uvi`
UIVK selects its scanning mode (`zu` full-scanning vs. `zpir` PIR discovery,
matching the primary wallet's configured mode) and derives external payment
addresses as Revision 2 `zu` or `zpir` Unified Addresses accordingly; stateful
watch-only wallets MUST NOT issue the same diversifier index `j` as both `zu`
and `zpir`, and watch-only wallets MUST NOT rely on PIR tag pre-filtering to
discover payments sent to `zu` addresses. This item is a separate, explicit
export from `raw_fvk` (ordinary UFVK encoding and UFVK-to-UIVK conversion do
not produce it). It derives all external hybrid receivers, `dk_{0,j}`, and
`tag_0` without exposing `nk`, `ovk`, or `kem_ivk_root_1`. Because the UIVK
decrypts incoming external first-contact notes and learns `K_0`, it can also
derive `channel_secret` and watch subsequent `tag_c` payments on those
external channels.

### Self-change discovery tag key and outgoing viewing keys

$$\underline{\mathsf{change\_tag\_key}} = \mathsf{BLAKE2b\text{-}256}(\text{"ZcashIwChgTagKy\_"},\; \underline{\mathsf{kem\_ivk\_root}}_{1})$$

Outgoing encryption and sender recovery use the scoped `ovk` (external) and
`ovk_internal` (change) derived from `raw_fvk` per Orchard key derivation
(§ 4.2.3 [^protocol-orchard-keys], `PRF^expand` with domain byte `0x82`) and
Orchard internal key derivation (ZIP 32 [^zip-0032]). Wallets SHOULD clear
secret keys and intermediates from memory when no longer needed.

## Receivers

Hybrid Ironwood receivers use ZIP 316 Typecode `0x05` (`PQ Hybrid Ironwood`)
with an invariant binary encoding across two shielded-only Revision 2 Unified
Address prefixes registered in [^zip-316-pq-hybrid]:

* **Standard hybrid address (`zu`):** Revision 2 shielded-only Unified Address
  (`zu` / `zutest` / `zuregtest`) whose sole non-Metadata Item is Typecode
  `0x05` (`scheme = 0x00`, `1,612` bytes).
* **PIR-discovery hybrid address (`zpir`):** Revision 2 shielded-only
  PIR-discovery Unified Address (`zpir` / `zpirtest` / `zpirregtest`) whose
  sole non-Metadata Item is Typecode `0x05` (`scheme = 0x00`, `1,612` bytes).

Container placement, Revision 2 Metadata Item co-existence, sole non-Metadata
Item rejection, and unrecognized-scheme preservation rules are specified
normatively in [^zip-316-pq-hybrid]. Conforming hybrid senders and address
parsers MUST reject Typecode `0x05` in any Revision 0 (`u`) or Revision 2 `tu`
Unified Address, any `zpir` Unified Address that does not carry Typecode
`0x05` as its sole non-Metadata Item or that carries any unrecognized
`MUST-understand` Metadata Item (future incompatible discovery tag versions on
`zpir` MUST use a `MUST-understand` Metadata Item so v1 senders fail closed),
any rejected Unified Address container, and any Typecode `0x05` receiver with
an unrecognized `scheme` or invalid length (not `1,612` bytes for
`scheme 0x00`). On any such rejection, senders MUST NOT fall back to random
tag bytes, `tag_0`, companion receivers, or ECDH-only delivery.

Every typecode `0x05` receiver has the same binary layout in both `zu` and
`zpir`, beginning with the 43-byte raw Ironwood address `d(11) || pk_d(32)`
[^protocol-orchard-addr], followed by a 1-byte delivery `scheme` at offset
`43` and scheme-specific data from offset `44`:

```text
typecode 0x05 receiver = address(43) || scheme(1) || scheme_data(...)
```

| `scheme` | Name | `scheme_data` | Total length (`zu` and `zpir`) | Sender `payload[1658..1690]` |
| --- | --- | --- | ---: | --- |
| `0x00` | Inline ML-KEM-1024 | `ek` (1,568 B) | `1,612` B | 32 fresh CSPRNG bytes (`zu`); `tag_0` or `tag_c` (`zpir`) |
| `0x01..=0xFF` | Reserved / future Pallas-hybrid schemes (e.g., short PKI-PIR `D(32) \|\| rank_index(4)` = `80` B [^pki-pir], Xiphos `pk_d^X(992)` = `1,036` B [^full-pq-privacy]) | Scheme-defined | Scheme-defined ($\ge 44$ B) | Refuse to pay if unrecognized |

Because `scheme` selects only how the sender obtains and uses the PQ key while
the `zu` vs. `zpir` prefix selects the discovery-tag mode, future schemes such
as short PKI-PIR receivers (`80` B total, `166`–`168` Bech32m chars) compose
orthogonally with both `zu` and `zpir`.

Every conforming sending wallet, including non-PIR wallets that only issue
standard `zu` addresses, MUST support paying `scheme 0x00` receivers on both
`zu` (random tag bytes) and `zpir` (computing `tag_0` on first contact or when
stateless, and SHOULD compute bilateral `tag_c` on subsequent payments when
local or `ovk`-recovered channel state is available, without needing to
implement PIR itself). Mode selection is keyed strictly on the validated `zu`
vs. `zpir` prefix (and absence of unrecognized `MUST-understand` Metadata Items
on `zpir`).

Before accepting or encapsulating to a `scheme 0x00` receiver, validating
Consumers and senders MUST validate both components and refuse the receiver on
any failure:

* **Canonical Ironwood address (`address[0..43] = d || pk_d`).** Verify per
  [^protocol-orchard-addr] and [^protocol-orchard-keys] that
  $\mathsf{abst}_{\mathbb{P}}(\underline{\mathsf{pk\_d}}) \notin \{\bot, \mathcal{O}_{\mathbb{P}}\}$
  (canonical non-identity Pallas point in $\mathbb{P}^*$; note that
  $\mathsf{DiversifyHash}^{\mathsf{Orchard}}(\underline{\mathsf{d}})$ is total
  into $\mathbb{P}^*$).
* **ML-KEM-1024 encapsulation key (`ek`, FIPS 203 § 7.2 [^fips-203]).**
  Interpret the leading 1,536 bytes as 1,024 unsigned 12-bit little-endian
  integers, each strictly less than `3,329` (the trailing 32-byte seed is
  unconstrained). As defense in depth against degenerate-key watermarking,
  parsers and senders MUST also reject trivially degenerate `ek` values whose
  leading 1,024 coefficients are all equal (including all-zero `t = [0x00]x1536`).

Wallets issue external hybrid receivers to payers (`zu` for full-scanning mode
or `zpir` for PIR-discovery mode per the wallet's configured scanning mode),
MUST allocate external diversifier indices `j` from a single persisted
monotonic counter shared across `zu`, `zpir`, and classical issuance so the
same index `j` is never issued as both `zu` and `zpir` (advancing to the next
unused index when switching scanning modes), MUST record every external
diversifier index `j` issued as Typecode `0x05` as hybrid-only, and MUST pay
hybrid self-change strictly to internal index `j = 0` (where `change_tag_k` or
32 random tag bytes apply).

## Discovery tags

Every hybrid output populates the 32-byte slot `payload[1658..1690]` according
to whether the recipient address uses the `zu` or `zpir` prefix
[^zip-316-pq-hybrid]. All structured tag derivations below use the 32-byte
$\underline{\mathsf{genesis\_hash}}$ defined in [Constants] (internal `SHA256d`
wire byte order) and `ek` digest $\underline{\mathsf{D}}$ matching [^pki-pir].

### Standard external receivers (`zu`)

When paying any valid Revision 2 `zu` Unified Address carrying a `scheme 0x00`
receiver, senders MUST fill `payload[1658..1690]` with 32 fresh uniform random
bytes from a CSPRNG. No discovery tag state is maintained for `zu` payments.

### First-contact tag for PIR receivers (`zpir`)

Every conforming sending wallet, including non-PIR wallets that only issue
standard `zu` addresses, MUST support paying `zpir` addresses carrying
`scheme 0x00` by computing `tag_0` on first contact (and as a stateless
fallback when no channel state is locally stored or recovered via `ovk`) and
SHOULD emit `tag_c` on subsequent payments when channel state is available,
without needing to implement PIR itself. For an initial or stateless payment
to a `zpir` receiver $(\underline{\mathsf{d}}, \underline{\mathsf{pk\_d}}, \underline{\mathsf{ek}})$,
senders MUST set `tag = tag_0`:

$$\begin{aligned}
\underline{\mathsf{D}} &= \mathsf{BLAKE2b\text{-}256}(\text{"ZakuraIwDiscTag1"},\; \text{"zcash/ironwood/registry/v1/ek\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}} \mathbin{\|} \underline{\mathsf{ek}}) \\
\mathsf{tag}_0 &= \mathsf{BLAKE2b\text{-}256}(\text{"ZakuraIwDiscTag1"},\; \text{"zcash/ironwood/discovery/v1/first-contact\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}} \mathbin{\|} \underline{\mathsf{d}} \mathbin{\|} \underline{\mathsf{pk\_d}} \mathbin{\|} \underline{\mathsf{D}})
\end{aligned}$$

The 16-byte PIR lookup prefix for a first-contact tag is `tag_0[0..16]`.
Unlike `tag_c` and `change_tag_k`, `tag_0` does not depend on `cmx`;
recipients verify a candidate first-contact tag by constant-time 32-byte
equality `payload[1658..1690] == tag_0`.

### Bilateral follow-up channel tag (`tag_c`)

An initial `tag_0` payment to a `zpir` receiver establishes a bilateral
channel keyed by that payment's 32-byte hybrid note encryption key
$\underline{\mathsf{K}}_0$ (`K` from [Note encryption]). The recipient learns
$\underline{\mathsf{K}}_0$ upon decrypting the first-contact note, and the
sender either retains it or recovers it from `outCiphertext` via `ovk`
([Sender recovery]). Both parties derive the 32-byte channel secret:

$$\underline{\mathsf{channel\_secret}} = \mathsf{BLAKE2b\text{-}256}(\text{"ZakuraIwChanSec1"},\; \underline{\mathsf{K}}_0)$$

For each follow-up payment along that channel, a stateful sender with local or
`ovk`-recovered channel state SHOULD assign a strictly increasing 64-bit
counter $c \ge 1$ (encoded as 8-byte little-endian $c_{\text{u64 LE}}$,
incrementing sequentially in JoinSplit-then-output order when one transaction
contains multiple `tag_c` outputs to the same address), compute the final
JoinSplit layout and the new output's extracted note commitment
$\underline{\mathsf{cmx}}$ first, and derive `tag_c` as a 16-byte predictable
lookup prefix concatenated with a 16-byte commitment-bound suffix:

$$\begin{aligned}
\mathsf{lookup}_c &= \mathsf{BLAKE2b\text{-}256}(\text{"ZakuraIwDiscTag1"},\; \text{"zcash/ironwood/discovery/v1/channel\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}} \mathbin{\|} \underline{\mathsf{channel\_secret}} \mathbin{\|} c_{\text{u64 LE}})[0..16] \\
\mathsf{bind}_c &= \mathsf{BLAKE2b\text{-}256}(\text{"ZakuraIwDiscTag1"},\; \text{"zcash/ironwood/discovery/v1/channel-bind\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}} \mathbin{\|} \underline{\mathsf{channel\_secret}} \mathbin{\|} c_{\text{u64 LE}} \mathbin{\|} \underline{\mathsf{cmx}})[0..16] \\
\mathsf{tag}_c &= \mathsf{lookup}_c \mathbin{\|} \mathsf{bind}_c
\end{aligned}$$

The sender MUST write `tag_c` into `payload[1658..1690]` before computing
`entry_hash` and the new output's note key `K`. Counter and channel rules:

* **Anchor confirmation.** Senders MUST NOT emit `tag_c` on a channel until
  the anchor `tag_0` transaction is mined, and SHOULD wait for reorg safety
  before emitting `tag_c` unless the follow-up transaction chains on a spent
  change output of that anchor transaction.
* **Counter monotonicity, gap-window ceiling, and rollback.** Senders emitting
  `tag_c` MUST NOT reuse a counter $c$ across two transactions that could both
  be mined, and MUST persist reserved counters (together with pending
  transaction IDs and expiry heights) before broadcast so restarts and unmined
  transactions do not collide. Senders MUST keep allocated counters within
  `highest_mined_c + CHANNEL_GAP_WINDOW` (counters `1..=20` before the first
  mined follow-up); when `CHANNEL_GAP_WINDOW = 20` is exhausted, a stateful
  sender MUST either defer broadcast until pending transactions confirm or
  expire, or fall back to `tag_0`. On chain rollback, senders MUST demote
  rolled-back `tag_c` transactions that remain mineable to pending (retaining
  their reserved counters until their expiry height passes or a conflicting
  spend is confirmed, rather than discarding and reusing them) and MUST treat
  any channel whose anchor `tag_0` transaction is no longer mined as inactive
  (falling back to `tag_0` until the anchor is re-mined). A stateless sender
  lacking local or `ovk`-recovered channel state (for example, a
  transparent-funded send omitting `ovk`) MUST fall back to `tag_0`.
* **Multiple channels per address and `ovk` restoration.** An address can hold
  multiple concurrent channels (one per decrypted `tag_0` payment). Restoring
  channel state via `ovk` requires the full `1,690`-byte `payload`s (or
  retained `payload[1658..1690]` tags together with the recipient `ek`) so the
  sender can distinguish `tag_0` anchors from `tag_c` follow-ups and locate
  the highest mined counter; if only 32-byte `entry_hash` digests are
  available, the sender MUST fall back to `tag_0`. When full payloads (or
  retained tags and `ek`) are available, the sender MUST select its most recent
  mined `tag_0` payment to that address—tie-breaking by
  `(block_height, tx_index_in_block, joinsplit_then_output_index)`—as the
  active channel anchor, derive `channel_secret` from its `K_0`, scan
  subsequent mined outputs using `CHANNEL_GAP_WINDOW = 20` (plus up to `20`
  skipped counters) to recover the highest mined $c$, and resume at $c + 1$.
* **Recipient lookahead and `tag_0`-flooding bounds.** Recipients watching an
  open channel MUST precompute `lookup_c` for the next
  `CHANNEL_GAP_WINDOW = 20` counters past the highest seen counter (`1..=20`
  initially) plus up to `20` skipped counters (evicting the lowest-numbered
  skipped counter if more than `20` are outstanding), and MUST verify all 32
  bytes of `tag_c` against `cmx` in constant time before decapsulating. To
  bound `tag_0`-flooding denial-of-service from unauthenticated dust outputs
  sent to a published `zpir` address, recipients SHOULD enforce a
  bounded, evictable channel-watch capacity (for example, requiring a minimum
  value threshold or LRU eviction of inactive channels) and rely on full
  scanning to recover payments on evicted channels.

### Self-change tag (`change_tag_k`)

Internal self-change tag mode is controlled by wallet policy on internal index
`j = 0`, independent of external `zu` / `zpir` prefixes. For internal
self-change outputs
(always targeting internal index `j = 0`), PIR-enabled wallets MUST compute the
final JoinSplit output ordering and extracted note commitment
$\underline{\mathsf{cmx}}$ first, assign a strictly increasing 64-bit counter
$k \ge 0$ (encoded as 8-byte little-endian $k_{\text{u64 LE}}$, incrementing
sequentially across sharded change outputs in JoinSplit-then-output order), and
write `tag = change_tag_k` into `payload[1658..1690]` before computing
`entry_hash` and `K`:

$$\begin{aligned}
\mathsf{change\_lookup}_k &= \mathsf{BLAKE2b\text{-}256}(\text{"ZakuraIwDiscTag1"},\; \text{"zcash/ironwood/discovery/v1/change\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}} \mathbin{\|} \underline{\mathsf{change\_tag\_key}} \mathbin{\|} k_{\text{u64 LE}})[0..16] \\
\mathsf{change\_bind}_k &= \mathsf{BLAKE2b\text{-}256}(\text{"ZakuraIwDiscTag1"},\; \text{"zcash/ironwood/discovery/v1/change-bind\textbackslash0"} \mathbin{\|} \underline{\mathsf{genesis\_hash}} \mathbin{\|} \underline{\mathsf{change\_tag\_key}} \mathbin{\|} k_{\text{u64 LE}} \mathbin{\|} \underline{\mathsf{cmx}})[0..16] \\
\mathsf{change\_tag}_k &= \mathsf{change\_lookup}_k \mathbin{\|} \mathsf{change\_bind}_k
\end{aligned}$$

Self-change counter and restoration rules:

* **Counter monotonicity, persistence, and rollback.** Wallets emitting
  `change_tag_k` MUST NOT reuse a counter $k$ across two transactions that
  could both be mined, and MUST persist reserved counters (together with
  pending transaction IDs and expiry heights) before broadcast so crashes,
  restarts, and unmined transactions do not collide. On chain rollback, wallets
  MUST retain reserved counters of rolled-back transactions that remain
  mineable as pending until their expiry height passes or a conflicting spend
  is confirmed, rather than discarding and reusing them.
* **Gap-window ceiling.** Wallets emitting `change_tag_k` MUST keep allocated
  counters within `highest_mined_k + CHANNEL_GAP_WINDOW` (counters `0..=19`
  before the first mined self-change output). If building additional
  self-change outputs (for example, under multi-note change sharding with
  multiple pending transactions) would exceed that ceiling, the wallet MUST
  either defer broadcast until pending transactions mine or expire, or fall
  back to 32 fresh uniform random tag bytes for those outputs. Self-change
  outputs carrying random tag bytes are invisible to PIR-only seed restore and
  require full scanning to recover.
* **Multi-device single-writer assumption and duplicate-counter scanning.**
  Deterministic `change_tag_k` allocation assumes a single coordinated writer
  per account seed. Wallets sharing a seed across uncoordinated devices MUST
  NOT emit `change_tag_k` unless counters are coordinated or partitioned, and
  SHOULD instead fill `payload[1658..1690]` with 32 fresh uniform random bytes.
  On seed restore or PIR discovery, wallets holding `change_tag_key` MUST watch
  `change_lookup_k` over `CHANNEL_GAP_WINDOW = 20` counters past the highest
  seen counter (`0..=19` initially) plus up to `20` skipped counters (evicting
  the lowest-numbered skipped counter if more than `20` are outstanding), MUST
  verify all 32 bytes of `change_tag_k` against `cmx` in constant time before
  decapsulating with `dk_{1,0}`, and SHOULD retain recently matched counters
  against duplicate-prefix collisions (or fall back to full scanning) rather
  than retiring a counter after a single match.
* **Non-PIR wallets.** Non-PIR wallets MAY emit `change_tag_k` (following all
  counter rules above to support future PIR restoration) or fill
  `payload[1658..1690]` with 32 fresh uniform random bytes.

## Kemeleon § 5.1 ciphertext encoding and retry loop

Ciphertexts use `Kemeleon.EncodeCtxtR` and `Kemeleon.DecodeCtxtR` from § 5.1 of
`draft-irtf-cfrg-kemeleon-02` [^kemeleon-02] for ML-KEM-1024
($k=4, n=256, q=3{,}329, d_u=11, d_v=5$, $b = 11{,}981$, 3 randomized unused
top bits in byte `0`, `1,658`-byte output, success probability $\approx 0.572$,
expected `1.75` attempts).

* **Sender retry loop.** Given validated `ek`, loop `attempt = 1 .. MAX_ENCAPS_ATTEMPTS`
  (`64`): sample fresh 32-byte CSPRNG `m`, compute `(ss, c) = ML-KEM.Encaps_internal(ek, m)`,
  and run `Kemeleon.EncodeCtxtR(c)` per [^kemeleon-02] § 5.1 with fresh secret
  CSPRNG randomness. `SamplePreimage`, `VectorEncodeR` (11,982-bit
  intermediate arithmetic), the $\text{msb}(r)$ check, and all 256 $c_2$
  zero-rejection checks MUST execute in fixed-width constant time before
  branching on accept or reject. All randomness for `SamplePreimage`,
  `IntegerRandomizeUnused`, and $c_2$ zero checks MUST be kept secret and
  discarded after encoding (on both success and rejection). If `EncodeCtxtR`
  rejects, discard `(m, ss, c, encoded_ct)` and retry with fresh `m`—the
  sender MUST NOT re-run `EncodeCtxtR` on a rejected `c`. Wallets SHOULD build
  all transaction outputs before broadcast and avoid exposing fine-grained
  retry latency. If all `64` attempts reject, abort and report an error.
* **Recipient decoding.** Compute `c = Kemeleon.DecodeCtxtR(payload[0..1658])`
  per [^kemeleon-02] § 5.1 in one deterministic non-failing pass (`1,658` B ->
  `1,568` B raw `c`). `VectorDecodeR` SHOULD use fixed-width arithmetic for
  defense in depth.

## Note encryption

For a Variant 1 `(4, 1)` `IronwoodJoinSplit` output whose opaque payload is
`payload` (`1,690` bytes, `encoded_ct || tag`), with `ephemeralKey`, note
commitment `cmx`, paired JoinSplit input nullifier `rho` (32-byte wire encoding,
restarting at output index `0` per JoinSplit), scoped outgoing viewing key
`ovk_use` (external `ovk` or `ovk_internal`), and ML-KEM-1024 shared secret
`ss`:

$$\begin{aligned}
\mathsf{native\_key}   &= \mathsf{KDF}^{\mathsf{Orchard}}(\mathsf{sharedSecret}, \mathsf{ephemeralKey}) \\
\mathsf{ock}           &= \mathsf{BLAKE2b\text{-}256}(\text{"Zcash\_IrnJSplOck"},\; \mathsf{ovk\_use} \mathbin{\|} \mathsf{rho} \mathbin{\|} \mathsf{cmx} \mathbin{\|} \mathsf{ephemeralKey}) \\
\mathsf{entry\_hash}   &= \mathsf{BLAKE2b\text{-}256}(\text{"ZTxIdIrnPaylLeaf"}, \mathsf{payload}) \\
\mathsf{context\_hash} &= \mathsf{BLAKE2b\text{-}256}(\text{"ZcashIwDlvHybCtx"}, \mathsf{HybridContext}) \\
\mathsf{K}             &= \mathsf{BLAKE2b\text{-}256}(\text{"ZcashIwDlvHybKDF"}, \mathsf{native\_key} \mathbin{\|} \mathsf{ephemeralKey} \mathbin{\|} \mathsf{ss} \mathbin{\|} \mathsf{cmx} \mathbin{\|} \mathsf{entry\_hash} \mathbin{\|} \mathsf{context\_hash}) \\
\mathsf{ock}'          &= \mathsf{BLAKE2b\text{-}256}(\text{"ZcashIwDlvHybOck"}, \mathsf{ock} \mathbin{\|} \mathsf{entry\_hash} \mathbin{\|} \mathsf{context\_hash})
\end{aligned}$$

Here `sharedSecret` is `KA^Orchard.Agree(esk, pk_d)` for the sender and
`KA^Orchard.Agree(ivk, epk)` for the recipient [^protocol-ibsd]. `ovk_use`,
`rho`, `cmx`, `ephemeralKey`, and `ss` are each 32 bytes in wire encoding, and
`payload` is all `1,690` bytes (`encoded_ct || tag`). Because `ock` binds the
unique paired input nullifier `rho` alongside `cmx`, `ephemeralKey`, and
`entry_hash`, distinct outputs (including dummies and retried transaction
builds with fresh `rseed` and `m`) derive independent `ock'` keys under the
fixed all-zero 12-byte nonce.

For a hybrid note, `encCiphertext` encrypts the Ironwood note plaintext
(lead byte `0x03`, with `esk`, `epk`, `rcm`, and `psi` derived from `rseed`
and `rho` as for any Ironwood note [^ironwood-joinsplit]) under `K` using
IETF ChaCha20-Poly1305 with `nonce = [0x00]x12` and empty associated data.
With `ovk_use`, `outCiphertext` encrypts `pk_d || K` (64 bytes) under `ock'`
with the same ChaCha20-Poly1305 parameters (`nonce = [0x00]x12`, empty
associated data). When `ovk_use` is absent, `outCiphertext` MUST be 80 fresh
uniform random bytes from a CSPRNG; senders MUST NOT substitute `[0x00]x32` or
any publicly known `ovk_use`, as doing so makes `ock'` publicly computable and
exposes `K`. Each derived `K` and `ock'` MUST encrypt at most one plaintext
under the fixed all-zero 12-byte nonce. Every other output uses ordinary
Ironwood note encryption, with `ovk` / `ovk_internal` for payments and random
`outCiphertext` for non-payments.

## Sending

Conforming wallets MUST pay hybrid receivers in Variant 1 `(4, 1)`
`IronwoodJoinSplit` bundles [^opaque-payloads] and apply this section
to every Variant 1 bundle (enumerating outputs in JoinSplit-then-output order;
unpaired spends such as `KeySwitch10x2` inputs `2..9` emit no outputs or
payloads):

* **Hybrid output (payment, zero-value memo output targeting a hybrid
  receiver, or self-change).** Validate `ek` (FIPS 203 § 7.2 and
  non-degeneracy), populate the 32-byte `tag` per [Discovery tags] (32 random
  bytes for `zu`; `tag_0` or `tag_c` for `zpir`; `change_tag_k` or 32 random
  bytes for change), run the Kemeleon § 5.1 retry loop for `(ss, encoded_ct)`,
  set `payload = encoded_ct || tag` (`1,690` B), derive `K` from `ss`, and
  encrypt under `K` ([Note encryption]).
* **Every other output** (ECDH-only outputs and zero-value dummy/padding
  outputs). Senders MUST attach a `1,690`-byte uniform dummy payload from a
  CSPRNG (no throwaway encapsulation is needed) and encrypt ordinarily per
  [^ironwood-joinsplit] (using uniform random `encCiphertext` and 80-byte
  random `outCiphertext` for zero-value dummy/padding outputs as specified by
  [^ironwood-joinsplit]).

Sender rules:

* MUST NOT send ECDH-only payments to hybrid receivers (even beside a hybrid
  output).
* MUST support paying `scheme 0x00` receivers on both `zu` and `zpir`
  ([Discovery tags]): reject Typecode `0x05` in Revision 0 or `tu` addresses
  and reject any `zpir` address carrying an unrecognized `MUST-understand`
  Metadata Item or non-`0x05` receiver (and MUST NOT fall back to 32 random
  tag bytes or `tag_0`), fill `payload[1658..1690]` with 32 random bytes when
  paying `zu`, compute `tag_0` on first contact (or when stateless) when
  paying `zpir`, and SHOULD compute `tag_c` on subsequent payments when local
  or `ovk`-recovered channel state is available, even if the sending wallet
  only issues standard `zu` addresses and does not implement PIR itself.
* MUST draw fresh secret CSPRNG randomness for each encapsulation attempt,
  Kemeleon § 5.1 encoding step, and uniform dummy payload.
* MUST NOT encrypt the same note, payload, and context twice with different
  `ss` ([Outgoing cipher key and the fixed nonce]).
* MUST pay Variant 1 self-change as a hybrid note to its internal hybrid
  receiver.
* SHOULD set external `ovk` on payments and `ovk_internal` on change; when
  `ovk` is omitted (such as on transparent- or other-pool-funded sends),
  senders MUST fill `outCiphertext` with 80 fresh CSPRNG bytes and MUST NOT
  substitute `[0x00]x32` or any publicly known `ovk_use`.

Coinbase transactions MUST NOT use hybrid encryption (ZIP 213 [^zip-0213]
requires zero-`ovk` recovery, and Variant 1 `(4, 1)` JoinSplits are forbidden in
coinbase transactions), and builders MUST reject hybrid coinbases.
Variant 0 coinbases carry ordinary ECDH outputs with no opaque payloads;
wallets receiving mining rewards MUST use a dedicated non-hybrid coinbase
address rather than a hybrid-only diversifier.
Per [^opaque-payloads], each `1,690`-byte JoinSplit output payload adds `4`
ZIP 317 logical actions (`ceil(1690 / 500) = 4`, separate from the base
JoinSplit cost: `8` additional LA for a `2×2` payment or `10×2` key switch,
`20` additional LA for a `5×5` payment).

## Receiving

### Watched key set and recovery gap window

Payment Discovery PIR wallets [^payment-discovery] watch 16-byte lookup prefixes
(`tag_0[0..16]`, `lookup_c`, and—when holding `change_tag_key`—`change_lookup_k`),
verify full 32-byte tags in constant time (exact equality for `tag_0`, and
`cmx`-bound verification for `tag_c` and `change_tag_k`), and run
`Kemeleon.DecodeCtxtR` / `ML-KEM.Decaps` only on verified entries using the
matched `dk_{0,j}` (for `tag_0`/`tag_c`) or `dk_{1,0}` (for `change_tag_k`).
Scanning-only and seed-restoring wallets MUST scan ahead at least
`RECOVERY_GAP_WINDOW = 10` consecutive unused external diversifier indices
(ZIP 333 $W_{\text{external}} = 10$ [^zip-0333]), advancing the external window
on any received output at index `j` (hybrid or legacy ECDH) so migrated
accounts with prior legacy diversifiers do not miss later hybrid receivers.
Full-viewing-key wallets (not external UIVKs) MUST also scan internal index
`j = 0` during full scanning, and when using PIR discovery or restore MUST
watch `change_tag_k` over `CHANNEL_GAP_WINDOW = 20` counters past the highest
seen counter (plus up to `20` skipped counters).

When restoring from seed (or importing a watch-only `uvi` UIVK) without local
address-issuance records, wallets MUST treat any external diversifier index `j`
at which a hybrid note has been observed (and all external indices if an
account-level hybrid-only policy is enabled) as hybrid-only, and MUST treat
internal index `j = 0` as hybrid-only for outputs mined after the first
observed hybrid self-change output (or after a configured hybrid-adoption
birthday height), while preserving spendability of earlier pre-hybrid ECDH-only
outputs.

### JoinSplit output trial decryption

Given an Ironwood output (full JoinSplit output with its paired JoinSplit input
nullifier as `rho`, restarting at `0` per JoinSplit, or compact 52-byte prefix),
bundle variant, `1,690`-byte `payload` (mandatory for Variant 1 `(4, 1)`
outputs; absent for Variant 0), and coinbase status:

1. Parse `epk = abst_P(ephemeralKey)`. If `epk ∈ {⊥, O_P}`, reject
   the output (no match) without calling `KA^Orchard.Agree`.
2. If Variant 1 `(4, 1)`, verify that the `1,690`-byte `payload` is present
   (if a light-client RPC or server omits `payload` for a Variant 1 output,
   wallets MUST fail or retry fetching the payload and MUST NOT silently fall
   back to ECDH-only decryption), then decode
   `c = Kemeleon.DecodeCtxtR(payload[0..1658])` once for the output.
3. For external then internal scope (skipping internal scope for an external UIVK):
    1. If `c` exists, for each watched `dk_{scope,j}` in that scope (or the
       tag-matched `dk_{scope,j}`): compute `ss = ML-KEM.Decaps(dk_{scope,j}, c)`
       and `K` ([Note encryption]), then decrypt `encCiphertext`:
       * **Full output:** IETF ChaCha20-Poly1305 with key `K`,
         `nonce = [0x00]x12`, and empty associated data.
       * **Compact 52-byte prefix:** IETF ChaCha20 with key `K`,
         `nonce = [0x00]x12`, and initial block counter `1` (equivalently byte
         offset `64` from block `0`, with no further skip).
       Parse the plaintext using paired input nullifier `rho`, verify
       `leadByte == 0x03` and `d == d_{scope,j}`, derive `(rcm, psi, esk)` from
       `(rseed, rho)`, and verify that the recomputed `cmx` and `ephemeralKey`
       match the output (for both full and compact decryption). On match,
       return a credited hybrid note (full) or unauthenticated hybrid candidate
       (compact) and stop.
    2. If hybrid decryption missed and no ordinary match exists yet, run ordinary
       trial decryption with `ivk` and retain any match.
4. If ordinary matched, return an unauthenticated candidate (compact). On full
   outputs, credit if the output targets a legacy non-hybrid-only diversifier
   (including Variant 0 coinbase outputs paid to a legacy non-hybrid-only
   diversifier) or a pre-hybrid Variant 0 or Variant 1 ECDH-only output mined
   prior to that diversifier's hybrid-only designation (including pre-hybrid
   internal `j = 0` self-change); otherwise mark refused (including Variant 0
   coinbase outputs sent to a hybrid-only diversifier).
5. Otherwise no match.

Implementations SHOULD reuse `Kemeleon.DecodeCtxtR(payload[0..1658])` and
`entry_hash` across candidate keys. Strictly for `zpir` receivers and
`change_tag_k`-tagged self-change, implementations MAY pre-filter by matching
`payload[1658..1674]` against watched 16-byte lookups and verifying full
`payload[1658..1690]` in constant time (exact equality for `tag_0`, or
`cmx`-bound verification for `tag_c` and `change_tag_k`) before
`ML-KEM.Decaps` (and MAY optionally trial-decapsulate without tag filtering
when restoring against non-conforming senders). Implementations MUST NOT apply
tag pre-filtering to standard `zu` receivers or random-tag self-change
outputs, whose tag slots contain uniform random bytes.

Per ZIP 307 [^zip-0307], compact 52-byte scanning omits Poly1305 and yields
candidates only. Wallets MUST NOT credit balance or grant coinbase exemption
from block position alone. Confirm every candidate on the full transaction
(coinbase status, height, memo, Poly1305 tag). Failed Poly1305 authentication
rejects the candidate outright (never credited or shown as refused).

Recipient rules:

* MUST NOT credit refused notes on hybrid-only diversifiers (including Variant
  0 coinbase outputs targeting a hybrid-only diversifier).
* SHOULD display refused notes distinctly and suppress or clearly mark untrusted
  memos on refused notes against phishing.
* MAY allow sweeping refused notes only under safe isolation rules: sweeps
  MUST target either the wallet's internal hybrid receiver (`j = 0`, using 32
  uniform random tag bytes or `change_tag_k`) or a fresh, unshared `zu`
  receiver, MUST NOT target a `zpir` address or emit `tag_0`, MUST NOT co-spend
  refused notes with spendable notes (forbidding dust sweeps that cannot
  self-fund Variant 1 fees), SHOULD NOT co-spend multiple refused notes
  together, and SHOULD randomize sweep timing.
* MUST use constant-time `ML-KEM.Decaps`, and SHOULD keep external behavior
  (requests, timing, sender responses) independent of decryption success beyond
  what scanning reveals today.

## Sender recovery

The holder of `ovk` (external) or `ovk_internal` (change), including any holder
of `raw_fvk`, recovers an output given the JoinSplit output, its paired
JoinSplit input nullifier `rho` (32-byte wire encoding), and either the full
`1,690`-byte `payload` or its 32-byte `ZTxIdIrnPaylLeaf` digest `entry_hash`:

1. If `payload` or `entry_hash` is present, compute `entry_hash` (when given
   `payload`), derive `ock` (using `ovk_use`, `rho`, `cmx`, `ephemeralKey`) and
   `ock'` as in [Note encryption], decrypt `outCiphertext` under `ock'` (IETF
   ChaCha20-Poly1305, `nonce = [0x00]x12`, empty associated data) to
   `pk_d || K`, verify canonical $\mathsf{abst}_{\mathbb{P}}(\underline{\mathsf{pk\_d}}) \notin \{\bot, \mathcal{O}_{\mathbb{P}}\}$, decrypt
   `encCiphertext` under `K` (same AEAD parameters), verify `leadByte == 0x03`,
   derive `(rcm, psi, esk)` from `(rseed, rho)`, and verify that the recomputed
   `cmx` and `ephemeralKey` (from `esk` and `DiversifyHash^Orchard(d)`) match
   the output. On match, return as a hybrid note.
2. Otherwise, or if step 1 fails, attempt ordinary recovery with `ovk` / `ovk_internal`.

Recovery reads `K` directly without KEM secrets and MUST NOT be presented as
proof that the recipient can decrypt the note. Note that `entry_hash`-only
recovery suffices to recover outgoing note plaintexts and `K`, whereas
restoring `tag_c` bilateral channel state additionally requires `payload`
(or retained `payload[1658..1690]` tags) and recipient `ek` per
[Bilateral follow-up channel tag (`tag_c`)].


# Rationale

## Key hierarchy

Deriving per-diversifier ML-KEM-1024 keys from the account's NU9 Ironwood full
viewing key `raw_fvk` via scope-separated `kem_ivk_root_scope` keeps a single
balance per account, allows full-viewing-key holders to view both ordinary and
hybrid payments without spending authority, and avoids intra-account
linkability across receivers. Separating `kem_ivk_root_0` from `kem_ivk_root_1`
also enables exporting a 97-byte incoming-only viewing key for external
payments without revealing `nk`, `ovk`, or change keys. Discovery tags keep
normal scanning $O(1)$ per output for PIR wallets, while restoring from seed
without stored state uses the 10-address recovery gap window aligned with ZIP
333 [^zip-0333].

Sharing a single ML-KEM-1024 key per account would avoid the recovery gap
window and keep blind scanning to one decapsulation per output, but would link
all receivers belonging to the same account.

## Why per-diversifier ML-KEM-1024 instead of native PQ diversification

A natively diversifiable post-quantum KEM such as Xiphos [^xiphos]
[^full-pq-privacy] allows a single secret key to trial-decrypt outputs across
an unbounded set of unlinkable addresses in constant work per output,
preserving stateless seed restoration and sparse time-based diversifier
indices. That advantage, however, optimizes linear trial decryption—a sync
model that does not scale to post-quantum Zcash regardless of the KEM.
Post-quantum ciphertexts (`~1.1–1.7 KB` per output, roughly `7×–11×` the
`148`-byte compact Orchard action) hit mobile bandwidth limits even for a
single key ($K = 1$). Because Xiphos cannot safely use 52-byte compact
prefixes without turning full-transaction fetches into a KEM decryption
oracle, linear scanning downloads over `5 GB/month` at `100,000` outputs/day
under either ML-KEM-1024 (`~5.5 GB/month`) or Xiphos (`~5.2–6.4 GB/month`).
Long-term Zcash sync architectures already move wallets away from chain-wide
linear trial decryption—toward Ironwood Discovery PIR [^payment-discovery] now
and out-of-band oblivious sync in Tachyon—where a `~39.4 KiB` warm Discovery
PIR query per `2,048`-output span crosses over linear scanning around
`50–84` outputs/day even for a single address.

Once wallets transition to tag-indexed PIR, native diversification no longer
delivers the property it was designed for. Randomized post-quantum ciphertexts
carry no predictable lookup bits for an untrusted PIR server, so sublinear
discovery still requires per-address discovery tags (`tag_0` and `tag_c`) and
sequential index tracking rather than sparse Unix-timestamp indices
($\approx 1.8 \times 10^9$), whether the underlying KEM is ML-KEM-1024 or
Xiphos. The practical operational cost of per-diversifier keys—maintaining a
persisted sequential address counter and restoring via a gap window
($W_{\text{external}} = 10$)—is also already specified in ZIP 333 [^zip-0333]
for post-quantum transparent receivers (ZIP 273 [^zip-0273]).

Against that narrow benefit, native diversification carries a substantial and
asymmetric security cost. This is not an objection to Module-LWR itself, which
has over a decade of public cryptanalysis through Saber and comparable
Core-SVP justification to Module-LWE. Rather, native diversification does not
reduce cleanly to standard single-key Module-LWR or standard Fujisaki–Okamoto
(FO) KEM-DEM composition. Reusing one secret vector across $M$ diversified
matrices shifts the hardness assumption from single-key Module-LWR
(`768`–`1,024` samples) to roughly $10^9$-sample multi-key Decision-MLWR at
$M = 10^6$, and even at an `8×` larger rounding ratio (Kopis-1280)
Lean-checked MLWE-to-MLWR key-recovery reductions fall below 128-bit
post-quantum security by just $M = 2$ keys [^mlwr-reductions]. Sharing one
secret also magnifies decryption-failure risk: in lattice KEMs, decryption
failures can leak secret-key information under chosen-ciphertext attacks, so
every failure across all $M$ diversified addresses attacks the same account
secret rather than being isolated to a single key. More fundamentally, because
the recipient does not know the diversifier `d` before decapsulating, Xiphos
omits the public-key hash from its key derivation and inverts FO validation,
passing a provisional key into the wallet's AEAD closure *before*
re-encryption checks `c == c'`. External Lean 4 formal verification of Xiphos
[^xiphos-fv] [^mlwr-reductions] has machine-checked classical random-oracle
security only under a restricted selective-challenge model, while full
adaptive chosen-ciphertext security and an end-to-end quantum random-oracle
(QROM) IND-CCA2 proof remain open.

Even if those open proof obligations were closed, inverted FO permanently
couples KEM key safety to every wallet's AEAD implementation and execution
environment. Even with deferred note-check ordering (U-12 in
[^xiphos-prototype]), the AEAD decryption step must still run *before* the
re-encryption check `c == c'` in order to recover the diversifier `d`. Any
timing or microarchitectural side channel before that check—including
microarchitectural timing leaks observed on Apple Silicon without
data-independent timing controls (such as ARM `DIT`) even in branchless code
[^xiphos-fv]—turns decapsulation into a plaintext-checking oracle against the
shared account secret. By contrast, FIPS 203 ML-KEM-1024 [^fips-203] completes
FO validation strictly before releasing `ss`, confining constant-time and
hardware timing requirements to audited KEM and Kemeleon libraries while
keeping wallet AEAD, note parsing, and application code completely post-FO
across mobile, desktop, web, and hardware signers.

Finally, when evaluated on the same independent-key footing (without native
diversification), ML-KEM-1024 with Kemeleon matches or outperforms Kopis-1024
in multi-key linear scanning while using roughly half the in-memory scanning
state per key, and rests on a finalized NIST standard. Choosing ML-KEM-1024
(`scheme 0x00`) first also creates no consensus or on-chain transport lock-in:
both Xiphos-768 (`1,088`-byte ciphertexts) and Xiphos-1024 (`1,472`-byte
ciphertexts) fit inside the same `1,690`-byte opaque output payload and ZIP 316
Typecode `0x05` envelope. If the open proof obligations and cross-wallet
constant-time requirements for native diversification are resolved in the
future, wallets can adopt a diversifiable scheme as a new `scheme` under
Typecode `0x05` with no consensus changes—whereas shipping a novel inverted-FO
construction before its adaptive and QROM security is established cannot be
undone for notes already recorded on chain.

## Kemeleon § 5.1 rejection sampling

Raw FIPS 203 ciphertexts (`1,568` bytes) are distinguishable from uniform bytes
on a single output (error rate $\approx 2 \times 10^{-7}$ due to `Compress_11`
preimage bias modulo $3{,}329$; see [^kemeleon-02] § 2), which would otherwise
force wallets to attach throwaway encapsulations to non-hybrid outputs.
Kemeleon § 5.1 (`1,658` bytes plus a `32`-byte tag = `1,690` bytes) eliminates
throwaway encapsulations, fits the `1,690`-byte opaque payload of
[^opaque-payloads], and saves `262` bytes over non-rejecting Kemeleon § 4
(`1,952` bytes), keeping the ZIP 317 payload add-on at `+4` logical actions per
output (`ceil(1690 / 500) = 4`) at the cost of `1.75` expected encapsulation
attempts and constant-time 11,982-bit arithmetic.

### Encapsulation key encoding note (`Kemeleon.EncodeEkR`)

Raw 1,568-byte FIPS 203 `ek` is kept instead of 1,530-byte `Kemeleon.EncodeEkR`
([^kemeleon-02] § 5.1) because `ek` appears only in explicitly typed addresses
rather than disguised as uniform on-chain bytes. Keeping raw `ek` preserves
single-shot key generation without rejection loops.

### Deterministic encoding applicability (`draft-irtf-cfrg-kemeleon-02` § 5.2)

Because recipients only decode (`Kemeleon.DecodeCtxtR`) and never re-encode,
[^kemeleon-02] § 5.2's `ss -> (K', rnd)` key split is not used on the wire.
Implementations needing reproducible encoding (e.g., test vectors or PCZT) may
derive per-attempt `EncodeCtxtR` randomness from an independent sender DRBG
seed (distinct from `ss`, still advancing `m` on every rejection).

## Outgoing recovery in `outCiphertext`

Because `K` depends on `ss`, storing `pk_d || esk` breaks sender recovery. Encrypting `ss` or `K` inside `vOpaquePayloads` would lengthen every action. Storing `pk_d || K` under `ock'` preserves an 80-byte `outCiphertext` and `ovk` / `ovk_internal`-only recovery (even from a retained 32-byte `ZTxIdIrnPaylLeaf` digest), while standard scoped `ovk` and `ovk_internal` separate payment from change viewing automatically.

## Opt-in discovery tags and action binding

Separating standard `zu` hybrid addresses (Typecode `0x05`, random tag bytes)
from opt-in PIR-discovery `zpir` addresses (Typecode `0x05`, carrying `tag_0`
and `tag_c` [^zip-316-pq-hybrid]) preserves ZIP 316's `zu` on-chain
indistinguishability invariant without exception, avoids misleading users with
a transparent-associated `tu` prefix on fully shielded funds, and makes the
first-contact `tag_0` privacy trade-off visible in the address prefix. Keeping
Typecode `0x05` binary-invariant (`1,612` B for `scheme 0x00`) across `zu` and
`zpir` allows future schemes such as short PKI-PIR receivers (`80` B) and
Xiphos (`1,036` B) to compose orthogonally with both prefixes, while future
incompatible discovery tag versions on `zpir` can fail closed via ZIP 316's
`MUST-understand` Metadata range. Non-PIR sending wallets only populate
`tag_0` (and `tag_c`) when paying `zpir`, without needing to implement PIR
themselves, while standard `zu` addresses retain full unlinkability across
repeated payments. Hashing all `1,690` bytes via `ZTxIdIrnPaylLeaf` binds both
`encoded_ct` and `tag` into decryption and consensus commitments, preventing
tag stripping or transplantation; `ek` is already hashed into `ss` by ML-KEM
[^fips-203].


# Security Considerations

## Note confidentiality under FVK derivation

Solving Pallas discrete logarithms on an exposed hybrid receiver recovers only
`ivk = CommitIvk(rivk, ak, nk)`, not `raw_fvk` or `kem_ivk_root_scope`, so
harvest-now, decrypt-later confidentiality holds. Conversely, compromising
`raw_fvk` exposes both ordinary and ML-KEM hybrid viewing for the account
(without exposing spending authority); ML-KEM does not protect payments from a
holder of `raw_fvk`. An explicitly exported hybrid UIVK exposes only external
incoming notes.

## Constant-time arithmetic, retries, and Kemeleon side channels

Per [^kemeleon-02] § 6.2–6.3, the constant-time requirements in
[Kemeleon § 5.1 ciphertext encoding and retry loop] and [Receiving] defend
against three side channels:

* **Secret encoding randomness.** Leaking randomness from `SamplePreimage`,
  `IntegerRandomizeUnused`, or $c_2$ zero checks allows an observer to
  distinguish `encoded_ct` from uniform dummy payloads; discarding it on both
  success and rejection prevents post-hoc leakage.
* **Constant-time big-integer arithmetic.** Variable-time `SamplePreimage`,
  `VectorEncodeR` (11,982-bit intermediate integer), $\text{msb}(r)$ checking,
  $c_2$ zero checks, or `ML-KEM.Decaps` can leak secret encapsulation or
  decapsulation state through timing; fixed-width `VectorDecodeR` provides
  additional defense in depth.
* **Retry timing.** Geometric retries ($\approx 0.57$ success, mean `1.75`)
  can leak hybrid output presence via transaction build latency unless wallets
  build all outputs before broadcast and avoid exposing fine-grained timing.
  Re-running fresh `ML-KEM.Encaps` with fresh `m` on every rejection avoids
  reusing a rejected `c` whose acceptance correlates with secret ciphertext
  structure.

## Indistinguishability from random bytes

For conforming Variant 1 outputs with honestly generated keys,
`Kemeleon.EncodeCtxtR` ([^kemeleon-02] § 5.1) encodes `payload[0..1658]` to be
computationally indistinguishable from uniform random bytes under Module-LWE.
This follows from the Kemeleon reduction in [^gsv-2024] (§ 2.4) together with
the round-3 Kyber proofs in [^mx-2023] (after [^gmp-2022]), assumed to carry
over to FIPS 203 ML-KEM-1024 as in [^gsv-2024].

Payload uniformity and ML-KEM confidentiality assume honest `ek` generation. A
malicious payee who crafts a degenerate key such as `t = [0x00]x1536` (which
passes FIPS 203 § 7.2) forces every `c_2` coefficient into `{0, 16}`, making
`payload[1498..1658]` distinguishable from uniform dummies with probability
$1 - 2^{-1024}$, letting passive observers recover `m` and `ss` directly
(downgrading confidentiality to classical ECDH), and cutting Kemeleon
acceptance roughly $3.1\times$ (`0.572` to `0.182`). Rejecting all-equal `t`
coefficients in [Receivers] blocks the trivial all-zero and constant-polynomial
cases, though general maliciously generated `ek` values remain a payee-chosen
trust assumption.

For the 32-byte tag (`payload[1658..1690]`), standard `zu` outputs carry
fresh uniform random bytes, and `change_tag_k` and bilateral `tag_c` are
indistinguishable from uniform random 32-byte strings assuming secret keys,
fresh counters, and BLAKE2b PRF security. Reusing a counter (`k` in
`change_tag_k`, such as across uncoordinated multi-device wallets sharing one
seed, or `c` in `tag_c`) emits an identical 128-bit lookup prefix across both
mined outputs, linking them to any passive, address-blind observer with
probability $1 - 2^{-128}$; uncoordinated multi-device wallets should therefore
use 32 random tag bytes for self-change. Static `tag_0` on opt-in `zpir`
addresses, however, can be computed by anyone who knows
the receiver `(d, pk_d, D)`, making first-contact (and stateless-sender)
`tag_0` payloads distinguishable from dummy payloads and linking repeated
`tag_0` payments to the same address—even to an address-blind observer when
two or more `tag_0` outputs collide—until stateful senders switch to `tag_c`.

## Key privacy

Because `encoded_ct` is indistinguishable from random bytes, it reveals nothing
about the recipient's key to a passive observer. Standard `zu` outputs (random
tag bytes) and pseudorandom tags (`change_tag_k`, `tag_c`) preserve that
privacy, whereas static `tag_0` on opt-in `zpir` addresses breaks key privacy
on first contact (and stateless repeats) whenever
the receiver is known or paid multiple times. Pairing Pallas ECDH with
ML-KEM-1024 in parallel gives hybrid confidentiality only; payload uniformity
and key privacy rest on ML-KEM and Module-LWE alone.

A single ML-KEM ciphertext has multiple valid Kemeleon encodings that all
decapsulate to the same shared secret `ss`. Hashing the exact `1,690`-byte
payload via `entry_hash` into `K` and `ock'` ensures that changing the
encoding or tag derives independent keys and fails AEAD authentication. A
formal proof of this composite construction is left as future work.

## Outgoing cipher key and the fixed nonce

The fixed all-zero 12-byte AEAD nonce is safe only when each derived `K` and
`ock'` encrypts at most one plaintext (required in [Note encryption] and
[Sending]). Because `ock'` omits `ss`, re-encrypting the same note, payload,
and context with a different `ss` would reuse the nonce under `ock'`. For a
given `ek`, an honest ML-KEM-1024 ciphertext determines `ss` (and collides
across distinct keys only negligibly), so fresh encapsulations, fresh ephemeral
keys, and distinct personalizations keep `K` and `ock'` unique and separated.

## Unbound receivers and policy-based ECDH refusal

Raw hybrid receivers do not bind `(d, pk_d)` to `ek`: substituting `ek` breaks
recipient decryption while `outCiphertext` recovery still succeeds (see [Sender recovery]),
and an adversary can trivially strip `scheme || ek` from a typecode `0x05`
receiver to construct a valid classical Ironwood/Orchard (`0x03`) address
targeting the same `(d, pk_d)`. Because hybrid and ordinary Ironwood receivers share one full
viewing key, ECDH-only downgrade refusal relies on wallet state or an
account-level hybrid-only policy tracking hybrid-only diversifier indices
(consensus accepts ECDH-only outputs). Removing the automatic Variant 0
coinbase credit exemption on hybrid-only diversifiers prevents a malicious
miner from stripping `ek` and force-crediting a publicly visible ZIP 213
zero-`ovk` coinbase output to a hybrid address.


# Test Vectors

Hexadecimal, in BLAKE2b output order or raw protocol encodings.

## FVK-derived KEM root, per-diversifier seeds, and change-tag key

For NU9 accounts, `raw_fvk` is the 96-byte Ironwood full viewing key derived by
`SpendingKeys::payment_viewing_key` in `zakura-client-backend` (two Testnet
account-0 reference vectors for seeds `[0x01]x32` and `[0x02]x32` are published
in `docs/hybrid-delivery-vectors.json` of `zakura-core/wallet-libraries`
[^hybrid-delivery]).

Using synthetic 96-byte input `raw_fvk = [0x01]x32 || [0x02]x32 || [0x03]x32`:

* `kem_ivk_root_0` (`scope = 0x00`, 32 B):
  `7281015b16a81fe497ef5c03a50adac03a22f188c7f07bc86ac43dcf20841aed`
* `kem_ivk_root_1` (`scope = 0x01`, 32 B):
  `73e9a410cdf7a61f0bf86b61a36e6e3bef510fc4d03fb512d976dff48d7dc457`
* `kem_seed(0x00, 0)` (`d || z`, 64 B):
  `83394f246eefd0a8c67a79f044f7c7c9d0dddbd82fa8494d770a423771e96e0a89835895b172882889d1b1a726b6e0498511955d4cad9906d1ae6a24a18da98b`
* `kem_seed(0x00, 1)` (`d || z`, 64 B):
  `7689c3d70db4f7ee73372425093aee6c80660c0a1189bbcab3181a695a042cea6dd38961ad838a7f5b6855439545581c502e6dcbfb48c99bb582a927eb55d275`
* `kem_seed(0x01, 0)` (`d || z`, 64 B):
  `12d97454708c3a3a9988b00273cd95f5702dd9b090ceef706ac6e2932d172db789edf00133a4cb44ca38cb6d7cfcdbd95121af5933ee2e818c4f65c872fdd686`
* `change_tag_key` (32 B):
  `6c1e235f3f8d7d2ea7156e840944272ba9c449ce8942ca685c5d2cb607ef3785`

## Context hash vector

* `context_hash`: `3b181266a33d74540165485646d1aa7de51853ea4fd2c85675f470e4bae6384a`

## Note key derivation vectors

Inputs: `native_key = [0x01]x32`, `ephemeralKey = [0x02]x32`, `ss = [0x03]x32`,
`cmx = [0x04]x32`, `payload = 050505` (hash test only), synthetic context
`0606`, `ovk_use = [0x07]x32`, `rho = [0x08]x32`:

* `entry_hash`: `8441c36025a51e164bfed372d960a1907fa74df442be528e7389d6ab38a10bb6`
* `context_hash`: `18fc7ebf4068117970f42b8dc62d09697e30b4a1d9f1b591730f66117e760a77`
* `K`: `e94803f835003591f5087a2dd61c6e2abae806c6cb7450921ed81e6aa72b6b20`
* `ock`: `e85218f83d3e678fd3cf61ab85a7a070df8fa897e608f019a2bb7a055c100304`
* `ock'`: `408dba7c6c1d7a1be063836adcb3326f505cfa56ff04d69cbbb6a28d2fecb563`

## Whole-action ML-KEM-1024 + Kemeleon § 5.1 round-trip vectors

**TODO:** Generate full end-to-end test vectors (seed -> NU9 Ironwood FVK
`raw_fvk` via `SpendingKeys::payment_viewing_key` ->
`kem_ivk_root_0`/`1` -> per-diversifier `ek`/`dk` -> `tag_0` and
`change_tag_0` -> `ML-KEM.Encaps` + `Kemeleon.EncodeCtxtR` `1,658`-byte
encoded ciphertext -> `1,690`-byte `payload` -> `ZTxIdIrnPaylLeaf`, `cmx`,
`epk`, compact/full decryption, and `ovk` recovery, plus single-bit mutation
and Kemeleon rejection-sampling test cases).


# Deployment

Wallets can adopt this standard after activation of Opaque Output Payloads for
Ironwood [^opaque-payloads] (proposed for NU9, Variant 1 `(4, 1)` `IronwoodJoinSplit` with `1,690`-byte output payloads). No separate network upgrade is
required.


# Reference implementation

* NU9 Ironwood full viewing key derivation (`SpendingKeys::payment_viewing_key`
  in `zakura-client-backend`) and experimental hybrid delivery reference with
  two reference vectors: `zakura-core/wallet-libraries`
  `docs/hybrid-delivery.md` [^hybrid-delivery].
* Variant 1 `(4, 1)` `IronwoodJoinSplit` `1,690`-byte opaque output payloads and
  compact Kemeleon § 5.1 hybrid delivery helpers: `zakura-core/common` pull
  request #1456 (`4f18bd1e`, `crates/orchard/src/bundle/opaque_payloads.rs`,
  `crates/zcash_keys/src/hybrid/delivery/`).


# Open Issues

* **ZIP 316 registration (`0x05` and `zpir`).** Formal registration of
  Typecode `0x05` (`PQ Hybrid Ironwood`, `scheme 0x00`, invariant `1,612` B
  receiver and `97` B UIVK) and the Revision 2 `zpir` prefix (`zpir` /
  `zpirtest` / `zpirregtest`) is tracked in the companion Update ZIP
  [^zip-316-pq-hybrid]; reconcile the `1,613`-byte `zpir` `flags` prototype in
  `zakura-core/common` pull request #1519 and `zakura-core/wallet-libraries`
  pull request #788 ([^hybrid-delivery]) with this invariant `1,612`-byte
  format before `Proposed`.
* **Upstream `Zcash_IrnJSplOck` lock status.** Confirm that the final
  IronwoodJoinSplit specification [^ironwood-joinsplit] locks the base `ock`
  personalization (`"Zcash_IrnJSplOck"`) and input order
  (`ovk_use || rho || cmx || ephemeralKey`) used in [Note encryption], matching
  `zakura-core/common` pull request #1456 and [^hybrid-delivery].
* **Final identifiers, `channel_secret` key separation, and refusal policy.**
  Finalize `HybridContext` and BLAKE2b personalizations upon ZIP assignment,
  evaluate whether `channel_secret` should remain derived from `K_0` (enabling
  `ovk`-based seed recovery of channels at the cost of reusing the AEAD key
  input and exposing `tag_c` linkability to `ovk`/UIVK holders) or move to a
  domain-separated sibling KDF output, and define default hybrid-only
  diversifier refusal policies (or whether to derive a dedicated `dk_hybrid`
  from `raw_fvk` for stateless separation from legacy ECDH diversifiers).
* **PCZT, hardware signers, and KEM migration.** Specify PCZT opaque-payload
  support, hardware-signer export of the NU9 Ironwood full viewing key,
  constant-time Kemeleon § 5.1 for constrained signers, automatic sweep policy,
  and migration to a diversifiable KEM such as Xiphos [^xiphos].


# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol-networks]: [Zcash Protocol Specification, Version 2026.8.0 [NU6.3] or later](protocol/protocol.pdf#networks)

[^protocol-orchard-addr]: [Zcash Protocol Specification. Section 5.6.4.2: Orchard Raw Payment Addresses](protocol/protocol.pdf#orchardpaymentaddrencoding)

[^protocol-orchard-fvk]: [Zcash Protocol Specification. Section 5.6.4.4: Orchard Full Viewing Keys](protocol/protocol.pdf#orchardfvkencoding)

[^protocol-orchard-keys]: [Zcash Protocol Specification. Section 4.2.3: Orchard Key Components](protocol/protocol.pdf#orchardkeycomponents)

[^protocol-ibsd]: [Zcash Protocol Specification. Section 4.19: In-Band Secret Distribution (Sapling and Orchard)](protocol/protocol.pdf#saplingandorchardinband)

[^fips-203]: [NIST FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard. August 2024.](https://doi.org/10.6028/NIST.FIPS.203)

[^kemeleon-02]: [Felix Günther, Douglas Stebila, and Shannon Veitch. "Kemeleon Encodings", draft-irtf-cfrg-kemeleon-02. July 2026.](https://www.ietf.org/archive/id/draft-irtf-cfrg-kemeleon-02.html)

[^gsv-2024]: [Felix Günther, Douglas Stebila, and Shannon Veitch. "Obfuscated Key Exchange." ACM CCS 2024 (full version, § 2.4).](https://eprint.iacr.org/2024/1086)

[^gmp-2022]: [Paul Grubbs, Varun Maram, and Kenneth G. Paterson. "Anonymous, Robust Post-Quantum Public Key Encryption." EUROCRYPT 2022.](https://doi.org/10.1007/978-3-031-07082-2_15)

[^mx-2023]: [Varun Maram and Keita Xagawa. "Post-Quantum Anonymity of Kyber." PKC 2023.](https://doi.org/10.1007/978-3-031-31368-4_1)

[^zip-0032]: [ZIP 32: Shielded Hierarchical Deterministic Wallets](zip-0032.rst)

[^zip-0213]: [ZIP 213: Shielded Coinbase](zip-0213.rst)

[^zip-0229]: [ZIP 229: Version 6 Transaction Format](zip-0229.md)

[^zip-0248]: [ZIP 248: Extensible Transaction Format](zip-0248.rst)

[^zip-0273]: [ZIP 273: Post-Quantum Transparent Outputs](zip-0273.md)

[^zip-0274]: [ZIP 274: Bonsai: A Post-Quantum Transparent Signature Scheme](zip-0274.md)

[^zip-0307]: [ZIP 307: Light Client Protocol for Payment Detection](zip-0307.rst)

[^zip-0316]: [ZIP 316: Unified Addresses and Unified Viewing Keys](zip-0316.rst)

[^zip-316-pq-hybrid]: [Draft Update ZIP: ZIP 316 Registration for PQ Hybrid Ironwood Receivers, Viewing Keys, and the zpir Address Prefix](https://github.com/zcashlabs/zips/pull/9)

[^zip-0333]: [ZIP 333: Account-Level Receiver Discovery](zip-0333.md)

[^zip-2005]: [ZIP 2005: Ironwood Quantum Recoverability](zip-2005.md)

[^zip-2006]: [ZIP 2006: Restricting Transfers into the Orchard Pool](zip-2006.md)

[^opaque-payloads]: [Draft ZIP: Opaque Output Payloads for Ironwood](https://github.com/zcash/zips/pull/1605)

[^ironwood-joinsplit]: [IronwoodJoinSplit. Interim Post-Quantum Protocol.](https://zcash.github.io/pqzcash/interim-pq-protocol/shielded/ironwood-joinsplit.html)

[^lwp-opaque-payloads]: [Draft ZIP: Light Client Protocol Extensions for Ironwood Opaque Output Payloads and Recovery Witnesses](draft-ford-lightwallet-ironwood-opaque-payloads.md)

[^pki-pir]: [Draft ZIP: On-Chain ML-KEM-1024 Key Registry and PIR Lookup for Ironwood](draft-ford-ironwood-mlkem-pki-pir.md)

[^payment-discovery]: [Draft ZIP: Private Payment Discovery PIR, Bucket-Row Segments, and Seed Recovery for Ironwood](draft-ford-ironwood-mlkem-payment-discovery-pir.md)

[^full-pq-privacy]: [Draft ZIP: Full Post-Quantum Privacy. Jack Grigg. Branch draft-str4d-full-pq-privacy of zcash/zips.](https://github.com/zcash/zips/tree/draft-str4d-full-pq-privacy)

[^xiphos]: [Draft ZIP: Xiphos: Diversifiable Kopis. Jack Grigg. Branch draft-str4d-full-pq-privacy of zcash/zips.](https://github.com/zcash/zips/tree/draft-str4d-full-pq-privacy)

[^xiphos-prototype]: [Berik Tassuly. Xiphos Zcash Prototype (`beriktassuly/xiphos-zcash-prototype`, commit `e990d643`, `FINDINGS.md` U-12 and `crates/xiphos-zcash/src/deferred.rs`).](https://github.com/beriktassuly/xiphos-zcash-prototype/tree/e990d6431d3440000370705faacd64a818bf05f7)

[^xiphos-fv]: [Lean 4 Formal Verification and Apple Silicon Constant-Time Audit of Xiphos (`zcashlabs/xiphos-fv`, commit `fda12d2`, 2026-12-30; non-peer-reviewed analysis repository).](https://github.com/zcashlabs/xiphos-fv/tree/fda12d297b0cff405f16c455d17ad0119f08fc96)

[^mlwr-reductions]: [MLWE-to-MLWR Reductions, Barriers, and Kopis-1280 Parameter Findings (`distractedm1nd/mlwr-reductions`, commit `e73d4f9`, 2026-12-29; non-peer-reviewed analysis repository).](https://github.com/distractedm1nd/mlwr-reductions/tree/e73d4f9c6b918185798f59c105d393afdea60b34)

[^hybrid-delivery]: [Hybrid note delivery (experimental) and test vectors (`docs/hybrid-delivery.md`, `docs/hybrid-delivery-vectors.json`). `zakura-core/wallet-libraries` (`main`).](https://github.com/zakura-core/wallet-libraries/blob/main/docs/hybrid-delivery.md)
