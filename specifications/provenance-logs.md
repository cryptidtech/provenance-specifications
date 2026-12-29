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
    5. [The Name-Value Store](#the-name-value-store)
    6. [Mutation Operations](#mutation-operations)
    7. [The Keys Rule](#the-keys-rule)
    8. [The Possession Rule](#the-possession-rule)
    9. [The Reserved Names](#the-reserved-names)
    10. [Example Mutations](#example-mutations)
4. [Authorization](#authorization)
    1. [Purposes and Families](#purposes-and-families)
    2. [Locks and Bindings](#locks-and-bindings)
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
operations on a name-value store, and each entry carries a complete binding
list: name-path to lock pairs. The binding lists decide which next entry is
valid. This design gives delegatable, recoverable, and revocable write
control over the log.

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
- **Name-value store.** The state of a log is a map of name-paths onto
  values. A value is *nil*, *str*, or *data*. Folders are the branch
  prefixes of stored names, and the store holds leaf names alone.
- **Two ops.** The ops are `Update` and `Delete`. An `Update` carries one
  value. The `Noop` op is removed, and no op carries a lock field.
- **Binding lists.** Each entry carries a complete binding list. A binding
  pairs one name path with one verifier `Multiproof`, the lock. The
  binding at `/` carries the `EventAuthorization` purpose, and every
  collection holds a grant. The genesis entry binds the standing
  entry-authorization lock at `/`, and the VLAD of the log commits the
  genesis lock whose one check the genesis proof carries.
- **Context names.** A value that is not a store name has a virtual name
  under the reserved prefix `/ctx`. One `Context` implementation for each
  validation kind binds these names.
- **No unlock.** The entry has no unlock field. The proof data of an entry
  lives only in its proofs map.
- **Reference names.** A verifier reads the proof data, the entry, and the
  keys through the names of [Reference Names](#reference-names).
- **Committed-state resolution.** A plain name-path resolves against the
  committed state. An entry cannot replace the key that authorizes it.
- **Build order.** A producer builds the possession proofs and the
  op and binding run proofs first, and the entry-authorization proof last.
- **The decision rule.** The governing bindings are the binding list of
  the previous entry. The binding at `/` runs one time per entry, with
  the proof `entry`. Every other binding of the collection of an op
  target or of a binding change runs one time per target. The runs
  replay on a fixed schedule: the entry-authorization run goes first,
  then the op targets in op order, then the binding changes in their
  list order; per target, the covering bindings run root first and
  then in binding position order. The first failed run stops the
  entry, with the run name in the error.
- **Exact proofs.** The proofs map carries exactly the proof data that the
  runs of the entry require, keyed on the proof-name set.
- **The proof cap.** The proofs map of an entry carries at most 256
  proofs. The builder counts the required runs before it signs, both
  decoders reject a proofs map above the cap, and the verifier rejects
  a schedule above the cap before the first run.
- **The `pqc` profile.** With the `pqc` feature of the build, the
  digests the provider hashes carry 64
  octets, a `pqc` build and a non-`pqc` build do not verify the proofs
  of each other. The released build carries the profile by default:
  the default feature set of the `provenance-log` crate names the
  `pqc` profile. The feature set is consensus-critical: a verifier of
  one log keeps one feature set for the life of the log line.
- **The keys rule.** An update whose value decodes as a `Multikey` sits
  under `/keys/`, and an update under `/keys/` carries a public `Multikey`.
- **The possession rule.** An op that writes a public `Multikey` under
  `/keys/` needs a possession proof of that key. The proof is the run
  of the standing key-publication lock that the governing binding list
  carries at `/keys/`, over that op; its challenge the entry body, the
  op index, and the published key derive.
- **Check count rule.** A passed check reports the count of the checks
  that failed before it. A check count above the cap is an evaluation
  error.
- **Recovery-first priority.** The standing entry-authorization lock checks
  the recovery threshold key first and the primary key second. A recovery
  proof wins over a primary-key proof.
- **Canonical prover and verifier pairs.** This document defines the
  fixed lock transcripts. They are the genesis lock, a verifier-only
  container whose table carries no prover, and the standing
  entry-authorization lock and the key-publication lock, each with its
  prover.
- **The ladder.** The winner ladder for competing entries starts with the
  check count of the entry-authorization run.
- **CID links.** The previous link, the lipmaa link, the entry address,
  and the log links are CIDs of IPFS [CID version 1][13]. Every link whose
  digest names an entry carries the `provenance-log-entry` target codec,
  and the null links carry the null CID. The wire is the multiformats form
  alone, and the wire version is 9. Wire version 9 does not read wire
  version 8: a version-8 log does not verify in a wire-9 implementation,
  and it needs a new genesis, because no migration ships.
- **One-time leaf rules.** The provider enforces distinct leaves in one run.
  It rejects a leaf reuse, and it persists each key advance before it
  releases a signature.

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
: The null CID: the CID version one whose target codec is the identity
codec and whose multihash is the null multihash. The genesis position
carries it in its links.

**Seqno**
: A sequence number represented as a non-negative integer. The first
entry of a log carries `0`.

**Name-Path**
: A UTF-8 path that names one value or one branch of the store, for
example `/keys/primary`. A branch path carries the trailing separator.

**Value**
: The state at one leaf name-path: one of *nil*, *str*, or *data*.

**Branch**
: A name-path with the trailing separator. A branch names the whole
subtree under it, and the store holds branch prefixes only implicitly,
as the prefixes of the stored leaves.

**Leaf**
: A name-path without the trailing separator. A leaf names one value of
the store.

**Lock**
: A verifier `Multiproof` that a binding carries.

**Lock Address**
: The 66-octet multihash of the canonical bytes of a lock: the two
multihash prefix octets and the 64-octet digest.

**Binding**
: One name-path to lock pair of the binding list. The binding at `/` is
the standing entry-authorization binding.

**Binding List**
: The complete binding set of the log after one entry, one binding per
name path, in ascending path order. Every entry carries one list.

**Governing Binding List**
: The binding list of the previous entry. The decision rule evaluates a
proposed entry against it.

**Entry-Authorization Lock**
: The lock of the standing entry-authorization binding at `/`. It
authorizes each next entry of the log.

**Reserved Name**
: A name the log defines. The store rejects every op on a reserved name
or its subtree.

**Genesis Lock**
: The verifier `Multiproof` that the VLAD of a log commits. It
authorizes the genesis entry.

**Context Name**
: A virtual name under the prefix `/ctx`. A `Context` implementation binds
it. It is not a name-path of the store.

**Key-Publishing Op**
: An `Update` op whose written value decodes as a public `Multikey`.

**Key-Publication Lock**
: A lock with the purpose `KeyPublication`. It checks the possession
proof of the key that a key-publishing op writes, through the
possession check of the log.

**Proof Data**
: The single value that a prover run leaves on its stack. The producer
stores it in the proofs map of the proposed entry.

**Check Count**
: The number of plain checks that failed in a verifier run before the run
stopped.

**Committed State**
: The name-value store after the ops of every accepted entry, from the foot
to the head.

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
* The binding list of each entry carries every lock of the log after the
  entry, one verifier `Multiproof` per name path. The decision rule
  evaluates the governing binding list of the previous entry, and the
  proofs map holds the proof data of those runs.
* Serialization in multiformats terms alone: the wire opens with the
  `provenance-log-entry` codec, the links are CIDs, and the wire version
  is 9.

### [Entry](#entry)

Each entry contains these fields, in the wire order:

1. the entry version
2. the VLAD identifier
3. the CID link of the previous entry
4. the CID link of the lipmaa predecessor
5. the sequence number
6. the list of mutation operations
7. the binding list, the complete binding set of the log after the
   entry, as defined in [Locks in an Entry](#locks-in-an-entry)
8. the proofs map, which holds the proof data of the runs the decision
   rule requires, keyed by proof name

An entry has no unlock field. The wire carries no entry address: the
address of an entry is the address that its complete canonical wire
digests, and the site recomputes it.

The wire opens with the `provenance-log-entry` codec and carries the
wire version `9` alone. The version `8` and every earlier version reject
at decode. The wire is the multiformats form alone, and a version-9
read carries no read of an earlier wire: a log whose entries carry the
wire version `8` decodes in no wire-9 implementation, and it needs a
new genesis. Recreate the log from a fresh genesis ceremony, because no
migration ships.

The VLAD slot is positional. The genesis entry carries the full VLAD in
the slot: the VLAD whose message is the genesis lock container and
whose commit digest digests the identity commit. Every entry above the
genesis carries the CID of the VLAD instead: the `CIDv1` whose target
codec is the VLAD codec and whose 64-octet multihash digests the
canonical bytes of the genesis VLAD, under the log's digest rule — the
rule digests entry addresses and VLAD CIDs with blake3, and with
SHA2-512 under the `fips` build. The two forms are disjoint on the
wire, and each form keys to its position: a genesis entry that carries
a CID and a later entry that carries a full VLAD reject alike. The
carried CID of a later entry must equal the CID the rule mints over the
pinned genesis VLAD, and a carried CID whose digest rides another codec
than the rule rejects even where its bytes name the same VLAD. The
readable JSON names the forms with their fields: the `vlad` field
carries the VLAD at the genesis, and the `vlad_cid` field carries the
CID above it.

The genesis entry also stages the identity commit beside the VLAD: the
proofs map carries the commit bytes at the proof name `vlad`, and no
entry above the genesis re-carries them. The commit is the combined
`Multisig` whose digest the genesis VLAD carries, and [The VLAD
specification][9] defines the commit check that binds the two.

The proofs map of an entry carries at most 256 proofs. The builder
counts the proof names the schedule requires before it signs, the
binary decoder counts the proofs before it decodes the proofs map, the
readable decoder rejects a proofs map above the cap after it decodes,
and the verifier rejects a schedule above the cap before the first
run. `MAX_PROOFS_PER_ENTRY` is 256.

The log applies these link rules:

- **Self-address.** Each entry is its own content address. The address
  is one CID whose target codec is the `provenance-log-entry` codec and
  whose hash is the multihash over the complete canonical bytes of the
  entry, including the proofs map. The default build digests the entry
  with blake3, and the `fips` build digests it with SHA2-512; the digest
  is 64 octets either way, so the address multihash carries the two
  prefix octets and the 64 digest octets, 66 octets in total.
- **Link form.** The previous link and the lipmaa link carry the same
  CID form as the entry address: the CID version one, the
  `provenance-log-entry` target codec, and the 64-octet digest. A link
  whose version is not the CID version one, whose target codec is not
  `provenance-log-entry`, or whose digest is not 64 octets rejects the
  entry. The null link alone is exempt from the three checks.
- **Null link.** The null link is the null CID. The genesis position
  carries the null link in its prev field, and a position off the lipmaa
  chain carries the null link in its lipmaa field.

The readable form carries every value as a named struct, and every
byte string as a multibase string. A link carries the readable struct
of the CID: `version`, the number of the CID version; `encoding`, the
name of the link's target codec; and `hash`, the struct of the
multihash over the target, whose `codec` names the hash codec and
whose `hash` carries the digest as a multibase string. Both link
positions of the vector below carry the null link struct, with the
`identity` target codec and the null multihash behind it. The vector's
entry carries the full VLAD in its `vlad` field: the
`message` as a multibase string, and the `commit` struct, whose `codec`
names the digest codec and whose `hash` carries the digest as a
multibase string. The readable
wire test of the released `provenance-log` pins the readable form of a
store-only entry over the null links at
`tests/serde_multiformats_readable.rs:30`, copied byte for byte:

```text
const EXPECTED_ENTRY_JSON: &str = r##"{"version":9,"vlad":{"message":"bp2aybqigiiaaacaaaejqcdjpobzg633gomxwk3tuoj4qablfnz2he6ibayxwk3tuoj4qaddtnftw4llnmvzxgylhmuaq4l3lmv4xgl3smvrw65tfoj4qcdjpnnsxs4zpobzgs3lboj4qcbttnftw4zlsbuaacaacaabqkaaeaybqgaafbyaqabqoa4aaeaadauaaibqaa4ea","commit":{"codec":"blake3","hash":"f400989fc5af39b179fc8c86f1cb21f289c8e696b82c1ef1be612942d52241d1f37ee65b7588e5b5340f2ae31839e5fddcd06975a96350e6a38611c8860dc0d7347"}},"prev":{"version":1,"encoding":"identity","hash":{"codec":"identity","hash":"f00"}},"lipmaa":{"version":1,"encoding":"identity","hash":{"codec":"identity","hash":"f00"}},"seqno":0,"ops":[{"Update":{"path":"/one","value":{"Str":"one"}}}],"locks":[{"path":"/","container":{"purpose":"event-authorization","family":"signature","public_values":[{"bytes":"zL"},{"reference":"/proofs/entry"},{"bytes":"zCSjSaz4"},{"reference":"/entry"},{"bytes":"z3BKX6hjk68ubGCCo6"},{"reference":"/keys/recovery"},{"reference":"/keys/primary"},{"reference":"signer"}],"verifier":"zBWG8w7iLK824QZdWfDLE6xT1AJq","prover":"z8fNdhVVgxKqRiK83"}}],"proofs":{"entry":"z2HVrfCHw7nz4PiwxxM1E45sgib9UY58NW6E"}}"##;
```

The vector shows the readable entry end to end: the wire version `9`,
the VLAD with its message and its commit digest, the two null links,
the sequence number, the ops, the binding list, and the proofs map.
The `fips` build pins the same vector at
`tests/serde_multiformats_readable.rs:37`, with the digest the build
serves.

The foot of the log is the address of its first entry, and the head is
the address of its most recent entry. Both carry the link form. The
anchors are checks of every verification pass: the pass rejects a log
whose foot is not the address of its entry at sequence number `0` with
`FootLinkMismatch`, and a log whose head is not the address of its
entry at the highest sequence number with `HeadLinkMismatch`. The
append path holds the same chain rules: a link the map already carries
rejects as a duplicate before any replay, the previous link must be
the head, the entry must carry the next sequence number, a fork
candidate above the lipmaa range rejects, and the log holds at most
1,000,000 entries.

Two virtual values of the entry are available to the transcripts:

- `/entry` is the proposed entry without its entry-authorization proof.
  It is the complete canonical wire with the proof name `entry` dropped
  from the proofs map.
- `/ctx/entry/body` is a Context name that a binding run binds. It is
  the proposed entry without its proofs map: the wire up to and
  including the binding list.

Both values hold the version, the VLAD, the links, the sequence number,
the ops, and the binding list, in their canonical encoding. Each
canonical transcript absorbs one of them directly. Each proof therefore
binds to the position, the ops, and the bindings of one entry.
[The Keys Rule](#the-keys-rule) derives every possession challenge from
the body value and the op index.

### [Name-Path Space](#name-path-space)

The state of a provenance log is the name-value store: a map of
name-paths onto values. Each entry holds an ordered list of mutation
operations on that map. A site verifies each entry of the log and applies
its ops to the store. The store holds leaf name-paths alone, and the
branch prefixes of the stored leaves are the folders of the namespace.
The log defines a set of [reserved names](#the-reserved-names). The
other names are user names, which the ops create. The names have no
intrinsic meaning. They get meaning from the locks that the binding
list binds, and from the applications that use the log.

A plain name-path of the store resolves against the committed state. An
entry cannot replace the value that authorizes it.

### [Name-Paths](#name-paths)

A name-path is a [UTF-8](https://www.w3schools.com/charsets/ref_html_utf8.asp)
string. The name-paths are hierarchical. They work
like the file paths of Linux, with the forward slash `/` as the separator.

1. A name-path MUST begin with the `/` character.
2. A name-path MUST NOT hold two or more `/` characters together. The
   decoder rejects a name-path whose separator run names an empty
   segment, and no rule collapses a run of separators to one separator.
3. The parent of a name-path is the name-path without its last segment. The
   parent of `/keys/primary` is `/keys/`. The parent of `/keys/` is `/`.
4. A name-path carries at most 1024 octets of UTF-8 and at most 32
   separator characters. A name-path over either bound rejects.
5. A leaf name-path carries no trailing separator, and a branch
   name-path ends with the separator.
6. A name-path segment carries no control character, and the two dot
   segments `.` and `..` reject: the store is a tree of names, and the
   segments that walk a directory tree in a file system name nothing in
   it.

The branch or leaf form of the name-path, not the stored state, tells a
branch from a leaf.

### [The Name-Value Store](#the-name-value-store)

The store maps every stored leaf name-path onto one value. The value is
self-describing. It is one of three variants: *nil*, *str*, or *data*.
"nil" is an empty value. "str" is a UTF-8 text string. "data" is a
binary blob, and its payload can carry the canonical wire bytes of a
published key. [The Keys Rule](#the-keys-rule) tells which writes are
key publications.

The canonical value frame is the varuint of the value id, and then, for
the payload-carrying ids, the varuint of the payload length and the
payload:

```text
<value>       ::= 0 <empty>            # nil
                | 1 <varuint> <utf8>   # str
                | 2 <varuint> <octets> # data
```

The store keeps these invariants after each op:

- Every stored name-path is a leaf, and a leaf carries exactly one
  value.
- The branch prefixes of the stored leaves are the folders of the
  namespace, and the store holds no value at a folder name.

A read of a leaf gives its value payload: the empty byte string for
"nil", the UTF-8 octets for "str", and the payload octets for "data". A
read of a branch gives its child name-paths:

- For client code, a read of a branch returns the child name-paths.
- For a transcript, a reference to a branch pushes the canonical folder
  read: a varuint count, then each child name-path as varbytes.

The child of a folder read is one stored leaf, or one folder prefix one
level under the folder, which carries the trailing separator. The
children sit in ascending byte order. A transcript can therefore commit
to a folder structure.

```text
<folder read> ::= <varuint count> (<varbytes child name-path>)*
```

### [Mutation Operations](#mutation-operations)

An entry holds an ordered list of ops. There are two ops:

- `Update(path, value)` puts the value of the op at the name-path `path`.
  An update on a stored name-path replaces the stored value, and an
  update on a missing name-path creates the value there.
- `Delete(path)` removes the value at the name-path `path`.

Each op frame opens with the varuint of the op id: the id `0` is the
update op, and the id `1` is the delete op. The delete frame is the op
id, the path envelope, and nothing else. The update frame appends the
value envelope to the tag and the path: the op id, the varbytes path,
and the varuint length and frame of the value.

```text
<update> ::= 0 <varbytes path> <varuint <value frame len>> <value frame>
<delete> ::= 1 <varbytes path>
```

The create of a value needs no parent record: the store holds names and
values alone, and the folders of the namespace are the prefixes of the
stored names.

The rules of the ops:

1. An op MUST NOT target the root `/` or a name-path under a
   [reserved name](#the-reserved-names).
2. An op MUST NOT target the prefix `/ctx`, which the Context
   implementations reserve for their names.
3. An op on a branch name-path, whose path carries the trailing
   separator, rejects the entry, because the store holds leaf
   name-paths alone.
4. An `Update` whose value decodes as a `Multikey`, and every op under
   `/keys/`, obeys [The Keys Rule](#the-keys-rule).

The ops apply in list order, and each op sees the result of the earlier
ops of the same entry. An op that breaks a rule rejects the entry, and
the committed state keeps its prior content.

### [The Keys Rule](#the-keys-rule)

The keys rule governs every update op:

- An update op whose value is a `data` value whose payload decodes as a
  `Multikey` MUST target a name-path under `/keys/`. A `Multikey` at
  the branch name `/keys` itself, without the trailing slash, stays
  outside the governed tree, so the op rejects the entry. A `Multikey`
  value on any other path outside `/keys/` rejects the entry, whatever
  codec the key carries.
- An update op under `/keys/` MUST carry a `data` value whose payload
  decodes as one public `Multikey`. A `nil` or `str` value under
  `/keys/`, and a payload that decodes as no `Multikey`, reject the
  entry.
- A `Multikey` whose codec carries private key material rejects the
  entry under `/keys/`. The codec table names every private key codec
  with a priv form in its name, and no public codec carries one, so the
  codec name decides the private form.
- A published `Multikey` under `/keys/` whose codec names no signing
  key rejects the entry. The check runs ahead of the possession proof
  of the publication, so the standing key path never carries a
  non-signing key.
- A published `Multikey` decodes under the canonical re-encoding rule
  alone: the decode of a publication rejects a byte framing whose
  decoded key re-encodes to different bytes, so an extension of a
  canonical key rejects the entry. The one-time ledger keys the
  publication on the canonical bytes, so the byte form never splits
  the ledger.
- A delete op whose path sits under `/keys/` rejects the entry: the
  key store carries publications alone, and the rule binds no delete
  of the key store.
- A lock whose transcript carries the MPC-in-the-head check
  instructions rejects at the decode in every build. The
  MPC-in-the-head proof family is removed from this specification, and
  a log never decodes a check its build cannot serve.

### [The Possession Rule](#the-possession-rule)

A key publication is an update op whose target sits under `/keys/` and
whose value carries one public `Multikey`. The possession rule binds
every key publication:

1. The governing binding list of the entry MUST carry the standing
   key-publication lock at the branch `/keys/`, and an entry that
   publishes a key over a governing list without that binding, or with
   any other lock at `/keys/`, rejects the entry.
2. The proofs map of the entry MUST carry the possession proof of the
   op, at the proof name `op/<i>/lock/<j>`, where `<i>` is the op index
   of the key publication and `<j>` is the position of the `/keys/`
   binding in the governing list. The possession proof is the run of
   the decision rule over that op, not a proof of a separate channel.
3. The possession challenge is the challenge of exactly 64 octets the
   key-publication lock squeezes. The verifier of the lock absorbs the
   entry body `/ctx/entry/body` under the label `entry`, the op index
   of the op under the label `op`, and the published key under the
   label `key`, each as the varbytes pair of label and value, and
   squeezes the challenge under the label `possession`. The two
   publications of one entry squeeze different challenges, because the
   op index differs.
4. The check rides `CheckPossessionVerify`, the transcript instruction
   of tag `30`. The check compares the proofs-map value against the
   published key over the challenge, with the possession context of the
   log, `provenance-log/possession-v1`, as the provider context. A
   failed check stops the run, so a run that reaches its closing
   preimage check has passed the possession check, and the run reports
   the pass that check earned.

```text
<possession challenge> ::= squeeze( "possession",
    absorb( "entry", <entry body> ),
    absorb( "op", <varuint op index> ),
    absorb( "key", <published key bytes> ) )   # 64 octets
```

### [The Reserved Names](#the-reserved-names)

The log defines these reserved names. The store rejects every op on a
reserved name or its subtree, and the binding list takes no binding on
a reserved name or its subtree. Their values come from the entry.

| Name | Read value |
|------|------------|
| `/version` | The entry version. |
| `/vlad` | The CID of the VLAD of the log. |
| `/prev` | The previous link. |
| `/lipmaa` | The lipmaa link. |
| `/seqno` | The sequence number, as the varuint of its integer. |
| `/ops` | The ops of the entry. Each child is `/ops/<index>`, the decimal entry index of the op, so the children keep the entry order. The value of a child is the multiformats op frame of the op. |
| `/locks` | The binding list. Each child is `/locks/<binding path>`, the name path the binding governs without its leading separator, and the value of a child is the canonical container bytes of the binding's lock. |
| `/proofs` | The proof data of the entry, named by proof name, for example `/proofs/entry`. |

These rules apply to the reserved names:

1. No op can create, change, or delete a reserved name or its subtree.
2. The prefix `/ctx` is reserved for Context names. No op can create a
   name under `/ctx`, and the binding list takes no binding under it.
3. The reads of the reserved folders follow the canonical folder read
   of [The Name-Value Store](#the-name-value-store). The children of
   `/ops` keep the entry order, and the children of every other
   reserved folder sit in ascending order.

The binding at `/` is the standing entry-authorization binding, and it
is the only binding every binding list carries.

### [Example Mutations](#example-mutations)

The listings below use a readable form of the ops. A `data` value shows
its octets as a name in angle brackets.

Assume that an entry holds these ops:

```json
"ops": [
    { "update": [ "/app/name", { "str": [ "foo" ] } ] },
    { "update": [ "/app/move", { "str": [ "zig" ] } ] },
]
```

After the site verifies the entry and applies its ops, the store holds
these values, together with the values of the earlier entries:

```json
{
    "/app/name": "foo",
    "/app/move": "zig",
}
```

A read of the branch `/app/` gives the array `[ "/app/move", "/app/name" ]`.

Then assume that the next entry holds these ops:

```json
"ops": [
    { "update": [ "/app/name", { "str": [ "bar" ] } ] },
    { "delete": [ "/app/move" ] },
]
```

The first op replaces the value of `/app/name`. The second op removes
`/app/move`. After the site applies the ops, the store holds these
values:

```json
{
    "/app/name": "bar",
}
```

None of these ops publishes a key, so the decision rule needs the
possession proof of no op. The binding at `/` runs one time per entry,
and each op target takes the collection of its target, which in this
example holds the binding at `/` alone.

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

The `Mpcith` family of the earlier drafts is removed. The
MPC-in-the-head proof engine sits outside the log's acceptance set: a
container whose family id is `1` rejects at the entry decode, and the
`check_mpcith` and `check_mpcith_verify` instructions of the
transcript table reject in the engine set of every build, whatever
feature the build carries.

The provenance-log container type is:

```rust
pub type Multiproof = multi_proof::Multiproof<Purpose, Family>;
```

The purpose and the family encode as their varuint id. Any other id
rejects at decode.

### [Locks and Bindings](#locks-and-bindings)

A lock is a verifier `Multiproof`. Its transcript pushes the proof data
and the public keys through references, and then it runs the checks.

1. A lock MUST have the verifier role. A prover container used as a
   lock rejects the entry.
2. A prover never runs during verification. A prover runs only in the
   producer, when the producer builds an entry.
3. The proof data lives in the proofs map of the proposed entry. A lock
   reads it through a `/proofs/` reference or a relative name.
4. A lock comes from the log, never from proof data. The producer of
   the next entry cannot choose the transcript that checks it.

A binding pairs one name path with one lock. The binding carries the
path that its lock governs:

- A binding path is one leaf path, which governs the value at the
  path, or one branch path with the trailing separator, which governs
  the whole subtree under the branch.
- The binding at the root `/` is the standing entry-authorization
  binding. The root carries one binding, and the list of every entry
  carries it.
- A reserved name and its subtree take no binding, and the `/ctx`
  prefix of the run state takes no binding. The root carries the one
  exemption: the binding at `/` is the standing binding.

The binding list of an entry is the complete binding set of the log
after the entry:

1. The list carries one binding per name path. Two bindings on one
   path reject the entry.
2. The list sits in ascending path order on the wire, and the decode of
   the wire accepts only the ascending order.
3. The list always carries the binding at `/`. A list with no binding
   at `/` rejects the entry.
4. The binding at `/` carries the `EventAuthorization` purpose and is a
   grant. On the genesis entry, the binding at `/` carries the genesis
   lock of the VLAD.

A grant is a lock whose verifier transcript carries at least one
signature, threshold, or possession check. The decision rule holds
every collection of a run to carry a grant, because the binding at `/`
sits in every collection.

A lock carries a lock address: the multihash over the canonical
container bytes of the lock. The default build digests with blake3, and
the `fips` build digests with SHA2-512, each at the 64-octet digest, so
the address multihash carries the two prefix octets and the 64-octet
digest, 66 octets in total. The lowercase hex of the address octets is
the address name form.

### [Locks in an Entry](#locks-in-an-entry)

`Entry.locks` carries the complete binding set of the log after the
entry. The decision rule reads the locks list of the previous entry as
the governing list of the proposed entry, so the list that an entry
carries governs the runs of the next entry:

1. The binding at `/` of the governing list runs one time per entry,
   over the entire entry, with the proof `entry`.
2. Every other binding of the collection of one op target runs one
   time per target, with the proof `op/<i>/lock/<j>`, where `<i>` is
   the op index and `<j>` is the position of the governing binding.
3. A binding change runs under the governing bindings that its changed
   path takes: the proof `bind/<k>/lock/<j>` for an added or replaced
   binding of the new list, and the proof `unbind/<k>/lock/<j>` for a
   removed binding of the previous list, where `<k>` is the index of
   the changed binding in its list.
4. Every key publication runs the possession proof of
   [The Possession Rule](#the-possession-rule), through the binding at
   `/keys/`, at the proof name `op/<i>/lock/<j>` of that run.

The proofs map keys the proof data by proof name, and the wire carries
the map in ascending proof-name order. The schedule of the decision
rule fixes the run order, not the proof names: the entry-authorization
run goes first, then the op targets in op order, and then the binding
changes in their list order; per target, the covering bindings run
root first and then in binding position order. The verification
report keeps one target's runs in the order that walks the target from
its deepest binding toward the root, and the targets in proof-name
order.

### [Reference Names](#reference-names)

`provenance-log` has three `Context` implementations, one for each
validation kind. The three implementations share one interpreter:

| Validation kind | Lock that runs | Context names that it binds |
|-----------------|----------------|-----------------------------|
| Genesis validation | the genesis lock of the VLAD | none |
| Entry-authorization validation | the binding at `/` | none |
| Binding validation | one binding of the governing list | `/ctx/entry/body`, `/ctx/proposed/<path>` |

The possession proof of a key publication is the proof of the lock run
of the standing key-publication lock at `/keys/` over that op, per
[The Possession Rule](#the-possession-rule). That lock's transcript
carries the `CheckPossessionVerify` instruction, whose check runs over
the possession context of the log and counts with the other grant
checks.

Each `Context` resolves these reference names:

- **A plain name-path of the store**, such as `/keys/primary`, resolves
  against the committed state. An entry cannot replace the value that
  authorizes it.
- **The reserved names** `/version`, `/vlad`, `/prev`, `/lipmaa`, and
  `/seqno` resolve to the fields of the proposed entry, and the reserved
  folders `/ops`, `/locks`, and `/proofs` hold the ops, the binding
  locks, and the proof data of the entry, per
  [The Reserved Names](#the-reserved-names).
- **`/entry`** is the proposed entry without its entry-authorization
  proof, per [Entry](#entry).
- **`/proofs/<name>`** is one proof data value of the proposed entry.
- **A branch name-path** resolves to the canonical folder read of
  [The Name-Value Store](#the-name-value-store): a varuint count, then
  each child name-path as varbytes.

The Context names resolve only in the validation kind that binds them:

- **`/ctx/entry/body`** is the proposed entry without its proofs map,
  per [Entry](#entry).
- **`/ctx/proposed/<path>`** resolves `<path>` against the proposed
  state. A transcript reads a value of the proposed state only through
  this explicit name.

Each run also resolves these relative names, which the run binds:

- **`signer`** is the key handle that the caller of a prover run
  selects. A verifier run binds no `signer`, so a verifier reference to
  `signer` does not resolve.
- **`proof`** is the proof data of the run, whose name the binding
  change or the op target of the run fixes. Only a binding run binds
  it.
- **`key`** is the payload of the value that the op target of the run
  writes. Only a binding run on an op target binds it, so a
  binding-change run binds no `key`.

The committed-state rule:

- A plain name-path resolves against the committed state. The proposed
  entry cannot change the value that a plain name-path gives. An entry
  that replaces `/keys/primary` is therefore still checked against the
  old `/keys/primary`.
- A `/ctx/proposed/<path>` name resolves against the proposed state. The
  transcript of a binding run sees the values that the entry writes.

Each run resolves its names in this order: the Context names, the
relative names, the reserved names, and then the committed state.

A name that does not resolve is an evaluation error. A Context name that
the running validation kind does not bind does not resolve. It never
resolves to empty bytes.

### [Evaluation Rules](#evaluation-rules)

Each provenance-log `Context` runs the instructions of its transcript in
order, from the empty stack:

1. An instruction error or a stack violation is an evaluation error.
2. A failed plain check pushes `Failed`, increments the check count, and
   lets the run continue.
3. A passed plain check pushes `Success(count)` and stops the run. `count`
   is the check count before the pass.
4. A failed verify form is an evaluation error.
5. A passed verify form pushes nothing. The run continues.
6. An increment that would push the check count above 256 is an evaluation
   error.

A run returns one of two outcomes:

- A verifier run returns `Verified(Option<Pass>)`. The value is
  `Some(pass)` when the run stops with `Success(count)`, and the pass
  carries that count. The value is `None` when the run ends without a
  pass. A lock passes only when the value is `Some`.
- A prover run returns `Proof(bytes)`. `bytes` is the single final value
  on the stack.

A verify form carries no pass of the run, either way. A chain of
verify forms therefore carries no pass, and the passed equality of a
verify form that follows a failed plain check names the failed
position of the run: the pass the replay reads is the pass a plain
check records, so a verify form after a plain check cannot authorize
an entry.

The transcript state of the run comes from public value 0 of the lock:
the canonical varuint of the sigil of one hash function, over the domain
`b"provenance-log/multiproof-v1"`. The `fips` mode of the build accepts
only the sigil of SHA2-512. The sponge uses the active sponge mode of
the build: Keccak-f1600 by default, SHAKE256 under `fips`. A proof
verifies only in the mode that made it.

Under the `pqc` build profile the provider carries the post-quantum
codec policy of the multi-* family: every digest the provider hashes
carries 64 octets. A proof made in
one build profile does not verify in the other: a `pqc` build and a
non-`pqc` build do not verify the proofs of each other. The released
build carries the profile by default: the default feature set of the
`provenance-log` crate names the `pqc` profile, and the classic build
that drops the profile with `--no-default-features` keeps the classic
rows.

The feature set is consensus-critical. The `pqc`, `fips`, and `compat`
features of the build decide which proofs, digests, and wire forms a
log verifies, so a log verifies under one feature set: the site that
adopts a log line pins the feature set of the build its proofs rode,
and a verifier of that line keeps one feature set for the life of the
line. A replay that runs under another feature set rejects at the
first profile-dependent check instead of verifying over mixed rules.

A stateful key, such as a Lamport-Merkle key, advances when it signs. The
provider persists the advanced key before it releases the signature. The
advance stays persisted when a later instruction of the run fails. The
leaf index a stateful signature consumes is read from the signature
bytes, and any attribute of the signature that names the leaf index
MUST equal it: a signature whose attribute disagrees with its bytes
rejects, and no leaf records ahead of the check.

The signature checks bind to the entry they serve. A combined or
detached signature check over a message that the run's own squeeze did
not derive rejects the run, and the rejection clears before any leaf
records: a signature that names a foreign message never spends the
leaf state the entry's proof would consume.

### [Build Order of an Entry](#build-order-of-an-entry)

A producer builds an entry in this order:

1. Stage the entry body: the version, the VLAD slot — the genesis
   entry stages the full VLAD, a later entry stages the CID of the
   VLAD — the links, the sequence
   number, the ops, and the binding list. The proofs map is empty.
2. For each op target whose collection carries a binding other than the
   binding at `/`, run the prover of that binding's lock on the op, and
   store its proof data at the proof name of the run, for example
   `op/<i>/lock/<j>`.
3. For each key publication, run the prover of the standing
   key-publication lock of the binding at `/keys/` over the op, and
   store its proof data at the proof name of that run,
   `op/<i>/lock/<j>`, where `<j>` is the position of the `/keys/`
   binding in its governing list. The prover proves possession with
   the published key, over the challenge the lock squeezes.
4. For each added or replaced binding of the new list, and for each
   removed binding of the previous list, run the prover of the
   governing lock that the change run evaluates, and store its proof
   data at the proof name of the run, for example `bind/<k>/lock/<j>`.
5. Run the entry-authorization prover. It absorbs `/entry`, which is the
   whole entry except `/proofs/entry`, and stores its proof data at
   `/proofs/entry`.

The entry-authorization proof absorbs `/entry`, which holds every other
proof of the proofs map, so it covers every proof the entry carries. The
erasure of one proof fails the runs that absorb it.

### [Canonical Prover and Verifier Pairs](#canonical-prover-and-verifier-pairs)

Each canonical verifier has a canonical prover. Both are constants of
`provenance-log`. The prover repeats the absorb and squeeze instructions
of its verifier, and then signs. Both runs derive the same challenge,
because both absorb the same values under the same labels.

The listings use these conventions:

- Public value 0 of each canonical lock is the one-octet bytes value
  `[0x13]`, the canonical varuint of the SHA2-512 sigil. Each further
  public value has a 1-based index. A bytes value shows its octets as a
  string, for example `"entry"`. A reference shows its name.
- Each squeeze pops its label and pushes a challenge of exactly 64
  octets. No push of a length value precedes a squeeze.
- Every `push` names one public value by its 1-based index, and shows
  that value in the comment.
- A verifier run stops at its first passing plain check.
- The comment after each instruction shows the stack. The top is on the
  right.

#### [The Genesis Lock](#the-genesis-lock)

The genesis lock is the lock the VLAD commits, and it authorizes the
genesis entry. Its purpose is `EventAuthorization`, and its family is
`Signature`. It holds one check: the detached check of the genesis
entry proof. Its one dynamic public value is the ephemeral public key
bytes, so a builder function makes the lock of each genesis ceremony.
The container is verifier-only: it carries no prover transcript, and
the combined signature over the canonical container bytes — the
identity commit whose digest the VLAD carries — is the native check of
the log verification.

```text
public values:
  0  bytes      [0x13]
  1  bytes      <ephemeral public key>
  2  reference  /proofs/entry
  3  bytes      "entry"
  4  reference  /entry
  5  bytes      "sign-message"

verifier transcript:
  push(2)                            # [sig]
  push(3)                            # [sig, "entry"]
  push(4)                            # [sig, "entry", entry bytes]
  absorb                             # [sig]
  push(5)                            # [sig, "sign-message"]
  squeeze                            # [sig, ch]
  push(1)                            # [sig, ch, ephemeral]
  check_detached_signature           # [Success(0) or Failed]
```

1. `check_detached_signature` is a plain check: it checks the genesis
   entry proof `/proofs/entry` over the challenge, by the ephemeral
   public key. It is the first check of the run, so a pass pushes
   `Success(0)` and stops the run. A fail pushes `Failed`, and the run
   ends without a pass.
2. The identity commit of the VLAD is no instruction of the run: the
   log verification reads the container bytes out of the VLAD's
   message, holds the container to the canonical form of this listing
   byte for byte, binds the commit the genesis entry stages at the
   proof name `vlad` to the VLAD — the commit embeds the container
   bytes and digests to the VLAD's commit digest — and checks the
   combined signature against the
   ephemeral key of public value 1, before the run resolves. A
   container that carries a prover transcript rejects at the same
   step, and a combined signature that fails rejects the entry.
3. The container has no prover transcript. The genesis ceremony keeps
   its prover twin local: a crate-private builder whose value table
   appends the `signer` name after the shared values, and whose
   transcript closes with the signature of ephemeral leaf 1. The
   published lock carries the verifier transcript alone.
4. The two-leaf split of the ephemeral key holds: the genesis ceremony
   signs the combined message with leaf 0, and the genesis entry proof
   with leaf 1. A genesis entry passes with `Success(0)` from the
   detached check.

#### [The Standing Entry-Authorization Lock](#the-standing-entry-authorization-lock)

The genesis entry installs the standing entry-authorization lock as the
binding at `/`. It authorizes every entry after the genesis until an
entry replaces the binding at `/`. Its purpose is `EventAuthorization`,
and its family is `Signature`. It holds two checks: the recovery check,
and the primary check.

```text
public values:
  0  bytes      [0x13]
  1  reference  /proofs/entry
  2  bytes      "entry"
  3  reference  /entry
  4  bytes      "sign-message"
  5  reference  /keys/recovery
  6  reference  /keys/primary
  7  reference  signer

verifier transcript:
  push(1)                            # [sig]
  push(2)                            # [sig, "entry"]
  push(3)                            # [sig, "entry", entry bytes]
  absorb                             # [sig]
  push(4)                            # [sig, "sign-message"]
  squeeze                            # [sig, ch]
  over                               # [sig, ch, sig]
  over                               # [sig, ch, sig, ch]
  push(5)                            # [sig, ch, sig, ch, recovery bytes]
  check_detached_signature           # [sig, ch, Success(0)] on a pass,
                                     # [sig, ch, Failed] on a fail
  pop                                # [sig, ch]
  push(6)                            # [sig, ch, primary bytes]
  check_detached_signature           # [Success(1)] on a pass, or [Failed]
```

1. A proof under the recovery threshold key passes the first check. The
   run stops with `Success(0)`.
2. A recovery check fails. The run pops `Failed`, pushes the primary
   key bytes, and a proof under the primary key passes the second
   check with `Success(1)`.
3. A proof under neither key fails both checks. The run ends with
   `Verified(None)`, and the lock does not pass.

`/keys/recovery` and `/keys/primary` are plain name-paths, so they resolve
against the committed state. An entry that writes a new primary key is
checked against the old one. The entry-authorization run of an entry that
changes the binding at `/` runs the old binding, so a new binding cannot
approve its own installation.

The prover transcript of the same container repeats the absorb and the
squeeze, and signs with the handle that `signer` names. The producer
selects that handle: the primary key, or the recovery threshold key.

```text
  push(2)                            # ["entry"]
  push(3)                            # ["entry", entry bytes]
  absorb                             # []
  push(4)                            # ["sign-message"]
  squeeze                            # [ch]
  push(7)                            # [ch, event-signer handle]
  sign                               # [sig]
```

#### [The Key-Publication Lock](#the-key-publication-lock)

The key-publication lock checks the possession of one published key. A
binding on the branch `/keys/` carries it, and an entry that publishes
a key needs it in its governing list. Its purpose is `KeyPublication`,
and its family is `Signature`. The binding run binds the relative names
`proof`, `op-index`, and `key`: the proof data of the run, the op index
of the op target, and the value that the op target writes.

```text
public values:
  0  bytes      [0x13]
  1  reference  proof
  2  bytes      "entry"
  3  reference  /ctx/entry/body
  4  bytes      "op"
  5  reference  op-index
  6  bytes      "key"
  7  reference  key
  8  bytes      "possession"
  9  reference  signer
  10 bytes      <varuint of the BLAKE3 codec>

verifier transcript:
  push(2)                            # ["entry"]
  push(3)                            # ["entry", body bytes]
  absorb                             # []
  push(4)                            # ["op"]
  push(5)                            # ["op", op index]
  absorb                             # []
  push(6)                            # ["key"]
  push(7)                            # ["key", key bytes]
  absorb                             # []
  push(8)                            # ["possession"]
  squeeze                            # [ch]
  dup                                # [ch, ch]
  push(1)                            # [ch, ch, proof]
  push(7)                            # [ch, ch, proof, key bytes]
  check_possession                   # [ch] on both arms; the
                                     # `CheckPossessionVerify` of
                                     # tag `30` is a verify form over
                                     # the possession context
  dup                                # [ch, ch]
  push(10)                           # [ch, ch, blake3 varuint]
  hash                               # [ch, digest]
  check_preimage                     # [Success(0)] on a pass,
                                     # [ch, Failed] on a fail
  pop                                # [Failed] popped on a fail
```

The possession check is a verify form: a fail stops the run, and a pass
leaves the closure instructions to run. The closure duplicates the
challenge, hashes it under the standing BLAKE3 codec of the lock, and
checks the hash as the preimage of itself, which passes for every byte
string the run reaches it with, so the run closes with one pass whose
check count the schedule run reports. A run that reaches the closure
has passed the possession check.

The canonical pairs are constants of the build, so the binding that
points at a published key carries the lock whose checks match the key
suite. The listings above show the `Signature` family, the only proof
family this specification carries: a lock or a run whose instructions
or proofs name a family outside the set rejects.

The prover transcript of the same container repeats the three
absorptions and the squeeze, and proves possession with the handle of
the published key:

```text
  push(2)                            # ["entry"]
  push(3)                            # ["entry", body bytes]
  absorb                             # []
  push(4)                            # ["op"]
  push(5)                            # ["op", op index]
  absorb                             # []
  push(6)                            # ["key"]
  push(7)                            # ["key", key bytes]
  absorb                             # []
  push(8)                            # ["possession"]
  squeeze                            # [ch]
  push(9)                            # [ch, published key handle]
  prove_possession                   # [proof]
```

#### [Lock Rules](#lock-rules)

`provenance-log` enforces these rules on every lock, at the binding
list and at the acceptance gate:

1. A lock MUST be a verifier container. A prover container used as a
   lock rejects the entry.
2. The binding at `/` MUST carry the `EventAuthorization` purpose and a
   grant. A grant is a lock whose verifier transcript carries at least
   one check of the tags 12, 13, 14, 15, 26, 27, and 30: the two
   combined checks, the two detached checks, the two threshold checks,
   and the possession check.
3. Every binding of every collection MUST be a grant. The binding at
   `/` sits in every collection, so rule 2 alone does not bind the
   other bindings of a collection. The binding-list check holds every
   binding of the entry's list to the grant rule, and a binding whose
   lock carries no pass-bearing check rejects with the name of its
   path.
4. On the genesis entry, the root lock MUST be the standing
   entry-authorization lock of the log, whose content address the
   binding carries: a foreign root lock would approve its own
   installation. The authorization check of the genesis proof rides
   the genesis lock the VLAD commits.
5. The removal of the binding at `/` rejects the entry, and a
   replacement follows rule 2.
6. A prover never runs during verification.

### [Verification of an Entry](#verification-of-an-entry)

A site verifies one proposed entry against one committed state and one
governing binding list, which is the binding list of the previous
entry. The site builds the committed state by applying the ops of each
accepted entry, from the foot to the head. It builds the proposed state
from a copy of the committed state and the ops of the proposed entry.
Then it verifies the proposed entry in this order:

1. **Decode the entry.** The entry carries the wire version `9`, the
   CID links, the VLAD slot — the full VLAD at the genesis, the CID of
   the VLAD above it — the op frames, the binding list in ascending
   path order, the proof data at or under the proof cap of 256, and no
   wire version earlier than `9`. The decode takes the canonical form
   alone: entries, logs, and keys reject trailing bytes, and the
   canonical form is the only form, so `encode(decode(x)) == x` holds
   for every decoded value; the log decode requires the ascending link
   order, and the lock frame rejects bytes after the multiproof. A
   decode rejection rejects the
   entry.
2. **Run the acceptance gate.** The gate applies the entry ops to a
   copy of the committed state, applies [The Keys Rule](#the-keys-rule)
   and [The Possession Rule](#the-possession-rule), resolves the runs
   of the decision rule, and holds the binding list to [Lock
   Rules](#lock-rules). The key, binding-list, and collection-grant
   rules of the gate evaluate on the append path and at every
   verification pass: the validate pass, the append replay, and the
   fork candidates run their gate rules ahead of the container runs.
   It applies the exact-proofs rule: the proofs
   map of the entry holds exactly the proof names the runs require. An
   extra proof and a missing proof both reject the entry.
3. **Run the entry-authorization run.** The binding at `/` of the
   governing list runs over the entire entry, with the proof `entry`.
   The run MUST return `Verified(Some(pass))`. For a genesis entry,
   the log checks the VLAD first: it binds the commit the entry
   stages at the proof name `vlad` to the VLAD — the commit embeds
   the VLAD's message byte for byte and digests to the VLAD's commit
   digest — and it verifies the combined signature of the commit
   with the ephemeral key that the canonical container carries. For a
   later entry, the slot must carry the CID the rule mints over the
   pinned genesis VLAD.
   Then genesis validation runs that lock over the genesis entry, with
   the proof `entry`.
4. **Run the op and binding runs.** The entry-authorization run goes
   first. Every other binding of every collection runs over its op
   target or its binding change, in the schedule order: the op targets
   in op order, then the binding changes in their list order; per
   target, the covering bindings run root first and then in binding
   position order. The run of the binding at `/keys/` over a key
   publication checks the possession proof of that op, per [The
   Possession Rule](#the-possession-rule). Every run MUST return
   `Verified(Some(pass))`; a run that ends without a pass rejects the
   entry. The first failed run rejects the entry, with the run name in
   the error, and no run of the entry follows it.

Each run evaluates as a verifier over an empty stack, with a fresh
sponge and a check count of zero. One provider serves the runs, and the
one-time ledger of [One-Time Leaf Rules](#one-time-leaf-rules) threads
across them: a leaf position that one run consumed rejects every later
run of the same entry. The runs replay on the schedule order, and the
schedule is the only part of the evaluation whose order a caller may
choose, with the choice canonical: every run reads the committed state,
the proposed state, and the governing bindings, whose contents the
schedule cannot change. A failure at any step rejects the entry, and the site commits the entry
only after every step passes, takes its binding list as the next
governing list, and takes its state as the next committed state.

### [Resolving Competing Entries](#resolving-competing-entries)

Two or more proposed entries compete when they carry the same sequence
number, the same previous-entry link, and the same lipmaa link. At most
one of them becomes the next entry of the log. The competition resolves
to exactly one winner only when no competitor shares a one-time leaf
pair with another competitor or with the incumbent, and the ladder
separates exactly one competitor. Every other outcome drops every
competitor. `provenance-log` owns this rule.

**The winning run.** For each competitor that passed every step of
[Verification of an Entry](#verification-of-an-entry), the winning run is
its entry-authorization run. Each competitor carries exactly one
entry-authorization run, so each competitor has exactly one winning run.

**The equivocation rule.** The resolution collects the consumed key and
leaf one-time pairs of every valid competitor and, when the map carries
one, of the incumbent at the position. A pair that two or more of them
consumed alike makes the position contested, and the position is the
resolution's whole verdict: no competitor of the competition becomes the
next entry, on either call order the caller passes the candidates in.
The order of the candidates changes nothing, and the report is the
structured error `Contested { position, pairs }`, whose `position` is
the contested sequence number and whose `pairs` are the shared key and
leaf pairs.

**The ladder.** Over the fully valid competitors, in order:

1. The entry whose entry-authorization run has the lowest check count wins.
2. Competitors with equal check counts resolve by the proof class of the
   provider registry. A `threshold` class proof wins over a
   `single-signer` class proof.
3. Competitors of equal proof class resolve by the public key that the
   passed check used. The entry with the canonically lower public key
   wins. No rung compares the entry content or a content identifier.
4. Competitors with the same public key resolve by the one-time leaf
   position. The entry whose proof used the later leaf wins. A leaf
   reuse across competitors never reaches a rung: the equivocation rule
   above drops the competition and reports the contested position
   first.

The earlier rung that compared the distance of a key path to the root `/`
is removed. Each entry-authorization run runs at the binding at `/`, so
that rung cannot separate competitors. No rung compares a content
identifier: the lowest content address, and any content address, never
breaks a tie.

The ladder terminates for every input. Each rung separates the
competitors or falls through to the next rung. A competitor cannot use the
proof of another competitor. Each proof absorbs `/entry` or
`/ctx/entry/body`, so it verifies only for one entry. A full tie, where
every rung of every competitor is equal and the entries stay distinct,
drops every competitor: the ladder reports the tie as an equivocation
and names no winner. Two competitors with the same body and the same
proofs are the same entry, whose link the map rejects as a duplicate
before the ladder runs. When the ladder separates exactly one
competitor, that winner enters the log through the normal append path,
and every loser is a rejected proposal.

**The contested freeze.** A contested position freezes the log at
its report. The incumbent and the later entries stay readable as
read-only history, and they carry no trusted state:

- `Log::verify` ends its pass at the report of the contested position.
  The entries below the position replay, and the pass carries no
  trusted state at or above the position, whatever the frozen history
  publishes.
- `Log::verify_until(n)` replays the pass below the contested position
  `n` alone, and its state is the trusted state the position's
  predecessor leaves.
- Every append rejects while the freeze holds. One entry alone lands at
  the contested sequence number: the recovery-signed resubmission, per
  **The recovery resubmission** below.
- The site record keeps the contested position and the pairs the
  competition shared, and the leaves the frozen history consumed stay
  consumed. The record rides the site alone: the wire does not carry
  the markers, so a site that saw one candidate of the competition
  learns nothing of the other candidates from a decode.

**The recovery resubmission.** The freeze lets one entry through: the
resubmission whose entry-authorization run returns the recovery-key
pass through the standing recovery path, whose previous and lipmaa
links name the entry before the position, and which owes the standing
rotations of [Forced Recovery Using
Priority](#forced-recovery-using-priority). The resubmission replaces
the position and truncates the frozen history: the map drops the frozen
incumbent and every later entry, the resubmission takes the position,
and the head link advances to it. The truncation un-spends nothing: the
record keeps the leaves the frozen history consumed, and the
resubmission's runs may not re-use them. A primary-signed entry at the
frozen position rejects before any run forms: its authorization check
consumes a leaf the frozen history already spent. A resubmission whose
authorization rides the recovery check and publishes no fresh standing
keys rejects with the rotation error the implementation reports,
`RecoveryWithoutRotation`.

**Recovery-first priority.** The standing entry-authorization lock checks
the recovery threshold key first. A threshold recovery proof therefore
gets `Success(0)`, and a primary-key proof gets `Success(1)`. Rung 1
selects the lower count. Assume that an attacker steals the primary key
and publishes an entry at sequence number `n`. The recovery key holders
make a competing entry at sequence number `n` with a threshold proof. That
entry wins, and the entry of the attacker is rejected. The recovery entry
rotates the standing keys: it publishes a fresh recovery key and a fresh
primary key, per [Forced Recovery Using
Priority](#forced-recovery-using-priority). The released implementation
builds the threshold recovery proof from the share protocol that the
same section defines.

### [The Canonical Genesis Construction](#the-canonical-genesis-construction)

The canonical genesis construction is the ceremony that makes the first
entry of a log. The ceremony publishes all its outputs as one unit. An
aborted ceremony publishes nothing.

1. Make the standing keys of the log: the primary key pair, and the
   recovery t-of-n Lamport threshold share set. The shares are real
   material in the possession of the holders. The ceremony mints both
   standing keys over the Lamport² suite of the build: the
   `lamport-merkle-blake3-512` rows of the multi-codec table in the
   standard build, and the `lamport-merkle-sha2-512` rows in a `fips`
   build. Both suites carry the 64-octet digest, and both keys sit at
   depth 1, each with exactly two one-time leaves. The recovery key
   splits to its t-of-n threshold share set: one Shamir share of the
   key's preimage material per holder, each share carrying its own
   leaf state behind the private-key share codec of the suite. The
   shares of a later recovery entry combine into one Lamport²
   signature: the signature shares the holders sign over one
   challenge combine, through the combine step of the multi-sig
   crate, into the full merkle-Lamport signature the recovery check
   verifies.
2. Make the ephemeral depth-1 Lamport-Merkle key pair of the same
   suite. It has two leaves, leaf 0 and leaf 1, and it signs exactly
   two signatures. The ceremony preflights the key before the commit
   spends a leaf: the key MUST carry the depth-1 tree of the suite
   with no leaf spent, and a deeper tree, and a tree whose next leaf
   index is past zero, reject the ceremony.
3. Make the genesis lock of [The Genesis Lock](#the-genesis-lock) with the
   ephemeral public key as its one dynamic bytes value.
4. Sign the canonical container bytes of the genesis lock with leaf 0:
   the signature is the identity commit. Build the VLAD. The message
   of the VLAD is
   the verifier-only container bytes, and `vlad.message()` is the
   genesis lock; the commit digest of the VLAD is the multihash of
   the commit's canonical bytes under the log's digest rule. The VLAD
   carries no prover transcript: the prover
   twin of the ceremony stays local.
5. Stage the genesis entry body:
   - the VLAD
   - the sequence number `0` and the null previous and lipmaa links
   - op `0`, the `Update` of `/keys/primary` that publishes the primary
     `Multikey` bytes, and op `1`, the `Update` of `/keys/recovery` that
     publishes the recovery `Multikey` bytes
   - the binding list whose two bindings are the binding at `/` to the
     standing entry-authorization lock of the build, and the binding
     at `/keys/` to the standing key-publication lock of the build. The
     ceremony binds no other lock.
   - an empty proofs map
6. Run the possession prover of each published key: leaf 0 of the key
   signs the possession proof, as the key-publication lock of step 5
   orders it, over the challenge that the entry body, the op index,
   and the published key derive. The proofs of the two publications
   run at the run names of the `/keys/` binding over the two ops,
   `op/0/lock/1` and `op/1/lock/1`. The proofs leave the leaf-1 states
   of the two standing keys, and the ceremony publishes those states
   as the first successors of the keys.
7. Run the prover transcript of the local prover lock, the twin of
   [The Genesis Lock](#the-genesis-lock) whose value table appends the
   `signer` name after the shared values. Its `sign` uses leaf 1 of the
   ephemeral key and stores the proof at `/proofs/entry`. Stage the
   identity commit of step 4 as the proof `vlad`. The proofs
   map of the entry holds exactly four proofs: `entry`,
   `op/0/lock/1`, `op/1/lock/1`, and `vlad`.
8. Zeroize the ephemeral secret after the second signature. The secret is
   never persisted, and no ephemeral successor leaves the ceremony.
9. Validate the entry through [Verification of an
   Entry](#verification-of-an-entry), with the genesis lock of the VLAD
   as the authorization of the genesis entry.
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
   same leaf. The genesis lock holds one check, the detached proof of
   the genesis entry, and it MUST NOT consume the leaf the combined
   commit of the VLAD spent: leaf 0 is the commit, and leaf 1 is the
   entry proof.
2. **No reuse.** The provider records each consumed leaf index for each
   key. A signature with a recorded leaf index rejects the entry. The site
   persists this record.
3. **Persist before release.** The producer's provider persists the
   advanced key before it releases a signature. A crash after the release
   therefore cannot cause a leaf reuse.
4. **Record after verify.** A leaf is recorded only after a
   verification passed, under the key that matched. No probe, no
   recovery-first check, and no fork candidate records a leaf before
   its verification returns.
5. **The log holds its own seed.** Every run's provider is seeded with
   the site's record of consumed pairs, and a consumed pair the seed
   already holds rejects the run with the structured
   `StaleLeafSpent` error. The log puts no trust in a provider
   factory's own bookkeeping: the in-log check of the run's seed
   decides the rejection on its own, whatever the factory's guard
   reports.
6. **The site record.** The site keeps the log's record of consumed key
   and leaf pairs and of the contested positions the freezes hold.
   `Log::one_time_record` reads the record, and
   `Log::restore_one_time_record` merges a persisted record into it.
   The merge only adds: every leaf position and contested position the
   persisted record carries joins the site's record, and the restore
   removes nothing, so a missing or old persisted record cannot
   un-spend a leaf the log shows.
7. **The decode rebuild.** A log whose wire form crossed a decode
   rebuilds its record out of its own entries, whose runs name their
   own consumption alone. The rebuild fails closed, and it carries no
   mark of its own: the contested positions a persisting site kept ride
   the restored record, never the wire.
8. **The fork seed.** The fork and replace candidates validate against
   the site record minus the consumption of the incumbent at the
   position: a leaf pair that only the incumbent consumed stays free
   from the candidates' view, and every other consumed pair the seed
   already holds rejects the candidate before any run forms.

The leaf budget follows from these rules. Each published key pays for
its own possession proof. A rotation entry publishes the successor key
and the possession proof of the successor key.

### [Delegation](#delegation)

The owner of a log can delegate write access through the binding at
`/`. The owner appends an entry with two kinds of changes:

1. An `Update` op that publishes the key of the delegate under `/keys/`,
   for example `/keys/mike`. The op is a key publication, so the entry
   carries the possession proof of the delegate key, at the run name of
   the `/keys/` binding over that op, `op/<i>/lock/<j>`.
2. A binding change at `/` that replaces the binding at `/` with a
   delegating entry-authorization lock. A binding change at `/` takes
   no bind run: the schedule of [Verification of an
   Entry](#verification-of-an-entry) requires no bind run for a change
   at the root, because the binding at `/` runs one time per entry, as
   the entry-authorization run. That run evaluates the governing
   binding at `/` over the entire entry, and the owner signs its proof
   data, at the proof name `entry`. Under the exact-proofs rule, a
   proof that no run of the entry requires, such as a proof named
   `bind/0/lock/0` for a change at `/`, rejects the entry.

The delegating lock keeps the two standing checks first. It adds the
`over over` pair after the `pop` that follows a failed recovery check,
so the signature and the challenge stay on the stack through the check
of `/keys/primary`. After the primary check, the transcript runs `pop`,
pushes the reference `/keys/mike`, and runs a third
`check_detached_signature`:

```text
public values:
  0  bytes      [0x13]
  1  reference  /proofs/entry
  2  bytes      "entry"
  3  reference  /entry
  4  bytes      "sign-message"
  5  reference  /keys/recovery
  6  reference  /keys/primary
  7  reference  /keys/mike

verifier transcript:
  push(1)                            # [sig]
  push(2)                            # [sig, "entry"]
  push(3)                            # [sig, "entry", entry bytes]
  absorb                             # [sig]
  push(4)                            # [sig, "sign-message"]
  squeeze                            # [sig, ch]
  over over push(5)                  # [sig, ch, sig, ch, recovery bytes]
  check_detached_signature           # [sig, ch, Success(0)], or
                                     # [sig, ch, Failed]
  pop                                # [sig, ch]
  over over push(6)                  # [sig, ch, sig, ch, primary bytes]
  check_detached_signature           # [sig, ch, Success(1)], or
                                     # [sig, ch, Failed]
  pop push(7)                        # [sig, ch, delegate bytes]
  check_detached_signature           # [Success(2)], or [Failed]
```

Each extra check raises the check count of the pass:

- A recovery proof passes with `Success(0)`.
- A primary-key proof passes with `Success(1)`.
- A delegate proof passes with `Success(2)`.

The owner therefore keeps the higher priority. An owner entry wins over
a competing delegate entry at the same sequence number. The governing
binding at `/` checks the entry that installs the delegating lock. The
owner removes the delegation with a later binding change at `/` that
binds a lock without the delegate check.

A passed delegate check authorizes the whole entry. The delegate can
therefore write any op that the entry-authorization lock covers. The
owner limits a delegate through the priority order and through
revocation.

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

The contested freeze of a fork is the boundary this recovery re-opens.
The recovery tier is the only tier that reaches a frozen position: the
resubmission the freeze lets through is the entry whose
entry-authorization run returns the recovery-key pass through the
standing recovery path, and whose previous and lipmaa links name the
entry before the position. It replaces the position and truncates the
frozen history, per [Resolving Competing
Entries](#resolving-competing-entries), and it owes the rotations of
this section. A primary-signed entry at the frozen position rejects,
because the frozen history has already spent the leaf its
authorization check consumes. The recovery resubmission is therefore the
one append path a primary compromise cannot walk: the shares, not the
primary key, re-open the log.

The released implementation builds that threshold proof from two share
forms. Each holder of the recovery key holds one Shamir share of the
key's preimage material, as one key-split share behind the private-key
share codec of the suite, with the leaf state of its own signature
path. A holder signs the entry challenge of the standing
entry-authorization lock with its share: the share sign returns the
signature share together with the advanced share state in memory, the
holder persists the advanced state, and the record of the log rejects
a leaf the signature of a stale share would replay. The holders pass
at least `threshold` signature shares that sign over one entry
message, and the combination joins them, through the threshold view
and its `combine` step of the multi-sig crate, into the full
merkle-Lamport signature of the leaf the shares signed: the `Multisig`
the recovery check verifies, which the entry build stages as the
`/proofs/entry` proof. A share of a foreign codec, shares that sign
over more than one entry message, and a set below the threshold reject
the combination.

A recovery-authorized entry rotates the standing keys of the log. The
entry MUST publish a fresh `/keys/recovery` and a fresh `/keys/primary`,
each through its own update op, and the possession runs of the entry
prove both published keys. An entry that passes on the recovery check
and publishes no fresh recovery key, or no fresh primary key, rejects
with the rotation error the implementation reports,
`RecoveryWithoutRotation`. The fresh recovery key of a committed
recovery key of the ceremony suite carries the same public key codec,
so the tier of the key holds and the next round's share split can ride
the fresh key. A standing recovery key outside the ceremony suite
carries no threshold tier, and its fresh replacement needs the
multikey decode alone, never a downgrade of a tier it does not carry.
A published value that decodes as no multikey rejects the entry in
either case.

A primary-authorized entry owes its own rotation. The entry whose
passed entry-authorization check speaks for the committed
`/keys/primary` publishes a fresh primary key when the committed key is
the ceremony-suite key of the build: the publication is the last
`Update` at the path, its value decodes as the multikey of the same
suite codec, and its possession proof rides the entry's
key-publication runs. An entry that signs no such publication, or
publishes the committed value back, rejects with the rotation error the
implementation reports, `PrimaryWithoutRotation`. A standing primary
key outside the ceremony suite carries no leaf budget, so its entry
owes no publication, and a publication such an entry does carry needs
the multikey decode alone, fresh against the committed value. A
published value that decodes as no multikey rejects the entry in
either branch. The genesis entry owes nothing: its authorization
predates the committed key.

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
then have full control over the whole store of the log. They can rotate
the signing key of a contributor to a known-good key, which removes the
ability of the old key holder to commit. This design
needs no central server or service such as Github or Gitlab.

## [Forking Provenance Logs](#forking-provenance-logs)

A provenance log can fork into any number of child logs. The fork model has
these rules:

1. A child log has its own VLAD, its own genesis ceremony, and its own
   standing keys: the child log runs its own genesis ceremony. It
   follows [The
   Canonical Genesis Construction](#the-canonical-genesis-construction).
   Its first entry has the sequence number `0`.
2. The parent log records the child in the store, for example under
   `/forks/child1/`. The value `/forks/child1/vlad` holds the child VLAD
   bytes, as one data value.
3. After its genesis, the child log records the parent VLAD in the value
   `/parent`, as one data value, in an ordinary entry that its binding at
   `/` authorizes. A VLAD carries no `Multikey`, so [The Keys
   Rule](#the-keys-rule) binds neither record.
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
   this op:

   ```json
   "ops": [
       { "update": [ "/forks/child1/vlad", { "data": [ <binary child VLAD data> ] } ] },
   ]
   ```

   The entry-authorization run at the binding at `/` authorizes this
   entry. The op publishes no `Multikey`, so [The Keys
   Rule](#the-keys-rule) binds no possession proof, and unless a binding
   closer to `/forks/child1/` exists, the collection of the op target
   holds the binding at `/` alone.

2. Publish the child log with its own genesis ceremony. The VLAD of the
   child log commits the child's verifier-only genesis
   lock, and the genesis validation checks that commit and the child
   entry proof. The binding list of the child genesis carries the
   binding at `/` to the standing entry-authorization lock, and the
   child genesis publishes its own `/keys/primary` and
   `/keys/recovery`, each with the possession proof of its op. Then
   append an entry to the child log that records the parent VLAD:

   ```json
   "ops": [
       { "update": [ "/parent", { "data": [ <binary parent VLAD data> ] } ] },
   ]
   ```

   The binding at `/` authorizes the entry. The op publishes no
   `Multikey`, so [The Keys Rule](#the-keys-rule) binds no possession
   proof, and unless a binding closer to `/parent` exists, the
   collection of the op target holds the binding at `/` alone.

A reader can confirm the fork in both directions. The parent log names the
child VLAD under `/forks/child1/vlad`, and the child log names the parent
VLAD under `/parent`.

[0]: https://cryptid.tech 
[1]: https://github.com/cryptidtech/provenance-specifications/
[2]: https://github.com/multiformats/multiformats
[3]: https://github.com/CommunitySpecification/1.0
[5]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/nonce.md
[6]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-sig.md
[7]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-key.md
[9]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/vlad.md
[10]: https://github.com/cryptidtech/multi-hash.git
[11]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-proof.md
[12]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-transcript.md

[LIPMAA]: https://github.com/AljoschaMeyer/bamboo/blob/master/README.md#links-and-entry-verification
