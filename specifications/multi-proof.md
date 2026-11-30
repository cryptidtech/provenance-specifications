# Multi-Proof Specification
**Version: 0.5.0** \
**Status: Draft** \
© 2026 Cryptid Technologies, Inc.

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
    1. [The Container](#the-container)
    2. [Attributes](#attributes)
    3. [Roles, Families, and Purposes](#roles-families-and-purposes)
    4. [The Uniform Verification Pipeline](#the-uniform-verification-pipeline)
    5. [The Program Container](#the-program-container)
    6. [Proof Families](#proof-families)
    7. [The Scheme-Suite Registry](#the-scheme-suite-registry)
    8. [Site-Local Proof Systems](#site-local-proof-systems)
    9. [Program Policy and Verdicts](#program-policy-and-verdicts)
    10. [Workspace Layout](#workspace-layout)
4. [Examples](#examples)
    1. [A Signature Authorization Multiproof](#a-signature-authorization-multiproof)
    2. [An XEdDSA X25519 Key Publication](#an-xeddsa-x25519-key-publication)
    3. [An ML-KEM MPCitH Key Publication](#an-ml-kem-mpcith-key-publication)
    4. [A Site-Local Family Multiproof](#a-site-local-family-multiproof)
5. [Annex](#annex)
    1. [Protocol and Policy](#protocol-and-policy)

## [Foreword](#foreword)

Attention is drawn to the possibility that some of the elements of this
document may be the subject of patent rights. No party shall not be held
responsible for identifying any or all such patent rights.

Any trade name used in this document is information given for the convenience
of users and does not constitute an endorsement.

This document was prepared by Cryptid Technologies, Inc.

Known patent licensing exclusions are available in the specification’s
repository’s Notices.md file.

Any feedback or questions on this document should be directed to
[specifications repository][1].

THESE MATERIALS ARE PROVIDED “AS IS.” The Contributors and Licensees expressly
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

The Multi-Proof is the evidence container of the Cryptid provenance stack.
A provenance log accepts update events whose evidence sets carry proofs, and
the Multi-Proof is the proof object of that evidence set: the container
self-identifies what its proof authorizes, binds that authorization to a log
position and to the event's claims, and carries the proof payload of one
proof system. The container is a role container: a verifier container carries
the challenge program and policy material a verification consumes, and a
prover container carries the proof material a prover produces. Program
containers pair with the log's unlock and lock flows: a prover container's
program run records the deposit table of a run, and a verifier container's
program run opens the deposit table, re-traces the labeled steps, and returns
the verdict that authorizes the log update.

### [Current Status](#current-status)

This draft defines the `Multiproof` evidence container with its role, family,
purpose, and container-version header, the attribute table `0x00`-`0x11` with
the canonical multihash position links, the canonical default program over the
statement sponge, the scheme-suite registry of 57 rows with their family
field, the codec allowlists, the three proof families (post-quantum
signatures, XEdDSA, and the MPC-in-the-head KEM family with its gate state),
the site-local extension, the program policy and verdict rules, the
uniform verification pipeline over a proposed update record, the freshness
derivation, and the classification that feeds the provenance-log winner
rules. The signature suites stay per [The Scheme-Suite
Registry](#the-scheme-suite-registry): FrodoKEM, sntrup, and the X25519
hybrid KEM suites stay registered `GatePending` and fail closed; Classic
McEliece has no registry rows, no allowlist membership, and no obligations
anywhere.

This version (0.4.0) records the following changes from the 0.3.0 text:

- the container rebuild: the header gains the container-version tag `64`, the
  role, the family, and the purpose fields, and the wire drops the
  proof-system codec field; the family payload moves the proof material out
  of the attribute table; every retired 0.3.0 byte form rejects at decode
- the role-family-purpose enumeration replaces the
  `ProofKind`/`ProofRole` duplication: the roles are verifier and prover, the
  families are signed-challenge and mpcith, and the purposes are
  log-event-authorization and key-publication-authorization; the retired
  `proof-role` attribute and site-local role band move into the header
  fields, and the retired `proof-data` attribute becomes the family payload
- the attribute table delta: the `proof-data` attribute (id `0x00`) retires
  and rejects at decode; the `transcript-mode` attribute (id `0x0b`) renames
  to `sponge-mode` with the id unchanged, and the absorbed step label
  `b"transcript-mode"` renames to `b"sponge-mode"`; the position attributes
  `prev-cid`/`lipmaa-cid`/`genesis-cid` (ids `0x0d`/`0x0e`/`0x0f`) rename to
  `prev-link`/`lipmaa-link`/`genesis-link` with the ids unchanged, and their
  values become canonical multihash link encodings
- the position attribute values and the position fields of the update record
  carry canonical multihash link encodings; the genesis and empty-lipmaa
  positions carry the null link, the default multihash encoding
- freshness v3: the freshness domain is `b"wacc-pop-freshness-v3"`, and the
  derivation keeps the v2 input order over link values; the output stays the
  fixed 32-octet blake3 digest
- the program containers replace the statement-transcript inline absorb prose
  and the whole script surface: the [Multi-Transcript
  Specification][MULTI-TRANSCRIPT] defines the program wire, the instruction
  table, the caps, the digest rules, and the two-stage run handoff; the
  retired script container sigils `0xd04000` and `0xd04002` reject as removed
  sigils, and the script components, their WIT worlds, and the vendored host
  interface leave this specification
- protocol version 2: the protocol version the container statement binds
  bumps to 2 to mark the new challenge derivation, and all statement
  challenges and known-answer vectors regenerate
- multiformats-only serialization: the binary wire forms of this
  specification are the only serialization, and the dual-serialization
  adapter of the reference implementation leaves it
- the scheme-suite registry rows gain the family field naming the container
  family each suite serves
- the workspace gains the `multi-transcript` member crate (the program
  container), renames the `multi-transcript` crate of earlier versions to
  `multi-sponge`, and removes the Wasm script guests

This version (0.5.0) records the following changes from the 0.4.0 text:

- the push-only prover form: the prover program carries only its `push`
  steps, `absorb` moves wholly to the verifier program, and the
  intermediate handoff state, its handoff id, and its challenge snapshot
  leave the design
- the deposit-table handoff: only the deposit table transfers between
  the prover run and the verifier run, and a verifier `open` fails
  closed without a complete one
- the public-input block of verifier programs and the context-prefix
  rule: every verifier absorb list starts with the protocol label, the
  protocol version, and the sponge mode, and the block's values ride
  the container digest as `public:<n>` data ids
- the verifier zoo instructions at tags 11 through 16: `and`,
  `push-data`, `push-proof`, `push-vlad-signature`,
  `check-combined-signature`, and `check-detached-signature`
- the `or` verdict connective at tag 17 and the explicit-step check
  model: the checks run one after another, a failed check consumes one
  from the run's check count and returns the pushed value it consumed
  so the other branch of an `or` verdict can consume the same material,
  a succeeded verdict masks the failures its referenced checks
  recorded, the run's check count is the count of its failed checks,
  and the retired `check-evidence` instruction and its declared-slot
  semantics leave the design with tag 8 failing closed at decode
- the producer builder replaces the derive operation: it traces the
  verifier program's absorb list against the producing context,
  squeezes the challenge the program's `challenge` instruction names,
  and emits the proof bytes and the prover container
- the canonical fourteen-step statement absorb history and its
  challenge bytes stay unchanged, and the known-answer vectors of the
  statement derivation stay valid

This release has no compatibility path.

### [Normative References](#normative-references)

The `varuint` and `varbytes` framings of this document are the
unsigned-varint framing of the [multiformats unsigned-varint
specification][MULTIFORMATSREADME].

The sigils and codec values of this document are entries of the
[multiformats multicodec table][MULTIFORMATSTABLE], including
`multiproof-evidence 0xd04001`, `multikey 0x123a`, `multisig 0x1239`, and
the proof-system and public-key codes of this document. The program sigils
`prover-program 0xd04010` and `verifier-program 0xd04011` are recorded in
the annex of the [Multi-Transcript Specification][MULTI-TRANSCRIPT] pending
their table allocation. The retired `multiproof 0xd01330`,
`wacc-script-with-pop 0xd01331`, `multiproof-prover 0xd04000`, and
`multiproof-verifier 0xd04002` rows of that table removed themselves from
the allocation; a decoder reports them as removed sigils and accepts no wire
built on them.

The [Multi-Key Specification][MULTIKEY] defines the canonical Multi-Key
wire object the `public-key` attribute carries.

The [Multi-Sig Specification][MULTISIG] defines the canonical Multisig
wire object the proof payloads carry.

The [Provenance Logs Specification][PROVENANCE-LOGS] defines the evidence
set, the update events, and the entry semantics the record fields bind to.

The [Multi-Transcript Specification][MULTI-TRANSCRIPT] defines the program
container: its sigils, its instruction table, its caps, its digest rules,
the generic data ids, the public-input block, and the two-stage run handoff.

### [Terms and Definitions](#terms-and-definitions)

**Multiproof**
: The evidence container object of this specification: the evidence sigil,
the container version, the role, the family, the purpose, a comment, a
table of attributes, and the family payload.

**Role**
: The container's side of the proof: the verifier role (id `0`) carries the
challenge program and the policy material a verification consumes, and the
prover role (id `1`) carries the family proof material a prover produces.

**Family**
: The proof-family id the container dispatches on: `0` is the
signed-challenge family and `1` is the mpcith family; ids from
`4294967296` upward are site-local families.

**Purpose**
: The authorization semantics the container carries: `0` is
log-event-authorization and `1` is key-publication-authorization; ids from
`4294967296` upward are site-local purposes.

**Authorization statement**
: A statement of the log-event-authorization purpose: the proof that the
evidence authorizes signing with, or operating on, the key path of a
proposed update.

**Comment**
: The descriptive string of a container; application specific.

**Attribute**
: An id/value pair of the attribute table.

**Site-local family**
: A family id from 4294967296 (`0x100000000`) upward that a deployment
assigns outside the built-in families.

**Proof of possession (PoP)**
: A proof that the controller of the statement's published secret key
held it at statement time.

**Statement**
: The proof-free form of the attributes a proof family signs.

**Proof payload**
: The family proof material of a prover container: the bytes the
statement's proof family verifies.

**Proof system**
: The scheme behind a proof-system codec: a signature scheme family, the
XEdDSA scheme, the MPCitH KEM family, or a site-local system.

**Proof family**
: The group of proof codecs that share one verification rule set.

**Site-local proof system**
: A proof system outside the built-in families that publishes under a
site-local family and names itself through the `algorithm-name` attribute.

**Scheme suite**
: A named registry row that pairs a key codec with a proof-system codec,
a family, roles, a proof cap, and a status.

**Gate-pending suite**
: A registered scheme suite that fails closed until a later gate release
activates it.

**Allowlist**
: A positive list of proof codecs that gates a purpose.

**Update record**
: The caller-supplied record of a proposed update event, an
`UpdateContext` in the reference implementation: the position values of
the event's pending entry next to the claims the event makes — the
published key and the key path.

**Position context**
: The position values of the update record the freshness derivation
consumes.

**Freshness**
: The position-derived digest that binds the statement to a
provenance-log position.

**Sigil**
: A constant value that maps to a codec or data type.

**Varuint**
: An unsigned integer encoded in a variable number of octets.

**Varbytes**
: A variable number of octets with a varuint length prefix.

**Sponge mode**
: The sponge mode id of the active statement sponge: 0 for the Keccak
default mode, 1 for the SHAKE256 `fips` mode.

**Multisponge**
: The absorb-challenge sponge object of the member crate `multi-sponge`.

**Program container**
: The instruction encoding of the [Multi-Transcript
Specification][MULTI-TRANSCRIPT]: a sigil, a role, and a list of
instructions the executor runs.

**Prover program**
: The push-only program form. A prover run resolves its `push` data ids
and records the deposit table the verifier run loads.

**Verifier program**
: The program form that opens the deposit table, absorbs — its absorb
list starts with the three context values — squeezes the challenges, and
runs the check instructions.

**Deposit table**
: The record of the values a prover run deposits through its `push`
instructions. It is the only state transfer between the prover run and
the verifier run.

**Public-input block**
: The table of public-input values a verifier container carries inside
its program container. The values ride the container digest and resolve
as `public:<n>` data ids.

**Producer builder**
: The producing-side operation that traces a verifier program's absorb
list against a producing context, squeezes the challenge the program's
`challenge` instruction names, and emits the proof bytes and the prover
container.

**Data id**
: The opaque identifier a program instruction names; the executor resolves
it from the run context.

**Link**
: The canonical multihash a position attribute or record field carries;
the target codec is implicit.

**Null link**
: The default multihash encoding, whose canonical wire form is the two
octets `00 00`.

**Program descriptor**
: The policy record that carries a verifier program's bytes and their
digest; the pin check compares digests before execution.

## [Specification](#specification)

The following diagram shows the overall structure of a Multi-Proof. A
Multi-Proof is identified by the `0xd04001` sigil followed by the container
version, the role, the family, the purpose, a comment, a variable number of
statement attributes, and the family payload. The Multi-Proof evidence
sigil is encoded as a varuint `0x8180c106`.

```
multi-proof evidence
sigil            container version  role  family  purpose    comment
|                |                  |     |       |         /
v                v                  v     v       v        v
0x8180c106 <varuint> <varuint> <varuint> <varuint> <varuint> <varbytes>
                                                     \
                                                      <attributes> <family payload>


<attributes> ::= <varuint> N(<varuint>, <varbytes>)
                      ^           ^          ^
                     /           /           |
              count of      attribute     attribute
            attributes     identifier       value


<varbytes> ::= <varuint> N(OCTET)
                    ^         ^
                   /           \
            count of            variable number
              octets            of octets
```

The container self-identifies the authorization it carries through its
header: the role field names the side of the proof the container is for
([Roles, Families, and Purposes](#roles-families-and-purposes)), the family
field names the proof family the container dispatches on, and the purpose
field names the authorization semantics the container carries. The family
payload carries the role's data: the challenge program of a verifier
container, the proof material of a prover container.

### [The Container](#the-container)

A Multi-Proof encodes as the following construction:

```
<multiproof evidence> ::= 0xd04001 <varuint container-version>
                          <varuint role> <varuint family> <varuint purpose>
                          <varbytes comment> <varuint attribute count>
                          N(<varuint attribute code>, <varbytes attribute value>)
                          <varbytes family payload>

<varbytes> ::= <varuint> N(OCTET)
```

The container-version field is the varuint `64` in this version; another
value rejects at decode (`UnknownContainerVersion`). The container version
is not a codec row: it is the internal layout tag that separates this
container form from every earlier one.

The encoding is canonical. An encoder MUST sort the attribute pairs
ascending by attribute code before emission; the emitted bytes then are
the canonical form, and two encodings of one Multi-Proof are equal only
when they are byte-for-byte equal.

A canonical decoder MUST enforce all of the following and MUST reject
any input that violates one of them:

- the first varuint value is the evidence sigil `0x8180c106`
  (`MissingSigil` otherwise); the retired rows `0xd01330`, `0xd01331`,
  `0xd04000`, and `0xd04002` reject as removed sigils;
- the container-version varuint is `64` (`UnknownContainerVersion`
  otherwise);
- the role, family, and purpose varuints satisfy the value rules of
  [Roles, Families, and Purposes](#roles-families-and-purposes)
  (`ReservedRole`, `ReservedFamily`, and `ReservedPurpose` otherwise);
- the comment is varbytes-encoded and MUST be valid UTF-8;
- the attribute count is at most 256 (`MAX_ATTRIBUTES`;
  `TooManyAttributes` otherwise);
- an attribute code appears at most once (`DuplicateAttribute`
  otherwise);
- every attribute code is a defined code of [Attributes](#attributes)
  (`InvalidAttributeValue` otherwise);
- an attribute value length stays at or below the per-value varbytes cap
  of 16 MiB before the decoder allocates, and a claimed length that
  overruns the available input rejects (`InsufficientData`);
- the family payload length stays at or below the per-value varbytes cap
  of 16 MiB, and a claimed length that overruns the available input
  rejects (`InsufficientData`);
- the total decoded size stays at or below 16 MiB (`MAX_DECODED_SIZE`);
  the consumed size check per attribute runs before the decoder reads
  the next attribute (`InputTooLarge` otherwise);
- the decoded object satisfies the full statement validation of this
  document: the attribute rules of [Attributes](#attributes), the role,
  family, and purpose rules of [Roles, Families, and
  Purposes](#roles-families-and-purposes), the sponge-mode and
  family-payload requirements of [The Program
  Container](#the-program-container), and the scheme-suite pairing
  requirement of [The Scheme-Suite
  Registry](#the-scheme-suite-registry).

Canonical decode accepts a site-local family: the statement rules of
this document hold for it, and the built-in dispatch fails closed for
it. The pipeline consult of
[The Uniform Verification Pipeline](#the-uniform-verification-pipeline)
is the gate that resolves the purpose; a container whose purpose or
family is outside the built-in values has no built-in verification
surface, and the site drives it through its own machinery.

The decoder follows the streaming contract of the traits it implements:
it decodes the sigil, the header fields, the comment, and the attribute
table, decodes the framed family payload, returns the decoded object,
and hands back the input slice that follows the payload; the
convenience conversion that takes a byte slice decodes the whole
container and discards the remainder. A caller that requires an
exact-length form checks the remaining slice itself.

The `Null` placeholder value is the one object exempt from the rules
above: the container with the evidence sigil, the container version
`64`, the verifier role, the signed-challenge family, the
log-event-authorization purpose, an empty comment, zero attributes, and
an empty family payload is the `Null` value, its canonical encoding is
the eleven octets `81 80 c1 06 40 00 00 00 00 00 00`, and the `Null`
value skips statement validation. An input whose first varuint is
not a sigil the implementation knows encodes no object and rejects
(`MissingSigil`).

The decode rules above carry the 0.4.0 container rebuild: a 0.3.0 byte
form rejects at decode, because the retired proof-system codec field,
the retired `proof-data` and `proof-role` attributes, and the retired
script container sigils leave the allocation, and the container-version
tag `64` has no counterpart in the retired forms.

### [Attributes](#attributes)

The attribute table carries the statement. Attribute codes are
single-octet values from `0x02` to `0x11`, and an unknown attribute code
rejects at decode (`InvalidAttributeValue`) — the retired `proof-data`
code `0x00` and `proof-role` code `0x01` are undefined codes, and every
statement that carries them rejects. Attribute values are
varbytes-encoded; where an attribute carries a varuint value, the value
octets are the varuint encoding of that value. The attribute definitions
are:

**RoleName (0x02)**
: The value is UTF-8 text: the name of the deployment role a site-local
family authorizes. The attribute is required with a site-local family
and is forbidden on the built-in families. The value is non-empty and at
most 64 octets (`ROLE_NAME_MAX`).

**KeyAlgorithm (0x03)**
: The value is the varuint key codec of the proven public key. The value
octets MUST be the canonical varuint encoding of the codec value, and
the codec MUST equal the codec of the `public-key` attribute's Multi-Key
object (`KeyAlgorithmMismatch` otherwise).

**PublicKey (0x04)**
: The value is the canonical Multi-Key wire object of the published
public key: the multi-key sigil `0x123a` (varuint `0xba24`), the key
codec, the key comment, and the key attribute table.

**Subject (0x05)**
: The value is the identity octets of the subject the statement binds.

**KeyPurpose (0x06)**
: The value is a varuint key purpose: 0 signing, 1 key agreement, 2 key
encapsulation, 3 encryption.

**Context (0x07)**
: The value is octets of application context; a key publication binds it
to the key path the proposed update modifies, per [The Uniform
Verification Pipeline](#the-uniform-verification-pipeline).

**Freshness (0x08)**
: The value is exactly 32 raw octets: the position-derived freshness
digest of [The Program Container](#the-program-container).

**SchemeSuite (0x09)**
: The value is ASCII octets: the suite string of a registered scheme
suite of [The Scheme-Suite Registry](#the-scheme-suite-registry). The
value is non-empty, lowercase, and at most 64 octets
(`SCHEME_SUITE_MAX`).

**AlgorithmName (0x0a)**
: The value is UTF-8 text: the name of the site-local proof system. The
attribute is required when the container carries a site-local family
([Site-Local Proof Systems](#site-local-proof-systems)). Its
emptiness and length stay unbounded beyond UTF-8 validity. A statement
of a built-in family resolves its proof system through the scheme suite
instead, and the statement validation of that family checks the suite,
not the name.

**SpongeMode (0x0b)**
: The value is a varuint sponge-mode id: 0 the Keccak default mode,
1 the SHAKE256 `fips` mode. The attribute is mandatory in every
statement, and the value octets MUST be the canonical varuint of the
active mode of the verifying implementation (`SpongeModeMismatch`
otherwise).

**SeqNo (0x0c)**
: The value is a varuint: the sequence number of the pending entry the
statement binds. Optional self-description; see the position attributes
below.

**PrevLink (0x0d)**
: The value is the canonical multihash encoding of the entry's
predecessor link. Optional self-description.

**LipmaaLink (0x0e)**
: The value is the canonical multihash encoding of the entry's lipmaa
link. Optional self-description.

**GenesisLink (0x0f)**
: The value is the canonical multihash encoding of the log's genesis
entry link. Optional self-description.

**EntryVersion (0x10)**
: The value is a varuint: the entry version the statement binds.
Optional self-description.

**ProtocolVersion (0x11)**
: The value is a varuint: the protocol version the statement binds.
Optional self-description.

The six position attributes are an optional self-description of the
position a statement binds, and the verification of this specification
gives them a binding duty at the path check of [The Uniform Verification
Pipeline](#the-uniform-verification-pipeline): a carried position
attribute MUST equal the corresponding value of the caller's update
record byte for byte. The reference prover of this version stamps none
of the position attributes; an evidence that carries one binds it, and
the path check compares each carried one.

### [Roles, Families, and Purposes](#roles-families-and-purposes)

The container header carries the role, the family, and the purpose. The
container is a role container: it holds only the data its role needs.

The **role** field names the side of the proof the container is for:

- `verifier` — wire id `0`; the container's family payload carries the
  challenge program the executor runs and the family policy material.
- `prover` — wire id `1`; the container's family payload carries either
  the framed push-only prover program, which opens with the prover-program
  sigil `0xd04010` of the [Multi-Transcript
  Specification][MULTI-TRANSCRIPT], or the family proof material the
  prover produces; the sigil the payload opens with dispatches the two
  forms.

Another role value rejects at decode (`ReservedRole`). The role of a
container is a wire property of the container, not a statement attribute:
a verifier container never carries proof material, and a prover container
never carries the challenge program.

The **family** field names the proof family the container dispatches on:

- `signed-challenge` — wire id `0`; the proof material is a signature
  over a challenge the program run derives.
- `mpcith` — wire id `1`; the proof material is a framed MPC-in-the-head
  proof of the statement's circuit relation.

Wire ids 2 through 4294967295 are reserved and reject
(`ReservedFamily`). Wire ids from 4294967296 (`0x100000000`; the varuint
octets `80 80 80 80 10`) upward are site-local families of [Site-Local
Proof Systems](#site-local-proof-systems).

The **purpose** field names the authorization semantics the container
carries, and it is the value the pipeline and the allowlists dispatch on:

- `log-event-authorization` — wire id `0`; the container authorizes an
  update event's claims against the key that already sits at the event's
  key path.
- `key-publication-authorization` — wire id `1`; the container publishes
  a new key at the event's key path.

Wire ids 2 through 4294967295 are reserved and reject
(`ReservedPurpose`). Wire ids from 4294967296 upward are site-local
purposes; a container with a site-local family or purpose has no
built-in verification surface.

A valid statement MUST carry `sponge-mode` in every case. On top of
that, the mandatory attributes are per purpose and family:

| Purpose (family) | Additional mandatory attributes |
|------------|---------------------------------|
| log-event-authorization | freshness |
| key-publication-authorization (signed-challenge) | key-algorithm, public-key, context, freshness |
| key-publication-authorization (mpcith) | key-algorithm, public-key, context, freshness |
| site-local family | role-name |

A statement of a built-in family resolves its proof system through the
`scheme-suite` attribute; a statement of a site-local family names its
proof system through the `algorithm-name` attribute. An implementation
checks the mandatory attributes when it builds a statement and again at
canonical decode.

The purpose rules keep the meaning of the attributes: a
log-event-authorization statement (purpose 0) binds nothing of a
published key, and a key-publication-authorization statement (purpose 1)
binds the published key and its position.

### [The Uniform Verification Pipeline](#the-uniform-verification-pipeline)

The verification of an evidence container over a proposed log-update
event is one pipeline. The native entry (the `verify_evidence` call of
the reference implementation) verifies an evidence container of either
role over one `UpdateContext` — the update record — in one call, and the
program run of [The Program Container](#the-program-container) drives
the same steps the pipeline defines.

The update record carries the position values of the event's pending
entry and the claims the event makes:

- `subject` — the identity octets of the subject that authored the
  event; the record reads it as the actor claim;
- `seqno` — the sequence number of the pending entry;
- `prev_link` — the canonical multihash encoding of the pending entry's
  predecessor link;
- `lipmaa_link` — the canonical multihash encoding of the pending
  entry's lipmaa link;
- `log_genesis_link` — the canonical multihash encoding of the log's
  genesis-entry link;
- `entry_version` — the entry version;
- `protocol_version` — the protocol version;
- `published_key` — the canonical Multi-Key wire bytes of the key the
  event publishes;
- `published_path` — the key path the event modifies;
- `log_vlad` — the canonical byte form of the log's VLAD identifier;
- `update_content` — the proposal content bytes of the pending entry: the
  canonical encoding of the entry's `ops` region — the varuint count of
  the region and the mutation operations it carries — with the container
  regions and the proofs map excluded, as the Provenance Logs
  Specification defines the proposal content.

No record field has a default: the composing caller supplies every field
from the pending entry, and a blank or absent value rejects.

The position view of the record (`.position()`) is the `PositionContext`
of [The Program Container](#the-program-container): the freshness
derivation consumes the seven position values — the links through their
canonical multihash encodings — and then the record's `log_vlad` and
`update_content` as the two appended length-framed inputs, and the
record's published key and path are the binding claims. A genesis position
supplies the null link for the genesis field, and a position off the
lipmaa chain supplies it for the lipmaa field.

An implementation verifies an evidence container over a record in the
following order; a failing step rejects:

1. the statement rules of this document — a canonical decode already
   re-ran the rules, and the pipeline resolves the purpose from the
   container header;
2. the codec allowlist consult of the resolved purpose, through
   `authorize_purpose(purpose, codec)`: the scheme-suite registry of [The
   Scheme-Suite Registry](#the-scheme-suite-registry) decides which
   codecs each purpose accepts; a built-in consult of a site-local
   family or purpose rejects fail-closed;
3. the freshness check against the pending entry's position values, per
   [The Program Container](#the-program-container);
4. the path binding check, `check_path(evidence, record)`;
5. the key binding check, `check_key(evidence, record)`;
6. the program run: the container's program executes, the
   `sign-message` challenge derives over the evidence sponge, and the
   check instructions of the program bind the statement;
7. the family verification: the family payload verifies under its
   family's rules (`verify_proof`);
8. the one-time guard recording: the consumed one-time state positions
   of the verified statement record.

A verification run also resolves the deployment's policy before the
program run executes: the policy of [Program Policy and
Verdicts](#program-policy-and-verdicts) selects which verifier programs
drive a key path, and the pin check compares every program's digest
before execution.

**The path binding check**

The path binding check binds the evidence to the key path the event
modifies, and it applies to both purposes:

- the statement's `subject` attribute is mandatory, and it rejects when
  absent (`MissingPositionAttribute(AttrId)`); a carried subject that
  differs from the record's subject rejects
  (`PositionAttributeMismatch(AttrId::Subject)`);
- every position attribute the statement carries (the
  `0x0c`-`0x11` codes of [Attributes](#attributes)) MUST equal the
  corresponding value of the update record byte for byte
  (`PositionAttributeMismatch(id)` otherwise); an attribute the
  statement does not carry compares not;
- the statement's `context` attribute MUST equal the record's
  `published_path` (`PathBindingMismatch` otherwise).

The statement rules already require the `context` attribute for the
key-publication purpose, so a key publication binds its path here. An
authorization statement carries its path the same way when it carries
one.

**The key binding check**

The key binding check binds the evidence to the key the event
publishes, and it applies per purpose:

- the log-event-authorization purpose carries no published-key binding:
  it passes;
- the key-publication-authorization purpose MUST carry a `public-key`
  attribute that equals the record's published key byte for byte
  (`KeyBindingMismatch` otherwise), and its `key-algorithm` attribute
  MUST name the published key's codec (`KeyAlgorithmMismatch`
  otherwise);
- a published key the implementation cannot parse rejects
  (`InvalidPublishedKey`), and a mandatory attribute the statement
  misses rejects (`MissingAttribute`).

### [The Program Container](#the-program-container)

The statement sponge is an absorb-challenge sponge in the
[Multi-Transcript Specification][MULTI-TRANSCRIPT]'s sense: the
`Multisponge` object of the member crate `multi-sponge` initializes from
a domain, absorbs labeled data, and squeezes the verifier's challenges.
This specification binds the statement's absorb list and challenge
specification; the [Multi-Transcript Specification][MULTI-TRANSCRIPT]
defines the program container that expresses them: its wire form, its
instruction table, its caps, its digest rules, and the generic data ids.

The two program roles pair with the container roles:

- a **prover program** (sigil `0xd04010`) runs a prover-side flow: it
  resolves the data ids of its `push` steps and records the deposit
  table the verifier run loads;
- a **verifier program** (sigil `0xd04011`) runs a verifier-side flow:
  it opens the deposit table, absorbs — its absorb list starts with the
  three context values — squeezes the challenges, and runs the check
  instructions.

The [Multi-Transcript Specification][MULTI-TRANSCRIPT] defines the
`push`, `absorb`, and `open` instructions the two flows use.

**The statement sponge**

An implementation verifies a statement with a sponge that starts
from the domain `b"wacc-pop"` at protocol version 2 and then absorbs
fourteen labeled values in exactly the following order:

1. `protocol` — the protocol label;
2. `version` — the varuint encoding of the protocol version, 2;
3. `sponge-mode` — the varuint encoding of the active sponge mode id;
4. `proof-codec` — the varuint octets of the statement's proof-system
   codec;
5. `proof-role` — the varuint octets of the container's role field;
6. `key-algorithm` — the `key-algorithm` attribute value octets;
7. `public-key` — the `public-key` attribute value octets;
8. `subject` — the `subject` attribute value octets;
9. `key-purpose` — the `key-purpose` attribute value octets;
10. `context` — the `context` attribute value octets;
11. `attributes` — the canonical attributes framing below;
12. `freshness` — the `freshness` attribute value octets;
13. `scheme-suite` — the `scheme-suite` attribute value octets;
14. `statement` — the canonical statement framing below.

An attribute that is absent from the statement absorbs as a zero-length
value under its label.

The canonical attributes framing is the UTF-8 label
`"wacc-pop-attrs-v1"`, the varuint count of the carried attributes, and
then the attribute code octets and the varbytes value octets of the
remaining attributes in ascending code order.

The canonical statement framing is the proof-free container wire: the
evidence sigil, the container version, the role, family, and purpose
fields, the varbytes comment, and the attribute table of the verifier
container — the wire form of the statement without its family payload.

No absorbed step carries the proof material. The sponge binds the
proof-free statement — the protocol domain and version, the proof-system
codec, the container role, the key algorithm, the public key, the
subject, the key purpose, the context, the freshness, the scheme suite,
and the attribute remainder — and the proof material binds at
verification through the canonical re-encode rule of the proof families.
The consequence: a prover derives the `sign-message` challenge from a
placeholder statement — a statement with a one-byte proof payload — and
a verifier derives the identical challenge from the completed
statement. One challenge, one absorb history. Every challenge is
verifier-derived, and the API accepts no prover-supplied challenge
anywhere; the verifier squeezes the challenge out of the completed
absorb history before it checks the payload.

The `sponge-mode` attribute MUST equal the active sponge mode of the
verifying implementation; the check runs before any challenge
derivation (`SpongeModeMismatch` otherwise). A proof made in one
mode verifies only in that mode. The producer side traces under the
same sponge mode the verifier program's context prefix carries — its
third context value. A proof traced in one mode and presented over a
program that declares another mode rejects fail-closed.

**The canonical default program**

The canonical default program is the generated verifier program of the
fourteen labeled absorb steps above plus the `sign-message` challenge
step. Its absorb instructions carry the fourteen labels as data ids, and
the executor resolves every absorb instruction's data id to the labeled
value's octets: the attribute value octets for the attribute steps, the
container header octets for the `proof-role` step, and the derivation's
own octets for the `protocol`, `version`, `sponge-mode`, `proof-codec`,
and `statement` steps. The mode step's data id is the octet label
`b"sponge-mode"`, and the challenge step squeezes the `sign-message`
challenge. The XEdDSA suite adds its `montgomery-public-key` and
`edwards-public-key` absorb steps after the base fourteen by suite rule,
before the challenge squeeze. The canonical default program carries no
public-input block, and its first three steps absorb the context
values, so it meets the context-prefix rule through its built-in steps.

The producer builder is the mint of the proof bytes. It takes the
verifier container, the push-only prover program, the producing
context, and the keys. It executes the verifier program's absorb list
in order against the producing context, and it reads the challenge
specification from the program's `challenge` instruction. Both sides
trace one program, so the producer and verifier absorb histories are
byte-identical by construction. No absorb-list diff runs anywhere, and
a prover-chosen absorb sequence never enters — the prover program
carries no absorb steps.

**The two-stage run handoff**

The prover and verifier programs of one proof run as a two-stage run.
The prover run resolves the data ids of its `push` steps ([the `push`
instruction of the Multi-Transcript Specification][MULTI-TRANSCRIPT])
and records the deposit table — the only state transfer between the
runs. The verifier run that carries `open` loads the deposit table as
its first instruction, and an open against a missing or malformed
deposit table fails closed.

The verifier run re-traces its program's absorb list itself and
squeezes the challenges from its own re-traced history. One program
trace yields one absorb history, and the challenges derive from it —
the same sequence proves and verifies.

**The freshness derivation**

The update record supplies the log-position values through its position
view: the genesis link of the log (`log_genesis_link`), the link of the
previous entry (`prev_link`), the sequence number of the entry
(`seqno`), the link of the entry's lipmaa entry (`lipmaa_link`), the
entry version (`entry_version`), the protocol version
(`protocol_version`), and the subject octets (`subject`). The freshness
digest is the blake3 digest — always blake3, in every configuration, at
its fixed 32-octet output — over an unkeyed hash input that begins with
the domain octets `b"wacc-pop-freshness-v3"` and then carries, in order:
the varbytes framing of the canonical link encoding of the genesis
link, the varbytes framing of the canonical link encoding of the
previous link, the varuint of the sequence number, the varbytes framing
of the canonical link encoding of the lipmaa link, the varuint of the
entry version, the varuint of the protocol version, the varbytes framing
of the subject octets, the varbytes framing of the record's `log_vlad`
bytes, and the varbytes framing of the record's `update_content` bytes.
A varbytes framing introduces the field by the varuint of its length;
the sequence, entry-version, and protocol-version fields are bare
varuints, and no value introduces a separator. A genesis position
supplies the null link for the genesis link field, and a position off
the lipmaa chain supplies the null link for the lipmaa link field; an
empty `ops` region encodes its empty region, so the genesis entry
derives its content frame like any other entry.

The v3 domain changes only the domain octets and the link encodings of
the position inputs; the input order and the framing stay the v2 order
of the 0.3.0 release. The composing host derives `log_vlad` and
`update_content` from the pending entry, per the Provenance Logs
Specification [PROVENANCE-LOGS]: the log's VLAD canonical bytes and the
proposal content — the canonical encoding of the entry's `ops`, `locks`,
and `unlock` regions in the entry's binary layout order, with the proofs
map excluded.

The freshness check (`check_freshness`) requires the statement's
freshness attribute to equal the derived digest exactly
(`FreshnessMismatch` otherwise). This specification defines the
derivation; the caller supplies the values through the update record,
and the provenance-log integration binds the record to committed log
data.

### [Proof Families](#proof-families)

The container's family field selects the proof family. The built-in
dispatch covers the signed-challenge family over its 40 proof codecs —
33 post-quantum signature codecs, 6 classic signature codecs, and the
XEdDSA codec — and the mpcith family. A codec outside the built-in
list dispatches to caller-registered view factories; a codec with no
built-in view and no registered factory reports
`UnsupportedProofCodec`. A built-in view is never overridden by a
registered factory.

The family rules below apply at the seventh step of [The Uniform
Verification Pipeline](#the-uniform-verification-pipeline), after the
statement, allowlist, freshness, path, key, and program steps pass. The
statement rules of this document run when the statement is built and
again at canonical decode.

**The signature families**

The proof payload of a signature statement is one
[Multi-Sig][MULTISIG] object of the statement's own signing codec: the
multisig sigil `0x1239` (varuint `0xb924`), the signing codec, the
Multisig message, the Multisig attribute table, and the signature as the
value of the `SigData (0x00)` attribute. The signing codec MUST equal
the statement's proof-system codec (`CodecMismatch` otherwise). A
decoded proof payload MUST re-encode canonically to exactly the prover
container's family payload bytes, so an alternative framing or trailing
octets reject.

The proof speaks for the public key the statement publishes: the
`public-key` attribute MUST decode to a Multi-Key whose codec belongs to
the proof codec's acceptable key-codec set (`CodecMismatch` otherwise).
Each signature codec pairs with the public-key codec of the algorithm it
signs for — every post-quantum and classic signing codec names exactly
one public-key codec, and `rs256` is the one family pair: it accepts the
RSA-2048, RSA-3072, and RSA-4096 public-key codecs. The XEdDSA and
site-local proof codes belong to no signature pairing here; their
families hold their own callers, and a payload codec or key algorithm
the statement does not name reports through the same `CodecMismatch`
error.

The ECDSA verifiers carry the low-`s` rule with the exact signature
lengths: 64 octets for `es256` against the P-256 half-order, 96 octets
for `es384` against the P-384 half-order, 132 octets for `es521`
against the P-521 half-order, and 64 octets for `es256k` against the
secp256k1 half-order. A scalar `s` at or below the half-order
`floor(n/2)` of the curve order `n` is low, and the scalar
`floor(n/2)+1` is high, and the rule applies at the verifier: the
signature check rejects a payload whose scalar is high for every codec
of the rule, `es256k` included, so the malleability rejection is owned
by this specification's verifier and not inherited from a signing
stack. A prover normalizes a high-`s`
value to `s' = n - s` for the `es256`, `es384`, `es521`, and `es256k`
codecs before the completed statement revalidates; a signature component at or
above the curve order reports an error instead.

The EdDSA verifier (Ed25519) is strict through the multi-key verify
views of the `multi-key` crate: a non-canonical `R`, a non-canonical
`S`, or a small-order public key rejects.

**Stateful keys**

The three XMSS suites and the eleven Lamport-Merkle suites consume
secret-key state one leaf per signature. A prover returns the successor
state (`CreatedPop::advanced_key`), and the caller persists the
successor before the same key signs again. The verifier records the
consumed leaf index per public-key material in a `SignStateGuard`
before the cryptography runs and rolls the record back when the
verification fails. An already-recorded leaf index rejects
(`StatefulLeafReuse`); a leaf index below the highest recorded index
rejects (`StatefulLeafRegression`); and a stateful statement verified
without a guard rejects fail-closed, before any key parsing or proof
work (`StatefulKeyUnguarded`). The guard is process-local: the state it
tracks lives with the verifier process, and the log that re-uses
verifier processes across events is the one that keeps a guard alive.

The guard's recorded state has a persistence surface, and the surface is
public API. The guard exposes: the `record` and `rollback` operations
the verification path drives; an export of the recorded leaf state as
in-memory bytes; and an import of previously exported state into a fresh
guard. A verification site persists the exported state across process
restarts and across replicas. A site that re-accepts a leaf without
reloading the recorded state of its prior process exposes a rollback to
an earlier leaf, and reloading the persisted state is the site's duty;
the reload is the one duty this specification adds to the statefulness
contract above.

The guard's surface also carries a consumption query, and the guard keeps
one consumption record per declared key. For every codec the scheme-suite
registry classifies `one-time`
([The Scheme-Suite Registry](#the-scheme-suite-registry)), the evidence of
a statement carries its consumed one-time state position: the leaf index
of the XMSS and Lamport-Merkle families, and the gate-state position that
the MPC-in-the-head proof format derives for the KEM family;
`multi-mpcith` extends only to expose this derived state position. The
consumption query reports the positions the guard has recorded, and the
verification site persists one consumption record per declared key beside
the exported state. The record is what the site consults to reject a
reuse of one-time state, and the rejection happens before any comparison
of competing proposed entries.

**The XEdDSA family**

The proof payload of an XEdDSA statement is one [Multi-Sig][MULTISIG]
object of the `xeddsa-msig` codec (`0xd01332`, varuint `0xb2a6c006`)
whose `SigData` body is the 64-octet `R‖s` Ed25519 form. The sign view
draws fresh nonce randomness per run, so two proofs of one statement
differ in `R‖s` while the challenge stays identical: the sponge
binds the proof-free statement. The nonce contract: the sign view draws
its nonce from fresh operating-system entropy per signature, and the
entropy draw passes through no state a process image can restore. A
prover environment that restores a saved process image and signs with a
restored nonce state violates this contract, and so does an environment
whose entropy source is broken; both void the nonce's one-time
guarantee.

The XEdDSA suite is `xeddsa-x25519-v1` and serves key publication only.
An authorization attempt reports `NonPqAuthorization`, and the
proof-system codec of the family is never in the signature families'
codec list.

The XEdDSA suite rule adds its specialization steps to the program: the
suite's verifier program appends a `montgomery-public-key` absorb step —
the published X25519 coordinate — and then an `edwards-public-key`
absorb step — the compressed Edwards form with the sign bit forced to
zero — after the canonical default program's fourteen base steps and
before its `sign-message` challenge squeeze.

The verifier checks the published X25519 coordinate against the
following rules on the `public-key` attribute, each rejecting with
`InvalidAttribute`:

- the coordinate is canonical, little-endian, and strictly below
  `p = 2^255 - 19`, and the value `p` itself rejects;
- the canonical lift forces the Edwards sign bit to zero;
- a coordinate that fails to lift onto the curve rejects (off-curve);
- a small-order Edwards point rejects;
- a mixed-order point rejects through the torsion-free test — the
  curve-level form of the `L · A_ed == identity` check;
- the lifted point round-trips back to the published coordinate.

**The MPCitH KEM family**

The `multi-mpcith` member crate hosts the KKW18 MPC-in-the-head engine
with preprocessing in the Picnic3 line: a GGM seed tree over N simulated
parties, tau checked repetitions, and Fiat-Shamir challenges. The engine
proves a Boolean circuit relation the caller supplies; for the KEM
suites the circuit is the FIPS 203 `ML-KEM.KeyGen_internal(d, z) ->
(ek, dk)` relation over the 64-octet seed witness `d‖z`.

Commitment and Fiat-Shamir hashing use blake3 under the domain tags
`b"wacc-mpcith-commit-v1"` and `b"wacc-mpcith-fs-v1"`, each routed
through a one-byte purpose tag. The engine constructor requires two
external binding inputs, both mandatory and without defaults, so a
proof verifies only against the same binding inputs it was produced
with: the 32-octet Fiat-Shamir seed (`fs_seed`), derived from the shared
statement sponge through a challenge squeeze under the label
`b"mpcith-seed"`, and the 32-octet statement digest
(`statement_digest`). The proof suite owns the coupling of the
statement digest to the statement octets; the engine cannot check that
coupling alone. The duty of a suite layer that drives the engine: the
layer derives `statement_digest` from the exact statement octets it
presents to the engine, byte for byte, so a proof made over the layer's
sponge verifies only against the statement octets the layer
presented. A layer that presents one statement and computes the digest
over another breaks the coupling, and no rule of the engine recovers
it.

The verifier container of an mpcith proof carries the challenge program
plus the family's circuit material in its family payload: the
circuit-steps descriptor names the ordered circuit steps the
verification runs, and the parameter-set material names the parameters
the run consumes, as the multi-mpcith circuit trait defines both. The
shared squeeze of the proof instance's sponge yields both engine
binding inputs, so the statement steps the program runs and the circuit
verification derive from one sponge.

The default configuration runs N = 16 simulated parties, M = 250
Fiat-Shamir instances, and tau = 36 checked repetitions; the soundness
error stays at or below 2^-128 (the parameter set's soundness error
peaks at -128.12 bits). The engine caps an installed circuit at
1,048,576 gates (`CAP_GATES`), 65,536 inputs, and 65,536 outputs, and
the circuit MUST contain at least one AND gate; a violation rejects the
circuit at installation (`InvalidCircuit`) before any proof work. The
engine's proof bytes carry a one-byte framing version and cap at 16 MiB
`MAX_PROOF_BYTES`.

A committed gate report records the measured circuits:
`multi-mpcith/docs/gate-reports/ml-kem-g1.md` counts the ML-KEM
key-generation circuits at 34,032,564 AND gates of 80,258,276 total
gates for ML-KEM-768 and 57,281,280 AND gates of 133,813,224 total
gates for ML-KEM-1024, both far above `CAP_GATES`; the framed proofs
need roughly 146 MiB and 246 MiB at minimum, above the 2 MiB suite
caps. The ML-KEM suites stay `GatePending`, and a later gate release
turns them on.

Every gate-pending suite, and every unknown suite string, fails closed.
Statement creation and statement verification report `UnsupportedSuite`
at statement resolution, before any proof work, and canonical decode of
such a statement rejects as well, because statement validation runs at
decode.

**Codec allowlists**

The codec lists of this specification are positive lists only: a codec
that a list does not name has no verification surface in that list.

- The post-quantum authorization list carries 33 codecs: the XMSS
  Sha2-10/16/20-256 codecs, the ML-DSA-65 and ML-DSA-87 codecs, the
  twelve SLH-DSA Sha2 and Shake codecs, the MAYO-1, MAYO-3, and MAYO-5
  codecs, the Fn-DSA-512 and Fn-DSA-1024 codecs, and the eleven
  Lamport-Merkle codecs (SHA3-512/384/256, SHA2-512/384/256,
  Blake2b-512, Blake2s-256, Blake3-256, Shake-128/256).
- The classic authorization list carries 6 codecs — the EdDSA, ES256K,
  ES256, ES384, ES521, and RS256 signature codecs — and joins the
  authorization surface only under the `compat` feature.
- The KEM proof-of-possession list carries 17 codecs: the ML-KEM-768
  and ML-KEM-1024 codecs, the six FrodoKEM codecs (640/976/1344, each
  AES and SHAKE), the five sntrup codecs (761/857/953/1013/1277), and
  the four X25519 hybrid codecs (sntrup761, mlkem768, frodokem640aes,
  frodokem640shake).

A consult the build does not authorize reports the named errors
`NonPqAuthorization`, for a classic or XEdDSA codec on the
log-event-authorization purpose outside `compat`, and
`NonPqKeyPublication(codec)`,
for a codec a build serves on no purpose. The consults are the second
pipeline step.

### [The Scheme-Suite Registry](#the-scheme-suite-registry)

The scheme-suite registry is a table of 57 rows. Each row pairs a suite
string with the key codec, the proof-system codec, the container family
the suite serves, the roles the suite serves, the per-suite proof cap,
and the status. Three accessors
resolve a row: by exact suite name (`suite_for_name`), by key codec
(`suite_for_key_codec`), and by proof-system codec
(`suite_for_proof_codec`).

The family field of a row names the container family the suite's
statements carry: the signature suites and the XEdDSA suite carry the
signed-challenge family, and the MPCitH KEM suites carry the mpcith
family. The family field joins the row to the container dispatch of
[Roles, Families, and Purposes](#roles-families-and-purposes), and the
allowlist consult resolves the proof-system codec through the suite the
statement names.

Statement validation and the prover resolve the suite first. An unknown
suite string, and a suite that is registered but not active
(gate-pending), both report `UnsupportedSuite`; a proof payload above
the row's per-suite cap reports `ProofTooLarge`. The roles of a row are
the roles the suite serves, and "all roles" means both protocol
purposes — log-event-authorization and key-publication-authorization.

Each row also carries two classification fields: the scheme class and the
one-time property. The scheme class is one of `single-signer` and
`threshold`: a `single-signer` codec binds its proof to one public key,
and a `threshold` codec checks its proof over a t-of-n share set. Every
row of this version classifies `single-signer`; a threshold codec enters
through the site-local extension of a threshold scheme. The one-time
property is one of `one-time` and `reusable`: a `one-time` codec consumes
one-time state per proof, and the consumed datum is the codec's one-time
state position. The XMSS rows, the Lamport-Merkle rows, and the MPCitH
KEM rows classify `one-time`; every other row classifies `reusable`. The
classification feeds
the winner ladder of the [Provenance Logs Specification][PROVENANCE-LOGS]:
the `threshold` class outranks the `single-signer` class, and the
consumed one-time state position separates the competitors that declare
the same canonical key.

The gate-pending rows carry no proof-system codec pairing in this
version. A gate release names the pairing, sets the per-suite cap where
it is unset, and activates the row; until then every gate-pending suite
rejects at statement resolution, before any proof work.

**Active suites**

- XMSS (3 suites): `xmss-2-10-256-v1`, `xmss-2-16-256-v1`,
  `xmss-2-20-256-v1` — 256 KiB cap, all roles.
- ML-DSA (2 suites): `ml-dsa-65-v1`, `ml-dsa-87-v1` — 256 KiB cap, all
  roles.
- SLH-DSA (12 suites): `slh-dsa-sha2-128f-v1`, `slh-dsa-sha2-128s-v1`,
  `slh-dsa-sha2-192f-v1`, `slh-dsa-sha2-192s-v1`,
  `slh-dsa-sha2-256f-v1`, `slh-dsa-sha2-256s-v1`,
  `slh-dsa-shake-128f-v1`, `slh-dsa-shake-128s-v1`,
  `slh-dsa-shake-192f-v1`, `slh-dsa-shake-192s-v1`,
  `slh-dsa-shake-256f-v1`, `slh-dsa-shake-256s-v1` — 256 KiB cap, all
  roles.
- MAYO (3 suites): `mayo-1-v1`, `mayo-3-v1`, `mayo-5-v1` — 256 KiB cap,
  all roles.
- Fn-DSA (2 suites): `fn-dsa-512-v1`, `fn-dsa-1024-v1` — 256 KiB cap, all
  roles.
- Lamport-Merkle (11 suites): `lamport-merkle-sha3-512-v1`,
  `lamport-merkle-sha3-384-v1`, `lamport-merkle-sha3-256-v1`,
  `lamport-merkle-sha2-512-v1`, `lamport-merkle-sha2-384-v1`,
  `lamport-merkle-sha2-256-v1`, `lamport-merkle-blake2b-512-v1`,
  `lamport-merkle-blake2s-256-v1`, `lamport-merkle-blake3-256-v1`,
  `lamport-merkle-shake-128-v1`, `lamport-merkle-shake-256-v1` —
  256 KiB cap, all roles.
- Classic signatures (6 suites): `eddsa-msig-v1`, `es256k-msig-v1`,
  `es256-msig-v1`, `es384-msig-v1`, `es521-msig-v1`, `rs256-msig-v1` —
  4 KiB cap; key publication in every build, log-event-authorization
  under the `compat` feature.
- XEdDSA (1 suite): `xeddsa-x25519-v1` — 4 KiB cap, key publication
  only.

**Gate-pending suites**

- ML-KEM (2 suites): `ml-kem-768-vg-v1`, `ml-kem-1024-vg-v1` — 2 MiB
  cap, registered with the ML-KEM public-key codecs (the ML-KEM-768
  public key is 1184 octets, the ML-KEM-1024 public key 1568 octets).
- FrodoKEM (6 suites): `frodokem-640-aes-vg-v1`,
  `frodokem-640-shake-vg-v1`, `frodokem-976-aes-vg-v1`,
  `frodokem-976-shake-vg-v1`, `frodokem-1344-aes-vg-v1`,
  `frodokem-1344-shake-vg-v1` — 4 MiB cap.
- sntrup (5 suites): `sntrup-761-vg-v1`, `sntrup-857-vg-v1`,
  `sntrup-953-vg-v1`, `sntrup-1013-vg-v1`, `sntrup-1277-vg-v1` — the
  per-suite cap unset (`CAP_UNSET`) until the gate.
- X25519 hybrids (4 suites): `x25519-sntrup761-vg-v1`,
  `x25519-mlkem768-vg-v1`, `x25519-frodokem640aes-vg-v1`,
  `x25519-frodokem640shake-vg-v1` — the per-suite cap unset until the
  gate. Each hybrid row carries a specified composite proof format: the
  varbytes of a KKW18 proof followed by the varbytes of an XEdDSA
  Multisig object. The format is specified here, with no implementation
  in this version.

The registry carries no Classic McEliece rows, and the scheme has no
allowlist membership and no codec obligations in this specification: the
scope decision removed the scheme, and the absence is deliberate.

### [Site-Local Proof Systems](#site-local-proof-systems)

A site-local proof system publishes statements under a site-local
family from the band above 4294967295. Several site-local systems can
share the band, so the system names itself through the `algorithm-name`
attribute, and a site-local container additionally carries its
deployment role name through the `role-name` attribute. Built-in
verification never accepts a site-local family
(`UnsupportedProofCodec`): it fails closed.

A site-local container carries no built-in purpose. Every purpose-
consuming surface — the pipeline consult and the allowlists — rejects
the site-local family fail-closed, so a site-local statement stays out
of the built-in verification surface of this specification: the site
drives it through its own machinery.

A deployment verifies its site-local statements through its own
machinery. The deployment registers view factories keyed by its local
codecs — functions of the shape "a multiproof statement in, a boxed
verifier view or an error out" — and the built-in dispatch consults a
factory only when the built-in codec list misses the statement's codec.

`create_site_local_pop` builds a site-local statement from the site's
statement inputs and one factory. The factory receives the placeholder
statement and the 32-octet `sign-message` challenge, produces the proof
payload, and the prover completes the statement and revalidates it
against the full rule set; a built statement is valid by construction.

The view surfaces expose the statement fields and let a caller mutate a
statement copy:

- `AttrView` reads the container role, the key algorithm, the scheme suite,
  the subject, the key purpose, the context, the freshness, raw
  attribute values, and the attribute count.
- `DataView` reads the family proof material and the public key as a
  decoded Multi-Key object.
- `StatementView` mutates a statement into a new value — a different
  purpose, a different context, a set attribute, a removed attribute —
  and the mutated statement revalidates the full rule set. A mutated
  statement is evidence-neutral until a prover signs it again.

### [Program Policy and Verdicts](#program-policy-and-verdicts)

The executor of the reference implementation runs the programs. The
policy surface around the programs is small, and every rule in it is
fail-closed.

**The origin rule**

A verifier program originates only in signed policy data, and never in
the proofs map of an evidence. An entry's proofs map never carries a
program: the programs a verification consumes come from the container
payload of the verifier container (for the container under
verification) and from the deployment's policy data (for the lock-side
containers a log runs). The Provenance Logs Specification defines the
entry fields that carry the lock containers.

**The descriptor and the pin check**

A deployment pins the programs it accepts through program descriptors.
A descriptor carries the program bytes and their digest: the digest is
the blake3-256 digest of the program bytes in the default build and the
SHA2-256 digest under the `fips` feature. A verifying implementation
MUST compute the digest of the program bytes it is about to execute
and MUST compare the digest against the descriptor's digest before
execution, so a program the deployment does not publish cannot enter
its verification path.

**The policy point**

Which verifier programs run for a key path is the caller's policy. The
policy surface is the delegated-entry list: the entries are keyed by
key-path prefix, an added entry whose prefix is the longest match of
the consulted key path selects, and an earlier entry wins an
equal-length tie. A key path no entry prefixes selects nothing. The
key-value wiring of the log that stores the entries sits outside this
specification.

**The verdict**

The program run's verdict is the verification's verdict. There is no
second verdict beside it, and no policy choice turns a failed program
step into a pass. The eight steps of [The Uniform Verification
Pipeline](#the-uniform-verification-pipeline) are the mechanism the
program drives; a step's failure fails the run before any check of the
program run consumes a count.

The check instructions of a program run one after another in program
order. The run does not abort at a failed check: the run keeps
executing, and every failed check consumes one from the run's check
count. A check that consumes pushed signature material and fails
returns the value it consumed to the run's ledger, so the other branch
of an `or` verdict, or a check that follows, can consume the same
material. A check that fails past the 256-check cap fails the run
closed. The run's consumed check count is the count of its failed
checks, and the declared check position of the check that succeeded is
the count of the checks that failed before it; that count is the value
the winner rules of the [Provenance Logs
Specification][PROVENANCE-LOGS] compare.

A verdict that composes a succeeded verdict over its referenced check
positions masks the failures those referenced checks recorded: a branch
failure that the composition satisfied carries into no rejection, and
the run rejects when the verdicts leave a failure unmasked or a check
that no verdict references failed. The run's rejection reason is the
first failure the verdicts left unmasked, and a run whose closing
verdict composes true reports the closing verdict's declared check
position, the count of the checks that failed before the succeeded
check the closing verdict's composition reports.

The zoo checks are verifier-side. The retained `check-signature`
consumes the first unconsumed pushed `multisig` material of the run's
ledger, the material a `push-proof` with the expected type `multisig`
pushed, and verifies it, its embedded message empty, over the recorded
challenge under the key that binds the evidence's canonical public-key
attribute. `check-combined-signature` verifies the combined multisig
whose embedded message is the executing container's own canonical
verifier-container bytes — a combined multisig is admissible only as a
container-internal identity commit. `check-detached-signature` verifies
the detached multisig over the run's own re-derived squeeze, and
evidence payloads stay detached. The `and` and `or` instructions
compose the canonical ending — the genesis order checks leaf 0, the
VLAD's combined identity commit, first and leaf 1, the detached genesis
authorization, second — and the `or` verdict succeeds when either
referenced check succeeded. The one-time guard records
each consumed leaf, and the site persists the guard state. The run's
consumed check count is the count of its failed checks.

**The log runtime**

The provenance log runs its unlock flow before its lock flow: the
explicit unlock container of an entry records the deposit table, and
the lock containers execute against it. The first successful lock wins and
merges the one-time report, as the Provenance Logs Specification
defines. The two-stage run handoff of [The Program
Container](#the-program-container) is the state mechanism of that flow.

**The run record and the update record**

The program run binds against the caller's update record: the position
values, the published key, and the key path. A program cannot substitute
or omit the values the checks bind against, because the executor
supplies the record, and the record fields carry the pending entry's
canonical values. The provenance-log integration binds the record to
committed log data.

### [Workspace Layout](#workspace-layout)

The implementation is a Cargo workspace of four member crates:

- `multi-proof` — the root crate: the container, the attribute table,
  the role-family-purpose enumeration, the scheme-suite registry, the
  codec allowlists, the views, the statement builder, the program
  executor and the producer builder, the uniform pipeline, the update
  record, the link-typed position record, and the program policy — the
  framing and the policy machinery.
- `multi-sponge` — the `Multisponge` object and the sponge modes
  (`SpongeMode`) — no framing, no policy.
- `multi-transcript` — the program container: the `Program` and
  `Instruction` wire types, the sigils, the caps, the canonical decode,
  the digest rules, and the program descriptors — no domain strings, no
  host assumptions.
- `multi-mpcith` — the KKW18 engine, the GGM seed tree, the circuit
  trait, and the ML-KEM-768 and ML-KEM-1024 circuits — no framing, no
  policy.

All crates carry edition 2024, `rust-version = "1.99"`, and the
Apache-2.0 license; the workspace crates add strict lint gates.

The root crate exposes four Cargo features:

- `mpcith` (default) — the MPCitH engine through `multi-mpcith`;
- `fips` (off) — the SHA2-256 program digests and the SHAKE256 sponge
  duplex replace the blake3 and Keccak-f1600 defaults;
- `compat` (off) — the six classic signature codecs join the
  log-event-authorization allowlist;
- `slow-tests` (off) — the long-running test suite switch of the
  implementation.

The `fips` feature is scoped: it switches the program digests and the
sponge duplex only. The freshness digest and the engine commitment
hashing stay blake3 under their domain tags in every configuration; the
engine commitment hashing stays outside the `fips` scope of this
version.

## [Examples](#examples)

The listings of this section show the framing of the 0.4.0 container
forms. Where the listing elides opaque octets — signature and
public-key key-data octets — the framing octets are complete and the
elided ranges are exactly the lengths the varuint length prefixes
count. The freshness and signature octets of the listings are fixture
octets: the 0.4.0 derivation regenerates them under the freshness v3
domain and the protocol version 2 challenge derivation over the same
fixtures, so a regeneration yields different octets while every framing
rule stays the same.

### [A Signature Authorization Multiproof](#a-signature-authorization-multiproof)

This example shows a prover container of the log-event-authorization
purpose in the `ml-dsa-65-v1` suite. The generation inputs are: an
ML-DSA-65 (FIPS 204) key pair whose public key carries the `ml-dsa-65-pub`
(`0x1212`) codec, generated from the all-`0x07` seed of the reference
prover's fixtures; the prover role; the log-event-authorization purpose;
the subject string `kat-xeddsa-subject`; key purpose 0 (signing); the
freshness digest of the shared position fixture, which is defined once
with the next example's position values, so the two examples share these
32 octets; the scheme suite `ml-dsa-65-v1`; sponge mode 0 (the Keccak
default mode); an empty comment; and a family payload of one Multi-Sig
object of the `ml-dsa-65-msig` (`0xd01310`) signing codec holding the
3309-octet ML-DSA-65 signature over the statement's `sign-message`
challenge. The listing elides the signature octets and the public-key
octets; the framing octets are complete.

```
81 80 c1 06         -- varuint, multiproof evidence sigil (0xd04001)
40                  -- varuint, container version 64
01                  -- varuint, the prover role (1)
00                  -- varuint, the signed-challenge family (0)
00                  -- varuint, the log-event-authorization purpose (0)
00                  -- varuint, empty comment
07                  -- varuint, 7 attributes
  03                -- varuint, AttrId::KeyAlgorithm (0x03)
    02              -- varuint, attribute length (2 octets)
      92 24         -- varuint, ml-dsa-65-pub key codec (0x1212)
  04                -- varuint, AttrId::PublicKey (0x04)
    a9 0f           -- varuint, attribute length (1961 octets)
      ba 24         -- varuint, multikey sigil (0x123a)
      92 24         -- varuint, ml-dsa-65-pub key codec (0x1212)
      00            -- varuint, empty key comment
      01            -- varuint, 1 key attribute
      01            -- varuint, AttrId::KeyData (0x01)
      a0 0f         -- varuint, key data length (1952 octets)
        [1952 octets of ML-DSA-65 key data]
  05                -- varuint, AttrId::Subject (0x05)
    12              -- varuint, attribute length (18 octets)
      6b 61 74 2d 78 65 64 64 73 61 2d 73 75 62 6a 65 63 74
                    -- "kat-xeddsa-subject", 18 octets of utf-8
  06                -- varuint, AttrId::KeyPurpose (0x06)
    01              -- varuint, attribute length (1 octet)
      00            -- key purpose 0, signing
  08                -- varuint, AttrId::Freshness (0x08)
    20              -- varuint, attribute length (32 octets)
      66 85 fb 9b ee 3c da 20 71 a3 25 ee 04 fb e4 45
      de 18 d9 31 03 c7 86 ad 82 7a 51 15 8a db 4d 71
  09                -- varuint, AttrId::SchemeSuite (0x09)
    0c              -- varuint, attribute length (12 octets)
      6d 6c 2d 64 73 61 2d 36 35 2d 76 31
                    -- "ml-dsa-65-v1", 12 octets of ASCII
  0b                -- varuint, AttrId::SpongeMode (0x0b)
    01              -- varuint, attribute length (1 octet)
      00            -- sponge mode 0, the Keccak default
f8 19               -- varuint, family payload length (3320 octets)
  b9 24             -- varuint, multisig sigil inside the payload (0x1239)
  90 a6 c0 06       -- varuint, ml-dsa-65-msig signing codec in the payload (0xd01310)
  00                -- varuint, empty Multisig message
  01                -- varuint, 1 Multisig attribute
  00                -- varuint, Multisig SigData (0x00)
  ed 19             -- varuint, signature length (3309 octets)
    [3309 octets of ML-DSA-65 signature]
```

In this example the encoding starts off with the evidence sigil
(`0x8180c106`), the container version `64`, the prover role `1`, the
signed-challenge family `0`, and the log-event-authorization purpose
`0`, followed by an empty comment. The seven attributes then follow in
ascending attribute-code order: the canonical key-algorithm codec
`ml-dsa-65-pub` (`0x1212`), the 1961-octet public-key Multi-Key object
(whose framing is fully shown, with only the 1952-octet ML-DSA-65 key
data elided), the subject `"kat-xeddsa-subject"`, key purpose 0
(signing), the 32-octet freshness digest of the shared position fixture,
the scheme suite `ml-dsa-65-v1`, and sponge mode 0. The varbytes-framed
family payload carries the proof: one Multi-Sig object of the
statement's own `ml-dsa-65-msig` codec, with an empty message, one
attribute, and the 3309-octet ML-DSA-65 signature in `SigData`; the
payload framing is fully shown, and only the opaque signature octets are
elided. The encoding is canonical: the attributes appear in ascending
attribute-code order, and a verifier decodes the payload into a
Multi-Sig, re-encodes it canonically, and requires the result to equal
these family payload bytes.

The shared position fixture of the two signature examples is: the
genesis link of `"kat-xeddsa genesis entry"`, the previous-entry link of
`"kat-xeddsa previous entry"`, both SHA2-256 multihashes — the genesis
link with the canonical encoding

```
1220b446d1140adf894629640f8aa8345025a3ec787476746aebf7e2fcad75fb8c08
```

and the previous-entry link with the canonical encoding

```
1220471ed38ee2698544d7a081d6b06781852142e95e32a007b2298277822fefbb6a
```

— sequence number 42, the null lipmaa link (the default multihash
encoding, the two octets `00 00`), entry version 1, protocol version 2,
and the subject octets `"kat-xeddsa-subject"`.

### [An XEdDSA X25519 Key Publication](#an-xeddsa-x25519-key-publication)

This example shows a prover container of the key-publication-authorization
purpose in the `xeddsa-x25519-v1` suite. The generation inputs are: the
RFC 7748 Alice X25519 key pair, the fixed pair of the RFC 7748
key-agreement test (the private key is not shown); the prover role; the
key-publication-authorization purpose; the subject string
`kat-xeddsa-subject`; the context string `kat-xeddsa-context`; the
position fixture of the first example, so the freshness digest is
identical to the first example's; the scheme suite `xeddsa-x25519-v1`;
sponge mode 0; an empty comment; and a family payload of one Multi-Sig
object of the `xeddsa-msig` (`0xd01332`) codec whose 64-octet `R‖s` body
is a generation-time artifact: the XEdDSA nonce draws fresh randomness
per run, so the body differs run to run while the challenge stays
identical. The octets below are the committed representative's — the
known-answer wire of the reference implementation's committed test
vector — and the test's signature is fixed, so the listing is a
known-answer vector of both the container and the family under the 0.4.0
regeneration. Every octet of this listing is complete, and the
concatenation is the whole wire.

```
81 80 c1 06         -- varuint, multiproof evidence sigil (0xd04001)
40                  -- varuint, container version 64
01                  -- varuint, the prover role (1)
00                  -- varuint, the signed-challenge family (0)
01                  -- varuint, the key-publication-authorization purpose (1)
00                  -- varuint, empty comment
07                  -- varuint, 7 attributes
  03                -- varuint, AttrId::KeyAlgorithm (0x03)
    02              -- varuint, attribute length (2 octets)
      ec 01         -- varuint, x25519-pub key codec (0xec)
  04                -- varuint, AttrId::PublicKey (0x04)
    28              -- varuint, attribute length (40 octets)
      ba 24         -- varuint, multikey sigil (0x123a)
      ec 01         -- varuint, x25519-pub key codec (0xec)
      00            -- varuint, empty key comment
      01            -- varuint, 1 key attribute
      01            -- varuint, AttrId::KeyData (0x01)
      20            -- varuint, key data length (32 octets)
      85 20 f0 09 89 30 a7 54 74 8b 7d dc b4 3e f7 5a
      0d bf 3a 0d 26 38 1a f4 eb a4 a9 8e aa 9b 4e 6a
                    -- the RFC 7748 Alice public coordinate
  05                -- varuint, AttrId::Subject (0x05)
    12              -- varuint, attribute length (18 octets)
      6b 61 74 2d 78 65 64 64 73 61 2d 73 75 62 6a 65 63 74
                    -- "kat-xeddsa-subject"
  07                -- varuint, AttrId::Context (0x07)
    12              -- varuint, attribute length (18 octets)
      6b 61 74 2d 78 65 64 64 73 61 2d 63 6f 6e 74 65 78 74
                    -- "kat-xeddsa-context"
  08                -- varuint, AttrId::Freshness (0x08)
    20              -- varuint, attribute length (32 octets)
      66 85 fb 9b ee 3c da 20 71 a3 25 ee 04 fb e4 45
      de 18 d9 31 03 c7 86 ad 82 7a 51 15 8a db 4d 71
  09                -- varuint, AttrId::SchemeSuite (0x09)
    10              -- varuint, attribute length (16 octets)
      78 65 64 64 73 61 2d 78 32 35 35 31 39 2d 76 31
                    -- "xeddsa-x25519-v1"
  0b                -- varuint, AttrId::SpongeMode (0x0b)
    01              -- varuint, attribute length (1 octet)
      00            -- sponge mode 0
4a                  -- varuint, family payload length (74 octets)
  b9 24             -- varuint, multisig sigil in the payload (0x1239)
  b2 a6 c0 06       -- varuint, xeddsa-msig signing codec in the payload (0xd01332)
  00                -- varuint, empty Multisig message
  01                -- varuint, 1 Multisig attribute
  00                -- varuint, Multisig SigData (0x00)
  40                -- varuint, signature length (64 octets)
  a7 36 de ae 8f 0f 6b 84 6a e2 57 a4 4f 65 4d 46
  c6 32 98 6a 45 a2 69 84 3c 31 2b e2 ed 85 f6 b3
                -- R, the first 32 octets
  b1 f7 b6 83 11 ef 1b 6a a8 50 49 94 84 e3 d4 f2
  5d 05 55 58 92 fc 91 60 1b 4b 73 bb 8d c2 9d 0e
                -- s, the last 32 octets
```

In this example the encoding starts off with the evidence sigil
(`0x8180c106`), the container version, the prover role, the
signed-challenge family, and the key-publication-authorization purpose,
followed by an empty comment. The family payload is complete and shown:
one Multi-Sig object of the `xeddsa-msig` codec, with an empty message,
one attribute, and the 64-octet `R‖s` body in `SigData` — the first 32
octets are the point `R` and the last 32 octets the scalar `s`. The
attribute table then carries the canonical key-algorithm codec
`x25519-pub` (`0xec`), the complete 40-octet public-key Multi-Key
object of the RFC 7748 Alice public coordinate, the subject
`"kat-xeddsa-subject"`, the context `"kat-xeddsa-context"`, the
freshness digest shared with the first example, the scheme suite
`xeddsa-x25519-v1`, and sponge mode 0. Every octet of the payload is
present, and two runs of the prover would differ only in the `R‖s`
octets.

### [An ML-KEM MPCitH Key Publication](#an-ml-kem-mpcith-key-publication)

This example shows the statement shape of an ML-KEM-768 MPCitH key
publication. The container is a prover container of the
key-publication-authorization purpose in the mpcith family. The
statement inputs are: an ML-KEM-768 (FIPS 203) key pair whose public key
carries the `mlkem-768-pub` (`0x120c`) codec and spans 1184 octets; the
scheme suite `ml-kem-768-vg-v1`; a family payload of KKW18 MPCitH proof
bytes inside the 2 MiB suite cap; the subject string `subject identity`;
the context string `published/path`; a position-derived freshness; and
sponge mode 0. The suite's proof-system codec pairing is unspecified in
this version: the registry row keeps its proof-system pairing unset
until a gate release names the suite's pairing, so the container header
carries no codec and the family payload's proof framing awaits the gate.
The marker values stand for the unset octets: the proof body carries
repeated `0x42` marker octets, the published key octets are zero
markers, and the freshness carries repeated `0x11` markers. The listing
shows every framing octet; inside the public-key attribute it elides the
1184 zero-marker key-data octets that the length prefixes count. In the
gate state of this version, canonical decode of such a statement rejects
fail-closed with the `UnsupportedSuite` error of the reference
implementation — the same error the prover reports for the suite — and
the listing carries the shape that a passing gate release publishes.

```
81 80 c1 06         -- varuint, multiproof evidence sigil (0xd04001)
40                  -- varuint, container version 64
01                  -- varuint, the prover role (1)
01                  -- varuint, the mpcith family (1)
01                  -- varuint, the key-publication-authorization purpose (1)
07                  -- varuint, comment length (7 octets)
  "example"         -- 7 octets of utf-8 comment
07                  -- varuint, 7 attributes
  03                -- varuint, AttrId::KeyAlgorithm (0x03)
    02              -- varuint, attribute length (2 octets)
      8c 24         -- varuint, mlkem-768-pub key codec (0x120c)
  04                -- varuint, AttrId::PublicKey (0x04)
    a9 09           -- varuint, attribute length (1193 octets)
      ba 24         -- varuint, multikey sigil (0x123a)
      8c 24         -- varuint, mlkem-768-pub key codec (0x120c)
      00            -- varuint, empty key comment
      01            -- varuint, 1 key attribute
      01            -- varuint, AttrId::KeyData (0x01)
      a0 09         -- varuint, key data length (1184 octets)
        [1184 octets of ML-KEM-768 key data]
  05                -- varuint, AttrId::Subject (0x05)
    10              -- varuint, attribute length (16 octets)
      73 75 62 6a 65 63 74 20 69 64 65 6e 74 69 74 79
                    -- "subject identity"
  07                -- varuint, AttrId::Context (0x07)
    0e              -- varuint, attribute length (14 octets)
      70 75 62 6c 69 73 68 65 64 2f 70 61 74 68
                    -- "published/path"
  08                -- varuint, AttrId::Freshness (0x08)
    20              -- varuint, attribute length (32 octets)
      11 11 11 11 11 11 11 11 11 11 11 11 11 11 11 11
      11 11 11 11 11 11 11 11 11 11 11 11 11 11 11 11
  09                -- varuint, AttrId::SchemeSuite (0x09)
    10              -- varuint, attribute length (16 octets)
      6d 6c 2d 6b 65 6d 2d 37 36 38 2d 76 67 2d 76 31
                    -- "ml-kem-768-vg-v1"
  0b                -- varuint, AttrId::SpongeMode (0x0b)
    01              -- varuint, attribute length (1 octet)
      00            -- sponge mode 0
40                  -- varuint, family payload length (64 octets)
  42 42 42 42 42 42 42 42 42 42 42 42 42 42 42 42
  42 42 42 42 42 42 42 42 42 42 42 42 42 42 42 42
  42 42 42 42 42 42 42 42 42 42 42 42 42 42 42 42
  42 42 42 42 42 42 42 42 42 42 42 42 42 42 42 42
                -- MPCitH proof body, 64 octets of 0x42 markers
```

In this example the encoding starts off with the evidence sigil
(`0x8180c106`), the container version, the prover role, the mpcith
family, and the key-publication-authorization purpose, followed by a
seven-octet comment. The seven attributes follow in ascending
attribute-code order: the canonical key-algorithm codec `mlkem-768-pub`
(`0x120c`), the 1193-octet public-key Multi-Key object framing (whose
`KeyData` body is the 1184-octet zero-marker public key, shown elided),
the subject `"subject identity"`, the context `"published/path"`, the
marker freshness digest, the scheme suite `ml-kem-768-vg-v1`, and sponge
mode 0. The varbytes-framed family payload carries the marker proof
body. The framing is complete, and the marked octets are the gaps a
passing gate release fills: the real KKW18 MPCitH proof body, the real
published key, and the real position-derived freshness.

### [A Site-Local Family Multiproof](#a-site-local-family-multiproof)

This example shows a site-local statement. The generation inputs are: a
site-local proof system named `example-proof-v1` under the site-local
family and purpose base ids (4294967296, `0x100000000`) of the reference
fixtures; the prover role; the site-local deployment role named
`published-attestation` through the `role-name` attribute; the subject
string `subject identity`; the freshness fixture of 32 zero octets (the
`SiteLocalInputs.freshness` fixture); the comment `example`; and a
family payload of the 32-octet `sign-message` challenge bytes the
site-local factory receives. The site's own scheme would sign those
bytes; the fixture echoes them. Every octet of this listing is
complete.

```
81 80 c1 06         -- varuint, multiproof evidence sigil (0xd04001)
40                  -- varuint, container version 64
01                  -- varuint, the prover role (1)
80 80 80 80 10      -- varuint of 4294967296, the site-local family base id
80 80 80 80 10      -- varuint of 4294967296, the site-local purpose base id
07                  -- varuint, comment length (7 octets)
  "example"         -- 7 octets of utf-8 comment
05                  -- varuint, 5 attributes
  02                -- varuint, AttrId::RoleName (0x02)
    15              -- varuint, attribute length (21 octets)
      70 75 62 6c 69 73 68 65 64 2d 61 74 74 65 73 74
      61 74 69 6f 6e
                    -- "published-attestation", 21 octets of utf-8
  05                -- varuint, AttrId::Subject (0x05)
    10              -- varuint, attribute length (16 octets)
      73 75 62 6a 65 63 74 20 69 64 65 6e 74 69 74 79
                    -- "subject identity"
  08                -- varuint, AttrId::Freshness (0x08)
    20              -- varuint, attribute length (32 octets)
      00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
      00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
                    -- 32 zero octets, the SiteLocalInputs.freshness fixture
  0a                -- varuint, AttrId::AlgorithmName (0x0a)
    10              -- varuint, attribute length (16 octets)
      65 78 61 6d 70 6c 65 2d 70 72 6f 6f 66 2d 76 31
                    -- "example-proof-v1"
  0b                -- varuint, AttrId::SpongeMode (0x0b)
    01              -- varuint, attribute length (1 octet)
      00            -- sponge mode 0
20                  -- varuint, family payload length (32 octets)
  cf cf e3 8b 35 1f 98 88 51 1c 04 94 f9 c1 b4 7f
  c0 7d 30 b2 93 84 9b f6 33 c8 47 a1 8c 21 b8 2b
                -- the 32-octet challenge bytes the factory received
```

In this example the encoding starts off with the evidence sigil
(`0x8180c106`), the container version, the prover role, and the
site-local family and purpose base ids, each encoded canonically in the
five varuint octets `80 80 80 80 10`, followed by a seven-octet comment:
the statement names its proof system through the `algorithm-name`
attribute, `example-proof-v1`, and the scheme-suite pairing does not
apply. The `role-name` attribute carries `"published-attestation"`. The
varbytes-framed family payload echoes the 32-octet `sign-message`
challenge bytes that `create_site_local_pop` handed the site's factory;
the site's own machinery decides what a valid proof over those bytes
is, and the built-in dispatch never parses it. The attribute table
carries no key attributes and no scheme suite, the freshness fixture is
32 zero octets, and the statement is the exact input shape a site-local
deployment builds, revalidates, and ships through its own channels. A
site-local container has no built-in purpose, so the built-in
verification surface of this specification never serves it.

## [Annex](#annex)

### [Protocol and Policy](#protocol-and-policy)

A provenance log records the publication entries of a key-publishing
system. Each entry carries an evidence set: the committed facts of the
event and the proofs that make those facts verifiable. A Multiproof is
the proof part of that evidence set. Its statement binds the published
key, the subject, and the position-derived freshness digest, so
verification proves possession of the published key at the committed
position of the entry. The verifying log recomputes the freshness
digest from its own position values and rejects a proof bound to any
other position; a signature made for one entry does not speak at
another.

The purposes split the duties the evidence set carries. A
log-event-authorization evidence binds the key path to a key that already
sits in the log's key tree, and it is the event that grants a subject
the use of that path's key. A key-publication-authorization evidence is
the event that changes the key itself: it publishes the new key, and its
key binding proves that the event's author held the secret of the key
the entry stores. A log accepts whichever purposes its policy names per
key path, and the verifier containers a deployment's policy pins are
the policy surface of that acceptance.

The layering of the evidence is fixed: verification is protocol
machinery, and log containers are policy. The protocol machinery covers
the cryptographic facts and only those facts: the container rules, the
statement rules, the family rules, the freshness check, the binding
checks, and the proof payload rules. A log expresses what it accepts
and publishes through the verifier and prover containers of its
entries. A verifier container runs the protocol checks first, through
its program, then decides policy: the roles and suites a
site authorizes for publication, the contexts it accepts a publication
into, and the conditions it publishes under. The policy layer decides
about verdicts it received; it does not re-derive them, and no policy
choice inside a program turns a failed protocol check into a pass.

The programs a verification consumes are pinned in policy data rather
than written into evidence. The verifier program rides the container
payload of the verifier container, and the log's lock containers carry
their own programs; a program descriptor pins the digest of every
program the deployment accepts, and the pin check compares digests
before execution. An entry carries facts and proofs; it never carries a
program through its proofs map. This keeps the evidence
independent of the machinery: the verification behavior of a site is a
property of the policy data it commits and the software release it runs,
reviewable through the pinned digest, while the log data stays the thing
being verified.

The two-stage run closes the loop over the statement protocol. The
producer builder traces the verifier program's absorb list against the
evidence and the update record, squeezes the challenge, and emits the
proof bytes and the prover container. The prover run records the
deposit table. The verifier container's run opens the deposit table,
re-traces the same labeled
steps, and runs the binding checks and the signature verdict over its
own re-derived challenge. The executor supplied the
update record from its pending entry, so the run cannot substitute or
omit the values the checks bind against; the key a proof speaks for is
the key of the entry the run verifies. A proof of possession of a key
published elsewhere fails the key binding check, and with it the update.

The trust boundary of the update record is the caller's. The pipeline
proves that an evidence container is consistent with the update record
the caller supplied — the position values, the published key, and the
key path — and it proves nothing about whether that record is truthful
about the committed log data. A log implementation that calls the
pipeline or drives the program run owns binding the record fields to the
entry data it commits: the pending entry the event proposes, the log
state it extends, and the key tree the path modifies. This
specification defines the machinery that binds an evidence to a
record; the provenance-log specification defines the record's
commitment.

[0]: https://cryptid.tech
[1]: https://github.com/cryptidtech/provenance-specifications/
[2]: https://github.com/multiformats/multiformats
[3]: https://github.com/CommunitySpecification/1.0
[CRYPTID]: https://cryptid.tech/
[PROVSPEC]: https://github.com/cryptidtech/provenance-specifications/
[MULTIFORMATS]: https://github.com/multiformats/multiformats/
[COMMUNITYSPEC]: https://github.com/CommunitySpecification/1.0
[MULTIFORMATSREADME]: https://github.com/multiformats/unsigned-varint/blob/master/README.md
[MULTIFORMATSTABLE]: https://github.com/multiformats/multicodecs/blob/master/table.csv
[MULTIKEY]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-key.md
[MULTISIG]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-sig.md
[PROVENANCE-LOGS]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/provenance-logs.md
[MULTI-TRANSCRIPT]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-transcript.md
