# Multi-Transcript Specification
**Version: 0.3.0** \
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
    1. [Normative Framing](#normative-framing)
    2. [The Program Container](#the-program-container)
    3. [The Public-Input Block](#the-public-input-block)
    4. [The Instruction Table](#the-instruction-table)
    5. [Role Restrictions](#role-restrictions)
    6. [Caps](#caps)
    7. [Generic Data Ids](#generic-data-ids)
    8. [The Canonical Default Program](#the-canonical-default-program)
    9. [The Two-Stage Run Handoff](#the-two-stage-run-handoff)
    10. [The Producer Builder](#the-producer-builder)
    11. [Security Rules](#security-rules)
    12. [Protocol Context](#protocol-context)
4. [Annex](#annex)
    1. [The Multicodec Table Rows](#the-multicodec-table-rows)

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

The Multi-Proof verifier executes a program. The program is the container of
this specification: a sigil, a role, and a list of instructions that encodes
one run of the verification. The verifier form drives the verification
pipeline of the [Multi-Proof Specification][MULTIPROOF] over the evidence it
verifies, and the paired prover form records the deposit table the
verifier run opens. The container carries no host assumption: its
instructions name every value through opaque data ids, and the program never
names a host structure.

The [Multi-Proof Specification][MULTIPROOF] (0.5.0) normatively references
this document for the program container instead of carrying the program text
inline. This document supersedes the transcript absorb-list prose of that
specification.

### [Current Status](#current-status)

This draft defines the program container of the Multi-Proof verifier: the
two program forms and their sigils, the sixteen defined instructions, the
role restrictions, the caps, the generic data ids, the canonical default
program, the two-stage run handoff, the producer builder, the security
rules, and the protocol context. Version 0.2.0 amends this specification:
the prover programs become push-only and tag 2 is removed, the handoff
carries the deposit table, the verifier programs gain the public-input
block and the six zoo instructions, and the derive operation leaves the
design while the producer builder replaces it. Version 0.3.0 amends this
specification again: the `or` verdict connective enters at tag 17, the
retired `check-evidence` instruction and its declared-slot semantics
leave the design with tag 8 failing closed at decode, and the checks run
one after another under the explicit-step model. This release has no
compatibility path.

The two forms are the prover program `0xd04010` and the verifier program
`0xd04011`, each one sigil, one role, and one instruction list. The
instruction table carries seventeen instructions, and the tag values 0,
1, and 3 through 17 are fixed by this version. The prover form carries
`push` only, and the verifier form carries `open`, `absorb`, `challenge`,
the checks, the six zoo instructions, and the `or` verdict connective. The caps bound the container
and its run: at most 256 instructions, 256-octet data ids, 128-octet
labels, 1024-octet challenge squeezes, and a 1 MiB value cap, every cap
rejecting its container before execution.

The data ids resolve from the run context: the multiproof attributes, the
position fields, key-value paths such as `/entry/`, caller-supplied byte
material, the values of a verifier container's public-input block, and
the values a prover run deposited earlier. The canonical default program
is the fourteen labeled absorb steps of the statement derivation in
exactly their order, and the XEdDSA suite rule adds
`montgomery-public-key` and `edwards-public-key` after the base fourteen
and before the challenge squeeze. The handoff carries the deposit table
only, and the verifier run re-traces its absorb list itself. The producer
builder traces the verifier program's absorb list against the producing
context and squeezes the challenge the program's `challenge` instruction
names. Verifier programs originate only in signed policy data and never
in a proofs map, unknown and removed tags fail closed, `check-signature`
accepts only the challenge the run recorded, and the digest rules pin the
program bytes a policy descriptor carries. The protocol context states
protocol version 2, the sponge mode label `b"sponge-mode"`, and the
freshness domain `b"wacc-pop-freshness-v3"`.

### [Normative References](#normative-references)

The `varuint` and `varbytes` framings of this document are the
unsigned-varint framing of the [multiformats unsigned-varint
specification][MULTIFORMATS-VARINT].

The sigils of this document, `prover-program 0xd04010` and
`verifier-program 0xd04011`, are entries of the [multiformats multicodec
table][MULTIFORMATS-TABLE]. The two rows are pending table allocation;
Annex [The Multicodec Table Rows](#the-multicodec-table-rows) records them.

The [Multi-Proof Specification][MULTIPROOF] defines the evidence container
the programs run over, the verification pipeline the verifier program
drives, the proof families the `verify-family` instruction dispatches, and
the update record, the freshness derivation, and the digest rules the
checks and the pins bind against.

The [Provenance Logs Specification][PROVENANCE-LOGS] defines the key-value
paths and the `/entry/` conventions the generic data id resolution names.

### [Terms and Definitions](#terms-and-definitions)

**Program**
: The instruction container of this specification: a sigil, a role, and a
  list of instructions; the two forms are the prover program and the
  verifier program.

**Instruction**
: One step of a program: a tag and its varbytes argument bytes.

**Executor**
: The runtime that decodes a program container and runs its instructions
  over one run context: the evidence container, the update record, the log
  state behind the key-value paths, the caller-supplied byte material, and
  the values a prover run deposited.

**Data id**
: The opaque identifier an `absorb` or `push` instruction carries; the
  executor resolves it from the run context.

**Deposit table**
: The record of the values a prover run deposits through its `push`
  instructions. The deposit table is the only state transfer between the
  prover run and the verifier run.

**Public-input block**
: The optional trailing table of a verifier container that carries the
  program's public-input values. Each value is one varbytes the block
  frames.

**Producer builder**
: The producing-side operation that traces a verifier program's absorb
  list against a producing context, squeezes the challenge the program's
  `challenge` instruction names, and emits the proof bytes and the prover
  container.

**Policy descriptor**
: The signed policy object that carries program bytes and their digest.

## [Specification](#specification)

### [Normative Framing](#normative-framing)

The program container is the instruction encoding the Multi-Proof verifier
executes. A verification of the [Multi-Proof Specification][MULTIPROOF]
runs two programs of this specification over one evidence container: the
prover program records the deposit table, and the verifier program drives
the verification pipeline over the same evidence.

The [Multi-Proof Specification][MULTIPROOF] (0.5.0) normatively references
this document for the program container instead of carrying the program
text inline. The labels, the order, and the challenge specification of the
statement derivation are normative here, and the values and framings the
steps carry stay the [Multi-Proof Specification][MULTIPROOF]'s. This
document supersedes the transcript absorb-list prose of that
specification: where the two documents describe the absorb sequence, this
document governs.

An implementation of the Multi-Proof verifier MUST execute the program
container as this document defines it, and an implementation that produces
programs MUST produce containers this document decodes.

### [The Program Container](#the-program-container)

A program container encodes as the following construction:

```
<program> ::= <sigil> <varuint role> <varuint instruction count>
              N(<instruction>) [<public-input block>]

<public-input block> ::= <varuint count> N(<varbytes>)

<instruction> ::= <tag> <varbytes args>

<varbytes> ::= <varuint> N(OCTET)
```

The sigil is the prover-program sigil `0xd04010` or the verifier-program
sigil `0xd04011`. Each sigil encodes as a canonical varuint: the prover
sigil is the four octets `90 80 c1 06`, and the verifier sigil is the four
octets `91 80 c1 06`. An input whose first varuint is neither sigil
encodes no program and rejects.

The role is the varuint that distinguishes the two forms: the role of a
prover program is 1, and the role of a verifier program is 0. The role
MUST equal the role its sigil names, and its value octets MUST be the
canonical (minimal-length) varuint encoding of that role; a container
whose role disagrees with its sigil rejects at decode. Both roles encode
in one octet: `0x01` for a prover and `0x00` for a verifier.

The instruction count is a varuint: the number of instructions that follow
it. At most 256 instructions fit a container ([Caps](#caps)).

Every instruction is one tag followed by one varbytes argument blob: the
tag names the instruction of [The Instruction
Table](#the-instruction-table), and the varbytes prefix frames the
argument fields. An instruction with no argument fields carries the empty
blob. The encoding is canonical: every varuint of the container is
minimal-length, and two encodings of one program are equal only when they
are byte-for-byte equal.

After the last instruction the count names, the input may carry one
public-input block. A verifier program MAY carry one public-input block,
and a prover program MUST NOT carry one: any octets after the last
instruction MUST parse as the public-input block
([The Public-Input Block](#the-public-input-block)), and a prover
container with trailing octets rejects at decode. The block rides the
container bytes, and so it rides the digest the policy descriptor pins
([Security Rules](#security-rules)).

A canonical decoder MUST enforce all of the following and MUST reject any
input that violates one of them:

- the first varuint is one of the two sigils of this specification;
- the role is 0 or 1 and equals the role its sigil names;
- the instruction count is at most 256;
- the framing of the count and of every instruction stays inside the
  input: a claimed argument length that overruns the available input
  rejects;
- every tag is a defined tag of [The Instruction
  Table](#the-instruction-table), and its argument framing is the framing
  that table states;
- the caps of [Caps](#caps) hold;
- any octet after the last instruction the count names is a public-input
  block octet of a verifier program: a verifier program carries at most
  one well-formed public-input block, a prover program carries none, and
  trailing octets that do not parse as a public-input block reject.

### [The Public-Input Block](#the-public-input-block)

A verifier program MAY carry one public-input block after its last
instruction ([The Program Container](#the-program-container)). The block
carries at most 256 public-input values, and each value is one varbytes.
The values are addressable as data ids of the form `public:<n>`, where
`n` is the value's zero-based position in the block, and the id octets
are the UTF-8 text of the form `public:<n>`. A data id of that form that
names `n` at or above the block's count rejects at decode, and a data id
of that form that a container with no block references rejects at decode.

A prover program carries no public-input block and no `public:<n>` id: a
prover container that carries a block rejects at decode.

Every verifier program's absorb list starts with the three context
values: the protocol label, the protocol version, and the sponge mode. A
verifier program that carries a public-input block names them first, as
`public:<0>` then `public:<1>` then `public:<2>` in that order. The
block's value 0 is the protocol label octets, value 1 is the
protocol-version octets (the varuint encoding the [Protocol
Context](#protocol-context) defines), and value 2 is the sponge-mode
octets (the active sponge mode id's varuint encoding).

A verifier program that carries no public-input block carries the
canonical statement history of the [Multi-Proof
Specification][MULTIPROOF]: its absorb list is the canonical default
program's list ([The Canonical Default
Program](#the-canonical-default-program)) with the suite steps a suite
rule adds.

The prefix rule fails closed at decode: a verifier program whose absorb
list starts otherwise rejects at decode. This is the non-prefix
rejection.

### [The Instruction Table](#the-instruction-table)

The instructions are the steps of a run. The tag is a varuint. This
version defines the tags 0, 1, and 3 through 17, and it encodes every
defined tag in one octet. Tags 2 and 8 are removed. Unknown, reserved, and
removed tags reject at decode ([Security Rules](#security-rules)). The
defined instructions are:

| Tag | Instruction | Argument fields | Side |
|----:|-------------|-----------------|------|
| 0 | `absorb` | one data id (varbytes) | verifier |
| 1 | `challenge` | label (varbytes), out-length (varuint) | verifier |
| 3 | `open` | none | verifier |
| 4 | `check-freshness` | none | verifier |
| 5 | `check-path` | none | verifier |
| 6 | `check-key` | none | verifier |
| 7 | `check-signature` | key id (varbytes), label (varbytes) | verifier |
| 9 | `verify-family` | family id (varuint), material ids (varbytes) | verifier |
| 10 | `push` | one data id (varbytes) | prover |
| 11 | `and` | two step references (varuint, varuint) | verifier |
| 12 | `push-data` | one path (varbytes) | verifier |
| 13 | `push-proof` | one path (varbytes), expected type (varbytes) | verifier |
| 14 | `push-vlad-signature` | none | verifier |
| 15 | `check-combined-signature` | one key id (varbytes) | verifier |
| 16 | `check-detached-signature` | one key id (varbytes) | verifier |
| 17 | `or` | two step references (varuint, varuint) | verifier |

**`absorb` (0)**
: The argument field is one data id, varbytes-framed. The verifier run
  absorbs the value the executor resolves for that id
  ([Generic Data Ids](#generic-data-ids)) under that id as its label, and
  the resolved value is subject to the value cap of [Caps](#caps).

**`challenge` (1)**
: The argument fields are a label, varbytes-framed, and an out-length,
  varuint. The run re-absorbs the label framing, squeezes `out-length`
  octets of challenge, and records the squeeze under the label.

**`open` (3)**
: The instruction carries no argument fields. The verifier run opens the
  deposit table its paired prover run deposited ([The Two-Stage Run
  Handoff](#the-two-stage-run-handoff)). An open that finds no deposit
  table, or a malformed one, fails closed. A verifier program that
  carries `open` carries it as its first instruction, and no other
  instruction may precede it: the verifier absorbs start after the open.

**`check-freshness` (4)**
: The instruction carries no argument fields. The run checks the
  statement's freshness attribute against the position-derived digest:
  the freshness check of the [Multi-Proof Specification][MULTIPROOF].

**`check-path` (5)**
: The instruction carries no argument fields. The run binds the statement
  to the key path: the path binding check of the [Multi-Proof
  Specification][MULTIPROOF].

**`check-key` (6)**
: The instruction carries no argument fields. The run binds the statement
  to the published key: the key binding check of the [Multi-Proof
  Specification][MULTIPROOF].

**`check-signature` (7)**
: The argument fields are a key id, varbytes-framed, and a label,
  varbytes-framed. The label MUST name the challenge the run recorded,
  and the recorded squeeze MUST carry 32 octets. The key the executor
  resolves for the key id binds the evidence container's canonical
  public-key attribute, and a verifier program that carries a
  public-input block pins that key once more: the key equals at least one
  declared public-input value. The check consumes the first unconsumed
  pushed signature material of the run's ledger — the material a
  `push-proof` with the expected type `multisig` pushed — and verifies it
  over the recorded challenge under the resolved key: the material's
  embedded message MUST be empty, so it signs the squeeze alone. A check
  that fails returns the material it consumed to the run's ledger
  ([Security Rules](#security-rules)).

**`verify-family` (9)**
: The argument fields are the family id, varuint, and the material ids,
  one varbytes blob. The run dispatches the family proof verification:
  the family id names the proof family, and the material ids name the key
  material the verification consumes. The family rule sets are the
  [Multi-Proof Specification][MULTIPROOF]'s.

**`push` (10)**
: The argument field is one data id, varbytes-framed. The prover run
  deposits a resolved or container-carried value into the deposit table a
  later stage consumes: the executor resolves the data id as for
  `absorb`, and the deposited value is the value the resolution yields or
  a value the evidence container carries. The value is subject to the
  value cap of [Caps](#caps), and the deposited value leaves the run only
  through the deposit table ([The Two-Stage Run
  Handoff](#the-two-stage-run-handoff)). The pushed values carry
  to-be-verified data only ([Security Rules](#security-rules)).

**`and` (11)**
: The argument fields are two step references, varuint each. Each
  reference is the zero-based instruction position of a check instruction
  (`check-freshness`, `check-path`, `check-key`, `check-signature`,
  `check-combined-signature`, or
  `check-detached-signature`) that precedes the `and` step in the same
  program. The `and` instruction succeeds only when both referenced
  checks succeeded in this run. It is the verdict connective of the zoo
  checks: a verifier program that carries `check-combined-signature` or
  `check-detached-signature` ends with an `and` or an `or` verdict whose
  operands are the checks the verdict composes. The run's consumed check
  count is the count of its failed checks
  ([The Two-Stage Run Handoff](#the-two-stage-run-handoff)).

**`push-data` (12)**
: The argument field is one path, varbytes-framed. The run pushes the
  value bound to that key-value path of the run context into the run's
  data ([Generic Data Ids](#generic-data-ids)). The value is subject to
  the value cap of [Caps](#caps), and the pushed values carry
  to-be-verified data only ([Security Rules](#security-rules)).

**`push-proof` (13)**
: The argument fields are one path, varbytes-framed, and one expected
  type, varbytes-framed. The run resolves the path to a proof payload,
  binds the payload to the expected type it names, and pushes it. A
  payload that does not carry the expected type fails the instruction
  fail-closed, and the pushed values carry to-be-verified data only
  ([Security Rules](#security-rules)).

**`push-vlad-signature` (14)**
: The instruction carries no argument fields. The run pushes the VLAD's
  own signature: the combined signature that commits the executing
  container's identity. The pushed values carry to-be-verified data only
  ([Security Rules](#security-rules)).

**`check-combined-signature` (15)**
: The argument field is one key id, varbytes-framed. The key id MUST be a
  public-input id of the form `public:<n>` ([The Public-Input
  Block](#the-public-input-block)), and a key id that names a prover
  deposit, a path, or any other source rejects. The check verifies the
  pushed combined signature (the one `push-vlad-signature` pushes): its
  embedded message MUST be non-empty and MUST equal the executing
  container's canonical verifier-container bytes byte for byte, and the
  comparison fails closed. The signature verifies under the key the key
  id resolves to, and that key comes from the public-input block — never
  from the deposits.

**`check-detached-signature` (16)**
: The argument field is one key id, varbytes-framed, with the same
  public-input rule as `check-combined-signature`. The check verifies the
  pushed detached signature: its embedded message MUST be empty, and an
  embedded message rejects. The expected message is the run's own
  re-derived squeeze, the challenge squeeze the run's program recorded
  before the check ([The Two-Stage Run
  Handoff](#the-two-stage-run-handoff)). A verifier program that carries
  `check-detached-signature` carries a `challenge` instruction before it,
  and a run with no recorded squeeze fails the check.

**`or` (17)**
: The argument fields are two step references, varuint each, with the
  same reference rules as `and`: each reference is the zero-based
  instruction position of a check instruction that precedes the `or`
  step in the same program. The `or` instruction succeeds when either
  referenced check succeeded in this run, and it fails when both
  referenced checks failed. A referenced check that failed returned the
  pushed value it consumed to the run's ledger, so the other referenced
  branch can consume the same material, and a check that follows the
  verdict can try it. The `or` verdict's success masks the failures its
  referenced checks recorded, and a run whose closing verdict composes
  true reports that verdict's declared check position ([The Two-Stage
  Run Handoff](#the-two-stage-run-handoff)).

### [Role Restrictions](#role-restrictions)

The two forms restrict the instruction set each carries. The prover form
carries `push` only. The verifier form carries `open`, `absorb`,
`challenge`, `check-freshness`, `check-path`, `check-key`,
`check-signature`, `verify-family`, `and`, `push-data`,
`push-proof`, `push-vlad-signature`, `check-combined-signature`,
`check-detached-signature`, and `or`.

A prover program MUST NOT carry any other instruction, and a verifier
program MUST NOT carry `push`. An instruction outside its side's set
rejects at decode, before any instruction of the container executes. A
prover container with any instruction other than `push` rejects at
decode.

`absorb` is verifier-only. The prover form never absorbs: the producer
builder traces the verifier program's absorb list instead ([The Producer
Builder](#the-producer-builder)). The prover run records the deposit
table and never squeezes or checks, and the verifier run consumes the
deposit table, re-traces the absorb list itself, and never produces one.

### [Caps](#caps)

The caps bound a program container and its run:

- the instruction count is at most 256;
- a data id is at most 256 octets;
- a label is at most 128 octets;
- the out-length of one challenge squeeze is at most 1024 octets;
- a value an instruction absorbs or pushes is at most 1 MiB.

The data-id cap applies to the data ids of `absorb` and `push`. The path
fields of `push-data` and `push-proof` and the key ids of
`check-signature`, `check-combined-signature`, and
`check-detached-signature` cap at 256 octets as data ids. The label cap
applies to the label of `challenge` and to the label of
`check-signature`, and the expected-type field of `push-proof` caps at
128 octets as a label. A public-input block carries at most 256 values,
and each value is subject to the 1 MiB value cap the same way an
absorbed or pushed value is.

Every cap rejects its container before execution: the caps that are
properties of the decoded bytes — the instruction count, the id lengths,
the label lengths, and the squeeze out-length — reject at decode, and a
value that exceeds the 1 MiB cap rejects the run before the instruction
that absorbs or pushes it takes effect.

The 1 MiB value cap bounds the values of the run's own data ids. The
`attributes` and `statement` steps of the canonical default program
absorb the proof-free framings of the container under verification, and
those two framings escape the value cap: the [Multi-Proof
Specification][MULTIPROOF] bounds each attribute value at 16 MiB and the
container's decoded size at 16 MiB, and the framings are made of those
bounded parts.

### [Generic Data Ids](#generic-data-ids)

A data id is opaque to the container. A data id carries no host
assumption: the container assigns no codec, no code, and no structure to
an id, and the program never names VLADs, provenance logs, or any host
structure.

The executor resolves a data id from the run context. The sources are:

- the multiproof attributes — the attribute values of the evidence
  container the run verifies;
- the position fields — the position values of the update record;
- the key-value paths — paths over the log state, such as the `/entry/`
  paths of the [Provenance Logs Specification][PROVENANCE-LOGS];
- the caller-supplied byte material — byte material such as content
  hashes that the run's caller supplies;
- the public-input block — the values the container's public-input table
  carries, addressed as `public:<n>` ([The Public-Input
  Block](#the-public-input-block));
- the values a prover run deposited earlier — the pushed values that
  arrived through the `open` of the handoff.

A data id the executor cannot resolve from its run context fails the run
fail-closed.

### [The Canonical Default Program](#the-canonical-default-program)

The canonical default program is the verifier program of the statement
derivation: the absorb list of fourteen labeled steps below and the
default challenge step after it. The producer builder traces the same
absorb list against the producing context and squeezes the same
challenge, and the paired prover program is push-only ([The Producer
Builder](#the-producer-builder)). The canonical default program carries
no public-input block, and its first three steps absorb the context
values, so it meets the prefix rule through its built-in steps ([The
Public-Input Block](#the-public-input-block)).

The canonical absorb list carries fourteen `absorb` instructions, one per
labeled step of the statement derivation, in exactly the following order:

1. `protocol` — the protocol label;
2. `version` — the varuint encoding of the protocol version, 2
   ([Protocol Context](#protocol-context));
3. `sponge-mode` — the mode step; its label is the octet label
   `b"sponge-mode"`, and it absorbs the active sponge mode id;
4. `proof-codec` — the varuint octets of the statement's proof-system
   codec;
5. `proof-role` — the varuint octets of the container's role field;
6. `key-algorithm` — the key-algorithm attribute value octets;
7. `public-key` — the public-key attribute value octets;
8. `subject` — the subject attribute value octets;
9. `key-purpose` — the key-purpose attribute value octets;
10. `context` — the context attribute value octets;
11. `attributes` — the attribute remainder of the statement;
12. `freshness` — the freshness attribute value octets;
13. `scheme-suite` — the scheme-suite attribute value octets;
14. `statement` — the statement framing.

The absorb list ends, and the default challenge step follows it: the
canonical default program closes with one `challenge` instruction, the
label `b"sign-message"` and the out-length `32`, and the recorded
squeeze of that label is the challenge the signature checks pair
([Security Rules](#security-rules)).

Every label is its name as UTF-8 octets, except the mode step, which
emits the octet label `b"sponge-mode"`. The attribute steps resolve from
the attribute table the [Multi-Proof Specification][MULTIPROOF] defines,
the `proof-role` step resolves from that specification's container
header role field, the `attributes` and `statement` steps carry that
specification's
proof-free framings, and the order of the fourteen steps is mandatory: a
program that carries the steps in another order, that drops a step, or
that adds a step at another position is not a program over this
derivation.

The XEdDSA suite adds two absorb steps after the base fourteen by suite
rule, before the challenge squeeze: `montgomery-public-key` — the
published X25519 coordinate — and then `edwards-public-key` — the
compressed Edwards form. A run over a statement of the XEdDSA suite
carries the two steps in that position and keeps the default challenge
step. The mpcith family's suite rule keeps the base fourteen and
squeezes instead the shared `mpcith-seed` challenge — the label
`b"mpcith-seed"` and the out-length `32`, the engine's `fs_seed` binding
input the suite layer pairs with the blake3 statement digest over the
exact statement octets — so a statement of that family carries no
`sign-message` squeeze. The XEdDSA suite rule and the mpcith family
suite rule are the two suite rules this version defines.

### [The Two-Stage Run Handoff](#the-two-stage-run-handoff)

One verification runs two stages: one prover run followed by one
verifier run over the same evidence, the same update record, and one
program pair.

- The prover run executes the prover program. It resolves its `push`
  data ids and records the deposit table. The deposit table is the only
  state transfer between the runs.
- The verifier run executes the verifier program. A verifier run that
  carries `open` opens the deposit table as its first instruction. A
  verifier program with no `open` opens nothing and consumes no
  deposits. The verifier run re-traces its program's absorb list itself,
  squeezes its challenges from its own re-traced history, and runs its
  checks in program order.

Only the deposit table transfers between the two runs. An open against a
missing deposit table fails closed. The challenges the verifier run
squeezes derive from its own re-traced absorb history, and
`check-signature` accepts only a challenge the run recorded ([Security
Rules](#security-rules)).

The checks run one after another in program order. The run does not
abort at a failed check: the run keeps executing, and a failed check
consumes one from the run's check count. A check that consumes pushed
signature material and fails returns the value it consumed to the run's
ledger, so the other branch of an `or` verdict, or a check that follows,
can consume the same material. The run's consumed check count is the
count of its failed checks, and the declared check position of the check
that succeeded is the count of the checks that failed before it. The
`and` and `or` instructions are the verdict connectives over the
references the run's checks recorded.

A verdict that composes a succeeded verdict over its referenced check
positions masks the failures those referenced checks recorded: a branch
failure that the composition satisfied carries into no rejection, and
the run rejects when the verdicts leave a failure unmasked or a check
that no verdict references failed. The run's rejection reason is the
first failure the verdicts left unmasked, and a run whose closing
verdict composes true reports the closing verdict's declared check
position, the count of the checks that failed before the succeeded
check the closing verdict's composition reports.

### [The Producer Builder](#the-producer-builder)

The producing side mints its proof bytes through the producer builder,
and the derive operation is removed. The builder takes the verifier
container, then the push-only prover program, then the producing
context, then the keys. Its build returns a result and rejects missing
inputs and wrong types: a wrong-role container, a non-`push` instruction
in the prover program, an unresolvable id, a missing `challenge`
instruction, and a sponge-mode mismatch.

The builder executes the verifier program's absorb list in order against
the producing context and reads the challenge specification — the label
and the out-length — from the verifier program's `challenge`
instruction. The builder traces the same verifier program the verifier
run executes, so the producer and verifier absorb histories are
byte-identical by construction, no absorb list diff runs anywhere, and a
prover-chosen absorb sequence never enters: the prover program carries
no absorb steps.

The builder traces under the sponge mode the verifier program's context
prefix carries, the prefix's third context value ([The Public-Input
Block](#the-public-input-block)), and a builder that traces in another
mode rejects.

### [Security Rules](#security-rules)

Verifier programs originate only in signed policy data, and never in a
proofs map. The challenge program of the container under verification
rides the verifier container's payload, and the lock-side containers of
the [Provenance Logs Specification][PROVENANCE-LOGS] ride the entry
fields that specification defines; the proofs map of an evidence carries
evidence, not policy, and no program. An executor MUST NOT execute a
verifier program whose origin is neither the container under
verification nor signed policy data.

Unknown and removed tags fail closed: a tag outside the defined set
rejects at decode, a tag a later version removes rejects the same way,
and no removed or unknown tag decodes into a no-op.

`check-signature` accepts only the challenge the run recorded: the label
the instruction names MUST name a challenge a `challenge` instruction of
the same run squeezed, and the recorded bytes are the only bytes the
signature check verifies. A label with no recorded challenge rejects, and
a challenge another run recorded is not this run's recorded challenge.

The zoo checks of [The Instruction Table](#the-instruction-table) carry
three rules. A key operand of `check-combined-signature` or
`check-detached-signature` MUST resolve from a public-input id of the
`public:<n>` form, and a key id that names a prover deposit rejects. The
pushed values — the values the `push`, `push-data`, `push-proof`, and
`push-vlad-signature` instructions introduce — carry to-be-verified data
only. Verification keys, expected messages, and success-defining values
come from the public-input block and the re-traced absorb history, and a
program that takes them from the deposits rejects fail-closed. A combined
multisig signature is admissible only as a container-internal identity
commit, the identity commit the executing container's own bytes bind, and
evidence payloads stay detached.

The digest rules produce the program digest a policy descriptor pins: the
digest is blake3 by default and SHA2-256 under the `fips` configuration,
the same two rules the pinned digests of the [Multi-Proof
Specification][MULTIPROOF] run under. A policy descriptor carries the
program bytes and their digest; the pin check computes the digest over
the bytes it is about to execute and compares the two. A program whose
digest does not match its descriptor's digest rejects before execution.

Every rejection of this document fails closed.

### [Protocol Context](#protocol-context)

The protocol context of this version names three values:

- the protocol version is 2: the `version` step of [The Canonical Default
  Program](#the-canonical-default-program) absorbs the varuint encoding
  of 2;
- the sponge mode labels state `b"sponge-mode"`: the mode absorb step's
  label is the 11 octets `b"sponge-mode"` in every sponge mode, and the
  sponge modes themselves are the [Multi-Proof Specification][MULTIPROOF]'s;
- the freshness domain is `b"wacc-pop-freshness-v3"`: the freshness
  derivation runs under that domain, and the derivation's inputs, its
  framing, and its check stay the [Multi-Proof
  Specification][MULTIPROOF]'s.

## [Annex](#annex)

### [The Multicodec Table Rows](#the-multicodec-table-rows)

This specification requests two rows of the [multiformats multicodec
table][MULTIFORMATS-TABLE]:

| Row | Value |
|-----|-------|
| `prover-program` | `0xd04010` |
| `verifier-program` | `0xd04011` |

The two rows are pending table allocation. Until the table allocates
them, the two values are this specification's own sigils of [The Program
Container](#the-program-container), and their wire forms are the varuint
encodings `0x9080c106` and `0x9180c106`.

[0]: https://cryptid.tech
[1]: https://github.com/cryptidtech/provenance-specifications/
[2]: https://github.com/multiformats/multiformats
[3]: https://github.com/CommunitySpecification/1.0
[MULTIFORMATS-VARINT]: https://github.com/multiformats/unsigned-varint
[MULTIFORMATS-TABLE]: https://github.com/multiformats/multicodec
[MULTIPROOF]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-proof.md
[PROVENANCE-LOGS]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/provenance-logs.md
