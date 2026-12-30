# Very Long-Lived Address (VLAD) Specification
**Version: 1.6.0** \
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
    2. [The Identity Commit](#the-identity-commit)
    3. [Container-Form Validation](#container-form-validation)
    4. [The VLAD CID](#the-vlad-cid)
    5. [Encoding and Decoding](#encoding-and-decoding)
    6. [Verification](#verification)
4. [Annex](#annex)
    1. [Do Not Use Public Keys as Identifiers](#do-not-use-public-keys-as-identifiers)
    2. [A Better Identifier](#a-better-identifier)
    3. [VLAD Creation](#vlad-creation)
    4. [VLAD-to-Genesis Linkage](#vlad-to-genesis-linkage)
    5. [Relationship to `provenance-log`](#relationship-to-provenance-log)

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
systems. It is a multiformat-encoded value that carries the verifier
multiproof container message and the multihash digest of the combined
identity commit over that container, made by an ephemeral key pair.

The VLAD binds to its first-lock container through its commit: the
ephemeral combined signature is over the verifier multiproof container
bytes, which makes the identifier impractical to forge and independent
of any particular key. The VLAD carries the digest of the commit, not
the commit: the commit is a combined `Multisig`, and the genesis entry
of a provenance log carries it beside the VLAD. The VLAD's byte form is
the identifier, and the VLAD CID addresses that byte form for the
entries and records that name the log again. The ephemeral private key
is destroyed after it signs both genesis leaves — the VLAD's combined
identity commit and the genesis entry's detached authorization. This
makes the VLAD permanent and unforgeable.

### [Current Status](#current-status)

This specification (v1.0.0) defines the first VLAD construction. It
replaces the earlier v0.0.1 pre-draft, which described a
`0x8724 <nonce> <cid>` tuple structure. The tuple structure is obsolete.

Version 1.1.0 amends the security statements. The VLAD's binding is the
ephemeral combined signature over the first-lock verifier container
bytes. The earlier text claimed a Blake3 content address over the VLAD's
own bytes, no implementation carries that hash, and the claim is removed.
The provenance-log duties are normative now: a log verifies that its
first lock equals the VLAD's message bytes, and a log rejects the null
VLAD.

Version 1.2.0 amends the container model. The VLAD's message is the
first-lock verifier multiproof container of the [Multi-Proof
Specification][11]. The VLAD validates the container form through the
header fields the form check reads: the `multiproof-evidence` sigil and
the container version tag.

Version 1.3.0 amends the genesis binding to two leaves. The genesis
ceremony mints an ephemeral depth-1 Lamport-Merkle key pair, and the pair
signs exactly two signatures. Leaf 0 is the combined VLAD commit. Leaf 1
is the detached genesis authorization. The ephemeral secret is destroyed
after the second signature. A combined multisig is admissible only as a
container-internal identity commit.

Version 1.4.0 amends the container form and the genesis lock:

- The VLAD's message opens with the `multiproof-evidence` sigil of the
  [Multi-Proof Specification][11] and carries the container version tag
  `66` behind it. The form check reads the two header fields and nothing
  deeper. Any other leading sigil, and any other container version —
  for example the earlier version `65` — rejects at decode.
- The message is the genesis lock of the [Provenance Logs
  Specification][10]. Leaf 0 of the ephemeral key signs the genesis lock
  container, combined. That signature is the VLAD.
- The genesis lock is the verifier-only container of the genesis
  ceremony, and it carries no prover transcript. The log verifies the
  combined signature of the VLAD with the ephemeral key the container
  carries. Then the lock checks the detached ephemeral signature over
  the challenge that it derives from `/entry`. It absorbs `/entry`
  under the label `"entry"` and squeezes a 64-byte
  `"sign-message"` challenge.
- `/entry` is the proposed genesis entry, except the entry-authorization
  proof `/proofs/entry`. It holds the VLAD, the ops, the locks, and the
  key-publication proofs.

Version 1.5.0 amends the wire form, the commit binding, and the CID:

- The VLAD carries two fields: the message, and the multihash digest of
  the combined identity commit. The message is the length-prefixed
  verifier multiproof container bytes, and the commit multihash rides
  behind it. The earlier wire form — the VLAD sigil followed by a
  combined `Multisig` encoding — is obsolete. The combined `Multisig`
  survives as the identity commit: the VLAD carries its multihash
  digest, and the genesis entry carries the commit bytes beside the
  VLAD.
- The commit rule binds the commit to the VLAD: the commit embeds the
  VLAD's message as its own, and its canonical bytes hash to the VLAD's
  commit digest under the digest's own codec. The check compares the
  message first, runs the post-quantum profile gate before the digest
  comparison, and compares the digest last, so a message mismatch
  rejects before any digest work. A published log runs the public path
  alone: the verifier holds the public key, and the genesis ceremony
  destroyed the private one.
- The null VLAD is the five-octet sentinel `87 24 00 00 00`: the sigil,
  the empty message length, and the null commit multihash. Every strict
  decode, the validation, and the commit check reject the sentinel.
- The VLAD CID is the `CIDv1` whose target codec is the VLAD sigil
  (`0x1207`) and whose multihash digests the canonical bytes of the
  VLAD itself under the digest codecs of the commit rule, at the
  64-octet digest. The CID mints 69 octets, and a provenance log
  carries the CID in the VLAD slot of every entry above the genesis.

This release has no compatibility path.

Version 1.6.0 amends the commit gates and the verification path:

- Under the `pqc` build profile, the commit gate of `check_commit`
  holds the signature codec of the commit to the allowlist and the
  commit depth to `1` — the Lamport² form — before the digest
  comparison, and the key gate of `verify` holds the key codec to the
  allowlist behind it. Every gate rejects with `KeyNotAllowed`.
- `Vlad::validate` runs the structural checks alone and applies no
  allowlist: the decode and the validation stay permissive, and the
  commit check, the verify path, and the builder reject on the gates.

The wire form is unchanged.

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
  commit: its embedded message is the verifier-only genesis lock
  container of the log's genesis ceremony, compared byte for byte and
  fail-closed. The log verifies the signature with the ephemeral key the
  container carries. Every other signature use stays detached. The
  combined multisig is the identity commit, whose multihash the VLAD
  carries, and the genesis authorization is detached.

**First-Lock Container**
: The verifier multiproof container of the [Multi-Proof
  Specification][11] that the provenance log runs over the
  genesis (first) entry: the genesis lock. The container carries no
  prover transcript. The VLAD carries the first-lock container as its
  message, and the log verifies the identity commit's signature over it
  with the ephemeral key the container carries.

**Identity Commit**
: The combined `Multisig` the ephemeral key made over the first-lock
  container bytes at leaf 0. The VLAD carries its multihash digest, the
  genesis entry carries the commit beside the VLAD, and
  [The Identity Commit](#the-identity-commit) defines the check that
  binds the two.

**VLAD CID**
: The content identifier of the VLAD: the `CIDv1` with the VLAD target
  codec and the multihash of the VLAD's canonical bytes. The entries of
  a provenance log above the genesis carry it in the VLAD slot.

**Ephemeral Key Pair**
: A cryptographic key pair the genesis ceremony mints for the sole purpose
  of signing the VLAD and the genesis entry. The ceremony mints a depth-1
  Lamport-Merkle pair with two leaves, the secret signs both leaves, and
  the secret is destroyed after the second signature.

## [Specification](#specification)

### [Structure](#structure)

A VLAD is a multiformat-encoded value. It begins with the VLAD multicodec
sigil (`0x1207`, encoded as the varuint `0x87 0x24`), followed by the
varuint of the message length, the message, and the commit multihash.

```
<vlad> ::= 0x8724 <varuint> <message> <commit multihash>
              ^      ^          ^
             /       |           \
    vlad sigil  message length   verifier multiproof
               varuint           container bytes

<commit multihash> ::= <varuint> 0x40 64(OCTET)
                          ^           ^
                         /             \
                  digest codec      the 64-octet digest of the
                  varuint           canonical bytes of the identity
                                    commit
```

The message is the verifier multiproof container: it opens with the
`multiproof-evidence` sigil and the container version tag, and
[Container-Form Validation](#container-form-validation) defines the form
the decode checks. The commit multihash is the multihash of the canonical
multiformats bytes of the identity commit, under the digest codec the
multihash names.

The overall byte layout is:

```
0x87 0x24              VLAD sigil (varuint 0x1207)
<varuint>              the message length, in octets
<message>              the verifier multiproof container bytes
<varuint>              the digest codec: one of the digest codecs of
                       [The Identity Commit](#the-identity-commit)
0x40                   the digest length varuint: the 64-octet output
64(OCTET)              the digest of the canonical bytes of the
                       combined `Multisig` that is the identity commit
```

Every VLAD carries a 64-octet commit digest, so the commit multihash is
66 octets. The genesis VLAD of the known-answer transcript of the
[Provenance Logs Specification][10] is 218 octets: the two-octet sigil
varuint, the two-octet length varuint of the 148-octet message, the
message, and the 66-octet commit multihash.

The combined `Multisig` lives outside the VLAD's byte form. The VLAD
carries its digest, and the genesis entry of a provenance log carries
the commit beside the VLAD, as the proof name `vlad`. The genesis
binding is two-leaf: leaf 0 of the two-leaf signing key makes the
identity commit, and leaf 1 makes the detached genesis authorization.
The leaf-1 signature is not part of the VLAD.

### [The Identity Commit](#the-identity-commit)

The commit multihash the VLAD carries digests the identity commit: the
combined `Multisig` the ephemeral key made over the first-lock container
bytes at leaf 0. The digest rides one of five 512-bit digest codecs —
`BLAKE3`, `SHAKE256`, `SHA2-512`, `SHA3-512`, and `BLAKE2B-512`. The
`BLAKE3` and `SHAKE256` rows run at the 64-octet XOF output, and the
other rows run at their fixed 64-octet output. A digest of a codec
outside the five rejects at the decode, at the validation, and at the
digest computation.

The identity commit is a combined signature: its embedded message is
the verifier-only genesis lock container of the log's genesis ceremony,
compared byte for byte against the VLAD's message and fail-closed. The
log verifies the commit's signature with the ephemeral key the
container carries. A combined signature is admissible only in the
identity-commit scope: a verifier lock verifies detached signatures
over its challenges, and a combined form presented there rejects.

The attribute table of the identity commit carries exactly the `SigData`
attribute and the `Depth` attribute. The payload wrappers, the threshold
attributes, and the fields of other schemes ride a detached authorization
signature, not an identity commit, and a commit that carries one of them
rejects, with the attribute the structural check names.

The commit rule binds the commit to the VLAD. `check_commit`, the check
the reference implementation runs, takes the VLAD and the candidate
commit, and rejects in this order:

1. A null VLAD rejects with the `Null` error before any other check.
2. The validation of the VLAD runs: the message carries the verifier
   multiproof container form, and the commit multihash rides one of the
   digest codecs at the 64-octet output.
3. The form of the commit: a commit with an empty message rejects with
   `NotCombined`; an attribute outside the exact attribute set rejects
   with `ExtraAttribute`; a signature that rode a leaf other than leaf
   0 rejects with `LeafIndex`.
4. The message check: the commit's embedded message MUST equal the
   VLAD's message byte for byte. A mismatch rejects with
   `MessageMismatch` before any digest work.
5. Under the `pqc` build profile, the allowlist gates the signature
   codec of the commit before the digest comparison, and the commit
   depth MUST be `1` — the Lamport² form. A codec outside the
   allowlist, and an allowed codec from a deeper tree, both reject
   with `KeyNotAllowed`.
6. The digest check: the canonical multiformats bytes of the commit
   hash to the VLAD's commit digest under the digest's own codec. A
   mismatch rejects with `CommitMismatch`.

The digest a verifier recomputes is the multihash of the canonical
multiformats bytes of the commit, under the digest's own codec, at the
64-octet output — the value `commit_digest` computes. The check
compares the message first and the digest last, so a message mismatch
rejects before any digest work.

A published log runs the public path alone.
`Vlad::verify(&self, commit: &Multisig, mk: &Multikey)` runs
`check_commit` first, then pins the signature codec of the commit to
the signature codec the key verifies — a mismatch rejects with
`CodecMismatch` — and verifies the commit's signature over the
container message with `mk`. Under the `pqc` build profile,
`check_commit` gates the signature codec of the commit and the commit
depth, and `verify` gates the key codec behind it; both gates reject
with `KeyNotAllowed`. The verifier holds the public key the
first-lock container carries; the genesis ceremony destroyed the
private one.

Only leaf 0 of the two-leaf signing key signs a VLAD. The form check
reads the consumed leaf of the `SigData` attribute — byte 1 of the
merkle-Lamport signature wire, inside the signed structure — and a
commit whose signature rode another leaf rejects with `LeafIndex`. The
re-wrapped leaf-1 signature of the genesis ceremony is the example: it
decodes as an identity commit in no path, and the genesis ceremony's
detached leaf-1 signature stays where the ceremony put it, the genesis
entry proof.

### [Container-Form Validation](#container-form-validation)

The message MUST be a verifier multiproof
container. The message opens with the `multiproof-evidence` multicodec
sigil: the codec `0xd04001`, encoded as the varuint bytes `0x81 0x80 0xc1
0x06`. Behind the sigil the header carries one field: the container
version tag `66`, encoded as the varuint `0x42`. Behind the header the
container producer writes the container body. The [multi-proof
specification][11] defines the container wire fully.

```
<message> ::= 0x8180c106 0x42 <container body>
                   ^      ^
                   |       |
                   |       container version 66
        multiproof-evidence sigil
```

The VLAD layer checks exactly two header fields and nothing deeper. A
message MUST be rejected by the decoder when either check
fails:

- the leading varuint does not decode to the `multiproof-evidence` sigil,
  including a message that decodes no leading varuint at all,
- the second varuint is not the container version `66`, for example the
  earlier version `65` or the undefined version `67`.

The container version makes the earlier message forms
reject at decode. A container of the earlier version `65` carries the
same sigil, so the version check rejects it. The message also carries a
body: a message over the `MAX_MESSAGE_LEN` cap of the multiproof
evidence decode rejects before any byte of its body decodes, and the
body behind the two header varuints rejects when it is empty. The
header-only container, the five octets `0x81 0x80 0xc1 0x06 0x42`,
rejects.

The purpose, the family, the public values, and the transcript are the
business of the container producer. In a provenance log, the transcript is
the genesis lock transcript that `provenance-log` runs. The VLAD does not
interpret the container beyond the two header fields. The VLAD only
carries the bytes. The transcript and the `Context` that runs it live in
`provenance-log`, not in the VLAD crate.

A null VLAD is a sentinel value: the five octets `0x87 0x24 0x00 0x00
0x00`, the sigil, the empty message length, and the null commit
multihash, whose codec and digest length are both `0`.
The sentinel rejects. Every strict decode — the multiformats
exact-slice and stream forms, the binary serde form, and the readable
serde form — and the validation reject the null wire with the `Null`
error. `Vlad::try_decode_allow_null` is the explicit path that keeps the
sentinel for the producers who mint it, and the allow-null decode never
skips the checks of a value with content. A provenance log MUST NOT
accept it as a log identifier: the log layer rejects the null VLAD as
the sentinel it is.

### [The VLAD CID](#the-vlad-cid)

The VLAD CID is the content identifier of the VLAD: the `CIDv1` whose
target codec is the VLAD sigil (`0x1207`, encoded as the varuint
`0x87 0x24`) and whose multihash digests the canonical multiformats
bytes of the VLAD itself. The digest rides the same digest codecs as
the commit digest — `BLAKE3`, `SHAKE256`, `SHA2-512`, `SHA3-512`, and
`BLAKE2B-512` — at the 64-octet output. The CID mints 69 octets: the
`CIDv1` version octet `0x01`, the target-codec varuint `0x87 0x24`, the
multihash header of the digest codec and the 64-octet digest length,
and the digest.

The null VLAD rejects at the CID build: the sentinel names no VLAD
bytes to address.

A provenance log carries the VLAD CID in the VLAD slot of every entry
above the genesis: the genesis entry carries the full VLAD and its
commit, and each later entry addresses the identifier again with the
CID of its bytes. The digest codec of the CID follows the log's rule;
the reference log pins `BLAKE3` and, under the `fips` build profile,
`SHA2-512`.

### [Encoding and Decoding](#encoding-and-decoding)

The VLAD is encoded as the VLAD sigil varuint, the varuint of the
message length, the message, and the commit multihash. The
`From<Vlad> for Vec<u8>` implementation produces this layout.

The VLAD is decoded by reading the sigil and confirming it is `0x1207`,
then reading the length-prefixed message and the commit multihash. The
decode is exact: one multiformats byte string is exactly one VLAD, and
the `TrailingData` error of the multi-codec crate carries the consumed
and the remaining octet counts and tells the caller to switch to the
stream form. The `TryDecodeFrom` form of the multiformats feature
carries the stream semantics: its return carries the decoded value
together with the rest of its input, for the inputs that carry more
than one value.

After decoding, the value runs the structural checks: the null
sentinel rejects, the message must carry the verifier multiproof
container form (the `multiproof-evidence` sigil, the container version
`66`), and the commit multihash must ride one of the digest codecs at
the 64-octet output. `Vlad::try_decode_allow_null` is the one decode
that admits the sentinel; the producers who mint it use that path, and
it never skips the checks of a value with content. The decode stays
permissive about the signature codec of the commit the digest names:
under the `pqc` build profile, a VLAD whose commit carries a signature
codec the allowlist refuses still decodes, and the commit check of
[The Identity Commit](#the-identity-commit) and the builder reject
there.

A VLAD may be multibase-encoded for text representation. The preferred
base encoding is `Base32Lower`. The `EncodedVlad` type (from
`multi-vlad`) handles multibase encoding and decoding.

### [Verification](#verification)

A VLAD is verified with the
`Vlad::verify(&self, commit: &Multisig, mk: &Multikey)` method of the
reference implementation: the caller holds the VLAD, the candidate
commit, and the key. The method runs the commit check of [The Identity
Commit](#the-identity-commit) — the null check, the validation, the
commit form, the message equality, under the `pqc` build profile the
commit-codec allowlist gate, and the digest comparison — then the
remaining gates in order:

1. Under the `pqc` build profile, the Lamport² allowlist gates the
   verification key before any signature check. A key codec outside
   the allowlist rejects with `KeyNotAllowed`.
2. The signature codec of the commit MUST be the signature codec the
   `multi_key::signature_codec` function reports for the verification
   key. A mismatch rejects with `CodecMismatch`, which
   carries both codecs, before any signature check.
3. The verification view of the key verifies the commit's signature
   over the container message.

Under the `pqc` build profile the allowlist carries only the
merkle-Lamport keys of depth 1 and the merkle-Lamport signatures of
the seven 384/512-bit digest rows: SHA2-384, SHA2-512, SHA3-384,
SHA3-512, Blake2b-512, BLAKE3-512, and Shake256. A key of another
codec rejects with `KeyNotAllowed`, and a signature of an allowed
codec from a deeper tree rejects the same way. The decode stays
permissive in both build profiles: the wire form runs the structural
checks alone, so a VLAD whose signature rides a codec the allowlist
refuses still decodes, and `Vlad::check_commit`, `Vlad::verify`, and
the builder reject on the checks.

The reference builder refuses the stateful key codecs on the stateless
path. The merkle-Lamport keys and the XMSS keys consume one leaf per
signature, so a stateless build on them could never hand the consumed
state back: `Builder::try_build` rejects with `StatefulKey`, which
carries the key codec, before any sign call.
`Builder::try_build_advance` is the stateful path, and it returns the
advanced key state next to the VLAD.

This proves the VLAD was created by someone who held the private half of the
ephemeral key pair.

The commit whose digest the VLAD carries is the VLAD's leaf 0: the
combined identity commit over the canonical genesis verifier-container
bytes. The genesis binding is two-leaf, and
[VLAD-to-Genesis Linkage](#vlad-to-genesis-linkage) defines both leaves.
The VLAD layer carries the message and the commit digest and validates
their shape. The log layer
carries the enforcement duty:

- A provenance log built on a VLAD MUST verify that the bytes of its
  first-lock container equal `vlad.message()` byte for byte, so the
  container that runs is the container the commit signed.
- A provenance log MUST reject the null VLAD as its identifier.
- A provenance log MUST check leaf 0 first and leaf 1 second in the
  genesis binding. Leaf 0 is the combined identity commit. The log
  checks it natively: it runs the commit check of [The Identity
  Commit](#the-identity-commit) between the VLAD and the commit beside
  the genesis entry, and verifies the commit's signature with the
  ephemeral key the container carries. Leaf 1 is the detached genesis
  authorization. The genesis lock checks it with
  `check_detached_signature` over the
  64-byte challenge that the run derives from `/entry`.
- A provenance log MUST reject a detached signature that uses the leaf of
  the VLAD.

The VLAD mints its own content address: the [VLAD
CID](#the-vlad-cid) digests the canonical bytes of the VLAD, and the
entries of a log above the genesis carry it in the VLAD slot. The
stability of the identifier comes from the committed first-lock bytes.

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
signature-derived identifier and a verifier container as the commitment
to a validation function, any verifier container whose transcript checks
data using cryptography may serve as a cryptographic verification method.

The VLAD replaces the public-key identifier with a compact wire value.
The value carries the first-lock verifier container bytes and the
multihash of the identity commit, the combined signature over those
container bytes, made by an ephemeral key pair. The 64-octet commit
digest provides the random identifier (enough entropy to be unique).
The verifier container provides the cryptographic commitment to a validation
function. The ephemeral private key is destroyed after signing, so the
identifier is permanent and not subject to key compromise or rotation.

The VLAD binds to its first-lock container through the identity commit
over the container bytes: this makes it impractical to forge and
independent of any particular key. The VLAD's identity is its byte
form, and the VLAD CID addresses that byte form. The VLAD is
encoded using the multiformats standard: it begins with the VLAD multicodec
sigil (`0x1207`, encoded as the varuint `0x87 0x24`), followed by the
length-prefixed message and the commit multihash.

### [VLAD Creation](#vlad-creation)

The genesis ceremony mints the VLAD. The ceremony mints an ephemeral
depth-1 Lamport-Merkle key pair with two leaves, and the key signs
exactly two signatures:

1. Mint the ephemeral depth-1 Lamport-Merkle key pair. The pair carries
   exactly two leaves.
2. Make the genesis lock. The genesis lock is a verifier `Multiproof` whose
   wire opens with the `multiproof-evidence` sigil (`0xd04001`) and the
   container version tag `66`. Its purpose is
   `EventAuthorization`. Its public values hold the ephemeral public key,
   and its transcript is the genesis lock transcript of the [Provenance
   Logs Specification][10]. The container carries no prover transcript:
   the published lock is the verifier-only container of the log's
   genesis ceremony.
3. Sign the canonical bytes of the genesis lock container with leaf 0 of
   the ephemeral key. This creates the identity commit: a combined
   `Multisig` whose embedded message is the container bytes. Its
   canonical multiformats bytes hash to the commit digest, under a
   digest codec of [The Identity Commit](#the-identity-commit).
4. Build the VLAD: the sigil (`0x1207`, encoded as the varuint
   `0x87 0x24`), the length-prefixed genesis lock container, and the
   commit multihash. This produces the multiformat-encoded VLAD value.
   `vlad.message()` is the genesis lock.
5. Build the genesis entry with the VLAD. The prover run of the local
   prover twin absorbs `/entry` under the label `"entry"`. Then it
   squeezes the 64-byte
   `"sign-message"` genesis challenge. Leaf 1 of the ephemeral key signs
   that challenge, detached. This is the genesis authorization, and the
   entry stores it at `/proofs/entry`.
6. Destroy the ephemeral secret after the second signature.

The secret is never persisted. The ceremony drops the key material, and
the advanced key of the ephemeral pair is never written to storage.

The ceremony publishes the VLAD, the genesis lock, and the genesis entry
with its proofs as one unit. An aborted ceremony publishes nothing.

The VLAD is now permanent. It cannot be forged without the ephemeral
secret, which is destroyed. The leaf-0 signature commits to the genesis
lock, and the genesis lock is immutable.

### [VLAD-to-Genesis Linkage](#vlad-to-genesis-linkage)

The VLAD is cryptographically linked to the genesis (first) entry of a
provenance log. The linkage is the two-leaf genesis binding. It is
bidirectional and unforgeable.

Leaf 0 is the combined multisig whose embedded message is the canonical
bytes of the genesis lock container, and the container carries no prover
transcript. The log seeds its first lock from `vlad.message()`. The
entry-authorization run of the genesis entry runs the genesis lock, and
the binding at `/` of the genesis entry carries the standing
entry-authorization lock that authorizes the later entries.

The log checks leaf 0 natively, before any run: it decodes the
verifier-only container out of the VLAD's message, runs the commit
check of [The Identity Commit](#the-identity-commit) between the VLAD
and the commit the genesis entry carries beside it, and verifies the
combined signature with the ephemeral key the container carries. A
failure rejects the log with an error.

The genesis lock runs one check:

1. It pushes `/proofs/entry` and absorbs `/entry` under the label
   `"entry"`. Then it squeezes the `"sign-message"` challenge with the
   length 64. Then it pushes the ephemeral public key and runs
   `check_detached_signature`. A pass ends the run with `Success(0)`.

The provider rejects a detached signature that uses the leaf of the VLAD.
Leaf 1 is therefore a distinct signature of the same ephemeral key.

The container-form checks apply to the message of leaf 0. Leaf 1 is
detached, and it signs the challenge only.

This creates a bidirectional link. The VLAD commits to the genesis lock.
The genesis lock checks the genesis entry. The genesis entry commits to
the VLAD, because `/entry` holds the VLAD. An attacker cannot forge a new
VLAD for an existing log, because the ephemeral secret is destroyed. An
attacker who compromises a later signing key cannot forge a new genesis
entry, because only the ephemeral key passes the genesis lock.

### [Relationship to `provenance-log`](#relationship-to-provenance-log)

The VLAD does not depend on `provenance-log`. The VLAD carries the genesis
lock as opaque bytes. It validates the container form only through its
two header fields: the `multiproof-evidence` sigil (`0xd04001`), and
the container version `66`. It does not run the
transcript.

`provenance-log` runs the genesis lock. The log checks the combined
signature of the identity commit natively, with the ephemeral key the canonical
container carries. Its genesis-validation `Context` binds no `/ctx`
name: the references of the transcript resolve through the reserved
names of the run alone, and the provider of the log runs the one
check. The run lives in `provenance-log`, not in `multi-vlad`.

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
