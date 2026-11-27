# Wasm Cryptographic Constructs (WACC) VM API Specification
**Version: 0.3.0** \
**Status: Draft** \
© 2024 Cryptid Technologies, Inc.

[![](https://img.shields.io/badge/made%20by-Cryptid%20Technologies-gold.svg?style=flat-square)][0]
[![](https://img.shields.io/badge/project-provenance-purple.svg?style=flat-square)][1]
[![](https://img.shields.io/badge/project-multiformats-blue.svg?style=flat-square)][2]

This specification is subject to the [Community Specification License 1.0][3]

**Supersession.** WACC leaves the Cryptid provenance stack. The stack’s
containers execute without a VM: the [Multi-Proof Specification][8] (0.4.0)
drives program containers directly, and the provenance-log lock and unlock
authority runs as multiproof-container runs (an explicit unlock container
prepares the run state, then the verifier container executes).

WACC remains a working VM for its own archived world: the Wasm script
components, the typed host interface, and the `check-evidence` operation of
the 2.0.0 world keep their meaning inside WACC. Nothing in the migrated stack
links to WACC: the `wacc-script-with-pop` codec row `0xd01331` and the Wasm
script components of the Multi-Proof Specification are retired there, and the
Multi-Proof Specification no longer normatively references WACC.

The host operations WACC defined (the freshness inputs, the path/key checks,
the evidence check) carry into the Multi-Proof Specification as its uniform
verification pipeline steps; a reader looking for their current definition
reads that specification, not this one.

## Contents
1. [Foreword](#foreword)
2. [Introduction](#introduction)
    1. [Current Status](#current-status)
    2. [Normative References](#normative-references)
    3. [Terms and Definitions](#terms-and-definitions)
3. [Specification](#specification)
    1. [The WACC VM](#the-wacc-vm)
    2. [The Host Operations](#the-host-operations)
    3. [The Script Worlds](#the-script-worlds)
    4. [The Multiproof Host Extension](#the-multiproof-host-extension)
    5. [The Paired Script Run](#the-paired-script-run)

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

This specification describes the API specification for Wasm VM implementations
designed for executing cryptographic operations such as data validation and
proof verification. It takes its inspiration from the [Bitcoin script
specification][4] in that there is an argument stack and the scripts execute
cryptographic functions that operate on the stack.

The VM runs the unlock and lock scripts of a provenance system: an unlock
script satisfies conditions a lock script checks, and the checks read the
key-value pairs of the log state the scripts run over. The [Multi-Proof
Specification][8] built its script machinery on this VM: the four canonical
script components of that specification once imported the host interface of
[The Multiproof Host Extension](#the-multiproof-host-extension) and drove
the verification through the paired script run of [The Paired Script
Run](#the-paired-script-run). The container-model rebuild retired the
script components of that specification, and the two sections the retired
machinery drove keep their definition inside this archived world.

### [Current Status](#current-status)

The WACC surface has two versions. The first version is the eight-operation
host interface of `cryptid:wacc@1.0.0` with its two script worlds, and it
stays the base surface of this specification. The second version vendors the
same eight operations into the extended host interface
`cryptid:wacc/host@2.0.0`, which adds the named transcript operations, the
evidence operations, and the registry operations the Multi-Proof script
machinery drives. Both versions are fully defined by this specification. If
new operations are needed to meet new use cases, file a proposal as an issue
in this repository.

The engine concerns that a runtime applies — fuel, memory bounds, and
execution limits — are runtime policy, not wire objects of this
specification.

This version (0.3.0) records the following amendments:

- the eight host operations of `cryptid:wacc/host@1.0.0` are the
  validation surface of committed history: they authorize no new entry on
  their own, and the acceptance gate of the Provenance Logs Specification
  owns the authorization of new entries and published keys
- a run's effective check bound comes from the runtime's
  `SecurityLimits.max_checks` limit; the production default stays the 256
  bound (`CHECK_FAIL_CAP`), and the strict preset enforces 16
- the transcript, evidence, and registry operations of the 2.0.0 host
  interface carry a port contract: the VM core depends on no proof
  machinery implementation, the runtime supplies the machinery behind
  injected ports, and a run whose port is not wired fails closed

### [Normative References](#normative-references)

This document refers to `nonce` values. The normative reference for which can
be found in the [multiformats nonce specification][5]

This document refers to `multi-sig` encoded digital signatures. The normative
reference for which can be found in the [multiformats multi-sig
specification][6].

This document refers to `multi-key` encoded cryptography keys. The normative
reference for which can be found in the [multiformats multi-key
specification][7].

This document refers to the evidence containers and kinds the script
machinery verifies. The normative reference for which is the [Multi-Proof
Specification][8].

This document refers to the acceptance gate that authorizes new entries
and published keys on a provenance log. The normative reference for which
can be found in the [provenance logs specification][10].

### [Terms and Definitions](#terms-and-definitions)

**Unlock**
: The script that is executed to unlock an operation. Unlock operations
push values onto the WACC VM stack that satisfy conditions by the lock
script.

**Lock**
: The script that is executed to lock an operation. Lock operations
verify values pushed onto the WACC VM stack by the unlock script. If
these values do not satisfy the conditions the operation is not allowed.

**Branch key**
: The composition the `branch` operation returns: the run's context
prefix followed by the script-supplied key. Every key look-up composes
through a branch key.

**Check**
: A fail-closed verification the VM consumes per attempt: a failed check
counts against the run's check bound, and a run past its bound fails
every subsequent check.

**Transcript namespace**
: The named absorb-challenge state one script run binds: the named
transcript operations address it by name.

**Sealed state**
: The immutable final state of a namespace: it absorbs nothing more and
carries the state a paired script run consumes.

**Paired script run**
: One unlock run plus its lock run over the same evidence and record,
bound to one transcript namespace: the unlock run seals the namespace,
and the lock run opens the sealed state under the same name.

## [Specification](#specification)

### [The WACC VM](#the-wacc-vm)

WACC VM is a simple stack-based virtual machine that executes cryptographic
operations in a push - pop manner. Push operations are the unlock script
values. Pop operations are the lock script conditions that must be satisfied
using the pushed values.

The VM reads two key-value states a run starts with: the current state — the
committed pairs the log carries — and the proposed state — the pairs the
pending event proposes. The host operations look values up, and the checks
compare against both states. The run also carries a context prefix that
`branch` composes keys under, and one parameter stack that the push
operations fill and the checks consume.

A conforming VM runtime bounds every run: fuel-based execution limiting
prevents non-termination, a memory limit bounds the guest, a check-count
limit bounds the `check_*` operations per run — the run's effective limit
is the runtime's `SecurityLimits.max_checks`, whose production default is
the 256 bound (`CHECK_FAIL_CAP`) and whose strict preset enforces 16 — and
an algorithm allowlist
restricts which hash and signature algorithms the checks accept. A runtime
that enforces the monotonic leaf-index use of stateful signatures keeps the
XMSS leaf-index enforcement of the reference runtime.

A script artifact is a binary WebAssembly artifact: the `\0asm` magic
followed by the version byte selects the script kind, and the script kind
of an entry or a VLAD is the component: `0x0d`. A component imports the
typed interface and exports one of the script worlds. Core modules import
the host through the raw canonical ABI, and the component model
instantiates core modules internally. All execution shares one host: the
same operations, the same state, and the same semantics.

### [The Host Operations](#the-host-operations)

The host interface `cryptid:wacc/host@1.0.0` carries eight operations. The
eight operations are the validation surface of committed history: a run
over them validates claims against the committed log state, and they
authorize no new entry on their own. The authorization of a new entry and
of a published key runs through the acceptance gate of the [provenance
logs specification][10], which the multiproof operations of [The
Multiproof Host Extension](#the-multiproof-host-extension) and the native
pipeline serve. Every
operation returns a boolean; a `false` return reports the first failing
condition. Every operation that checks fails closed, and a failed check
consumes one from the run's check bound.

| Operation | Result | Semantics |
|-----------|--------|-----------|
| `push(key)` | `bool` | Pushes the value of the key `key` from the current state onto the parameter stack. A missing key fails without consuming a check. |
| `push-value(data)` | `bool` | Pushes the raw bytes `data` onto the parameter stack without a key look-up. |
| `branch(key)` | `string` | Composes the run's context prefix and the key `key` into the branch key the look-up operations read. |
| `check-eq(key)` | `bool` | Compares the stack top against the current state's value of `key` through `branch`. An equal value pops the stack top and passes. |
| `check-preimage(key)` | `bool` | Reads the current state's value of `key` as a multihash through the hash allowance, hashes the stack-top bytes through that hash's codec, and pops the stack top when the digest matches. |
| `check-preimage-value(hash, key)` | `bool` | Decodes `hash` as a multihash through the hash allowance, reads the current state's key `key` as a [`Multi-Key`][7], compares the key's fingerprint through the committed hash codec, and reads no stack value. |
| `check-signature(key, msg)` | `bool` | Verifies the stack-top [`Multi-Sig`][6] over the proposed state's message `msg` under the current state's [`Multi-Key`][7] `key`. A verified signature pops the stack top. A stateful signature codec fails closed: a script run carries no leaf-consumption guard. |
| `log(text)` | `bool` | Appends `text` as a line of the run's log buffer. A rejected log consumes no check. |

The host bounds the run state: a key exceeds the host bound at 256 octets
(`KVP_KEY_CAP`), the parameter stack holds at most 256 values
(`PSTACK_CAP`), a pushed value or a preimage input counts against a 1 MiB
absorb cap (`SCRIPT_ABSORB_CAP`), the log buffer caps at 64 KiB
(`LOG_CAP`), and the check bound caps the consumed checks at the run's
effective limit — the production default preset caps it at 256
(`CHECK_FAIL_CAP`) and the strict preset at 16; past the cap every check
fails. The hash allowance is
the runtime algorithm allowlist, and a codec outside it fails the check
that consults it.

### [The Script Worlds](#the-script-worlds)

The package `cryptid:wacc@1.0.0` is the base surface: one host interface and
two script worlds.

```wit
package cryptid:wacc@1.0.0;

interface host {
    push: func(key: string) -> bool;
    push-value: func(data: list<u8>) -> bool;
    branch: func(key: string) -> string;
    check-eq: func(key: string) -> bool;
    check-preimage: func(key: string) -> bool;
    check-preimage-value: func(hash: list<u8>, key: string) -> bool;
    check-signature: func(key: string, msg: string) -> bool;
    log: func(text: string) -> bool;
}

world unlock-script {
    import host;
    export for-great-justice: func() -> s32;
}

world lock-script {
    import host;
    export move-every-zig: func() -> s32;
}
```

The `unlock-script` world exports `for-great-justice`, and the
`lock-script` world exports `move-every-zig`; each export returns a status
code. A component binds the typed `cryptid:wacc/host@1.0.0` interface, and a
runner resolves the export it calls by name. Both the kebab-case spellings
`for-great-justice` and `move-every-zig` and the legacy snake-case spellings
`for_great_justice` and `move_every_zig` dispatch to the same exports: the
legacy snake-case spellings keep compatibility with earlier core-module
scripts, and a name that matches neither spelling pair is not a script
export.

### [The Multiproof Host Extension](#the-multiproof-host-extension)

The multiproof script machinery of the [Multi-Proof Specification][8] runs
every script over the extended host interface `cryptid:wacc/host@2.0.0` —
the `host` interface of the package `cryptid:wacc@2.0.0`. The extension
vendors the eight operations of [The Host Operations](#the-host-operations)
unchanged and adds the multiproof operations, so every script imports one
interface. The committed interface file is the vendored `wit/deps/wacc.wit`
of the Multi-Proof Specification, and its listing is Annex [The Vendored
Host Interface][9] of that specification.

The interface declares the script-visible types first:

- `proof-role` — the evidence kind a decode reports: `authorization` (raw
  id 0), `proof-of-possession` (raw id 1), or `site-local(u64)` carrying a
  non-protocol raw wire id;
- `verify-result` — the structured result of a script-visible proof
  operation: `valid`, or `invalid` with the reason of the first failing
  check as a short ASCII string;
- `update-position` — the host-supplied pending-entry record the export
  callers compose: the subject octets, the sequence number, the canonical
  CID encodings of the predecessor, lipmaa link, and genesis entries, the
  entry and protocol versions, the log's VLAD bytes, the pending entry's
  proposal content bytes, the published key, and the published path;
- `transcript-step` — one labeled absorb step: the label and the data.

The named transcript operations run the Merlin absorb-challenge machinery
of the statement transcript under namespaced names:

- `transcript-init(name)` — binds or resets the run's namespace `name`.
  The first transcript operation of the run binds the name; later
  operations of the same run under another name fail.
- `transcript-append(name, label, data) -> verify-result` — absorbs one
  labeled step. The host validates the step against the transcript's
  expected next step before it absorbs: a wrong label, a repeated step,
  or a skipped step fails, and a failed append absorbs nothing.
- `transcript-challenge(name, label, out-len) -> list<u8>` — re-absorbs
  the label framing and squeezes `out-len` bytes. An empty result reports
  a rejected squeeze.
- `transcript-seal(name) -> list<u8>` — seals the namespace into its
  immutable final state: the sealed state never absorbs and never derives
  a challenge. The sealed state is a blake3 checkpoint of the namespace's
  absorb history.
- `transcript-open(name, sealed) -> result<_, string>` — opens a sealed
  state into the named namespace. The host accepts only a sealed state
  that pairs with the record the namespace bound, and a passed open
  leaves the namespace at the fresh domain-seeded state for the lock
  run's re-trace. A failed open is a state handoff error.

The seal/open pair is the state handoff of [The Paired Script
Run](#the-paired-script-run): the seal records the unlock run's final
absorbed state, and the open resets the namespace only for a paired
lock run that presents the recorded seal. The seal and the open clear
the namespace's challenge record, so the challenge a lock run derives
squeezes from the state it re-traced itself.

The evidence operations carry the container, gate, tracing, binding, and
verdict machinery of the uniform verification pipeline:

- `evidence-decode(bytes) -> result<proof-role, string>` — decodes an
  evidence container and reports its kind without verifying it;
- `evidence-validate(evidence, position) -> verify-result` — runs the
  full container and statement validation rules over the host-supplied
  position, the same gate the native verifier runs;
- `evidence-step-values(evidence) -> result<list<transcript-step>,
  string>` — reports the labeled absorb steps of the evidence's
  statement trace, in the canonical order: the fourteen base steps, plus
  the specialization steps of the evidence's proof family;
- `evidence-check-freshness(evidence, position) -> verify-result` —
  rejects an evidence whose freshness attribute does not equal the
  derivation over the record's position fields;
- `evidence-check-path(evidence, position) -> verify-result` — binds
  the evidence's path claims to the key path the record's pending entry
  modifies;
- `evidence-check-key(evidence, position) -> verify-result` — binds the
  evidence's claims to the key the record's pending entry publishes;
- `check-sig(evidence, position, challenge) -> verify-result` — verifies
  the evidence's signature over the caller-derived `challenge` through
  the native proof machinery, and cross-checks the challenge against the
  script run namespace's last squeeze: a challenge that does not match
  the namespace fails.

The registry operations expose the codec policy the verifier consults:

- `pq-only-codecs() -> list<u64>` — the post-quantum signature codecs
  authorized for every role;
- `kem-pop-codecs() -> list<u64>` — the KEM public-key codecs of the
  scheme-suite registry;
- `scheme-suite-registry() -> list<tuple<u64, string, u8>>` — the
  registry as `(key-algorithm code, suite, active)` rows.

The 2.0.0 transcript, evidence, and registry operations run over
machinery the host supplies behind port seams. The port contract:

- The VM core depends on no proof machinery implementation. The runtime
  owns trait seams for the transcript namespace surface, the evidence
  surface, and the registry surface, and the integrator fills them with
  the implementations of its proof machinery — the same seam style the
  host's storage traits already use.
- A run whose transcript, evidence, or registry port is not wired fails
  closed: the first operation over that surface rejects with a named
  error before any state is touched.
- A port failure surfaces through the operation's result type — the
  `verify-result` or the error string — and never through a host panic
  or a silent default.

The host bounds the named transcript surface: a namespace or label name
caps at 128 octets (`TRANSCRIPT_NAME_CAP` and `LABEL_CAP`), the absorb
cap of a run bounds the total absorbed script data at 1 MiB
(`SCRIPT_ABSORB_CAP`), the challenge cap bounds the total squeezed
challenge bytes at 1024 (`SCRIPT_CHALLENGE_CAP`), and the key-value
bounds of [The Host Operations](#the-host-operations) stay in force.
Every operation that checks fails closed with a short ASCII reason, no
script holds secret key material, and the host supplies every position
value the checks bind against.

### [The Paired Script Run](#the-paired-script-run)

A log authorizes an entry update through one paired script run: the
kind's prover script runs the unlock flow, and the kind's verifier
script runs the lock flow over the same evidence and the same
host-supplied `update-position` record. The Multi-Proof Specification
commits four such pairs — one per role and kind — and this section
defines the run the pairs execute.

One paired run binds exactly one transcript namespace: the prover and
verifier scripts of the pair pass the same namespace name, and the
host's name binding fails any cross-run confusion.

- The unlock flow (the prover script's export) decodes the evidence
  through the host first, so an evidence of another kind rejects before
  any state is touched. The flow runs the statement gate
  `evidence-validate` over the record, initializes the pair's
  namespace, appends the evidence's labeled steps one host call per
  step in the host's reported order, and seals the namespace. The
  sealed state is the export's return value, the prover-state.
- The lock flow (the verifier script's export) decodes the evidence the
  same way, opens the paired prover's prover-state into the pair's
  namespace, re-traces the labeled steps one host call per step, and
  derives the verification challenge by squeezing the `sign-message`
  label at 32 bytes from its own re-traced state. The flow then runs
  the binding checks in order — `evidence-check-freshness`,
  `evidence-check-path`, and `evidence-check-key` — and finishes with
  `check-sig` over the derived challenge.

The `check-sig` result is the script half of the authorization that
authorizes the entry: a `valid` verdict authorizes the acceptance of
the proposed entry only together with the agreeing native pipeline
verdict that the [Multi-Proof Specification][8] runs over the same
evidence and record, per the acceptance gate of the [provenance logs
specification][10], and an `invalid` verdict rejects it. The host verified the signature over the
challenge and cross-checked that challenge against the namespace the
lock run re-traced, so the verdict binds the evidence, the re-traced
transcript, and the host-supplied record in one check. Every failure
exits early with its short ASCII reason through the one result channel
the lock flow reports, and a failed append absorbs nothing.

The entry-acceptance conventions the verdict feeds — the evidence set
composition, the key-path context, and the `/entry/` conventions — are
the Provenance Logs Specification's; the paired run is the proof
machinery inside them.

[0]: https://cryptid.tech
[1]: https://github.com/cryptidtech/provenance-specifications/
[2]: https://github.com/multiformats/multiformats
[3]: https://github.com/CommunitySpecification/1.0
[4]: https://github.com/bitcoin/bips/blob/master/bip-0342.mediawiki
[5]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/nonce.md
[6]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-sig.md
[7]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-key.md
[8]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-proof.md
[9]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/multi-proof.md#the-vendored-host-interface
[10]: https://github.com/cryptidtech/provenance-specifications/blob/main/specifications/provenance-logs.md