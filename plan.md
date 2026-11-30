# Push-Only Prover Handoff and Canonical Genesis / VLAD Construction Refactor

| Phase | Description | Status | Verification | Notes |
|------:|-------------|--------|--------------|-------|
| 1 | Update the program-container and statement-model specifications | Complete | Passed | |
| 2 | Update the genesis-construction specifications | Complete | Passed | |
| 3 | Extend the program-container wire with the public-input block and new instruction set | Complete | Passed | Wire verified against multi-transcript.md 0.2.0; independent review passed. Unknown zoo tag uses `UnknownInstruction`; deposit mismatch is the Phase 4 host surface. The multi-proof host compile break is the known intermediate state and Phase 4 owns it. |
| 4 | Rework the two-stage executor to the deposit-table handoff | Complete | Passed | Test modules rewritten (host 12 + 5 mpcith engine, policy/allowlist/key-publication fixtures, mpcith/transcript surfaces). `policy_run_challenge` seeds the empty table and prepends `Open`. Verify: test default+fips, fmt, clippy all-features `-D warnings`, residue grep, examples+bench; independent review PASS. Review observations (engine string asserts; policy programs cannot carry blocks; no-Open verifier containers decode but never execute) deferred to Phase 7 review. |
| 5 | Add the prover-bytes builder API | Complete | Passed | New `src/prover_builder.rs`: `ProverMultiproof::builder` + step-wise `ProverBuilder`, fail-closed trace (public-input → statement classes over the placeholder → position fields → supplied), sponge-mode check, detached-only signing with stateful advance, zeroized challenge buffers (`Zeroizing`), full error set with 13 module tests incl. byte-equality against the statement path and the zero-out-length host-cap parity guard. Owns `pub(crate)` visibility for `resolve_position_field`, `public_input_index`, `normalize_into_signature`. Verify: test default+fips, fmt, clippy all-features `-D warnings`; independent review PASS; review polish applied (challenge host-cap parity, `recorded` simplification, zeroize feature trim, stateful-test key material). |
| 6 | Add the two-leaf VLAD ceremony and clean multi-vlad | Complete | Passed | `try_build_genesis_ceremony(mk, container_message, leaf_1_message) -> (Vlad, Multisig)`: form gates on both leaves, high-water preflight, combined leaf 0 with validate, leaf-availability guard, detached leaf 1, internal drop through the `Zeroizing` flow; destruction duty documented. `RootPattern` and the four `try_build_genesis*` builders removed; `LeafBelowHighWater`/`PoolExhausted` added with tests (terminal-state pool driven by real sign_advance chain); example rewritten to the ceremony. Container-form matrix stays green. Verify: test default+all-features+no-default, fmt, clippy all-features `-D warnings`; independent review PASS; review polish applied (guard doc, explicit terminal accounting, drop-path smoke runs the ceremony, example print). CHANGELOG 0.4.0 staleness deferred to Phase 10. |
| 7 | Rework the provenance-log unlock/lock execution and add the canonical genesis program | Complete | Passed | Host reworked to the verdict-masking model: failures keyed by instruction position, succeeded `and`/`or` mask their referenced failures, rejection takes the first unmasked failure, `declared_check_position()` reports the winner-rung value (And→0; Or→failed referenced positions before the satisfied branch; Or with both branches succeeded reports first). Standing root and genesis builders carry the nine-value block, the `/proofs/entry/` absorb exclusion, and the context prefix; `standing_root_program` takes `StandingRootPosition` (clippy too-many-arguments fix); bench migrated to the 3-arg `build_genesis`. Specs reconciled: nine-value standing root, masking paragraphs, closing-verdict wording. Ladder test asserts threshold at 0 and single-signer at 1. Verify: multi-proof lib 167/167 + multi-transcript 48/48, fmt, clippy all-targets `-D warnings`; provenance-log full battery --all-features (204 tests, 0 failed), fmt, clippy all-targets all-features `-D warnings`; doc tests green incl. rebuilt `first_lock` doc. Independent review: all 8 SHOULD-FIX fixed (stale winner-count docs, stale example narrations, deleted-engine reference) + garbled record_verdict doc + absorb exclusions. Standing deviations: SECURITY.md/wacc.md staleness outside the change set; plan phase text six-value mention superseded by the amended specs; log.rs reports the last failed lock's reason. |
| 8 | Build the genesis ceremony with recovery backing and its documentation | Complete | Passed | `genesis::run(threshold, share_count, rng) -> Genesis {log, vlad, first_lock, genesis_entry, primary_key, recovery_shares}`; steps: standing two-leaf pairs → ephemeral two-leaf pair → seal the canonical genesis container over a throwaway position → VLAD leaf-0 combined mint (`try_build_advance` keeps leaf 1) → pops per standing path over each path's record → `threshold().split` at leaf 1 → standing root seal → leaf-1 detached mint over the producing mirror → ephemeral state dropped → assemble → gate + first-lock run. Recovery: `record_recovery_share` wraps `SignStateGuard::record`, `ShareLeafReuse` on a repeated leaf, pinned. Record semantics: acceptance record opens with gate-exported publication leaves only; every verify pass grows a working record that re-seeds from the persisted record, so the binding re-verifies fresh. Re-publication pins: genesis entry rejects cold at the freshness binding, seqno≥1 at `ReusedOneTimePosition`. Multi-proof: `producing_challenge` public fn + `trace_producing_challenge` pushed-commit ledger (`PushVladSignature` feeds `CheckCombinedSignature`, else `CombinedSigning`); pins `a_combined_check_rejects` (kept) + `a_combined_check_over_a_pushed_commit_rides_the_trace`. Docs: README, `docs/genesis.md`, lib.rs header, `examples/genesis.rs` walk. Verify: multi-proof full `--all-features` (167 lib + integration/bench suites) fmt, clippy `-D warnings`; provenance-log full `--all-features` (69 lib + 22 doc + 11 suites) fmt, clippy `-D warnings`; example runs. Independent review PASS (A–H); review fixes applied (stale `run_first_pairing` doc block, leaf-cadence wording in module doc + genesis.md, `CombinedSigning` doc exception). Identity-key step realized as the ephemeral binding pair per the approved session design. |
| 9 | Sweep dead and legacy code and their tests | Complete | Passed | multi-proof: deleted the untracked `components/` build-cache tree; removed the `PrefixPolicy` alias (policy.rs docs/tests, lib.rs export + inventory doctest, verifier.rs doc, two test files migrated to `ProgramPolicy`); multi-sponge 0.3.0→0.4.0: removed `seal`, `SealedMultisponge`, `checkpoint`, `checkpoint_of`, the checkpoint consts, `Error::UnsupportedHash`/`Error::Multihash`, and the `multi-hash`/`multi-codec` deps (`fips = []` now), tests/KAT/fips tests rewritten, CHANGELOG entry added, member requirement synced to 0.4 in the root, multi-mpcith, and provenance-log manifests; KAT `fs-seed`/`sign-message` vectors untouched; README rows/wording fixed; SECURITY.md and docs/security-review.md got design-note addenda only (audit bodies restored to their version-stamped text). Coupling review `RUN_VALUE_CAP_EXEMPT` (program.rs:91; prover_builder.rs:772, host.rs:876; pin program.rs:639): kept — one `pub(crate)` const, one cap const, same label-based exemption on trace and run, pin forces canonical `STEP_LABELS` membership; the plan's host.rs:1746 lines had drifted. Export-inventory doctest extended with `absorb_ids`, `xeddsa_program`, `producing_challenge`, `SIGN_MESSAGE_LEN`. multi-sig: kept `deprecated`/`legacy_chacha20_fallback`/`wasm` — both workflow test steps (`.github/workflows/rust.yml:66,:110`) name them, so no change, no bump. multi-vlad: clean, zero removed-API residue (its stale CHANGELOG lines are Phase 10 metadata). provenance-log: four doc-wording sites synced to the deposit-table executor (error.rs `ProgramRejected`, log.rs Security bullet, unlock_run example println, bench header). Note: `--features multi-sponge/fips,slow-tests` selects an unpinned mixed mode since the removed `multi-hash/fips` implication; slow battery runs `--features fips,slow-tests` (green). Verification: multi-proof fmt + clippy `-D warnings` + tests in default, `fips`, and `fips,slow-tests` all green (23 suites); provenance-log fmt + clippy `-D warnings` + full `cargo test` green (69 lib incl. slow suite, 12 suites + doctests); independent review PASS after fixing two policy.rs doc residues; zero `PrefixPolicy`/`checkpoint`/`SealedMultisponge`/`derive_prover_program` residue in code paths of both repos. |
| 10 | Update release metadata | Complete | Passed | Specs: the four version headers confirmed as landed (multi-proof 0.5.0, provenance-logs 0.0.3, vlad 1.3.0, multi-transcript 0.3.0) — no edit. Multi-proof repo: root 0.5.0, multi-transcript 0.2.0, requirement `multi-transcript = 0.2` in the root manifest; CHANGELOG 0.5.0 entry (Keep-a-Changelog, Breaking bullets with no-compatibility statements: declaration run retired, prover-program derivation retired, deposit-table handoff, `PrefixPolicy` removed, members 0.2.0/0.4.0, producing challenge + masked verdicts) and multi-transcript 0.2.0 entry (public-input block wire, `Seal`/`CheckEvidence` tags reject, zoo additions). multi-sponge 0.4.0 landed in Phase 9 (API changed), entries in both the member changelog and the root 0.5.0 entry. multi-vlad: 0.5.0 + 0.5.0 CHANGELOG entry (genesis builders removed, `try_build_genesis_ceremony`, `LeafBelowHighWater`/`PoolExhausted`, `RootPattern` variant removed). provenance-log: 4.0.0 + entry stating the container release replaces the statement-container release integration surface; genesis ceremony `Added` section with the true export names (`genesis::run`, `GENESIS_SUITE`, `ProposalError::ReusedOneTimePosition`, the four `GenesisError` variants); requirement syncs multi-sponge 0.4/multi-transcript 0.2/multi-vlad 0.5 with the patch comment updated; also removed the unused external `log` dependency the new cargo manifest lint flagged. multi-sig: Phase 9 removed no feature, so no changelog. Verification: `cargo build` green in multi-proof (incl. `-p multi-transcript` at 0.2.0, members resolve), multi-vlad, and provenance-log, zero warnings after the `log` removal. Note: `multi-mpcith` keeps 0.3.0 (code unchanged in the campaign). |
| 11 | Run final cross-repo verification | Complete | Passed | 1. Build order verified: multi-sig (0 errors), the multi-proof workspace (root 0.5.0, members multi-transcript 0.2.0 / multi-sponge 0.4.0 / multi-mpcith 0.3.0 resolve and build), multi-vlad 0.5.0, provenance-log 4.0.0 — in that order. 2. Per repo all green: fmt, clippy `--all-targets --all-features -D warnings`, and `cargo test` — multi-sig (78 lib + 45 suite), multi-proof (default and `fips,slow-tests`, the 33-test slow suite green under the coherent pairing), multi-vlad (47+2), provenance-log (69 lib incl. the 840 s slow suite + 12 suites + doctests). 3. Statement KATs pass without regeneration (no `MULTIPROOF_KAT_REGEN` env set): multi-proof `transcript_kat`/`freshness_kat` and the multi-sponge KAT replay the committed `fs-seed`/`sign-message` vectors byte-identically; the canonical 14-step challenge bytes are unchanged. 4. Residue greps on the committed state: zero `SealedMultisponge`/`derive_prover_program`/`Instruction::Seal`/`.seal(` across the five repos; the only `seal` wording is `wacc.md`, whose Foreword declares the WACC VM an archived world, so its seal/open text is the retired script pairing historical record, not live spec residue. 5. Canonical genesis programs cross-checked byte-level: the genesis verifier program (spec `provenance-logs.md:1368-1407` = `canonical_genesis_program` in provenance-log/src/container.rs: open; `public:<0..3>`; entry fields; sorted proofs except `/proofs/entry/`; locks; `genesis`/32; `PushVladSignature`; `PushProof` `multisig`; `CheckCombinedSignature`/`CheckDetachedSignature` at `public:<3>`; closing `And`) and the standing root authorization program (spec `:1245-1285` = `standing_root_program`: nine-value block label/version/sponge-mode/seqno/prev/lipmaa/foot/recovery-key/primary-key; absorb list ending in the `public:<7>`/`public:<8>` or-ladder) agree exactly between the spec, the crate docs (genesis.rs module doc, docs/genesis.md, lib.rs), and the builder. |

