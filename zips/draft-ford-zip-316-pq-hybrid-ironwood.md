    ZIP: Unassigned
    Title: ZIP 316 Typecode Registration for PQ Hybrid Ironwood Receivers and Viewing Keys
    Owners: Ryan Quinn Ford <ryan@zcashlabs.com>
    Status: Draft
    Category: Standards / Wallet
    Updates: ZIP 316
    Created: 2026-12-31
    License: MIT


# Terminology

The key words "MUST", "MUST NOT", and "SHOULD" in this document are to
be interpreted as described in BCP 14 [^BCP14] when, and only when, they appear
in all capitals.

The terms "Unified Address", "Unified Full Viewing Key" (UFVK), "Unified
Incoming Viewing Key" (UIVK), "Unified Viewing Key" (UVK), "Producer",
"Consumer", "Sender", "Recipient", "Receiver", "Item", "Typecode", and
"Revision 2" in this document are to be interpreted as defined in ZIP 316
[^zip-0316].

The terms "Mainnet", "Testnet", and "Regtest" are to be interpreted as defined
in the Zcash Protocol Specification [^protocol-networks].

The terms "hybrid receiver", "delivery scheme", and "NU9 Ironwood full viewing
key" (`raw_fvk`) are to be interpreted as defined in Hybrid ML-KEM-1024 Note
Encryption for Ironwood [^hybrid-mlkem1024].


# Abstract

This Update ZIP registers Typecode `0x05` (`PQ Hybrid Ironwood`) in the ZIP 316
[^zip-0316] Typecode Registry for Revision 2 shielded-only Unified Addresses
(`zu` / `zutest` / `zuregtest`) and Revision 2 Unified Incoming Viewing Keys
(`uvi` / `uvitest` / `uviregtest`). It defines an extensible
`address || scheme || scheme_data` receiver envelope and a matching 97-byte
external incoming-only viewing key item (`scheme || dk_ext || ivk_ext || kem_ivk_root_0`),
binding schemes `0x00` and `0x01` to Hybrid ML-KEM-1024 Note Encryption for
Ironwood [^hybrid-mlkem1024] while reserving `0x02..=0xFF` for future
post-quantum delivery schemes such as short PKI-PIR receivers. Enforcing a
sole-item rule prevents silent fallback to classical ECDH-only companion
receivers, while permitting only shielded-only `zu` addresses preserves strict
separation from transparent transactions.


# Motivation

ZIP 316 [^zip-0316] maintains the authoritative Typecode Registry for Unified
Addresses and Unified Viewing Keys and states that additions to the registry
are made via `2xxx`-series Update ZIPs applied by the ZIP Editors when the
Update ZIP transitions to `Proposed` status. As of Revision 2 (including
Typecode `0x04` for post-quantum transparent outputs assigned by ZIP 273
[^zip-0273]), Typecodes `0x05..=0xBF` are unassigned and no shielded
post-quantum Receiver Type exists.

Hybrid ML-KEM-1024 Note Encryption for Ironwood [^hybrid-mlkem1024] specifies
post-quantum note encryption for Variant 1 `(4, 1)` `IronwoodJoinSplit`
outputs, using a 1-byte delivery `scheme` field to select between standard
inline ML-KEM-1024 (`scheme 0x00`), inline ML-KEM-1024 with opt-in PIR
discovery tags (`scheme 0x01`), and future schemes such as short PKI-PIR
receivers (`scheme 0x02..=0xFF`). Registering the Typecode `0x05` container,
its sole-item UA and UIVK invariants, and its scheme sub-registry in a
dedicated ZIP 316 Update ZIP keeps the address-format governance cleanly
separated from cryptographic note-encryption mechanics and provides a single
canonical ZIP 316 entry point shared across multiple post-quantum shielded
delivery drafts.


# Privacy Implications

* **Prevention of silent ECDH-only downgrade.** Restricting Typecode `0x05` to
  the sole item of a Revision 2 shielded-only (`zu`) Unified Address eliminates
  companion classical receivers (`0x00`, `0x01`, `0x02`, `0x03`, `0x04`) that
  a legacy Consumer unaware of `0x05` could otherwise select and pay with
  classical ECDH or transparent outputs. A legacy Consumer parsing a sole-item
  `0x05` address sees no recognized receiver and fails closed instead of
  silently downgrading note confidentiality.
