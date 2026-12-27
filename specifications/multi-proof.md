# Multi-Proof Specification
**Version: 0.6.0** \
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
    2. [Transcripts](#transcripts)
    3. [Purpose and Family](#purpose-and-family)
    4. [Public Values](#public-values)
    5. [The Transcript](#the-transcript)
    6. [Caps](#caps)
    7. [The Context Model](#the-context-model)
    8. [The Crypto Provider and Check Results](#the-crypto-provider-and-check-results)
    9. [Serialization](#serialization)
4. [Examples](#examples)
    1. [A Detached-Signature Prover and Verifier](#a-detached-signature-prover-and-verifier)
5. [Annex](#annex)
    1. [Design Notes](#design-notes)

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

A Multiproof is a generic, self-describing proof object. It holds a
container version, a purpose, a proof family, an ordered public-value
table, a verifier transcript, and an optional prover transcript, and its
wire opens with the `multiproof-evidence` sigil `0xd04001`. The
transcripts are lists of stack instructions that the [Multi-Transcript
Specification][MULTI-TRANSCRIPT] defines.

A Multiproof carries two transcripts of two roles:

- The **verifier** transcript checks proof data. Its run starts from the
  empty stack, it pushes the proof data and the public keys through
  references, and it runs the checks. A verifier run ends when a plain
  check passes, and the pass count of that check gives its place in the
  ladder a container user defines.
- The **prover** transcript generates proof data. Its run ends with the
  proof data on a small final stack.

A prover and its verifier repeat the same absorb and squeeze steps, so
both derive the same challenge. The prover signs the challenge. The
verifier checks the signature over the challenge that it derives itself.

This specification defines the container and the abstract evaluation
model. It gives no meaning to a purpose, a family, or a reference name. A
user of the container, for example the [Provenance Logs
Specification][PROVENANCE-LOGS], defines those meanings through its own
`Context` and `CryptoProvider`.

### [Current Status](#current-status)

This version (0.6.0) replaces the evidence container of the 0.5.0 text. The
changes from the 0.5.0 text are:

- the container carries a container version, a purpose, a family, public
  values, a verifier transcript, and an optional prover transcript, with
  no role field: the two transcripts carry the roles
- the purpose and the family are generic values that the container user
  defines and encodes
- the comment, the attribute table, the family payload, and the statement
  rules leave the container
- the transcripts are stack instruction lists of the [Multi-Transcript
  Specification][MULTI-TRANSCRIPT], and they replace the program container,
  the deposit table, and the two-stage handoff
- the evaluation model is the abstract `Context`, `CryptoProvider`, and
  `Verdict` model of this document
- the freshness derivation, the update record, the scheme-suite registry,
  the codec allowlists, the one-time key state, and the winner rules leave
  this specification. The [Provenance Logs Specification][PROVENANCE-LOGS]
  defines their successors.
- the container version is `66`, and public value 0 carries the sigil of
  the transcript hash of the container

This release has no compatibility path. A 0.5.0 container carries version
`64` and rejects at decode.

### [Normative References](#normative-references)

The `varuint` and `varbytes` framings of this document are the
unsigned-varint framing of the [multiformats unsigned-varint
specification][MULTIFORMATSREADME].

The sigil of this document is the `multiproof-evidence 0xd04001` entry of
the [multiformats multicodec table][MULTIFORMATSTABLE]. The retired sigil
values `0xd01330`, `0xd01331`, `0xd04000` (`multiproof-prover`), and
`0xd04002` (`multiproof-verifier`) reject at decode as removed sigils.

The [Multi-Transcript Specification][MULTI-TRANSCRIPT] defines the
transcript wire, the instruction table, the role rules, and the
stack-shape check.

The [Provenance Logs Specification][PROVENANCE-LOGS] defines a `Context`,
its purposes and families, its reference names, and its canonical
transcripts.

### [Terms and Definitions](#terms-and-definitions)

**Multiproof**
: The container of this specification: the `multiproof-evidence` sigil, a
container version, a purpose, a family, a public-value table, a verifier
transcript, and an optional prover transcript.

**Transcript**
: The stack instruction list of the [Multi-Transcript
Specification][MULTI-TRANSCRIPT].

**Role**
: The side of the proof: verifier (id `0`) or prover (id `1`). Each
transcript of a container carries one role.

**Purpose**
: A container-user value that names what the proof authorizes.

**Family**
: A container-user value that names the kind of proof, for example a
signature proof. The family set is the container user's, and a family
id the user's set does not carry rejects at decode.

**Public value**
: One entry of the ordered public-value list: bytes, or a reference.

**Reference**
: A name that the `Context` resolves to bytes when a `push` instruction
runs.

**Context**
: The evaluator of a transcript. It holds the stack, resolves references,
and runs the instructions.

**CryptoProvider**
: The supplier of the hash, sign, encapsulate, and check operations.

**Verdict**
: The pass or fail property of a check result.

**Proof data**
: The single value that a prover run leaves on the stack.

**Key handle**
: A byte string that names a secret key that the `CryptoProvider` holds.

**Sigil**
: A constant value that maps to a codec or data type.

**Varuint**
: An unsigned integer encoded in a variable number of octets.

**Varbytes**
: A variable number of octets with a varuint length prefix.

## [Specification](#specification)

### [The Container](#the-container)

A Multiproof encodes as the following construction:

```
<multiproof>   ::= 0xd04001 <varuint version = 66> <purpose> <family>
                   <varuint n values> N(<public value>)
                   <transcript> [<transcript>]

<public value> ::= <varuint 0> <varbytes bytes>
                 | <varuint 1> <varbytes reference>

<varbytes>     ::= <varuint> N(OCTET)
```

1. The sigil `0xd04001` encodes as the varuint `81 80 c1 06`.
2. The container version is `66`. A decoder MUST reject any other version
   with `UnknownContainerVersion`.
3. `<purpose>` and `<family>` are the encodings that the container user
   defines ([Purpose and Family](#purpose-and-family)).
4. The first transcript is the verifier transcript. The second transcript
   is the prover transcript, and an encoder writes the instruction count
   `0` for a container that carries none. A decoder MUST reject trailing
   octets after the prover transcript.
5. The transcripts are the transcript wires of the [Multi-Transcript
   Specification][MULTI-TRANSCRIPT]. The verifier transcript decodes
   under the verifier role, and the prover transcript under the prover
   role, so a container carries its own role rules.

The encoding is canonical. A decoder MUST reject an input that breaks one
of these rules:

- a varuint is not minimal
- a public value tag is not `0` or `1`
- a reference is not valid UTF-8
- a cap of [Caps](#caps) is exceeded
- public value 0 is not a bytes value whose content is one canonical
  varuint whose code names a multihash codec of the multicodec table
- a `push` immediate is not a zero-based index of the public-value table
- a transcript does not decode under its role
- octets follow the prover transcript
- the sigil is a removed sigil (`RemovedSigil`)

Two encodings of one Multiproof are equal only when they are equal byte for
byte.

### [Transcripts](#transcripts)

The container carries the verifier transcript first and the prover
transcript second. Each transcript carries its own role rules: a
verifier transcript holds at least one check instruction, and a prover
transcript holds at least one generation instruction and ends inside the
proof-value cap of the engine. The [Multi-Transcript
Specification][MULTI-TRANSCRIPT] states the instruction set of each role
and the stack-shape check. These rules govern the two transcripts:

- The verifier transcript of a proof MUST come from policy, for example a
  lock of a provenance log. It MUST NOT come from the proof data. Proof
  data reaches a verifier run only through references.
- The prover transcript is optional. A container that carries no prover
  transcript cannot generate proof data.
- A `Context` MUST NOT run a verifier transcript that it takes from the
  proof data under test, and it MUST NOT run a prover transcript during
  verification.

### [Purpose and Family](#purpose-and-family)

The purpose and the family are generic values. The container user defines
their types, their values, and their encodings. This specification
requires two properties from each type:

1. The type has one canonical binary encoding. The encoding is
   self-delimiting, so the decoder can find the start of the next field.
2. The decoder rejects every byte string that is not a canonical encoding
   of a value of the type.

A varuint id is the recommended encoding. For example, the [Provenance Logs
Specification][PROVENANCE-LOGS] encodes its purposes `EventAuthorization`
(`0`) and `KeyPublication` (`1`), and its family `Signature` (`0`), as
varuints. The `Mpcith` family id `1` of the earlier drafts is removed from
the log's set: the MPC-in-the-head engine is unsupported, and a purpose
or family id outside the user's set rejects at decode.

### [Public Values](#public-values)

The public values are an ordered list. The instruction `push(i)` pushes
the value at the zero-based index `i`.

- A **bytes** value pushes its bytes unchanged.
- A **reference** value pushes the bytes that the `Context` resolves for its
  name. A name that does not resolve stops the run with an error.

Public value 0 carries the sigil of the transcript hash of the
container: its content is one canonical varuint of a hash multicodec of
the [multicodec table][MULTIFORMATSTABLE], whose tag column names the
multihash rows. The builder of the reference implementation writes the
sigil of SHA2-512 (`0x13`) by default.

A reference is a UTF-8 name of at most 256 octets. This specification gives
a reference no meaning. Each `Context` defines its own name space, and it
MUST document how each name resolves.

A `Context` that verifies authorization MUST resolve the names of
authorizing keys against committed state. A proposal can then not replace
the key that authorizes it. A name that reads proposed state MUST be
distinct from a name that reads committed state.

### [The Transcript](#the-transcript)

The two transcript fields carry the transcripts. Their wires, their
instruction table, their role rules, and their stack-shape check are
those of the [Multi-Transcript Specification][MULTI-TRANSCRIPT]. The
container decoder checks each `push` immediate of both transcripts
against the public-value count, and no octets follow the prover
transcript.

### [Caps](#caps)

| Item | Cap |
|------|-----|
| public values | 256 |
| octets in one public value | 1 MiB |
| octets in one reference | 256 |
| instructions in a transcript | 256 |
| stack depth | 256 |
| decoded size of a container | 16 MiB |

The decoded-size cap is checked before the decoder allocates. The
proof-value cap of the prover final stack comes from the engine that the
container instantiates; the [Multi-Transcript
Specification][MULTI-TRANSCRIPT] states its role in the stack-shape
check.

Every list count binds before allocation. The reader bounds its list
preallocation by the remaining input, so a claimed count never
allocates beyond the bounded body, and the count caps of the value
table and of each transcript reject above their cap before the form
accepts the container. The readable form rejects an encoded string
above its encoded-size cap before the base decode, and a readable
table above the public-value cap before any entry decodes; the sealed
reader bounds its list preallocation by the remaining sealed body. The
`Builder` rejects a value table above the public-value cap before it
copies the values, and a build above the decoded-size cap rejects
before it seals.

### [The Context Model](#the-context-model)

A `Context` evaluates one transcript of one Multiproof. The reference
implementation states it as a trait:

```rust
pub trait Context<M, C> {
    type Name; type Value; type Output; type Error;
    fn resolve(&self, name: &Self::Name) -> Option<Self::Value>;
    fn evaluate(&mut self) -> Result<Self::Output, Self::Error>;
}
```

1. `M` is the concrete Multiproof type, and `C` is the `CryptoProvider`
   type.
2. `resolve` maps a reference name to a value, or reports that the name
   does not resolve.
3. `evaluate` runs the instructions of the transcript in order. It returns
   `Ok` when no instruction fails with an error and no stack violation
   occurs.
4. A stack violation is a pop on an empty stack (`StackError::Underflow`) or
   a push above the depth cap (`StackError::Overflow`).
5. A `Context` MUST stop with an error on an instruction that it does not
   know.

The stack holds byte strings and check results. A `Context` MAY tag a
byte string, for example to mark a `squeeze` output as a challenge. The
`sign` and `prove_possession` instructions MUST accept only a challenge
from the same run: the tag marks the squeeze outputs of the run, and
`sign` rejects a value without the tag, so a prover transcript cannot
push chosen bytes and sign them, and cannot make the producer a
signing oracle.

### [The Crypto Provider and Check Results](#the-crypto-provider-and-check-results)

The `CryptoProvider` supplies the cryptographic operations:

```rust
pub trait Verdict { fn passed(&self) -> bool; }
pub trait CryptoProvider {
    type Check: Verdict;
    type Error: std::error::Error + 'static;
    // hash, sign, encapsulate, prove_possession, and one method for each check
}
```

1. The provider methods take byte strings. A method with more than three
   inputs takes one input structure.
2. The provider resolves key handles to the secret keys that it holds. No
   secret enters the stack, the container, a log line, or an error message.
3. Four provider calls carry one `context` parameter:
   `check_detached_signature`, `sign`, `prove_possession`, and
   `check_possession`. The parameter is an opaque byte string of 0 to
   255 octets that the engine selects, and the calls pass it to the key
   material they touch. A context above 255 octets rejects with a typed
   error. The engine passes the same context to every slot check of a
   threshold instruction, so the context rules reach each slot.
4. A check method returns a check result of type `Check`. Its `Verdict`
   tells the `Context` whether the check passed.

A possession generator serves only the codecs it documents. The mock
generator of the reference implementation's `mock-possession` feature
serves only its private-use `mock-kem-pop` codec: a key of a real key
codec rejects the generator. The generator is for tests and for
development networks alone — a build that turns the feature on without
debug assertions is a compile error, a build with the `fips` profile of
the family rejects the generator even when the feature is on, and a
production log entry never uses a mock proof.

The `Context` decides the effect of a check result on the run. It MUST give
the verify forms these semantics:

- A failed verify form stops the run with an error.
- A passed verify form pushes nothing, and the run continues.

A `Context` defines the plain-check semantics. The [Provenance Logs
Specification][PROVENANCE-LOGS] is the reference:

1. A failed plain check pushes `Failed`, increments the check count, and
   the run continues.
2. A passed plain check pushes `Success(CheckCount)`, and the run stops.
3. A check count above 256 is an error.
4. A verifier run passes only when it stops with `Success`. A lower check
   count wins over a higher one when two proofs compete.

### [Serialization](#serialization)

The binary wire of [The Container](#the-container) is the canonical form.
The reference implementation gives the wire in two serde wire forms, and
the `serde` build feature needs exactly one of them:

- The `multiformats` form carries the canonical bytes: the binary form is
  the wire of [The Container](#the-container) with its container rules,
  and every serde form accepts exactly the containers that the wire
  accepts.
- The `vbare` form carries the sealed bytes: one little-endian
  two-octet schema version, and the BARE body of the `schemas/vbare/`
  folder of the reference implementation follows. The latest version is
  `1`. The seal carries no container sigil frame and no container
  version: the body is one `Multiproof` message with the purpose and the
  family as the sealed bytes of the consumer value types, the public
  values behind the same two tags as the wire, and the two transcripts as
  instruction lists, where a missing prover transcript is the empty
  instruction list. The `v1` schema carries its own copy of the
  instruction union and of the transcript type, and its union tags equal
  the wire tags. The open runs the same container rules as the wire:
  the decoded-size cap, the public-value caps, the rule of public value
  0, the push indexes, and the role rules of each transcript.

A human-readable serde form gets a structure of exactly five named
fields: `purpose`, `family`, `public_values`, `verifier`, and `prover`.

- The `purpose` and the `family` carry the serde form of their own value
  types, whichever wire form the build chose.
- The `public_values` field carries externally tagged entries: the
  readable `{"bytes": <multibase>}` form or the readable
  `{"reference": <name>}` form, with the byte strings multibase-encoded
  under base58btc. The field carries the value-0 hash sigil of the
  container as its first entry.
- The `verifier` field carries the multibase string of the transcript
  wire under the `multiformats` form, or of the sealed transcript bytes
  under the `vbare` form.
- The `prover` field carries the same string form, or `null` when the
  container carries no prover transcript. A readable format that cannot
  carry `null` covers only the containers with proof data.

The multibase string form of a Multiproof is the multibase encoding of
the canonical wire bytes.

## [Examples](#examples)

### [A Detached-Signature Prover and Verifier](#a-detached-signature-prover-and-verifier)

This example shows a verifier transcript and a prover transcript that
bind a signature to a message that the `Context` resolves under the name
`message`. The purpose and the family are varuint ids of the container
user.

The prover transcript of a container:

```
public values: 0 bytes     [0x13]                       # hash sigil
               1 bytes     "message"
               2 reference message
               3 bytes     "sign-message"
               4 bytes     key handle "signer"
prover:        push(1) push(2) absorb
               push(3) squeeze
               push(4) sign
```

The run absorbs the message, squeezes the 64-octet challenge, and signs
the challenge with the key that the handle `signer` names. The final
stack holds one value, the signature. The producer stores the signature
where the verifier `Context` resolves the name `proof`.

The verifier transcript of the matching container:

```
public values: 0 bytes     [0x13]                       # hash sigil
               1 reference proof
               2 bytes     "message"
               3 reference message
               4 bytes     "sign-message"
               5 bytes     the signer public key
verifier:      push(1)
               push(2) push(3) absorb
               push(4) squeeze
               push(5) check_detached_signature
```

The run pushes the signature first. It absorbs the same message and
squeezes the same challenge. It pushes the public key and runs the check.
The stack before the check is `[signature, challenge, public-key]`, which
is the operand order of `check_detached_signature`.

## [Annex](#annex)

### [Design Notes](#design-notes)

The container separates the proof object from its meaning. The container
fixes the wire, the roles, the stack instructions, and the evaluation
rules that every user shares. The user fixes what a purpose, a family, and
a reference name mean, which keys a provider accepts, and how check results
order competing proofs.

The verifier transcript is policy. A provenance log, for example, stores
its verifier Multiproofs as locks in its entries, and it signs them as
part of those entries. A proposer supplies only proof data. The proof data
gets its meaning only from the checks of the verifier transcript, and the
verifier reaches it only through references.

The transcript language is bounded. It has no jump, loop, call, or
recursion, and a run executes at most 256 instructions. Every run halts,
and the stack shape is known at decode time. The [Multi-Transcript
Specification][MULTI-TRANSCRIPT] states these properties.

[0]: https://cryptid.tech
[1]: https://github.com/cryptidtech/provenance-specifications/
[2]: https://github.com/multiformats/multiformats
[3]: https://github.com/CommunitySpecification/1.0
[MULTIFORMATSREADME]: https://github.com/multiformats/unsigned-varint/blob/master/README.md
[MULTIFORMATSTABLE]: https://github.com/multiformats/multicodecs/blob/master/table.csv
[PROVENANCE-LOGS]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/provenance-logs.md
[MULTI-TRANSCRIPT]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-transcript.md