## Requirements and resolved design decisions

The approved design session is the source of truth. These decisions are fixed.

- R1. Prover programs carry only `Push` instructions. `Absorb` becomes verifier-only. `Seal` (tag 2) is removed. `Open` (tag 3) is verifier-only and loads the paired prover run's deposit table. Absence of a deposit fails closed. The sealed checkpoint blob and the checkpoint pairing at `multi-proof/src/host.rs:1912-1927` are removed. Only the deposit table transfers.
- R2. The derive operation (`multi-proof/src/program.rs:592-630`, `:664-701`, `DerivedRun`, checklist machinery) is removed. A Rust builder API in multi-proof generates detached multisig proof bytes. It takes the verifier program, then the push-only prover program, then the producing context, then keys. `build()` returns `Result`. Missing inputs and wrong types reject.
- R3. Verifier programs gain a public-input block. The block lives inside the container and rides the digest. Its values are addressable as data ids for absorb and push. Every verifier program's absorb list must start with the three context values: protocol label, protocol version, sponge mode. The canonical default program already meets this rule with its first three steps. It carries no public-input table. Custom programs embed the context values as public inputs. The canonical 14-step statement history and its challenge bytes do not change. Statement KATs stay valid.
- R4. Instruction zoo additions, all verifier-side: `And`, `PushData(<path>)`, `PushProof(<path>, <expected-type>)`, `PushVladSignature`, `CheckCombinedSignature`, `CheckDetachedSignature`. `CheckSignature{key_id,label}` stays for state-path anchored checks. `Push` (tag 10) stays prover-only.
- R5. Normative security rules. Pushed values carry to-be-verified data only. Verification keys, expected messages, and success-defining values come from public inputs and the re-traced absorb history. A check's key operand must resolve from a public-input id. A key id that names a prover deposit rejects. Producer and verifier absorb lists stay byte-identical because both sides trace the same program. Combined multisigs are admissible only as container-internal identity commits. Evidence payloads stay detached. The leaf guard records each consumed leaf. Genesis order: leaf 0 = VLAD commit, checked first. Leaf 1 = genesis authorization, checked second. Sites persist the guard state.
- R6. Canonical genesis construction. The ceremony mints an ephemeral depth-1 Lamport-Merkle pair with two leaves, a t-of-n Lamport threshold recovery set backed by real share holders, and the long-term authorization keys. Leaf 0 is a combined multisig over the canonical genesis verifier container bytes. That container is the VLAD and the log's first lock. Leaf 1 is the detached genesis authorization proof over a message the genesis verifier program traces. The genesis unlock is a push-only prover that pushes `/proofs/entry/`. The ephemeral secret is zeroized. The ceremony publishes atomically.
- R7. Entry-1+ standing locks keep the state-path anchor mechanics of `state_key_program` and `run_check_signature`. The single-signer anchor is `/keys/primary` and the recovery anchor is `/keys/recovery`. A resolved state key must equal the evidence public-key attribute and any declared public-input pin. `Log.first_lock` is seeded from `vlad.message()`.
- R8. `/locks/*` becomes a resolvable view on `Entry`. Today it does not exist. The deferred branch at `provenance-log/src/entry.rs:412-413` is replaced.
- R9. Dead and legacy removal follows evidence. The list is in Phase 9.
- R10. Spec versions: multi-transcript.md 0.1.0 to 0.2.0, multi-proof.md 0.4.0 to 0.5.0, provenance-logs.md 0.0.2 to 0.0.3, vlad.md 1.2.0 to 1.3.0. wacc.md stays untouched. Crate versions follow repo conventions in Phase 10.