* **Alignment with the `zu` distinguishability principle.** ZIP 316 specifies
  that `zu` addresses carry only items whose transaction-construction behavior
  does not let an unprivileged chain observer distinguish transactions sent to
  them from other shielded transactions. Under `scheme 0x00`, Variant 1 hybrid
  outputs carry Kemeleon-encoded ciphertexts plus 32 uniform random bytes and
  satisfy this invariant directly. Under `scheme 0x01`, first-contact payments
  carry a static `tag_0` computable by anyone who already knows the recipient's
  address, while remaining indistinguishable to observers who do not know the
  address. Whether `scheme 0x01` belongs under `zu` or should instead be
  restricted to `tu` (or a separate typecode) is tracked explicitly in
  [Open Issues].
* **External incoming viewing key scope.** Exporting a Typecode `0x05` UIVK
  grants incoming-only viewing authority for external Ironwood payments (both
  hybrid and classical on `dk_ext || ivk_ext`, plus `tag_0` and `tag_c` channel
  tracking on decrypted external first-contact notes) without revealing the
  account's nullifier key `nk`, outgoing viewing keys `ovk` / `ovk_internal`,
  internal change root `kem_ivk_root_1`, or spending authority.


# Requirements

* Assign Typecode `0x05` (`PQ Hybrid Ironwood`) in ZIP 316's Typecode Registry
  for Revision 2 shielded-only Unified Addresses (`zu`) and Revision 2 Unified
  Incoming Viewing Keys (`uvi`), leaving Revision 0, `tu` addresses, and UFVKs
  disallowed for this typecode.
* Define exact wire layouts, canonical validation rules, and opaque
  forward-compatibility handling for the 1-byte `scheme` sub-registry inside
  Typecode `0x05` receivers and UIVK items.
* Enforce a sole-item constraint on Typecode `0x05` in both Unified Addresses
  and Unified Incoming Viewing Keys so hybrid-aware Consumers reject malformed
  or mixed addresses and legacy Consumers fail closed.
* Clarify how Typecode `0x05` interacts with ZIP 316's UFVK-to-UIVK derivation
  and UIVK-to-UA derivation procedures without breaking existing `0x00..=0x04`
  invariants.


# Non-requirements

* Specifying ML-KEM-1024 key derivation, Kemeleon ciphertext encoding, discovery
  tag formulas, note encryption, or wallet scanning procedures (owned by
  [^hybrid-mlkem1024] and companion delivery ZIPs).
* Defining a UFVK item for Typecode `0x05` or modifying existing `0x00..=0x04`
  UFVK encodings and UFVK-to-UIVK conversion behavior.
* Assigning specific scheme bytes in `0x02..=0xFF` (reserved for subsequent
  specifications).


# Specification

## Changes to ZIP 316

When this ZIP transitions to `Proposed` status, the ZIP Editors apply the
following updates to ZIP 316 [^zip-0316].

### Changes to "Encoding of Unified Addresses"

In the **Encoding of Unified Addresses** section of ZIP 316 [^zip-0316], in
the list of Receiver Encodings (following the bullet for Typecode
$\mathtt{0x04}$ / ZIP 273 PQ transparent receivers), add:

> * For `Revision 2`_, Typecode $\mathtt{0x05}$ — a PQ Hybrid Ironwood
>   Receiver Encoding as specified in `PQ Hybrid Ironwood Receiver Items`_ and
>   [^hybrid-mlkem1024].

Immediately after the paragraph describing `Receiver Encoding`, add the
following subsection:

