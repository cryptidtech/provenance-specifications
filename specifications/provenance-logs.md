# Provenance Logs Specification
**Version: 0.0.3** \
**Status: Pre-draft** \
© 2024 Cryptid Technologies, Inc.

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
   1. [Features](#features)
   2. [Entry](#entry)
   3. [Virtual Name Space](#virtual-name-space)
   4. [Hierarchical Keys](#hierarchical-keys)
   5. [Values](#values)
   6. [Mutation Operations](#mutation-operations)
   7. [Unlock and Lock Containers](#unlock-and-lock-containers)
      1. [Multiproof Evidence](#multiproof-evidence)
      2. [Validating a Proposed Entry](#validating-a-proposed-entry)
      3. [Program Instructions](#program-instructions)
      4. [Unlock Containers](#unlock-containers)
      5. [Lock Containers](#lock-containers)
      6. [Resolving Competing Entries](#resolving-competing-entries)
   8. [The Canonical VLAD Verifier Program](#the-canonical-vlad-verifier-program)
   9. [The Canonical Genesis Construction](#the-canonical-genesis-construction)
10. [Forking Provenance Logs](#forking-provenance-logs)
      1. [Example Forking Using Delegation](#example-forking-using-delegation)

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

This specification describes a hash-linked data structure that is a
cryptographically verifiable provenance log. Provenance logs are constructed as
a singly-linked list of entries that contain an arbitrarily long, ordered list
of mutable operations to a virtual key-value store as well as a set of
cryptographic puzzles that must be solved by the next entry in the list for it
to remain valid. This design ensures delegatable, recoverable and revocable
write control over the log.

### [Current Status](#current-status)

Provenance Logs are fully defined by this specification and meets all of the needs
of the current set of use cases. If there are new functions needed to meet new
use cases please file a proposal as an issue in this repository.

This version (0.0.2) amends the validation flow and the evidence rules:

- the update record composes from the parsed proposed entry alone: the subject
  is the entry's VLAD identifier in canonical byte form, and the composing host
  derives every record field, the freshness inputs, and the proposal content
  bytes from that entry
- a structural acceptance gate runs at validation: every accepted proposal
  carries multiproof evidence coverage for each affected key path and for each
  key it publishes, independent of the script runs
- competing proposed entries resolve through an ordered ladder of five
  tiers: the lower check count of the dominant run, then the governing lock
  script's key path closer to the root, then the proof class the
  scheme-suite registry classifies, then the canonically lower declared
  public key, then the later consumed one-time
  state position. The rule has no entry-address test and no comparison of the
  entries' content order, it always selects exactly one winner, and a
  one-time state reuse rejects before the ladder runs
- the root key path carries exactly one multiproof verifier script whose
  canonical program runs the explicit check ladder: the threshold
  authorization check first, then the single-signer authorization check,
  closed by the `or` verdict; genesis installs this program, and a root
  lock whose framed program differs from the carried one installs its own
  structure
- a genesis entry is one of two classes only: the log-foot entry under
  the VLAD first lock, and the fork-child genesis under the parent
  governing script at the fork point; both keep the key-publication
  evidence duty, and both install the multiproof-era locks with the root
  program
- the checks run in program order: a failed check consumes one from the
  check count and returns the pushed value it consumed, and the `and` and
  `or` connectives compose the checks' verdicts
- script selection ties govern only which verifier bytes run for a key path;
  they are not a competing-entry rule

This version (0.0.3) records the following changes from the 0.0.2 text:

- the canonical VLAD verifier program and the canonical genesis
  construction become explicit sections: the genesis VLAD carries a
  verifier program with a public-input block, and the ceremony fixes the
  two-leaf VLAD order, the recovery tier, the entry ops, the zeroization,
  and the atomic publication
- the deposit-table handoff replaces the earlier run-state handoff
  wording: the unlock container records the deposit table, the verifier
  `open` loads it fail-closed as its first instruction, and the verifier
  run re-traces its own absorb history
- `/locks/<n>` becomes a resolvable view on an entry: its value is the
  canonical byte encoding of the entry's lock position `n`
- the explicit check step model: the instruction zoo retires
  `check-evidence` and its declared slots, `or` joins the zoo as the
  second verdict connective beside `and`, a failed check consumes one
  from the check count and returns the pushed value it consumed, a
  succeeded verdict masks the failures its referenced checks recorded,
  and the declared check position of the succeeded check is the verdict
  value the winner rules compare
- the standing root authorization program: the canonical program the
  root key path carries has a nine-value public-input block — the
  protocol label, the protocol version, the active sponge mode, the
  seqno, the prev, lipmaa, and genesis-or-foot links, the threshold
  recovery public key, and the single-signer public key — absorbs the
  block, the vlad, the two anchor key values, `/entry/ops`, the entry's
  locks, and its proofs except `/proofs/entry/`, pushes the
  `/proofs/entry/` material, and closes with the two-check `or` ladder
  over the two public-input pins
- the standing-lock rules: the standing root lock program anchors
  `/keys/primary` and `/keys/recovery`, and a resolved state key MUST
  equal the evidence's public-key attribute and any declared
  public-input pin, a three-way byte equality whose mismatch rejects
  fail-closed
- the recovery tier: the ceremony backs it with a real t-of-n Lamport
  threshold share set whose shares are real material in holders'
  possession, the one-time guard records each consumed share leaf, the
  site persists that guard state, and a repeated share leaf rejects
  fail-closed
- the leaf budget: two-leaf pools rotate per entry, each published key
  pays its own possession proof, and each rotation entry publishes its
  successor key and its successor's possession proof
- the trust-on-first-use note and the ceremony-window risk note: a fresh
  site pins the genesis materials at first contact and has no
  out-of-band method to detect a competing genesis, and the ephemeral
  secret exists only between minting and publication

This release has no compatibility path.

### [Normative References](#normative-references)

This document refers to `nonce` values. The normative reference for which can
be found in the [multiformats nonce specification][5]

This document refers to `multi-sig` encoded digital signatures. The normative
reference for which can be found in the [multiformats multi-sig
specification][6].

This document refers to `multi-key` encoded cryptography keys. The normative
reference for which can be found in the [multiformats multi-key
specification][7].

This document refers to `multihash` values. The normative reference for which
can be found in the [Multi-Hash specification][10].

This document refers to the multiproof statement containers and the container
programs that authorize the entries of a log. The normative reference for which
can be found in the [Multi-Proof Specification][11] (0.5.0).

This document refers to the program containers and the instruction vocabulary
the container runs execute. The normative reference for which can be found in
the [Multi-Transcript Specification][12] (0.2.0).

This document refers to `vlad`s. The normative reference for which can be found
in the [vlad specification][9].

### [Terms and Definitions](#terms-and-definitions)

**DAG**
: A directed acyclic graph. 

**LipmaaLinks**
: A cryptographically secure hash of some older 
entry in the log, chosen such that there are 
short paths between any pair of entries.

**Multihash**
: A self-describing hash value: the varuint of the hash codec, the varuint
of the digest length, and the digest octets.

**Null Link**
: The default multihash encoding, whose canonical wire form is the two
octets `00 00`.

**Noop**
: No operation

**Seqno**
: A sequence number represented as a positive integer.

## [Specification](#specification)

### [Features](#features)
Provenance Logs support the following list of features:

* Sequence numbering for detecting forks and erasures.
* [Lipmaa][LIPMAA] links for O(log N) path lengths between any two entries in a
  log.
* Forking capability to create child logs with back links to the parent log
  forming a DAG of logs.
* Stable, non-key-material identifier to scope/namespace each branch in the
  DAG of logs.
* Multiproof lock containers authorize every next entry: the entry carries
  its verifier containers inline, the unlocking entry carries its prover
  container, and the containers run as the program runs of the container
  runtime.
* Serialization in multiformats terms alone: entry links carry plain
  multihashes, and every store key is the canonical multihash encoding the
  entry addresses itself with.

### [Entry](#entry)

Each entry contains the entry's version, the VLAD identifier,
the multihash link of the previous entry, the multihash link of the lipmaa
predecessor, the entry's sequence number, the list of mutation operations,
the lock containers for validating the next entry, the unlock container
used for validating this entry, and the named proof data for validating
this entry.

The entry's links are plain multihashes. The target codec is implicit in
every link — the target is always a provenance-log entry, and the link
carries no tag beyond the hash. The log applies three address rules:

- **Self-address.** Each entry is its own content address: the
  blake3-256 multihash over the entry's canonical bytes, the multihash
  the entry's sigil and version introduce. Every stored address is 34
  octets: the `0x1e` blake3 codec, the `0x20` 32-octet digest length, and
  the digest. For example, the canonical default entry of the reference
  implementation stores this address:
  `0x1e 0x20 3d ec 02 25 f0 19 cb b5 a9 83 bd f9 32 20 d7 b0 f4 d2 09 75
  3e c3 ed b2 c7 8d 92 01 cb 65 9b 1b`.
- **Implicit target codec.** A link names a provenance-log entry through
  its address alone; no link carries a codec prefix or a container
  framing around the multihash.
- **Null link.** The null link is the default multihash encoding, whose
  canonical wire form is the two octets `00 00`. The genesis position
  carries the null link in its prev field, a position off the lipmaa
  chain carries the null link in its lipmaa field, and a genesis position
  supplies the null link for its genesis field; the entries after the
  genesis bind the log's foot link.

The log stores its entries keyed on the canonical multihash encoding of
each entry's content address: the store key is the link every other
entry's links name. The log's `foot` and `head` are entry links of the
same type: the foot is the first entry's link and the head is the most
recent entry's link.

The log's authorization runs on containers: each entry's `locks` hold
verifier multiproof containers whose framed programs the executor runs,
the entry's `unlock` holds an explicit prover multiproof container whose
push-only program records the deposit table, and the entry's named proofs
carry the evidence the acceptance gate collects. When an entry's proof
data decodes as a
container of [Multiproof Evidence](#multiproof-evidence), the evidence
container and its purpose are what the paired container runs verify, and
the key the entry publishes and the key-path it modifies are the claims
the record binding checks compare.

### [Virtual Name Space](#virtual-name-space)

Provenance logs are a sequence of entries that each contain an ordered list
of mutation operations applied to a virtual key-value pair store. There are
three different possible operations: `update`, `delete`, and `noop`. `update` 
creates/modifies the value associated with a key-path. `delete`
removes a key-value pair. `noop` does nothing, but does
"touch" the associated key-path and is important for the authorization the
entry's containers evaluate. As each entry in the log is verified and
processed, the mutations contained within
are applied to the virtual key-value pair storage. These pairs
have no intrinsic meaning. It is expected that they will have meaning in the
context of the programs the entry's lock containers frame as well as in the
context of applications consuming the logs.

### [Hierarchical Keys](#hierarchical-keys)

The keys in the virtual key-value pair system are [UTF-8](https://www.w3schools.com/charsets/ref_html_utf8.asp) strings of printable
characters and are hierarchical in nature. They work similarly to file paths in
Linux in that they use the forward slash `/` character as the separator. All
keys must begin with the `/` character. Multiple `/` characters together are
invalid. Key-paths that end with a `/` are called branch key-paths and
key-paths that do not are called leaf key-paths. It is correct to mentally
think of branches like filesystem folders and leaves like files inside folders.
A branch can contain other branches and/or leaves.

### [Values](#values)

The values in the key-value pair store are self describing and can take one of
three values: *nil*, *str*, or *data*. *nil* is an empty value. *str*
is a UTF-8 text string. *data* is a binary blob.

### [Mutation Operations](#mutation-operations)

Let's assume the first entry in a provenance log includes the following
mutation ops:

```json
"ops": [
    { "noop": [ "/" ] },
    { "update": [ "/name", { "str": [ "foo" ] } ] },
    { "update": [ "/move", { "str": [ "zig" ] } ] },
    { "delete": [ "/zig" ] },
]
```

After validating the first entry and applying its mutations, the virtual
key-value store contains the following:

```json
{
    "/name": "foo",
    "/move": "zig",
}
```

Then, assume the second entry contains the following mutation ops:

```json
"ops": [
    { "update": [ "/name", { "str": [ "bar" ] } ] },
    { "delete": [ "/answer" ] },
    { "update": [ "/move", { "str": [ "zig" ] } ] },
]
```

After validating the second entry and applying its mutations, the virtual
key-value store contains the following:

```json
{
    "/name": "bar",
    "/move": "zig"
}
```

## [Unlock and Lock Containers](#unlock-and-lock-containers)

Each entry contains a list of lock containers and a single unlock container.
The set of lock containers define the conditions which must be met by the
next entry in the log for it to be valid. The unlock container is the
solution to one of the lock containers in the previous entry. All
containers are multiproof statement containers of the [Multi-Proof
Specification][11]: each lock container holds the verifier role and its
family payload frames the verifier program the executor runs, and the
unlock container holds the prover role and carries the proof material the
paired program resolves. When a program run executes, it is expected to
resolve its data against the log's state. Along with the virtual
key-value store built up from the op (operations) in each event, the runs
may also resolve the fields in the event they are a part of (e.g. vlad,
seqno, etc). A pairing can only be authorized using data associated with
its corresponding event. A lock container's program may resolve all data
in the key-value store as well as the data in the entry which carries it.

The runtime hosts no virtual machine: the [wacc][8] VM leaves the provenance
stack and keeps its archive, and the containers run as the program runs of
the [Multi-Transcript Specification][12] (0.2.0) — an explicit unlock
container records the deposit table, then the verifier container executes.

### [Multiproof Evidence](#multiproof-evidence)

The proof machinery of a key-publishing log is the [Multi-Proof
Specification][11]. A proposed entry's proof data is a `Multiproof`
evidence container: a container that self-identifies its purpose through
its header, and the purpose is what authorizes the entry. The two
purposes map onto the log's two kinds of update events:

- **Authorization (purpose 0), the log-event-authorization purpose.** The
  evidence authorizes signing with, or operating on, the key at the key
  path the entry modifies: it binds the entry's pending position and that
  key path through its `context` attribute, and it carries no published
  key of its own.
- **Key publication (purpose 1), the key-publication-authorization
  purpose, the proof of possession.** The evidence publishes the key the
  entry stores on that key path: it binds its `public-key` attribute to
  the entry's published key byte for byte and its `key-algorithm`
  attribute to the published key's codec, and its freshness digest binds
  the statement to the pending entry's position.

A key the scheme-suite registry of the [Multi-Proof Specification][11]
(0.5.0) classifies `one-time` consumes one leaf per possession proof, and
the one-time guard of that specification records each consumed leaf while
the site persists the guard state. The leaf budget of the log is the
rotation cadence of that consumption: two-leaf pools rotate per entry.
Each published key pays its own possession proof. Each rotation entry
publishes its successor key and its successor's possession proof, so the
published chain never runs ahead of an unpublished proof.

The verification is one pipeline over one update record (`UpdateContext`
in the reference implementation). The verifying host composes the record
from the proposed entry and the log state before any pairing runs: the
subject identity, the sequence number, the predecessor, lipmaa, and
genesis entry links, the entry version, the protocol version, the log's
VLAD bytes, the proposal content bytes, the published key, and the key
path the entry modifies. The record's link fields carry the canonical
multihash encodings of the entry's links, so a genesis position binds the
null link in its genesis field the same way. The record carries the same
facts the proposed entry carries, and the composing host derives every
field from one parsed proposed entry alone:

- The record's subject is the entry's VLAD identifier in its canonical
  byte form. The composing host derives it from the parsed entry; no
  caller-supplied or run-supplied identity substitutes for it. A child
  log of a fork carries its own VLAD, so evidence minted for the parent
  log's subject rejects on the child log.
- The sequence number and the entry version are the entry's sequence
  number and version, the predecessor and lipmaa links are the entry's
  previous-entry and lipmaa multihashes, the log's genesis link is the
  foot entry's link, the published path is the key-path the entry's
  mutations modify, and the published key is the key those mutations
  store.
- The record's log VLAD is the canonical byte form of the log's VLAD
  identifier, and the record's update content is the proposal content of
  the pending entry, defined below. The composing host derives both from
  the pending entry for the freshness derivation the [Multi-Proof
  Specification][11] defines.

The entry's paired runs verify the entry's evidence. The pipeline orders
the checks: the purpose resolution and the statement rules, the codec
allowlist consult of the purpose, the freshness check against the
position values, the path binding check, the key binding check, and the
family verification over the recorded challenge. The Multi-Proof
Specification defines the pipeline, and the gate consults it through the
pipeline's verification call over the composed record with the
link-typed position values; this specification fixes the trust boundary:
the pipeline proves the evidence is consistent with the composed record,
and the composing call — the steps of [Validating a Proposed
Entry](#validating-a-proposed-entry) — owns the record's truthfulness
against the committed log data.

The proposal content of a proposed entry is the canonical binary
encoding of the entry's `ops` region in the entry's binary layout order:
the varuint count the region introduces and the mutation operations it
carries. The container regions and the proofs map are not part of the
proposal content, and the unlock container is not part of it either: the
unlock side verifies over the challenge the paired verifier run re-traces
from the freshness the content composes, and the lock containers run their
framed programs over the composed record. An
entry with no mutation operations encodes an empty `ops` region, and the
log's foot (genesis) entry encodes its region the same way as every other
entry. Two proposed entries whose `ops` regions differ derive different
freshness digests, so evidence minted for one proposal never verifies
against the other: one piece of evidence covers one update record.

The runs of the pipeline are the two-stage program runs the
[Multi-Transcript Specification][12] (0.2.0) defines. Each lock container's
family payload frames one verifier program of the pairing, and the unlock
container carries the pairing's push-only prover program: the prover side
carries `push` steps only, and no prover program of a pairing carries an
absorb step. A log carries its governing verifier containers
in the entry's lock list, in root-to-leaf order: the pairing runs the list
in order and the first verifying pairing wins, and a container whose
`context` attribute names a key path binds the pending record's published
path, so it authorizes only the entries that publish on that path. The
run order is a rule for one entry's authorization alone: it never orders
competing proposed entries against each other, and competing entries
resolve through [Resolving Competing
Entries](#resolving-competing-entries). A fresh log seeds its governing
set from the log's first lock, the verifier
multiproof container the VLAD carries as its signed message: the VLAD's
message MUST carry the verifier multiproof container form — the message
opens with the `multiproof-evidence` sigil, the container version tag,
and the verifier role id of the [Multi-Proof Specification][11] — and a
log MUST seed its first lock from the VLAD's message, `vlad.message()`, so
the container the pairing runs is the container the VLAD signed, and MUST
reject the null VLAD as its identifier. The reference implementation frames one
canonical verifier program for a lock: the program that opens the deposit
table the pairing's unlock records, runs the freshness, path, and key
binding checks, re-traces the canonical statement steps, and closes with
the signature check over the `sign-message` squeeze its own `challenge`
step squeezes against the signature key the log state publishes at its
anchor key path.

The pairing handoff carries the deposit table. The prover run (the
unlock flow) resolves its `push` data ids over the evidence and the
entry-composed position record and records the deposit table: the
deposit table is the only state the paired verifier run consumes. The
verifier run (the lock flow) opens the deposit table fail-closed as its
first instruction, re-traces its own labeled absorb steps, squeezes its
challenges from its own re-traced history, and runs the binding checks
and the family verification over the squeezes it re-derived. A program
that carries a family check instruction of its own had its family
verification run inside the program; a program that carries none
delegates to the `sign-message` squeeze it squeezes from its own
history, and the unlock container's proof material verifies for it. The
final verdict is the pairing's half of the authorization: the pairing
run is one lock-container run whose verdict is that key path's step-6
success value, under the acceptance steps of [Validating a Proposed
Entry](#validating-a-proposed-entry). The program wire and the caps that
bind the runs are the [Multi-Transcript Specification][12] (0.2.0)'s.

### [Validating a Proposed Entry](#validating-a-proposed-entry)

It is critical to the security of the log that the validation of each entry be
done following a very specific order of operations:

1. Create two empty key-value stores.
2. Load the proposed entry fields (e.g. seqno, vlad, unlock, proofs, etc)
   into one
   key-value store to establish the proposed state. DO NOT apply the `ops`
   mutations from the proposed entry.
3. Load the unlock container from the proposed entry: the unlock
   container is an explicit prover multiproof container whose push-only
   program records the deposit table, and the deposit table is the only
   state the lock runs consume.
4. Apply the mutations for each entry in the log, from the foot (first) to the
   head (last), to the other key-value store to establish the current state of
   the log for the lock container execution.
5. Execute each lock container from the current entry in root to leaf order. For
   each lock container, clone the proposed-state store from step 2 and the
   deposit table from step 3 into a fresh verifier run and execute it.
6. The first lock container whose run reports SUCCESS wins; all other
   verdicts indicate a failure, and an entry for which no lock run
   reports SUCCESS rejects.
7. Compose the update record from the parsed proposed entry and the committed
   log state alone, per [Multiproof Evidence](#multiproof-evidence): every
   record field, the freshness inputs, and the proposal content bytes derive
   from that entry; no record field takes a caller-supplied or
   run-supplied value.
8. Run the acceptance gate below. A proposal that fails the gate rejects.
9. Apply the proposed entry's `ops` mutations to the head of the log and
   advance the entry chain only after every step above passes. A failure at
   any step leaves the log untouched.

**The acceptance gate.** The gate is structural: it runs before and
independent of any pairing run, and the programmable container policy stays in
force under it. The gate classifies every blob of the entry's proof map:

- A blob that decodes as a canonical `Multiproof` evidence container of the
  [Multi-Proof Specification][11] counts toward evidence coverage.
- A blob that does not decode is free-form data only: the framed programs
  of the entry's locks resolve it unchanged, and it never counts as
  coverage.
- A blob that decodes but fails its verification rejects the proposal with a
  named error.

The gate collects the decoding containers against the key paths the entry's
mutations affect — each path under the policy its governing lock container
carries — and against the key or keys the entry publishes. A proposal MUST
carry:

- the authorization material its own lock containers verify, at the
  `/proofs/entry/` name; and
- one key-publication evidence for each key the entry publishes.

The gate's rejections are named errors: a proposal that carries no
`/proofs/entry/` authorization material, a proposal with a missing or
unverified publication evidence for a published key, and a proposal that
carries an evidence for a key the entry does not publish reject. The
containers an entry carries, and the VLAD first lock the log
presents, resolve through the container execution model. A genesis entry is
one of two classes only: the log-foot entry under the VLAD first lock, and
the fork-child genesis under the parent governing container at the fork
point. Both genesis classes keep the key-publication evidence duty of the
gate, and both install the multiproof lock containers with the root program
of [The Root Lock Container](#the-root-lock-container). The log-foot
genesis installs through the canonical genesis construction of [The
Canonical Genesis Construction](#the-canonical-genesis-construction): its
first lock is the canonical genesis verifier container the VLAD signs,
and the run that validates it checks leaf 0 first and leaf 1 second. The
authorization duty of every entry is the entry run's own authorization: the
`/proofs/entry/` authorization material the entry's own lock containers
verify satisfies the duty, the genesis entry carries the genesis
authorization at that name, and the leaf order the canonical genesis
program fixes is the leaf order that run verifies. The key-publication
evidence duty stays per published key. The fork-child genesis keeps the parent governing
container at the fork point
as the first lock its VLAD carries, and `Log.first_lock` seeds from
`vlad.message()` in both classes. No in-place migration entry exists.

### [Program Instructions](#program-instructions)

The executor exposes the instruction vocabulary of the [Multi-Transcript
Specification][12] (0.2.0) to the runs: a data id is opaque to the
program, and the executor resolves it from the run context — the
evidence container's attributes, the position fields of the pending
entry, key-value paths over the log state such as the `/entry/` field
paths, the `/proofs/<name>` paths, and the `/locks/<n>` paths, the
caller's supplied byte material, the values of a verifier container's
public-input block, and the values a prover run deposited earlier. A
data id the executor cannot resolve fails the run closed. The
instructions a verifier program of a log carries:

**open**
: The first instruction of a verifier program of a pairing, and no
other instruction may precede it. The run opens the deposit table its
paired prover run deposited: an open that finds no deposit table, or a
malformed one, fails closed.

**check-freshness**
: Compares the evidence container's freshness attribute with the
position-derived digest of the pending update record; a mismatch fails
the check.

**check-path**
: Binds the evidence's claims to the pending entry: the `subject`
attribute MUST equal the event's actor claim, and every position
attribute the evidence carries MUST equal the pending record's
corresponding position value — the links through their canonical
multihash encodings — byte for byte. The `context` attribute is
compared when the evidence carries it: it MUST equal the key path the
pending entry modifies.

**check-key**
: Binds the evidence's publication to the published key: the
key-publication purpose MUST carry a `public-key` attribute that equals
the published key byte for byte and a `key-algorithm` attribute that
names the published key's codec.

**check-signature**
: Verifies the pushed authorization material over the recorded challenge
using the key the data id resolves to — a key-value path over the log
state. The paired prover program deposits the material, and a verifier
`push` step routes it to the run's data. A failed check consumes one from
the check counter and returns the pushed material it consumed.
This instruction understands the [Multi-Key][7] and [Multi-Sig][6]
formats and is able to verify any digital signature they support.

**push-data**
: The argument field is one key-value path. The run pushes the value the
path resolves into the run's data, where the program's checks consume
it, and the pushed values carry to-be-verified data only.

**push-proof**
: The argument fields are one key-value path and one expected type. The
run resolves the path to a proof payload, binds the payload to the
expected type, and pushes it into the run's data, and a payload that
does not carry the expected type fails the instruction closed.

**push-vlad-signature**
: The instruction carries no argument fields. The run pushes the VLAD's
own combined signature — the container-internal identity commit
`check-combined-signature` verifies — into the run's data, and the
pushed values carry to-be-verified data only.

**check-combined-signature**
: The argument field is one key id, and the key id MUST be a
`public:<n>` public-input id of the running container's public-input
block. The check verifies the pushed combined signature: its embedded
message MUST be non-empty and MUST equal the executing container's
canonical verifier-container bytes byte for byte, and the check fails
closed on the comparison. The signature verifies under the key the key
id resolves to, and that key comes from the public-input block, never
from the deposits.

**check-detached-signature**
: The argument field is one key id with the same public-input rule as
`check-combined-signature`. The check verifies the pushed detached
signature over the squeeze the run's own `challenge` step recorded
earlier in the program: its embedded message MUST be empty, and an
embedded message rejects.

**and**
: The argument fields are two step references, each the zero-based
position of a check step earlier in the same program. The `and` step
succeeds only when both referenced checks succeeded in this run, and a
verifier program that composes the zoo checks ends in one `and` or `or`
verdict.

**or**
: The argument fields are two step references, each the zero-based
position of a check step earlier in the same program. The `or` step
executes both referenced checks and succeeds when either one succeeded in
this run. A check that failed after consuming a pushed value returns it,
so both branches try the same material, and the check count the run
consumed is the count of its failed checks. The step follows the `and`
verdict role: a verifier program that composes the zoo checks ends in one
connective verdict.

The role split of a pairing is the [Multi-Transcript Specification][12]
(0.2.0)'s: the prover program of a pairing carries `push` steps only
and records the deposit table, and the verifier program carries `open`,
the absorb and challenge steps it re-traces, and the checks above. The
verifier run squeezes its challenges only from its own re-traced
history. The full instruction table, the caps that bound a program and
its run, and the public-input block rules are the
[Multi-Transcript Specification][12] (0.2.0)'s.

### [Unlock Containers](#unlock-containers)

The unlock container of an entry is an explicit prover multiproof
container: its statement binds the author's public key, the
position-derived freshness of the pending entry, and the subject identity
the event's actor claims, and its family payload frames the pairing's
push-only prover program. The entry's proof material itself travels in
the entry's proofs map at the `/proofs/entry/` name. The unlocking entry
references the proof and the other entry values to provide a solution to
one of the governing lock containers of the current head entry of the
provenance log: the push-only prover program pushes the proof material
and absorbs the entry values the paired verifier program's checks
consume. By convention, when the pairing of the proposed new
entry runs, the run context resolves the pending entry's values through
the following key paths:

```
─┬─"/"
 ├─┬─ "entry/"
 │  ╰─┬─ "version"
 │    ├─ "vlad"
 │    ├─ "prev"
 │    ├─ "lipmaa"
 │    ├─ "seqno"
 │    ├─ "ops"
 │    ╰─ "unlock"
 ├─┬─ "locks/"
 │  ╰─ "<n>"
 ╰─┬─ "proofs/"
    ╰─ "<name>"
```

The `/entry/` paths carry the pending entry's fields: the `/entry/` branch
itself carries the entry's canonical bytes with the proofs map cleared, the
field paths carry
each field's canonical encoding, and `/entry/lock` is deliberately not
exposed — the lock containers' framed programs are what a pairing runs,
not bytes a program resolves. The proofs are accessed via dynamic
`/proofs/<name>` paths, the named proofs of the entry's proofs map. The
`/locks/<n>` paths are the resolvable view on the entry's lock list: the
value of `/locks/<n>` is the canonical byte encoding of the entry's lock
at position `n`, and a position the entry's lock list does not carry
fails the resolution closed.

An example unlock container for authorizing a verifier program that
closes with a `check-signature` check looks like this, in shape. The
governing lock container frames the pairing's verifier program, and the
unlock container carries the pairing's prover program: a push-only
program whose steps deposit the values the pairing carries — the
author's claim values and the entry values the pairing binds through the
`/entry/` key paths above — into the deposit table. The deposit table,
not a parameter stack, is the only state the paired verifier program
opens.

In the canonical pairing, the `sign-message` squeeze the verifier run
squeezes from its own re-traced absorb history is the challenge the
unlock container's proof material signs: the proof material verifies
against the signature key the log state publishes at the run's anchor
key path, and the freshness derivation binds the evidence to the pending
entry's position — the position values and the proposal content, the
entry's `ops` region of [Multiproof Evidence](#multiproof-evidence),
never the entry's own container bytes. The unlock statement therefore
carries no dependence on the entry's container regions: a builder
composes the pending position from the entry's ops, mints the unlock
evidence over that position, and builds the entry around the unlock, and
no value the freshness binds changes in that composition.

### [Lock Containers](#lock-containers)

A lock container is a verifier multiproof container the entry's lock list
carries. Its family payload frames the verifier program the pairing runs,
and its program's verdict is the success value its run reports.

Every entry has a list of key-paths and the associated lock containers that are
used to validate events with mutations to those parts of the key-value pair
store. The path column of the list is the key path each container's
`context` attribute names; a container that names no key path, or names the
root path, is a root lock container. Below is an example of what the
list of lock containers looks like:

```json
"locks": [
  [ "/", "<root lock container>" ],
  [ "/delegated/mike/", "<mike lock container>"],
  [ "/delegated/walker/", "<walker lock container>"],
  [ "/delegated/dave/", "<dave lock container>"],
]
```

The executor exposes a number of cryptographic operations to the programs
the lock containers frame, outlined above. To ensure maximum safety,
no program run has direct access to any of the data in events or the key-value
pair store. Instead, the run's instructions take data ids as references to
data, and the values the executor resolves from the run context are the only
data a run sees. You've already seen in the examples above how the programs
resolve their state keys through the run context.

Each lock container has a key-path that it governs and there may be multiple
lock containers for each key-path that get executed in the order in which they
are listed in the log event's lock containers list. If a branch contains
branches/leaves that do not have a lock container associated with them then the
parent branch lock container also governs them and validates any subsequent
events that mutate those parts of the key-value store. A container whose
`context` attribute names a branch binds only the proposals that publish on
that branch; a container that names none, or names the root path, is a
candidate root container the pairing runs against every proposal.

When a pairing of the proposed event runs, the record it binds names the
published path — the key-path the entry's mutations modify — and the
run context resolves its data ids against the log's root branch: the
program's ids are the key-paths without their root separator, so one
state key path serves every entry the log replays.

#### [The Affected Key Paths](#the-affected-key-paths)

Every mutation `op` of a proposed event contributes its key path to the
entry's affected paths: an `update` stores the value
at the path, a `delete` removes it, and a `noop` touches the path without
storing one so the authorization containers evaluate the policy that
governs it. Each affected path demands its own authorization evidence,
which is how a `noop` tightens the proof a proposal needs:

As an example let us assume the proposed event has the following `op` entries:

```json
"ops": [
    { "update": [ "/forks/001/foo", { "str": [ "bar" ] } ] },
    { "update": [ "/forks/001/move", { "str": [ "zig" ] } ] },
]
```

The affected paths of the proposal are `"/forks/001/foo"` and
`"/forks/001/move"`, and the authorization evidence the proposal carries
names each path through its `context` attribute. The proposal's evidence
rides the delegation structure under `"/forks/"`, and the governing lock
container that validates the proposal is the one that governs the paths
it publishes.

Now, assume the set of mutation `op` values in the proposed event is
the following:

```json
"ops": [
    { "update": [ "/forks/001/foo", { "str": [ "bar" ] } ] },
    { "noop": [ "/forks/" ] },
    { "update": [ "/forks/001/move", { "str": [ "zig" ] } ] },
]
```

The affected paths now include `"/forks/"` because of the `noop` mutation
value. This demonstrates the use of the `noop` to "widen" the authorization
duty of the proposed events: the proposal now carries one authorization
evidence for `"/forks/"` as well, under the lock container that governs
it. NOTE: the `noop` operation is only useful for widening the affected
path set of the proposed event and cannot shrink it. This effectively
elevates the level of proof required to make the proposed event valid,
assuming that the closer to the root key-path the affected set gets, the
closer to the owner—and thus less delegated—the proof capabilities get.
The entry's context — the longest common branch key-path of its `ops` —
stays the structural summary of the affected set.

#### [Lock Container Execution Order](#lock-container-execution-order)

Here is another example to clarify which lock containers get executed and in
which order. Assume you have a key-path structure like the following:

```
─┬─ "/"
 ╰─┬─ "tpubkey"
   ├─ "pubkey"
   ├─ "hash"
   ╰─┬─ "delegated/"
     ├─┬─ "mike/"
     │ ╰─── "endpoint"
     ├─┬─ "walker/"
     │ ╰─── "peerid"
     ╰─┬─  "dave/"
       ╰─── "endpoint"
```

And also assume the current entry has the following list of lock containers
associated with each key-path:

```json
[
  [ "/", "<root lock container>" ],
  [ "/delegated/mike/", "<mike lock container>"],
  [ "/delegated/walker/", "<walker lock container>"],
  [ "/delegated/dave/", "<dave lock container>"],
]
```

If a proposed entry only contains an `op` to `update("/foo")` then the only
lock container whose pairing gets run is the one associated with the `"/"`
key-path because `"/foo"` is in the `"/"` branch. The run context in that
case resolves the program's ids at the paths the `"/"` branch carries.

If the proposed entry only contains an `op` to
`update("/delegated/mike/endpoint")` then the pairing of the lock container
for `"/"` runs first, and if
it fails then the pairing of the lock container for `"/delegated/mike/"` runs because
`"/delegated/mike/endpoint"` is in the `"/delegated/mike/"` branch. In both cases
the run context resolves the same absolute state paths, and the
`"/delegated/mike/"` container's context attribute binds the pending
record's published path.

Lock containers associated with branches closer to the root branch execute first
and if they succeed, no further lock containers are executed. This allows lock
containers closer to the root branch to override the lock containers closer to the
leaves; as it should be. If the provenance log owner wishes to override an
update made to a delegated branch/leaf, their evidence takes precedence as long as
it causes a lock container closer to the root branch to succeed. So in this
example, the proposed next entry with evidence that satisfies the `"/"` branch
lock container will take precedence over a proposed next entry with evidence that
only satisfies the `"/delegated/mike/"` lock container.

#### [Example Lock Container](#example-lock-container)

Assume that applying the mutation ops from foot (i.e. first event) to head
(i.e. most recent) creates the following key-value store state:

```
─┬─ "/"
 ╰─┬─ "keys/"
   ╰─── "primary"
```

A lock container may reference the value of the signature key through the
verifier program its family payload frames. The program over the
`"/keys/primary"` state key carries this shape — the canonical lock program
of the reference implementation, with the id the check resolves:

1. `open` — the deposit table the paired prover run deposited, which
   the run loads fail-closed as its first instruction;
2. `check-freshness` — the position-derived freshness of the pending
   record;
3. `check-path` — the subject, position, and context bindings of the
   evidence;
4. `check-key` — the publication binding of the evidence;
5. the canonical labeled `absorb` steps — the fourteen labeled steps of
   the statement derivation, whose values the run context resolves and
   the program order fixes;
6. `challenge` — the `sign-message`-labeled squeeze of 32 octets from
   the absorb history the run re-traced;
7. `push-proof` — the expected type `multisig`, and the `/proofs/entry/`
   name: the Multisig material the entry attaches over the challenge;
8. `check-signature` — the key id `keys/primary` and the `sign-message`
   label: the pushed Multisig material verifies against the signature
   key the log state publishes at `/keys/primary`, over the
   `sign-message` squeeze step 6 recorded.

Since lock containers are associated with a key-path which specifies when/if it is
executed, the above program will always reference the signature key associated
with the `/keys/primary` state key regardless of which key-path the container
is associated with because it anchors an absolute key-path. The same
constructor anchors the program over any state key instead:

This program could be carried by the `"/"`-governing container or by a
path-scoped companion such as a container whose context names `"/foo/"`.
In the latter case, the pairing binds the pending record's published path
to `"/foo/"`, and the check resolves the signature key the state publishes
at the anchor key path. This is handy for use in delegation
which is explained further down in this document.

The `check-signature` check above resolves the
key-path referencing the public key to use from the run context. The
check expects the proof material of the unlock container to carry one
[Multi-Sig][6] encoded
digital signature of the same kind as the public key. It checks the
signature over the `sign-message` squeeze the run's own `challenge`
step squeezes from its re-traced absorb history, and if the signature
is valid, the check succeeds and the run reports its verdict.

The state key the check resolves to backs one more rule, the three-way
key equality of the standing locks: the value the state key publishes,
the `public-key` attribute the evidence carries, and the key a
public-input pin of the program declares — when the program carries the
pin — MUST equal byte for byte, and any mismatch of the three rejects
the run fail-closed. A state key that publishes no value fails the
check closed.

Lock containers may themselves frame programs that carry several ordered
checks standing in for logical "and" and "or" combinations of the check
chains the earlier versions of this specification carried. In those cases,
precedence is established by the "check counter". The check counter starts
at zero and is incremented every time a check instruction runs and fails.
A failed check also returns any pushed value it consumed, so a later check
of the same program can try the same material. The check count of the run
that accepts a proposed entry is the count of its failed checks, and it is
one input of [Resolving Competing Entries](#resolving-competing-entries),
the ordered rule that resolves a conflict between competing proposed
entries; the count alone
no longer decides that conflict.

The explicit check steps give the ladder its shape. A verifier program
that closes with an `or` verdict whose referenced checks run the
threshold-verified material first, then the single-signer-verified
material, admits the entry's evidence in the `or` order: a run whose
material verifies under the threshold check reports count 0, a run whose
threshold check fails and whose material verifies under the single-signer
check reports count 1, and a run whose material verifies under neither
check rejects closed. If there are two competing entries and one provides
a valid threshold proof and the other provides a valid single-signer
proof, the one with the threshold proof takes precedence over the one with
the single-signer proof because the check count is lower for the entry
with the threshold proof.

In the case where competing entries satisfy the same lock container with the
same check count, the tie no longer resolves through the entries' context
key-paths or through any content identifier:
[Resolving Competing Entries](#resolving-competing-entries) resolves it
through the dominant run's governing lock container key path, then through
the proof class of the evidence, then through the canonically lower declared
public key, and then through the later consumed one-time state position. The
rule terminates for any set of competitors, so resolving a tie no longer
depends on entry creators' proof choices.

#### [Delegation](#delegation)

The lock container mechanism is designed to support delegation. By adding
lock containers associated with branches/leaves whose framed programs can
be satisfied by evidence generated by 3rd parties, the owner of a log is
delegating the management of those branches/leaves to those people/services.
The precedence and check counter mechanism is designed to resolve any
conflicts between competing entries, giving a hierarchy of who can override
whom when updating a log.

In the example from above, let us assume we have the following:

```
─┬─ "/"
 ╰─┬─ "tpubkey"
   ├─ "pubkey"
   ├─ "hash"
   ╰─┬─ "delegated/"
     ├─┬─ "mike/"
     │ ├─── "pubkey"
     │ ╰─── "endpoint"
     ╰─┬─ "walker/"
       ├─── "pubkey"
       ╰─── "peerid"

```

And also assume the current entry has the following list of lock containers
associated with each key-path:

```json
[
  [ "/", "<root lock container>" ],
  [ "/delegated/mike/", "<mike lock container>"],
  [ "/delegated/walker/", "<walker lock container>"],
]
```

Each delegated branch's lock container frames the same canonical program
shape as the root container, anchored over the branch's absolute key path:
the delegated branch locks its own key through the same constructor over
the branch's absolute path, and the lock's statement names the branch it
governs through its `context` attribute. The program's `check-signature`
carries the key id `delegated/mike/pubkey`, the state key path without its
root separator, so the pairing resolves the same absolute path in every
branch a delegated entry carries and Mike's evidence satisfies the check
with the key the branch publishes.

If Mike wished to update the value associated with the
`"/delegated/mike/endpoint"`, he would create a new Entry with a single `op`:

```json
"ops": [
    { "update": [ "/delegated/mike/endpoint", { "str": [ "https://cryptid.tech" ] } ] },
]
```

When validating his proposed entry for my log, first the pairing of the
`"/"` lock container would run and it would fail because Mike does not
possess the capability of creating evidence (e.g. a signature over the
recorded `sign-message` challenge) for his entry that satisfies the `"/"`
lock container. After that fails, the pairing of the lock container that
names the `"/delegated/mike/"` branch executes, and its published path
binding accepts the proposal. If Mike's unlock container's proof material
is digitally signed with the secret key that is associated with the public
key value stored under `"/delegated/mike/pubkey"` then the entry validates
and is accepted.

If Walker wanted to update the value associated with
`"/delegated/walker/peerid"` then he would also create a new proposed event
and sign his unlock container's proof material with the key pair associated
with the public key stored under `"/delegated/walker/pubkey"`, and the same
program shape anchored at `delegated/walker/pubkey` — the
`"/delegated/walker/"` container — works for him because its `context`
attribute names the branch his entry publishes on.

#### [Forced recovery using precedence](#forced-recovery-using-precedence)

The purpose of the precedence is to create lock containers with the hardest
to hack and most secure checks as the top precedences with less secure
checks having lower precedence. Today, the most secure kind of check is a
threshold proof generated through the cooperation of multiple independent
people/services using a quantum-resistant one-time signature schemes such as a
threshold Lamport signature. The winner ladder of
[Resolving Competing Entries](#resolving-competing-entries) keeps this order
for evidence classes: the `threshold` proof class outranks the
`single-signer` class, and the standing root program runs the threshold
check first in its ladder. When a root program orders a threshold check
ahead of a single-signer check, then if a signing
capability is compromised and the attacker creates a new entry using a
single-signer proof, the rightful owner of the log can then create a
competing entry with the same sequence number using a threshold proof. The
log "protocol" demands that the higher precedence entry to be chosen as the
next valid entry and not the one created by the attacker who does not command
the log's threshold set.

Most importantly, if a public key pair is compromised and an attacker attempts
a takeover by creating an entry using a signature proof, the rightful owner can
then contact their friends—or a threshold recovery service—and have them create
a threshold signature over a new entry that takes precedence over the
attacker's entry. The new entry with the threshold signature can then contain a
key rotation and key revocation mutation for the virtual key-value store
marking the compromised key as revoked as well as establishing a new valid
public keypair all without breaking the chain of trust in the log.

You can think of this recovery scenario as a digital "social recovery" where
your friends collaborate to generate the threshold signature to recover your
control over your log. This can be applied in a number of real-world scenarios
such as board control over a corporation's identity log, heirs collaborating
with the deceased's counsel to take over the deceased's logs, or even parents
co-signing with their minor children to update the children's log for some
reason.

One especially useful application is empowering maintainers of a Git repository
with full identity and access management (IAM) capabilities. By requiring that
the `"/"` branch lock container's framed program carry a `check-signature`
threshold check over the `maintainers` threshold public key as the highest
precedence, then the threshold group associated
with the "maintainers" threshold public key has full control over every
key-value pair in the provenance log. Maintainers can force rotate to a new
signing key for a contributor to recover to a known-good key. They can also
force rotate a contributor's signing key to NULL and remove their ability to
contribute to the repository. They can delegate branches and leaves in
contributors' provenance logs to enable a repository-wide service to update the
contributors' logs as needed. In short, a design like this gives the
maintainers of the repository full control over the IAM for contributors to the
repository all without a centralized server/service such as Github or Gitlab.

#### [The Root Lock Container](#the-root-lock-container)

The root key path `"/"` carries exactly one multiproof verifier container,
and the framed program of that container is the root program: the
authorization program whose checks the explicit steps run in their fixed
program order. The canonical root program of
[The Standing Root Authorization Program](#the-standing-root-authorization-program)
closes with the two-check `or` ladder:

1. The threshold authorization check runs first. The material it verifies
   proves possession of `t` shares of the log's threshold set, such as the
   threshold recovery signature of the social recovery above, and it
   verifies under the threshold public key the program's public-input
   block pins.
2. The single-key authorization check runs second. The material it
   verifies proves possession of the log's active single-signer key, and
   it verifies under the single-signer public key the block pins.
3. Further checks may follow at later program positions. A deployed root
   program MAY order threshold evidence per signer set: each signer set
   of a log — a faction — gets a check position of its own, and the
   earlier position outranks the later one in the winner rules of
   [Resolving Competing Entries](#resolving-competing-entries).

The run reports its verdict with the consumed check count as the verdict
value: the count of the run's failed checks is the check position the
winner rules compare, so a run whose material satisfies the first check
of the ladder reports count 0, and a run whose material satisfies a later
check reports the count of the checks that failed before it.

Genesis installs the root program. The two genesis classes the acceptance
gate authorizes — the log-foot entry under the VLAD first lock, and the
fork-child genesis under the parent governing container — both carry the
standing lock set. The log-foot genesis's first lock is the
canonical genesis verifier container the VLAD signs, the fork-child
genesis keeps its parent governing container as the first lock its VLAD
carries, and both classes seed `Log.first_lock` from `vlad.message()`.
A proposal that changes the lock structure of the `"/"`
key path carries the new structure in the locks its entry presents,
and the installation detection compares the framed program
bytes of the root lock: a root lock whose framed program
differs from the program the entry's locks replace installs
its own structure. A proposal
whose root lock frames no program, or whose framed program fails to
decode, rejects with a named root-pattern error.

The standing root lock program anchors the two key paths the log state
stands on: its threshold check verifies under the public-input pin that
equals the published `/keys/recovery` value, the log's threshold set, and
its single-key check verifies under the pin that equals the published
`/keys/primary` value, the log's active signature key. The
canonical genesis construction of
[The Canonical Genesis Construction](#the-canonical-genesis-construction)
installs both keys, and the anchor paths do not move through a rotation:
a rotation entry publishes its successor key and its successor's
possession proof, and the lock containers re-seal over the refreshed
block on every authorized entry.

The recovery tier is the threshold set the `/keys/recovery` anchor
backs. The genesis ceremony backs the anchor with a real t-of-n Lamport
threshold share set whose shares are real material in the holders'
possession, and the threshold evidence a recovery entry verifies proves
possession of `t` shares of that set. Each consumed share is a one-time
leaf: the one-time guard of the [Multi-Proof Specification][11] (0.5.0)
records the leaf index of every share a run consumes, the site persists
that guard state, and an evidence whose share leaf is already recorded
rejects the entry fail-closed.

The material the standing program's checks verify consumes one-time
state: every authorization a standing run verifies rides a scheme whose
codec class carries the `one-time` property of the scheme-suite registry,
so a governing run's verification consumes a one-time state position.

#### [The Standing Root Authorization Program](#the-standing-root-authorization-program)

The standing root authorization program is the canonical program the root
key path carries. A deployment MAY frame a different root program; the
canonical program is what the reference implementation frames when no
other is supplied. Its public-input block carries nine values in index
order: the canonical context prefix the statement rules pin, then the
authorized entry's position set, then the two anchor keys.

- `public:<0>` — the protocol label octets;
- `public:<1>` — the protocol-version octets (the varuint encoding the
  [Multi-Transcript Specification][12] (0.2.0)'s Protocol Context
  defines);
- `public:<2>` — the sponge-mode octets: the active sponge mode id's
  varuint encoding;
- `public:<3>` — the seqno of the entry the program authorizes, in its
  canonical varuint encoding;
- `public:<4>` — the entry's previous-entry link, in its canonical
  multihash encoding;
- `public:<5>` — the entry's lipmaa link, in its canonical multihash
  encoding;
- `public:<6>` — the log's genesis or foot link, in its canonical
  multihash encoding; the genesis entry's own foot value is the empty
  value, because the foot of the genesis entry is the entry's own hash;
- `public:<7>` — the threshold recovery public key, the published
  `/keys/recovery` value, in its canonical Multikey encoding;
- `public:<8>` — the single-signer public key, the published
  `/keys/primary` value, in its canonical Multikey encoding.

The absorb list runs in canonical order: `public:<0>` through
`public:<8>` in index order, then the vlad, then the published
`/keys/recovery` value, then the published `/keys/primary` value, then
`/entry/ops`, then the `/locks/<n>` values of the entry in index order,
then the `/proofs/<name>` values in canonical name order except
`/proofs/entry/`. The absorbed values bind the authorization to the
whole lock set: every prover proof of the pairing is created by
committing to the locks of the current entry, along with the other
absorbed data, before the challenge that generates the proof data
derives.

The program runs its steps in order:

1. `open` — the deposit table the paired prover run deposited, which the
   run loads fail-closed as its first instruction;
2. the absorb list of the block, the anchor keys, and the entry in the
   canonical order above;
3. `challenge` — the `sign-message` squeeze: the label is the UTF-8
   octets of `sign-message` and the out-length is 32;
4. `push-proof` — the run resolves the `/proofs/entry/` path and pushes
   the authorization material into the run's data, bound to the
   Multi-Sig type it names;
5. `check-detached-signature` — the threshold check, whose key id is the
   public-input id `public:<7>`: the material verifies under the
   threshold public key over the recorded squeeze;
6. `check-detached-signature` — the single-signer check, whose key id is
   the public-input id `public:<8>`: the material verifies under the
   single-signer public key over the same squeeze;
7. `or` — the closing verdict whose two step references are the
   positions of the two checks.

A threshold-material entry succeeds at count 0: the threshold check
succeeds and the single-signer check fails and returns the material. A
single-signer entry succeeds at count 1: the threshold check fails,
returns the material, and the single-signer check succeeds. An entry
whose material satisfies neither check rejects closed.

The lock containers that carry the program re-seal per authorized entry
over the nine-value block: the framed program bytes stay stable across the
entries, and the block values and the container attributes carry the
authorized entry's own position set. A site that adopts the log pins the
framed root program at first contact.

### [Resolving Competing Entries](#resolving-competing-entries)

Two or more proposed entries compete when they carry the same sequence
number, the same previous-entry link, and the same lipmaa link: at most one
of them becomes the log's next entry, and the competition resolves to
exactly one winner. The rule below is the complete resolution algorithm.

**The dominant run.** For each competitor that passed every step of
[Validating a Proposed Entry](#validating-a-proposed-entry), the run that
accepted it is its dominant run: in the root-first lock execution order of
step 5, the first lock container run that succeeds. Each lock container run
starts its check counter at zero, so a dominant run's count is the count of
the succeeding run alone; the checks a failed run consumed do not carry
into it. The dominant run identifies
the governing lock container's key path and that run's check count.

**The ladder.** Over the fully valid competitors, in order:

1. The entry whose dominant run has the lower check count wins. The check
   count is the dominant run's declared check position: the count of the
   checks that failed before the succeeded check of the run's closing
   verdict. A run whose material satisfies the first check of
   the program's ladder reports
   count 0, and a run whose material satisfies a later check reports the
   count of the checks that failed before it, so a run whose material
   satisfied an earlier check has the lower count.
2. Competitors whose dominant runs carry equal check counts resolve by the
   dominant run's governing lock container key path: the entry whose dominant
   run ran under the key path closer to the root `"/"` branch wins. The rule
   of the earlier versions compared the entries' context key-paths here; the
   governing lock container's key path is the compared value now.
3. Competitors that still resolve as equal resolve by the proof class the
   scheme-suite registry of the [Multi-Proof Specification][11]
   classifies: the entry whose evidence carries a `threshold` class proof
   wins over an entry whose evidence carries only a `single-signer` class
   proof.
4. Competitors of equal proof class resolve by their declared public keys:
   the entry whose evidence declares the canonically lower public key
   wins. The evidence's claims carry the declared key, so the compared
   bytes are content-determined and arrive in one canonical form. No rung
   compares the entries' own content, and no rung compares content
   identifiers.
5. Competitors whose evidence declares the same canonical public key
   resolve by the consumed one-time state position: the entry whose
   evidence consumed the later one-time state position wins. The standing
   root program's checks verify one-time codec classes only
   ([The Root Lock Container](#the-root-lock-container)), so the competitors
   that reach this rung carry one-time evidence, and a reuse of a consumed
   one-time position rejects at validation, before the ladder runs.

The ladder terminates for every input. The rungs compare only evidence
facts — check counts, governing key paths, registry classes, declared
keys, and consumed one-time state positions — and every rung either
separates the competitors or falls through to the next rung. A competitor
whose declared key already carries a consumed one-time position rejects as
a reuse before the ladder compares anything. A competitor cannot ride
another competitor's evidence: the freshness derivation of the Multi-Proof
Specification binds evidence to one proposal's content, so two competing
entries derive their evidence over different proposal contents, and one
evidence set verifies against at most one of them. Two competitors of equal
content are the same entry, not a rivalry. The rule therefore always ends
with exactly one winner: the winner enters the log through the normal append
path, and every loser is a rejected proposal.

## [The Canonical VLAD Verifier Program](#the-canonical-vlad-verifier-program)

The reference implementation frames one canonical verifier program for
the log-foot genesis: the canonical genesis verifier container the VLAD
signs. The container is a verifier multiproof container of the
[Multi-Proof Specification][11] (0.5.0): its header carries the
`multiproof-evidence` sigil, the container version tag, and the verifier
role id, its attribute table carries the genesis statement attributes,
and its family payload frames the canonical program. The VLAD's combined
signature is over the container's canonical verifier-container bytes,
the log seeds `Log.first_lock` from `vlad.message()`, and the container
the pairing runs is the container the VLAD signed, byte for byte.

The canonical genesis verifier program carries this shape:

1. `open` — the deposit table the paired prover run deposited, which
   the run loads fail-closed as its first instruction.
2. the canonical `absorb` steps in canonical order: `public:<0>`, then
   `public:<1>`, then `public:<2>` — the protocol label, the protocol
   version, and the sponge mode the public-input block carries — then
   `public:<3>`, the ephemeral genesis public key octets, then the
   `/entry/` field ids in the entry's canonical field order (the
   `/entry/vlad` id among them), then the `/proofs/<name>` ids in
   canonical name order except `/proofs/entry/`, then the `/locks/<n>`
   ids in index order.
3. `challenge` — the `genesis` squeeze: the label is the UTF-8 octets
   `genesis` and the out-length is 32. The run squeezes it from its own
   re-traced absorb history, and the traced message is this squeeze.
4. `push-vlad-signature` — the run pushes the VLAD's own combined
   signature into the run's data.
5. `push-proof` — the run resolves the `/proofs/entry/` path, binds the
   payload to the expected type it names, and pushes the detached
   genesis authorization into the run's data.
6. `check-combined-signature` — the leaf-0 check, whose key id is the
   public-input id `public:<3>`: the combined signature's embedded
   message MUST equal the executing container's canonical
   verifier-container bytes byte for byte.
7. `check-detached-signature` — the leaf-1 check, whose key id is the
   public-input id `public:<3>`: the detached genesis authorization
   verifies over the squeeze the `challenge` step recorded.
8. `and` — the closing verdict whose two step references are the
   positions of the two genesis checks.

The genesis order checks leaf 0 first and leaf 1 second, in program
order: the leaf-0 check runs before the leaf-1 check, and the run
reports its verdict only when both pass through the closing `and` step.
The one-time guard of the [Multi-Proof Specification][11] (0.5.0)
records each consumed leaf, the site persists the guard state, and a
genesis that replays a consumed leaf rejects fail-closed.

The container's public-input block pins the keys the program's checks
verify under. The block's values are addressable as `public:<n>` data
ids of the [Multi-Transcript Specification][12] (0.2.0): `public:<0>`
names the block's first value, and a block of four values carries the
ids `public:<0>` through `public:<3>`. The genesis signature checks
address only public-input ids — a key id that names a prover deposit, a
path, or any other source rejects at decode. The canonical container
pins the ephemeral two-leaf pair's public key, the key whose secret
signs exactly two signatures and never persists beyond the window the
canonical genesis construction defines.

The genesis tail of the program — the two push steps, the two genesis
signature checks, and the closing `and` — belongs to the genesis
container alone. The standing locks the later entries install
frame the canonical lock shape of
[Example Lock Container](#example-lock-container) instead, and their
programs close in their own checks over the state key they anchor.

## [The Canonical Genesis Construction](#the-canonical-genesis-construction)

The canonical genesis construction is the ceremony that mints the
log-foot genesis. The ceremony fixes the standing keys, the ephemeral
two-leaf pair, the genesis container, the genesis entry, and the
publication as one construction — an aborted ceremony publishes
nothing. The steps:

1. Mint the standing keys of the log: the primary single-key pair and
   the recovery t-of-n Lamport threshold share set of `n` shares with
   threshold `t`, whose shares are real material in the holders'
   possession.
2. Mint the ephemeral depth-1 Lamport-Merkle key pair of the genesis
   binding: a two-leaf pair whose leaves are leaf 0 and leaf 1, and
   which signs exactly two signatures.
3. Compose the genesis position record: a seqno of 0, an empty
   previous-entry link, an empty lipmaa link, and the entry ops the
   ceremony fixes — one `update` op per standing key path, which
   installs the `/keys/primary` value and the `/keys/recovery` value
   into the log state.
4. Compose the canonical genesis verifier container of [The Canonical
   VLAD Verifier
   Program](#the-canonical-vlad-verifier-program): the header, the
   attribute table, the public-input block, and the family payload
   that frames the canonical program.
5. Sign leaf 0 and mint the VLAD: sign the container's canonical
   verifier-container bytes with the ephemeral secret, and prefix the
   combined signature with the VLAD sigil. Leaf 0 is the combined
   identity commit, the VLAD is its byte form, and the container bytes
   are `vlad.message()` — the log's `Log.first_lock`.
6. Run the producer builder of the [Multi-Proof Specification][11]
   (0.5.0) over the container against the genesis producing context: it
   traces the canonical absorb list and squeezes the `genesis`
   challenge, and the unlock's prover run records the deposit table the
   verifier `open` loads.
7. Sign leaf 1: the ephemeral secret signs the traced message — the
   run's own re-derived squeeze — detached. This one signature act is
   the pair's second and last signature, it mints leaf 1, the detached
   genesis authorization, and the producer builder emits the genesis
   unlock's proof material for it.
8. Zeroize the ephemeral secret after the second signature: the secret
   is never persisted, the ceremony drops the key material, and no
   advanced key of the ephemeral pair enters storage.
9. Assemble the genesis entry: the `vlad` field carries the VLAD, the
   `prev` and lipmaa links stay empty, the seqno is 0, the `ops`
   region carries the ceremony's entry ops, the `locks` region carries
   the lock containers the root program installs, the entry carries
   the genesis unlock, and the proofs map carries the key-publication
   evidence the acceptance gate demands for each published standing
   key and the detached genesis authorization at the `/proofs/entry/`
   name.
10. Validate the assembled entry through the acceptance steps of
    [Validating a Proposed Entry](#validating-a-proposed-entry): the
    structural gate passes, and the first-lock run checks leaf 0 first
    and leaf 1 second.
11. Publish atomically: the VLAD, the first lock, the genesis entry,
    its proofs, and its unlock publish as one unit, and a site adopts
    the log only from a complete set.

The genesis is the log's trust root, and the construction gives a fresh
site no out-of-band method to detect a competing genesis: two
ceremonies over the same human identity produce two valid genesis
logs, and no evidence beyond first observation ranks one over the
other. Trust-on-first-use is therefore the admission rule of a fresh
site: the site pins the genesis materials at first contact — the
genesis entry, the VLAD, the first lock, and the pinned public-input
values — and rejects every entry whose chain does not reach the pinned
genesis.

The ceremony window is the interval between the minting of the
ephemeral pair and the publication. The ephemeral secret exists only
inside the window, the two leaves are its only outputs, and the
zeroization at step 8 destroys the secret before the publication set
is complete. An observer inside the window — an attacker with read
access to the minting host between steps 2 and 8 — learns the secret
before the zeroization and can produce a competing genesis of its own
under the trust-on-first-use rule above. The window closes at the
atomic publication, and a published genesis set carries no secret
material.

The fork-child genesis class follows the same ceremony with one
binding difference: the container the child's VLAD signs is the parent
governing container at the fork point, that container stays the
child's first lock, and the child's standing keys install through its
first entry's ops under the root program.

## [Forking Provenance Logs](#forking-provenance-logs)

It is possible to fork provenance logs into any number of child logs. Child
logs always start with an entry that has a sequence number of `0` and a prev
link that points at the entry in the parent log from which the child log is
forked. The lock container in the parent log entry is used as the lock
container to validate the first entry in the child log: a fork stays under
the parent governing container at the fork point, and the parent governing
container decides which evidence authorizes the child's genesis. The first
entry in the child log installs the multiproof lock containers that govern
the child from its second entry on, and the root program of
[The Root Lock Container](#the-root-lock-container) is part of that install.
The fork-child genesis under the parent governing container is one of the two
genesis classes the acceptance gate authorizes.
By convention, along with the prev link pointing to the parent, the first
entry in the child log must also contain
a mutation `op` that updates the VLAD of the parent to the `"/parent/"`
key-path. The parent VLAD is useful for when the parent log moves from one
content addressable storage to another. As long as a record mapping the
parent's VLAD to the parent log's entry addresses exists somewhere, then an
entry address can be resolved to the correct entry in the parent log.

### [Example Forking Using Delegation](#example-forking-using-delegation)

Typically, the parent log maintains information about its child forks under the
`"/forks/"` branch. Using the delegation mechanism, it is trivial
to manage forking using a separate lock container assigned to the `"/forks/"`
branch through its `context` attribute. The example shows the mechanics of a
fork; the acceptance
gate still requires the key-publication evidence for every key the entries
publish:

The governing container of the `"/forks/"` branch frames the canonical lock
program shape anchored at the branch's state key: its `check-signature`
carries the key id `forks/pubkey` and the `sign-message` label, so a
proposal whose unlock container's proof material signature verifies against
the `"/forks/pubkey"` key the parent's state publishes satisfies the
container.

The process of forking a provenance log takes two steps. The first step is
recording the information about the child log in the parent log and the
second step is publishing the child log. By convention, each child log's
information is stored under its own branch under `"/forks/"`. The child's
branch name is arbitrary but, again by convention, under its branch there is a
`"vlad"` leaf with the child's VLAD, whose message is the child log's first
lock container, and a `"pubkey"` leaf with the child's first advertised
pubkey that was also used to sign its first entry.

When creating a child log fork, we create a new entry in the parent log with
the following mutation `op` values:

```json
"ops": [
    { "noop": [ "/forks/" ] },
    { "update": [ "/forks/child1/vlad", { "bin": [ <binary child VLAD data> ] } ] },
    { "update": [ "/forks/child1/pubkey", { "bin": [ <binary child Multi-Key pubkey data> ] } ] },
]
```

This new entry's unlock container's proof material is signed using the key
pair associated with `"/forks/pubkey"`.
The `noop` mutation is used to widen the affected path set to `"/forks/"` by
including it in the `op` mutation set of key-paths. It is the longest common
branch key-path of the set, so it joins the affected path set the proposal's
authorization evidence covers, and the governing container that names
`"/forks/"` through its `context` attribute is the container whose pairing
validates the new event in the parent log.

When the pairing of the lock container associated with `"/forks/"` executes,
the framed program's checks pass — the
`check-signature` over the branch key verifies over the `sign-message`
squeeze the run squeezes from its own re-traced absorb history — and the
run reports its verdict with its check count.

Then the first entry of the child log is created with the child VLAD as its
VLAD, the prev link set to the link of the parent entry we just created. It
must
include an `op` mutation to record the parent VLAD in the
`"/forks/child1/parent"` leaf of the child's key-value store:

```json
"ops": [
    { "update": [ "/forks/child1/parent", { "bin": [ <binary parent VLAD data> ] } ] },
    { "update": [ "/forks/child1/pubkey", { "bin": [ <binary child VLAD pubkey> ] } ] },
]
```

The additional `"/forks/child1/pubkey"` in the child log records the signing
key in the child in such a way that it doesn't disrupt the delegation and
forking container execution but allows for the child log to have its own
lock containers and validate the next entry in the log. The only rule is that the
child's initial entry can only have `op` mutations under the
`"/forks/child1/"` key-path to ensure that the lock container from the
parent executes correctly and validates the child's first entry.

The unlock container of the first entry in the child log is an explicit
prover container, like every unlock container: its push-only program
deposits the entry values and its proof material carries the signature
created using the `"/forks/child1/pubkey"` key pair. The run that
validates the child's first entry is the parent governing container's
verifier run: it opens the deposit table the prover run deposits,
re-traces its own absorb steps over the `/entry/` key paths, squeezes
its own `sign-message` challenge, and verifies the proof material
against the key the parent's state publishes at
`"/forks/child1/pubkey"`.
The affected path set of the child's first entry stays under `"/forks/"`,
because the first entry in the child log only mutates key-paths under
`"/forks/"`. The context path is `"/forks/child1/"` since that is the
longest
common branch key-path in the `op` mutation set in the child's first entry.

The initial entry in the child log should also set up it's own lock containers
for governing its key-value store. The data recorded under the
`"/forks/child1/"` branch in the child's key-value store can be used with
lock containers in the child to validate the second entry in the child
provenance log
which can then remove the `"/forks/child1/"` branch if so desired.

[0]: https://cryptid.tech 
[1]: https://github.com/cryptidtech/provenance-specifications/
[2]: https://github.com/multiformats/multiformats
[3]: https://github.com/CommunitySpecification/1.0
[4]: https://github.com/bitcoin/bips/blob/master/bip-0342.mediawiki
[5]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/nonce.md
[6]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-sig.md
[7]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-key.md
[8]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/wacc.md
[9]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/vlad.md
[10]: https://github.com/cryptidtech/multi-hash.git
[11]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-proof.md
[12]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-transcript.md

[LIPMAA]: https://github.com/AljoschaMeyer/bamboo/blob/master/README.md#links-and-entry-verification