The recovery tier question is resolved. The user chose to back the tier in the ceremony.

## Phase 1 — Update the program-container and statement-model specifications

**Objective.** Encode R1, R2, R3, R4, R5 in the two program specifications.

**Packets.** Two packets run in parallel. Disjoint file ownership in one repo.

**Packet A (implementation worker): multi-transcript.md.**

- Bump the header to 0.2.0 and add an amendment note in the Current Status section.
- Rewrite the instruction table at lines 252-264. Remove tag 2. Keep tag 3 for `Open`. Add tags 11 to 16 for the new zoo instructions. Undefined tags still reject at decode.
- Rewrite the side rules at lines 345-357. Absorb becomes verifier-only. Prover programs carry `Push` only. State the decode gate: a prover container with any other tag rejects.
- Add a section for the public-input block. Specify the wire table, the digest coverage, the data-id form for public inputs, and the prefix rule from R3.
- Rewrite the two-stage handoff at lines 470-494. Replace the sealed run state with the deposit table. State the fail-closed open.
- Rewrite the derivation section at lines 496-521. Replace derive with the producer builder contract from R2. State that the builder executes the verifier program's absorb list and reads the challenge spec from its `Challenge` instruction.
- Write the operand contracts for `CheckCombinedSignature` and `CheckDetachedSignature`. Combined mode requires a non-empty embedded message and a fail-closed comparison against the executing container's canonical verifier-container bytes. Detached mode rejects a non-empty embedded message. The message operand is the run's own re-derived squeeze.
- State the key-operand rule and the pushed-values rule from R5. State the `And` verdict: the run's consumed check count is the count of successful consumed checks.
- Restrict combined multisigs to container-internal identity commits.

