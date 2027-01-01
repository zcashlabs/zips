    ZIP: Unassigned
    Title: ZIP 316 Registration for PQ Hybrid Ironwood Receivers, Viewing Keys, and the zpir Address Prefix
    Owners: Ryan Quinn Ford <ryan@zcashlabs.com>
    Status: Draft
    Category: Standards / Wallet
    Updates: ZIP 316
    Created: 2026-12-31
    License: MIT


# Terminology

The key words "MUST", "MUST NOT", "SHOULD", and "MAY" in this document are to
be interpreted as described in BCP 14 [^BCP14] when, and only when, they appear
in all capitals.

The terms "Unified Address", "Unified Full Viewing Key" (UFVK), "Unified
Incoming Viewing Key" (UIVK), "Unified Viewing Key" (UVK), "Producer",
"Consumer", "Sender", "Recipient", "Receiver", "Item", "Metadata Item",
"Viewing Key Item", "Typecode", "Human-Readable Part" (HRP), "Revision 0", and
"Revision 2" in this document are to be interpreted as defined in ZIP 316
[^zip-0316].

The terms "Mainnet", "Testnet", and "Regtest" are to be interpreted as defined
in the Zcash Protocol Specification [^protocol-networks].

The term "Ironwood" refers to the Ironwood shielded pool, which reuses the
43-byte Orchard raw payment address encoding [^protocol-orchard-addr] and
64-byte Orchard incoming viewing key encoding [^protocol-orchard-ivk].

The terms "hybrid receiver", "delivery scheme", "encapsulation key" (`ek`),
"KEM incoming root" (`kem_ivk_root_0`), "discovery tag" (`tag_0`, `tag_c`),
and "Ironwood full viewing key" (`raw_fvk`) are to be interpreted as defined
in Hybrid ML-KEM-1024 Note Encryption for Ironwood [^hybrid-mlkem1024].


# Abstract

This Update ZIP extends ZIP 316 [^zip-0316] Revision 2 for post-quantum hybrid
shielded payments in the Ironwood pool with two coordinated additions:

* **Typecode `0x05` (`PQ Hybrid Ironwood`)**, a Revision 2 Shielded Receiver
  and Shielded Incoming Viewing Key envelope with an invariant binary format
  (`address || scheme || scheme_data` for Receivers; `scheme || scheme_ivk_data`
  for UIVKs), carrying inline ML-KEM-1024 (`1,612` B Receiver, `97` B UIVK) as
  `scheme 0x00` [^hybrid-mlkem1024] and reserving `0x01..=0xFF` for future
  Pallas-hybrid Ironwood schemes (such as PKI-PIR or Xiphos
  [^full-pq-privacy]).
* **The `zpir` Unified Address prefix (`zpir` / `zpirtest` / `zpirregtest`)**,
  a shielded-only Revision 2 Unified Address variant carrying Typecode `0x05`
  as its sole non-Metadata Item that instructs Senders to populate opt-in
  Private Information Retrieval (PIR) discovery tags (`tag_0` / `tag_c`) in
  place of uniform random tag bytes.

Requiring Typecode `0x05` to be the sole non-Metadata Item stops accidental
downgrade to classical companion receivers by honest legacy Consumers while
keeping Revision 2 Metadata Items usable. Separating opt-in PIR discovery into
the `zpir` prefix—rather than placing it in `zu` or `tu`—preserves ZIP 316's
`zu` indistinguishability guarantee, avoids misleading users with a
transparent-associated `tu` prefix on fully shielded funds, and makes
first-contact tag linkability visually distinct while keeping Typecode `0x05`'s
wire encoding identical across `zu` and `zpir`.


# Motivation

ZIP 316 [^zip-0316] maintains the authoritative Typecode Registry and
Human-Readable Part (HRP) definitions for Unified Addresses and Unified
Viewing Keys, with additions made via `2xxx`-series Update ZIPs applied by the
ZIP Editors when the Update ZIP transitions to `Proposed` status. As of
Revision 2 (including Typecode `0x04` for post-quantum transparent outputs
assigned by ZIP 273 [^zip-0273] and Metadata Typecode `0xE2` for PQ Index
Mapping), Typecodes `0x05..=0xBF` are unassigned and no shielded post-quantum
Receiver Type exists.

Hybrid ML-KEM-1024 Note Encryption for Ironwood [^hybrid-mlkem1024] specifies
post-quantum note encryption for Variant 1 `(4, 1)` `IronwoodJoinSplit`
outputs [^opaque-payloads], supporting two wallet scanning modes:

1. **Full scanning (`zu`):** Outputs carry 32 uniform random bytes in the tag
   slot, satisfying ZIP 316's `zu` on-chain indistinguishability guarantee.
2. **Opt-in PIR payment discovery (`zpir`):** Outputs carry a deterministic
   first-contact tag (`tag_0`) followed by bilateral channel tags (`tag_c`),
   enabling sublinear private payment discovery without scanning all opaque
   payloads—at the cost of on-chain linkability across repeated first-contact
   or stateless payments to the same address.

Because static `tag_0` introduces on-chain distinguishability, ZIP 316
Revision 2 forbids it inside `zu` addresses. Conversely, reusing the `tu`
prefix for fully shielded post-quantum addresses misleads users who associate
`t` prefixes with unshielded transparent funds, even though `zpir` outputs
keep amounts, memos, and spend graphs fully shielded. Introducing a dedicated
`zpir` Revision 2 address prefix (`zpir` / `zpirtest` / `zpirregtest`) paired
with an invariant Typecode `0x05` Receiver encoding cleanly separates all
three privacy tiers (`zu` = full shielded privacy, `zpir` = shielded with
discoverable on-chain tag, `tu` = transparent-capable), causes legacy
Consumers unaware of `zpir` to fail closed on `UnknownPrefix`, and allows
future incompatible discovery tag versions to fail closed via ZIP 316's
existing `MUST-understand` Metadata range (`0xE3..=0xFC`).


# Privacy Implications

The privacy properties below are stated by adversarial role:

* **Honest legacy Consumers (accidental downgrade and tag-omission prevention).**
  Requiring Typecode `0x05` to be the sole non-Metadata Item prevents a legacy
  Consumer unaware of `0x05` from selecting a companion classical receiver
  (`0x00`, `0x01`, `0x02`, `0x03`, or `0x04`) and silently downgrading note
  confidentiality: a legacy Consumer finds no recognized receiver and fails
  closed. Likewise, any Consumer unaware of the `zpir` HRP rejects `zpir`
  addresses immediately rather than silently sending random tag bytes that a
  PIR-only wallet would miss.
