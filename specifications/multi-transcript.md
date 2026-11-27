# Multi-Transcript Specification
**Version: 0.1.0** \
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
    3. [The Instruction Table](#the-instruction-table)
    4. [Role Restrictions](#role-restrictions)
    5. [Caps](#caps)
    6. [Generic Data Ids](#generic-data-ids)
    7. [The Canonical Default Program](#the-canonical-default-program)
    8. [The Two-Stage Run Handoff](#the-two-stage-run-handoff)
    9. [Derivation](#derivation)
    10. [Security Rules](#security-rules)
    11. [Protocol Context](#protocol-context)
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
verifies, and the paired prover form produces the sealed run state the
verifier run opens. The container carries no host assumption: its
instructions name every value through opaque data ids, and the program never
names a host structure.

The [Multi-Proof Specification][MULTIPROOF] (0.4.0) normatively references
this document for the program container instead of carrying the program text
inline. This document supersedes the transcript absorb-list prose of that
specification.

### [Current Status](#current-status)

This draft defines the program container of the Multi-Proof verifier: the
two program forms and their sigils, the eleven defined instructions, the
role restrictions, the caps, the generic data ids, the canonical default
program, the two-stage run handoff, derivation, the security rules, and
the protocol context. This is the first version of this specification.

The two forms are the prover program `0xd04010` and the verifier program
`0xd04011`, each one sigil, one role, and one instruction list. The
instruction table carries eleven instructions, and the tag values 0
through 9 are fixed by this version. The prover form carries `absorb`,
`seal`, and `push`; the verifier form carries `absorb`, `challenge`,
`open`, and the checks. The caps bound the container and its run: at most
256 instructions, 256-octet data ids, 128-octet labels, 1024-octet
challenge squeezes, and a 1 MiB value cap, every cap rejecting its
container before execution.

The data ids resolve from the run context: the multiproof attributes, the
position fields, key-value paths such as `/entry/`, caller-supplied byte
material, and the values a prover run deposited earlier. The canonical
default program is the fourteen labeled absorb steps of the statement
derivation in exactly their order, and the XEdDSA suite rule adds
`montgomery-public-key` and `edwards-public-key` after the base fourteen
and before the challenge squeeze. The handoff carries the challenge
checkpoint plus the pushed values. Derivation is the only source of a
prover program, and the checkpoint pairing of the two-stage handoff
pins the absorb sequence a run squeezes its challenges over. Verifier
programs originate
only in signed policy data and never in a proofs map, unknown and removed
tags fail closed, `check-signature` accepts only the challenge the run
recorded, and the digest rules pin the program bytes a policy descriptor
carries. The protocol context states protocol version 2, the sponge mode
label `b"sponge-mode"`, and the freshness domain
`b"wacc-pop-freshness-v3"`.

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
drives, the proof families the `verify-family` instruction dispatches, the
multi-check declaration the `check-evidence` instruction serves, and the
update record, the freshness derivation, and the digest rules the checks
and the pins bind against.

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

**Seal id**
: The opaque identifier the seal/open handoff addresses a sealed run state
  by.

**Sealed run state**
: The handoff form of a prover run state: the challenge checkpoint plus
  the pushed values, carrying nothing more.

**Derive**
: The operation that produces the paired prover program from the verifier
  program of signed policy data; the only source of a prover program.

**Policy descriptor**
: The signed policy object that carries program bytes and their digest.
## [Specification](#specification)

### [Normative Framing](#normative-framing)

The program container is the instruction encoding the Multi-Proof verifier
executes. A verification of the [Multi-Proof Specification][MULTIPROOF]
runs two programs of this specification over one evidence container: the
prover program produces the sealed run state, and the verifier program
drives the verification pipeline over it.

The [Multi-Proof Specification][MULTIPROOF] (0.4.0) normatively references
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
              N(<instruction>)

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
- no octet follows the last instruction the count names: trailing octets
  reject.

### [The Instruction Table](#the-instruction-table)

The instructions are the steps of a run. The tag is a varuint, and every
defined tag of this version encodes in one octet. This version fixes the
tag values 0 through 9 and defines tag 10; unknown tags reject at decode
([Security Rules](#security-rules)). The defined instructions are:

| Tag | Instruction | Argument fields | Side |
|----:|-------------|-----------------|------|
| 0 | `absorb` | one data id (varbytes) | both |
| 1 | `challenge` | label (varbytes), out-length (varuint) | verifier |
| 2 | `seal` | none | prover |
| 3 | `open` | one seal id (varbytes) | verifier |
| 4 | `check-freshness` | none | verifier |
| 5 | `check-path` | none | verifier |
| 6 | `check-key` | none | verifier |
| 7 | `check-signature` | key id (varbytes), label (varbytes) | verifier |
| 8 | `check-evidence` | one slot id (varbytes) | verifier |
| 9 | `verify-family` | family id (varuint), material ids (varbytes) | verifier |
| 10 | `push` | one data id (varbytes) | prover |

**`absorb` (0)**
: The argument field is one data id, varbytes-framed. The run absorbs the
  value the executor resolves for that id
  ([Generic Data Ids](#generic-data-ids)) under that id as its label, and
  the resolved value is subject to the value cap of [Caps](#caps).

**`challenge` (1)**
: The argument fields are a label, varbytes-framed, and an out-length,
  varuint. The run re-absorbs the label framing, squeezes `out-length`
  octets of challenge, and records the squeeze under the label.

**`seal` (2)**
: The instruction carries no argument fields. The prover run seals its
  run state for handoff: the sealed run state carries the challenge
  checkpoint and the pushed values, and it absorbs nothing more. The
  sealed run state lives under the seal id the run context names.

**`open` (3)**
: The argument field is one seal id, varbytes-framed. The verifier run
  opens the sealed run state carried under that id into its run state. An
  open against a sealed run state that no prover run sealed under the
  named seal id fails closed ([The Two-Stage Run
  Handoff](#the-two-stage-run-handoff)).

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
  varbytes-framed. The named challenge — the challenge the run recorded
  under the label — verifies under the named key, the key the executor
  resolves for the key id ([Security Rules](#security-rules)).

**`check-evidence` (8)**
: The argument field is one slot id, varbytes-framed. The slot id
  addresses one slot of the multi-check declaration, and the declaration
  orders the slots. The declared-slot evidence check fails closed: a
  declared slot whose entry carries the evidence verifies through the
  pipeline, a declared slot with no evidence is a failed check and
  consumes one from the run's check count, and an undeclared slot fails
  closed without consuming a check. The check pairs its verdict with the
  recorded challenge of the pairing
  ([Multi-Proof Specification][MULTIPROOF]).

**`verify-family` (9)**
: The argument fields are the family id, varuint, and the material ids,
  one varbytes blob. The run dispatches the family proof verification:
  the family id names the proof family, and the material ids name the key
  material the verification consumes. The family rule sets are the
  [Multi-Proof Specification][MULTIPROOF]'s.

**`push` (10)**
: The argument field is one data id, varbytes-framed. The run deposits a
  resolved or container-carried value into the run state a later stage
  consumes: the executor resolves the data id as for `absorb`, and the
  deposited value is the value the resolution yields or a value the
  evidence container carries. The value is subject to the value cap of
  [Caps](#caps), and the pushed values leave the run state only through
  the seal ([The Two-Stage Run Handoff](#the-two-stage-run-handoff)).

### [Role Restrictions](#role-restrictions)

The two forms restrict the instruction set each carries. A program form
carries only the instructions of its side:

| Program form | Instructions |
|--------------|--------------|
| prover | `absorb`, `seal`, `push` |
| verifier | `absorb`, `challenge`, `open`, `check-freshness`, `check-path`, `check-key`, `check-signature`, `check-evidence`, `verify-family` |

A prover program MUST NOT carry `open`, `challenge`, `check-freshness`,
`check-path`, `check-key`, `check-signature`, `check-evidence`, or
`verify-family`. A verifier program MUST NOT carry `seal` or `push`. An
instruction outside its side's set rejects at decode, before any
instruction of the container executes.

`absorb` is the one instruction both forms carry: the prover run absorbs
the statement derivation, and the verifier run re-traces it. The prover
side produces a sealed run state and never squeezes or checks, and the
verifier side consumes a sealed run state and never produces one.

### [Caps](#caps)

The caps bound a program container and its run:

- the instruction count is at most 256;
- a data id is at most 256 octets;
- a label is at most 128 octets;
- the out-length of one challenge squeeze is at most 1024 octets;
- a value an instruction absorbs or pushes is at most 1 MiB.

The data-id cap applies to the data ids of `absorb` and `push`, and the
seal id of `open`, the slot id of `check-evidence`, and the key id of
`check-signature` cap the same way. The label cap applies to the label of
`challenge` and to the label of `check-signature`.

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
- the values a prover run deposited earlier — the pushed values that
  arrived through the `open` of the handoff.

A data id the executor cannot resolve from its run context fails the run
fail-closed.

### [The Canonical Default Program](#the-canonical-default-program)

The canonical default program is the verifier program of the statement
derivation: the absorb list of fourteen labeled steps below and the
default challenge step after it. The prover counterpart derives from
it: that form absorbs the same list and seals with the challenge
squeeze the copied specification names ([The Two-Stage Run
Handoff](#the-two-stage-run-handoff)).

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

One verification over one evidence runs in two stages: one prover run
followed by one verifier run over the same evidence, the same update
record, and one program pair.

- The prover run executes the prover program. It absorbs the absorb list
  of the program, the `push` instructions deposit their values into the
  run state, and its `seal` seals the run state for handoff.
- The verifier run executes the verifier program. Its `open` opens the
  sealed run state carried under the seal id, its absorb steps re-trace
  the same absorb list, its `challenge` instructions squeeze the
  challenges from the re-traced state, and its checks run in program
  order.

The sealed run state is the whole handoff: it carries the challenge
checkpoint — the digest of the absorb history the challenges derive from
— plus the pushed values. The handoff is the only state transfer between
the two runs, the sealed run state absorbs nothing more, and the opened
pushed values are what the checks and the family verification consume.
The challenges the verifier run squeezes derive from its own re-traced
absorb history, and `check-signature` accepts only a challenge the run
recorded ([Security Rules](#security-rules)). A verifier open against a
sealed run state that no prover run sealed under the named seal id fails
closed.

### [Derivation](#derivation)

The only source of a prover program is derive over a verifier multiproof:
the derive operation reads the verifier program of the multiproof's
signed policy and produces the paired prover program. No other source
mints a prover program.

Derivation copies the absorb list and the challenge specification
unchanged: the derived prover program carries the same absorb steps under
the same labels in the same order as its policy verifier program, and it
carries no `challenge` instruction ([Role
Restrictions](#role-restrictions)). The challenge specification — the
label and the out-length of the verifier program's `challenge`
instruction — is the specification the prover side squeezes its one
challenge under at its seal: a verifier program with more than one
`challenge` instruction derives the last one's specification, because a
run records the namespace's last squeeze.

The executor diffs no absorb list: the program is the order, and the
checkpoint pairing of the two-stage handoff pins the sequence. The
verifier run's re-derived absorb history MUST pair with the sealed run
state its `open` opened — one absorb history derives one checkpoint —
and a verifier run whose history does not pair rejects fail-closed. A
prover-chosen absorb sequence rejects with the pairing: the paired
squeeze binds, and the `check-signature` rule of [Security
Rules](#security-rules) accepts only the challenge this run recorded.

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