**Packet B (implementation worker): multi-proof.md.**

- Bump the header to 0.5.0 and add an amendment note.
- Update the definitions at lines 255-310: prover program, verifier program, deposit table, public-input block, checkpoint.
- Rewrite the roles paragraph at lines 719-738.
- Rewrite lines 794-832: the canonical default program stays, the derivation-only-source text is replaced by the builder contract, the two-stage section becomes the deposit handoff.
- Add the scheme-suite and verdict statements for the new check instructions and the leaf order of R6.
- State the sponge-mode consistency rule for the producer side next to lines 789-793.

**Architecture fit.** The specs stay the authoritative wire and normative source. The implementations in later phases follow them.

**Dependencies.** None.

**Error and edge cases.** Keep the fail-closed statements for unknown tags, side mismatches, unpaired opens, and non-prefix absorb lists. Keep "no compatibility path" wording in each amendment note.

**Verification.** grep the amended files for the removed `seal` handoff terms. Check the cross-references between the two files still resolve. Review the numbered sections for one-topic-per-paragraph structure.

**Acceptance criteria.** The instruction table, side rules, handoff, derivation, and R5 rules match this plan. Version headers updated.

## Phase 2 — Update the genesis-construction specifications

**Objective.** Encode R5, R6, R7, and the recovery-tier resolution in provenance-logs.md and vlad.md.

**Packets.** Two packets run in parallel. Disjoint file ownership in one repo.

**Packet A (implementation worker): provenance-logs.md.**

- Bump to 0.0.3 with an amendment note.
- Add the canonical VLAD verifier program as an explicit section: the absorb list (three context public inputs, the ephemeral public key, `/entry/` fields, `/proofs/*` except `/proofs/entry/`, `/locks/*`), the canonical order, the squeeze, the pushes, and the `And(CheckCombinedSignature, CheckDetachedSignature)` ending.
- Add the canonical genesis construction as numbered steps. Cover minting, leaf 0 commit, ops, publication possession proofs, leaf 1, `/proofs/entry/`, unlock pushes, zeroization, and atomic publish.
- Rewrite the validation order at lines 451-482 and the gate sections at lines 392-403 and 595-627 for the deposit handoff and `/locks/*`.
- Write the standing-lock rules from R7: state paths, pins, three-way key equality, and `Log.first_lock` from `vlad.message()`.
- Write the recovery-tier rules: threshold backing in the ceremony, per-share leaf accounting, reuse rejection.
- Document the leaf budget: two-leaf pools rotate per entry. Each published key pays its own possession proof. Each rotation entry publishes its successor and its successor's proof.
- Add the trust-on-first-use note and the ceremony-window risk note.

**Packet B (implementation worker): vlad.md.**

- Bump to 1.3.0. Keep the Stable status. Follow the amendment-history style at lines 83-96.
- Amend the genesis binding at lines 330-390: leaf 0 is the combined VLAD commit, leaf 1 is the detached genesis authorization. The ephemeral secret signs both and is destroyed.
- State the zeroization duty and the atomic publish duty.
- Add the combined-mode scope rule next to the combined-multisig definition at lines 127-130 and the rejection text at lines 188-189.