> #### PQ Hybrid Ironwood Receiver Items
>
> A PQ Hybrid Ironwood Receiver Item has Typecode $\mathtt{0x05}$ and consists
> of the following fields in order:
>
> * $\mathtt{address} : \mathtt{byte[43]}$ — the 43-byte raw Ironwood payment
>   address $\underline{\mathsf{d}} \mathbin{\|} \underline{\mathsf{pk\_d}}$
>   per [^protocol-orchard-addr].
> * $\mathtt{scheme} : \mathtt{byte}$ — a 1-byte delivery scheme identifier
>   local to Typecode $\mathtt{0x05}$.
> * $\mathtt{scheme\_data} : \mathtt{byte[N]}$ — scheme-specific payload bytes
>   occupying the remainder of the Item ($N = \mathtt{length} - 44$).
>
> Producers MUST include Typecode $\mathtt{0x05}$ only as the sole Item of a
> `Revision 2`_ shielded-only Unified Address (HRP ``zu``, ``zutest``, or
> ``zuregtest``), with no companion Receivers and no Metadata Items. Producers
> MUST NOT include Typecode $\mathtt{0x05}$ in a `Revision 0`_ Unified Address
> or a transparent-including (``tu`` / ``tutest`` / ``turegtest``) Unified
> Address.
>
> Consumers that recognize Typecode $\mathtt{0x05}$ MUST reject the entire
> Unified Address if any of the following hold:
>
> * Typecode $\mathtt{0x05}$ appears alongside any other Receiver or Metadata
>   Item;
> * Typecode $\mathtt{0x05}$ appears in a `Revision 0`_ or ``tu`` / ``tutest``
>   / ``turegtest`` Unified Address;
> * $\mathtt{length} < 44$;
> * $\mathtt{address}$ fails canonical validation per [^protocol-orchard-addr]
>   and [^protocol-orchard-keys] ($\mathsf{KA}^{\mathsf{Orchard}}.\mathsf{ParsePublic}(\mathsf{pk\_d}) = \bot$
>   or $\mathsf{DiversifyHash}^{\mathsf{Orchard}}(\mathsf{d}) = \bot$);
> * $\mathtt{scheme}$ is recognized by the Consumer and $\mathtt{scheme\_data}$
>   fails that scheme's length or structural validation rules (for schemes
>   $\mathtt{0x00}$ and $\mathtt{0x01}$, $\mathtt{length} \neq 1{,}612$ or
>   $\mathtt{ek}$ fails the FIPS 203 § 7.2 and non-degeneracy checks in
>   [^hybrid-mlkem1024]).
>
> Consumers that recognize Typecode $\mathtt{0x05}$ MUST NOT reject a Unified
> Address solely because $\mathtt{scheme}$ is unrecognized ($\mathtt{0x02}$
> through $\mathtt{0xFF}$): they MUST preserve the full Item bytes verbatim
> without imposing a length on $\mathtt{scheme\_data}$, so re-encoding
> reproduces the canonical Unified Address. Senders MUST refuse to pay any
> rejected Unified Address or any Typecode $\mathtt{0x05}$ Receiver with an
> unrecognized $\mathtt{scheme}$, and MUST NOT fall back to a different scheme
> or to classical ECDH-only delivery.

### Changes to "Encoding of Unified Full/Incoming Viewing Keys"

In the **Encoding of Unified Full/Incoming Viewing Keys** section of ZIP 316
[^zip-0316], in the list of FVK and IVK Encodings (following the bullet for
Typecode $\mathtt{0x04}$), add:

> * For `Revision 2`_, a PQ Hybrid Ironwood IVK has Typecode $\mathtt{0x05}$
>   and the encoding specified in `PQ Hybrid Ironwood Viewing Key Items`_.
>   There is no Typecode $\mathtt{0x05}$ FVK Encoding; Producers MUST NOT
>   include Typecode $\mathtt{0x05}$ in a Unified Full Viewing Key.

Immediately after the `PQ Viewing Key Items` subsection, add:

> #### PQ Hybrid Ironwood Viewing Key Items
>
> A PQ Hybrid Ironwood Incoming Viewing Key Item has Typecode $\mathtt{0x05}$
> and is permitted only as the sole Item of a `Revision 2`_ Unified Incoming
> Viewing Key (HRP ``uvi``, ``uvitest``, or ``uviregtest``), with no companion
> Viewing Key Items and no Metadata Items. It consists of:
>
> * $\mathtt{scheme} : \mathtt{byte}$ — the 1-byte delivery scheme identifier
>   local to Typecode $\mathtt{0x05}$.
> * $\mathtt{scheme\_ivk\_data} : \mathtt{byte[M]}$ — scheme-specific incoming
>   viewing key bytes occupying the remainder of the Item ($M = \mathtt{length} - 1$).
>
> For schemes $\mathtt{0x00}$ and $\mathtt{0x01}$ (defined in [^hybrid-mlkem1024]),
> $\mathtt{length} = 97$ and $\mathtt{scheme\_ivk\_data}$ is the 96-byte
> concatenation $\underline{\mathsf{dk}}_{\mathsf{ext}}(32) \mathbin{\|} \underline{\mathsf{ivk}}_{\mathsf{ext}}(32) \mathbin{\|} \underline{\mathsf{kem\_ivk\_root}}_{0}(32)$,
> where $\underline{\mathsf{dk}}_{\mathsf{ext}} \mathbin{\|} \underline{\mathsf{ivk}}_{\mathsf{ext}}$
> is the 64-byte external Ironwood incoming viewing key derived from the
> account's NU9 full viewing key `raw_fvk` per [^protocol-orchard-ivk] and
> [^hybrid-mlkem1024].
>
> Consumers that recognize Typecode $\mathtt{0x05}$ MUST reject the entire
> Unified Viewing Key if Typecode $\mathtt{0x05}$ appears in a UFVK, appears in
> a `Revision 0`_ UVK, appears alongside any other Viewing Key or Metadata
> Item, has $\mathtt{length} < 1$, or for a recognized $\mathtt{scheme}$ fails
> that scheme's length or canonical key validation (for schemes $\mathtt{0x00}$
> and $\mathtt{0x01}$, $\mathtt{length} \neq 97$ or
> $\underline{\mathsf{dk}}_{\mathsf{ext}} \mathbin{\|} \underline{\mathsf{ivk}}_{\mathsf{ext}}$
> fails canonical parsing per [^protocol-orchard-ivk]).
>
> Consumers MUST NOT reject an otherwise valid `Revision 2`_ UIVK solely
> because $\mathtt{scheme}$ is unrecognized ($\mathtt{0x02}$ through
> $\mathtt{0xFF}$): they MUST preserve the Item verbatim, MUST NOT derive
> addresses from it, and MUST NOT claim incoming scan coverage for it.

### Changes to "Requirements for both Unified Addresses and Unified Viewing Keys"

In the **Requirements for both Unified Addresses and Unified Viewing Keys**
section of ZIP 316 [^zip-0316], add the following bullet after the requirement
for `Revision 2` `zu` addresses:

> * Typecode $\mathtt{0x05}$ (`PQ Hybrid Ironwood`) MUST appear only as the
>   sole Item of a `Revision 2`_ shielded-only Unified Address (``zu`` /
>   ``zutest`` / ``zuregtest``) or a `Revision 2`_ Unified Incoming Viewing Key
>   (``uvi`` / ``uvitest`` / ``uviregtest``). Consumers that recognize Typecode
>   $\mathtt{0x05}$ MUST reject any Unified Address or Unified Viewing Key that
>   violates this restriction.

### Changes to "Typecode Registry"

In the **Typecode Registry** table of ZIP 316 [^zip-0316], replace the row:

```text
  | 0x05..=0xBF       | Unassigned                           | ❌ | ❌     | ❌     |
```

with:

```text
  | 0x05              | PQ Hybrid Ironwood [6]               | ❌ | ✅     | ❌     |
  +-------------------+--------------------------------------+----+--------+--------+
  | 0x06..=0xBF       | Unassigned                           | ❌ | ❌     | ❌     |
```

and add footnote `[6]` below footnote `[5]`:

> `[6]` Permitted only as the sole Item of a `Revision 2`_ ``zu`` Unified
> Address or `Revision 2`_ ``uvi`` Unified Incoming Viewing Key (disallowed in
> UFVKs). See `PQ Hybrid Ironwood Receiver Items`_, `PQ Hybrid Ironwood Viewing
> Key Items`_, and [^hybrid-mlkem1024].

### Changes to "Deriving a UIVK from a UFVK"

In the **Deriving a UIVK from a UFVK** section of ZIP 316 [^zip-0316], add the
following paragraph at the end of the component derivations list:

> Because Typecode $\mathtt{0x05}$ has no UFVK Item encoding, standard
> UFVK-to-UIVK derivation MUST NOT emit a Typecode $\mathtt{0x05}$ Item.
> Exporting a Typecode $\mathtt{0x05}$ UIVK is a separate, explicit wallet
> operation from the account's NU9 Ironwood full viewing key (`raw_fvk`) as
> specified in [^hybrid-mlkem1024].

### Changes to "Deriving a Unified Address from a UIVK"

