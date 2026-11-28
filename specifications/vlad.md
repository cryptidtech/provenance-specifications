# Very Long-Lived Address (VLAD) Specification
**Version: 1.3.0** \
**Status: Stable** \
© 2024–2026 Cryptid Technologies, Inc.

[![](https://img.shields.io/badge/made%20by-Cryptid%20Technologies-gold.svg?style=flat-square)][0]
[![](https://img.shields.io/badge/project-provenance-purple.svg?style=flat-square)][1]
[![](https://img.shields.io/badge/project-multiformats-blue.svg?style=flat-square)][2]

This specification is subject to the [Community Specification License 1.0][3]

## Contents
1. [Foreword](#foreword)
2. [Introduction](#introduction)
    1. [Current Status](#current-status)
    2. [Normative References](#normative-references)
    3. [Terms and Definitions](#terms-and-definitions)
3. [Specification](#specification)
    1. [Structure](#structure)
    2. [Combined Signature Requirement](#combined-signature-requirement)
    3. [Container-Form Validation](#container-form-validation)
    4. [Encoding and Decoding](#encoding-and-decoding)
    5. [Verification](#verification)
4. [Annex](#annex)
    1. [Do Not Use Public Keys as Identifiers](#do-not-use-public-keys-as-identifiers)
    2. [A Better Identifier](#a-better-identifier)
    3. [VLAD Creation](#vlad-creation)
    4. [VLAD-to-Genesis Linkage](#vlad-to-genesis-linkage)
    5. [Relationship to `wacc` and `provenance-log`](#relationship-to-wacc-and-provenance-log)

## [Foreword](#foreword)

Attention is drawn to the possibility that some of the elements of this
document may be the subject of patent rights. No party shall not be held
responsible for identifying any or all such patent rights.

Any trade name used in this document is information given for the convenience
of users and does not constitute an endorsement.

This document was prepared by Cryptid Technologies, Inc.

Known patent licensing exclusions are available in the specification's
repository's Notices.md file.

Any feedback or questions on this document should be directed to
[specifications repository][1].

THESE MATERIALS ARE PROVIDED "AS IS." The Contributors and Licensees expressly
disclaim any warranties (express, implied, or otherwise), including implied
warranties of merchantability, non-infringement, fitness for a particular
purpose, or title, related to the materials.  The entire risk as to
implementing or otherwise using the materials is assumed by the implementer and
user. IN NO EVENT WILL THE CONTRIBUTORS OR LICENSEES BE LIABLE TO ANY OTHER
PARTY FOR LOST PROFITS OR ANY FORM OF INDIRECT, SPECIAL, INCIDENTAL, OR
CONSEQUENTIAL DAMAGES OF ANY CHARACTER FROM ANY CAUSES OF ACTION OF ANY KIND
WITH RESPECT TO THIS DELIVERABLE OR ITS GOVERNING AGREEMENT, WHETHER BASED ON
BREACH OF CONTRACT, TORT (INCLUDING NEGLIGENCE), OR OTHERWISE, AND WHETHER OR
NOT THE OTHER MEMBER HAS BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## [Introduction](#introduction)

This specification defines the Very Long-Lived Address (VLAD). A VLAD is a
permanent identifier that replaces public keys as identifiers in distributed
systems. It is a multiformat-encoded combined `Multisig` whose message holds
a verifier multiproof container and whose signature is over that container,
made by an ephemeral key pair.

The VLAD binds to its first-lock container through its signature: the
ephemeral combined signature is over the verifier multiproof container
bytes, which makes the identifier impractical to forge and independent
of any particular key. The VLAD carries no content address and no hash
over its own bytes; the VLAD's byte form is the identifier. The ephemeral
private key is destroyed after it signs both genesis leaves — the VLAD's
combined commit and the genesis entry's detached authorization. This makes
the VLAD permanent and unforgeable.

### [Current Status](#current-status)

This specification (v1.0.0) defines the `Vlad(Multisig)` construction. It
replaces the earlier v0.0.1 pre-draft, which described a
`0x8724 <nonce> <cid>` tuple structure. The tuple structure is obsolete. The
current structure is a combined `Multisig` prefixed by the VLAD sigil.

Version 1.1.0 amends the security statements. The VLAD's binding is the
ephemeral combined signature over the first-lock verifier container
bytes; the earlier text claimed a Blake3 content address over the VLAD's
own bytes, no implementation carries that hash, and the claim is removed.
The provenance-log duties are normative now: a log verifies that its
first lock equals the VLAD's message bytes, and a log rejects the null
VLAD.

Version 1.2.0 amends the container model. The VLAD's message is the
first-lock verifier multiproof container of the [Multi-Proof
Specification][11]: the first-lock script terms and the WASM byte
validations of the earlier text retire with the retired VM, and the VLAD
validates the container form through its three header fields — the
`multiproof-evidence` sigil (`0xd04001`), the container version tag
`64`, and the verifier role id `0`.

Version 1.3.0 amends the genesis binding to two leaves. The genesis
ceremony mints an ephemeral depth-1 Lamport-Merkle key pair, and the pair
signs exactly two signatures. Leaf 0 is the combined VLAD commit: a
combined multisig whose embedded message is the canonical genesis
verifier-container bytes. Leaf 1 is the detached genesis authorization: a
detached multisig over the message the canonical genesis verifier program
traces, the run's own re-derived squeeze. The ephemeral secret signs both
leaves and is destroyed after the second signature. The ceremony
publishes the VLAD, the first lock, the genesis entry, its proofs, and
its unlock as one unit. A combined multisig is admissible only as a
container-internal identity commit: its embedded message is the executing
container's canonical verifier-container bytes, compared byte for byte
and fail-closed, and every other signature use stays detached. This
release has no compatibility path.

### [Normative References](#normative-references)

This document refers to `varuint` encoded values throughout. The normative
reference for which can be found in the [multiformats unsigned-varint
specification][4].

This document refers to `sigils` that identify a codec or data type. The
normative reference for the list of sigils can be found in the [multiformats
multicodecs table][5].

This document refers to `multi-sig` encoded digital signatures. The normative
reference for which can be found in the [multiformats multi-sig
specification][8].

This document refers to `multi-key` encoded cryptographic keys. The normative
reference for which can be found in the [multi-key specification][9].

This document refers to provenance logs (`plog`). The normative reference for
which can be found in the [provenance logs specification][10].

### [Terms and Definitions](#terms-and-definitions)

**Varuint**
: An unsigned integer variable encoded in a variable number of bytes.

**Sigil**
: A constant value that maps to a codec or data type.

**Combined Multisig**
: A `Multisig` whose `message` field is non-empty. The signature is over the
  message. This is distinct from a detached `Multisig`, whose `message` field
  is empty and whose signature is over an externally supplied message.

  A combined multisig is admissible only as a container-internal identity
  commit: its embedded message is the executing container's canonical
  verifier-container bytes, compared byte for byte and fail-closed. Every
  other signature use stays detached. The VLAD is the identity commit, and
  the genesis authorization is detached.

**First-Lock Container**
: The verifier multiproof container of the [Multi-Proof
  Specification][11] that the provenance log runs as the root key path's
  lock container of the genesis (first) entry. The VLAD carries the
  first-lock container as the `message` field of its inner `Multisig`.

**Ephemeral Key Pair**
: A cryptographic key pair the genesis ceremony mints for the sole purpose
  of signing the VLAD and the genesis entry. The ceremony mints a depth-1
  Lamport-Merkle pair with two leaves, the secret signs both leaves, and
  the secret is destroyed after the second signature.

## [Specification](#specification)

### [Structure](#structure)

A VLAD is a multiformat-encoded value. It begins with the VLAD multicodec
sigil (`0x1207`, encoded as the varuint `0x87 0x24`) followed by a combined
`Multisig`.

```
<vlad> ::= 0x8724 <multisig>
             ^           ^
            /             \
    vlad sigil       combined multisig

<multisig> ::= 0xb924 <varbytes>
                 ^
                /
         multisig sigil (0x1239)

<varbytes> ::= <varuint> <multisig octets>
                    ^           ^
                   /             \
           count of          variable number
             octets         of multisig octets
```

The `Multisig` is a combined signature. Its `message` field holds the verifier
multiproof container. Its signature is over that container,
made by the ephemeral key pair.

The genesis binding is two-leaf, and the VLAD's byte form carries leaf 0
only. Leaf 1 is the detached genesis authorization, and it is not part of
the VLAD's byte form.

The overall byte layout is:

```
0x87 0x24              VLAD sigil (varuint 0x1207)
0xb9 0x24              Multisig sigil (varuint 0x1239)
<varuint>              length of the multisig body
<multisig body>        the multisig: signature codec, message
                       (the verifier multiproof container), signature
```

### [Combined Signature Requirement](#combined-signature-requirement)

The inner `Multisig` MUST be a combined signature. A combined signature has a
non-empty `message` field. The message is the verifier multiproof container.
The signature is over the message.

A detached signature (empty `message` field) is invalid for a VLAD. A VLAD
with a detached `Multisig` MUST be rejected by the decoder. A combined
`Multisig` is admissible only as a container-internal identity commit: a
combined `Multisig` whose embedded message is not the executing
container's canonical verifier-container bytes MUST be rejected, and a
combined `Multisig` presented outside the identity-commit scope MUST be
rejected. The comparison is byte for byte and fails closed.

### [Container-Form Validation](#container-form-validation)

The `message` field of the inner `Multisig` MUST be a verifier multiproof
container. The message opens with the `multiproof-evidence` multicodec
sigil: the codec `0xd04001`, encoded as the varuint bytes `0x81 0x80 0xc1
0x06`. Behind the sigil the header carries the container version tag and
the container role id, and behind the header the container carries the
family, the purpose, the comment, the attribute table, and the framed
family payload the multi-proof container model defines. The
[multi-proof specification][11] defines the container wire fully.

```
<message> ::= 0x8180c106 0x40 0x00 <container body>
                   ^              ^                 ^
                  /              /                 /
    multiproof-evidence sigil   version tag 64    verifier role id 0
```

The VLAD layer checks exactly three header fields and nothing deeper. A
message MUST be rejected by the decoder when any of the three checks
fails:

- the leading varuint does not decode to the `multiproof-evidence` sigil,
  including a message that decodes no leading varuint at all,
- the second varuint is not the container version tag `64`,
- the third varuint is not the verifier role id `0`.

The container version tag is what makes the retired message forms reject
at decode: it is an internal layout tag, not a codec row, and no earlier
message form puts its value in that slot.

The family, the purpose, the comment, the attribute table, and the framed
payload are the container producer's business. The payload of a verifier
container is the encoded verifier program the provenance-log executor
consumes. The VLAD does not interpret the container beyond the three
header fields; the VLAD only carries the bytes. The verifier program and
the executor that runs it live in `provenance-log`, not in the VLAD crate.

A null VLAD (whose inner `Multisig` is `Multisig::null()`) is exempt from
both the combined-signature and container-form validation at the VLAD layer.
The null VLAD is a sentinel value, and a provenance log MUST NOT accept
it as a log identifier: the log layer rejects the null VLAD.

### [Encoding and Decoding](#encoding-and-decoding)

The VLAD is encoded as the VLAD sigil varuint followed by the `Multisig`
encoding. The `From<Vlad> for Vec<u8>` implementation produces this layout.

The VLAD is decoded by reading the sigil, confirming it is `0x1207`, then
reading the `Multisig`. After decoding, the VLAD is validated: the inner
`Multisig` must be combined (non-empty message) and the message must carry
the verifier multiproof container form (the `multiproof-evidence` sigil,
the container version tag, and the verifier role).

A VLAD may be multibase-encoded for text representation. The preferred base
encoding is `Base32Lower`. The `EncodedVlad` type (from `multi-vlad`) handles
multibase encoding and decoding.

### [Verification](#verification)

A VLAD is verified by checking the signature in the inner `Multisig` against
the ephemeral public key. The `Vlad::verify(&self, mk: &Multikey)` method
performs this check. It calls `mk.verify_view()` and verifies the `Multisig`
signature over the container message.

This proves the VLAD was created by someone who held the private half of the
ephemeral key pair.

That signature over the container message is the VLAD's leaf 0: the
combined identity commit over the canonical genesis verifier-container
bytes. The genesis binding is two-leaf, and
[VLAD-to-Genesis Linkage](#vlad-to-genesis-linkage) defines both leaves.
The VLAD layer carries the bytes and validates their shape; the log layer
carries the enforcement duty:

- A provenance log built on a VLAD MUST verify that the bytes of its
  first-lock container equal `vlad.message()` byte for byte, so the
  container that runs is the container the VLAD signed.
- A provenance log MUST reject the null VLAD as its identifier.
- A provenance log MUST check leaf 0 first and leaf 1 second in the
  genesis binding: leaf 0 is the combined identity commit that
  `check-combined-signature` verifies against the executing container's
  canonical verifier-container bytes, and leaf 1 is the detached genesis
  authorization that `check-detached-signature` verifies over the run's
  own re-derived squeeze.

The VLAD construction carries no content addressing and no hash over its
own bytes: the identifier is the VLAD's byte form, and its stability
comes from the signed first-lock bytes.

## [Annex](#annex)

### [Do Not Use Public Keys as Identifiers](#do-not-use-public-keys-as-identifiers)

One of the greatest failings of the current web-of-trust is the use of public
keys as identifiers. Public key pairs are subject to attack and compromise in
a number of ways necessitating regular rotation and occasional recovery to
ensure a high degree of security and resiliency. Using public keys as
identifiers means that whenever a key is rotated or revoked, any external
references using the public key identifier become broken. It is this fragility
that has prevented a global web-of-trust from being an emergent property of our
socially networked lives.

Why do we use public keys as identifiers? The answer is that they are a compact
and convenient value with two primary properties:

1. Public keys have enough entropy that they can be used as identifiers for
   a very large number of things. Enough so that there could be a public key
   identifying every atom in the known universe and you wouldn't have used
   even a quarter of the available numbers.
2. A public key is a cryptographic commitment to a validation function (e.g.
   public key digital signature) that can be used to verify other data and
   bind ownership of that other data to the controller of the public key pair.

It is plain to see that public keys solve the problem of cryptographically
enforced proof-of-control while also being great random identifiers. However
their vulnerability to attack and compromise makes them bad identifiers for
distributed systems that require loose coupling and resiliency over large spans
of time. Key rotation is good security hygiene. It is also the primary reason
why the web-of-trust isn't anti-fragile.

### [A Better Identifier](#a-better-identifier)

Given the two primary properties of public keys listed above, it is conceivable
that another type of identifier can be constructed with those same properties
while also lacking the vulnerabilities and limitations to durability over time.
All we have to do is construct an identifier from a large random value and a
cryptographic commitment to a validation function. By combining a
signature-derived identifier and a program container as the commitment
to a validation function, any verifier container whose program validates
data using cryptography may serve as a cryptographic verification method.

The VLAD replaces the public-key identifier with a combined `Multisig`. The
`Multisig` message field holds the first-lock verifier container bytes. The
signature is over those container bytes, made by an ephemeral key pair. The
signature bytes provide the random identifier (enough entropy to be unique).
The verifier container provides the cryptographic commitment to a validation
function. The ephemeral private key is destroyed after signing, so the
identifier is permanent and not subject to key compromise or rotation.

The VLAD binds to its first-lock container through the ephemeral combined
signature over the container bytes: this makes it impractical to forge and
independent of any particular key. The VLAD carries no hash over its own
bytes; its identity is its byte form. The VLAD is
encoded using the multiformats standard: it begins with the VLAD multicodec
sigil (`0x1207`) followed by the `Multisig` encoding.

### [VLAD Creation](#vlad-creation)

The genesis ceremony mints the VLAD. The ceremony mints an ephemeral
depth-1 Lamport-Merkle key pair with two leaves, and the key signs
exactly two signatures:

1. Mint the ephemeral depth-1 Lamport-Merkle key pair. The pair carries
   exactly two leaves.
2. Produce the genesis verifier multiproof container. The container opens
   with the `multiproof-evidence` sigil (`0xd04001`) and carries the
   container version tag `64` and the verifier role `0` in its header.
   Behind the header the container carries the family, the purpose, the
   comment, the attribute table, and the framed family payload the
   multi-proof container model defines. The payload is the encoded
   verifier program the provenance-log executor consumes. In a
   provenance-log deployment the container derives from the log's policy
   data.
3. Sign the canonical genesis verifier-container bytes with the ephemeral
   secret. This creates leaf 0, the VLAD's combined identity commit: a
   combined `Multisig` whose embedded message is the container bytes and
   whose signature is over those bytes. The container is the VLAD, and,
   per the [Provenance Logs Specification][10], the log's first lock.
4. Trace the message the canonical genesis verifier program traces: the
   run's own re-derived squeeze. Sign that message detached with the
   ephemeral secret. This creates leaf 1, the detached genesis
   authorization multisig.
5. Prefix the leaf-0 `Multisig` with the VLAD sigil (`0x1207`, encoded as
   the varuint `0x87 0x24`). This produces the multiformat-encoded VLAD
   value.
6. Destroy the ephemeral secret after the second signature.

The ephemeral secret is destroyed after both signatures. The secret is
never persisted: the ceremony drops the key material, and the advanced
key of the ephemeral pair is never written to storage.

The ceremony publishes the VLAD, the first lock, the genesis entry, its
proofs, and its unlock as one unit. An aborted ceremony publishes
nothing.

The VLAD is now permanent. It cannot be forged without the ephemeral
secret, which is destroyed. The genesis verifier multiproof container is
committed to by the leaf-0 signature and is immutable.

### [VLAD-to-Genesis Linkage](#vlad-to-genesis-linkage)

The VLAD is cryptographically linked to the genesis (first) entry of a
provenance log. The linkage is the two-leaf genesis binding, and it is
bidirectional and unforgeable.

Leaf 0 is the combined multisig whose embedded message is the canonical
genesis verifier-container bytes. It is the container-internal identity
commit: the container is the VLAD, and, per the [Provenance Logs
Specification][10], the log's first lock. The verifier multiproof
container (carried as `vlad.message()`) is used as the `first_lock` of
the plog. The plog `Log` builder seeds the log's first lock from
`vlad.message()`. When `Log::verify()` runs, it executes the lock
containers through the multi-proof executor to authorize the genesis
entry.

Leaf 1 is the detached genesis authorization multisig over the message
the canonical genesis verifier program traces: the run's own re-derived
squeeze. The container-form checks apply to leaf 0's message, and leaf
1's message is the detached squeeze.

The genesis order checks leaf 0 first and leaf 1 second. The program
pushes the VLAD's own combined signature with `push-vlad-signature`,
`check-combined-signature` verifies the leaf-0 signature against the
executing container's canonical verifier-container bytes, and
`check-detached-signature` verifies the leaf-1 detached genesis
authorization over the recorded squeeze. The `and` instruction composes
the verdict of the two checks.

The genesis install carries the root pattern: the root key path carries
exactly one verifier container, the container the VLAD signs. The
log-foot genesis authorizes the log's first entry under the VLAD first
lock, and that first lock is the root key path's lock verifier container,
so leaf 0's message carries the verifier container form. The
genesis builders of `multi-vlad` check the container form — the
`multiproof-evidence` sigil, the version tag, and the verifier role —
before the signing state. The other genesis class is the fork-child
genesis: the parent governing verifier container at the fork point stays
the child genesis's first lock, so the fork-child Vlad's own message
carries no root-pattern duty.

The genesis authorization verifies through the two-stage program run of
the [Multi-Transcript Specification][12]: the unlock side produces, and
the verifier container re-traces its absorb list and re-derives the
squeeze its detached-signature check verifies.

This creates a bidirectional link: the VLAD commits to the genesis
verifier container, the container carries the verifier program the
executor runs, and the genesis entry commits to the VLAD (the entry's
`vlad` field equals the VLAD). An attacker cannot forge a new VLAD for an
existing plog (the ephemeral secret is destroyed), and an attacker who
compromises the signing key cannot forge a new genesis entry (the
genesis verifier container is the signed root lock).

### [Relationship to `wacc` and `provenance-log`](#relationship-to-wacc-and-provenance-log)

The VLAD does not depend on `wacc` or `provenance-log`. The VLAD carries the
first-lock verifier container as opaque bytes. It validates the container
form only through its three header fields — the `multiproof-evidence` sigil
(`0xd04001`), the container version tag `64`, and the verifier role id `0`.
It does not execute the program.

The program run that executes the container lives in `provenance-log`
(`provenance-log/src/container.rs`). The run is the two-stage program run
of the [Multi-Transcript Specification][12]: the prover run records the
deposit table, and the verifier run re-traces its absorb list and
squeezes its own challenges. The run lives in `provenance-log` and not in
`multi-vlad`.

`wacc` leaves the Cryptid provenance stack with the retired VM: no crate of
the container model depends on `wacc`, the container bytes the VLAD carries
run as the program runs of the [Multi-Transcript Specification][12], and
the `wacc` crate keeps its archive in its own repository.

[0]: https://cryptid.tech
[1]: https://github.com/cryptidtech/provenance-specifications/
[2]: https://github.com/multiformats/multiformats
[3]: https://github.com/CommunitySpecification/1.0
[4]: https://github.com/multiformats/unsigned-varint/blob/master/README.md
[5]: https://github.com/multiformats/multicodecs/blob/master/table.csv
[8]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-sig.md
[9]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-key.md
[10]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/provenance-logs.md
[11]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-proof.md
[12]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-transcript.md