**Dependencies.** Phase 1 for shared terminology. The files of Phase 2 are disjoint from Phase 1. Packet A and B run parallel inside Phase 2.

**Verification.** grep for the leaf-order and absorb-list sentences. Check the section numbering. Compare the ceremony steps against the crate documentation produced in Phase 8.

**Acceptance criteria.** A reader can implement the genesis from provenance-logs.md alone. The VLAD and genesis bindings match R5 and R6.

## Phase 3 — Extend the program-container wire and instruction set

**Objective.** Implement the amended wire in the multi-transcript member crate.

**Files.** `multi-proof/multi-transcript/src/instruction.rs`, `program.rs`, `descriptor.rs`, `wire.rs`, `lib.rs`.

**Required changes.**

- Remove `Instruction::Seal`. Make `Absorb` verifier-only in `allowed_on` at instruction.rs:101-108. Keep `Push` prover-only.
- Add the six zoo instructions with their tags and argument fields from R4. Extend `check_caps`, `encode_args`, and `decode` at instruction.rs:117-275.
- Add the public-input table to `Program::encode` and `Program::decode` at program.rs:166-221. Cover the table in `Program::digest` and `ProgramDescriptor::check`. Reserve the data-id form `public:<n>` and reject out-of-range ids.
- Add the prefix rule decode check for verifier programs from R3.
- Add error variants: unknown zoo tag, malformed public-input table, non-prefix absorb list, deposit mismatch, verdict type mismatch.
- Update the exports and the lib.rs doctest inventory at lib.rs:31-49, which constructs `Instruction::Seal` today.

**Tests.** Wire round-trip for the new instructions. Digest coverage of the public-input table. Rejection matrix: unknown tags, side mismatches, non-prefix verifier programs, unpopulated referenced public ids, prover containers with non-Push instructions.

**Dependencies.** Phase 1. Serializes before Phase 4.

**Parallel packets.** One writer only. The files are tightly coupled.

**Verification.** `cargo test -p multi-transcript` in the multi-proof workspace.

**Acceptance criteria.** Old containers with tag 2 reject at decode. The new wire matches the Phase 1 spec text.

## Phase 4 — Rework the two-stage executor to the deposit-table handoff

**Objective.** Enforce R1, R2, R4, R5 in the host executor and remove the derive machinery.

**Files.** `multi-proof/src/host.rs`, `src/program.rs`, `src/lib.rs`, plus touched tests.

**Required changes.**

- Rework `ScriptContext::run_prover_program` at host.rs:1685-1736. Remove the Seal handling, `HOST_REASON_AFTER_SEAL`, `HOST_REASON_NO_SEAL`, and the squeeze-at-seal step. The prover run resolves its `Push` data ids and records the deposit table only.
- Remove the sealed checkpoint blob format and the pairing check at host.rs:1912-1927. Rework `open_run_state` at host.rs:1940-1958 to load the deposit table. A missing or malformed deposit table rejects.
- Require `Open` as the first verifier instruction. Verifier absorbs start after the open.
- Implement the six zoo check handlers and the `And` verdict. Keys and messages resolve from public inputs and the re-traced history only, per R5.
- Extend `resolve_data_id` at host.rs:1627-1666 with public-input resolution and the new path classes for `/locks/*`, `/proofs/<name>`, and `/entry/vlad`.
- Extend `run_check_signature` at host.rs:2038-2078 with the public-input pin comparison for R7.
- Remove the derive machinery: `derive_prover_program`, `derive`, `DerivedRun`, the checklist code at program.rs:592-701 and the lib.rs exports at :341-345.
- Remove the script-shape operation set and the `RunShape::Script` split at host.rs:434-439, :497-505, :912-1114, :1127-1447, :1449-1523, :2378. Keep `ScriptContext` as the run context type.
- Update the touched tests: the paired-run tests, the checkpoint-mismatch tests near host.rs:3737-3797, the mpcith derive-fork test at tests/mpcith.rs:335, and the lib.rs export inventory at lib.rs:92-219.
- Update the two-stage examples and bench groups the review identified: `examples/container_pairs.rs`, `examples/update_pipeline.rs`, `examples/mpcith_engine.rs`, `benches/verify_cost.rs:309-342`, and `tests/key_publication_gate.rs:52`.

**Error and edge cases.** Empty deposit tables are valid. A verifier `Open` before any prover run rejects. The one-time leaf guard keeps its record and rollback behavior. The guard's key map admits threshold share material for Phase 8.

**Dependencies.** Phase 3. Serializes before Phase 5.

**Tests.** Deposit round-trip. Missing-deposit rejection. Zoo program end-to-end with a signature family. Statement-path challenges unchanged: existing KATs for the 14-step statement must pass without regeneration.

**Acceptance criteria.** No sealed-state or checkpoint code remains. The export inventory doctest passes. `cargo test -p multi-proof` passes.

## Phase 5 — Add the prover-bytes builder API

**Objective.** Implement the R2 builder with the Rust builder pattern.

**Files.** New `multi-proof/src/prover_builder.rs` (or an extension of `src/prover.rs`), `src/lib.rs`, tests.

