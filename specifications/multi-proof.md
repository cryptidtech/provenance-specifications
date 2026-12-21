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
    2. [Roles](#roles)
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

A Multiproof is a generic, self-describing proof object. It holds six parts:
a sigil, a role, a purpose, a proof family, an ordered list of public
values, and exactly one transcript. The transcript is a list of stack
commands that the [Multi-Transcript Specification][MULTI-TRANSCRIPT]
defines.

A Multiproof has one of two roles:

- A **prover** Multiproof generates proof data. Its run ends with exactly
  one value on the stack, and that value is the proof data. The producer
  stores the proof data where its verifier can reach it.
- A **verifier** Multiproof checks proof data. Its transcript pushes the
  proof data and the public keys through references, and then it runs the
  checks.

A prover and its verifier repeat the same absorb and squeeze steps, so both
derive the same challenge. The prover signs the challenge. The verifier
checks the signature over the challenge that it derives itself.

This specification defines the container and the abstract evaluation model.
It gives no meaning to a purpose, a family, or a reference name. A user of
the container, for example the [Provenance Logs
Specification][PROVENANCE-LOGS], defines those meanings through its own
`Context` and `CryptoProvider`.

### [Current Status](#current-status)

This version (0.6.0) replaces the evidence container of the 0.5.0 text. The
changes from the 0.5.0 text are:

- the container holds a sigil, a role, a purpose, a family, public values,
  and one transcript
- the purpose and the family are generic values that the container user
  defines and encodes
- the comment, the attribute table, the family payload, and the statement
  rules leave the container
- the transcript is a stack command list of the [Multi-Transcript
  Specification][MULTI-TRANSCRIPT], and it replaces the program container,
  the deposit table, and the two-stage handoff
- the evaluation model is the abstract `Context`, `CryptoProvider`, and
  `Verdict` model of this document
- the freshness derivation, the update record, the scheme-suite registry,
  the codec allowlists, the one-time key state, and the winner rules leave
  this specification. The [Provenance Logs Specification][PROVENANCE-LOGS]
  defines their successors.
- the container version is `65`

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
transcript wire, the command table, the role rules, and the stack-shape
check.

The [Provenance Logs Specification][PROVENANCE-LOGS] defines a `Context`,
its purposes and families, its reference names, and its canonical
transcripts.

### [Terms and Definitions](#terms-and-definitions)

**Multiproof**
: The container of this specification: a sigil, a container version, a
role, a purpose, a family, public values, and one transcript.

**Role**
: The side of the proof: verifier (id `0`) or prover (id `1`).

**Purpose**
: A container-user value that names what the proof authorizes.

**Family**
: A container-user value that names the kind of proof, for example a
signature or an MPC-in-the-head proof.

**Public value**
: One entry of the ordered public-value list: bytes, or a reference.

**Reference**
: A name that the `Context` resolves to bytes when a `push` command runs.

**Transcript**
: The stack command list of the [Multi-Transcript
Specification][MULTI-TRANSCRIPT].

**Context**
: The evaluator of a transcript. It holds the stack, resolves references,
and runs the commands.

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
<multiproof>   ::= 0xd04001 <varuint version = 65> <varuint role>
                   <purpose> <family>
                   <varuint n values> N(<public value>)
                   <transcript>

<public value> ::= <varuint 0> <varbytes bytes>
                 | <varuint 1> <varbytes reference>

<varbytes>     ::= <varuint> N(OCTET)
```

1. The sigil `0xd04001` encodes as the varuint `81 80 c1 06`.
2. The container version is `65`. A decoder MUST reject any other version
   with `UnknownContainerVersion`.
3. The role is `0` (verifier) or `1` (prover). A decoder MUST reject any
   other value with `ReservedRole`.
4. `<purpose>` and `<family>` are the encodings that the container user
   defines ([Purpose and Family](#purpose-and-family)).
5. `<transcript>` is the transcript wire of the [Multi-Transcript
   Specification][MULTI-TRANSCRIPT].

The encoding is canonical. A decoder MUST reject an input that breaks one
of these rules:

- a varuint is not minimal
- a public value tag is not `0` or `1`
- a reference is not valid UTF-8
- a cap of [Caps](#caps) is exceeded
- the transcript does not decode under the role of the container
- octets follow the transcript
- the sigil is a removed sigil (`RemovedSigil`)

Two encodings of one Multiproof are equal only when they are equal byte for
byte.

### [Roles](#roles)

The role sets the command set of the transcript:

- A **prover** transcript holds at least one generation command, `sign` or
  `encapsulate`. It ends with exactly one value on the stack, the proof
  data.
- A **verifier** transcript holds at least one check command.

The [Multi-Transcript Specification][MULTI-TRANSCRIPT] states the command
set of each role and the stack-shape check. A container whose transcript
does not fit its role rejects at decode.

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
(`0`) and `KeyPublication` (`1`), and its families `Signature` (`0`) and
`Mpcith` (`1`), as varuints.

### [Public Values](#public-values)

The public values are an ordered list. The command `push(i)` pushes the
value at index `i`.

- A **bytes** value pushes its bytes unchanged.
- A **reference** value pushes the bytes that the `Context` resolves for its
  name. A name that does not resolve stops the run with an error.

A reference is a UTF-8 name of at most 256 octets. This specification gives
a reference no meaning. Each `Context` defines its own name space, and it
MUST document how each name resolves.

A `Context` that verifies authorization MUST resolve the names of
authorizing keys against committed state. A proposal can then not replace
the key that authorizes it. A name that reads proposed state MUST be
distinct from a name that reads committed state.

### [The Transcript](#the-transcript)

The transcript is the last field of the container. Its wire, its command
table, its role rules, and its stack-shape check are those of the
[Multi-Transcript Specification][MULTI-TRANSCRIPT].

The verifier transcript of a proof MUST come from policy, for example a
lock of a provenance log. It MUST NOT come from the proof data. Proof data
reaches a verifier run only through references.

### [Caps](#caps)

| Item | Cap |
|------|-----|
| public values | 256 |
| octets in one public value | 1 MiB |
| octets in one reference | 256 |
| commands in a transcript | 256 |
| stack depth | 256 |
| `squeeze` length | 1024 |

A decoder also caps the total decoded size of a container. The cap of an
implementation is a published constant (`MAX_DECODED_SIZE` in the
reference implementation).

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
3. `evaluate` runs the commands of the transcript in order. It returns
   `Ok` when no command fails with an error and no stack violation occurs.
4. A stack violation is a pop on an empty stack (`StackError::Underflow`) or
   a push above the depth cap (`StackError::Overflow`).
5. A `Context` MUST stop with an error on a command that it does not know.

The stack holds byte strings and check results. A `Context` MAY tag a
byte string, for example to mark a `squeeze` output as a challenge. The
`sign` command MUST accept only a challenge from the same run.

### [The Crypto Provider and Check Results](#the-crypto-provider-and-check-results)

The `CryptoProvider` supplies the cryptographic operations:

```rust
pub trait Verdict { fn passed(&self) -> bool; }
pub trait CryptoProvider {
    type Check: Verdict;
    type Error: std::error::Error + 'static;
    // hash, sign, encapsulate, and one method for each check
}
```

1. The provider methods take byte strings. A method with more than three
   inputs takes one input structure.
2. The provider resolves key handles to the secret keys that it holds. No
   secret enters the stack, the container, a log line, or an error message.
3. A check method returns a check result of type `Check`. Its `Verdict`
   tells the `Context` whether the check passed.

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
The reference implementation also gives two serde forms:

- A human-readable serializer gets a structure of named fields. Byte
  strings in it are multibase-encoded strings.
- A binary serializer gets the canonical wire bytes.

The multibase string form of a Multiproof is the multibase encoding of the
canonical wire bytes.

## [Examples](#examples)

### [A Detached-Signature Prover and Verifier](#a-detached-signature-prover-and-verifier)

This example shows a prover and a verifier that bind a signature to a
message that the `Context` resolves under the name `message`. The purpose
and the family are varuint ids of the container user.

The prover Multiproof:

```
role:          prover (1)
public values: 0 bytes     "message"
               1 reference message
               2 bytes     "sign-message"
               3 bytes     varuint 64
               4 bytes     key handle "signer"
transcript:    push(0) push(1) absorb
               push(2) push(3) squeeze
               push(4) sign
```

The run absorbs the message, squeezes a 64-octet challenge, and signs the
challenge with the key that the handle `signer` names. The final stack
holds one value, the signature. The producer stores the signature where
the verifier `Context` resolves the name `proof`.

The verifier Multiproof:

```
role:          verifier (0)
public values: 0 reference proof
               1 bytes     "message"
               2 reference message
               3 bytes     "sign-message"
               4 bytes     varuint 64
               5 bytes     the signer public key
transcript:    push(0)
               push(1) push(2) absorb
               push(3) push(4) squeeze
               push(5) check_detached_signature
```

The run pushes the signature first. It absorbs the same message and
squeezes the same challenge. It pushes the public key and runs the check.
The stack before the check is `[signature, challenge, public-key]`, which
is the operand order of `check_detached_signature`.

## [Annex](#annex)

### [Design Notes](#design-notes)

The container separates the proof object from its meaning. The container
fixes the wire, the roles, the stack commands, and the evaluation rules
that every user shares. The user fixes what a purpose, a family, and a
reference name mean, which keys a provider accepts, and how check results
order competing proofs.

The verifier transcript is policy. A provenance log, for example, stores
its verifier Multiproofs as locks in its entries, and it signs them as
part of those entries. A proposer supplies only proof data. The proof data
gets its meaning only from the checks of the verifier transcript, and the
verifier reaches it only through references.

The transcript language is bounded. It has no jump, loop, call, or
recursion, and a run executes at most 256 commands. Every run halts, and
the stack shape is known at decode time. The [Multi-Transcript
Specification][MULTI-TRANSCRIPT] states these properties.

[0]: https://cryptid.tech
[1]: https://github.com/cryptidtech/provenance-specifications/
[2]: https://github.com/multiformats/multiformats
[3]: https://github.com/CommunitySpecification/1.0
[MULTIFORMATSREADME]: https://github.com/multiformats/unsigned-varint/blob/master/README.md
[MULTIFORMATSTABLE]: https://github.com/multiformats/multicodecs/blob/master/table.csv
[PROVENANCE-LOGS]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/provenance-logs.md
[MULTI-TRANSCRIPT]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-transcript.md
