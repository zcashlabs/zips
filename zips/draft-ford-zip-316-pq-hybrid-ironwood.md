    ZIP: Unassigned
    Title: ZIP 316 Typecode Registration for PQ Hybrid Ironwood Receivers, Viewing Keys, and PIR Discovery Metadata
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

This Update ZIP registers two Typecodes in the ZIP 316 [^zip-0316] Typecode
Registry for post-quantum hybrid shielded payments in the Ironwood pool:

* **Typecode `0x05` (`PQ Hybrid Ironwood`)**, a Revision 2 Shielded Receiver
  and Shielded Incoming Viewing Key envelope
  (`address || scheme || scheme_data` for Receivers; `scheme || scheme_ivk_data`
  for UIVKs), carrying inline ML-KEM-1024 as `scheme 0x00` [^hybrid-mlkem1024]
  and reserving `0x01..=0xFF` for future Pallas-hybrid Ironwood schemes (such
  as PKI-PIR or Xiphos [^full-pq-privacy]).
* **Typecode `0xE3` (`PIR Payment Discovery Opt-In`)**, a Revision 2
  `MUST-understand` Metadata Item permitted in `tu` addresses and `uvi` viewing
  keys (prohibited in `zu`) that instructs Senders to emit opt-in PIR
  discovery tags (`tag_0` / `tag_c`) instead of uniform random tag bytes.

Requiring Typecode `0x05` to be the sole non-Metadata Item stops accidental
downgrade to classical companion receivers by honest legacy Consumers while
keeping Revision 2 Metadata Items usable. Separating opt-in PIR tags into
`tu`-only `MUST-understand` Metadata `0xE3` preserves ZIP 316's `zu`
indistinguishability guarantee for standard hybrid addresses without any
exception.


# Motivation

ZIP 316 [^zip-0316] maintains the authoritative Typecode Registry for Unified
Addresses and Unified Viewing Keys and states that additions to the registry
are made via `2xxx`-series Update ZIPs applied by the ZIP Editors when the
Update ZIP transitions to `Proposed` status. As of Revision 2 (including
Typecode `0x04` for post-quantum transparent outputs assigned by ZIP 273
[^zip-0273] and Metadata Typecode `0xE2` for PQ Index Mapping), Typecodes
`0x05..=0xBF` and `MUST-understand` Metadata Typecodes `0xE3..=0xFC` are
unassigned, and no shielded post-quantum Receiver Type exists.

Hybrid ML-KEM-1024 Note Encryption for Ironwood [^hybrid-mlkem1024] specifies
post-quantum note encryption for Variant 1 `(4, 1)` `IronwoodJoinSplit`
outputs [^opaque-payloads], supporting both standard unlinkable payments
(uniform random 32-byte tag slot) and opt-in Private Information Retrieval
(PIR) discovery payments (static first-contact `tag_0` and bilateral `tag_c`).
ZIP 316 Revision 2 explicitly separates `zu` addresses (whose transaction
construction must not introduce on-chain distinguishability) from `tu`
addresses (which permit items that may leak additional on-chain information)
and mandates that any metadata item disallowed in `zu` be placed in the
`MUST-understand` Metadata range.

Registering Typecode `0x05` as a Pallas-hybrid Ironwood container (usable in
`zu` and `tu`) alongside `tu`-only `MUST-understand` Metadata `0xE3` aligns
post-quantum shielded delivery with ZIP 316's existing privacy architecture,
gives ZIP 316 owners a focused specification surface, and establishes one
canonical Typecode shared across Pallas-hybrid Ironwood schemes.


# Privacy Implications

The privacy properties below are stated by adversarial role:

* **Honest legacy Consumers (accidental downgrade prevention).** Requiring
  Typecode `0x05` to be the sole non-Metadata Item prevents a legacy Consumer
  unaware of `0x05` from selecting a companion classical receiver (`0x00`,
  `0x01`, `0x02`, `0x03`, or `0x04`) and silently downgrading note
  confidentiality: a legacy Consumer finds no recognized receiver and fails
  closed.