**API shape.**

- `ProverMultiproof::builder(verifier_container) -> ProverBuilder`.
- `.with_prover_program(program)` validates the push-only rule from the program shape.
- `.with_context(position)` and `.with_supplied(values)` provide the producing side of every absorb id the verifier program names.
- `.with_signing_key(key)` signs the verifier-derived challenge. Stateful keys use the advance flow and return the advanced key. The advanced key is the caller's to persist or destroy.
- `build() -> Result<CreatedMultiproof, ProverBuilderError>`.

**Required behavior.**

- Trace the verifier program's absorb instructions in order against the producing context. Reject unresolvable ids.
- Read the challenge label and out-length from the program's `Challenge` instruction. Reject a program without one. Reject a sponge-mode mismatch per the producer-side rule from Phase 1.
- Assemble the prover container (push-only program) plus the detached family payload. Detached form only. Combined payloads reject.
- Cover the same codec, suite, attribute, and canonical re-encode rules the statement prover uses today at `src/prover.rs:230-232`, `:376-379`.

**Error cases.** Missing verifier container, missing prover program, missing context, missing key, wrong role container, non-Push prover instruction, unresolvable absorb id, missing challenge instruction, sponge-mode mismatch, combined-form signing request.

**Tests.** A missing and wrong-type input matrix. Byte equality of the challenge with the statement-path derivation for the canonical default program. A custom verifier program trace with supplied values. Stateful leaf advance accounting. Zeroization of intermediate challenge buffers.

**Dependencies.** Phases 1, 3, 4. Phase 7 depends on this phase.

**Parallel packets.** This phase runs parallel with Phase 6. Different repos.

**Verification.** `cargo test -p multi-proof`.

**Acceptance criteria.** A caller produces a valid prover multi-proof from a verifier container plus context plus key. Every failure mode from the error list has a test.

## Phase 6 — Add the two-leaf VLAD ceremony and clean multi-vlad

**Objective.** Give multi-vlad the genesis primitives of R6 and remove its dead code.

**Files.** `multi-vlad/src/vlad.rs`, `src/error.rs`, `examples/lamport_merkle.rs`, tests.

**Required changes.**

- Add a two-leaf genesis ceremony helper. Input: the depth-1 Merkle key, the canonical genesis verifier container bytes, and the leaf-1 message. Output: the VLAD (combined multisig, leaf 0) and the detached genesis authorization multisig (leaf 1). The helper consumes both leaves and drops the key material through the existing `Zeroizing` flow.
- State the destruction duty in the docs: the advanced key is never persisted for the ephemeral identity key.
- Keep `check_container_form` at vlad.rs:82-100 as the container gate for both leaves' messages.
- Reshape `try_build_genesis*` at vlad.rs:424-489. No external callers exist outside multi-vlad tests, so reshape freely. Remove the unused `VladError::RootPattern` variant at error.rs:65 and its test.
- Update `examples/lamport_merkle.rs` so the documented leaf 0 / leaf 1 pattern matches the ceremony helper.

**Error cases.** Wrong container form, non-combined commit, leaf below the high-water mark, exhausted pool before leaf 1.

**Dependencies.** Phase 1 and Phase 2 for the documented bindings. Independent of Phases 3-5 at the code level. Runs parallel with Phase 5.

**Tests.** Two-leaf ceremony round trip. Leaf accounting asserts after both signatures. Zeroization smoke test on the ceremony drop path. Container-form rejection matrix stays green.

**Verification.** `cargo test` in the multi-vlad repo; `cargo fmt --all -- --check` and clippy.

**Acceptance criteria.** The helper produces a valid VLAD and leaf-1 multisig from one two-leaf key. The dead variant is gone. No markers left in changed files.

## Phase 7 — Rework the provenance-log unlock/lock execution and add the canonical genesis program

**Objective.** Wire the deposit handoff, the `/locks/*` view, the canonical genesis verifier program, the explicit-step standing root program, and the `or` verdict connective into the crates and specifications.

**Files.** `multi-transcript/src/program.rs` and its tests, `specifications/multi-transcript.md`, `multi-proof/src/host.rs` and its tests, `specifications/multi-proof.md`, `specifications/provenance-logs.md`, `provenance-log/src/container.rs`, `src/entry.rs`, `src/log.rs`, `src/proposal.rs`, `src/engine.rs`, `src/pairs.rs`, `src/lib.rs`, examples and tests.

**Required changes.**

