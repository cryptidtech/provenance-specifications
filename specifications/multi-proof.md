# Multi-Proof Specification
**Version: 0.4.0** \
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
    3. [Proof Roles](#proof-roles)
    4. [The Uniform Verification Pipeline](#the-uniform-verification-pipeline)
    5. [The Statement Transcript](#the-statement-transcript)
    6. [Proof Families](#proof-families)
    7. [The Scheme-Suite Registry](#the-scheme-suite-registry)
    8. [Site-Local Proof Systems](#site-local-proof-systems)
    9. [The Script Components](#the-script-components)
    10. [Script Selection by Key Path](#script-selection-by-key-path)
    11. [Multi-Check Verification Scripts](#multi-check-verification-scripts)
    12. [Workspace Layout](#workspace-layout)
4. [Examples](#examples)
    1. [A Signature Authorization Multiproof](#a-signature-authorization-multiproof)
    2. [An XEdDSA X25519 Key Publication](#an-xeddsa-x25519-key-publication)
    3. [An ML-KEM MPCitH Key Publication](#an-ml-kem-mpcith-key-publication)
    4. [A Site-Local Role Multiproof](#a-site-local-role-multiproof)
5. [Annex](#annex)
    1. [The Script Component Sources](#the-script-component-sources)
    2. [The pop.wit World Package](#the-popwit-world-package)
    3. [The Vendored Host Interface](#the-vendored-host-interface)
    4. [Protocol and Policy](#protocol-and-policy)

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
proof system. The Wasm script components of this specification pair with log
unlock and lock scripts: an unlock script produces the transcript state of a
run, and the paired lock script re-traces it and returns the verdict that
authorizes the log update.

### [Current Status](#current-status)

This draft defines the `Multiproof` evidence container, the two script
containers that wrap Wasm script components, the attribute table
`0x00`-`0x11`, the protocol proof roles and the two evidence kinds they
carry, the uniform verification pipeline over a proposed update record, the
statement transcript, the freshness derivation, the scheme-suite registry of
57 rows, the codec allowlists, the three proof families (post-quantum
signatures, XEdDSA, and the MPC-in-the-head KEM family with its gate state),
the site-local extension, the four canonical script components, the
script selection by key path, the multi-check verification scripts and
their evidence check, and the scheme-suite registry classification.

This version records the following changes from the earlier outline of this
specification:

- attribute-carried roles replace the signed three-value role of the
  earlier outline; the payload role is not part of this version
- codec-driven family dispatch replaces the proof-suite discriminant
- the evidence container wire of [The Container](#the-container) replaces
  the earlier envelope shape, and the `multiproof` sigil `0xd01330` of that
  shape is retired; the container now self-identifies through the
  `multiproof-evidence` row `0xd04001`
- the two script containers — `multiproof-prover` (`0xd04000`) and
  `multiproof-verifier` (`0xd04002`) — carry the Wasm script components
  behind the old relay component, and the single relay component and its
  world are retired with the relay-era interface
- the four canonical script components are the key-publishing surface: the
  paired prover and verifier exports authorize a log update through the
  transcript handoff, the binding checks, and the signature verdict
- the uniform verification pipeline of [The Uniform Verification
  Pipeline](#the-uniform-verification-pipeline) verifies an evidence
  container of either kind over one caller-supplied update record in one
  call; the kinds it dispatches are the two raw proof-role ids
- the six position attributes (`0x0c`-`0x11`) carry an optional
  self-description of the bound position; the prover of this version stamps
  none of them
- the `ephemeral-pubkey`, `script-metadata`, and `script-hash` fields are
  not attributes of this version; the provenance-log integration defines
  them in a later release
- the update record ([The Uniform Verification Pipeline](#the-uniform-verification-pipeline))
  is caller-supplied in this version; the provenance-log integration binds
  its values to committed log data in a later release
- the MPCitH work covers the KKW18 engine and the ML-KEM-768/1024 suites
  only
- FrodoKEM, sntrup, and the X25519 hybrid KEM suites stay registered
  `GatePending` and fail closed
- Classic McEliece is excluded entirely: no registry rows, no allowlist
  membership, no obligations anywhere
- the `TranscriptMode` attribute makes the sponge mode an explicit
  statement fact
- the workspace splits the crates and the four script-component guests as
  documented in [Workspace Layout](#workspace-layout)
- the two framing absorbs of the transcript exclude the `proof-data`
  attribute — the proof-free absorb: the transcript binds the proof-free
  statement so a prover can sign the `sign-message` challenge its verifier
  derives

This version (0.4.0) records the following changes from the 0.3.0 text:

- freshness v2: the freshness domain is `wacc-pop-freshness-v2`, and the
  derivation appends two length-framed inputs after the seven position
  inputs — the log's VLAD bytes and the proposal content bytes; the output
  stays the fixed 32-octet blake3 digest, and the two inputs compose from
  the pending entry on both record surfaces with the host as the value
  owner
- the update record carries the two new fields `log_vlad` and
  `update_content`, on the native record and on the script surface's
  `update-position` record; no field has a default, and no field is ever
  blank in a fresh derivation
- the verdict rule: the native pipeline runs for every evidence a
  verification pass relies on, the paired script verdict is required in
  addition, and the two verdicts MUST agree; the pinned canonical component
  bytes carry no exemption from the native run
- the `SignStateGuard` contract carries the site's persistence duty: the
  record, rollback, export, and import surface is what a verification site
  persists across process restarts and replicas, and the consumption query
  exposes the consumed one-time state position of one consumption record
  per declared key
- the multi-check verification scripts add the `check-evidence` operation
  of `cryptid:wacc/host@2.0.0` with its fail-closed declared-slot rules,
  and one governing declaration orders the recovery-threshold and
  single-key checks of the root pattern
- the scheme-suite registry rows carry the scheme class and the one-time
  property classification
- the `es256k` codec carries the same verifier-side low-`s` bound as the
  other ECDSA codecs, so the malleability rejection is owned by this
  specification's verifier
- the XEdDSA nonce contract is stated: fresh operating-system entropy per
  signature, and a prover process that restores an image and re-signs
  violates the contract
- the canonical decode rules of [The Container](#the-container) and the
  scheme-suite registry cap assertion stay the shipped behavior of the
  0.3.0 reference implementation; this version states them as the
  normative baseline with no change
- the live `Multitranscript` type carries no public clone of a live
  sealing state; the seal/open handoff is the only state transfer between
  runs
- the MPCitH suite-layer duty is stated: a suite layer derives
  `statement_digest` from the exact statement octets it presents

### [Normative References](#normative-references)

The `varuint` and `varbytes` framings of this document are the
unsigned-varint framing of the [multiformats unsigned-varint
specification][MULTIFORMATSREADME].

The sigils and codec values of this document are entries of the
[multiformats multicodec table][MULTIFORMATSTABLE], including
`multiproof-prover 0xd04000`, `multiproof-evidence 0xd04001`,
`multiproof-verifier 0xd04002`, `multikey 0x123a`, `multisig 0x1239`, and
the proof-system and public-key codes of this document. The retired
`multiproof 0xd01330` and `wacc-script-with-pop 0xd01331` rows of that
table removed themselves from the allocation; a decoder reports them as
removed sigils and accepts no wire built on them.

The [Multi-Key Specification][MULTIKEY] defines the canonical Multi-Key
wire object the `public-key` attribute carries.

The [Multi-Sig Specification][MULTISIG] defines the canonical Multisig
wire object the proof payloads carry.

The [Provenance Logs Specification][PROVENANCE-LOGS] defines the evidence
set, the update events, and the entry semantics the record fields bind to.

The [WACC Specification][WACC] defines the WACC VM and the script-world
conventions the script components of this specification pair with.

### [Terms and Definitions](#terms-and-definitions)

**Multiproof**
: The evidence container object of this specification: a proof-system
codec, a comment, and a table of attributes that self-identifies its kind.

**Evidence kind**
: The kind of authorization an evidence container carries: the
authorization kind (raw proof-role id 0), the proof-of-possession kind
(raw proof-role id 1), or no protocol kind — a site-local role carries no
kind.

**Authorization statement**
: A statement of the authorization kind: the proof that the evidence
authorizes signing with, or operating on, the key path of a proposed
update.

**Comment**
: The descriptive string of a container; application specific.

**Attribute**
: An id/value pair of the attribute table.

**Proof role**
: The self-identifying role id of the statement. The two protocol roles
are the two evidence kinds; site-local roles are outside the kinds.

**Site-local role**
: A role id from 4294967296 (`0x100000000`) upward that carries a
site-local name.

**Proof of possession (PoP)**
: A proof that the controller of the statement's published secret key
held it at statement time.

**Statement**
: The proof-free form of the attributes a proof payload signs.

**Proof payload**
: The value of the `proof-data` attribute; the evidence a proof family
verifies.

**Proof system**
: The scheme behind a proof-system codec: a signature scheme family, the
XEdDSA scheme, the MPCitH KEM family, or a site-local system.

**Proof family**
: The group of proof codecs that share one verification rule set.

**Site-local proof system**
: A proof system outside the built-in families that publishes under the
identity codec `0x00` and names itself through the `algorithm-name`
attribute.

**Scheme suite**
: A named registry row that pairs a key codec with a proof-system codec,
roles, a proof cap, and a status.

**Gate-pending suite**
: A registered scheme suite that fails closed until a later gate release
activates it.

**Allowlist**
: A positive list of proof codecs that gates a proof role.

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

**Transcript mode**
: The sponge mode id of the active statement transcript: 0 for the Keccak
default mode, 1 for the SHAKE256 `fips` mode.

**Multitranscript**
: The absorb-challenge transcript object of the member crate
`multi-transcript`.

**Checkpoint**
: The `Multihash` a Multitranscript produces when it squeezes its state
through a requested multihash codec.

**Transcript namespace**
: The named transcript state one paired script run binds: the unlock
script seals it, and the paired lock script opens the sealed state under
the same name.

**Prover script**
: The unlock-side script component of one kind; its export consumes the
evidence and the update record and returns the sealed transcript state.

**Verifier script**
: The lock-side script component of one kind; its export opens its
paired prover's sealed state, re-traces, checks, and returns the verdict.

**Script container**
: The wire wrapper of a script component: the kind's sigil followed by
the wrapped Wasm component bytes.

**Script artifact**
: A committed script component with its role, kind, wrapped bytes, and
its pinned digests.

**Script selector**
: The key-path policy point that resolves which script bytes a
verification run instantiates.

## [Specification](#specification)

The following diagram shows the overall structure of a Multi-Proof. A
Multi-Proof is identified by the `0xd04001` sigil followed by a
proof-system codec, a comment, and a variable number of statement
attributes. The Multi-Proof evidence sigil is encoded as a varuint
`0x8180c106`.

```
multi-proof
evidence
sigil                      statement comment
|                         /
v                        v
0x8180c106 <varuint> <varbytes> <attributes>
               ^                     ^
               |                     |
      proof-system codec     statement attributes


<comment> ::= <varbytes>

                        variable number of attributes
                                      |
                            ______________________
                           /                      \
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

The proof-system codec names the proof family that produced the proof
payload. The identity code `0x00` marks a site-local proof system. The
container shape follows the Multi-Key container, so a tool that does not
support the statement's proof family can still parse the header and skip
over the attribute table without support for the payload.

The container self-identifies the authorization it carries through the
`proof-role` attribute: the raw ids 0 and 1 are the two evidence kinds of
this specification — the authorization kind and the proof-of-possession
kind — and the kind is what the verification pipeline and every script
export dispatch on.

### [The Container](#the-container)

A Multi-Proof encodes as the following construction:

```
<multiproof evidence> ::= 0xd04001 <varuint proof-system codec>
                          <varbytes comment> <varuint attribute count>
                          N(<varuint attribute code>, <varbytes attribute value>)

<varbytes> ::= <varuint> N(OCTET)
```

The encoding is canonical. An encoder MUST sort the attribute pairs
ascending by attribute code before emission; the emitted bytes then are
the canonical form, and two encodings of one Multi-Proof are equal only
when they are byte-for-byte equal.

A canonical decoder MUST enforce all of the following and MUST reject
any input that violates one of them:

- the first varuint value is the evidence sigil `0x8180c106`
  (`MissingSigil` otherwise); the retired relay-era rows
  `0xd01330` and `0xd01331` reject as removed sigils;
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
- the total decoded size stays at or below 16 MiB (`MAX_DECODED_SIZE`);
  the consumed size check per attribute runs before the decoder reads
  the next attribute (`InputTooLarge` otherwise);
- the decoded object satisfies the full statement validation of this
  document: the attribute rules of [Attributes](#attributes), the proof
  role rules of [Proof Roles](#proof-roles), the transcript-mode
  requirement of [The Statement Transcript](#the-statement-transcript),
  and the scheme-suite pairing requirement of [The Scheme-Suite
  Registry](#the-scheme-suite-registry).

Canonical decode accepts a site-local statement: the statement rules of
[Proof Roles](#proof-roles) hold for it. The two evidence kinds are the
protocol values of the `proof-role` attribute, and every kind-consuming
surface — the verification pipeline, the codec allowlists, and each
script export — rejects a container whose attribute carries no protocol
kind (`UnknownKind`). The pipeline consult of
[The Uniform Verification Pipeline](#the-uniform-verification-pipeline)
is the gate that resolves the kind.

The decoder follows the streaming contract of the traits it implements:
it decodes the sigil, the codec, the comment, and the attribute table,
returns the decoded object, and hands back the input slice that follows
the table; the convenience conversion that takes a byte slice decodes
that prefix and discards the remainder. A caller that requires the
container to span the whole input checks the remaining slice itself.

The `Null` placeholder value is the one object exempt from the rules
above: the container with the evidence sigil, the identity proof-system
codec, an empty comment, and zero attributes is the `Null` value, its
canonical encoding is the seven octets `81 80 c1 06 00 00 00`, and the
`Null` value skips statement validation. An input whose first varuint is
not a sigil the implementation knows encodes no object and rejects
(`MissingSigil`).

The decode rules above, and the cap-status assertion of [The
Scheme-Suite Registry](#the-scheme-suite-registry), are the shipped
behavior of the 0.3.0 reference implementation: a 0.3.0 decoder already
rejects every input a rule here rejects. This version states them as the
normative baseline, and 0.4.0 carries no decode-rule change.

A log stores the script components of [The Script
Components](#the-script-components) in script containers behind their
own sigils. The script containers carry no attribute table and no length
framing: the wrapped component extends to the end of the input.

```
<prover-script>   ::= 0xd04000 <wasm component bytes>
<verifier-script> ::= 0xd04002 <wasm component bytes>
```

The script containers validate the sigil and the framing only. A
container whose sigil names the other container kind rejects
(`UnknownSigil(Codec)`), and the identity of the wrapped component is
the caller's pin check against the artifact's digest, not a property of
the container.

### [Attributes](#attributes)

The attribute table carries the statement. Attribute codes are
single-octet values from `0x00` to `0x11`, and an unknown attribute code
rejects at decode (`InvalidAttributeValue`). Attribute values are
varbytes-encoded; where an attribute carries a varuint value, the value
octets are the varuint encoding of that value. The attribute definitions
are:

**ProofData (0x00)**
: The value is the proof payload: the bytes the statement's proof family
verifies. The attribute is mandatory in every statement and its value is
non-empty. The proof payload is subject to the per-suite proof cap of
[The Scheme-Suite Registry](#the-scheme-suite-registry) (`ProofTooLarge`
when the cap is exceeded).

**ProofRole (0x01)**
: The value is the varuint wire id of the statement's proof role. The
attribute is mandatory in every statement, and the value octets MUST be
the canonical (minimal-length) varuint encoding of the role id. The
value also self-identifies the container's evidence kind; the kind rules
are in [Proof Roles](#proof-roles).

**RoleName (0x02)**
: The value is UTF-8 text: the name of a site-local role. The attribute
is required with a site-local role and is forbidden on the protocol
roles. The value is non-empty and at most 64 octets (`ROLE_NAME_MAX`).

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
digest of [The Statement Transcript](#the-statement-transcript).

**SchemeSuite (0x09)**
: The value is ASCII octets: the suite string of a registered scheme
suite of [The Scheme-Suite Registry](#the-scheme-suite-registry). The
value is non-empty, lowercase, and at most 64 octets
(`SCHEME_SUITE_MAX`).

**AlgorithmName (0x0a)**
: The value is UTF-8 text: the name of the site-local proof system. The
attribute is required when the proof-system codec is the identity code
`0x00` ([Site-Local Proof Systems](#site-local-proof-systems)). Its
emptiness and length stay unbounded beyond UTF-8 validity. A statement
of any other codec carries its proof system through the scheme suite
instead, and the statement validation of that codec checks the suite,
not the name.

**TranscriptMode (0x0b)**
: The value is a varuint transcript-mode id: 0 the Keccak default mode,
1 the SHAKE256 `fips` mode. The attribute is mandatory in every
statement, and the value octets MUST be the canonical varuint of the
active mode of the verifying implementation (`TranscriptModeMismatch`
otherwise).

**SeqNo (0x0c)**
: The value is a varuint: the sequence number of the pending entry the
statement binds. Optional self-description; see the position attributes
below.

**PrevCid (0x0d)**
: The value is the canonical binary encoding of the entry's predecessor
CID. Optional self-description.

**LipmaaCid (0x0e)**
: The value is the canonical binary encoding of the entry's lipmaa link
CID. Optional self-description.

**GenesisCid (0x0f)**
: The value is the canonical binary encoding of the log's genesis entry
CID. Optional self-description.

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

### [Proof Roles](#proof-roles)

Every statement carries its role in the `proof-role` attribute, and the
role decides which attributes a statement MUST carry. The protocol
defines two roles:

- `authorization` — wire id 0; the statement authorizes signing with the
  published key: it binds the key path of the proposed update event.
- `key-publication` — wire id 1; the statement publishes the key.

Wire ids 2 through 4294967295 are reserved and reject
(`ReservedRole`). Wire ids from 4294967296 (`0x100000000`; the varuint
octets `80 80 80 80 10`) upward are site-local roles of [Site-Local
Proof Systems](#site-local-proof-systems), and a site-local role MUST
carry its name in the `role-name` attribute (`MissingRoleName`
otherwise).

The roles of a container are also its evidence kind. The two protocol
roles are the two protocol kinds: raw id 0 is the authorization kind and
raw id 1 is the proof-of-possession kind. A site-local role carries no
kind: the kind is the property the verification pipeline and every
script export dispatch on, and a container whose `proof-role` attribute
names no protocol kind has no kind-consuming surface — every consult
rejects it (`UnknownKind`). The raw ids of the protocol kinds keep the
meaning of the attributes: an authorization statement (kind 0) binds
nothing of a published key, and a proof-of-possession statement (kind 1)
binds the published key and its position.

A valid statement MUST carry `proof-data`, `proof-role`, and
`transcript-mode`. On top of that, each role adds:

| Proof role | Additional mandatory attributes |
|------------|---------------------------------|
| authorization (0) | freshness |
| key-publication (1) | key-algorithm, public-key, context, freshness |
| site-local | role-name |

A non-identity statement resolves its proof system through the
`scheme-suite` attribute; an identity statement names it through the
`algorithm-name` attribute. An implementation checks the mandatory
attributes when it builds a statement and again at canonical decode.

### [The Uniform Verification Pipeline](#the-uniform-verification-pipeline)

The verification of an evidence container over a proposed log-update
event is one pipeline. The native entry (the `verify_evidence` call of
the reference implementation) verifies an evidence of either kind over
one `UpdateContext` — the update record — in one call, and the script
exports of [The Script Components](#the-script-components) run the same
steps through the host operations of the script surface.

The update record carries the position values of the event's pending
entry and the claims the event makes:

- `subject` — the identity octets of the subject that authored the
  event; the record reads it as the actor claim;
- `seqno` — the sequence number of the pending entry;
- `prev_cid` — the canonical binary encoding of the pending entry's
  predecessor CID;
- `lipmaa_cid` — the canonical binary encoding of the pending entry's
  lipmaa link CID;
- `log_genesis_cid` — the canonical binary encoding of the log's
  genesis-entry CID;
- `entry_version` — the entry version;
- `protocol_version` — the protocol version;
- `published_key` — the canonical Multi-Key wire bytes of the key the
  event publishes;
- `published_path` — the key path the event modifies;
- `log_vlad` — the canonical byte form of the log's VLAD identifier;
- `update_content` — the proposal content bytes of the pending entry: the
  canonical encoding of the entry's `ops`, `locks`, and `unlock` regions
  in the entry's binary layout order, as the Provenance Logs
  Specification defines the proposal content.

No record field has a default: the composing caller supplies every field
from the pending entry, and a blank or absent value rejects. The two
fields `log_vlad` and `update_content` ride both record surfaces — the
native record and the script surface's `update-position` record — and
the host that drives a script run owns their values: it supplies both
from its own composed record, and a script-supplied record whose two
values differ from the host's composed record rejects.

The position view of the record (`.position()`) is the `PositionContext`
of [The Statement Transcript](#the-statement-transcript): the freshness
derivation consumes the seven position values and then the record's
`log_vlad` and `update_content` as the two appended length-framed
inputs, and the record's published key and path are the binding claims. A genesis position
supplies the null CID's canonical encoding for the genesis field, and a
position off the lipmaa chain supplies it for the lipmaa field; the
canonical encoding of that null CID targets the identity codec.

An implementation verifies an evidence container over a record in the
following order; a failing step rejects:

1. the kind resolution and the statement rules of this document — a
   canonical decode already re-ran the rules, and the pipeline resolves
   the evidence kind from the `proof-role` attribute;
2. the codec allowlist consult of the self-identified kind, through
   `authorize_kind(kind, codec)`: the scheme-suite registry of [The
   Scheme-Suite Registry](#the-scheme-suite-registry) decides which
   codecs each kind accepts;
3. the freshness check against the pending entry's position values, per
   [The Statement Transcript](#the-statement-transcript);
4. the path binding check, `check_path(evidence, record)`;
5. the key binding check, `check_key(evidence, record)`;
6. the signature check: the `sign-message` challenge derives over the
   evidence transcript (`sign_message_challenge`), and the proof payload
   verifies for it under its family's rules (`verify_proof`).

A verification run adds a seventh step, the policy check: the runtime's
script selection resolves which script bytes, if any, drive the run for
the event's key path — the caller's policy of [Script Selection by Key
Path](#script-selection-by-key-path). The run resolves the descriptor
for the key path before any script instantiates, and the six steps above
are the mechanism that run drives; the one-call entry itself carries no
policy step, and the verdict rule of [The Script
Components](#the-script-components) governs every run beside it.

**The path binding check**

The path binding check binds the evidence to the key path the event
modifies, and it applies to both kinds:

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
key-publication kind, so a key publication binds its path here. An
authorization statement carries its path the same way when it carries
one.

**The key binding check**

The key binding check binds the evidence to the key the event
publishes, and it applies per kind:

- the authorization kind carries no published-key binding: it passes;
- the proof-of-possession kind MUST carry a `public-key` attribute that
  equals the record's published key byte for byte
  (`KeyBindingMismatch` otherwise), and its `key-algorithm` attribute
  MUST name the published key's codec (`KeyAlgorithmMismatch`
  otherwise);
- a published key the implementation cannot parse rejects
  (`InvalidPublishedKey`), and a mandatory attribute the statement
  misses rejects (`MissingAttribute`).

### [The Statement Transcript](#the-statement-transcript)

The statement transcript is a Merlin-style absorb-challenge transcript.
The `Multitranscript` object of the `multi-transcript` member crate
initializes from a domain, absorbs labeled data, and squeezes the
verifier's challenges:

- `Multitranscript::new(domain)` initializes the state from a domain
  label.
- `append_label(label, data)` absorbs data under a label.
- `challenge_bytes(label, out)` re-absorbs the label, then squeezes
  `out.len()` octets of challenge.
- `checkpoint(codec)` squeezes the state through the requested multihash
  codec and returns the resulting `Multihash` — the checkpoint.

The transcript is a runtime object: it is not byte-compatible with the
`merlin::Transcript` crate, and serialized transcript state is not a
wire object of this specification. The live transcript type exposes no
public clone of a live sealing state: the only state transfer between
runs is the seal/open handoff, and the sealed state is the one copyable
form of a transcript.

An implementation verifies a statement with a transcript that starts
from the domain `b"wacc-pop"` at protocol version 1 and then absorbs
fourteen labeled values in exactly the following order:

1. `protocol` — the protocol label;
2. `version` — the varuint encoding of the protocol version, 1;
3. `transcript-mode` — the varuint encoding of the active transcript
   mode id;
4. `proof-codec` — the varuint octets of the proof-system codec;
5. `proof-role` — the `proof-role` attribute value octets;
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
remaining attributes in ascending code order. The framing excludes the
`proof-data` attribute.

The canonical statement framing is the proof-free container wire: the
evidence sigil, the proof-system codec, the varbytes comment, the
varuint attribute count without the `proof-data` attribute, and the same
proof-free attribute pairs — the wire form of the statement without its
proof payload.

No absorbed step carries the proof payload. The transcript binds the
proof-free statement — the protocol domain and version, the
proof-system codec, the proof role, the key algorithm, the public key,
the subject, the key purpose, the context, the freshness, the scheme
suite, and the attribute remainder — and the proof payload binds at
verification through the canonical re-encode rule of the proof families.
The consequence: a prover derives the `sign-message` challenge from a
placeholder statement — a statement with a one-byte proof payload — and
a verifier derives the identical challenge from the completed
statement. One challenge, one absorb history. Every challenge is
verifier-derived, and the API accepts no prover-supplied challenge
anywhere; the verifier squeezes the challenge out of the completed
absorb history before it checks the payload.

The `transcript-mode` attribute MUST equal the active sponge mode of the
verifying implementation; the check runs before any challenge
derivation (`TranscriptModeMismatch` otherwise). A proof made in one
mode verifies only in that mode.

The transcript of a script run is a named transcript namespace; the
seal and open handoff of [The Script
Components](#the-script-components) transfers the prover's final
absorbed state to the paired verifier script, and the lock script
re-traces the same fourteen steps to reach the same challenge.

The update record supplies the log-position values through its position
view: the genesis CID of the log (`log_genesis_cid`), the CID of the
previous entry (`prev_cid`), the sequence number of the entry (`seqno`),
the CID of the entry's lipmaa entry (`lipmaa_cid`), the entry version
(`entry_version`), the protocol version (`protocol_version`), and the
subject octets (`subject`). The freshness digest is the blake3 digest —
always blake3, in every configuration, at its fixed 32-octet output —
over an unkeyed hash input that begins with the domain octets
`b"wacc-pop-freshness-v2"` and then carries, in order: the varbytes
framing of the canonical CID encoding of the genesis CID, the varbytes
framing of the canonical CID encoding of the previous CID, the varuint
of the sequence number, the varbytes framing of the canonical CID
encoding of the lipmaa CID, the varuint of the entry version, the
varuint of the protocol version, the varbytes framing of the subject
octets, the varbytes framing of the record's `log_vlad` bytes, and the
varbytes framing of the record's `update_content` bytes. A varbytes
framing introduces the field by the varuint of its length; the sequence,
entry-version, and protocol-version fields are bare varuints, and no
value introduces a separator. A genesis position supplies the null CID
for the genesis CID field, and a position off the lipmaa chain supplies
the null CID for the lipmaa CID field; an empty `ops` region encodes its
empty region, so the genesis entry derives its content frame like any
other entry.

The two appended inputs are version 2 of the derivation, and the
`wacc-pop-freshness-v1` domain of the 0.3.0 release derives no digest in
this version. The composing host derives `log_vlad` and `update_content`
from the pending entry, per the Provenance Logs Specification
[PROVENANCE-LOGS]: the log's VLAD canonical bytes and the proposal
content — the canonical encoding of the entry's `ops`, `locks`, and
`unlock` regions in the entry's binary layout order, with the proofs map
excluded. The two inputs enter both record surfaces, the native record
and the script surface's `update-position` record, and the host owns
their values: a script-supplied record whose `log_vlad` or
`update_content` differs from the host's own composed record rejects
before any check runs.

The freshness check (`check_freshness`) requires the statement's
freshness attribute to equal the derived digest exactly
(`FreshnessMismatch` otherwise). This specification defines the
derivation; the caller supplies the values through the update record,
and the provenance-log integration binds the record to committed log
data.

### [Proof Families](#proof-families)

The proof-system codec selects the proof family. The built-in dispatch
covers 40 proof codecs: 33 post-quantum signature codecs, 6 classic
signature codecs, and the XEdDSA codec. A codec outside the built-in
list dispatches to caller-registered view factories; a codec with no
built-in view and no registered factory reports
`UnsupportedProofCodec`. A built-in view is never overridden by a
registered factory.

The family rules below apply at the sixth step of [The Uniform
Verification Pipeline](#the-uniform-verification-pipeline), after the
kind, allowlist, freshness, path, and key checks pass. The statement
rules of this document run when the statement is built and again at
canonical decode.

**The signature families**

The proof payload of a signature statement is one
[Multi-Sig][MULTISIG] object of the statement's own signing codec: the
multisig sigil `0x1239` (varuint `0xb924`), the signing codec, the
Multisig message, the Multisig attribute table, and the signature as the
value of the `SigData (0x00)` attribute. The signing codec MUST equal
the statement's proof-system codec (`CodecMismatch` otherwise). A
decoded proof payload MUST re-encode canonically to exactly the
`proof-data` attribute bytes, so an alternative framing or trailing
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
differ in `R‖s` while the challenge stays identical: the transcript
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

The XEdDSA verifier specializes the statement transcript: after the
fourteen base statement steps it absorbs `montgomery-public-key` — the
published X25519 coordinate — and then `edwards-public-key` — the
compressed Edwards form with the sign bit forced to zero — and only
then squeezes the `sign-message` challenge.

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
with: the 32-octet Fiat-Shamir seed (`fs_seed`), derived from the
statement transcript through a challenge squeeze under the label
`b"mpcith-seed"`, and the 32-octet statement digest
(`statement_digest`). The proof suite owns the coupling of the
statement digest to the statement octets; the engine cannot check that
coupling alone. The duty of a suite layer that drives the engine: the
layer derives `statement_digest` from the exact statement octets it
presents to the engine, byte for byte, so a proof made over the layer's
transcript verifies only against the statement octets the layer
presented. A layer that presents one statement and computes the digest
over another breaks the coupling, and no rule of the engine recovers
it.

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
authorization kind outside `compat`, and `NonPqKeyPublication(codec)`,
for a codec a build serves on no kind. The consults are the second
pipeline step.

### [The Scheme-Suite Registry](#the-scheme-suite-registry)

The scheme-suite registry is a table of 57 rows. Each row pairs a suite
string with the key codec, the proof-system codec, the roles the suite
serves, the per-suite proof cap, and the status. Three accessors
resolve a row: by exact suite name (`suite_for_name`), by key codec
(`suite_for_key_codec`), and by proof-system codec
(`suite_for_proof_codec`).

Statement validation and the prover resolve the suite first. An unknown
suite string, and a suite that is registered but not active
(gate-pending), both report `UnsupportedSuite`; a proof payload above
the row's per-suite cap reports `ProofTooLarge`. The roles of a row are
the roles the suite serves, and "all roles" means both protocol roles —
the authorization kind and the key-publication kind.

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
classification feeds the check positions of a governing declaration and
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
- Fn-DSA (2 suites): `fn-dsa-512-v1`, `fn-dsa-1024-v1` — 256 KiB cap,
  all roles.
- Lamport-Merkle (11 suites): `lamport-merkle-sha3-512-v1`,
  `lamport-merkle-sha3-384-v1`, `lamport-merkle-sha3-256-v1`,
  `lamport-merkle-sha2-512-v1`, `lamport-merkle-sha2-384-v1`,
  `lamport-merkle-sha2-256-v1`, `lamport-merkle-blake2b-512-v1`,
  `lamport-merkle-blake2s-256-v1`, `lamport-merkle-blake3-256-v1`,
  `lamport-merkle-shake-128-v1`, `lamport-merkle-shake-256-v1` —
  256 KiB cap, all roles.
- Classic signatures (6 suites): `eddsa-msig-v1`, `es256k-msig-v1`,
  `es256-msig-v1`, `es384-msig-v1`, `es521-msig-v1`, `rs256-msig-v1` —
  4 KiB cap; key publication in every build, authorization under the
  `compat` feature.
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

A site-local proof system publishes statements under the identity
proof-system codec, `0x00`. Several site-local systems can share the
identity codec, so the system names itself through the `algorithm-name`
attribute, and a site-local role additionally carries its name through
the `role-name` attribute. Built-in verification never accepts the
identity codec (`UnsupportedProofCodec`): it fails closed.

A site-local statement carries no protocol evidence kind. Every
kind-consuming surface — the pipeline consult, the allowlists, and each
script export — rejects the site-local role (`UnknownKind`), so a
site-local statement stays out of the script surface of this
specification: the site drives it through its own machinery.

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

- `AttrView` reads the proof role, the key algorithm, the scheme suite,
  the subject, the key purpose, the context, the freshness, raw
  attribute values, and the attribute count.
- `DataView` reads the proof payload and the public key as a decoded
  Multi-Key object.
- `StatementView` mutates a statement into a new value — a different
  role, a different context, a set attribute, a removed attribute — and
  the mutated statement revalidates the full rule set. A mutated
  statement is evidence-neutral until a prover signs it again.

### [The Script Components](#the-script-components)

The four canonical script components are the committed artifacts of the
script policy layer. Each component carries no cryptography of its own:
it imports the host operations of `cryptid:wacc/host@2.0.0` and drives
the pipeline's steps itself. The kind is in the export name, and each
export rejects evidence of another kind:

| Component | Role | Kind | Export |
|-----------|------|------|--------|
| `for-great-justice` | prover | authorization | `for-great-justice` |
| `move-every-zig` | verifier | authorization | `move-every-zig` |
| `all-your-base` | prover | proof-of-possession | `all-your-base` |
| `are-belong-to-us` | verifier | proof-of-possession | `are-belong-to-us` |

The WIT package `cryptid:multiproof@2.0.0` (file `wit/pop.wit`) defines
the four worlds — `multiproof-auth-prover`, `multiproof-auth-verifier`,
`multiproof-pop-prover`, and `multiproof-pop-verifier`. Each world
imports the one vendored host interface `cryptid:wacc/host@2.0.0` of
`wit/deps/wacc.wit` and exports exactly one function, and the world of
an export is the only surface a script component exposes. The native
prover and verifier APIs stay out of the surface: secret keys never
cross the script boundary. The host backend of the interface is the
script context of the reference implementation's host module, so a host
drives every operation natively over the same pipeline steps the
verifier runs.

**The paired script run**

One kind's prover and verifier scripts run as a pair, and the pair is
the mechanism a log runs at a key path: the unlock flow produces the
transcript state, and the lock flow verifies and rejects.

- The prover export (unlock) receives the evidence container and the
  update record. It gates the evidence's kind through the host decode —
  an evidence of another kind rejects before any state is touched —
  runs the host's statement gate over the record, initializes the run's
  transcript namespace, appends the evidence's labeled steps one host
  call per step in the host's reported order, and seals the namespace.
  The export returns the sealed transcript state, the prover-state.
- The verifier export (lock) receives the evidence, the same update
  record, and the paired prover's prover-state. It gates the kind
  through the host decode, opens the sealed state into the run's
  namespace — the host rejects a sealed state that does not pair with
  the namespace — re-traces the evidence's labeled steps one host call
  per step, squeezes the `sign-message` challenge from its own
  re-traced state, and runs the binding checks: the freshness check,
  the path check, and the key check of [The Uniform Verification
  Pipeline](#the-uniform-verification-pipeline). The last check
  verifies the evidence's signature over the derived challenge through
  the host's `check-sig`, which cross-checks the challenge against the
  namespace's last squeeze; the host result is the export verdict.
- One paired run binds one transcript namespace, and the prover and
  lock scripts of one pair pass the same namespace name to the host.
  The lock scripts of this specification perform no separate statement
  gate: the open of the sealed prover state is the run precondition,
  the host binds the challenge to the re-traced namespace, and the
  signature check closes the loop over the pipeline's remaining steps.

**The verdict rule**

A verification pass runs the native pipeline over every evidence the
pass relies on: the six steps of [The Uniform Verification
Pipeline](#the-uniform-verification-pipeline) run natively for each
evidence, whether or not the pass drives a script. The paired script
verdict is required in addition, not instead: an evidence whose
verification uses a script run carries two verdicts — the native
pipeline's verdict and the lock script export's `verify-result` — and
the two MUST agree for the pass to rely on the evidence; a disagreement
rejects. The pinned canonical component bytes carry no exemption from
the native run: the pinned bytes are the bytes the paired run drives
through the script surface, and the native pipeline over the same
evidence runs beside them. A key-publishing authorization stands on two
agreeing verdicts, on the evidence-set gate of the Provenance Logs
Specification, and never on a script verdict alone.

**The host surface**

The v2 host interface of the script surface carries four operation
groups next to the eight vendored WACC VM operations of the [WACC
Specification][WACC]:

- the five named transcript operations — `transcript-init`,
  `transcript-append`, `transcript-challenge`, `transcript-seal`, and
  `transcript-open` — the named Merlin namespaces whose sequence guard
  enforces the canonical labels and their order of [The Statement
  Transcript](#the-statement-transcript), and whose seal/open pair is
  the state handoff of the paired run;
- the eight evidence operations — `evidence-decode`,
  `evidence-validate`, `evidence-step-values`,
  `evidence-check-freshness`, `evidence-check-path`,
  `evidence-check-key`, `check-sig`, and `check-evidence` — the
  container, gate, tracing, binding, and declared-slot operations the
  pipeline steps and the declaration checks map onto;
- the three registry operations — `pq-only-codecs`, `kem-pop-codecs`,
  and `scheme-suite-registry` — the codec lists and suite rows of [The
  Scheme-Suite Registry](#the-scheme-suite-registry);
- the script-visible types: the `proof-role` variant (the decode
  result, with site-local raw ids), the `verify-result` variant, the
  `update-position` record of the update record's eleven fields, and the
  `transcript-step` record of one labeled absorb.

The host enforces the caps of its own state: script-absorb and
script-challenge caps per run, a transcript-name cap, a log cap, and a
check-failure cap past which every check fails. Every operation that
checks fails closed with a short ASCII reason, and a failed absorb
absorbs nothing.

**The committed artifacts**

The guest is a `no_std` component for `wasm32-wasip2` with no
dependencies beyond `wit-bindgen` and `dlmalloc`; the component canonical
ABI allocates host-to-guest return buffers through a `cabi_realloc`
core export the guest supplies over its global allocator. The guest
sources live in `components/<name>/`, one Cargo project each outside
the workspace membership. The committed bytes at `components/<name>.wasm`
are immutable content: a byte change takes a crate release and a pass
of `make check`, which rebuilds every guest — through the guest
manifests and their `wit/pop.wit` copies — and byte-compares the
rebuilt components against the committed bytes. The bytes sit outside
the guest package directories, because cargo packages only the files
of a parent package that live outside sub-package directories.

| Component                           | Octets | Magic                     |
|-------------------------------------|--------|---------------------------|
| `components/for-great-justice.wasm` |  24969 | `00 61 73 6d 0d 00 01 00` |
| `components/move-every-zig.wasm`    |  26497 | `00 61 73 6d 0d 00 01 00` |
| `components/all-your-base.wasm`     |  24763 | `00 61 73 6d 0d 00 01 00` |
| `components/are-belong-to-us.wasm`  |  26564 | `00 61 73 6d 0d 00 01 00` |

The magic is the Wasm magic `\0asm` followed by the component version
octets `0d 00 01 00`. The crate's build script computes the blake3-256
and the SHA2-256 digest of every committed artifact and pins them as
constants exported by the crate:

- `FOR_GREAT_JUSTICE_WASM` — the committed bytes;
- `FOR_GREAT_JUSTICE_BLAKE3` —
  `47bddded457f074763b88631276220d095c08fb00b823d272a420e57f84f4eb8`;
- `FOR_GREAT_JUSTICE_SHA2_256` —
  `d86d6aa50732a47a9d80f9a752892a501aa7cc9fff8044c067d2d6f6d26e591f`;
- `FOR_GREAT_JUSTICE_HASH` — the active pin: the blake3 value in the
  default build and the SHA2-256 value under the `fips` feature;
- `MOVE_EVERY_ZIG_WASM` — the committed bytes;
- `MOVE_EVERY_ZIG_BLAKE3` —
  `f22fe9837b43c8949406fb230198d16f566d849761598bc5d4cefb980e5690ff`;
- `MOVE_EVERY_ZIG_SHA2_256` —
  `ebd9dbcc1c693c4e95b223fed42f6a66e7d7f03ecef882ce5fbd65560217403a`;
- `MOVE_EVERY_ZIG_HASH` — the active pin, selected the same way;
- `ALL_YOUR_BASE_WASM` — the committed bytes;
- `ALL_YOUR_BASE_BLAKE3` —
  `a287429e1c8d8e0f4529f72f8087168b66ac8b0f43ad99638b1121bd372ecfdf`;
- `ALL_YOUR_BASE_SHA2_256` —
  `83ea26d973fb2dd9604cf578aa24b1f3ace2a0bec0dc8360d435035fe00641fd`;
- `ALL_YOUR_BASE_HASH` — the active pin, selected the same way;
- `ARE_BELONG_TO_US_WASM` — the committed bytes;
- `ARE_BELONG_TO_US_BLAKE3` —
  `f6dc55ae579e9729d0b63a18c3140ac7aca35020e792f85515cb3c456bbcd99e`;
- `ARE_BELONG_TO_US_SHA2_256` —
  `0b8b726a9c46a10a24da9f1143e869fa650874ca1681585cf415fc6afe459167`;
- `ARE_BELONG_TO_US_HASH` — the active pin, selected the same way.

Both companion constants stay exported in every configuration.

A verifying implementation MUST compute the digest of the component
bytes it is about to instantiate and MUST compare the digest against
the active pin constant before instantiation, so a component that the
verifier does not publish cannot enter its verification path. The
typed artifact handles pair each committed artifact with its script
role and evidence kind (`ScriptArtifact`), and the script containers
of [The Container](#the-container) wrap the artifact bytes for log
storage — with the sigil and the framing as their only validation, and
the pin check as the caller's identity check.

### [Script Selection by Key Path](#script-selection-by-key-path)

Which script runs for a key path is the caller's policy. The policy
surface is small:

- `ScriptDescriptor` is the pair of Wasm component bytes and the digest
  the bytes must hash to before instantiation.
- `ScriptSelector` is the policy point: `select(key_path)` returns the
  descriptor of the script the key path's verification runs, or `None`
  when the policy selects nothing.
- `PrefixPolicy` holds the delegated entries, keyed by key-path prefix:
  an added entry whose prefix is the longest match of the consulted key
  path selects, and an earlier entry wins an equal-length tie. A key
  path no entry prefixes selects nothing.

A verification run resolves the descriptor for the event's key path
before any script instantiates. The intended wiring: a previous update
event writes the delegated entries, keyed by key-path prefix, and the
host consults the selector when it picks the verifier script for a key
path; the key-value wiring of the log that stores the entries sits
outside this specification. A consult that selects nothing falls back
to the caller's default — typically the canonical pinned script
artifacts. The fallback still verifies through the verdict rule of
[The Script Components](#the-script-components): the native pipeline
runs for the evidence, the paired script run over the default
descriptor runs beside it, and the two verdicts MUST agree. There is no
native-only shortcut that skips the script run, and a pinned descriptor
is not an exemption from the native run. An equal-length tie between
selected prefixes is a selection-rule tie between descriptors; it never
orders competing proposed entries.

### [Multi-Check Verification Scripts](#multi-check-verification-scripts)

A lock script of the provenance log runs zero or more evidence checks
beside the checks of the run. An evidence check is the
`check-evidence` operation of `cryptid:wacc/host@2.0.0`
([The Vendored Host Interface](#the-vendored-host-interface)), and the
check runs against the declaration of the script that calls it. The
declaration is an ordered coverage contract: it names the evidence slots
the script accepts, and each slot names the evidence kinds and codec
classes the slot admits. The declaration can only reject, and it never
admits: an evidence blob inside a declared slot verifies through the
native pipeline and the verdict rule of
[The Script Components](#the-script-components), and the declaration
alone never makes unverified evidence pass.

The `check-evidence` semantics fail closed:

- a declared slot whose entry carries the evidence blob verifies through
  the pipeline, and a false verdict consumes one from the run's check
  count.
- a declared slot whose entry carries no blob is a failed check, and it
  consumes one from the run's check count.
- an undeclared slot fails closed: the check reports failure, and it
  consumes no count.

The verdict value of the run carries the consumed check count, and the
count is the declared check position that the winner rules of the
[Provenance Logs Specification][PROVENANCE-LOGS] compare.

The root pattern of the [Provenance Logs
Specification][PROVENANCE-LOGS] orders the declaration of the governing
script at the root key path: the recovery-threshold evidence check at
check position 0, the single-key authorization evidence check at check
position 1, and further checks at later positions. Every governing
declaration uses one-time codec classes only: each slot it declares
admits codecs that the scheme-suite registry classifies `one-time`
([The Scheme-Suite Registry](#the-scheme-suite-registry)), so the
evidence the slot verifies consumes a one-time state position.

### [Workspace Layout](#workspace-layout)

The implementation is a Cargo workspace of three member crates and four
excluded guest packages:

- `multi-proof` — the root crate: the container, the attribute table,
  the proof roles and kinds, the scheme-suite registry, the codec
  allowlists, the views, the statement builder, the statement
  transcript integration, the uniform pipeline, the update record, the
  script containers and pinned artifacts, the script host, and the
  key-path policy — the framing and the policy machinery.
- `multi-transcript` — the `Multitranscript` object, the sponge modes
  (`TranscriptMode`), and the multihash checkpoints — no framing, no
  policy.
- `multi-mpcith` — the KKW18 engine, the GGM seed tree, the circuit
  trait, and the ML-KEM-768 and ML-KEM-1024 circuits — no framing, no
  policy.
- `for-great-justice`, `move-every-zig`, `all-your-base`, and
  `are-belong-to-us` — the four script-component guests at
  `components/<name>/`, excluded from workspace membership, built for
  `wasm32-wasip2`.

All crates carry edition 2024, `rust-version = "1.99"`, and the
Apache-2.0 license; the three workspace crates add strict lint gates.

The root crate exposes five Cargo features:

- `serde` (default) — the dual serialization adapter, keyed on the
  serializer: human-readable formats carry named fields, and binary
  formats carry the canonical wire bytes;
- `mpcith` (default) — the MPCitH engine through `multi-mpcith`;
- `fips` (off) — the SHA2-256 script pin hashes and the SHAKE256
  transcript duplex replace the blake3 and Keccak-f1600 defaults;
- `compat` (off) — the six classic signature codecs join the
  authorization allowlist;
- `slow-tests` (off) — the long-running test suite switch of the
  implementation.

The `fips` feature is scoped: it switches the script pin hashes and the
transcript sponge only. The freshness digest and the engine commitment
hashing stay blake3 under their domain tags in every configuration; the
engine commitment hashing stays outside the `fips` scope of this
version.

## [Examples](#examples)

The listings of this section reproduce from a run of the reference
prover at version 0.3.0. Where the listing elides opaque octets —
signature and public-key key-data octets — the framing octets are
complete and the elided ranges are exactly the lengths the varuint
length prefixes count. The freshness digest octets of the listings
derive under the 0.3.0 domain `wacc-pop-freshness-v1` over the seven
position inputs of the fixtures; the freshness derivation of this
version is v2 with the two appended record inputs, so a regeneration
over the same fixtures yields different digest octets while every
framing rule stays the same.

### [A Signature Authorization Multiproof](#a-signature-authorization-multiproof)

This example shows an authorization statement in the `ml-dsa-65-v1`
suite. The generation inputs are: an ML-DSA-65 (FIPS 204) key pair whose
public key carries the `ml-dsa-65-pub` (`0x1212`) codec, generated from
the all-`0x07` seed of the reference prover's fixtures; the
authorization role; the subject string `kat-xeddsa-subject`; key purpose
0 (signing); the freshness digest of the shared position fixture, which
is defined once with the next example's position values, so the two
examples share these 32 octets; the scheme suite `ml-dsa-65-v1`;
transcript mode 0 (the Keccak default mode); an empty comment; and a
proof payload of one Multi-Sig object of the `ml-dsa-65-msig`
(`0xd01310`) signing codec holding the 3309-octet ML-DSA-65 signature
over the statement's `sign-message` challenge. The listing elides the
signature octets and the public-key octets; the framing octets are
complete and reproduce from a run of the reference prover.

```
81 80 c1 06         -- varuint, multiproof evidence sigil (0xd04001)
90 a6 c0 06         -- varuint, ml-dsa-65-msig proof-system codec (0xd01310)
00                  -- varuint, empty comment
09                  -- varuint, 9 attributes
  00                -- varuint, AttrId::ProofData (0x00)
    f8 19           -- varuint, attribute length (3320 octets)
      b9 24         -- varuint, multisig sigil inside the payload (0x1239)
      90 a6 c0 06   -- varuint, ml-dsa-65-msig signing codec in the payload (0xd01310)
      00            -- varuint, empty Multisig message
      01            -- varuint, 1 Multisig attribute
      00            -- varuint, Multisig SigData (0x00)
      ed 19         -- varuint, signature length (3309 octets)
        [3309 octets of ML-DSA-65 signature]
  01                -- varuint, AttrId::ProofRole (0x01)
    01              -- varuint, attribute length (1 octet)
      00            -- authorization role id (0)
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
  0b                -- varuint, AttrId::TranscriptMode (0x0b)
    01              -- varuint, attribute length (1 octet)
      00            -- transcript mode 0, the Keccak default
```

In this example the encoding starts off with the evidence sigil
(`0x8180c106`) followed by the varuint codec value for the
`ml-dsa-65-msig` proof system (`0x90a6c006`) and an empty comment. The
nine attributes then follow in ascending attribute-code order. The
first attribute carries the 3320-octet proof payload: one Multi-Sig
object of the statement's own `ml-dsa-65-msig` codec, with an empty
message, one attribute, and the 3309-octet ML-DSA-65 signature in
`SigData`; the payload framing is fully shown, and only the opaque
signature octets are elided. The wire then carries the authorization
role (wire id 0), the canonical key-algorithm codec `ml-dsa-65-pub`
(`0x1212`), the 1961-octet public-key Multi-Key object (whose framing
is fully shown, with only the 1952-octet ML-DSA-65 key data elided),
the subject `"kat-xeddsa-subject"`, key purpose 0 (signing), the
32-octet freshness digest of the shared position fixture, the scheme
suite `ml-dsa-65-v1`, and transcript mode 0. The encoding is canonical:
the attributes appear in ascending attribute-code order, and a verifier
decodes the payload into a Multi-Sig, re-encodes it canonically, and
requires the result to equal these `proof-data` attribute bytes.

The shared position fixture of the two signature examples is: the
genesis CID of `"kat-xeddsa genesis entry"`, the previous-entry CID of
`"kat-xeddsa previous entry"`, both cidv1 CIDs over SHA2-256
multihashes of the evidence codec — the genesis CID with the canonical
encoding

```
018180c1061220b446d1140adf894629640f8aa8345025a3ec787476746aebf7e2fcad75fb8c08
```

and the previous-entry CID with the canonical encoding

```
018180c1061220471ed38ee2698544d7a081d6b06781852142e95e32a007b2298277822fefbb6a
```

— sequence number 42, the null lipmaa CID, entry version 1,
protocol version 1, and the subject octets `"kat-xeddsa-subject"`.

### [An XEdDSA X25519 Key Publication](#an-xeddsa-x25519-key-publication)

This example shows a key-publication statement in the
`xeddsa-x25519-v1` suite. The generation inputs are: the RFC 7748 Alice
X25519 key pair, the fixed pair of the RFC 7748 key-agreement test
(the private key is not shown); the key-publication role; the subject
string `kat-xeddsa-subject`; the context string `kat-xeddsa-context`;
the position fixture of the first example, so the freshness digest is
identical to the first example's; the scheme suite
`xeddsa-x25519-v1`; transcript mode 0; an empty comment; and a proof
payload of one Multi-Sig object of the `xeddsa-msig` (`0xd01332`)
codec whose 64-octet `R‖s` body is a generation-time artifact: the
XEdDSA nonce draws fresh randomness per run, so the body differs run to
run while the challenge stays identical. The octets below are the
committed representative's — the known-answer wire of the reference
implementation's committed test vector — and the test's signature is
fixed, so the listing is a known-answer vector of both the container
and the family. Every octet of this listing is complete, and the
concatenation is the whole wire.

```
81 80 c1 06         -- varuint, multiproof evidence sigil (0xd04001)
b2 a6 c0 06         -- varuint, xeddsa-msig proof-system codec (0xd01332)
00                  -- varuint, empty comment
09                  -- varuint, 9 attributes
  00                -- varuint, AttrId::ProofData (0x00)
    4a              -- varuint, attribute length (74 octets)
      b9 24         -- varuint, multisig sigil in the payload (0x1239)
      b2 a6 c0 06   -- varuint, xeddsa-msig signing codec in the payload (0xd01332)
      00            -- varuint, empty Multisig message
      01            -- varuint, 1 Multisig attribute
      00            -- varuint, Multisig SigData (0x00)
      40            -- varuint, signature length (64 octets)
      a7 36 de ae 8f 0f 6b 84 6a e2 57 a4 4f 65 4d 46
      c6 32 98 6a 45 a2 69 84 3c 31 2b e2 ed 85 f6 b3
                    -- R, the first 32 octets
      b1 f7 b6 83 11 ef 1b 6a a8 50 49 94 84 e3 d4 f2
      5d 05 55 58 92 fc 91 60 1b 4b 73 bb 8d c2 9d 0e
                    -- s, the last 32 octets
  01                -- varuint, AttrId::ProofRole (0x01)
    01              -- varuint, attribute length (1 octet)
      01            -- key-publication role id (1)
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
  0b                -- varuint, AttrId::TranscriptMode (0x0b)
    01              -- varuint, attribute length (1 octet)
      00            -- transcript mode 0
```

In this example the encoding starts off with the evidence sigil
(`0x8180c106`) followed by the varuint codec value for the
`xeddsa-msig` proof system (`0xb2a6c006`) and an empty comment. The
proof payload is complete and shown: one Multi-Sig object of the same
codec, with an empty message, one attribute, and the 64-octet `R‖s`
body in `SigData` — the first 32 octets are the point `R` and the last
32 octets the scalar `s`. The attribute table then carries the
key-publication role (wire id 1), the canonical key-algorithm codec
`x25519-pub` (`0xec`), the complete 40-octet public-key Multi-Key
object of the RFC 7748 Alice public coordinate, the subject
`"kat-xeddsa-subject"`, the context `"kat-xeddsa-context"`, the
freshness digest shared with the first example, the scheme suite
`xeddsa-x25519-v1`, and transcript mode 0. Every octet of the payload
is present, and two runs of the prover would differ only in the `R‖s`
octets.

### [An ML-KEM MPCitH Key Publication](#an-ml-kem-mpcith-key-publication)

This example shows the statement shape of an ML-KEM-768 MPCitH key
publication. The statement inputs are: an ML-KEM-768 (FIPS 203) key
pair whose public key carries the `mlkem-768-pub` (`0x120c`) codec and
spans 1184 octets; the key-publication role; the scheme suite
`ml-kem-768-vg-v1`; a proof payload of KKW18 MPCitH proof bytes inside
the 2 MiB suite cap; the subject string `subject identity`; the context
string `published/path`; a position-derived freshness; and transcript
mode 0. The proof-system codec value is unspecified in this version:
the registry row keeps its proof-system pairing unset until a gate
release names the suite's pairing, and the `0x8c24` codec line below is
the suite's key codec code standing in for that unset value; a passing
gate release defines the exact pairing. The marker values stand for
the unset octets: the proof body carries repeated `0x42` marker octets,
the published key octets are zero markers, and the freshness carries
repeated `0x11` markers. The listing shows every framing octet; inside
the public-key attribute it elides the 1184 zero-marker key-data
octets that the length prefixes count. In the gate state of this
version, canonical decode of such a statement rejects fail-closed with
the `UnsupportedSuite` error of the reference implementation — the same
error the prover reports for the suite — and the listing carries the
shape that a passing gate release publishes.

```
81 80 c1 06         -- varuint, multiproof evidence sigil (0xd04001)
8c 24               -- varuint, mlkem-768-pub proof-system codec (0x120c)
07                  -- varuint, comment length (7 octets)
  "example"         -- 7 octets of utf-8 comment
09                  -- varuint, 9 attributes
  00                -- varuint, AttrId::ProofData (0x00)
    40              -- varuint, attribute length (64 octets)
      42 42 42 42 42 42 42 42 42 42 42 42 42 42 42 42
      42 42 42 42 42 42 42 42 42 42 42 42 42 42 42 42
      42 42 42 42 42 42 42 42 42 42 42 42 42 42 42 42
      42 42 42 42 42 42 42 42 42 42 42 42 42 42 42 42
                    -- MPCitH proof body, 64 octets of 0x42 markers
  01                -- varuint, AttrId::ProofRole (0x01)
    01              -- varuint, attribute length (1 octet)
      01            -- key-publication role id (1)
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
  0b                -- varuint, AttrId::TranscriptMode (0x0b)
    01              -- varuint, attribute length (1 octet)
      00            -- transcript mode 0
```

In this example the encoding starts off with the evidence sigil
(`0x8180c106`) followed by the stand-in codec line (`0x8c24`) and a
seven-octet comment. The nine attributes follow in ascending
attribute-code order: the 64-octet marker proof body, the
key-publication role (wire id 1), the canonical key-algorithm codec
`mlkem-768-pub` (`0x120c`), the 1193-octet public-key Multi-Key
object framing (whose `KeyData` body is the 1184-octet zero-marker
public key, shown elided), the subject `"subject identity"`, the
context `"published/path"`, the marker freshness digest, the scheme
suite `ml-kem-768-vg-v1`, and transcript mode 0. The framing is
complete, and the marked octets are the gaps a passing gate release
fills: the named proof-system codec, the real KKW18 MPCitH proof body,
the real published key, and the real position-derived freshness.

### [A Site-Local Role Multiproof](#a-site-local-role-multiproof)

This example shows a site-local statement. The generation inputs are: a
site-local proof system named `example-proof-v1` under the identity
proof-system codec (`0x00`); the site-local role with wire id
4294967296 (`0x100000000`, the base role id) named
`published-attestation` through the `role-name` attribute; the subject
string `subject identity`; the freshness fixture of 32 zero octets (the
`SiteLocalInputs.freshness` fixture); the comment `example`; and a
proof payload of the 32-octet `sign-message` challenge bytes the
site-local factory receives. The site's own scheme would sign those
bytes; the fixture echoes them. Every octet of this listing is
complete.

```
81 80 c1 06         -- varuint, multiproof evidence sigil (0xd04001)
00                  -- varuint, the identity proof-system codec (0x00)
07                  -- varuint, comment length (7 octets)
  "example"         -- 7 octets of utf-8 comment
07                  -- varuint, 7 attributes
  00                -- varuint, AttrId::ProofData (0x00)
    20              -- varuint, attribute length (32 octets)
      cf cf e3 8b 35 1f 98 88 51 1c 04 94 f9 c1 b4 7f
      c0 7d 30 b2 93 84 9b f6 33 c8 47 a1 8c 21 b8 2b
                    -- the 32-octet challenge bytes the factory received
  01                -- varuint, AttrId::ProofRole (0x01)
    05              -- varuint, attribute length (5 octets)
      80 80 80 80 10 -- varuint of 4294967296, the site-local role base id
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
  0b                -- varuint, AttrId::TranscriptMode (0x0b)
    01              -- varuint, attribute length (1 octet)
      00            -- transcript mode 0
```

In this example the encoding starts off with the evidence sigil
(`0x8180c106`) followed by the identity codec `0x00` and a
seven-octet comment: the statement names its proof system through the
`algorithm-name` attribute, `example-proof-v1`, and the scheme-suite
pairing does not apply. The proof role is the site-local base id
4294967296, encoded canonically in the five varuint octets
`80 80 80 80 10`, and the `role-name` attribute carries
`"published-attestation"`. The proof payload echoes the 32-octet
`sign-message` challenge bytes that `create_site_local_pop` handed the
site's factory; the site's own machinery decides what a valid proof
over those bytes is, and the host never parses it. The attribute table
carries no key attributes and no scheme suite, the freshness fixture
is 32 zero octets, and the statement is the exact input shape a
site-local deployment builds, revalidates, and ships through its own
channels. A site-local statement carries no evidence kind, so the
script surface of this specification never serves it.

## [Annex](#annex)

### [The Script Component Sources](#the-script-component-sources)

The four blocks below are the complete Rust sources of the canonical
script components. Each compiles, through the guest package manifest of
`components/<name>/` and its own `wit/pop.wit` copy, into the committed
component bytes of [The Script
Components](#the-script-components). The listings are the committed
sources of the verification components this specification publishes.

The four guests share their shape: a `#![no_std]` component with a
global allocator, the `cabi_realloc` canonical-ABI export, and one
world-bound export. The authorization pair drives the kind-0 flow, and
the proof-of-possession pair drives the kind-1 flow.

**The authorization prover (unlock) component**

```rust
// SPDX-License-Identifier: Apache-2.0
#![no_std]

//! The canonical authorization prover (unlock) script.
//!
//! The component binds the `multiproof-auth-prover` world of
//! `wit/pop.wit` and imports `cryptid:wacc/host@2.0.0`: every operation
//! the script runs is a host operation of the v2 host interface. The
//! export sequences the uniform pipeline's unlock flow for one evidence of
//! kind 0 (authorization), which the script checks before anything else
//! runs. No cryptography happens in the script and no secret key material
//! crosses the boundary: the host decodes, gates, and traces, and the
//! script only sequences the calls over its own evidence and the caller's
//! position record.
//!
//! The export returns the sealed transcript state of the run: the paired
//! `move-every-zig` lock script opens that blob before it re-traces the
//! same evidence. One paired script run binds one transcript namespace,
//! and the prover and lock scripts of one pair pass the same namespace
//! name to the host.

extern crate alloc;

use alloc::string::{String, ToString};
use alloc::vec::Vec;
use dlmalloc::GlobalDlmalloc;

#[global_allocator]
static ALLOCATOR: GlobalDlmalloc = GlobalDlmalloc;

#[panic_handler]
fn panic(_: &core::panic::PanicInfo<'_>) -> ! {
    core::arch::wasm32::unreachable()
}

// The component canonical ABI allocates host-to-guest return buffers through a
// `cabi_realloc` core export. wit-bindgen's runtime omits this export for
// wasm32-wasip2 targets, so the guest supplies it over its global allocator.
/// # Safety
///
/// The canonical ABI calls `cabi_realloc` with a valid allocation state:
/// `old_ptr` is live for `old_len` bytes when `old_len` is not zero, and
/// `new_len` is the new allocation size. The allocator pointer arithmetic
/// here is the component's own allocation surface, so the safety contract
/// is the ABI's caller contract, not script data.
#[unsafe(no_mangle)]
pub unsafe extern "C" fn cabi_realloc(
    old_ptr: *mut u8,
    old_len: usize,
    align: usize,
    new_len: usize,
) -> *mut u8 {
    use core::alloc::{GlobalAlloc, Layout};

    let ptr = if old_len == 0 {
        if new_len == 0 {
            return align as *mut u8;
        }
        unsafe { ALLOCATOR.alloc(Layout::from_size_align_unchecked(new_len, align)) }
    } else {
        debug_assert_ne!(new_len, 0, "non-zero old_len requires non-zero new_len!");
        unsafe {
            ALLOCATOR.realloc(
                old_ptr,
                Layout::from_size_align_unchecked(old_len, align),
                new_len,
            )
        }
    };
    if ptr.is_null() {
        core::arch::wasm32::unreachable();
    }
    ptr
}

wit_bindgen::generate!({ world: "multiproof-auth-prover", path: "wit", generate_all });

use crate::cryptid::wacc::host::{
    ProofRole, VerifyResult, evidence_decode, evidence_step_values, evidence_validate,
    transcript_append, transcript_init, transcript_seal,
};

/// the transcript namespace name of one paired script run
///
/// The prover and the lock script of one pair pass the same name: the host
/// binds the namespace of a run at its first transcript operation, and the
/// lock script's open pairs with the seal of the bound namespace only.
const NAMESPACE: &str = "wacc-pop";

/// the script reason for an evidence that decodes to another kind
///
/// The export serves the authorization kind; the kind is the proof-role
/// attribute's raw id 0, and an export rejects every other kind,
/// site-local kinds included.
const WRONG_KIND: &str = "evidence kind does not match this export";

/// the script reason for a seal the host rejects
const SEAL_REJECTED: &str = "the transcript seal rejected";

struct Component;

impl Guest for Component {
    /// the canonical authorization prover export
    fn for_great_justice(evidence: Vec<u8>, position: UpdatePosition) -> Result<Vec<u8>, String> {
        prover_run(&evidence, &position)
    }
}

/// the unlock flow of the authorization prover export
///
/// The flow gates the evidence's kind, runs the host's statement gate,
/// traces the evidence's labeled steps into the run's namespace one host
/// call per step, and seals the namespace. The seal blob is the
/// prover-state the paired lock script opens. Every failure exits early
/// with a short ASCII reason.
fn prover_run(evidence: &[u8], position: &UpdatePosition) -> Result<Vec<u8>, String> {
    // the export serves the authorization kind: an evidence of any other
    // kind rejects before any state is touched
    match evidence_decode(evidence) {
        Ok(ProofRole::Authorization) => {}
        Ok(_) => return Err(WRONG_KIND.to_string()),
        Err(reason) => return Err(reason),
    }

    // the host's statement gate: the container and statement rules, the
    // kind's codec consult, and the freshness attribute against the
    // caller's position record
    match evidence_validate(evidence, position) {
        VerifyResult::Valid => {}
        VerifyResult::Invalid(reason) => return Err(reason),
    }

    // the run's namespace: the fresh domain-seeded state, one per run
    transcript_init(NAMESPACE);

    // the labeled steps in the host's reported order, one host call per
    // step; the host validates each step against the trace's expected next
    // step before it absorbs
    for step in evidence_step_values(evidence)? {
        match transcript_append(NAMESPACE, &step.label, &step.data) {
            VerifyResult::Valid => {}
            VerifyResult::Invalid(reason) => return Err(reason),
        }
    }

    // the sealed state pairs the prover's finish with the lock script's
    // handoff; an empty blob reports a rejected seal
    let blob = transcript_seal(NAMESPACE);
    if blob.is_empty() {
        return Err(SEAL_REJECTED.to_string());
    }
    Ok(blob)
}

export!(Component);
```

**The authorization verifier (lock) component**

```rust
// SPDX-License-Identifier: Apache-2.0
#![no_std]

//! The canonical authorization verifier (lock) script.
//!
//! The component binds the `multiproof-auth-verifier` world of
//! `wit/pop.wit` and imports `cryptid:wacc/host@2.0.0`: every operation
//! the script runs is a host operation of the v2 host interface. The
//! export sequences the uniform pipeline's lock flow for one evidence of
//! kind 0 (authorization), which the script checks before anything else
//! runs. No cryptography happens in the script and no secret key material
//! crosses the boundary: the host decodes, opens, binds, and
//! verifies signatures, and the script only sequences the calls over its
//! own evidence, the caller's position record, and the paired prover's
//! state.
//!
//! The script drives the transcript itself: it re-traces the evidence's
//! labeled steps one host call per step and derives the signature
//! challenge from its own re-traced state, so the host's `check-sig`
//! cross-check pairs the challenge with the namespace's last squeeze. The
//! export consumes the sealed transcript state of the paired
//! `for-great-justice` unlock script, and one paired script run binds one
//! transcript namespace: the prover and lock scripts of one pair pass the
//! same namespace name to the host.

extern crate alloc;

use alloc::string::ToString;
use alloc::vec::Vec;
use dlmalloc::GlobalDlmalloc;

#[global_allocator]
static ALLOCATOR: GlobalDlmalloc = GlobalDlmalloc;

#[panic_handler]
fn panic(_: &core::panic::PanicInfo<'_>) -> ! {
    core::arch::wasm32::unreachable()
}

// The component canonical ABI allocates host-to-guest return buffers through a
// `cabi_realloc` core export. wit-bindgen's runtime omits this export for
// wasm32-wasip2 targets, so the guest supplies it over its global allocator.
/// # Safety
///
/// The canonical ABI calls `cabi_realloc` with a valid allocation state:
/// `old_ptr` is live for `old_len` bytes when `old_len` is not zero, and
/// `new_len` is the new allocation size. The allocator pointer arithmetic
/// here is the component's own allocation surface, so the safety contract
/// is the ABI's caller contract, not script data.
#[unsafe(no_mangle)]
pub unsafe extern "C" fn cabi_realloc(
    old_ptr: *mut u8,
    old_len: usize,
    align: usize,
    new_len: usize,
) -> *mut u8 {
    use core::alloc::{GlobalAlloc, Layout};

    let ptr = if old_len == 0 {
        if new_len == 0 {
            return align as *mut u8;
        }
        unsafe { ALLOCATOR.alloc(Layout::from_size_align_unchecked(new_len, align)) }
    } else {
        debug_assert_ne!(new_len, 0, "non-zero old_len requires non-zero new_len!");
        unsafe {
            ALLOCATOR.realloc(
                old_ptr,
                Layout::from_size_align_unchecked(old_len, align),
                new_len,
            )
        }
    };
    if ptr.is_null() {
        core::arch::wasm32::unreachable();
    }
    ptr
}

wit_bindgen::generate!({ world: "multiproof-auth-verifier", path: "wit", generate_all });

use crate::cryptid::wacc::host::{
    ProofRole, check_sig, evidence_check_freshness, evidence_check_key, evidence_check_path,
    evidence_decode, evidence_step_values, transcript_append, transcript_challenge,
    transcript_open,
};

/// the transcript namespace name of one paired script run
///
/// The prover and the lock script of one pair pass the same name: the host
/// binds the namespace of a run at its first transcript operation, and the
/// lock script's open pairs with the seal of the bound namespace only.
const NAMESPACE: &str = "wacc-pop";

/// the label the protocol derives the verification challenge under
///
/// The prover and lock scripts of one pair derive the challenge under this
/// label, and the host's check-sig cross-check pairs the challenge with
/// the namespace's last squeeze.
const SIGN_MESSAGE_LABEL: &[u8] = b"sign-message";

/// the challenge length in bytes the signature check verifies over
const CHALLENGE_LEN: u32 = 32;

/// the script reason for an evidence that decodes to another kind
///
/// The export serves the authorization kind; the kind is the proof-role
/// attribute's raw id 0, and an export rejects every other kind,
/// site-local kinds included.
const WRONG_KIND: &str = "evidence kind does not match this export";

/// the script reason for a challenge squeeze the host rejects
const NO_CHALLENGE: &str = "the challenge derivation rejected";

struct Component;

impl Guest for Component {
    /// the canonical authorization verifier export
    fn move_every_zig(
        evidence: Vec<u8>,
        position: UpdatePosition,
        prover_state: Vec<u8>,
    ) -> VerifyResult {
        verifier_run(&evidence, &position, &prover_state)
    }
}

/// the lock flow of the authorization verifier export
///
/// The flow gates the evidence's kind, opens the paired prover's sealed
/// state, re-traces the evidence's labeled steps into the run's namespace
/// one host call per step, derives the signature challenge, runs the
/// freshness, path, and key binding checks, and verifies the signature
/// over its own derived challenge. Every failure exits early with a short
/// ASCII reason.
fn verifier_run(evidence: &[u8], position: &UpdatePosition, prover_state: &[u8]) -> VerifyResult {
    // the export serves the authorization kind: an evidence of any other
    // kind rejects before any state is touched
    match evidence_decode(evidence) {
        Ok(ProofRole::Authorization) => {}
        Ok(_) => return VerifyResult::Invalid(WRONG_KIND.to_string()),
        Err(reason) => return VerifyResult::Invalid(reason),
    }

    // the state handoff: the open pairs with the seal of the bound
    // namespace, and the host's open failure is a state handoff error the
    // export surfaces as an invalid verdict, the one result channel a
    // lock script reports
    if let Err(reason) = transcript_open(NAMESPACE, prover_state) {
        return VerifyResult::Invalid(reason);
    }

    // the labeled steps in the host's reported order, one host call per
    // step; the reported steps of an XEdDSA-family evidence include the
    // family's two specialization steps behind its base steps
    let steps = match evidence_step_values(evidence) {
        Ok(steps) => steps,
        Err(reason) => return VerifyResult::Invalid(reason),
    };
    for step in &steps {
        if let VerifyResult::Invalid(reason) = transcript_append(NAMESPACE, &step.label, &step.data)
        {
            return VerifyResult::Invalid(reason);
        }
    }

    // the challenge of the pair: derived over the re-traced state, and
    // the host's check-sig cross-check pairs it with the namespace's last
    // squeeze
    let challenge = transcript_challenge(NAMESPACE, SIGN_MESSAGE_LABEL, CHALLENGE_LEN);
    if challenge.is_empty() {
        return VerifyResult::Invalid(NO_CHALLENGE.to_string());
    }

    // the binding checks in order: the freshness attribute against the
    // caller's position record, then the path and the key bindings
    if let VerifyResult::Invalid(reason) = evidence_check_freshness(evidence, position) {
        return VerifyResult::Invalid(reason);
    }
    if let VerifyResult::Invalid(reason) = evidence_check_path(evidence, position) {
        return VerifyResult::Invalid(reason);
    }
    if let VerifyResult::Invalid(reason) = evidence_check_key(evidence, position) {
        return VerifyResult::Invalid(reason);
    }

    // the signature over the derived challenge is the export's verdict
    check_sig(evidence, position, &challenge)
}

export!(Component);
```

**The proof-of-possession prover (unlock) component**

```rust
// SPDX-License-Identifier: Apache-2.0
#![no_std]

//! The canonical proof-of-possession prover (unlock) script.
//!
//! The component binds the `multiproof-pop-prover` world of
//! `wit/pop.wit` and imports `cryptid:wacc/host@2.0.0`: every operation
//! the script runs is a host operation of the v2 host interface. The
//! export sequences the uniform pipeline's unlock flow for one evidence of
//! kind 1 (proof of possession), which the script checks before anything
//! else runs. No cryptography happens in the script and no secret key
//! material crosses the boundary: the host decodes, gates, and traces, and
//! the script only sequences the calls over its own evidence and the
//! caller's position record.
//!
//! The export returns the sealed transcript state of the run: the paired
//! `are-belong-to-us` lock script opens that blob before it re-traces the
//! same evidence. One paired script run binds one transcript namespace,
//! and the prover and lock scripts of one pair pass the same namespace
//! name to the host.

extern crate alloc;

use alloc::string::{String, ToString};
use alloc::vec::Vec;
use dlmalloc::GlobalDlmalloc;

#[global_allocator]
static ALLOCATOR: GlobalDlmalloc = GlobalDlmalloc;

#[panic_handler]
fn panic(_: &core::panic::PanicInfo<'_>) -> ! {
    core::arch::wasm32::unreachable()
}

// The component canonical ABI allocates host-to-guest return buffers through a
// `cabi_realloc` core export. wit-bindgen's runtime omits this export for
// wasm32-wasip2 targets, so the guest supplies it over its global allocator.
/// # Safety
///
/// The canonical ABI calls `cabi_realloc` with a valid allocation state:
/// `old_ptr` is live for `old_len` bytes when `old_len` is not zero, and
/// `new_len` is the new allocation size. The allocator pointer arithmetic
/// here is the component's own allocation surface, so the safety contract
/// is the ABI's caller contract, not script data.
#[unsafe(no_mangle)]
pub unsafe extern "C" fn cabi_realloc(
    old_ptr: *mut u8,
    old_len: usize,
    align: usize,
    new_len: usize,
) -> *mut u8 {
    use core::alloc::{GlobalAlloc, Layout};

    let ptr = if old_len == 0 {
        if new_len == 0 {
            return align as *mut u8;
        }
        unsafe { ALLOCATOR.alloc(Layout::from_size_align_unchecked(new_len, align)) }
    } else {
        debug_assert_ne!(new_len, 0, "non-zero old_len requires non-zero new_len!");
        unsafe {
            ALLOCATOR.realloc(
                old_ptr,
                Layout::from_size_align_unchecked(old_len, align),
                new_len,
            )
        }
    };
    if ptr.is_null() {
        core::arch::wasm32::unreachable();
    }
    ptr
}

wit_bindgen::generate!({ world: "multiproof-pop-prover", path: "wit", generate_all });

use crate::cryptid::wacc::host::{
    ProofRole, VerifyResult, evidence_decode, evidence_step_values, evidence_validate,
    transcript_append, transcript_init, transcript_seal,
};

/// the transcript namespace name of one paired script run
///
/// The prover and the lock script of one pair pass the same name: the host
/// binds the namespace of a run at its first transcript operation, and the
/// lock script's open pairs with the seal of the bound namespace only.
const NAMESPACE: &str = "wacc-pop";

/// the script reason for an evidence that decodes to another kind
///
/// The export serves the proof-of-possession kind; the kind is the
/// proof-role attribute's raw id 1, and an export rejects every other
/// kind, site-local kinds included.
const WRONG_KIND: &str = "evidence kind does not match this export";

/// the script reason for a seal the host rejects
const SEAL_REJECTED: &str = "the transcript seal rejected";

struct Component;

impl Guest for Component {
    /// the canonical proof-of-possession prover export
    fn all_your_base(evidence: Vec<u8>, position: UpdatePosition) -> Result<Vec<u8>, String> {
        prover_run(&evidence, &position)
    }
}

/// the unlock flow of the proof-of-possession prover export
///
/// The flow gates the evidence's kind, runs the host's statement gate,
/// traces the evidence's labeled steps into the run's namespace one host
/// call per step, and seals the namespace. The seal blob is the
/// prover-state the paired lock script opens. Every failure exits early
/// with a short ASCII reason.
fn prover_run(evidence: &[u8], position: &UpdatePosition) -> Result<Vec<u8>, String> {
    // the export serves the proof-of-possession kind: an evidence of any
    // other kind rejects before any state is touched
    match evidence_decode(evidence) {
        Ok(ProofRole::ProofOfPossession) => {}
        Ok(_) => return Err(WRONG_KIND.to_string()),
        Err(reason) => return Err(reason),
    }

    // the host's statement gate: the container and statement rules, the
    // kind's codec consult, and the freshness attribute against the
    // caller's position record
    match evidence_validate(evidence, position) {
        VerifyResult::Valid => {}
        VerifyResult::Invalid(reason) => return Err(reason),
    }

    // the run's namespace: the fresh domain-seeded state, one per run
    transcript_init(NAMESPACE);

    // the labeled steps in the host's reported order, one host call per
    // step; the host validates each step against the trace's expected next
    // step before it absorbs
    for step in evidence_step_values(evidence)? {
        match transcript_append(NAMESPACE, &step.label, &step.data) {
            VerifyResult::Valid => {}
            VerifyResult::Invalid(reason) => return Err(reason),
        }
    }

    // the sealed state pairs the prover's finish with the lock script's
    // handoff; an empty blob reports a rejected seal
    let blob = transcript_seal(NAMESPACE);
    if blob.is_empty() {
        return Err(SEAL_REJECTED.to_string());
    }
    Ok(blob)
}

export!(Component);
```

**The proof-of-possession verifier (lock) component**

```rust
// SPDX-License-Identifier: Apache-2.0
#![no_std]

//! The canonical proof-of-possession verifier (lock) script.
//!
//! The component binds the `multiproof-pop-verifier` world of
//! `wit/pop.wit` and imports `cryptid:wacc/host@2.0.0`: every operation
//! the script runs is a host operation of the v2 host interface. The
//! export sequences the uniform pipeline's lock flow for one evidence of
//! kind 1 (proof of possession), which the script checks before anything
//! else runs. No cryptography happens in the script and no secret key
//! material crosses the boundary: the host decodes, binds, and verifies,
//! and the script only sequences the calls over its own evidence, the
//! caller's position record, and the prover-state blob its paired prover
//! script sealed.
//!
//! The export re-traces the run of its paired prover script: it opens the
//! sealed prover-state blob into the run's namespace first, appends the
//! labeled steps of the evidence one host call per step in the host's
//! reported order, and derives its verification challenge from the
//! re-traced state. The binding checks then compare the evidence against
//! the caller's position record: the freshness digest, the key path, and
//! the published key that the proof-of-possession kind exists to bind.
//! The last check verifies the evidence's signature over the derived
//! challenge, and the host rejects a challenge that does not pair with
//! the re-traced namespace. A failed operation exits early with its
//! reason, and a failed append absorbs nothing.

extern crate alloc;

use alloc::string::ToString;
use alloc::vec::Vec;
use dlmalloc::GlobalDlmalloc;

#[global_allocator]
static ALLOCATOR: GlobalDlmalloc = GlobalDlmalloc;

#[panic_handler]
fn panic(_: &core::panic::PanicInfo<'_>) -> ! {
    core::arch::wasm32::unreachable()
}

// The component canonical ABI allocates host-to-guest return buffers through a
// `cabi_realloc` core export. wit-bindgen's runtime omits this export for
// wasm32-wasip2 targets, so the guest supplies it over its global allocator.
/// # Safety
///
/// The canonical ABI calls `cabi_realloc` with a valid allocation state:
/// `old_ptr` is live for `old_len` bytes when `old_len` is not zero, and
/// `new_len` is the new allocation size. The allocator pointer arithmetic
/// here is the component's own allocation surface, so the safety contract
/// is the ABI's caller contract, not script data.
#[unsafe(no_mangle)]
pub unsafe extern "C" fn cabi_realloc(
    old_ptr: *mut u8,
    old_len: usize,
    align: usize,
    new_len: usize,
) -> *mut u8 {
    use core::alloc::{GlobalAlloc, Layout};

    let ptr = if old_len == 0 {
        if new_len == 0 {
            return align as *mut u8;
        }
        unsafe { ALLOCATOR.alloc(Layout::from_size_align_unchecked(new_len, align)) }
    } else {
        debug_assert_ne!(new_len, 0, "non-zero old_len requires non-zero new_len!");
        unsafe {
            ALLOCATOR.realloc(
                old_ptr,
                Layout::from_size_align_unchecked(old_len, align),
                new_len,
            )
        }
    };
    if ptr.is_null() {
        core::arch::wasm32::unreachable();
    }
    ptr
}

wit_bindgen::generate!({ world: "multiproof-pop-verifier", path: "wit", generate_all });

use crate::cryptid::wacc::host::{
    ProofRole, check_sig, evidence_check_freshness, evidence_check_key, evidence_check_path,
    evidence_decode, evidence_step_values, transcript_append, transcript_challenge,
    transcript_open,
};

/// the transcript namespace name of one paired script run
///
/// The prover and the lock script of one pair pass the same name: the host
/// binds the namespace of a run at its first transcript operation, and the
/// lock script's open pairs with the seal of the bound namespace only.
const NAMESPACE: &str = "wacc-pop";

/// the label the protocol derives the verification challenge under
///
/// The prover and lock scripts of one pair derive the challenge under this
/// label, and the host's check-sig cross-check pairs the challenge with
/// the namespace's last squeeze.
const SIGN_MESSAGE_LABEL: &[u8] = b"sign-message";

/// the challenge length in bytes the signature check verifies over
const CHALLENGE_LEN: u32 = 32;

/// the script reason for an evidence that decodes to another kind
///
/// The export serves the proof-of-possession kind; the kind is the
/// proof-role attribute's raw id 1, and an export rejects every other
/// kind, site-local kinds included.
const WRONG_KIND: &str = "evidence kind does not match this export";

/// the script reason for a challenge squeeze the host rejects
const NO_CHALLENGE: &str = "the challenge derivation rejected";

struct Component;

impl Guest for Component {
    /// the canonical proof-of-possession verifier export
    fn are_belong_to_us(
        evidence: Vec<u8>,
        position: UpdatePosition,
        prover_state: Vec<u8>,
    ) -> VerifyResult {
        verifier_run(&evidence, &position, &prover_state)
    }
}

/// the lock flow of the proof-of-possession verifier export
///
/// The flow gates the evidence's kind, opens the sealed prover-state blob
/// of the paired prover script into the run's namespace, re-traces the
/// evidence's labeled steps one host call per step in the host's reported
/// order, and derives the verification challenge from the re-traced
/// state. The binding checks then compare the evidence against the
/// caller's position record: the freshness digest, the key path, and the
/// published key. The last check verifies the evidence's signature over
/// the derived challenge, and its result is the export verdict. Every
/// failure exits early with a short ASCII reason.
fn verifier_run(evidence: &[u8], position: &UpdatePosition, prover_state: &[u8]) -> VerifyResult {
    // the export serves the proof-of-possession kind: an evidence of any
    // other kind rejects before any state is touched
    match evidence_decode(evidence) {
        Ok(ProofRole::ProofOfPossession) => {}
        Ok(_) => return VerifyResult::Invalid(WRONG_KIND.to_string()),
        Err(reason) => return VerifyResult::Invalid(reason),
    }

    // the prover-state blob of the paired prover script: the state handoff
    // is the re-trace's precondition, because a host open failure is a
    // state error the export surfaces through its one result channel
    if let Err(reason) = transcript_open(NAMESPACE, prover_state) {
        return VerifyResult::Invalid(reason);
    }

    // the labeled steps in the host's reported order, one host call per
    // step; the host validates each step against the trace's expected next
    // step before it absorbs, and a failed append absorbs nothing
    let steps = match evidence_step_values(evidence) {
        Ok(steps) => steps,
        Err(reason) => return VerifyResult::Invalid(reason),
    };
    for step in &steps {
        if let VerifyResult::Invalid(reason) = transcript_append(NAMESPACE, &step.label, &step.data)
        {
            return VerifyResult::Invalid(reason);
        }
    }

    // the verification challenge the signature check verifies over: the
    // label and length pair with the host's check-sig challenge
    // cross-check, and an empty squeeze reports a rejected derivation
    let challenge = transcript_challenge(NAMESPACE, SIGN_MESSAGE_LABEL, CHALLENGE_LEN);
    if challenge.is_empty() {
        return VerifyResult::Invalid(NO_CHALLENGE.to_string());
    }

    // the binding checks against the caller's position record, in order:
    // the freshness digest, the key path, and the published key whose
    // binding the proof-of-possession kind exists to confirm
    if let VerifyResult::Invalid(reason) = evidence_check_freshness(evidence, position) {
        return VerifyResult::Invalid(reason);
    }
    if let VerifyResult::Invalid(reason) = evidence_check_path(evidence, position) {
        return VerifyResult::Invalid(reason);
    }
    if let VerifyResult::Invalid(reason) = evidence_check_key(evidence, position) {
        return VerifyResult::Invalid(reason);
    }

    // the signature check over the derived challenge: the host verifies
    // the evidence's signature and cross-checks the challenge against the
    // namespace's last squeeze, and its result is the export verdict
    check_sig(evidence, position, &challenge)
}

export!(Component);
```

### [The pop.wit World Package](#the-popwit-world-package)

The block below is the committed world package of [The Script
Components](#the-script-components). The four guests build against a
copy of this file that byte-compares equal to the workspace copy.

```wit
// The four script worlds of the multiproof evidence protocol.
//
// Each world imports the one vendored host interface
// `cryptid:wacc/host@2.0.0` and exports exactly one function. The container
// sigil of a script names its role, and the export name names the kind it
// serves: `for-great-justice` and `move-every-zig` are the authorization
// pair, `all-your-base` and `are-belong-to-us` are the proof-of-possession
// pair. Every export rejects evidence of another kind, and the world of an
// export is the only surface a script component exposes.
//
// The native multi-proof verifier and the native prover API stay out of this
// surface: secret keys never cross the script boundary.

package cryptid:multiproof@2.0.0;

world multiproof-auth-prover {
    use cryptid:wacc/host@2.0.0.{update-position};
    import cryptid:wacc/host@2.0.0;

    /// the authorization (unlock) prover export: kind 0 evidence only
    ///
    /// The script decodes and validates the evidence, traces the named
    /// transcript over the evidence's step values, seals the transcript
    /// state, and returns the sealed prover-state blob for the paired lock
    /// script.
    export for-great-justice: func(evidence: list<u8>, position: update-position)
        -> result<list<u8>, string>;
}

world multiproof-auth-verifier {
    use cryptid:wacc/host@2.0.0.{update-position, verify-result};
    import cryptid:wacc/host@2.0.0;

    /// the authorization (lock) verifier export: kind 0 evidence only
    ///
    /// The script opens the prover-state blob of its paired unlock script,
    /// re-traces the labeled steps, derives the challenges, runs the
    /// freshness, path, and key binding checks, and verifies the signature
    /// over its own derived challenge.
    export move-every-zig: func(evidence: list<u8>, position: update-position, prover-state: list<u8>)
        -> verify-result;
}

world multiproof-pop-prover {
    use cryptid:wacc/host@2.0.0.{update-position};
    import cryptid:wacc/host@2.0.0;

    /// the proof-of-possession (unlock) prover export: kind 1 evidence only
    ///
    /// The script decodes and validates the evidence, traces the named
    /// transcript over the evidence's step values, seals the transcript
    /// state, and returns the sealed prover-state blob for the paired lock
    /// script.
    export all-your-base: func(evidence: list<u8>, position: update-position)
        -> result<list<u8>, string>;
}

world multiproof-pop-verifier {
    use cryptid:wacc/host@2.0.0.{update-position, verify-result};
    import cryptid:wacc/host@2.0.0;

    /// the proof-of-possession (lock) verifier export: kind 1 evidence only
    ///
    /// The script opens the prover-state blob of its paired unlock script,
    /// re-traces the labeled steps, derives the challenges, runs the
    /// freshness, path, and key binding checks, and verifies the signature
    /// over its own derived challenge.
    export are-belong-to-us: func(evidence: list<u8>, position: update-position, prover-state: list<u8>)
        -> verify-result;
}
```

### [The Vendored Host Interface](#the-vendored-host-interface)

The block below is the committed host interface of the script surface,
file `wit/deps/wacc.wit`. It vendors the WACC host operations of the
[WACC Specification][WACC] unchanged and extends them with the
multiproof script operations, so guests and hosts vendor it unchanged
and every script imports one interface. The VM behind the vendored
operations is the WACC VM the [WACC Specification][WACC] defines.

```wit
// The script-visible host contract of the multiproof script worlds.
//
// This file vendors the WACC host interface of `../wacc/wit/wacc.wit` as
// `cryptid:wacc/host@2.0.0`: the eight WACC operations keep their names and
// signatures. The same interface extends the vendored surface with the
// multiproof script operations: the named Merlin transcript operations, the
// seal/open state handoff, the evidence operations, and the registry
// operations that the retired `pop` interface carried. The file stays
// self-contained so guests and hosts vendor it unchanged and every script
// imports one interface.
//
// Every operation is host-implemented public-key machinery: no script holds
// secret key material, and every operation that checks fails closed with a
// short ASCII reason.

package cryptid:wacc@2.0.0;

interface host {
    // ---- vendored WACC host operations, names and signatures unchanged ----

    push: func(key: string) -> bool;
    push-value: func(data: list<u8>) -> bool;
    branch: func(key: string) -> string;
    check-eq: func(key: string) -> bool;
    check-preimage: func(key: string) -> bool;
    check-preimage-value: func(hash: list<u8>, key: string) -> bool;
    check-signature: func(key: string, msg: string) -> bool;
    log: func(text: string) -> bool;

    // ---- script-visible multiproof types ----

    /// the self-identifying kind of a multiproof evidence container
    ///
    /// The kind is the value of the proof-role attribute (attribute id
    /// 0x01) of the evidence's ordered attribute table, and the raw ids 0
    /// and 1 keep their protocol meaning. A non-protocol value reports its
    /// raw wire id; the protocol defines only the two named kinds, and the
    /// exports and the validation rules reject every other value.
    variant proof-role {
        /// the authorization kind (raw id 0)
        authorization,
        /// the proof-of-possession kind (raw id 1)
        proof-of-possession,
        /// a non-protocol kind carrying its raw wire id
        site-local(u64),
    }

    /// the structured result of a script-visible proof operation
    ///
    /// `valid` reports that every check of the operation passed. `invalid`
    /// carries the reason of the first failing check as a short ASCII
    /// string.
    variant verify-result {
        /// every check passed
        valid,
        /// the first failing check as a short ASCII reason
        invalid(string),
    }

    /// the host-supplied pending-entry position values
    ///
    /// The caller of a script export supplies every field from its pending
    /// entry before a run starts, and the script passes the record back to
    /// the check operations unchanged. Representations follow the native
    /// `PositionContext`: the CID fields carry the canonical binary
    /// encoding of the CID, and a native null CID carries the canonical
    /// encoding of the null CID. No field has a default, and no field is
    /// ever blank in a fresh derivation.
    ///
    /// The host owns the `log-vlad` and `update-content` values: it
    /// supplies both from its own composed record, and a script-supplied
    /// record whose values differ rejects before any check runs.
    ///
    /// No transcript step absorbs the publication record on its own. The
    /// `evidence-check-path`, `evidence-check-key`, and `check-sig`
    /// operations bind the evidence against it.
    record update-position {
        /// the identity bytes of the log's subject
        subject: list<u8>,
        /// the entry sequence number
        seq-no: u64,
        /// the canonical binary encoding of the entry's predecessor CID
        prev-cid: list<u8>,
        /// the canonical binary encoding of the entry's lipmaa link CID
        lipmaa-cid: list<u8>,
        /// the canonical binary encoding of the log's genesis entry CID
        genesis-cid: list<u8>,
        /// the entry version
        entry-version: u64,
        /// the protocol version
        protocol-version: u64,
        /// the key the proposed update event publishes
        published-key: list<u8>,
        /// the key path the proposed update event modifies
        published-path: string,
        /// the canonical bytes of the log's VLAD identifier
        log-vlad: list<u8>,
        /// the proposal content bytes of the pending entry: the canonical
        /// encoding of the entry's `ops`, `locks`, and `unlock` regions in
        /// the entry's binary layout order
        update-content: list<u8>,
    }

    /// one labeled absorb step of the evidence transcript
    ///
    /// A step value is one `(label, data)` absorb of the canonical
    /// statement trace. The host validates the labels and their order, so a
    /// script re-traces by appending the steps in the returned order, one
    /// host call per step.
    record transcript-step {
        /// the step label
        label: list<u8>,
        /// the step data
        data: list<u8>,
    }

    // ---- named Merlin transcript operations ----

    /// create the named script-namespaced transcript
    ///
    /// The namespace starts from the protocol's fresh domain-seeded state.
    /// One namespace belongs to one paired script run: the host binds the
    /// namespace of a run at its first transcript operation, later
    /// operations of the same run under another name fail, and a re-init of
    /// the bound namespace resets it to the fresh state. A name the run
    /// cannot bind fails on the operations that follow, not on this call.
    transcript-init: func(name: string);

    /// absorb one labeled step into the named transcript
    ///
    /// Scripts call one append per step of the canonical trace, in order.
    /// The host validates the step against the transcript's expected next
    /// step before it absorbs: a wrong label, a repeated step, or a skipped
    /// step fails, and a failed append absorbs nothing. The host enforces
    /// the absorb cap of the run, and an append past the cap fails.
    transcript-append: func(name: string, label: list<u8>, data: list<u8>) -> verify-result;

    /// squeeze a challenge from the named transcript
    ///
    /// The host re-absorbs the label framing and squeezes `out-len` bytes,
    /// as the transcript protocol derives every challenge. The caller owns
    /// the derivation: the script, not the host, chooses when a challenge
    /// derives. An empty result reports a rejected squeeze: no bound
    /// namespace, or the host's challenge cap is exhausted.
    transcript-challenge: func(name: string, label: list<u8>, out-len: u32) -> list<u8>;

    /// seal the named transcript into its immutable final state
    ///
    /// A sealed state never absorbs, never derives a challenge, and carries
    /// the transcript state the caller of the paired lock script consumes.
    /// An empty result reports a rejected seal: no bound namespace, or the
    /// host's cap is exhausted.
    transcript-seal: func(name: string) -> list<u8>;

    /// open a sealed transcript state into the named namespace
    ///
    /// The verifier (lock) script opens the prover-state blob of its paired
    /// unlock script before it re-traces. The host validates the handoff
    /// and rejects a sealed state that does not pair with the named
    /// namespace. A passed open leaves the named namespace at the fresh
    /// domain-seeded state, and the lock script re-traces with one append
    /// per labeled step. A failed open is a state handoff error, not a
    /// verification verdict.
    transcript-open: func(name: string, sealed: list<u8>) -> result<_, string>;

    // ---- evidence operations ----

    /// decode a multiproof evidence container without verifying it
    ///
    /// The operation decodes the container wire and reports the container's
    /// kind as its proof role, site-local values included. Failure carries
    /// the reason the bytes do not decode.
    evidence-decode: func(bytes: list<u8>) -> result<proof-role, string>;

    /// run the container and statement validation rules of an evidence
    ///
    /// The operation checks the full statement rules against the
    /// container's own content and the host-supplied position, so a script
    /// runs the same gate the native verifier does before it works with the
    /// evidence.
    evidence-validate: func(evidence: list<u8>, position: update-position) -> verify-result;

    /// the labeled absorb steps of an evidence's statement trace
    ///
    /// The steps carry the canonical order of the statement transcript: the
    /// fourteen base steps, plus the two specialization steps of the proof
    /// family when the evidence's codec carries them. No step appends the
    /// publication record on its own: its values enter the trace only
    /// through the evidence's own attribute steps. Failure carries the
    /// reason the evidence does not decode.
    evidence-step-values: func(evidence: list<u8>) -> result<list<transcript-step>, string>;

    /// check the evidence's freshness attribute against a position
    ///
    /// The freshness digest is a derivation over the position record's
    /// fields, and the check rejects an evidence whose freshness attribute
    /// does not equal it.
    evidence-check-freshness: func(evidence: list<u8>, position: update-position) -> verify-result;

    /// check the path binding of the evidence against a position
    ///
    /// The operation compares the evidence's authorization claims against
    /// the key path the position record's pending entry modifies.
    evidence-check-path: func(evidence: list<u8>, position: update-position) -> verify-result;

    /// check the key binding of the evidence against a position
    ///
    /// The operation compares the evidence's claims against the key the
    /// position record's pending entry publishes.
    evidence-check-key: func(evidence: list<u8>, position: update-position) -> verify-result;

    /// verify the evidence's signature over a caller-derived challenge
    ///
    /// The verifier script derives the challenge with `transcript-challenge`
    /// and passes it here. The host verifies the signature over that
    /// challenge and cross-checks the challenge against the pairing of the
    /// script run's namespace the host maintains: a challenge that does not
    /// match fails.
    check-sig: func(evidence: list<u8>, position: update-position, challenge: list<u8>) -> verify-result;

    /// check one evidence blob of the run against the script's declared
    /// slots
    ///
    /// The declaration of the calling script names the evidence slots the
    /// script accepts, and the operation verifies the blob against the
    /// declaration and the position. An undeclared slot fails closed and
    /// consumes no check; a declared slot fed no blob is a failed check;
    /// a false verdict consumes one check.
    check-evidence: func(evidence: list<u8>, position: update-position) -> verify-result;

    // ---- registry operations, moved from the retired pop interface ----

    /// the post-quantum signature codecs authorized for every role
    pq-only-codecs: func() -> list<u64>;

    /// the KEM public-key codecs of the scheme-suite registry
    kem-pop-codecs: func() -> list<u64>;

    /// the scheme-suite registry as (key-algorithm code, suite, active,
    /// scheme class, one-time property) rows
    scheme-suite-registry: func() -> list<tuple<u64, string, u8, u8, u8>>;
}
```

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

The kinds split the duties the evidence set carries. An
authorization-kind evidence binds the key path to a key that already
sits in the log's key tree, and it is the event that grants a subject
the use of that path's key. A proof-of-possession-kind evidence is the
event that changes the key itself: it publishes the new key, and its
key binding proves that the event's author held the secret of the key
the entry stores. A log accepts whichever kinds its policy names per
key path, and the paired scripts of a kind are the policy surface of
that acceptance.

The layering of the evidence is fixed: verification is protocol
machinery, and log scripts are policy. The protocol machinery covers
the cryptographic facts and only those facts: the container rules, the
statement rules, the family rules, the freshness check, the binding
checks, and the proof payload rules. A log expresses what it accepts
and publishes through its lock and unlock scripts. A script runs the
protocol checks first, then decides policy: the roles and suites a
site authorizes for publication, the contexts it accepts a publication
into, and the conditions it publishes under. The policy layer decides
about verdicts it received; it does not re-derive them, and no policy
choice inside a script turns a failed protocol check into a pass.

The script components are pinned in the verifying implementation rather
than written into log data. The component bytes ride the released
crate, the build pins their digests, and a verifying implementation
compares the pin before instantiation. An entry carries facts and
proofs; it never carries a verifier. This keeps the evidence
independent of the machinery: the verification behavior of a site is a
property of the software release it runs, reviewable through the pinned
digest of that release, while the log data stays the thing being
verified.

The paired script run closes the loop over the statement protocol. The
prover script receives the evidence and the update record from the
host, produces the sealed transcript state, and returns it; the lock
script of the pair opens that state, re-traces the same labeled steps,
and asks the host for the binding checks and the signature verdict over
its own re-derived challenge. The host supplied the update record from
its pending entry, so the scripts cannot substitute or omit the values
the checks bind against; the key a proof speaks for is the key of the
entry the scripts run on. A proof of possession of a key published
elsewhere fails the key binding check, and with it the update.

The trust boundary of the update record is the caller's. The pipeline
proves that an evidence container is consistent with the update record
the caller supplied — the position values, the published key, and the
key path — and it proves nothing about whether that record is truthful
about the committed log data. A log implementation that calls the
pipeline or runs the scripts owns binding the record fields to the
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
[WACC]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/wacc.md
