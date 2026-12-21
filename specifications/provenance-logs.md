# Provenance Logs Specification
**Version: 0.1.0** \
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
    3. [Name-Path Space](#name-path-space)
    4. [Name-Paths](#name-paths)
    5. [Nodes](#nodes)
    6. [Values](#values)
    7. [Mutation Operations](#mutation-operations)
    8. [The Reserved Nodes](#the-reserved-nodes)
    9. [Example Mutations](#example-mutations)
4. [Authorization](#authorization)
    1. [Purposes and Families](#purposes-and-families)
    2. [Locks](#locks)
    3. [Locks in an Entry](#locks-in-an-entry)
    4. [Reference Names](#reference-names)
    5. [Evaluation Rules](#evaluation-rules)
    6. [Build Order of an Entry](#build-order-of-an-entry)
    7. [Canonical Prover and Verifier Pairs](#canonical-prover-and-verifier-pairs)
        1. [The Genesis Lock](#the-genesis-lock)
        2. [The Standing Entry-Authorization Lock](#the-standing-entry-authorization-lock)
        3. [The Key-Publication Lock](#the-key-publication-lock)
        4. [Lock Rules](#lock-rules)
    8. [Verification of an Entry](#verification-of-an-entry)
    9. [Resolving Competing Entries](#resolving-competing-entries)
    10. [The Canonical Genesis Construction](#the-canonical-genesis-construction)
    11. [One-Time Leaf Rules](#one-time-leaf-rules)
    12. [Delegation](#delegation)
    13. [Forced Recovery Using Priority](#forced-recovery-using-priority)
5. [Forking Provenance Logs](#forking-provenance-logs)
    1. [Example Fork](#example-fork)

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
cryptographically verifiable provenance log. A provenance log is a
singly-linked list of entries. Each entry holds an ordered list of mutation
operations on a tree of name-path nodes. Each node binds a lock, and the
locks decide which next entry is valid. This design gives delegatable,
recoverable, and revocable write control over the log.

### [Current Status](#current-status)

Provenance Logs are fully defined by this specification. The specification
meets the needs of the current use cases. To propose a new function for a
new use case, file an issue in this repository.

The versions 0.0.2 and 0.0.3 defined an authorization model of paired
programs. This version (0.1.0) replaces that model. The changes are:

- **Two-role Multiproof.** Each lock and each proof generator is a
  `Multiproof` of the [Multi-Proof Specification][11]. It has one of two
  roles, prover or verifier. It holds exactly one stack transcript of the
  [Multi-Transcript Specification][12].
- **Name-path nodes.** The state of a log is a tree of nodes. A node has a
  kind (`Folder` or `File`), a value for a file, and a lock binding. The
  lock binding is the 64-byte content address of a verifier lock.
- **Two ops.** The ops are `Update` and `Delete`. An `Update` carries
  optional fields. The `Noop` op is removed.
- **Reserved nodes.** The nodes `/` and `/entry` always exist. Further
  reserved nodes map the fields of the proposed entry, for example
  `/seqno`, `/ops`, and `/proofs`. No op creates, changes, or deletes a
  reserved node, except a lock-only `Update` of `/entry`.
- **The reserved `/entry` node.** The value of `/entry` is the proposed
  entry, except the entry-authorization proof. The lock of `/entry` is the
  entry-authorization lock of the log.
- **Context names.** A value that is not a node has a virtual name under
  the reserved prefix `/ctx`. One `Context` implementation for each
  validation kind binds these names.
- **No unlock.** The entry has no unlock field. The `/entry/unlock` key is
  removed. The proof data of an entry lives only in its proofs map.
- **Reference names.** A verifier reads the proof data, the entry, and the
  keys through the names of [Reference Names](#reference-names).
- **Committed-state resolution.** A plain name-path resolves against the
  committed state. An entry cannot replace the key that authorizes it.
- **Build order.** A producer builds the key-publication proofs first and
  the entry-authorization proof last.
- **Verification of an entry.** One entry-authorization run checks each
  entry. A lock runs for an op only when the op publishes a key. No
  root-to-leaf chain of locks runs.
- **Exact locks.** An entry carries exactly the locks that it evaluates.
- **Check count and two-check rule.** A passed check reports the count of
  the checks that failed before it. An entry-authorization lock holds two
  or more check commands.
- **Recovery-first priority.** The standing entry-authorization lock checks
  the recovery threshold key first and the primary key second. A recovery
  proof wins over a primary-key proof.
- **Canonical prover and verifier pairs.** This document defines three
  fixed lock transcripts, each with its prover. They are the genesis lock,
  the standing entry-authorization lock, and the key-publication lock.
- **The ladder.** The winner ladder for competing entries starts with the
  check count of the entry-authorization run.
- **64-byte defaults.** The previous link, the lipmaa link, the entry
  address, the lock address, and the canonical challenge are 64 bytes long.
- **One-time leaf rules.** The provider enforces distinct leaves in one run.
  It rejects a leaf reuse, and it persists each key advance before it
  releases a signature.
- **Position binding.** Each transcript absorbs `/entry` or
  `/ctx/entry/body` directly. The separate freshness derivation of the
  earlier versions is removed.

This release has no compatibility path. An entry of an earlier version does
not decode, and a 0.1.0 entry does not decode in an earlier implementation.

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

This document refers to the `Multiproof` container, its roles, its public
values, and the `Context` model. The normative reference for which can be
found in the [Multi-Proof Specification][11].

This document refers to the stack transcript, its commands, and its caps. The
normative reference for which can be found in the [Multi-Transcript
Specification][12].

This document refers to `vlad`s. The normative reference for which can be found
in the [vlad specification][9].

### [Terms and Definitions](#terms-and-definitions)

**DAG**
: A directed acyclic graph.

**LipmaaLinks**
: A cryptographically secure hash of some older entry in the log. The log
chooses the entry so that short paths exist between any pair of entries.

**Multihash**
: A self-describing hash value: the varuint of the hash codec, the varuint
of the digest length, and the digest octets.

**Null Link**
: The default multihash encoding, whose canonical wire form is the two
octets `00 00`.

**Seqno**
: A sequence number represented as a positive integer.

**Name-Path**
: A UTF-8 path that names one node, for example `/keys/primary`.

**Node**
: The state at one name-path: a kind, a value for a file, and a lock
address.

**Folder**
: A node that holds no value. A folder can have child nodes.

**File**
: A node that holds a value. A file has no child nodes.

**Lock**
: A verifier `Multiproof` that a node binds through its lock address.

**Lock Address**
: The 64-byte multihash content address of the canonical bytes of a lock.

**Entry-Authorization Lock**
: The lock bound to the reserved `/entry` node. It authorizes each next
entry of the log.

**Reserved Node**
: A node that the log defines. `/` and `/entry` always exist. The other
reserved nodes map the fields of the proposed entry.

**Context Name**
: A virtual name under the prefix `/ctx`. A `Context` implementation binds
it. It is not a name-path of a node.

**Key-Publishing Op**
: An `Update` op whose written value decodes as a public `Multikey`.

**Key-Publication Lock**
: A lock with the purpose `KeyPublication`. It checks possession of the key
that a key-publishing op writes.

**Proof Data**
: The single value that a prover run leaves on its stack. The producer
stores it in the proofs map of the proposed entry.

**Check Count**
: The number of plain checks that failed in a verifier run before the run
stopped.

**Committed State**
: The node tree after the ops of every accepted entry, from the foot to the
head.

**Proposed State**
: The committed state with the ops of the proposed entry applied.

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
* Multiproof locks authorize every next entry. Each node binds a lock by its
  content address. Each entry carries the locks that it evaluates. Each
  entry carries the proof data for those locks in its proofs map.
* Serialization in multiformats terms alone: entry links carry plain
  multihashes, and every store key is the canonical multihash encoding the
  entry addresses itself with.

### [Entry](#entry)

Each entry contains these fields:

1. the entry version
2. the VLAD identifier
3. the multihash link of the previous entry
4. the multihash link of the lipmaa predecessor
5. the sequence number
6. the list of mutation operations
7. the locks that the entry evaluates, as defined in [Locks in an
   Entry](#locks-in-an-entry)
8. the proofs map, which holds the named proof data that validates this
   entry

An entry has no unlock field.

The entry's links are plain multihashes. The target codec is implicit in
every link. The target is always a provenance-log entry, and the link
carries no tag beyond the hash. The log applies three address rules:

- **Self-address.** Each entry is its own content address. The address is
  the blake3 multihash with a 64-byte digest over the canonical bytes of the
  entry. Every stored address is 66 octets: the `0x1e` blake3 codec, the
  `0x40` digest length, and the 64 digest octets. The address covers every
  field of the entry, including the proofs map.
- **Implicit target codec.** A link names a provenance-log entry through
  its address alone. No link carries a codec prefix or a container
  framing around the multihash.
- **Null link.** The null link is the default multihash encoding, whose
  canonical wire form is the two octets `00 00`. The genesis position
  carries the null link in its prev field. A position off the lipmaa
  chain carries the null link in its lipmaa field.

The previous link and the lipmaa link are entry addresses. Each of them
therefore holds a 64-byte digest.

The log stores its entries keyed on the canonical multihash encoding of
each entry's content address. The store key is the link every other
entry's links name. The log's `foot` and `head` are entry links of the
same type. The foot is the first entry's link, and the head is the most
recent entry's link.

Two virtual values of the entry are available to the transcripts:

- `/entry` is the value of the reserved `/entry` file. It is the proposed
  entry with its metadata, its ops, its locks, and its proofs map, except
  the entry-authorization proof `/proofs/entry`.
- `/ctx/entry/body` is a Context name that key-publication validation
  binds. It is the proposed entry without its proofs map.

Both values hold the version, the VLAD, the previous link, the lipmaa
link, the sequence number, the ops, and the locks, in their canonical
encoding. Each canonical transcript absorbs one of them directly. Each
proof therefore binds to the position, the ops, and the locks of one
entry. The entry-authorization proof absorbs `/entry`, so it also covers
every key-publication proof.

### [Name-Path Space](#name-path-space)

The state of a provenance log is a tree of nodes. Each node has a
name-path. Each entry holds an ordered list of mutation operations on the
tree. A site verifies each entry of the log and applies its ops to the
tree. The log defines a set of [reserved nodes](#the-reserved-nodes). The
other nodes are user nodes, which the ops create. The nodes have no intrinsic meaning. They get meaning from the locks
that read them through references, and from the applications that use the
log.

### [Name-Paths](#name-paths)

A name-path is a [UTF-8](https://www.w3schools.com/charsets/ref_html_utf8.asp)
string of printable characters. The name-paths are hierarchical. They work
like the file paths of Linux, with the forward slash `/` as the separator.

1. A name-path MUST begin with the `/` character.
2. A name-path MUST NOT hold two or more `/` characters together.
3. The parent of a name-path is the name-path without its last segment. The
   parent of `/keys/primary` is `/keys`. The parent of `/keys` is `/`.

The kind of the node, not the form of the name-path, tells a folder from a
file.

### [Nodes](#nodes)

Each node has these fields:

1. **The kind.** The kind is `Folder` or `File`.
2. **The value.** A file holds one value of [Values](#values). A folder
   holds no value.
3. **The lock address.** The lock address is the content address of a
   verifier lock `Multiproof`. It is a multihash with a 64-byte digest over
   the canonical bytes of the lock. The default hash is blake3 (`0x1e`).
   Under the `fips` feature, the hash is SHA2-512 (`0x13`), with the same
   64-byte length.

The tree keeps these invariants after each op:

- Every folder holds no value, and every file holds a value.
- The parent of every node other than `/` is a folder.

A read of a file gives its value. A read of a folder gives the name-paths
of its children:

- For client code, `get_value` of a folder returns `Vec<NamePath>`.
- For a transcript, a reference to a folder pushes one canonical value: a
  varuint count, then each child name-path as varbytes.

The children of `/ops` keep the entry order. The children of every other
folder are in ascending byte order. A transcript can therefore commit to a
folder structure.

```text
<folder read> ::= <varuint count> (<varbytes child name-path>)*
```

### [Values](#values)

The value of a file is self-describing. It is one of three variants: *nil*,
*str*, or *data*. *nil* is an empty value. *str* is a UTF-8 text string.
*data* is a binary blob.

### [Mutation Operations](#mutation-operations)

An entry holds an ordered list of ops. There are two ops:

- `Update(path, { kind?, value?, lock? })` creates or changes the node at
  `path`. Each of the three fields is optional.
- `Delete(path)` removes the node at `path`.

The `Noop` op of the earlier versions is removed.

The rules of `Update`:

1. An `Update` on a name-path that does not exist creates the node. It MUST
   carry the kind and the lock. When the kind is `File`, it MUST also carry
   the value.
2. The parent of a created node MUST be an existing folder, or a folder that
   an earlier op of the same entry creates.
3. An `Update` on an existing name-path changes only the fields that it
   carries. The other fields keep their values.
4. A lock change is an `Update` that carries a lock.
5. An `Update` MUST NOT create a node under the prefix `/ctx`.
6. An `Update` of a reserved node rejects the entry. The only exception is
   a lock-only `Update` of `/entry`.

The rules of `Delete`:

1. A `Delete` of a folder that has children rejects the entry.
2. A `Delete` of `/`, of `/entry`, or of any other reserved node rejects
   the entry.

A change of kind is a `Delete` of the node, and then an `Update` that
creates the node again with the new kind.

An op that breaks a rule rejects the entry. The ops apply in list order, and
each op sees the result of the earlier ops of the same entry.

### [The Reserved Nodes](#the-reserved-nodes)

The log defines these reserved nodes. The root `/` and the entry node
`/entry` always exist. The other reserved nodes map the fields of the
proposed entry. Their values come from the entry.

| Node | Kind | Value |
|------|------|-------|
| `/` | folder | The root of the tree. Its children are the top-level nodes. |
| `/version` | file | The entry version. |
| `/vlad` | file | The VLAD of the log. |
| `/prev` | file | The previous link. |
| `/lipmaa` | file | The lipmaa link. |
| `/seqno` | file | The sequence number. |
| `/ops` | folder | The ops of the entry. Each child is `/ops/<index>`, the decimal entry index of the op, so the children keep the entry order. |
| `/locks` | folder | The locks of `Entry.locks`. Each child is `/locks/<address>`, the lowercase hex of the canonical multihash bytes of the lock address. |
| `/proofs` | folder | The proof data of the entry, named by proof name, for example `/proofs/entry` and `/proofs/keys/primary`. |
| `/entry` | file | The virtual value `/entry` of [Entry](#entry): the proposed entry except `/proofs/entry`. |

These rules apply to the reserved nodes:

1. No op can create, change, or delete a reserved node. The only exception
   is item 3.
2. The lock of `/entry` is the entry-authorization lock of the log.
3. A lock-only `Update` of `/entry` changes the entry-authorization lock.
   An op that sets the value of `/entry` or deletes it rejects the entry.
4. The prefix `/ctx` is reserved for Context names. No op can create a node
   under `/ctx`.

The genesis entry binds the first entry-authorization lock to `/entry`
with an `Update` that carries only a lock. Each later lock change on
`/entry` is also a lock-only `Update`. The old lock checks the entry that
holds the change.

### [Example Mutations](#example-mutations)

The listings below use a readable form of the ops. A lock address is shown
as a name in angle brackets.

Assume that an entry holds these ops:

```json
"ops": [
    { "update": [ "/app", { "kind": "folder", "lock": "<lock A>" } ] },
    { "update": [ "/app/name", { "kind": "file", "value": { "str": [ "foo" ] }, "lock": "<lock A>" } ] },
    { "update": [ "/app/move", { "kind": "file", "value": { "str": [ "zig" ] }, "lock": "<lock A>" } ] },
]
```

After the site verifies the entry and applies its ops, the tree holds these
nodes, together with the nodes of the earlier entries:

```json
{
    "/app": { "kind": "folder", "lock": "<lock A>" },
    "/app/name": { "kind": "file", "value": "foo", "lock": "<lock A>" },
    "/app/move": { "kind": "file", "value": "zig", "lock": "<lock A>" },
}
```

A read of `/app` gives the array `[ "/app/move", "/app/name" ]`.

Then assume that the next entry holds these ops:

```json
"ops": [
    { "update": [ "/app/name", { "value": { "str": [ "bar" ] } } ] },
    { "update": [ "/app/move", { "lock": "<lock B>" } ] },
    { "delete": [ "/app/move" ] },
]
```

The first op changes only the value of `/app/name`. The second op changes
only the lock of `/app/move`. The third op removes `/app/move`. After the
site applies the ops, the tree holds these nodes:

```json
{
    "/app": { "kind": "folder", "lock": "<lock A>" },
    "/app/name": { "kind": "file", "value": "bar", "lock": "<lock A>" },
}
```

None of these ops publishes a key, so no op lock runs. The
entry-authorization run covers every op of the entry.

## [Authorization](#authorization)

This section defines how the locks of the log authorize each next entry.
The [Multi-Proof Specification][11] defines the container, and the
[Multi-Transcript Specification][12] defines the commands. This section
defines the provenance-log `Context` implementations, the canonical
transcripts, and the log rules.

### [Purposes and Families](#purposes-and-families)

A provenance log uses these purposes:

| Purpose | Id | Meaning |
|---------|---:|---------|
| `EventAuthorization` | 0 | The proof authorizes the entry as the next event of the log. |
| `KeyPublication` | 1 | The proof shows possession of a key that the entry publishes. |

A provenance log uses these proof families:

| Family | Id | Meaning |
|--------|---:|---------|
| `Signature` | 0 | The proof is a [Multi-Sig][6] signature. |
| `Mpcith` | 1 | The proof is an MPC-in-the-head proof, for a key that cannot sign, such as an ML-KEM key. |

The provenance-log container type is:

```rust
pub type Multiproof = multi_proof::Multiproof<Purpose, Family>;
```

The purpose and the family encode as their varuint id. Any other id
rejects at decode.

### [Locks](#locks)

A lock is a verifier `Multiproof`. Its transcript pushes the proof data and
the public keys through references, and then it runs the checks.

1. A lock MUST have the verifier role. A prover container used as a lock
   rejects the entry.
2. A prover never runs during verification. A prover runs only in the
   producer, when the producer builds an entry.
3. The proof data lives in the proofs map of the proposed entry. A lock
   reads it through a `/proofs/` reference.
4. A lock comes from the log, never from proof data. The producer of the
   next entry cannot choose the transcript that checks it.
5. A node binds a lock through its lock address. The lock address is the
   content address of the canonical bytes of the lock.

### [Locks in an Entry](#locks-in-an-entry)

`Entry.locks` carries exactly the locks that the entry evaluates. These are:

1. the entry-authorization lock: the committed `/entry` lock. A genesis
   entry has no committed `/entry` lock. It runs the genesis lock of the
   VLAD, which the VLAD carries, so `Entry.locks` does not carry it
2. the leaf lock of each key-publishing op, which is the lock bound to its
   name-path in the proposed state

These rules apply:

- Each lock appears once in `Entry.locks`, even when several nodes bind
  it.
- The content address of each carried lock MUST match the lock address that
  selects it.
- A missing evaluated lock rejects the entry.
- An extra lock, which the entry does not evaluate, rejects the entry.
- A binding can reference a lock that the entry does not carry. That lock
  becomes necessary only when a later entry publishes a key at that
  name-path.
- A lock that no node binds stops being part of the active set of the log.

The genesis entry runs the genesis lock of the VLAD, which is
`vlad.message()`. The VLAD carries that lock, so `Entry.locks` does not
carry it.

### [Reference Names](#reference-names)

`provenance-log` has three `Context` implementations, one for each
validation kind. The three implementations share one interpreter:

| Validation kind | Lock that runs | Context names that it binds |
|-----------------|----------------|-----------------------------|
| Genesis validation | the genesis lock of the VLAD | `/ctx/vlad/multisig`, `/ctx/container` |
| Entry validation | the `/entry` lock | none |
| Key-publication validation | the leaf lock of a key-publishing op | `/ctx/proposed/<path>`, `/ctx/entry/body` |

Each `Context` resolves these reference names:

- **A plain name-path of a user node**, such as `/keys/primary`, resolves
  against the committed state. An entry cannot replace the key that
  authorizes it.
- **The reserved files** `/version`, `/vlad`, `/prev`, `/lipmaa`, and
  `/seqno` resolve to the fields of the proposed entry.
- **The reserved folders** `/ops`, `/locks`, and `/proofs` hold the ops, the
  locks, and the proof data of the proposed entry.
- **`/entry`** is the virtual value of the reserved `/entry` file. It is the
  serialized proposed entry, except `/proofs/entry`.
- **`/proofs/<name>`** is one proof data value of the proposed entry.
- **`/proofs/entry`** is the entry-authorization proof data.
- **A folder** resolves to the canonical folder read of
  [Nodes](#nodes): a varuint count, then each child name-path as varbytes.

The Context names resolve only in the validation kind that binds them:

- **`/ctx/vlad/multisig`** is the inner Multisig of the log's VLAD.
- **`/ctx/container`** is the canonical bytes of the executing container.
- **`/ctx/proposed/<path>`** resolves `<path>` against the proposed state.
- **`/ctx/entry/body`** is the proposed entry without its proofs map. A
  key-publication transcript absorbs it, because `/entry` holds the
  key-publication proof itself.

Key-publication validation also resolves two relative names:

- **`key`** resolves to `/ctx/proposed<context path>`.
- **`proof`** resolves to `/proofs<context path>`.

The committed-state rule:

- A plain name-path resolves against the committed state. The proposed
  entry cannot change the value that a plain name-path gives. An entry that
  replaces `/keys/primary` is therefore still checked against the old
  `/keys/primary`.
- A `/ctx/proposed/<path>` name resolves against the proposed state. A
  transcript reads a user node of the proposed state only through this
  explicit name.

The relative names `key` and `proof` use the context path of the run. The
run of a key-publishing leaf lock sets the context path to the name-path of
the published key. For example, with the context path `/keys/primary`,
`key` resolves to `/ctx/proposed/keys/primary` and `proof` resolves to
`/proofs/keys/primary`.

A name that does not resolve is an evaluation error. A Context name that
the running validation kind does not bind does not resolve. It never resolves to
empty bytes.

### [Evaluation Rules](#evaluation-rules)

Each provenance-log `Context` runs the commands of a transcript in order:

1. A command error or a stack violation is an evaluation error.
2. A failed plain check pushes `Failed` and increments the check count.
   The run continues.
3. A passed plain check pushes `Success(count)` and stops the run. `count`
   is the check count before the pass.
4. A failed verify form is an evaluation error.
5. A passed verify form pushes nothing. The run continues.
6. A check count above 256 is an evaluation error.

A run returns one of two outcomes:

- A verifier run returns `Verified(Option<CheckCount>)`. The value is
  `Some(count)` when the run stops with `Success(count)`. The value is
  `None` when the run ends without a pass. A lock passes only when the
  value is `Some`.
- A prover run returns `Proof(bytes)`. `bytes` is the single final value on
  the stack.

Each run has its own sponge. The sponge domain is the octets
`b"provenance-log/multiproof-v1"`. The sponge uses the active sponge mode
of the build: Keccak-f1600 by default, SHAKE256 under `fips`. A proof
verifies only in the mode that made it.

A stateful key, such as a Lamport-Merkle key, advances when it signs. The
provider persists the advanced key before it releases the signature. The
advance stays persisted when a later command of the run fails.

### [Build Order of an Entry](#build-order-of-an-entry)

A producer builds an entry in this order:

1. Stage the entry body: the version, the VLAD, the links, the sequence
   number, the ops, and the locks that the entry evaluates. The proofs map
   is empty.
2. For each key-publishing op, run the prover that matches its leaf lock,
   with the name-path of the op as the context path. Store its proof data at
   `/proofs<path>`. The canonical key-publication prover absorbs
   `/ctx/entry/body` and `key`.
3. Run the entry-authorization prover. It absorbs `/entry`, which is the
   whole entry except `/proofs/entry`. Store its proof data at
   `/proofs/entry`.

The entry-authorization proof absorbs `/entry`, so it covers every
key-publication proof. The erasure of one key-publication proof fails the
leaf lock run and the entry-authorization run.

### [Canonical Prover and Verifier Pairs](#canonical-prover-and-verifier-pairs)

Each canonical verifier has a canonical prover. Both are constants of
`provenance-log`. The prover repeats the absorb and squeeze commands of its
verifier, and then signs. Both runs derive the same challenge, because both
absorb the same values under the same labels.

The listings use these conventions:

- Each public value has an index. A bytes value shows its octets as a
  string, for example `"entry"`. A reference shows its name.
- `0x40` is the canonical varuint of 64, the squeeze length. Each canonical
  challenge is therefore 64 bytes long.
- The comment after each command shows the stack. The top is on the right.

#### [The Genesis Lock](#the-genesis-lock)

The genesis lock is the message of the VLAD. It authorizes the genesis
entry. Its purpose is `EventAuthorization`, and its family is `Signature`.
It holds two checks.

```text
public values:
  0  reference  /ctx/vlad/multisig
  1  reference  /ctx/container
  2  bytes      <ephemeral public key>
  3  reference  /proofs/entry
  4  bytes      "entry"
  5  reference  /entry
  6  bytes      "sign-message"
  7  bytes      0x40

transcript:
  push(0)                            # vlad
  push(1)                            # vlad container
  push(2)                            # vlad container key
  check_combined_signature_verify    # (empty)
  push(3)                            # sig
  push(4)                            # sig "entry"
  push(5)                            # sig "entry" entry
  absorb                             # sig
  push(6)                            # sig "sign-message"
  push(7)                            # sig "sign-message" 0x40
  squeeze                            # sig ch
  push(2)                            # sig ch key
  check_detached_signature           # Success(0) or Failed
```

1. `check_combined_signature_verify` checks the VLAD. The provider
   confirms three facts:
   - The embedded message equals `/ctx/container` byte for byte.
   - The signer codec is on the ephemeral allowlist.
   - The leaf index is recorded for the run.
2. `check_detached_signature` checks the genesis proof over the challenge.
   The provider rejects a leaf index that equals the VLAD leaf index.
3. A genesis entry with a valid proof passes with `Success(0)`.

The genesis prover absorbs the same value, squeezes, and runs `sign` under
the ephemeral handle:

```text
public values:
  0  bytes      "entry"
  1  reference  /entry
  2  bytes      "sign-message"
  3  bytes      0x40
  4  bytes      <ephemeral key handle>

transcript:
  push(0) push(1) absorb
  push(2) push(3) squeeze            # ch
  push(4)                            # ch handle
  sign                               # sig
```

#### [The Standing Entry-Authorization Lock](#the-standing-entry-authorization-lock)

The genesis entry binds the standing entry-authorization lock to `/entry`.
It authorizes every entry after the genesis until an entry changes the
`/entry` lock. Its purpose is `EventAuthorization`, and its family is
`Signature`. It holds two checks.

```text
public values:
  0  reference  /proofs/entry
  1  bytes      "entry"
  2  reference  /entry
  3  bytes      "sign-message"
  4  bytes      0x40
  5  reference  /keys/recovery
  6  reference  /keys/primary

transcript:
  push(0)                            # sig
  push(1) push(2) absorb             # sig
  push(3) push(4) squeeze            # sig ch
  over                               # sig ch sig
  over                               # sig ch sig ch
  push(5)                            # sig ch sig ch recovery
  check_detached_signature           # sig ch Success(0), or sig ch Failed
  pop                                # sig ch
  push(6)                            # sig ch primary
  check_detached_signature           # Success(1), or Failed
```

1. A proof under the recovery threshold key passes the first check. The
   run stops with `Success(0)`.
2. A proof under the primary key fails the first check. The run pops
   `Failed`, pushes the primary key, and passes the second check with
   `Success(1)`.
3. A proof under neither key fails both checks. The run ends with
   `Verified(None)`, and the lock does not pass.

`/keys/recovery` and `/keys/primary` are plain name-paths, so they resolve
against the committed state. An entry that writes a new primary key is
checked against the old one.

The prover absorbs the same value, squeezes, and runs `sign` under the
event-signer handle. The producer's provider maps that handle to the key
it holds: the primary key, or the recovery threshold key.

```text
public values:
  0  bytes      "entry"
  1  reference  /entry
  2  bytes      "sign-message"
  3  bytes      0x40
  4  bytes      <event-signer handle>

transcript:
  push(0) push(1) absorb
  push(2) push(3) squeeze            # ch
  push(4)                            # ch handle
  sign                               # sig
```

#### [The Key-Publication Lock](#the-key-publication-lock)

The key-publication lock checks possession of one published key. A
key-publishing leaf binds it. Its purpose is `KeyPublication`, and its
family is `Signature`. It holds one check. The verification of an entry
runs it with the name-path of the published key as the context path.

```text
public values:
  0  reference  proof
  1  bytes      "entry"
  2  reference  /ctx/entry/body
  3  bytes      "key"
  4  reference  key
  5  bytes      "sign-message"
  6  bytes      0x40

transcript:
  push(0)                            # sig
  push(1) push(2) absorb             # sig
  push(3) push(4) absorb             # sig
  push(5) push(6) squeeze            # sig ch
  push(4)                            # sig ch key
  check_detached_signature           # Success(0) or Failed
```

The key-publication prover absorbs the same values, squeezes, and runs
`sign` under the handle of the published key:

```text
public values:
  0  bytes      "entry"
  1  reference  /ctx/entry/body
  2  bytes      "key"
  3  reference  key
  4  bytes      "sign-message"
  5  bytes      0x40
  6  bytes      <published key handle>

transcript:
  push(0) push(1) absorb
  push(2) push(3) absorb
  push(4) push(5) squeeze            # ch
  push(6)                            # ch handle
  sign                               # sig
```

A key that cannot sign, such as an ML-KEM key, proves possession with the
`Mpcith` family and `check_mpcith`. The listings above show the `Signature`
family only.

#### [Lock Rules](#lock-rules)

`provenance-log` enforces these rules on every lock that an entry
evaluates:

1. A lock MUST be a verifier container.
2. An `EventAuthorization` lock MUST hold two or more check commands. A
   plain check and a verify form each count as one check command.
3. The leaf lock of a key-publishing op MUST have the purpose
   `KeyPublication`.
4. A prover never runs during verification.

An entry that breaks a lock rule rejects with a named error.

### [Verification of an Entry](#verification-of-an-entry)

A site builds the committed state from the ops of each accepted entry, from
the foot to the head. It builds the proposed state from a copy of the
committed state and the ops of the proposed entry. Then it verifies the
proposed entry in this order:

1. **Run the entry-authorization lock.** Entry validation runs the
   `/entry` lock of the committed state. For a genesis entry, genesis
   validation runs the genesis lock of the VLAD. A proposal that changes the `/entry` lock is checked by
   the old lock. The run MUST return `Success(count)`. The count ranks
   competing entries.
2. **Run the key-publishing leaf locks.** For each key-publishing op,
   key-publication validation runs the lock bound to its leaf name-path in
   the proposed state. The context
   path is the leaf name-path. The run MUST return `Success`.
3. **Check the locks.** `Entry.locks` MUST hold exactly the evaluated
   locks, as [Locks in an Entry](#locks-in-an-entry) defines. Each content
   address MUST match.
4. **Apply the ops.** Apply the ops by the rules of [Mutation
   Operations](#mutation-operations) and [The Reserved
   Nodes](#the-reserved-nodes).

Each lock run evaluates as a verifier over an empty stack, with a fresh
sponge and a check count of zero. A failure at any step rejects the entry
and leaves the log unchanged. The site commits the entry only after every
step passes.

No root-to-leaf chain of locks runs. The entry authorization covers the
metadata, the ops, the locks, and the key-publication proofs. An op that
publishes no key therefore needs no op lock.

A log MUST reject the null VLAD as its identifier.

### [Resolving Competing Entries](#resolving-competing-entries)

Two or more proposed entries compete when they carry the same sequence
number, the same previous-entry link, and the same lipmaa link. At most
one of them becomes the next entry of the log. The competition resolves to
exactly one winner. `provenance-log` owns this rule.

**The winning run.** For each competitor that passed every step of
[Verification of an Entry](#verification-of-an-entry), the winning run is
its entry-authorization run. All entry authorization runs at `/entry`, so
each competitor has exactly one winning run.

**The ladder.** Over the fully valid competitors, in order:

1. The entry whose entry-authorization run has the lowest check count wins.
2. Competitors with equal check counts resolve by the proof class of the
   provider registry. A `threshold` class proof wins over a
   `single-signer` class proof.
3. Competitors of equal proof class resolve by the public key that the
   passed check used. The entry with the canonically lower public key
   wins. No rung compares the entry content or a content identifier.
4. Competitors with the same public key resolve by the one-time leaf
   position. The entry whose proof used the later leaf wins. A leaf reuse
   rejects at validation, before the ladder runs.

The earlier rung that compared the distance of a key path to the root `/`
is removed. All entry authorization runs at `/entry`, so that rung cannot
separate competitors.

The ladder terminates for every input. Each rung either separates the
competitors or falls through to the next rung. A competitor cannot use the
proof of another competitor. Each proof absorbs `/entry` or
`/ctx/entry/body`, so it verifies only for one entry. Two competitors with the same body and
the same proofs are the same entry. The ladder therefore always ends with
exactly one winner. The winner enters the log through the normal append
path, and every loser is a rejected proposal.

**Recovery-first priority.** The standing entry-authorization lock checks
the recovery threshold key first. A threshold recovery proof therefore
gets `Success(0)`, and a primary-key proof gets `Success(1)`. Rung 1
selects the lower count. Assume that an attacker steals the primary key
and publishes an entry at sequence number `n`. The recovery key holders
make a competing entry at sequence number `n` with a threshold proof. That
entry wins, and the entry of the attacker is rejected. The recovery entry
can then rotate `/keys/primary` to a new key.

### [The Canonical Genesis Construction](#the-canonical-genesis-construction)

The canonical genesis construction is the ceremony that makes the first
entry of a log. The ceremony publishes all its outputs as one unit. An
aborted ceremony publishes nothing.

1. Make the standing keys of the log: the primary key pair, and the
   recovery t-of-n Lamport threshold share set. The shares are real
   material in the possession of the holders.
2. Make the ephemeral depth-1 Lamport-Merkle key pair. It has two leaves,
   leaf 0 and leaf 1, and it signs exactly two signatures.
3. Make the genesis lock of [The Genesis Lock](#the-genesis-lock) with the
   ephemeral public key as its bytes value.
4. Sign the canonical bytes of the genesis lock container with leaf 0, as
   a combined signature. Prefix the combined Multisig with the VLAD sigil.
   This is the VLAD. `vlad.message()` is the genesis lock.
5. Stage the genesis entry body:
   - the VLAD
   - the sequence number 0 and the null previous and lipmaa links
   - an `Update` that binds `/entry` to the standing entry-authorization
     lock of [The Standing Entry-Authorization
     Lock](#the-standing-entry-authorization-lock)
   - the `Update` ops that create the folder `/keys` and the files
     `/keys/primary` and `/keys/recovery`. Each of the two files binds the
     key-publication lock of [The Key-Publication
     Lock](#the-key-publication-lock).
   - the locks that the entry evaluates: the standing entry-authorization
     lock and the key-publication lock
   - an empty proofs map
6. Run the key-publication prover for `/keys/primary` and for
   `/keys/recovery`. Store the proofs at `/proofs/keys/primary` and
   `/proofs/keys/recovery`.
7. Run the genesis prover. Its `sign` uses leaf 1 to sign the genesis
   challenge. Store the proof at `/proofs/entry`.
8. Zeroize the ephemeral secret after the second signature. The secret is
   never persisted.
9. Validate the entry through [Verification of an
   Entry](#verification-of-an-entry), with the genesis lock as the
   entry-authorization lock.
10. Publish the VLAD, the genesis lock, and the genesis entry with its
    proofs as one unit.

The genesis is the trust root of the log. A fresh site has no out-of-band
method to detect a competing genesis. Two ceremonies for the same human
identity make two valid logs. Trust-on-first-use is therefore the
admission rule of a fresh site. The site pins the genesis entry, the VLAD,
and the genesis lock at first contact. It rejects every entry whose chain
does not reach the pinned genesis.

The ceremony window is the interval between step 2 and step 10. The
ephemeral secret exists only inside this window. An attacker with read
access to the host during the window can learn the secret and make a
competing genesis. The window closes at publication, and the published set
holds no secret material.

### [One-Time Leaf Rules](#one-time-leaf-rules)

A one-time key, such as a Lamport-Merkle key or a Lamport threshold share,
consumes one leaf for each signature. The provider enforces these rules:

1. **Distinct leaves in one run.** Two checks in one run cannot use the
   same leaf. In the genesis lock, the detached signature MUST NOT use the
   leaf of the VLAD.
2. **No reuse.** The provider records each consumed leaf index for each
   key. A signature with a recorded leaf index rejects the entry. The site
   persists this record.
3. **Persist before release.** The producer's provider persists the
   advanced key before it releases a signature. A crash after the release
   therefore cannot cause a leaf reuse.

The leaf budget follows from these rules. Each published key pays for its
own key-publication proof. A rotation entry publishes the successor key
and the proof of the successor key.

### [Delegation](#delegation)

The owner of a log can delegate write access through the `/entry` lock.
The owner appends an entry with two kinds of ops:

1. `Update` ops that create the key of the delegate, for example the file
   `/delegated/mike/pubkey`, bound to the key-publication lock. The entry
   carries the key-publication proof of the delegate key.
2. A lock-only `Update` of `/entry` that binds a delegating
   entry-authorization lock.

The delegating lock keeps the two standing checks first. It runs `over` and
`over` before the check of `/keys/primary`, so the signature and the
challenge stay on the stack. After that check, it runs `pop`, pushes
`/delegated/mike/pubkey`, and runs a third `check_detached_signature`:

```text
transcript:
  push(0)                            # sig
  push(1) push(2) absorb             # sig
  push(3) push(4) squeeze            # sig ch
  over over push(5)                  # sig ch sig ch recovery
  check_detached_signature           # sig ch Success(0), or sig ch Failed
  pop over over push(6)              # sig ch sig ch primary
  check_detached_signature           # sig ch Success(1), or sig ch Failed
  pop push(7)                        # sig ch delegate
  check_detached_signature           # Success(2), or Failed
```

The public values 0 to 6 are those of [The Standing Entry-Authorization
Lock](#the-standing-entry-authorization-lock). The public value 7 is the
reference `/delegated/mike/pubkey`. Each extra failed check raises the
count:

- A recovery proof passes with `Success(0)`.
- A primary-key proof passes with `Success(1)`.
- A delegate proof passes with `Success(2)`.

The owner therefore keeps the higher priority. An owner entry wins over a
competing delegate entry at the same sequence number. The old `/entry` lock
checks the entry that installs the delegating lock. The owner removes the
delegation with a later lock-only `Update` of `/entry` that binds a lock
without the delegate check.

A passed delegate check authorizes the whole entry. The delegate can
therefore write any op that the entry-authorization lock covers. The owner
limits a delegate through the priority order and through revocation.

### [Forced Recovery Using Priority](#forced-recovery-using-priority)

The priority order puts the hardest-to-attack checks first. Today, the most
secure kind of check is a threshold proof that several independent people
or services make together. A threshold Lamport signature is an example of
such a proof, and it resists quantum attack. The standing
entry-authorization lock checks the recovery threshold key first.

Assume that an attacker gets the primary key and makes a new entry. The
owner then asks friends, or a threshold recovery service, to make a
threshold signature over a competing entry at the same sequence number.
The recovery proof gets `Success(0)`, and the attacker's proof gets
`Success(1)`. The competing entry therefore wins by [Resolving Competing
Entries](#resolving-competing-entries). It can rotate the compromised key,
mark it as revoked, and publish a new primary key. The chain of trust of
the log does not break.

This recovery is a digital "social recovery". Your friends make the
threshold signature together, and you get back control over your log.
Many real-world cases can use it:

- a board that controls the identity log of a corporation
- heirs who work with the counsel of a deceased person to take over the
  logs of that person
- parents who co-sign with their minor children to update the log of a
  child

One useful application is identity and access management (IAM) for the
maintainers of a Git repository. Each contributor log uses the
`maintainers` threshold key as its `/keys/recovery` value. The maintainers
then have full control over every node of the log. They can rotate the
signing key of a contributor to a known-good key. They can also rotate it
to NULL and remove the ability of the contributor to commit. This design
needs no central server or service such as Github or Gitlab.

## [Forking Provenance Logs](#forking-provenance-logs)

A provenance log can fork into any number of child logs. The fork model has
these rules:

1. A child log has its own VLAD and its own genesis lock. It follows [The
   Canonical Genesis Construction](#the-canonical-genesis-construction).
   Its first entry has the sequence number `0`.
2. The parent log records the child in the folder `/forks/<child>`. The
   file `vlad` holds the child VLAD. The file `pubkey` holds the first
   primary key of the child.
3. The child log records the parent VLAD in the file `/parent`.
4. No previous link crosses logs. The child genesis carries the null
   previous link.

The parent VLAD is useful when the parent log moves from one content
addressable storage to another. A record can map the parent VLAD to the
entry addresses of the parent log. When that record exists, an entry
address resolves to the correct entry in the parent log.

### [Example Fork](#example-fork)

The `<child>` name is arbitrary. This example uses `child1`. The process of
forking a provenance log takes two steps:

1. Record the child in the parent log. The parent appends an entry with
   these ops:

   ```json
   "ops": [
       { "update": [ "/forks", { "kind": "folder", "lock": "<key-publication lock>" } ] },
       { "update": [ "/forks/child1", { "kind": "folder", "lock": "<key-publication lock>" } ] },
       { "update": [ "/forks/child1/vlad", { "kind": "file", "value": { "data": [ <binary child VLAD data> ] }, "lock": "<key-publication lock>" } ] },
       { "update": [ "/forks/child1/pubkey", { "kind": "file", "value": { "data": [ <binary child Multi-Key pubkey data> ] }, "lock": "<key-publication lock>" } ] },
   ]
   ```

   The first op is necessary only when `/forks` does not exist yet. The
   `/entry` lock of the parent authorizes this entry. The op on
   `/forks/child1/pubkey` publishes a key. Its leaf lock therefore runs, and
   the entry carries a key-publication proof at
   `/proofs/forks/child1/pubkey`. The ops on the folders and on
   `/forks/child1/vlad` publish no key, so no op lock runs for them.
   The key-publication proof proves possession of the child key. The
   producer of the parent entry must therefore hold a key handle for the
   child primary key.

2. Publish the child log. The child genesis records the parent VLAD:

   ```json
   "ops": [
       { "update": [ "/parent", { "kind": "file", "value": { "data": [ <binary parent VLAD data> ] }, "lock": "<key-publication lock>" } ] },
   ]
   ```

   The genesis lock of the child VLAD authorizes the child genesis. The
   child genesis also binds its own standing entry-authorization lock to
   `/entry`, and it publishes its own `/keys/primary` and `/keys/recovery`.

A reader can confirm the fork in both directions. The parent log names the
child VLAD under `/forks/child1/vlad`, and the child log names the parent
VLAD under `/parent`.

[0]: https://cryptid.tech 
[1]: https://github.com/cryptidtech/provenance-specifications/
[2]: https://github.com/multiformats/multiformats
[3]: https://github.com/CommunitySpecification/1.0
[4]: https://github.com/bitcoin/bips/blob/master/bip-0342.mediawiki
[5]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/nonce.md
[6]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-sig.md
[7]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-key.md
[9]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/vlad.md
[10]: https://github.com/cryptidtech/multi-hash.git
[11]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-proof.md
[12]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-transcript.md

[LIPMAA]: https://github.com/AljoschaMeyer/bamboo/blob/master/README.md#links-and-entry-verification
