# Multi-Transcript Specification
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
    1. [The Transcript Wire](#the-transcript-wire)
    2. [The Instruction Table](#the-instruction-table)
    3. [Instruction Semantics](#instruction-semantics)
    4. [Role Rules](#role-rules)
    5. [The Stack-Shape Check](#the-stack-shape-check)
    6. [Caps](#caps)
    7. [Security Rules](#security-rules)
4. [Annex](#annex)
    1. [Language Properties](#language-properties)
    2. [The KEM Flow](#the-kem-flow)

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

A transcript is the program part of a [Multiproof][MULTIPROOF]. It is a list
of stack instructions. A `Context` runs the instructions in order over one
stack. Each instruction takes its operands from the stack and pushes its
results onto the stack. Two instructions carry immediate operands: the
`push` instruction carries the index of a public value of the enclosing
Multiproof, and each of the two threshold instructions carries its
threshold pair, a minimum `k` and a signer count `n`.

A transcript has one of two roles. The role comes from the decoder call:
the container of the [Multi-Proof Specification][MULTIPROOF] carries a
verifier transcript and an optional prover transcript, and each decodes
under its role.

- A prover transcript generates proof data. Its run ends with a small
  stack, and the proof data values sit on it. The cap of the final stack
  depth is a property of the engine, and the container decoder passes
  that cap.
- A verifier transcript checks proof data. It pushes the proof data and
  the public keys through references, and it runs the checks.

This document defines the transcript wire, the instruction table, the
semantics of each instruction, the role rules, the static stack-shape
check, and the caps. The [Multi-Proof Specification][MULTIPROOF] defines
the container that carries a transcript, the public values, and the
`Context` that runs it.

### [Current Status](#current-status)

This version (0.4.0) replaces the program container of the 0.3.0 text with a
stack instruction set. The changes from the 0.3.0 text are:

- the transcript is a list of stack instructions, and it carries no sigil of
  its own: it rides inside a Multiproof
- the named-operand instructions, the data ids, the deposit table, the
  public-input block, and the producer builder leave the design
- the program sigils `0xd04010` and `0xd04011` and the program descriptor
  digest leave the design
- the instruction set has stack, sponge, generation, and check
  instructions, and each check has a plain form and a verify form
- the static stack-shape check replaces the absorb-prefix rule
- the instruction set carries the comparison, list, membership, threshold,
  and possession instructions of the 0.5.0 wire, and the tags run 0
  through 30

This release has no compatibility path. A 0.3.0 program container does not
decode under this version.

### [Normative References](#normative-references)

The `varuint` framing of this document is the unsigned-varint framing of
the [multiformats unsigned-varint specification][MULTIFORMATS-VARINT].

The [Multi-Proof Specification][MULTIPROOF] defines the Multiproof container,
its role, its public values, the `Context` that runs a transcript, and the
`CryptoProvider` that supplies the cryptographic operations.

The [Provenance Logs Specification][PROVENANCE-LOGS] defines a `Context`, its
reference names, and its canonical transcripts.

### [Terms and Definitions](#terms-and-definitions)

**Transcript**
: An ordered list of instructions.

**Instruction**
: One step of a transcript: a tag and, for `push` and the two threshold
  instructions, one immediate operand.

**Role**
: The role of the transcript: prover (id `1`) or verifier (id `0`). The
  decoder call supplies it.

**Stack**
: The bounded last-in first-out store of one run. Every value on the stack
  is a byte string or a check result.

**Run**
: One evaluation of one transcript by one `Context`.

**Value index**
: The immediate operand of `push`: the zero-based index of a public value
  of the enclosing Multiproof.

**Threshold pair**
: The two immediate operands of a threshold instruction: the minimum `k`
  and the signer count `n`. The rule `1 <= k <= n <= 32` binds the pair.

**Generation instruction**
: An instruction that produces proof data: `sign`, `encapsulate`, or
  `prove_possession`.

**Check instruction**
: An instruction that checks proof data and gives a check result.

**Plain check**
: The form of a check instruction that pushes its result.

**Verify form**
: The form of a check instruction that pushes nothing on success and stops
  the run with an error on failure.

**Key handle**
: A byte string that names a secret key. The `CryptoProvider` resolves the
  handle. The secret key never enters the stack.

## [Specification](#specification)

### [The Transcript Wire](#the-transcript-wire)

A transcript encodes as the following construction:

```
<transcript>    ::= <varuint instruction count> N(<instruction>)

<instruction>   ::= <varuint tag> <immediates>

<immediates>    ::= <empty>
                  | <varuint value index>         # tag 0
                  | <varuint k> <varuint n>       # tags 26, 27
```

1. The instruction count is the number of instructions that follow.
2. Each instruction is one tag of [The Instruction
   Table](#the-instruction-table).
3. The value index immediate is the zero-based index of a public value of
   the enclosing Multiproof, and the decoder of the container checks it
   against the public-value count.
4. The threshold pair is the minimum `k` and the signer count `n`, and the
   rule `1 <= k <= n <= 32` binds the pair.
5. Every varuint is the canonical, minimal-length encoding.
6. Two encodings of one transcript are equal only when they are equal byte
   for byte.

A decoder MUST reject an input that breaks one of these rules:

- a varuint is not minimal
- a tag is not a defined tag of [The Instruction Table](#the-instruction-table)
- an instruction is outside the instruction set of the transcript role
  ([Role Rules](#role-rules))
- a threshold pair violates the rule of item 4
- the transcript fails [The Stack-Shape Check](#the-stack-shape-check)
- a cap of [Caps](#caps) is exceeded
- the framing runs past the end of the input

A transcript decoded alone has no trailing-octet rule. The enclosing
Multiproof decoder rejects trailing octets after the prover transcript.

A transcript also encodes in the sealed VBARE form of the folded
schemas. The `serde` build feature of the reference implementation
takes exactly one of the two forms:

- The `multiformats` form carries the construction above.
- The `vbare` form carries the sealed bytes: one little-endian
  two-octet schema version, and the BARE body of the
  `schemas/vbare/transcript/` folder of the reference implementation
  follows. The latest version is `1`. The `v1` schema carries its own
  copy of the instruction union and of the transcript type, its union
  tags equal the wire tags, and every instruction of [The Instruction
  Table](#the-instruction-table) names one union member. A sealed input
  with an unsupported version rejects. The bytes of the two forms
  differ.

### [The Instruction Table](#the-instruction-table)

The tag is a varuint. This version defines the tags 0 through 30. Every
defined tag encodes in one octet as a varuint. Every other tag rejects at
decode.

In each stack effect, the left side lists the operands that the instruction
pops, and the right side lists the values it pushes. The top of the stack
is on the right. A verifier pushes the proof data first, so the proof data
is always the deepest operand of a check. The `n` of a threshold
instruction is the immediate signer count.

| Tag | Instruction | Stack effect | Allowed in |
|----:|-------------|--------------|------------|
| 0 | `push(i)` | `-- v` | both |
| 1 | `pop` | `v --` | both |
| 2 | `dup` | `v -- v v` | both |
| 3 | `over` | `a b -- a b a` | both |
| 4 | `swap` | `a b -- b a` | both |
| 5 | `absorb` | `label data --` | both |
| 6 | `squeeze` | `label -- challenge` | both |
| 7 | `hash` | `data codec -- digest` | both |
| 8 | `sign` | `challenge key-handle -- signature` | prover |
| 9 | `encapsulate` | `plaintext public-key -- sealed` | prover |
| 10 | `check_decapsulate` | `sealed expected key-handle -- result` | verifier |
| 11 | `check_decapsulate_verify` | `sealed expected key-handle --` | verifier |
| 12 | `check_combined_signature` | `signature expected-msg public-key -- result` | verifier |
| 13 | `check_combined_signature_verify` | `signature expected-msg public-key --` | verifier |
| 14 | `check_detached_signature` | `signature msg public-key -- result` | verifier |
| 15 | `check_detached_signature_verify` | `signature msg public-key --` | verifier |
| 16 | `check_preimage` | `preimage digest -- result` | verifier |
| 17 | `check_preimage_verify` | `preimage digest --` | verifier |
| 18 | `check_mpcith` | `proof seed public-key circuit-steps -- result` | verifier |
| 19 | `check_mpcith_verify` | `proof seed public-key circuit-steps --` | verifier |
| 20 | `check_eq_verify` | `a b --` | verifier |
| 21 | `check_ne_verify` | `a b --` | verifier |
| 22 | `check_range_verify` | `value low high --` | verifier |
| 23 | `check_prefix_verify` | `list prefix --` | verifier |
| 24 | `check_in_set_verify` | `value set --` | verifier |
| 25 | `check_member_verify` | `member group --` | verifier |
| 26 | `check_threshold(k, n)` | `message sig_1 key_1 ... sig_n key_n -- result` | verifier |
| 27 | `check_threshold_verify(k, n)` | `message sig_1 key_1 ... sig_n key_n --` | verifier |
| 28 | `check_group_threshold_verify` | `signatures message group key-name minimum --` | verifier |
| 29 | `prove_possession` | `challenge key-handle -- proof` | prover |
| 30 | `check_possession_verify` | `message proof public-key --` | verifier |

The tags 0 through 19 keep the meanings that the tags name above. The tags
20 through 27 are the comparison, list, membership, threshold, and
possession instructions, and the tag 28 is the group-threshold verify
form. Every instruction from the tag 20 is a verify form, except
`check_threshold`, the plain threshold check of the tag 26.

The two MPC-in-the-head tags stay on the table, and the engines that do
not serve them reject both at decode. The `multi-mpcith` engine of the
reference workspace is unsupported and takes no release with its
findings open, and an engine whose instruction set excludes the pair
rejects its instructions, so no transcript that carries the pair
reaches a run of such an engine.

### [Instruction Semantics](#instruction-semantics)

**Stack instructions**

- `push(i)` pushes public value `i`. A bytes value pushes its bytes. A
  reference value pushes the bytes that the `Context` resolves for it. A
  reference that does not resolve stops the run with an error.
- `pop` removes the top value.
- `dup` copies the top value.
- `over` copies the second value to the top.
- `swap` exchanges the top two values.

**Sponge instructions**

- `absorb` pops `data` and `label`, and absorbs `data` under `label` into
  the sponge of the run.
- `squeeze` pops `label`, and squeezes 64 challenge octets under `label`.
  It pushes the result as a challenge value.
- The `Context` creates one sponge for each run and sets its domain. The
  sponge is the `AnyTranscript` of the `multi-sponge` crate.

**Hash instruction**

- `hash` pops `codec` and `data`. `codec` is the canonical varuint of a
  hash multicodec. It pushes the multihash of `data`.

**Generation instructions**

- `sign` pops `key-handle` and `challenge`, and pushes the signature of the
  key that the handle names over the challenge. The operand under the key
  handle MUST be a challenge value that `squeeze` produced in the same run.
  Any other value stops the run with an error.
- `encapsulate` pops `public-key` and `plaintext`, and pushes the sealed
  bytes of the plaintext to the public key.
- `prove_possession` pops `key-handle` and `challenge`, and pushes the
  proof of possession of the key that the handle names. The operand under
  the key handle MUST be a challenge value that `squeeze` produced in the
  same run. Any other value stops the run with an error.

**Check instructions**

Each check has a plain form and a verify form. The `CryptoProvider` gives
the check result type, and the `Context` decides its effect on the run:

1. A plain check pushes its result. When the result passes, the run stops.
   When the result fails, the run continues.
2. A verify form pushes nothing when the check passes, and the run
   continues. When the check fails, the run stops with an error.

The checks are:

- `check_decapsulate` opens `sealed` with the key that `key-handle` names,
  and compares the plaintext with `expected`.
- `check_combined_signature` checks a combined signature under
  `public-key`. The embedded message MUST equal `expected-msg` byte for
  byte.
- `check_detached_signature` checks a detached signature over `msg` under
  `public-key`.
- `check_preimage` hashes `preimage` with the hash codec of `digest`, and
  compares the result with `digest`.
- `check_mpcith` checks an MPC-in-the-head `proof` of the circuit relation
  that `circuit-steps` describes, for `public-key`, with `seed` as its
  Fiat-Shamir seed. Only an engine whose instruction set serves the pair
  runs it: an engine that excludes the MPC-in-the-head pair rejects the
  instruction at the decode, and the reference `multi-mpcith` engine
  that serves the pair is unsupported.
- `check_eq_verify` requires `a` and `b` to be equal byte strings.
- `check_ne_verify` requires `a` and `b` to differ.
- `check_range_verify` requires the three operands to be canonical
  varuints and `low <= value <= high`.
- `check_prefix_verify` requires each item of the canonical list `prefix`
  to equal the item of the canonical list `list` at its position.
- `check_in_set_verify` requires the canonically ordered set `set` to hold
  `value`.
- `check_member_verify` requires the membership source of the engine to
  state that `member` is in `group`.
- `check_threshold(k, n)` requires at least `k` of the `n` detached
  signatures to verify over `message`. The provider rejects a signature
  list that names one key twice. Each `sig_i` signs over the message, and
  `key_i` is its public key.
- `check_threshold_verify(k, n)` is the verify form of
  `check_threshold(k, n)`.
- `check_group_threshold_verify` requires a minimum of the members of
  `group` to have signed `message`. The `key-name` names the members, and
  the `minimum` names their count.
- `check_possession_verify` requires the proof of possession `proof` to
  verify under `public-key` over `message`. The proof is a
  `prove_possession` result.

### [Role Rules](#role-rules)

1. A prover transcript holds only the instructions that the table allows in
   a prover. It holds at least one generation instruction.
2. A verifier transcript holds only the instructions that the table allows
   in a verifier. It holds at least one check instruction.
3. The instructions of a transcript can occur in any order.

A transcript that breaks a role rule rejects at decode.

### [The Stack-Shape Check](#the-stack-shape-check)

The decoder computes the stack depth after each instruction:

1. The run starts with an empty stack.
2. An instruction that pops more values than the stack holds is an
   underflow. A transcript with an underflow rejects at decode.
3. A depth above the stack cap rejects at decode.
4. A prover transcript MUST end with a depth inside `1..=p`, where `p` is
   the proof-value cap of the engine. The values on the final stack are
   the proof data.

The shape is static. A plain check pushes one value whether it passes or
fails, and a pass stops the run. The depth after each instruction is
therefore known at decode time.

### [Caps](#caps)

| Item | Cap |
|------|-----|
| instructions in a transcript | 256 |
| stack depth | 256 |
| octets in one stack value | 1 MiB |
| threshold signers | 32 |

The instruction cap rejects with `TooManyInstructions` wherever a
transcript forms: the assembly and the builder run the transcript
validation, and each wire decoder checks the cap itself before it
allocates the instruction list. The [Multi-Proof
Specification][MULTIPROOF] sets the caps of the public
values and the references, the decoded-size cap of a container, and the
proof-value cap of the engine that the container decoder passes.

### [Security Rules](#security-rules)

1. A verifier transcript comes from policy, for example a lock of a
   provenance log. A verifier transcript never comes from proof data.
2. Proof data enters a verifier run only through references. Only the
   checks give proof data meaning.
3. No secret enters the stack. `sign` and `prove_possession` name a key
   through a key handle.
4. `sign` and `prove_possession` accept only a challenge from `squeeze`
   in the same run. A prover transcript therefore cannot make the
   producer sign or prove possession of arbitrary bytes.
5. Unknown tags reject at decode. A `Context` that meets an instruction
   it does not know stops the run with an error.
6. Every run halts after at most 256 instructions.
7. A run that reaches the end of its transcript without a passed plain
   check carries no pass. The no-pass outcome is not a pass, it carries
   no authorization, and a caller that reads it as a success fails
   open.

## [Annex](#annex)

### [Language Properties](#language-properties)

The transcript language is not Turing complete:

- It has no jump, loop, call, or recursion. Each instruction runs at most
  once, in order.
- The only data-dependent control flow is the stop of a passed plain check.
  This stop can only make a run shorter.
- A run executes at most 256 instructions, so every run halts. No gas or
  fuel metering is necessary.
- The stack shape after each instruction is known at decode time, so the
  static analysis is exact.

A verifier transcript is a bounded predicate. A sequence of plain checks is
an ordered disjunction: the first check that passes ends the run. A verify
form is a conjunction term: its failure ends the run with an error.

Termination does not mean low cost. The worst-case cost of a run is the sum
of the maximum cost of each instruction. `hash` over
large values, and any check whose proof machinery the engine carries, are
the expensive terms. A `Context` implementation budgets for the
worst-case cost of a transcript that it accepts.

### [The KEM Flow](#the-kem-flow)

The KEM instructions prove that a party holds a decapsulation key:

1. A prover runs `encapsulate` to the public key of the verifying party.
2. The verifying party runs `check_decapsulate` with its own key handle.

The verifying party holds the secret key, so this flow is interactive.
The [Provenance Logs Specification][PROVENANCE-LOGS] does not use this
flow. It proves the possession of a published key with
`prove_possession` and `check_possession_verify`.

[0]: https://cryptid.tech
[1]: https://github.com/cryptidtech/provenance-specifications/
[2]: https://github.com/multiformats/multiformats
[3]: https://github.com/CommunitySpecification/1.0
[MULTIFORMATS-VARINT]: https://github.com/multiformats/unsigned-varint
[MULTIPROOF]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-proof.md
[PROVENANCE-LOGS]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/provenance-logs.md