In the **Deriving a Unified Address from a UIVK** section of ZIP 316
[^zip-0316], add the following bullet to the per-Item derivation rules:

> * For a Typecode $\mathtt{0x05}$ (`PQ Hybrid Ironwood`) UIVK Item at
>   88-bit ZIP 32 diversifier index $j$, if $\mathtt{scheme}$ is recognized
>   ($\mathtt{0x00}$ or $\mathtt{0x01}$), derive
>   $(\underline{\mathsf{d}}_{0,j}, \underline{\mathsf{pk\_d}}_{0,j}, \underline{\mathsf{ek}}_{0,j})$
>   per [^hybrid-mlkem1024] and emit a sole-item `Revision 2`_ shielded-only
>   Unified Address (``zu`` / ``zutest`` / ``zuregtest``) containing Typecode
>   $\mathtt{0x05}$ with the same $\mathtt{scheme}$ byte and
>   $\underline{\mathsf{d}}_{0,j} \mathbin{\|} \underline{\mathsf{pk\_d}}_{0,j} \mathbin{\|} \mathtt{scheme} \mathbin{\|} \underline{\mathsf{ek}}_{0,j}$.
>   If $\mathtt{scheme}$ is unrecognized, address derivation MUST fail.

## Typecode `0x05` Scheme Sub-Registry

The 1-byte `scheme` field local to Typecode `0x05` is governed as follows:

| `scheme` | Name | Receiver Length | UIVK Length | Defining Specification |
| --- | --- | ---: | ---: | --- |
| `0x00` | Inline ML-KEM-1024 (standard) | `1,612` B | `97` B | [^hybrid-mlkem1024] |
| `0x01` | Inline ML-KEM-1024 + PIR discovery | `1,612` B | `97` B | [^hybrid-mlkem1024] |
| `0x02..=0xFF` | Unassigned / Reserved | Scheme-defined | Scheme-defined | Future ZIPs |

Producers MUST use only `scheme` values defined by this or a subsequent ZIP.
Each new `scheme` assignment MUST specify its exact Receiver length and
validation rules, its UIVK length and validation rules (if applicable), its
interaction with the `zu` distinguishability principle, and its payment
construction rules.

## Experimental Prototype Usage

While this ZIP remains in `Draft` status, wallets shipping experimental
prototypes SHOULD either gate Typecode `0x05` behind an explicit opt-in
feature flag with clear non-finalization warnings or use an experimental
Typecode in ZIP 316's `0xFFFA..=0xFFFF` range per ZIP 316's `Experimental
Usage` section [^zip-0316].


# Rationale

## Rationale for a dedicated Typecode `0x05` envelope with a `scheme` sub-registry