- Add one zoo instruction `or` to the program container: the next free wire tag, the verifier role only, and two step references like `and`. The step executes both referenced checks, succeeds when either referenced check succeeded in this run, rolls back the pushed value a failed check consumed so the other branch can try the same material, and reports the consumed count the referenced checks contribute. Retire `check-evidence`: the tag and the variant leave the wire and the enum, a decode of the retired tag fails closed, and the declared-slot machinery (`run_check_evidence`, the script-context declaration field, and the slot rules) leaves the multi-proof host. Update `specifications/multi-transcript.md` and `specifications/multi-proof.md` to the explicit-step model the design fixes: the checks run one after another, `and` and `or` are the verdict connectives, a failed check consumes one from the run's check count and the run keeps executing, and the declared check position of the succeeded check is the count of the checks that failed before it.
- Rework `run_two_stage` at container.rs:511-588. Decode the lock's verifier program and the entry's push-only unlock from their framed family payloads. Run the prover side to a deposit table. Open the deposit in the verifier run. Remove `derive_prover_program` at :531, the family pairing branch, and the recorded-squeeze fallback at :549-584. Keep `RunOutcome` and its consumed export.
- Add the `/locks/<n>` view to `Entry::get_value` at entry.rs:392-421. The value is the canonical byte encoding of `locks[n]`. Remove the deferred branch at :412-413 and resolve the view in the host resolvers through the update context.
- Add a function that builds the canonical genesis verifier program from R6: the three context public inputs, the ephemeral public key input, the fixed absorb list in canonical order, the squeeze, the pushes, and the `And` ending.
- Add the builder for the standing root authorization program the root key path `/` carries. Its public-input block carries six values in index order: the seqno as its canonical varuint bytes, the prev link, the lipmaa link, and the genesis or foot link as their canonical multihash bytes (an empty genesis value for the genesis entry), then the threshold recovery public key and the single-signer public key as their canonical Multikey bytes. Its absorb list in canonical order: `public:<0>` through `public:<3>`, the vlad, the `/keys/recovery` value, the `/keys/primary` value, `/entry/ops`, the `/locks/<n>` values in index order, and the `/proofs/<name>` values in canonical name order except `/proofs/entry/`. The program pushes the authorization material and closes with `check-detached-signature` on `public:<4>`, then `check-detached-signature` on `public:<5>`, then the `or` verdict, so a threshold-material entry succeeds at count 0 and a single-signer entry succeeds at count 1. The lock containers that carry the program re-seal per authorized entry over this block, and every prover proof commits to the entry's lock set before the challenge derives.
- Seed `Log.first_lock` from `vlad.message()`. Reshape `first_lock` and `seal_lock` at container.rs:248-310 so the first lock container is the VLAD's message container.
- Remove the declaration book and the governing byte comparison. The gate keeps the root-pattern rule: the root path carries exactly one lock container, and installation detection compares the framed program bytes of the root lock.
- Adjust the gate at proposal.rs:470-486 so the genesis authorization duties are satisfied by the `/proofs/entry/` evidence and the leaf order of R6. Fix pair_maps at log.rs:361-382 so the proposed map carries the entry field view and no entry ops apply before acceptance.
- Migrate all callers of `run_two_stage`, `first_lock`, `build_unlock`, and `container::test_container`: examples `log_foot.rs`, `unlock_run.rs`, `update_flow.rs`, the fixtures in tests/common/mod.rs, and the tests that assert the two-stage behavior and the root pattern.

**Error cases.** Unlock container with a non-Push instruction rejects at decode. Missing `/keys/*` state values reject. Pin mismatch rejects. Genesis without `/proofs/entry/` evidence rejects. The retired `check-evidence` tag rejects at decode.

**Dependencies.** Phases 3, 4, 5. Serializes before Phase 8.

**Tests.** Existing verification, delegation, and one-time reuse tests pass after migration. New tests: deposit handoff, `/locks/*` resolution, pin-equality acceptance and rejection, the check-count ladder over `or` (threshold material at count 0, single-signer at count 1), and the `check-evidence` decode rejection.

**Verification.** `cargo test` in multi-transcript, multi-proof, and provenance-log; `cargo fmt --all -- --check` and clippy `-D warnings` in each changed crate.

**Acceptance criteria.** The whole existing log verification flow works on the deposit handoff. The canonical genesis program function and the standing root program function match the amended spec text. No declared-slot machinery remains.

## Phase 8 — Build the genesis ceremony with recovery backing and its documentation

**Objective.** Implement the full R6 ceremony, the recovery threshold backing, and the crate documentation.

**Files.** New `provenance-log/src/genesis.rs`, container and gate modules, `docs/` and `README.md` sections, examples, tests.

**Required changes.**

- Implement the ceremony steps in one public entry point that returns the assembled `Log` and `Vlad` as one unit: mint the ephemeral two-leaf key; mint the t-of-n Lamport threshold recovery share set with the multi-sig `ThresholdView` machinery (parameterize count and threshold; the 2-of-3 precedent lives in multi-sig `views/lamport_merkle.rs:207-286`); mint the two-leaf single-signer key; mint the `/vlad/key` identity key; compose the canonical genesis verifier program; sign leaf 0 over the container bytes; assemble the entry fields, ops, locks, and publication proofs built with the Phase 5 builder; trace the same program for the leaf-1 message; sign leaf 1; embed the `/proofs/entry/` prover object; destroy the ephemeral key.
- Wire per-share leaf recording for the recovery tier into the guard path. Record each consumed share position. Any repeated share leaf rejects.
- Document the leaf-budget cadence in the crate docs and mirror the Phase 2 spec text.
- Add an end-to-end example in `examples/genesis.rs` that constructs a complete genesis log and verifies it.

**Error cases.** Threshold below 2 rejects. Share exhaustion rejects. A ceremony abort after leaf 0 must not publish a partial log. The atomic entry point enforces this by building everything in memory first.