* **Active intermediary (address stripping, `zu`/`zpir` rewriting, and diversifier reuse).**
  Because Typecode `0x05` embeds the 43-byte Pallas address `d || pk_d` in
  plaintext (derived from the account's shared `dk_ext || ivk_ext`), neither
  the sole-item rule nor the HRP prevents an active attacker from stripping
  `scheme || scheme_data` and re-encoding `d || pk_d` as a classical
  Ironwood/Orchard address (`0x03`), nor from unjumbling and re-encoding the
  same Typecode `0x05` Item between `zu` and `zpir` (forcing honest senders to
  emit linkable `tag_0` values on a `zu` address, or stripping PIR tags from a
  `zpir` address so a PIR-only wallet misses payments). Furthermore, issuing
  the same diversifier index $j$ as both `zu` and `zpir` (or as both classical
  and hybrid) exposes identical `d || pk_d` (and `ek`) across both addresses,
  deterministically linking them. Stateful wallets therefore draw external
  indices from a single persisted monotonic counter shared across `zu`,
  `zpir`, and classical issuance and never reuse $j$ across modes (see
  [Specification]), though stateless UIVK derivation or uncoordinated
  multi-device wallets cannot enforce cross-device non-reuse; refusal of
  classical downgrade outputs relies on wallet policy per [^hybrid-mlkem1024].
* **Quantum or discrete-logarithm adversary.** Because Typecode `0x05` embeds
  classical `d || pk_d` derived from a single account-wide `ivk_ext`, an
  adversary able to compute Pallas discrete logarithms on any single published
  `0x05` (or classical) address recovers `ivk_ext` and collapses off-chain
  diversifier unlinkability across all $2^{88}$ external addresses of that
  account (and decrypts classical Ironwood notes). ML-KEM-1024 (`scheme 0x00`)
  still preserves post-quantum note confidentiality for hybrid outputs.
* **Address-blind and address-aware chain observers (`zu` vs. `zpir`).**
  Under `zu` (Typecode `0x05`), `scheme 0x00` outputs carry a Kemeleon-encoded
  ciphertext plus 32 uniform random bytes inside Variant 1 `(4, 1)`
  `IronwoodJoinSplit` payloads [^opaque-payloads]. Assuming all conforming
  Variant 1 shielded outputs share identical framing and payload length and
  relying on the Module-LWE, Kemeleon, and key-derivation security assumptions
  of [^hybrid-mlkem1024], `zu` transactions satisfy ZIP 316's `zu`
  indistinguishability rule. Under `zpir`, first-contact payments—and *every*
  repeat payment from stateless senders such as exchanges, custodians, or
  restored wallets—carry a static `tag_0`: an address-aware observer can
  detect even a single such payment, and an address-blind chain observer can
  cluster two or more `tag_0` payments to the same address because identical
  `tag_0` values collide with probability $1$ (versus $2^{-256}$ for random
  bytes). Giving PIR discovery its own `zpir` prefix makes this privacy
  trade-off visible to users (for example, warning against posting a static
  `zpir` address for public donations) without conflating it with transparent
  `tu` addresses.
* **Untrusted lightwallet and PIR servers.** Submitting plaintext `tag_0` or
  `tag_c` queries to an untrusted server links client network identity to
  recipient transactions; private lookup requires genuine PIR or local
  scanning [^hybrid-mlkem1024].
* **Holders of a Typecode `0x05` UIVK.** Exporting a Typecode `0x05` UIVK
  reveals `dk_ext || ivk_ext || kem_ivk_root_0`, granting full incoming viewing
  authority over *both* hybrid and classical external Ironwood payments across
  all $2^{88}$ external diversifiers (as well as `tag_0` and `tag_c` channel
  tracking on decrypted external first-contact notes). Compromise of a `0x05`
  UIVK permanently destroys retroactive and prospective post-quantum
  confidentiality for that account's external incoming notes, though it does
  not expose `nk`, `ovk` / `ovk_internal`, internal change root
  `kem_ivk_root_1`, or spending authority (assuming PRF domain separation in
  [^hybrid-mlkem1024]).


# Requirements

* Assign Typecode `0x05` (`PQ Hybrid Ironwood`) in ZIP 316's Typecode Registry
  as a Revision 2 Shielded Receiver (permitted in `zu` and `zpir`, disallowed
  in `tu` and Revision 0) and a Revision 2 Shielded Incoming Viewing Key
  (permitted in `uvi`, unassigned/reserved for UFVKs).
* Define the `zpir` Revision 2 Unified Address prefix (`zpir` / `zpirtest` /
  `zpirregtest`) for shielded-only PIR-discoverable addresses carrying
  Typecode `0x05` as their sole non-Metadata Item.
* Keep Typecode `0x05`'s binary encoding invariant across `zu` and `zpir`
  (`1,612` bytes for `scheme 0x00`), leaving ZIP 316's `MUST-understand`
  Metadata range (`0xE3..=0xFC`) available for future incompatible discovery
  tag versions on `zpir`.
* Enforce a sole non-Metadata Item rule on Typecode `0x05` in both Unified
  Addresses and Unified Incoming Viewing Keys so companion classical or
  transparent receivers cannot be attached while Revision 2 Metadata Items
  remain usable.
* Delegate `scheme 0x00` cryptographic payload layout, validation, and key
  derivation normatively to [^hybrid-mlkem1024] so there is a single source of
  truth, while keeping Typecode `0x05` extensible for future Pallas-hybrid
  Ironwood schemes (such as PKI-PIR or Xiphos [^full-pq-privacy]).


# Non-requirements

* Specifying ML-KEM-1024 key derivation, Kemeleon ciphertext encoding,
  discovery tag formulas, note encryption, or wallet scanning procedures
  (owned normatively by [^hybrid-mlkem1024]).
* Defining a UFVK Item encoding for Typecode `0x05` (left unassigned/reserved
  for future Ironwood / Hinoki UFVK specifications without permanently
  blocking Typecode `0x05` in UFVKs).
* Defining a separate UIVK HRP for PIR discovery (watch-only wallets import
  standard Revision 2 `uvi` containers and select scanning mode per wallet
  configuration).
* Supporting post-Pallas shielded pools that do not use a 43-byte Pallas
  `d || pk_d` raw payment address (such protocols will use separate Typecodes).


# Specification

## Changes to ZIP 316

When this ZIP transitions to `Proposed` status, the ZIP Editors apply the
following updates to ZIP 316 [^zip-0316] (converting Markdown formatting in the
quoted blocks below to reStructuredText matching `zips/zip-0316.rst`).

### Changes to "Revisions"

In the **Revisions** section of ZIP 316 [^zip-0316], in the `addr_prefix` list
defining Human-Readable Parts, add the `zpir` prefix for Revision 2:

> * "`zpir`", if this is a shielded-only PIR-discovery UA from Revision 2
>   onward (Mainnet HRP `zpir`, Testnet HRP `zpirtest`, Regtest HRP
>   `zpirregtest`), following the same Revision 2 Bech32m case-handling rules
>   and 16-byte `F4Jumble` HRP zero-padding as `zu` and `tu`.

### Changes to "Encoding of Unified Addresses"

In the **Encoding of Unified Addresses** section of ZIP 316 [^zip-0316], in
the list of Receiver Encodings (following the entry for Typecode
$\mathtt{0x04}$ / ZIP 273 PQ transparent receivers), add:

> * For Revision 2, Typecode $\mathtt{0x05}$ — a PQ Hybrid Ironwood Shielded
>   Receiver Encoding as specified in *PQ Hybrid Ironwood Receiver Items* and
>   [^hybrid-mlkem1024].

Immediately after the paragraph describing `Receiver Encoding`, add the
following subsection:

> #### PQ Hybrid Ironwood Receiver Items
>
> A PQ Hybrid Ironwood Receiver Item has Typecode $\mathtt{0x05}$, is
> classified as a Shielded Receiver, and has the same binary encoding in both
> `zu` and `zpir` Unified Addresses, consisting of the following fields in order:
>
> * $\mathtt{address} : \mathtt{byte[43]}$ — the 43-byte raw Ironwood payment
>   address $\underline{\mathsf{d}} \mathbin{\|} \underline{\mathsf{pk\_d}}$,
>   reusing the Orchard raw payment address encoding [^protocol-orchard-addr].
> * $\mathtt{scheme} : \mathtt{byte}$ — a 1-byte delivery scheme identifier
>   local to Typecode $\mathtt{0x05}$ (see *Typecode `0x05` Scheme
>   Sub-Registry*).
> * $\mathtt{scheme\_data} : \mathtt{byte[N]}$ — scheme-specific payload bytes
>   occupying the remainder of the Item ($N = \mathtt{length} - 44$).
>
> For $\mathtt{scheme} = \mathtt{0x00}$ (Inline ML-KEM-1024, defined in
> [^hybrid-mlkem1024]), $\mathtt{length} = 1{,}612$ ($N = 1{,}568$) and
> $\mathtt{scheme\_data}$ is $\underline{\mathsf{ek}} : \mathtt{byte[1568]}$,
> the 1,568-byte FIPS 203 [^fips-203] ML-KEM-1024 encapsulation key.
>
> Producers MUST include Typecode $\mathtt{0x05}$ only as the sole
> non-Metadata Item of a Revision 2 `zu` (`zu` / `zutest` / `zuregtest`) or
> `zpir` (`zpir` / `zpirtest` / `zpirregtest`) Unified Address. Producers MUST
> NOT include Typecode $\mathtt{0x05}$ in a Revision 0 (`u`) or Revision 2
> `tu` Unified Address, MUST NOT include any Receiver other than Typecode
> $\mathtt{0x05}$ in a `zpir` Unified Address, and MUST NOT combine Typecode
> $\mathtt{0x05}$ with any other non-Metadata Item (i.e., any Item whose
> Typecode $t \neq \mathtt{0x05}$ lies outside ZIP 316's Metadata range
> $\mathtt{0xC0..=0xFC}$, including transparent, Sapling, Orchard, PQ
> transparent, Experimental $\mathtt{0xFFFA..=0xFFFF}$, or unrecognized
> non-Metadata Items). Standard Revision 2 shielded-address Metadata Items
> (such as Address Expiry $\mathtt{0xE0}$ / $\mathtt{0xE1}$) MAY accompany
> Typecode $\mathtt{0x05}$ in both `zu` and `zpir` Unified Addresses.
>
> Stateful wallet Producers managing an account with a shared
> $(\underline{\mathsf{dk}}_{\mathsf{ext}}, \underline{\mathsf{ivk}}_{\mathsf{ext}})$
> MUST allocate external diversifier indices $j$ from a single persisted
> monotonic counter shared across `zu`, `zpir`, and classical issuance, and
> MUST NOT reuse a diversifier index $j$ across classical Unified Addresses,
> `zu` Typecode $\mathtt{0x05}$ Unified Addresses, and `zpir` Typecode
> $\mathtt{0x05}$ Unified Addresses for that account (advancing to the next
> unused index $j$ whenever the user switches scanning mode).
>
> The Unified Address HRP selects the discovery-tag mode for Typecode
> $\mathtt{0x05}$:
>
> * When paying a valid `zu` Unified Address containing Typecode
>   $\mathtt{0x05}$ ($\mathtt{scheme} = \mathtt{0x00}$), conforming Senders
>   MUST apply the unlinkable non-discovery mode of [^hybrid-mlkem1024]
>   (filling the 32-byte tag slot with fresh uniform CSPRNG bytes).
> * When paying a valid `zpir` Unified Address containing Typecode
>   $\mathtt{0x05}$ ($\mathtt{scheme} = \mathtt{0x00}$) with no discovery
>   versioning Metadata Item, conforming Senders MUST apply the v1 PIR
>   discovery-tag mode of [^hybrid-mlkem1024] (emitting `tag_c` when bilateral
>   channel state exists, or `tag_0` on first contact or stateless fallback).
> * Any future incompatible discovery-tag protocol on `zpir` MUST be signaled
>   by attaching a `MUST-understand` Metadata Item (from $\mathtt{0xE3..=0xFC}$)
>   so Senders supporting only v1 `zpir` automatically reject the address per
>   ZIP 316 rather than emitting incompatible discovery tags.
>
> Consumers that recognize Typecode $\mathtt{0x05}$ or the `zpir` prefix MUST
> reject the entire Unified Address if any of the following hold:
>
> * Typecode $\mathtt{0x05}$ appears alongside any other non-Metadata Item
>   (any Item with Typecode $t \neq \mathtt{0x05}$ outside $\mathtt{0xC0..=0xFC}$,
>   including Experimental Typecodes $\mathtt{0xFFFA..=0xFFFF}$ and unrecognized
>   non-Metadata Typecodes);
> * Typecode $\mathtt{0x05}$ appears in a Revision 0 (`u`) or Revision 2 `tu`
>   Unified Address;
> * A `zpir` Unified Address does not contain Typecode $\mathtt{0x05}$ as its
>   sole non-Metadata Item, or contains any transparent Receiver or
>   unrecognized `MUST-understand` Metadata Item;
> * $\mathtt{length} < 44$;
> * $\mathtt{address} = \underline{\mathsf{d}} \mathbin{\|} \underline{\mathsf{pk\_d}}$
>   fails canonical validation per [^protocol-orchard-addr] and
>   [^protocol-orchard-keys], i.e., $\mathsf{abst}_{\mathbb{P}}(\underline{\mathsf{pk\_d}}) \in \{\bot, \mathcal{O}_{\mathbb{P}}\}$
>   (equivalently, $\underline{\mathsf{pk\_d}}$ does not canonically encode a
>   non-identity Pallas point in $\mathbb{P}^*$);
> * $\mathtt{scheme}$ is recognized by the Consumer and $\mathtt{scheme\_data}$
>   fails the length or key-validation rules defined by that scheme's
>   specification (for $\mathtt{scheme} = \mathtt{0x00}$, $\mathtt{length} \neq 1{,}612$
>   or $\underline{\mathsf{ek}}$ fails the FIPS 203 § 7.2 [^fips-203] and
>   non-degeneracy validation defined normatively in [^hybrid-mlkem1024]).
>
> Consumer APIs MUST preserve the `zu` vs. `zpir` prefix distinction alongside
> a decoded Typecode $\mathtt{0x05}$ Receiver so Senders cannot silently drop
> `zpir` discovery mode, and MUST NOT expose the inner $\mathtt{address}$
> ($\underline{\mathsf{d}} \mathbin{\|} \underline{\mathsf{pk\_d}}$) of a
> Typecode $\mathtt{0x05}$ Item as a standalone classical Receiver. Low-level
> structural wire codecs (such as address-parsing libraries without curve or
> KEM dependencies) MAY defer Pallas and KEM key validation to a higher-level
> validating Consumer, provided unvalidated decodes are never treated as
> payable.
>
> Generic UA parsing, re-encoding, and address-storage libraries that recognize
> Typecode $\mathtt{0x05}$ MUST NOT reject a `zu` or `zpir` Unified Address
> solely because $\mathtt{scheme}$ is unrecognized (not assigned in *Typecode
> `0x05` Scheme Sub-Registry*): they MUST preserve the full Item bytes and HRP
> verbatim without imposing a scheme-specific length on $\mathtt{scheme\_data}$
> (beyond $\mathtt{length} \ge 44$ and ZIP 316's `F4Jumble` bounds), so
> re-encoding reproduces the canonical Unified Address. Senders, exchanges, and
> memory-constrained hardware devices MAY reject an unrecognized
> $\mathtt{scheme}$ at payment or import time with an explicit
> unsupported-scheme error (and hardware devices MAY enforce documented buffer
> limits). Senders MUST refuse to pay any rejected Unified Address or any
> Typecode $\mathtt{0x05}$ Receiver with an unrecognized $\mathtt{scheme}$, and
> MUST NOT fall back to a different scheme, to random tag bytes on a rejected
> `zpir` address, or to classical ECDH-only delivery.

### Changes to "Encoding of Unified Full/Incoming Viewing Keys"

In the **Encoding of Unified Full/Incoming Viewing Keys** section of ZIP 316
[^zip-0316], in the list of FVK and IVK Encodings (following the bullet for
Typecode $\mathtt{0x04}$), add:

> * For Revision 2, a PQ Hybrid Ironwood Shielded Incoming Viewing Key has
>   Typecode $\mathtt{0x05}$ and the encoding specified in *PQ Hybrid Ironwood
>   Viewing Key Items*. Typecode $\mathtt{0x05}$ has no defined FVK Encoding
>   in this revision and is reserved for future UFVK assignment.

Immediately after the *PQ Viewing Key Items* subsection, add:

> #### PQ Hybrid Ironwood Viewing Key Items
>
> A PQ Hybrid Ironwood Incoming Viewing Key Item has Typecode $\mathtt{0x05}$,
> is classified as a Shielded Incoming Viewing Key, and is permitted only as
> the sole non-Metadata Item of a Revision 2 Unified Incoming Viewing Key
> (HRP `uvi`, `uvitest`, or `uviregtest`). It consists of:
>
> * $\mathtt{scheme} : \mathtt{byte}$ — the 1-byte delivery scheme identifier
>   local to Typecode $\mathtt{0x05}$.
> * $\mathtt{scheme\_ivk\_data} : \mathtt{byte[M]}$ — scheme-specific incoming
>   viewing key bytes occupying the remainder of the Item ($M = \mathtt{length} - 1$).
>
> For $\mathtt{scheme} = \mathtt{0x00}$ (defined in [^hybrid-mlkem1024]),
> $\mathtt{length} = 97$ ($M = 96$) and $\mathtt{scheme\_ivk\_data}$ is the
> concatenation of three 32-byte fields:
>
> * $\underline{\mathsf{dk}}_{\mathsf{ext}} : \mathtt{byte[32]}$ and
>   $\underline{\mathsf{ivk}}_{\mathsf{ext}} : \mathtt{byte[32]}$ — the
>   64-byte external Ironwood incoming viewing key encoded per
>   [^protocol-orchard-ivk] (with $\mathsf{LEOS2IP}_{256}(\underline{\mathsf{ivk}}_{\mathsf{ext}}) \in \{1, \dots, q_{\mathbb{P}} - 1\}$)
>   and derived from the account's Ironwood full viewing key `raw_fvk` per
>   [^hybrid-mlkem1024].
> * $\underline{\mathsf{kem\_ivk\_root}}_{0} : \mathtt{byte[32]}$ — the
>   32-byte external KEM incoming root derived per [^hybrid-mlkem1024] (all
>   $2^{256}$ 32-byte values are syntactically valid).
>
> Producers MUST NOT include Typecode $\mathtt{0x05}$ in a Revision 0 UVK,
> MUST NOT include Typecode $\mathtt{0x05}$ in a UFVK (until a future ZIP
> defines a Typecode $\mathtt{0x05}$ FVK Encoding), and MUST NOT combine
> Typecode $\mathtt{0x05}$ with any other non-Metadata Item in a UIVK.
>
> Consumers that recognize Typecode $\mathtt{0x05}$ MUST reject any Revision 0
> UVK (`uview` or `uivk`) containing Typecode $\mathtt{0x05}$, and MUST reject
> an entire Revision 2 Unified Incoming Viewing Key if any of the following
> hold:
>
> * Typecode $\mathtt{0x05}$ appears alongside any other non-Metadata Item
>   (any Item with Typecode $t \neq \mathtt{0x05}$ outside $\mathtt{0xC0..=0xFC}$,
>   including Experimental Typecodes $\mathtt{0xFFFA..=0xFFFF}$ and unrecognized
>   non-Metadata Typecodes);
> * $\mathtt{length} < 30$ (the minimum Item length required for a standalone
>   sole-item UIVK to satisfy ZIP 316's 48-byte `F4Jumble` lower bound:
>   $1 + 1 + 30 + 16 = 48$);
> * $\mathtt{scheme}$ is recognized by the Consumer and fails that scheme's
>   length or canonical key validation (for $\mathtt{scheme} = \mathtt{0x00}$,
>   $\mathtt{length} \neq 97$, $\underline{\mathsf{dk}}_{\mathsf{ext}} \mathbin{\|} \underline{\mathsf{ivk}}_{\mathsf{ext}}$
>   fails canonical parsing per [^protocol-orchard-ivk], or
>   $\mathsf{LEOS2IP}_{256}(\underline{\mathsf{ivk}}_{\mathsf{ext}}) \notin \{1, \dots, q_{\mathbb{P}} - 1\}$).
>
> Consumers that encounter Typecode $\mathtt{0x05}$ in a Revision 2 UFVK MUST
> treat it as an unrecognized Item per ZIP 316 (ignoring the reserved Item
> rather than rejecting the UFVK). Any future ZIP assigning a Typecode
> $\mathtt{0x05}$ FVK Encoding in Revision 2 UFVKs MUST either enforce
> sole-item placement or pair it with a `MUST-understand` Metadata Item so
> deployed parsers cannot silently strip `0x05` from a multi-item UFVK.
>
> Consumer APIs MUST NOT expose the inner
> $\underline{\mathsf{dk}}_{\mathsf{ext}} \mathbin{\|} \underline{\mathsf{ivk}}_{\mathsf{ext}}$
> of a Typecode $\mathtt{0x05}$ UIVK Item as a standalone classical Ironwood
> Incoming Viewing Key, MUST NOT derive standalone classical Receivers from a
> Typecode $\mathtt{0x05}$ UIVK, and MUST NOT silently credit classical-only
> (non-hybrid) Ironwood outputs discovered via $\underline{\mathsf{ivk}}_{\mathsf{ext}}$
> without enforcing the classical-downgrade policy of [^hybrid-mlkem1024].
>
> For watch-only account deduplication, a Typecode $\mathtt{0x05}$ UIVK's
> canonical account identity is $(\mathtt{scheme}, \mathtt{scheme\_ivk\_data})$
> modulo Metadata Items (such as ZIP 316 Viewing Key Birthday Height
> $\mathtt{0xC0}$). Wallets importing a second Typecode $\mathtt{0x05}$ UIVK
> with identical $(\mathtt{scheme}, \mathtt{scheme\_ivk\_data})$ MUST merge
> Metadata Items and scanning capabilities into the existing account rather
> than creating a duplicate account.
>
> Generic UVK parsing and storage libraries that recognize Typecode
> $\mathtt{0x05}$ MUST NOT reject an otherwise valid Revision 2 UIVK solely
> because $\mathtt{scheme}$ is unrecognized (not assigned in *Typecode `0x05`
> Scheme Sub-Registry*): they MUST preserve the Item verbatim, MUST NOT derive
> addresses from it, and MUST NOT claim incoming scan coverage for it.
> Watch-only wallet importers and hardware companion apps MAY reject an
> unrecognized UIVK $\mathtt{scheme}$ at import time with an explicit
> unsupported-scheme error.

### Changes to "Requirements for both Unified Addresses and Unified Viewing Keys"

In the **Requirements for both Unified Addresses and Unified Viewing Keys**
section of ZIP 316 [^zip-0316], add the following bullet after the requirement
for Revision 2 `zu` addresses:

> * In this revision, Producers MUST include Typecode $\mathtt{0x05}$ (`PQ
>   Hybrid Ironwood`) only as the sole non-Metadata Item of a Revision 2
>   Unified Address (`zu` or `zpir`) or a Revision 2 Unified Incoming Viewing
>   Key (`uvi`), and MUST NOT include any Receiver other than Typecode
>   $\mathtt{0x05}$ in a `zpir` Unified Address. Standard Revision 2 Metadata
>   Items permitted for shielded addresses or viewing keys (such as `0xC0` in
>   `uvi`, and `0xE0` / `0xE1` in `zu` or `zpir`) MAY accompany Typecode
>   $\mathtt{0x05}$. Consumers that recognize Typecode $\mathtt{0x05}$ or the
>   `zpir` prefix MUST reject any Unified Address or UIVK that combines
>   Typecode $\mathtt{0x05}$ with any other non-Metadata Item (any Item with
>   Typecode $t \neq \mathtt{0x05}$ outside $\mathtt{0xC0..=0xFC}$, including
>   Experimental Typecodes $\mathtt{0xFFFA..=0xFFFF}$).

### Changes to "Typecode Registry"

In the **Typecode Registry** section of ZIP 316 [^zip-0316], add a paragraph
immediately after the guiding-principle paragraphs for `zu` and `tu`
addresses:

> A `zpir` address is a shielded-only Revision 2 Unified Address that
> prohibits transparent Receivers while signaling that Senders emit opt-in
> PIR discovery tags (`tag_0` / `tag_c`) per [^hybrid-mlkem1024]. Although
> amounts, memos, and spend graphs remain fully shielded, a user giving out a
> `zpir` address should recognize that repeated first-contact or stateless
> payments to the same address may be linked on-chain via static `tag_0`.

Update the **Typecode Registry** table of ZIP 316 [^zip-0316] to add the
`R2 zpir` column and register Typecode `0x05`:

```text
  +-------------------+--------------------------------------+----+--------+---------+--------+
  | Typecode          | Description                          | R0 | R2 zu  | R2 zpir | R2 tu  |
  +===================+======================================+====+========+=========+========+
  | 0x00              | Transparent P2PKH                    | ✅ | ❌     | ❌      | ✅     |
  +-------------------+--------------------------------------+----+--------+---------+--------+
  | 0x01              | Transparent P2SH                     | ✅ | ❌     | ❌      | ✅     |
  +-------------------+--------------------------------------+----+--------+---------+--------+
  | 0x02              | Sapling                              | ✅ | ✅     | ❌      | ✅     |
  +-------------------+--------------------------------------+----+--------+---------+--------+
  | 0x03              | Orchard                              | ✅ | ✅     | ❌      | ✅     |
  +-------------------+--------------------------------------+----+--------+---------+--------+
  | 0x04              | PQ transparent, format 0 [4]         | ❌ | ❌     | ❌      | ✅     |
  +-------------------+--------------------------------------+----+--------+---------+--------+
  | 0x05              | PQ Hybrid Ironwood [6]               | ❌ | ✅     | ✅      | ❌     |
  +-------------------+--------------------------------------+----+--------+---------+--------+
  | 0x06..=0xBF       | Unassigned                           | ❌ | ❌     | ❌      | ❌     |
  +-------------------+--------------------------------------+----+--------+---------+--------+
  | 0xC0              | Viewing Key Birthday Height [2]      | ❌ | ❌     | ❌      | ❌     |
  +-------------------+--------------------------------------+----+--------+---------+--------+
  | 0xC1              | Seed Fingerprint [3]                 | ❌ | ❌     | ❌      | ❌     |
  +-------------------+--------------------------------------+----+--------+---------+--------+
  | 0xC2              | Key Derivation Paths [3]             | ❌ | ❌     | ❌      | ❌     |
  +-------------------+--------------------------------------+----+--------+---------+--------+
  | 0xC3..=0xDF       | Unassigned Non-MUST-understand       | ❌ | ❌     | ❌      | ❌     |
  +-------------------+--------------------------------------+----+--------+---------+--------+
  | 0xE0              | Address Expiry Height                | ❌ | ✅     | ✅      | ✅     |
  +-------------------+--------------------------------------+----+--------+---------+--------+
  | 0xE1              | Address Expiry Time                  | ❌ | ✅     | ✅      | ✅     |
  +-------------------+--------------------------------------+----+--------+---------+--------+
  | 0xE2              | PQ Index Mapping [5]                 | ❌ | ❌     | ❌      | ❌     |
  +-------------------+--------------------------------------+----+--------+---------+--------+
  | 0xE3..=0xFC       | Unassigned MUST-understand Metadata  | ❌ | ❌     | ❌      | ❌     |
  +-------------------+--------------------------------------+----+--------+---------+--------+
  | 0xFD..=0xFFF9     | Unassigned                           | ❌ | ❌     | ❌      | ❌     |
  +-------------------+--------------------------------------+----+--------+---------+--------+
  | 0xFFFA..=0xFFFF   | Experimental                         | ✅ | [1]    | ❌      | ✅     |
  +-------------------+--------------------------------------+----+--------+---------+--------+
```

and add footnote `[6]` below footnote `[5]`:

> `[6]` Shielded Receiver / Shielded Incoming Viewing Key permitted only as
> the sole non-Metadata Item of a Revision 2 `zu` or `zpir` Unified Address
> or Revision 2 `uvi` UIVK (reserved/unassigned in UFVKs). See *PQ Hybrid
> Ironwood Receiver Items*, *PQ Hybrid Ironwood Viewing Key Items*, *Typecode
> `0x05` Scheme Sub-Registry*, and [^hybrid-mlkem1024].

Immediately after the Typecode Registry footnotes (and before *Deriving
Internal Keys*), add the following subsection:

> #### Typecode `0x05` Scheme Sub-Registry
>
> The 1-byte `scheme` field local to Typecode `0x05` is governed as follows:
>
> | `scheme` | Name | Receiver Length (`zu` and `zpir`) | UIVK Length | Defining Specification |
> | --- | --- | ---: | ---: | --- |
> | `0x00` | Inline ML-KEM-1024 | `1,612` B | `97` B | [^hybrid-mlkem1024] |
> | `0x01..=0xFF` | Unassigned / Reserved | Scheme-defined ($\ge 44$ B) | Scheme-defined ($\ge 30$ B) | Future `2xxx` Update ZIPs |
>
> Additions to this sub-registry are made via `2xxx`-series Update ZIPs applied
> by the ZIP Editors when such a ZIP transitions to `Proposed` status.
> Producers MUST use only `scheme` values assigned in this table. Any
> `2xxx` Update ZIP assigning a new `scheme` under Typecode `0x05` MUST
> specify its exact Pallas-hybrid Receiver length ($\ge 44$ B, invariant
> across `zu` and `zpir`) and validation rules, its UIVK length ($\ge 30$ B if
> defined) and validation rules, Pallas diversifier separation and
> cryptographic domain separation committing to the `scheme` byte, whether the
> scheme is permitted in `zpir` addresses, and conformance with ZIP 316's `zu`
> on-chain indistinguishability invariant (including identical Variant 1
> on-chain payload length and framing across `zu`-eligible schemes).

### Changes to "Deriving a UIVK from a UFVK"

In the **Deriving a UIVK from a UFVK** section of ZIP 316 [^zip-0316], add the
following paragraph at the end of the component derivations list:

> Because Typecode $\mathtt{0x05}$ has no defined UFVK Item encoding in this
> revision, implementations performing ZIP 316 UFVK-to-UIVK derivation MUST
> NOT emit a Typecode $\mathtt{0x05}$ Item. Exporting a Typecode
> $\mathtt{0x05}$ UIVK is a separate, explicit wallet operation from the
> account's Ironwood full viewing key (`raw_fvk`) as specified in
> [^hybrid-mlkem1024].

### Changes to "Deriving a Unified Address from a UIVK"

In the **Deriving a Unified Address from a UIVK** section of ZIP 316
[^zip-0316], add the following bullet to the per-Item derivation rules:

> * For a Revision 2 UIVK whose sole non-Metadata Item is Typecode
>   $\mathtt{0x05}$ (`PQ Hybrid Ironwood`) at 88-bit ZIP 32 [^zip-0032]
>   diversifier index $j \in \{0, \dots, 2^{88} - 1\}$ (where subscript $0$
>   denotes external scope):
>
>   * If $\mathtt{scheme}$ is unrecognized, or if the caller requests
>     Revision 0, `tu`, or a companion non-Metadata Receiver, derivation MUST
>     fail (returning $\bot$).
>   * The caller selects whether to derive a standard shielded-only address
>     (`uvi` $\to$ `zu`, `uvitest` $\to$ `zutest`, `uviregtest` $\to$
>     `zuregtest`) or a PIR-discovery address (`uvi` $\to$ `zpir`, `uvitest`
>     $\to$ `zpirtest`, `uviregtest` $\to$ `zpirregtest`) matching the wallet's
>     configured scanning mode. UVK-only Metadata Items (such as
>     $\mathtt{0xC0}$) MUST NOT be copied into derived Unified Addresses.
>     Watch-only wallets using PIR-only scanning SHOULD warn users that
>     deposits sent to `zu` (random-tag) addresses are not discoverable by PIR
>     tag lookup alone, and stateful watch-only wallets MUST NOT issue the same
>     diversifier index $j$ as both `zu` and `zpir`.
>   * For $\mathtt{scheme} = \mathtt{0x00}$, derive
>     $(\underline{\mathsf{d}}_{0,j}, \underline{\mathsf{pk\_d}}_{0,j}, \underline{\mathsf{ek}}_{0,j})$
>     from $(\underline{\mathsf{dk}}_{\mathsf{ext}}, \underline{\mathsf{ivk}}_{\mathsf{ext}}, \underline{\mathsf{kem\_ivk\_root}}_{0}, j)$
>     per [^hybrid-mlkem1024]. If derivation or $\underline{\mathsf{ek}}_{0,j}$
>     validation returns $\bot$, return $\bot$ so the caller advances $j$ per
>     ZIP 316 diversifier-skipping rules; otherwise emit Typecode
>     $\mathtt{0x05}$ with payload
>     $\underline{\mathsf{d}}_{0,j} \mathbin{\|} \underline{\mathsf{pk\_d}}_{0,j} \mathbin{\|} \mathtt{0x00} \mathbin{\|} \underline{\mathsf{ek}}_{0,j}$
>     under the selected `zu` or `zpir` HRP.

### Changes to "Changelog" and "References"

Upon transition to `Proposed` status, the ZIP Editors update `Last-Updated` in
the preamble of `zips/zip-0316.rst`, append a dated entry to `Changelog`
summarizing Typecode `0x05` and the `zpir` prefix, add reference entries for
this ZIP, `[^fips-203]`, and `[^hybrid-mlkem1024]` to `References`, and map
the protocol references above (`[^protocol-orchard-addr]`,
`[^protocol-orchard-ivk]`, `[^protocol-orchard-keys]`, `[^zip-0032]`) to
ZIP 316's existing rST reference anchors.


# Rationale

## Rationale for a dedicated `zpir` prefix instead of `zu` flags or `tu` + Metadata

ZIP 316 Revision 2 forbids on-chain distinguishability inside `zu` addresses,
which rules out carrying static first-contact `tag_0` opt-in inside `zu`.
Conversely, placing a fully shielded post-quantum receiver inside `tu` (for
example, via a `tu`-only `MUST-understand` Metadata Item) creates severe UX
confusion because Zcash users associate `t` prefixes with unshielded
transparent value transfers, whereas PIR-discovery Ironwood payments keep
amounts, memos, and spend graphs fully shielded.

Introducing a dedicated `zpir` Revision 2 prefix (`zpir` / `zpirtest` /
`zpirregtest`) solves both problems cleanly:

1. Standard hybrid `zu1...` addresses satisfy ZIP 316's `zu` privacy invariant
   with no exception.
2. Users visually distinguish all three privacy tiers at a glance (`zu` = full
   shielded privacy, `zpir` = shielded with discoverable on-chain tag, `tu` =
   transparent-capable), making donation and public-address privacy warnings
   straightforward to explain in wallet UIs.
3. Any deployed Revision 2 Sender unaware of `zpir` fails closed immediately on
   `UnknownPrefix` instead of silently omitting `tag_0`—and because no legacy
   Sender can pay a `0x05`-only address anyway, adding `zpir` alongside `0x05`
   imposes negligible additional sender-adoption friction.
4. Keeping Typecode `0x05` binary-invariant at `1,612` bytes across both `zu`
   and `zpir` (rather than adding an HRP-dependent 1-byte `flags` field inside
   `0x05` for `zpir`) preserves ZIP 316's principle that a Typecode's binary
   encoding is self-contained and independent of the outer HRP. Future
   incompatible discovery-tag versions on `zpir` can attach a `MUST-understand`
   Metadata Item (`0xE3..=0xFC`), causing v1 `zpir` Senders to fail closed
   without touching Typecode `0x05`'s `scheme` byte.

## Rationale for the Pallas-hybrid `address || scheme || scheme_data` envelope

Keeping the 43-byte Pallas `d || pk_d` prefix at offset `0` matches the
hybrid Ironwood design shared by both inline ML-KEM-1024 (`scheme 0x00`,
`1,612` B) and future Pallas-hybrid Ironwood schemes—including short PKI-PIR
receivers and diversifiable hybrid KEMs such as Xiphos-768
(`address(43) || scheme(1) || pk^X_d(992)` = `1,036` B, with a matching
97-byte UIVK `scheme(1) || dk_ext(32) || ivk_ext(32) || ivk^X(32)`
[^full-pq-privacy]). Multiplexing these Pallas-hybrid schemes under one
top-level Typecode mirrors ZIP 316 Typecode `0x04` (`PQ transparent, format
0`) without exhausting top-level Receiver Typecodes. A future non-Pallas
shielded pool would receive its own Typecode.

## Rationale for the sole non-Metadata Item rule and reserved UFVK handling

Forbidding companion non-Metadata Receivers prevents honest legacy Consumers
unaware of `0x05` from falling back to a classical ECDH or transparent
receiver while still permitting standard Revision 2 Metadata Items such as
Viewing Key Birthday Height (`0xC0`, essential for fast watch-only restore)
and Address Expiry (`0xE0` / `0xE1`). Leaving Typecode `0x05` unassigned in
UFVKs—without mandating `MUST reject`—avoids burning Typecode `0x05` when
future Ironwood / Hinoki specifications introduce a full viewing key encoding
for `raw_fvk`.

## Rationale for `F4Jumble`, Bech32m lengths, and integrator ergonomics

A `scheme 0x00` Receiver Item encodes a 1-byte typecode (`0x05`), a 3-byte
`compactSize` length (`FD 4C 06` for `1,612`), `1,612` payload bytes, and 16
bytes of HRP padding (`1,632` unjumbled bytes), well within ZIP 316's
`F4Jumble` bounds ($48 \le 1{,}632 \le 4{,}194{,}368$; all HRPs including
`zpirregtest` at 11 bytes fit within the 16-byte HRP padding field). The
resulting Bech32m strings are `2,621` chars (`zu1...`), `2,625` (`zutest1...`),
`2,628` (`zuregtest1...`), `2,623` (`zpir1...`), `2,627` (`zpirtest1...`), and
`2,630` (`zpirregtest1...`); a 97-byte UIVK encodes to `194`–`201` chars (`115`
unjumbled bytes; enforcing `length >= 30` guarantees even unrecognized
sole-item UIVK schemes satisfy $1 + 1 + 30 + 16 = 48$).

Because `2,621`–`2,623` lowercase characters exceed ISO/IEC 18004 QR Version 40
at ECC-M/Q/H—and ZIP 321 payment URIs carrying a `zpir1...` address plus a
512-byte memo (~`3,336` bytes) exceed QR Version 40 Byte mode even at ECC-L
(`2,953` bytes), while Bech32m loses guaranteed multi-error detection past
1,023 characters—wallets and exchanges should use multi-part animated QR
transport, NFC, deep links, or clipboard transfer (with uppercase alphanumeric
`ZU1...` / `ZPIR1...` as a fallback only for bare addresses), allocate at
least 4 KB for address storage columns, and verify multi-byte `compactSize`
parsing. Watch-only scanners importing a `0x05` UIVK without `0xC0` (or with a
birthday height predating Ironwood activation) should clamp scanning to at
least Ironwood activation height, and note that deposit-only `0x05` UIVKs
cannot report spends, change, or outgoing history.


# Deployment

This Update ZIP specifies wallet address and viewing-key encoding rules and
requires no consensus network upgrade. Affected ecosystem components and
adoption targets include `zcash_address`, `zcash_keys`, `zcash_client_backend`,
`zcash-light-client-ffi`, `ZcashLightClientKit`, `zcash-android-wallet-sdk`,
exchanges, and hardware signers, adopting Typecode `0x05` and the `zpir`
prefix alongside Hybrid ML-KEM-1024 Note Encryption for Ironwood
[^hybrid-mlkem1024] following activation of Opaque Output Payloads for Ironwood
[^opaque-payloads]. Wallets should gate default Mainnet Typecode `0x05` address
generation behind activation of [^opaque-payloads] so users do not issue
unpayable addresses.

While this ZIP remains in `Draft` status, experimental Mainnet prototypes
should use ZIP 316's experimental Typecode range (`0xFFFA..=0xFFFF`) rather
than unassigned `0x05`; feature-flagged `0x05` / `zpir` prototypes should be
restricted to Testnet, Regtest, and devnets until `Proposed`.


# Reference implementation

* Typecode `0x05` and `zpir` / `zpirtest` / `zpirregtest` address and UIVK
  encoding/parsing implementation: `zakura-core/common` pull request #1514
  (`crates/zcash_address/src/kind/unified/hybrid.rs`) and
  `zakura-core/wallet-libraries` pull request #785 (`docs/hybrid-delivery.md`
  [^hybrid-delivery]). Note that `zakura-core/common` pull request #1519 and
  `zakura-core/wallet-libraries` pull request #788 also explore an
  HRP-dependent 1-byte `flags` field (`1,613` bytes in `zpir`), whereas this
  specification keeps Typecode `0x05` invariant at `1,612` bytes across `zu`
  and `zpir` and delegates future `zpir` tag versioning to ZIP 316's
  `MUST-understand` Metadata range.


# Open Issues

* **ZIP 316 Revision labeling and `zpir` HRP acceptance.** Confirm with the
  ZIP 316 Editors whether adding `zpir` / `zpirtest` / `zpirregtest` should
  be applied as an opt-in extension to Revision 2 (as specified above) or
  numbered as ZIP 316 Revision 3, and confirm the final prefix string (`zpir`
  vs. a 2-letter alternative such as `zd`).
* **Reconciling `zpir` versioning (`1,612` B + `MUST-understand` Metadata vs. `1,613` B `flags` byte).**
  Reconcile `zakura-core/common` pull request #1519 and
  `zakura-core/wallet-libraries` pull request #788 (`1,613`-byte `zpir` item
  with inline `flags = 0x00`, rejecting all metadata) with this ZIP's
  invariant `1,612`-byte Typecode `0x05` item + future `MUST-understand`
  Metadata versioning before `Proposed`.