Assigning a single shielded post-quantum Typecode (`0x05`) with an internal
1-byte `scheme` discriminator mirrors ZIP 316's Typecode `0x04` (`PQ
transparent, format 0`) design, which multiplexes signature schemes inside one
top-level Typecode. This lets inline ML-KEM-1024 (`0x00`), opt-in PIR
discovery (`0x01`), and future compact post-quantum receivers (such as PKI-PIR
or natively diversifiable KEMs like Xiphos) share one canonical container,
sole-item invariant, and opaque-preservation parser rule without exhausting
top-level ZIP 316 Receiver Typecodes.

## Rationale for the sole-item rule in `zu` UAs and `uvi` UIVKs

ZIP 316 normally permits combining multiple Receivers in one Unified Address so
legacy Senders can fall back to an older pool. For post-quantum hybrid
confidentiality, silent fallback to a classical ECDH receiver (`0x02` or
`0x03`) or transparent receiver (`0x00`, `0x01`, `0x04`) defeats the entire
security goal of the address without the user noticing. Requiring `0x05` to be
the sole Item of a `zu` Unified Address ensures legacy Consumers fail closed
(finding no supported Receiver), while hybrid-aware Consumers reject any
malformed mixed address outright.

Applying the same sole-item rule to Revision 2 `uvi` UIVKs keeps delegated
external hybrid viewing keys self-contained and avoids coupling `0x05` to
existing UFVK encodings (which do not carry the NU9 post-key-switch payment
FVK commitment required to derive `kem_ivk_root_0`).

## Rationale for `F4Jumble` and Bech32m compatibility

A scheme `0x00` or `0x01` Receiver Item adds a 1-byte typecode (`0x05`), a
3-byte `compactSize` length (`FD 4C 06` for `1,612`), `1,612` payload bytes,
and 16 bytes of HRP padding (`1,632` bytes total), well within ZIP 316's
`F4Jumble` bounds ($48 \le 1{,}632 \le 4{,}194{,}368$). A 97-byte UIVK Item
produces `115` raw bytes (`1 + 1 + 97 + 16`), likewise well above the 48-byte
`F4Jumble` minimum.


# Deployment

This Update ZIP specifies wallet address and viewing-key encoding rules and
requires no consensus network upgrade. Wallets adopt Typecode `0x05` alongside
Hybrid ML-KEM-1024 Note Encryption for Ironwood [^hybrid-mlkem1024] following
activation of Opaque Output Payloads for Ironwood [^opaque-payloads].


# Reference implementation

* Experimental Typecode `0x05` address and UIVK encoding/parsing prototype:
  `zakura-core/wallet-libraries` (`docs/hybrid-delivery.md` [^hybrid-delivery]).
  Note that the current experimental prototype uses a 2-byte `scheme || flags`
  header (`1,613` bytes); reconciling `scheme || flags` versus single-byte
  `scheme` (`1,612` bytes) is tracked in [Open Issues].


# Open Issues

* **`scheme 0x01` and the ZIP 316 `zu` distinguishability principle.** Confirm
  with ZIP 316 Editors whether `scheme 0x01` (whose first-contact `tag_0` is
  computable by any party who knows the address, though indistinguishable to
  observers without the address) is acceptable under `zu`, or whether `scheme
  0x01` should be split into a `tu`-only Typecode or disallowed in `zu`.
* **Single-byte `scheme` (`1,612` B) vs. `scheme || flags` (`1,613` B).**
  Reconcile the 1-byte `scheme` encoding in [^hybrid-mlkem1024] (`0x00` vs.
  `0x01`, `1,612` B) with the 2-byte `scheme(1) || flags(1)` encoding in the
  experimental `zakura-core/wallet-libraries` prototype (`1,613` B
  [^hybrid-delivery]).
* **Metadata item co-existence.** Confirm whether Revision 2 address metadata
  items such as Address Expiry (`0xE0`, `0xE1`) or Viewing Key Birthday Height
  (`0xC0`) should remain disallowed alongside `0x05` (strict sole-item rule) or
  be explicitly permitted in a future revision.
* **ZIP number assignment and `zip-0316.rst` integration.** Assign a `2xxx`
  ZIP number and synchronize the `Changelog` and `References` edits in
  `zips/zip-0316.rst` upon transition to `Proposed`.


# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol-networks]: [Zcash Protocol Specification, Version 2026.8.0 [NU6.3] or later](protocol/protocol.pdf#networks)

[^protocol-orchard-addr]: [Zcash Protocol Specification. Section 5.6.4.2: Orchard Raw Payment Addresses](protocol/protocol.pdf#orchardpaymentaddrencoding)

[^protocol-orchard-ivk]: [Zcash Protocol Specification. Section 5.6.4.3: Orchard Incoming Viewing Keys](protocol/protocol.pdf#orchardivkencoding)

[^protocol-orchard-keys]: [Zcash Protocol Specification. Section 4.2.3: Orchard Key Components](protocol/protocol.pdf#orchardkeycomponents)

[^zip-0273]: [ZIP 273: Post-Quantum Transparent Outputs](https://github.com/zcash/zips/blob/main/zips/zip-0273.md)

[^zip-0316]: [ZIP 316: Unified Addresses and Unified Viewing Keys](zip-0316.rst)

[^opaque-payloads]: [Draft ZIP: Opaque Output Payloads for Ironwood](https://github.com/zcash/zips/pull/1605)

[^hybrid-mlkem1024]: [Draft ZIP: Hybrid ML-KEM-1024 Note Encryption for Ironwood](https://github.com/zcashlabs/zips/pull/5)

[^hybrid-delivery]: [Hybrid note delivery (experimental) (`docs/hybrid-delivery.md`). `zakura-core/wallet-libraries` (`main`).](https://github.com/zakura-core/wallet-libraries/blob/main/docs/hybrid-delivery.md)