**Tests.** Genesis verifies end to end. A competing genesis whose leaf-1 signature replays a consumed leaf rejects through `StatefulLeafReuse`. The recovery tier signs and combines through the threshold path and rejects on share reuse. The rotation cadence test: entry 1 consumes the standing key's leaf and publishes its successor with its possession proof.

**Dependencies.** Phases 5, 6, 7.

**Parallel packets.** Possible split: one implementation packet for the ceremony module and one for the recovery threshold wiring. Both touch `src/genesis.rs` and error types. Serialize them. A second worker can take the documentation and example packet in parallel because it owns disjoint files.

**Verification.** `cargo test`; the example runs to completion.

**Acceptance criteria.** The documented ceremony produces a verifying genesis on a fresh site. The documentation and the spec text agree.

## Phase 9 — Sweep dead and legacy code and their tests

**Objective.** Complete R9 across all repos after the rework.

**Targets and evidence.**

- multi-proof: leftover `components/` build-cache directories; the `PrefixPolicy` alias at policy.rs:105 and its import at tests/key_publication_gate.rs:52; `RUN_VALUE_CAP_EXEMPT` coupling review at program.rs:97 and host.rs:1746; any remaining derive, seal, or checkpoint references after grep; the stale test bodies replaced in Phase 4.
- multi-sponge: `seal` and `checkpoint` consumers after grep at api sites multi-sponge/src/lib.rs:234-289. Remove the API and its KAT touchpoints if no consumer remains. Bump the member version in that case.
- multi-vlad: any remaining references to the removed error variant.
- multi-sig: empty no-op features `deprecated`, `legacy_chacha20_fallback`, `wasm` at Cargo.toml:30-32 after grep confirms no consumer gating. Bump only if changed.
- All repos: unused imports and private items after the removals. The lib.rs export-inventory doctests for every changed export.
- Associated stale tests: delete the tests that only cover removed shapes. Migrate tests that assert surviving behavior.

**Constraints.** grep every removal target before deleting. Confirm no external consumer exists. The sibling repos are the only consumers; `provenance-log` declares a path dependency on multi-proof and multi-vlad. No other crate depends on provenance-log.

**Dependencies.** Phases 4, 6, 7, 8.

**Verification.** grep per target. `cargo test`, `cargo clippy --all-targets --all-features -- -D warnings` per touched repo.

**Acceptance criteria.** No dead target remains. No `TODO`, `FIXME`, or `XXX` marker exists in changed files. The export inventories match the re-export sets.

## Phase 10 — Update release metadata

**Objective.** Apply R10 version and changelog updates per repo convention.

**Required changes.**

- Specs: the version headers and amendment notes landed in Phases 1 and 2. Confirm them.
- multi-proof repo: root 0.5.0 and multi-transcript 0.2.0 in Cargo.toml. Keep-a-Changelog entries with Breaking bullets and no-compatibility-path statements, matching the 0.4.0 entry style. Bump multi-sponge only if its API changed in Phase 9.
- multi-vlad: 0.5.0 and its changelog entry.
- provenance-log: 4.0.0 and its changelog entry. State that the container release replaces the statement-container release integration surface.
- multi-sig: changelog entry only if Phase 9 removed the empty features.

**Dependencies.** Phase 9.

**Verification.** `cargo build` per repo after the version bumps. Check the workspace members resolve.

**Acceptance criteria.** Each changed repo has a consistent version and changelog. No invented release process or tags.

## Phase 11 — Run final cross-repo verification

**Objective.** Prove the whole refactor green.

**Steps.**

1. Build in dependency order: multi-sig, multi-proof workspace, multi-vlad, provenance-log.
2. Run per repo: `cargo fmt --all -- --check`, `cargo clippy --all-targets --all-features -- -D warnings`, `cargo test`.
3. Run the statement KATs for multi-proof and multi-sponge. They must pass without regeneration. The canonical 14-step challenge bytes are unchanged.
4. grep the specs and the code for residue: `seal` in the multi-proof program paths, `derive_prover_program`, `SealedMultisponge` consumers outside multi-sponge itself.
5. Cross-check the canonical genesis program text in provenance-logs.md, the crate docs, and the builder function for byte-level agreement of the absorb list.

**Error handling.** Every failure gets a fix and a full rerun. No warnings survive.

**Dependencies.** Phases 1 through 10.

**Acceptance criteria.** All commands pass. The spec, the crate docs, and the constructor agree.

## Constraints and notes across phases

- The Rust guidelines apply. Structured errors with `thiserror`. Newtypes with one canonical constructor. `Zeroize` on types that hold cryptographic data. No `unwrap` or panic in production paths. Saturating arithmetic on decoded counts is already in use. Guideline deviation: multi-vlad and provenance-log keep edition 2021. No edition migration is in scope.
- The guideline check commands per repo are `cargo fmt --all -- --check`, `cargo clippy -- -D warnings`, and `cargo test`.
- The five repos are separate git repositories. `/exec` commits each repo separately per completed phase.
- multi-key needs no code change. The two-leaf depth-1 key, `sign_advance`, and the `Zeroizing` views cover the ceremony needs.
- The statement-level prover API (`create_*_pop`) stays. The builder of Phase 5 wraps program-level flows. mpcith engine prover flows keep their own prove API and only lose the derive assumption.
- The plan treats the approved session design as normative. Contradictory spec text in the four amended files is overwritten by the amendments.