* **Future Typecode `0x05` UFVK Item.** Coordinate with the Hinoki / Ironwood
  account viewing-key specification on whether `raw_fvk` will occupy Typecode
  `0x05` in UFVKs or a dedicated Ironwood UFVK Typecode.
* **ZIP 0 `Proposed` transition gates.** Before transitioning from `Draft` to
  `Proposed`: (1) merge [^hybrid-mlkem1024] and [^opaque-payloads] into
  `zcash/zips`, assign ZIP numbers, and advance both to at least `Proposed` so
  Active ZIP 316 carries no normative references to Draft or external-fork
  specs, (2) complete and cite an independent security review of both this ZIP
  and [^hybrid-mlkem1024] (including classical/QROM proofs, Zcash 125-bit
  margins, and Kemeleon indistinguishability/constant-time bounds), (3) add
  reproducible positive and negative `zu`/`zpir`/`uvi`/derivation/boundary
  test vectors in `zcash-test-vectors`, and (4) assign a `2xxx` ZIP number and
  verify exact `zips/zip-0316.rst` footnote numbering (`[6]`) and `Changelog`
  edits against `main`.


# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol-networks]: [Zcash Protocol Specification, Version 2026.8.0 [NU6.3] or later](protocol/protocol.pdf#networks)

[^protocol-orchard-addr]: [Zcash Protocol Specification. Section 5.6.4.2: Orchard Raw Payment Addresses](protocol/protocol.pdf#orchardpaymentaddrencoding)

[^protocol-orchard-ivk]: [Zcash Protocol Specification. Section 5.6.4.3: Orchard Incoming Viewing Keys](protocol/protocol.pdf#orchardivkencoding)

[^protocol-orchard-keys]: [Zcash Protocol Specification. Section 4.2.3: Orchard Key Components](protocol/protocol.pdf#orchardkeycomponents)

[^fips-203]: [NIST FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard. August 2024.](https://doi.org/10.6028/NIST.FIPS.203)

[^zip-0032]: [ZIP 32: Shielded Hierarchical Deterministic Wallets](zip-0032.rst)

[^zip-0273]: [ZIP 273: Post-Quantum Transparent Outputs](zip-0273.md)

[^zip-0316]: [ZIP 316: Unified Addresses and Unified Viewing Keys](zip-0316.rst)

[^opaque-payloads]: [Draft ZIP: Opaque Output Payloads for Ironwood](https://github.com/zcash/zips/pull/1605)

[^hybrid-mlkem1024]: [Draft ZIP: Hybrid ML-KEM-1024 Note Encryption for Ironwood](https://github.com/zcashlabs/zips/pull/5)

[^full-pq-privacy]: [Draft ZIP: Full Post-Quantum Privacy. Jack Grigg.](https://github.com/zcash/zips/pull/1499)

[^hybrid-delivery]: [Hybrid note delivery (experimental) (`docs/hybrid-delivery.md`). `zakura-core/wallet-libraries` (`main`).](https://github.com/zakura-core/wallet-libraries/blob/main/docs/hybrid-delivery.md)