* **Active intermediary (address stripping, `0xE3` injection/stripping, and diversifier reuse).**
  Because Typecode `0x05` embeds the 43-byte Pallas address `d || pk_d` in
  plaintext (derived from the account's shared `dk_ext || ivk_ext`), the
  sole-item rule does *not* stop an active attacker from stripping
  `scheme || scheme_data` and re-encoding `d || pk_d` as a classical
  Ironwood/Orchard address. Similarly, because `0xE3` carries only the public
  `discovery_version` byte alongside the same `0x05` payload, an active
  intermediary can rewrite a `zu` (`0x05`) address into a `tu` (`0x05` + `0xE3`)
  address (forcing honest senders to emit linkable `tag_0` values) or strip
  `0xE3` from a `tu` address into `zu` (causing PIR-only light wallets to miss
  incoming payments). Furthermore, reusing the same diversifier index $j$
  across classical, `zu` (`0x05`), and `tu` (`0x05` + `0xE3`) UAs for the same
  account deterministically links those addresses via identical `d || pk_d`.
  Stateful wallets avoid reusing $j$ across those address classes (see
  [Specification]), though stateless UIVK derivation accepts caller-chosen $j$
  and cannot enforce cross-device non-reuse; refusal of classical downgrade
  outputs relies on wallet policy as specified in [^hybrid-mlkem1024].
* **Quantum-capable adversary (CRQC / harvest-now, decrypt-later).** Because
  Typecode `0x05` embeds classical `d || pk_d` derived from a single
  account-wide `ivk_ext`, a cryptographically relevant quantum computer
  breaking Pallas discrete logarithms on any single published `0x05` (or
  classical) address recovers `ivk_ext` and collapses off-chain diversifier
  unlinkability across all $2^{88}$ addresses of the account (and decrypts
  classical Ironwood notes). ML-KEM-1024 (`scheme 0x00`) still preserves
  post-quantum note confidentiality for hybrid outputs.
* **Address-blind and address-aware chain observers (`zu` vs. `tu` + `0xE3`).**
  Under `zu` (Typecode `0x05` without `0xE3`), `scheme 0x00` outputs carry a
  Kemeleon-encoded ciphertext plus 32 uniform random bytes inside Variant 1
  `(4, 1)` `IronwoodJoinSplit` payloads [^opaque-payloads]. Assuming all
  conforming Variant 1 shielded outputs share identical framing and payload
  length and relying on the Module-LWE, Kemeleon, and key-derivation security
  assumptions of [^hybrid-mlkem1024], `zu` transactions satisfy ZIP 316's `zu`
  indistinguishability rule. When Metadata Item `0xE3` is attached (permitted
  only in `tu` addresses), first-contact payments—and *every* repeat payment
  from stateless senders such as exchanges, custodians, or restored wallets—
  carry a static `tag_0`: an address-aware observer can detect even a single
  such payment, and an address-blind chain observer can cluster two or more
  `tag_0` payments to the same address because identical `tag_0` values collide
  with probability $1$ (versus $2^{-256}$ for random bytes). Requiring `tu` for
  `0xE3` makes this privacy trade-off visible in the address prefix and forces
  non-supporting senders to fail closed.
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
  as a Revision 2 Shielded Receiver (permitted in `zu` and `tu`, disallowed in
  Revision 0) and a Revision 2 Shielded Incoming Viewing Key (permitted in
  `uvi`, unassigned/reserved for UFVKs).
* Assign `MUST-understand` Metadata Typecode `0xE3` (`PIR Payment Discovery
  Opt-In`) in ZIP 316's Typecode Registry, permitted in Revision 2 `tu`
  addresses and `uvi` viewing keys and prohibited in `zu` and Revision 0.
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
* Supporting post-Pallas shielded pools that do not use a 43-byte Pallas
  `d || pk_d` raw payment address (such protocols will use separate Typecodes).


# Specification

## Changes to ZIP 316

When this ZIP transitions to `Proposed` status, the ZIP Editors apply the
following updates to ZIP 316 [^zip-0316] (converting Markdown formatting in the
quoted blocks below to reStructuredText matching `zips/zip-0316.rst`).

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
> classified as a Shielded Receiver, and consists of the following fields in
> order:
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
> non-Metadata Item of a Revision 2 Unified Address (HRP `zu` / `zutest` /
> `zuregtest`, or `tu` / `tutest` / `turegtest` when accompanied by a
> `tu`-only Metadata Item such as `0xE3`). Producers MUST NOT include Typecode
> $\mathtt{0x05}$ in a Revision 0 Unified Address and MUST NOT combine Typecode
> $\mathtt{0x05}$ with any other non-Metadata Item (i.e., any Item whose
> Typecode $t \neq \mathtt{0x05}$ lies outside ZIP 316's Metadata range
> $\mathtt{0xC0..=0xFC}$, including transparent, Sapling, Orchard, PQ
> transparent, Experimental $\mathtt{0xFFFA..=0xFFFF}$, or unrecognized
> non-Metadata Items). Stateful wallet Producers managing an account with a
> shared $(\underline{\mathsf{dk}}_{\mathsf{ext}}, \underline{\mathsf{ivk}}_{\mathsf{ext}})$
> MUST NOT reuse a diversifier index $j$ across classical Unified Addresses,
> `zu` Typecode $\mathtt{0x05}$ Unified Addresses, and `tu` Typecode
> $\mathtt{0x05}$ + $\mathtt{0xE3}$ Unified Addresses for that account.
>
> Consumers that recognize Typecode $\mathtt{0x05}$ MUST reject the entire
> Unified Address if any of the following hold:
>
> * Typecode $\mathtt{0x05}$ appears alongside any other non-Metadata Item
>   (any Item with Typecode $t \neq \mathtt{0x05}$ outside $\mathtt{0xC0..=0xFC}$,
>   including Experimental Typecodes $\mathtt{0xFFFA..=0xFFFF}$ and unrecognized
>   non-Metadata Typecodes);
> * Typecode $\mathtt{0x05}$ appears in a Revision 0 Unified Address;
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
> Consumer APIs MUST NOT expose the inner $\mathtt{address}$
> ($\underline{\mathsf{d}} \mathbin{\|} \underline{\mathsf{pk\_d}}$) of a
> Typecode $\mathtt{0x05}$ Item as a standalone classical Receiver. Low-level
> structural wire codecs (such as address-parsing libraries without curve or
> KEM dependencies) MAY defer Pallas and KEM key validation to a higher-level
> validating Consumer, provided unvalidated decodes are never treated as
> payable.
>
> Generic UA parsing, re-encoding, and address-storage libraries that recognize
> Typecode $\mathtt{0x05}$ MUST NOT reject a Unified Address solely because
> $\mathtt{scheme}$ is unrecognized (not assigned in *Typecode `0x05` Scheme
> Sub-Registry*): they MUST preserve the full Item bytes verbatim without
> imposing a scheme-specific length on $\mathtt{scheme\_data}$ (beyond
> $\mathtt{length} \ge 44$ and ZIP 316's `F4Jumble` bounds), so re-encoding
> reproduces the canonical Unified Address. Senders, exchanges, and
> memory-constrained hardware devices MAY reject an unrecognized
> $\mathtt{scheme}$ at payment or import time with an explicit
> unsupported-scheme error (and hardware devices MAY enforce documented buffer
> limits). Senders MUST refuse to pay any rejected Unified Address or any
> Typecode $\mathtt{0x05}$ Receiver with an unrecognized $\mathtt{scheme}$, and
> MUST NOT fall back to a different scheme or to classical ECDH-only delivery.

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
> modulo Metadata Items (such as $\mathtt{0xC0}$ or $\mathtt{0xE3}$). Wallets
> importing a second Typecode $\mathtt{0x05}$ UIVK with identical
> $(\mathtt{scheme}, \mathtt{scheme\_ivk\_data})$ MUST merge Metadata Items
> and scanning capabilities into the existing account rather than creating a
> duplicate account.
>
> Generic UVK parsing and storage libraries that recognize Typecode
> $\mathtt{0x05}$ MUST NOT reject an otherwise valid Revision 2 UIVK solely
> because $\mathtt{scheme}$ is unrecognized (not assigned in *Typecode `0x05`
> Scheme Sub-Registry*): they MUST preserve the Item verbatim, MUST NOT derive
> addresses from it, and MUST NOT claim incoming scan coverage for it.
> Watch-only wallet importers and hardware companion apps MAY reject an
> unrecognized UIVK $\mathtt{scheme}$ at import time with an explicit
> unsupported-scheme error.

### Changes to "Metadata Items"

In the **Metadata Items** section of ZIP 316 [^zip-0316], immediately after
*PQ Index Mapping Metadata* ($\mathtt{0xE2}$), add the following subsection:

> #### PIR Payment Discovery Opt-In Metadata
>
> Typecode $\mathtt{0xE3}$ is a MUST-understand Metadata Item indicating that
> a Recipient opts into Private Information Retrieval (PIR) payment discovery
> tags for a Typecode $\mathtt{0x05}$ Receiver or UIVK.
>
> Its Item value is a single byte:
>
> * $\mathtt{discovery\_version} : \mathtt{byte}$ — the discovery tag protocol
>   version (1-indexed; $\mathtt{0x00}$ is reserved as invalid). Version
>   $\mathtt{0x01}$ selects the `tag_0` / `tag_c` discovery tag protocol
>   specified in [^hybrid-mlkem1024] for Typecode $\mathtt{0x05}$
>   $\mathtt{scheme} = \mathtt{0x00}$ (and any future `scheme` that explicitly
>   declares $\mathtt{0xE3}$ version $\mathtt{0x01}$ compatibility). Values
>   $\mathtt{0x00}$ and $\mathtt{0x02}$ through $\mathtt{0xFF}$ are unassigned;
>   additions are made via `2xxx`-series Update ZIPs applied by the ZIP Editors
>   upon transition to `Proposed` status.
>
> Producers MUST use only assigned $\mathtt{discovery\_version}$ values paired
> with a compatible Typecode $\mathtt{0x05}$ $\mathtt{scheme}$, and MAY
> include Typecode $\mathtt{0xE3}$ only in:
>
> * a Revision 2 `tu` / `tutest` / `turegtest` Unified Address whose sole
>   non-Metadata Item is Typecode $\mathtt{0x05}$ (`PQ Hybrid Ironwood`), or
> * a Revision 2 `uvi` / `uvitest` / `uviregtest` Unified Incoming Viewing Key
>   whose sole non-Metadata Item is Typecode $\mathtt{0x05}$.
>
> Producers MUST NOT include Typecode $\mathtt{0xE3}$ in a `zu` Unified
> Address, in a Revision 0 Unified Address or UVK, in a UFVK, or in any
> Unified Address or UIVK where Typecode $\mathtt{0x05}$ is not the sole
> non-Metadata Item.
>
> Because Typecode $\mathtt{0xE3}$ is a `MUST-understand` Metadata Item, any
> Revision 2 Consumer that does not recognize $\mathtt{0xE3}$ MUST reject the
> entire Unified Address or UVK per ZIP 316. Consumers that recognize
> Typecode $\mathtt{0xE3}$ MUST reject the entire Unified Address or UVK if
> $\mathtt{length} \neq 1$, if $\mathtt{discovery\_version}$ is unrecognized
> (not assigned for `0xE3`), if $\mathtt{0xE3}$ appears in a `zu` address, in
> a Revision 0 address or UVK, or in a UFVK, if Typecode $\mathtt{0x05}$ is not
> the sole non-Metadata Item, or if the Consumer recognizes both
> $\mathtt{discovery\_version}$ and Typecode $\mathtt{0x05}$'s $\mathtt{scheme}$
> and they are not declared compatible.
>
> Mode selection for Senders is keyed strictly on the presence or absence of
> Typecode $\mathtt{0xE3}$—Senders MUST NOT gate discovery-tag emission on the
> `tu` HRP alone (for example, if a future `tu`-only Metadata Item accompanies
> `0x05` without `0xE3`):
>
> * When paying a valid `tu` Unified Address containing Typecode
>   $\mathtt{0x05}$ ($\mathtt{scheme} = \mathtt{0x00}$) and Typecode
>   $\mathtt{0xE3}$ ($\mathtt{discovery\_version} = \mathtt{0x01}$), conforming
>   Senders apply the PIR discovery-tag mode of [^hybrid-mlkem1024] (emitting
>   `tag_c` when bilateral channel state exists, or `tag_0` on first contact or
>   stateless fallback).
> * When paying any valid Revision 2 Unified Address (`zu` or `tu`) containing
>   Typecode $\mathtt{0x05}$ ($\mathtt{scheme} = \mathtt{0x00}$) without
>   Typecode $\mathtt{0xE3}$, conforming Senders apply the unlinkable
>   non-discovery mode of [^hybrid-mlkem1024] (filling the 32-byte tag slot
>   with fresh uniform CSPRNG bytes).
>
> On a Revision 2 `uvi` UIVK, Metadata Item $\mathtt{0xE3}$ signals that the
> viewing key opts into PIR discovery for derived `tu` addresses and watch-only
> PIR scanning per [^hybrid-mlkem1024]. Full-scanning watch-only wallets scan
> all Variant 1 outputs regardless of whether $\mathtt{0xE3}$ is present;
> PIR-only watch-only wallets SHOULD warn users that deposits sent to `zu`
> (random-tag) addresses are not discoverable by PIR tag lookup alone.

### Changes to "Requirements for both Unified Addresses and Unified Viewing Keys"

In the **Requirements for both Unified Addresses and Unified Viewing Keys**
section of ZIP 316 [^zip-0316], add the following bullet after the requirement
for Revision 2 `zu` addresses:

> * In this revision, Producers MUST include Typecode $\mathtt{0x05}$ (`PQ
>   Hybrid Ironwood`) only as the sole non-Metadata Item of a Revision 2
>   Unified Address (`zu` or `tu`) or a Revision 2 Unified Incoming Viewing Key
>   (`uvi`). Standard Revision 2 Metadata Items permitted for the address or
>   viewing-key type (such as `0xC0`, `0xE0`, `0xE1`, and—for `tu` / `uvi`
>   only—`0xE3`) MAY accompany Typecode $\mathtt{0x05}$. Consumers that
>   recognize Typecode $\mathtt{0x05}$ MUST reject any Unified Address or UIVK
>   that combines Typecode $\mathtt{0x05}$ with any other non-Metadata Item
>   (any Item with Typecode $t \neq \mathtt{0x05}$ outside $\mathtt{0xC0..=0xFC}$,
>   including Experimental Typecodes $\mathtt{0xFFFA..=0xFFFF}$).

### Changes to "Typecode Registry"

In the **Typecode Registry** table of ZIP 316 [^zip-0316], replace:

```text
  | 0x05..=0xBF       | Unassigned                           | ❌ | ❌     | ❌     |
```

with:

```text
  | 0x05              | PQ Hybrid Ironwood [6]               | ❌ | ✅     | ✅     |
  +-------------------+--------------------------------------+----+--------+--------+
  | 0x06..=0xBF       | Unassigned                           | ❌ | ❌     | ❌     |
```

and replace:

```text
  | 0xE3..=0xFC       | Unassigned MUST-understand Metadata  | ❌ | ❌     | ❌     |
```

with:

```text
  | 0xE3              | PIR Payment Discovery Opt-In [7]     | ❌ | ❌     | ✅     |
  +-------------------+--------------------------------------+----+--------+--------+
  | 0xE4..=0xFC       | Unassigned MUST-understand Metadata  | ❌ | ❌     | ❌     |
```

and add footnotes `[6]` and `[7]` below footnote `[5]`:

> `[6]` Shielded Receiver / Shielded Incoming Viewing Key permitted only as
> the sole non-Metadata Item of a Revision 2 `zu` or `tu` Unified Address or
> Revision 2 `uvi` UIVK (reserved/unassigned in UFVKs). See *PQ Hybrid
> Ironwood Receiver Items*, *PQ Hybrid Ironwood Viewing Key Items*, *Typecode
> `0x05` Scheme Sub-Registry*, and [^hybrid-mlkem1024].
>
> `[7]` Permitted only in Revision 2 `tu` Unified Addresses and Revision 2
> `uvi` UIVKs containing Typecode `0x05`. See *PIR Payment Discovery Opt-In
> Metadata* and [^hybrid-mlkem1024].

Immediately after the Typecode Registry footnotes (and before *Deriving
Internal Keys*), add the following subsection:

> #### Typecode `0x05` Scheme Sub-Registry
>
> The 1-byte `scheme` field local to Typecode `0x05` is governed as follows:
>
> | `scheme` | Name | Receiver Length | UIVK Length | Defining Specification |
> | --- | --- | ---: | ---: | --- |
> | `0x00` | Inline ML-KEM-1024 | `1,612` B | `97` B | [^hybrid-mlkem1024] |
> | `0x01..=0xFF` | Unassigned / Reserved | Scheme-defined ($\ge 44$ B) | Scheme-defined ($\ge 30$ B) | Future `2xxx` Update ZIPs |
>
> Additions to this sub-registry are made via `2xxx`-series Update ZIPs applied
> by the ZIP Editors when such a ZIP transitions to `Proposed` status.
> Producers MUST use only `scheme` values assigned in this table. Any
> `2xxx` Update ZIP assigning a new `scheme` under Typecode `0x05` MUST
> specify its exact Pallas-hybrid Receiver length ($\ge 44$ B) and validation
> rules, its UIVK length ($\ge 30$ B if defined) and validation rules, Pallas
> diversifier separation and cryptographic domain separation committing to the
> `scheme` byte, compatibility with Metadata Item $\mathtt{0xE3}$, and
> conformance with ZIP 316's `zu` on-chain indistinguishability invariant
> (including identical Variant 1 on-chain payload length and framing across
> `zu`-eligible schemes, without relying on `tu`-only Metadata).

### Changes to "Deriving a UIVK from a UFVK"

In the **Deriving a UIVK from a UFVK** section of ZIP 316 [^zip-0316], add the
following paragraph at the end of the component derivations list:

> Because Typecode $\mathtt{0x05}$ has no defined UFVK Item encoding in this
> revision, implementations performing ZIP 316 UFVK-to-UIVK derivation MUST
> NOT emit a Typecode $\mathtt{0x05}$ Item (nor a Typecode $\mathtt{0xE3}$
> Metadata Item). Exporting a Typecode $\mathtt{0x05}$ UIVK is a separate,
> explicit wallet operation from the account's Ironwood full viewing key
> (`raw_fvk`) as specified in [^hybrid-mlkem1024].

### Changes to "Deriving a Unified Address from a UIVK"

In the **Deriving a Unified Address from a UIVK** section of ZIP 316
[^zip-0316], add the following bullet to the per-Item derivation rules:

> * For a Revision 2 UIVK whose sole non-Metadata Item is Typecode
>   $\mathtt{0x05}$ (`PQ Hybrid Ironwood`) at 88-bit ZIP 32 [^zip-0032]
>   diversifier index $j \in \{0, \dots, 2^{88} - 1\}$ (where subscript $0$
>   denotes external scope):
>
>   * If $\mathtt{scheme}$ is unrecognized, or if the caller requests
>     Revision 0 or a companion non-Metadata Receiver, derivation MUST fail
>     (returning $\bot$).
>   * If the UIVK carries Metadata Item $\mathtt{0xE3}$, the caller requests
>     $\mathtt{0xE3}$, or the caller attaches any other `tu`-only Metadata
>     Item, the derived Unified Address MUST use the matching `tu` HRP
>     (`uvi` $\to$ `tu`, `uvitest` $\to$ `tutest`, `uviregtest` $\to$
>     `turegtest`); if the caller explicitly requests `zu` in any of these
>     cases, derivation MUST fail (returning $\bot$). When $\mathtt{0xE3}$ is
>     carried by the UIVK, the derived address MUST include $\mathtt{0xE3}$
>     with the same $\mathtt{discovery\_version}$ (returning $\bot$ if the
>     caller requests a conflicting version); when $\mathtt{0xE3}$ is requested
>     on a UIVK without $\mathtt{0xE3}$, the derived address MUST include
>     $\mathtt{0xE3}$ with the caller-specified recognized
>     $\mathtt{discovery\_version}$ (returning $\bot$ if unrecognized or
>     incompatible with $\mathtt{scheme}$). UVK-only Metadata Items (such as
>     $\mathtt{0xC0}$) MUST NOT be copied into derived Unified Addresses.
>   * Otherwise, the derived Unified Address MUST use the matching `zu` HRP
>     (`uvi` $\to$ `zu`, `uvitest` $\to$ `zutest`, `uviregtest` $\to$
>     `zuregtest`).
>   * For $\mathtt{scheme} = \mathtt{0x00}$, derive
>     $(\underline{\mathsf{d}}_{0,j}, \underline{\mathsf{pk\_d}}_{0,j}, \underline{\mathsf{ek}}_{0,j})$
>     from $(\underline{\mathsf{dk}}_{\mathsf{ext}}, \underline{\mathsf{ivk}}_{\mathsf{ext}}, \underline{\mathsf{kem\_ivk\_root}}_{0}, j)$
>     per [^hybrid-mlkem1024]. If derivation or $\underline{\mathsf{ek}}_{0,j}$
>     validation returns $\bot$, return $\bot$ so the caller advances $j$ per
>     ZIP 316 diversifier-skipping rules; otherwise emit Typecode
>     $\mathtt{0x05}$ with payload
>     $\underline{\mathsf{d}}_{0,j} \mathbin{\|} \underline{\mathsf{pk\_d}}_{0,j} \mathbin{\|} \mathtt{0x00} \mathbin{\|} \underline{\mathsf{ek}}_{0,j}$.

### Changes to "Changelog" and "References"

Upon transition to `Proposed` status, the ZIP Editors update `Last-Updated` in
the preamble of `zips/zip-0316.rst`, append a dated entry to `Changelog`
summarizing Typecodes `0x05` and `0xE3`, add reference entries for this ZIP,
`[^fips-203]`, and `[^hybrid-mlkem1024]` to `References`, and map the protocol
references above (`[^protocol-orchard-addr]`, `[^protocol-orchard-ivk]`,
`[^protocol-orchard-keys]`, `[^zip-0032]`) to ZIP 316's existing rST reference
anchors.


# Rationale

## Rationale for separating PIR discovery opt-in into `tu`-only Metadata `0xE3`

ZIP 316 Revision 2 establishes that `zu` addresses may not carry items that
create on-chain distinguishability, and specifies that any metadata item
disallowed in `zu` belongs in the `MUST-understand` Metadata range
(`0xE3..=0xFC`). Placing PIR discovery opt-in into `tu`-only `MUST-understand`
Metadata `0xE3` (rather than encoding a `scheme 0x01` byte inside `zu`
Typecode `0x05`) achieves four goals at once:

1. Standard hybrid `zu1...` addresses satisfy ZIP 316's `zu` privacy invariant
   with no exception.
2. Users visually see `tu1...` when opting into static `tag_0` discovery,
   matching ZIP 316's Revision 2 visual-privacy split without permitting any
   transparent companion receiver.
3. Any Revision 2 Sender unaware of `0xE3` fails closed automatically under
   ZIP 316's `MUST-understand` Metadata rule instead of silently omitting `tag_0`.
4. Typecode `0x05` stays focused strictly on the cryptographic KEM scheme
   (`scheme 0x00` = inline ML-KEM-1024), orthogonal to discovery metadata.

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
`F4Jumble` bounds ($48 \le 1{,}632 \le 4{,}194{,}368$). Adding Metadata `0xE3`
adds 3 bytes (`E3 01 01`, `1,635` unjumbled bytes). The resulting Bech32m
strings are `2,621` chars (`zu1...`, Mainnet), `2,625` (`zutest1...`), and
`2,628` (`zuregtest1...`), and `2,625` chars for `tu1...` with `0xE3` (`2,629`
for `tutest1...`, `2,632` for `turegtest1...`); a 97-byte UIVK encodes to
`194`–`201` chars (`115` unjumbled bytes; enforcing `length >= 30` guarantees
even unrecognized sole-item UIVK schemes satisfy $1 + 1 + 30 + 16 = 48$).

Because `2,621`–`2,625` lowercase characters exceed ISO/IEC 18004 QR Version 40
at ECC-M/Q/H—and ZIP 321 payment URIs carrying a `tu1...` address plus a
512-byte memo (~`3,338` bytes) exceed QR Version 40 Byte mode even at ECC-L
(`2,953` bytes), while Bech32m loses guaranteed multi-error detection past
1,023 characters—wallets and exchanges should use multi-part animated QR
transport, NFC, deep links, or clipboard transfer (with uppercase alphanumeric
`ZU1...` / `TU1...` as a fallback only for bare addresses), allocate at least
4 KB for address storage columns, and verify multi-byte `compactSize` parsing.
Watch-only scanners importing a `0x05` UIVK without `0xC0` (or with a birthday
height predating Ironwood activation) should clamp scanning to at least
Ironwood activation height, and note that deposit-only `0x05` UIVKs cannot
report spends, change, or outgoing history.


# Deployment

This Update ZIP specifies wallet address and viewing-key encoding rules and
requires no consensus network upgrade. Affected ecosystem components and
adoption targets include `zcash_address`, `zcash_keys`, `zcash_client_backend`,
`zcash-light-client-ffi`, `ZcashLightClientKit`, `zcash-android-wallet-sdk`,
exchanges, and hardware signers, adopting Typecodes `0x05` and `0xE3`
alongside Hybrid ML-KEM-1024 Note Encryption for Ironwood [^hybrid-mlkem1024]
following activation of Opaque Output Payloads for Ironwood [^opaque-payloads].
Wallets should gate default Mainnet Typecode `0x05` address generation behind
activation of [^opaque-payloads] so users do not issue unpayable addresses.
Transparent-source exchanges should note that a `tu1...` address containing
`0x05` and `0xE3` is shielded-only and carries no transparent fallback receiver.

While this ZIP remains in `Draft` status, experimental Mainnet prototypes
should use ZIP 316's experimental Typecode range (`0xFFFA..=0xFFFF`) rather
than unassigned `0x05` or `0xE3`; feature-flagged `0x05` / `0xE3` prototypes
should be restricted to Testnet, Regtest, and devnets until `Proposed`.


# Reference implementation

* Experimental Typecode `0x05` address and UIVK encoding/parsing prototype:
  `zakura-core/wallet-libraries` (`docs/hybrid-delivery.md` [^hybrid-delivery]).
  Note that the current experimental prototype uses a 2-byte `scheme || flags`
  header (`1,613` bytes) rather than `scheme 0x00` (`1,612` bytes) plus
  Metadata `0xE3`; reconciling the prototype and `[^hybrid-mlkem1024]` with
  this ZIP is tracked in [Open Issues].


# Open Issues

* **Companion draft alignment (`[^hybrid-mlkem1024]` and `wallet-libraries`).**
  Update [^hybrid-mlkem1024] to replace Receiver `scheme 0x01` with
  `tu`-only MUST-understand Metadata `0xE3` (`discovery_version = 0x01`), and
  reconcile the `1,613`-byte `scheme || flags` encoding in [^hybrid-delivery].
* **UIVK scanning scope when `0xE3` is absent vs. present.** Confirm whether
  a `0x05` UIVK without `0xE3` scans only random-tag outputs or also matches
  `tag_0`/`tag_c` outputs on full scan, and specify deduplication when both
  are imported.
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
  reproducible positive and negative UA/UIVK/`0xE3`/derivation/boundary test
  vectors in `zcash-test-vectors`, and (4) assign a `2xxx` ZIP number and
  verify exact `zips/zip-0316.rst` footnote numbering (`[6]`/`[7]`) and
  `Changelog` edits against `main`.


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
