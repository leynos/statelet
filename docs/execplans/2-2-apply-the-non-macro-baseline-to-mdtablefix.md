# 2.2 Apply the non-macro baseline to `mdtablefix`: continuation handling and the Phase 2 exit

This ExecPlan (execution plan) is a living document. The sections `Constraints`,
`Tolerances`, `Risks`, `Progress`, `Surprises & discoveries`, `Decision log`,
`Outcomes & retrospective`, `Conformance basis`, and `Verification plan` must
be kept up to date as work proceeds.

Status: DRAFT (design review applied; awaiting owner approval and the owner
decisions `OD-1` to `OD-7`)

Branch: `2-2-apply-the-non-macro-baseline-to-mdtablefix`

Roadmap item: step `2.2` in `docs/roadmap.md`, tasks `2.2.2` and `2.2.3`. Task
`2.2.1` is already delivered and is not repeated here.

## Purpose / big picture

Statelet is a small Rust crate that marks the *transition boundaries* of
handwritten state machines: the functions where a state and an input go in and
a next state or a decision comes out. Its conventions-only baseline has three
parts: the `statelet::StateName` trait (one method,
`fn state_name(&self) -> &'static str`), the five `statelet::fields` constants
that name the `transition.*` tracing fields, and ordinary
`#[tracing::instrument(fields(...))]` on each boundary. No procedural macro is
involved.

Roadmap step 2.2 asks one question: do those conventions improve real,
parser-shaped code enough to be worth publishing? The subject is `mdtablefix`,
a Markdown formatter in the separate repository `leynos/mdtablefix`. Task 2.2.1
answered the question for `ProcessBuffer`, the table-buffering machine. This
plan covers what remains.

Task 2.2.2 applies the same baseline to *continuation handling*: the code in
`src/wrap/continuation.rs` that decides, for each continuation line of a
prefixed paragraph whose inline code span crosses a line break, whether to keep
buffering, split at a close-and-reopen boundary, or flush. Today that code
reports its decisions through nine `trace!` events whose field keys disagree
(`mode` in some, `continuation_mode` in others). After the spike, a reader of a
trace can see, for every continuation line, which boundary handled it, which
`ContinuationMode` the pending prefix held on entry, and which outcome the
boundary chose, in one consistent shape:

```plaintext
apply_continuation_chunk event=continuation_line before=Normalize outcome=joined
  update_span_state event=chunk_joined before=Normalize outcome=closed_and_reopened
  reopen_pending_span event=span_reopened before=VerbatimFlush outcome=still_deferring
```

The outcome labels above are provisional; `EP-M0` fixes them against the real
return paths.

Task 2.2.3 then decides gate `G1` of the v0.1 exit register (ADR 0003): whether
the `mdtablefix` baseline is strong enough to continue. It compares three arms
of the same code (the original, plain `#[tracing::instrument]`, and the
Statelet conventions), measures the build time and artefact size that task
2.2.1 deferred here, and records the owner's decision. "Ship nothing" is a
valid, successful outcome, and the 2.2.1 evidence already leans towards it: the
constants-only step answered no diagnostic question that plain `tracing` had
not answered.

Observable success: `docs/validation-notes/2.2.2-mdtablefix-continuation.md`
passes the `StateName` note contract; an unmerged spike branch in
`leynos/mdtablefix` carries the two comparison arms with passing gates;
`docs/validation-notes/2.2.3-phase-2-exit.md` records the three-arm comparison,
the measurements, and the decision; ADR 0003 carries a machine-checked gate
decision; and `make check-fmt`, `make lint`, and `make test` pass in Statelet
with roadmap tasks 2.2.2 and 2.2.3 ticked.

Existing behaviour is preserved throughout. `mdtablefix` output does not change
for any input, no function signature changes, and nothing merges into
`mdtablefix`'s `main`. In Statelet, no public API changes.

## Reconciliation with the current tree

The task brief shows all three tasks unticked. The tree says otherwise, and the
differences below govern this plan. Each was checked at Statelet `origin/main`
`59645991115f70d5edf2704aafed196c3437befe` on 2026-12-24 (UTC).

- Task 2.2.1 is delivered. Pull request #229 merged as `7bf8f24` on
  2026-12-12. It added
  `docs/validation-notes/2.2.1-mdtablefix-processbuffer.md`, ADR 0009, ADR
  0010, and the 2.2.1 ExecPlan. The upstream spike is `leynos/mdtablefix` draft
  pull request #771, closed unmerged, with upstream issue #772. This plan does
  not repeat any of it.
- The 2.2.1 roadmap box is still unticked on `main`, and the 2.2.1 plan still
  reads `IMPLEMENTED`. The closure exists only as a local, unpublished commit
  `2ddde402636d65162b1e7f333a6dda9339aa533e` on the local branch
  `2-2-1-mark-execplan-and-roadmap-complete` (dated 2026-12-19, `+01:00`). Its
  message says the owner directed it; that direction is not on the public
  record, so publishing it is `OD-5`. Task 2.2.2 "Requires 2.2.1", so the tick
  must land before 2.2.2 is marked done.
- Two owner readings in the 2.2.1 note remain `PENDING` (reviewability, and the
  braced field-name form). Task 2.2.3 compares reviewability, so the readings
  are needed there or must be explicitly waived (`OD-7`).
- ADR 0010 (accepted 2026-12-12) authorizes a narrow, optional
  `#[statelet::transition]` prototype ahead of the roadmap sequence, and says
  to run it against continuation handling "when those tasks run". No prototype
  exists: `src/` holds only `lib.rs` and `fields.rs`, and the workspace has no
  `statelet-macros` package. This plan is the *non-macro* baseline, so the
  prototype is out of scope (`OD-6`); the plan keeps the snapshot-identity and
  non-interference checks the prototype will later need.
- Design §12 and roadmap 2.2.3 defer build-time and artefact-size measurement
  here (`D7` in the 2.2.1 plan). No measurement command, script, or Makefile
  target exists in either repository. The only protocol is the Phase 4
  macro-cost template, which cannot be reused as a form because its
  `candidate-id` row needs a macro revision.
- The exit-register contract cannot survive the 2.2.3 tick as written.
  `tests/v0_1_exit_register_contract/support.rs` binds `G1` to task `2.2.3`,
  and its `check_gate_tasks` function requires the literal line prefix
  `- [ ] 2.2.3.`. Ticking the box fails the gate-binding tests. No gate has
  been decided before, so the contract has never had to represent a decided one.
  `EP-M5` adds that.
- ADR 0002 and upstream ADR 0004 cite stale paths. `ProcessBuffer` lives at
  `src/process/buffer/mod.rs`, and `ContinuationMode` at
  `src/wrap/paragraph/pending.rs`. ADR 0009 already corrects ADR 0002 without
  editing it; this plan cites the current paths and edits neither record.
- ADR 0003 says `G1` "may provide an early off-ramp", while roadmap 2.2.3 says
  the note "chooses one of the three exits". These agree only if the choice at
  `G1` is read as: stop now with E1, or continue with a stated provisional lean
  towards E2 or E3, leaving the final B1 and B2 verdicts to `G2` and `G3`. This
  plan adopts that reading (`D5`).

## Owner decisions required before implementation

Only the repository owner can decide or run the following. Each lists the
recommended option first. Implementation does not begin until `OD-1` to `OD-6`
are answered; `OD-7` is answered at `EP-M6`.

- `OD-1`: approve this plan, including that task 2.2.1 is not repeated and that
  the spike branch stacks on the published 2.2.1 plain-`tracing` commit (`D1`).
- `OD-2`: authorize outward work in `leynos/mdtablefix`: one new unmerged
  branch `statelet-2-2-continuation-baseline`, one draft pull request that is
  closed unmerged once its first hosted run is recorded, and at most one issue
  recording the upstream observations in `Surprises & discoveries` with no
  action requested. Option (b): branch and draft pull request only, no issue.
- `OD-3`: confirm how the 2.2.2 note's register reads `ContinuationMode`.
  Recommended (a): `state-display-name: Enumerated`, because the enum is a
  named type on `main` and its derived `Debug` already yields `Normalize`,
  `TightCodeSpan`, and `VerbatimFlush` in landed trace events. The note is then
  admissible and is the first to contribute to task 3.2.1. Option (b): amend
  ADR 0004 with a new blocking status for a named type that has no landed
  `StateName` implementation; this changes the contract and its test and needs
  a plan revision.
- `OD-4`: choose where the measurements run. Recommended (a): a GitHub-hosted
  runner, through a workflow file that exists only on the final spike commit
  and runs on the draft pull request. Option (b): the owner runs the commands in
  `Concrete steps` on a quiet machine and supplies the samples. Option (c):
  this shared host, accepting that its compile-admission queue and shared
  `sccache` server confound wall-clock time, with the result recorded as
  `Inconclusive` unless the A/A control is tight.
- `OD-5`: direct how the 2.2.1 closure is published. Recommended (a): the owner
  confirms that the existing local commit `2ddde40` is pushed as its own small
  pull request and merged before the 2.2.2 pull request. Option (b): the tick
  is folded into the 2.2.2 pull request. Option (c): the owner publishes it by
  hand.
- `OD-6`: confirm that the ADR 0010 prototype is not built or run inside step
  2.2. Option (b): build the prototype first; that is a different plan and
  delays the `G1` decision.
- `OD-7` (at `EP-M6`): supply the two pending 2.2.1 readings and the matching
  continuation reading, or waive them on the record; then decide `G1`. The
  implementer prepares evidence and a recommendation and does not decide.

## Constraints

- Nothing merges into `leynos/mdtablefix`'s `main`, and no published spike
  commit is rebased, amended, or force-pushed (ADR 0009). The published 2.2.1
  commits are reused as ancestors or cherry-picked, never rewritten.
- `mdtablefix` behaviour is preserved: no predicate, branch order, function
  signature, return value, or output changes, and the nine existing `trace!`
  events under `src/wrap/continuation.rs` and `src/wrap/continuation/` keep
  their messages and field names.
- No state type is introduced for Statelet's sake (ADR 0004). The subject of
  the annotation is the existing `ContinuationMode`. The implicit pending state
  (`ParagraphState::pending_prefix`, `PendingPrefix::open_fence_len`,
  `PendingPrefix::tail_reflow`) is not promoted to an enum.
- No procedural macro, no `statelet-macros` package, no dispatcher, and no
  event enum. Branch logic stays in ordinary Rust (roadmap 2.2; design §12).
- No `#[tracing::instrument]` is added under `src/wrap/inline/` or
  `src/wrap/tokenize/`; upstream ADR 0015 routes those modules through its
  `Observer` port. Continuation handling is outside that rule.
- No commit before the Statelet step depends on Statelet, and the Statelet
  dependency is pinned by a full 40-character commit SHA (ADR 0009).
- Statelet's public API, `Cargo.toml` dependencies, and features do not change.
  Statelet gains no runtime dependency.
- Accepted ADR text is preserved. ADR 0003 and ADR 0009 change only by dated
  addenda. `docs/phase-2-validation-note-template.md` and
  `docs/macro-cost-benchmark-note-template.md` are not edited.
- Completed ExecPlans are historical and are not edited, including the 2.2.1
  plan (its closure is `OD-5`, a separate commit).
- No Rust source file exceeds 400 lines. `tests/v0_1_exit_register_contract/`
  `support.rs` is at 398, so new contract code goes in a new module file.
- `docs/users-guide.md` and `README.md` may gain only fenced blocks that are
  `bash` and carry a `<!-- tested-example: ... -->` marker;
  `tests/documented_examples.rs` rejects any other fence there.
- Compile admission is never bypassed: `RUSTC_WRAPPER` is not unset or
  overridden on this host, including for measurements.
- The roadmap boxes for 2.2.2 and 2.2.3 stay unticked until their acceptance
  evidence exists. This planning pull request ticks nothing.
- Implementation begins only after the owner approves the plan.

## Tolerances (exception triggers)

ExecPlan files are excluded from every count below, including this file. All
limits measure churn (additions plus deletions) from `git diff --numstat`.
Categories are enforced independently; spare capacity in one does not offset
another.

Statelet, compared with the merge base on `origin/main`, counted with
`git diff --numstat "$(git merge-base origin/main HEAD)" HEAD -- . ':(exclude)docs/execplans'`:

- Files: more than 16 non-ExecPlan files triggers escalation.
- Code (`tests/**/*.rs`, `src/**`, `Makefile` recipes, `scripts/`): more than
  450 lines. `src/` is expected to stay at zero; any `src/` change escalates.
- Configuration (`Cargo.toml`, `Cargo.lock`, `.github/`, `*.toml`): more than
  0 lines.
- Documentation (`docs/**` except ExecPlans, `README.md`): more than 800
  lines.

`mdtablefix` spike, counting only the new commits `T1`, `T2`, `T3`, and any
hygiene commit (the replayed 2.2.1 commits are excluded because they are
already published evidence), with `git diff --numstat <parent> <commit>` summed
per category:

- Files: more than 14 files across the new commits.
- Code (`src/**`, `tests/**`, feature files, snapshots): more than 1,100
  lines.
- Configuration (`Cargo.toml`, `Cargo.lock`, `.github/`): more than 120 lines,
  which admits the optional measurement workflow of `OD-4` (a).
- Documentation: more than 0 lines.
- Production annotation lines in `src/wrap/continuation.rs` and
  `src/wrap/continuation/span_state.rs`: more than 110 lines.

Common triggers, in either repository:

- Interface: any change to a function signature, visibility of production
  items, or Statelet's public API.
- Dependencies: any dependency other than the pinned `statelet` Git dependency
  and, if `EP-M0` shows `tracing-core` is not already resolvable for the
  capture helper, the `tracing-core` dev-dependency that the 2.2.1 spike
  already added.
- Behaviour: any existing `mdtablefix` test, snapshot, or Verus proof changes
  result, or any existing expectation must be edited.
- Architecture: annotating a boundary needs a refactor beyond adding an
  attribute, `record` calls, and a local label helper; or the Whitaker
  complexity limit (9) or the 70-line function limit forces a split of a
  production function.
- Iterations: a gate still fails after three fix attempts.
- Ambiguity: the register reading, the measurement venue, or the `G1` decision
  would have to be chosen by the implementer.

These budgets rest on the survey in `Context and orientation`. Task 2.2.1
exceeded all three of its estimates without a recorded approval, so the
estimates here start from its actual figures, not its budgets.

## Risks

- Risk: the spike shows the conventions add little, and the temptation is to
  dress the note. Severity: high. Likelihood: medium. Mitigation: the note
  carries a mandatory `Findings against` section with fixed questions, the
  three-arm diff isolates Statelet's delta mechanically, and "ship nothing" is
  named as a successful outcome in this plan's purpose.
- Risk: `transition.state.before` cannot be captured at span entry for
  `apply_continuation_chunk`, because the pending prefix may be absent.
  Severity: medium. Likelihood: high. Mitigation: `EP-M0` probes the
  declare-`Empty`-then-record form against ADR 0008's declaration rule; if the
  field cannot be recorded faithfully, the boundary set shrinks to the two
  boundaries that always hold a `PendingPrefix`, and the note records why.
- Risk: annotation pushes `apply_continuation_chunk` or `reopen_pending_span`
  past a lint threshold. Severity: medium. Likelihood: medium. Mitigation: the
  architecture tolerance stops the work; a forced split is a finding for the
  note, not something to engineer around.
- Risk: measurement noise exceeds the difference between arms. Severity:
  medium. Likelihood: high, since the conventions arm adds one dependency-free
  crate. Mitigation: an A/A control (base against base) sets the noise floor,
  every sample is retained, and a difference inside the floor is recorded as
  "not distinguishable", which is itself a result.
- Risk: the 2.2.2 register is read as crediting Statelet with a landed name.
  Severity: medium. Likelihood: low. Mitigation: `OD-3`; the note's heading and
  observations say the labels come from landed `Debug` output, and every cell
  citing a spike commit says "unmerged spike".
- Risk: a spike-only commit becomes unreachable. Severity: medium. Likelihood:
  low. Mitigation: the closed draft pull request keeps its head reachable, the
  note cites full SHAs, and `EP-M3` checks each SHA through the GitHub API.
- Risk: the contract change in `EP-M5` weakens the exit register. Severity:
  high. Likelihood: low. Mitigation: the new rule is a strict equivalence
  (ticked if and only if decided), every existing rejection test stays, and
  each new rule has a negative control.
- Risk: another pull request claims the same ADR addendum date or edits the
  same roadmap lines. Severity: low. Likelihood: low. Mitigation: rebase onto
  `origin/main` before each milestone and re-read the roadmap lines.

## Progress

- [x] (2026-12-24T16:40Z) Branch, base, and remote state confirmed; the session
  branch renamed to `2-2-apply-the-non-macro-baseline-to-mdtablefix`.
- [x] (2026-12-24T17:20Z) Reconnaissance completed by a Wyvern team: the 2.2.1
  plan and note, Statelet code and tests, design documents, gates and CI, the
  note contracts, and upstream continuation handling.
- [x] (2026-12-24) Draft written and design review applied.
- [ ] Plan approved by the owner; `OD-1` to `OD-6` answered.
- [ ] `EP-M0` preflight and feasibility probes.
- [ ] `EP-M1` plain-`tracing` arm on continuation handling (`T1`, `T2`).
- [ ] `EP-M2` Statelet conventions arm (`T3`); spike published, first hosted
  run recorded, draft pull request closed unmerged.
- [ ] `EP-M3` the 2.2.2 validation note and Statelet documentation; roadmap
  2.2.2 ticked.
- [ ] `EP-M4` three-arm measurement recorded.
- [ ] `EP-M5` exit-register contract represents a decided gate.
- [ ] `EP-M6` owner decision `OD-7` recorded; the 2.2.3 note, ADR 0003
  addendum, and guides updated; roadmap 2.2.3 ticked.

## Surprises & discoveries

- Observation: the exit-register contract requires `- [ ] 2.2.3.`, so the
  roadmap's own instruction to tick the task breaks the suite. Evidence:
  `tests/v0_1_exit_register_contract/support.rs`, `GATES` and
  `check_gate_tasks`. Impact: `EP-M5` exists.
- Observation: `ContinuationMode` is already a named enum on `mdtablefix`
  `main`, unlike `ProcessBuffer`'s `in_table: bool`. Evidence:
  `src/wrap/paragraph/pending.rs` at
  `15463fbb283d633a98cde820497da8bb6fef7adb`. Impact: no state-naming commit is
  needed, and the 2.2.2 note need not block (`D2`, `OD-3`).
- Observation: every continuation boundary is infallible. None returns
  `Result`; rejection is a `None`, a `false`, or a silent return. Impact: no
  `transition.error` field is declared, which satisfies roadmap 2.2.2's
  "fallible or infallible … if the code exposes one naturally".
- Observation: the paths this plan touches are unchanged upstream between the
  2.2.1 base and current `main`. Evidence: `git diff --stat 15463fb ab54c61`,
  limited to `src/wrap`, `src/process`, `Cargo.toml`, `Cargo.lock`,
  `rust-toolchain.toml`, `Makefile`, and `test-macros`, printed nothing.
  Impact: the 2.2.1 base can be reused (`D1`).
- Observation: on `main`, `leading_run_needs_space`'s `opener_at_eol` argument
  is `false` at both production call sites, so one match arm is unreachable
  from production; the module documentation of
  `src/wrap/continuation/spacing.rs` and `src/wrap/tracing_adapter.rs` each
  make a claim the code contradicts. Evidence: Wyvern reading of
  `ab54c6116d3e2b3f90fc6bb565b4323c1ff6046d`; not independently re-verified.
  Impact: candidate content for the optional upstream issue (`OD-2`); the spike
  does not fix them.
- Observation: CodeGraph could index the Statelet worktree but indexed no files
  of the scratch `mdtablefix` clone. Impact: upstream code was read with `Read`
  and `Grep`, and from `gh api`; that limitation is recorded here as instructed.

## Decision log

- D1. Decision: the spike branch `statelet-2-2-continuation-baseline` starts at
  the published 2.2.1 commit S2 (`596a0dc329a62eae8f0ce85764ad24632a51089e`,
  plain `tracing` on `ProcessBuffer`), not at current `main`. Rationale: it
  keeps one pinned base (`15463fb…`) for both notes, reuses the published
  capture subscriber, and yields three arms that each cover *both* subjects,
  which is what 2.2.3 must compare and measure. The alternative, a fresh branch
  from `main` with the 2.2.1 work cherry-picked, would re-publish every 2.2.1
  commit under new SHAs for no evidential gain. Nothing published is rewritten.
  Date/Author: 2026-12-24, planning agent; needs `OD-1`.
- D2. Decision: there is no state-naming commit for continuation handling. ADR
  0009's S1 is empty when the state is already a named type at the base; the
  rule is recorded as an ADR 0009 addendum in `EP-M3`. Rationale: inventing an
  enum for the implicit pending state would choose the design by the evidence
  it yields, which ADR 0004 refuses. Date/Author: 2026-12-24, planning agent.
- D3. Decision: three boundaries are annotated, subject to `EP-M0`:
  `apply_continuation_chunk`, `update_span_state`, and `reopen_pending_span`.
  Rationale: the first is the per-line entry, the second is the central
  decision that returns `SpanStateUpdate`, and the third re-selects the mode.
  Helpers that only compute (`join_chunk_with_spacing`, the `spacing` queries)
  are excluded, as `push_out` was in 2.2.1. Date/Author: 2026-12-24.
- D4. Decision: no Verus proof and no Kani harness. Rationale and revisit
  triggers are in `Formal verification decision`. Date/Author: 2026-12-24.
- D5. Decision: the `G1` decision vocabulary is `Stop: E1 ship nothing`,
  `Continue: provisional E2`, or `Continue: provisional E3`. Rationale: ADR
  0003 gives `G1` only an early off-ramp and reserves the final B1 and B2
  verdicts for `G2` and `G3`; the roadmap asks the note to choose among three
  exits. The three values satisfy both. Date/Author: 2026-12-24; ratified by
  `OD-1`.
- D6. Decision: the `G1` decision is recorded as a dated addendum to ADR 0003
  holding a machine-checked gate-decision register, not as a new ADR.
  Rationale: ADR 0003 owns the gates, an addendum preserves its accepted text,
  and no new ADR number is claimed, which avoids the disjoint-path number
  collision the repository has met before. Rejected: ADR 0011, which would
  split one register across two records. Date/Author: 2026-12-24.
- D7. Decision: the 2.2.3 note is an unmarked file. Rationale: it is neither a
  `StateName` note nor a macro-cost note; both contracts ignore unmarked files,
  and adding either marker would subject it to the wrong register. The
  gate-decision register cites it by path, and `EP-M5` checks that the cited
  file exists. Date/Author: 2026-12-24.
- D8. Decision: the measurement protocol borrows the statistics of
  `docs/macro-cost-benchmark-note-template.md` (medians of at least five paired
  clean-debug runs, alternating order, every sample kept, matching release
  settings) without using the template as a form. Rationale: design §12 says
  the template's candidate identity needs a macro revision. Date/ Author:
  2026-12-24.
- D9. Decision: behaviour-driven scenarios are adopted for the spike, bound
  in-crate if `EP-M0` shows `rstest-bdd` 0.6 can bind a feature file from a
  `#[cfg(test)]` module under `strict-compile-time-validation`. Rationale: the
  capture helper is `#[cfg(test)]` and private to the crate, so an integration
  test under `tests/` cannot reach it. If the probe fails, the scenarios stay
  as mapped `rstest` cases, as in 2.2.1 `D6`, and the deviation is recorded
  here before `EP-M1` proceeds. Date/Author: 2026-12-24.
- D10. Decision: task 2.2.2 and task 2.2.3 land as two Statelet pull requests
  from this plan (`EP-M3`, then `EP-M5` with `EP-M6`). Rationale: the 2.2.2
  note is evidence; the 2.2.3 change alters a contract and records an owner
  decision, and deserves separate review. Date/Author: 2026-12-24.

## Outcomes & retrospective

Not yet started. At completion, compare the result with
`Purpose / big picture`, record the `G1` decision and what it changed
downstream (roadmap 3.1.1 either proceeds or is closed by "ship nothing"), and
reconcile every discovery with the artefacts in `Conformance basis`.

## Context and orientation

### Statelet

Statelet at `59645991115f70d5edf2704aafed196c3437befe` is a single package,
`statelet` 0.1.0, `publish = false`, with no runtime dependencies and no
features. `src/lib.rs` defines `StateName`; `src/fields.rs` defines
`TRANSITION_NAME`, `TRANSITION_STATE_BEFORE`, `TRANSITION_EVENT`,
`TRANSITION_OUTCOME`, and `TRANSITION_ERROR` (ADR 0008). There is no
`transition.state.after` field. No `mdtablefix` code lives in Statelet;
`tests/transition_fields/downstream.rs` is an application-shaped fixture only.

Three contract suites read documents and matter here.

- `tests/state_name_consumption_contract.rs` scans `docs/validation-notes/` for
  files that carry the line `<!-- state-name-note -->`, and checks each against
  the status register in ADR 0004. The file name and the `Roadmap task:` line
  are not parsed, roadmap ticks are not read, text after the register is
  ignored, and a blocked note still passes. Each evidence cell needs a citation
  of the shape `<repo>@<sha>:<path>` in backticks; an `Enumerated` cell needs a
  backticked state, then `returns` or `yields`, then each label in backticks;
  the `identifier-need` cell must name a consumer from the search set or say
  that none exist, and must agree with its status about property words such as
  "stability". Only the substring `TBD` in a register cell is forbidden.
- `tests/v0_1_exit_register_contract.rs` binds gates to roadmap tasks through
  `GATES` in `tests/v0_1_exit_register_contract/support.rs` and requires each
  bound task to be unticked. It also checks five quoted phrases in
  `docs/design.md` (§§11.1, 11.2, 13.6, 13.7) and one in
  `docs/terms-of-reference.md`. It reads no validation note.
- `tests/macro_cost_note_contract.rs` reads only notes carrying
  `<!-- macro-cost-note -->` and reacts only to roadmap tasks 4.2.2 and 4.3.1.

Statelet's gates are `make check-fmt`, `make lint`, `make test`, and, for
Markdown, `make markdownlint` (which runs `make spelling` first) and
`make nixie`. `make fmt` formats. `make test` runs `cargo nextest run`
`--all-targets --all-features`, the doctests, the workflow contracts, and the
topology and feature-matrix command cases. Test dependencies already present are
`rstest` 0.29.0, `rstest-bdd` 0.6.0, `googletest` 0.14.3, `pretty_assertions`
1.4.1, and `proptest` 1.11.0. `insta` and `trybuild` are not dependencies of
Statelet and are not added by this plan.

### `mdtablefix`

The upstream repository is `leynos/mdtablefix`. Its `main` is at
`ab54c6116d3e2b3f90fc6bb565b4323c1ff6046d`; the 2.2.1 base is
`15463fbb283d633a98cde820497da8bb6fef7adb`. The published 2.2.1 spike commits
are S1 `a16f04b7ed6f547ac3ce1f8072e26a45230ebbb7`, S2
`596a0dc329a62eae8f0ce85764ad24632a51089e`, S3
`134e9ad77bc62feeccf73fff95151a15ff265b15`, and S4
`d921e8c82b776023c12ea5f4ee94f06af61cd9c4`. Relocate any symbol below with
`git grep -n '<symbol>' <sha> -- src/wrap`.

`ContinuationMode` is defined in `src/wrap/paragraph/pending.rs` as a
`pub(in crate::wrap)` enum with the variants `Normalize`, `TightCodeSpan`, and
`VerbatimFlush`, deriving `Debug` and `PartialEq`. It is a field of
`PendingPrefix`, which `ParagraphState::pending_prefix` holds as an `Option`.

`src/wrap/continuation.rs` (302 lines) holds the handling:

- `apply_continuation_chunk`, a `pub(super)` function taking `text`,
  `source_line`, `hard_break`, `writer`, and `state`, returns `()`. It has four
  exits: the width-triggered verbatim emission, no pending prefix, an empty
  chunk, and the fall-through after `apply_span_update`. Its callers are
  `try_blockquote_fast_path` in `src/wrap/mod.rs` and
  `resolve_or_fallback_continuation` and `handle_pending_continuation` in
  `src/wrap/pending.rs`. It runs once per continuation source line while a
  prefix is pending.
- `fn reopen_pending_span(writer, pending, split_at, new_len) -> bool`
  re-seeds the buffer after a close-and-reopen split, re-selects the mode
  (`TightCodeSpan` when the reopened opener sits at end of line, otherwise
  `Normalize`), and returns `true` when the reopened span is already closed.

`src/wrap/continuation/span_state.rs` (200 lines) holds the decision:

- `update_span_state`, a `pub(super)` function taking `continuation`,
  `continuation_offset`, and `pending`, returns a `SpanStateUpdate`:
  `StillOpen`, `ClosedAndReopened { split_at, new_len }`, or `Flush`. Its
  helpers `record_open_span` and `resolve_closed_span` may change
  `pending.continuation_mode` before it returns.

The subtree emits nine `trace!` events on `main`. `mdtablefix` already depends
on `tracing` 0.1; its dev-dependencies include `rstest` 0.29, `rstest-bdd`
0.6.0 with `strict-compile-time-validation`, `googletest` 0.14,
`pretty_assertions` 1, `insta` 1.47, `proptest` 1.11.0, and `tracing-test` 0.2.
Its feature files live in `tests/features/`. The 2.2.1 spike added a structured
capture subscriber at `src/process/buffer/transition_capture.rs` (354 lines),
because `tracing-test` captures formatted events and cannot show a span that
records no event. Its gates are `make check-fmt`, `make lint`, `make test`
(`cargo test --workspace --all-targets --all-features` plus doctests), and
`make verus`. No Verus proof and no Kani harness touches continuation handling;
`verus/` covers classification, fences, and plans.

### Budget survey

The 2.2.1 plan budgeted 480 documentation lines in Statelet and used 712; it
budgeted 1,000 code lines and 70 configuration lines upstream and used 1,056
and 80. None of the three overruns has a recorded approval; they were recorded
as findings. The cause in each case was missed scope: test-hygiene work after
review and two ADRs that the plan had not counted. Of the 1,056 upstream code
lines, 354 were the capture subscriber, which this plan reuses. The estimates in
`Tolerances` therefore assume about 820 new upstream code lines (tests and
properties of the 2.2.1 size, a snapshot, behaviour steps, and about 90
production lines) against a limit of 1,100, and about 610 Statelet
documentation lines (two notes of roughly the 2.2.1 note's 216 lines, two
addenda, and guide updates) against a limit of 800.

### Documentation and skills to consult

`docs/design.md` §§6.1, 11.1, 11.2, 11.7, 12, 13.6, and 13.7;
`docs/terms-of-reference.md` §7; ADRs 0002, 0003, 0004, 0008, 0009, and 0010;
`docs/phase-2-validation-note-template.md`; `docs/validation-notes/README.md`;
`docs/developers-guide.md` ("V0.1 exit-register contract", "StateName
consumption contract", "Development build standard"); `docs/users-guide.md`
("Conventions-only usage pattern"); `docs/rust-testing-with-rstest-fixtures.md`;
`docs/rstest-bdd-users-guide.md`;
`docs/reliable-testing-in-rust-via-dependency-injection.md`;
`docs/rust-doctest-dry-guide.md`; and
`docs/complexity-antipatterns-and-refactoring-strategies.md`. Skills:
`rust-router`, then `rust-state-machines` and `rust-unit-testing`; `proptest`;
`nextest`; `kani` and `verus` only if a revisit trigger in
`Formal verification decision` fires; `execplans`; `en-gb-oxendict`;
`pr-creation`; and `firecrawl-mcp` for any gap about `tracing`, `insta`, or
GitHub Actions behaviour.

## Conformance basis

Upstream artefacts, all read at Statelet
`59645991115f70d5edf2704aafed196c3437befe`:

- `docs/terms-of-reference.md` §7.1. It has no stable identifiers; this plan
  cites it by section.
- `docs/design.md` §§6.1, 11.1 (bets B1, B2, B6), 11.2, 12, 13.6, 13.7.
- ADR 0003 (exits E1 to E3; gates G1 to G3), ADR 0004 (status and aggregation
  registers; gate S2), ADR 0008 (field contract), ADR 0009 (unmerged-spike
  rule), ADR 0010 (prototype authorization).
- `docs/roadmap.md` tasks 2.2.2 and 2.2.3.

Requirements derived from them:

- `REQ-continuation`: the baseline is applied to continuation mode handling
  and at least one boundary whose fallibility the code exposes naturally
  (roadmap 2.2.2).
- `REQ-ordinary-rust`: branch logic stays in ordinary Rust (design §12).
- `REQ-note-222`: the note records boilerplate, diagnostics, tracing fields,
  and any `StateName` identifier pressure (roadmap 2.2.2; ADR 0004).
- `REQ-three-arm`: the original code, plain `#[tracing::instrument]`, and the
  conventions baseline are compared (roadmap 2.2.3; design §11.2).
- `REQ-measure`: build time and artefact size of the plain-`tracing` and
  conventions baselines are measured and recorded (roadmap 2.2.3; design §12).
- `REQ-exit`: the note chooses an exit and cites the evidence; a weak baseline
  stops the roadmap with "ship nothing" (roadmap 2.2.3; design §13.7; ADR 0003
  G1).
- `REQ-unmerged`: evidence comes from the real parser path on an unmerged
  branch, cited by full SHA (ADR 0009).

Gaps observed:

- `GAP-tick`: the exit-register contract cannot represent a decided gate.
- `GAP-protocol`: no measurement protocol exists for the Phase 2 arms.
- `GAP-221-closure`: the 2.2.1 tick is unpublished.

Trace links:

```plaintext
roadmap 2.2.2 -> REQ-continuation, REQ-ordinary-rust -> EP-M1, EP-M2 -> spike tests and gates
roadmap 2.2.2, ADR 0004 S2 -> REQ-note-222 -> EP-M3 -> committed_state_name_notes_are_usable
ADR 0009 -> REQ-unmerged -> EP-M2, EP-M3 -> gh api commit checks
roadmap 2.2.3, design 11.2 -> REQ-three-arm -> EP-M6 -> the 2.2.3 note's comparison
roadmap 2.2.3, design 12 -> REQ-measure, GAP-protocol -> EP-M4 -> retained samples
roadmap 2.2.3, ADR 0003 G1 -> REQ-exit, GAP-tick -> EP-M5, EP-M6 -> gate-decision tests
roadmap 2.2.2 Requires 2.2.1 -> GAP-221-closure -> OD-5 -> roadmap line 2.2.1
```

## Verification plan

The work adds instrumentation to existing logic and one small document
contract. It introduces no new business rule in `mdtablefix`. The obligations
are therefore about *observation*: that what the trace says is true of what the
code did, and that observing changes nothing.

### Abstract model

Model one run of the wrapper as a sequence of boundary calls. Each call `c` has
a boundary name `n(c)`, the mode `m(c)` held by the pending prefix at entry (or
absent), and a return path `r(c)` drawn from the finite set of that boundary's
return paths. An *observation* of `c` is the span a subscriber sees: its
declared field names and the values recorded before it closes. The label
function `L` maps the three `ContinuationMode` variants to three string
literals. The outcome function `O` maps each `(n, r)` pair to a label. For
`update_span_state`, `r` is determined by the returned `SpanStateUpdate`
variant, so `O` factors through a projection `P` from variants to labels.

For the Statelet contract, model each gate `g` in `{G1, G2, G3}` with a bound
roadmap task, a boolean `ticked(g)`, and an optional decision `d(g)` drawn from
a per-gate vocabulary.

### Invariants and lemmas

- `INV-label`: `L` is total and injective, and each label equals its variant's
  name. Establishes `REQ-note-222`.
- `L-projection`: `P` is total and injective over `SpanStateUpdate`'s three
  variants, ignoring payload.
- `INV-fidelity`: for every call, the recorded `transition.state.before` equals
  `L(m(c))` for the mode at *entry*, including calls whose body changes the
  mode; where the pending prefix is absent, the field is unrecorded, never a
  stale or invented label.
- `INV-presence`: every observed boundary span declares `transition.name`,
  `transition.state.before`, `transition.event`, and `transition.outcome`, and
  records exactly one outcome, equal to `O(n(c), r(c))`, on every return path.
- `INV-vocabulary`: across arbitrary inputs, every recorded outcome is a member
  of its boundary's closed label set.
- `INV-nesting`: every `update_span_state` and `reopen_pending_span` span has
  an `apply_continuation_chunk` span as its parent, and a `reopen_pending_span`
  span occurs only after an `update_span_state` span, under the same parent,
  whose outcome is the `ClosedAndReopened` label.
- `INV-noninterference`: for every input, the wrapper's output with the capture
  subscriber installed equals its output with no subscriber.
- `INV-preservation`: every test, snapshot, and Verus proof that passes at the
  base passes unchanged at each spike commit, and the nine existing `trace!`
  events keep their messages and field names.
- `INV-identity`: the captured observation sequence is byte-identical between
  the plain-`tracing` arm and the conventions arm.
- `INV-gate-decided`: for every gate, `ticked(g)` holds if and only if `d(g)`
  is recorded; `d(g)` is a member of `g`'s vocabulary; and the cited record
  file exists. Closes `GAP-tick`.

### Axioms (trusted, not verified here)

- `AXIOM-tracing`: `Span::current().record` reaches the instrumented function's
  own span when that span is enabled, and may reach an enabled ancestor when it
  is filtered. Source: `tracing` documentation and `statelet::fields` module
  documentation. Dependent boundary: every `record` call.
- `AXIOM-attributes`: the resolved `tracing-attributes` accepts dotted and
  braced-constant field names (ADR 0008 states the minimum versions). Dependent
  boundary: `T2` and `T3` attributes. `EP-M0` checks the resolved versions in
  `Cargo.lock`.
- `AXIOM-github`: a closed, unmerged pull request keeps its head commit
  reachable. Dependent boundary: every note citation. Exercised by the `gh api`
  checks in `EP-M3`.
- `AXIOM-runner`: a hosted runner gives comparable conditions within one job.
  It is weak; the A/A control exercises it and bounds what may be claimed.
- `AXIOM-insta`: `insta` renders the same value to the same bytes.

### Methods per obligation

- Obligation: `INV-label` and `L-projection`. Method: exhaustive `rstest`
  tables (three rows each) plus a distinctness assertion. Rationale: the
  domains are finite and tiny. Artefact:
  `src/wrap/continuation_transition_tests.rs` on the spike. Evidence: the
  focused test fails before the label helper exists and passes after.
  Non-vacuity: swapping two labels, or mapping two variants to one label, must
  fail the table; the mutation is applied, observed to fail, and reverted.
- Obligation: `INV-fidelity`. Method: `rstest` cases driving each boundary with
  a `PendingPrefix` in each of the three modes, including one case where the
  body changes the mode (a word joined directly to a closing fence selects
  `VerbatimFlush`). Rationale: the entry mode is a three-valued finite input.
  Non-vacuity: recording the label after the body runs must fail the
  mode-changing case.
- Obligation: `INV-presence`. Method: one `rstest` row per return path, with
  the row count fixed by `EP-M0` from the code, asserting the full field set
  with `googletest` matchers. Rationale: return paths are a finite partition.
  Non-vacuity: deleting any one `record` call must fail exactly its row; the
  test for the "no pending prefix" path must first assert that the prefix is
  absent.
- Obligation: `INV-vocabulary`, `INV-nesting`, and `INV-noninterference`.
  Method: `proptest` over generated documents of prefixed lines whose code
  spans open, close, reopen, and overflow the width. Rationale: these hold over
  an open-ended input space. Oracle: the vocabulary and nesting rules are
  stated independently of the code; non-interference compares against a run
  under `Dispatch::none()`, which the 2.2.1 note showed must be explicit
  because a process-global subscriber can otherwise leak in. Non-vacuity: the
  generator is classified, and the run fails if any of the three
  `SpanStateUpdate` outcomes or the width-triggered path is never reached;
  adding an unlisted outcome label must fail the vocabulary property.
  Regression files are committed if `proptest` writes any.
- Obligation: `INV-preservation`. Method: the unchanged upstream suite,
  `make test` and `make verus`, at the base and at each new commit.
  Non-vacuity: these suites already fail on behaviour change; no expectation
  may be edited (a tolerance trigger).
- Obligation: `INV-identity`. Method: one `insta` snapshot of the observation
  sequence for a deterministic document, created at `T2` and required
  byte-identical at `T3`, with `git diff T2..T3` touching no expectation.
  Rationale: a rendered sequence across arms is exactly the multivariant
  consistency a snapshot is for. Non-vacuity: the snapshot must contain every
  boundary name and each `SpanStateUpdate` outcome; a semantic assertion beside
  it checks that, so an empty snapshot cannot pass.
- Obligation: `INV-gate-decided`. Method: an `rstest` table over the four
  combinations of ticked and decided for a gate, plus rejection cases for an
  unknown gate, a duplicate row, a decision outside the vocabulary, and a
  missing record file; `pretty_assertions` for the parsed register. Rationale:
  the rule is a finite truth table. Artefact:
  `tests/v0_1_exit_register_contract/decisions.rs` and its cases. Evidence: the
  ticked-and-decided case fails before the change (the contract rejects any
  tick) and passes after; the live-document test stays green throughout.
  Non-vacuity: the ticked-without-decision and decided-without-tick rows must
  each fail with a message naming the gate.

### Formal verification decision

No Verus proof and no Kani harness is planned (`D4`). The proof-sketch-first
exercise above was carried out before choosing the implementation, and it shows
why. `L` and `P` are total matches over three variants: the compiler's
exhaustiveness check and a three-row table already cover every input, and a
Verus lemma would restate the definition. The remaining obligations relate
string processing to what a `tracing` subscriber observes; `tracing` dispatches
through atomics and thread-locals, which Kani sequentializes and Verus does not
model, so a proof would cover a model of the code, not the claim.
`INV-gate-decided` is a finite truth table over documents, with no unbounded
domain.

Stronger methods would add an unbounded guarantee only where a pure decision
kernel exists. Revisit the decision, and return to this section before writing
code, if either holds: the spike has to introduce a pure function with more
than a total match (for example an outcome classifier that inspects strings or
offsets); or annotating a boundary requires changing a function that an
existing upstream Verus proof covers. In the first case the kernel is specified
here first and proved with Verus through upstream's `make verus`; no `assume`,
`admit`, or trusted body is acceptable. `make verus` is run regardless, as a
preservation check.

### Suggested BDD features

Proposed feature file, on the spike only:
`tests/features/continuation_transition_fields.feature`, bound in-crate (`D9`).
It serves `REQ-continuation` and `REQ-note-222` in `EP-M1`.

```gherkin
Feature: Continuation handling reports its transition boundaries
  Scenario: A continuation line that keeps a code span open
    Given a checklist item whose inline code span is still open at end of line
    When the next source line continues the span without closing it
    Then the continuation boundary reports the mode it held on entry
    And the span-state boundary reports that the span is still open

  Scenario: A continuation line that closes one span and opens another
    Given a pending prefix with an open inline code span
    When the next source line closes that span and opens a new one
    Then the span-state boundary reports a close-and-reopen outcome
    And a reopen boundary is reported beneath the same continuation boundary

  Scenario: A continuation line arrives with no pending prefix
    Given a paragraph state with no pending prefix
    When a continuation line is applied
    Then the continuation boundary reports that nothing was pending
    And no entry mode is recorded for it

  Scenario: Observation does not change the formatted output
    Given a document with a code span that crosses three source lines
    When it is wrapped with and without a subscriber installed
    Then both runs produce the same lines
```

For Statelet, no feature file is proposed for `EP-M5`: the contract's existing
tests are `rstest` cases over documents, and the rule is a truth table with no
user-facing workflow.

## Plan of work

### `EP-M0` preflight and feasibility probes (prototype; nothing published)

Assigned: `REQ-unmerged`, `D1`, `D3`, `D9`. Fetch `leynos/mdtablefix` into a
scratch clone under `/tmp`, confirm the four 2.2.1 SHAs resolve, and repeat the
drift check from `Surprises & discoveries` against the then-current `main`.
Create the local branch at S2. Then answer four questions with throwaway edits
that are discarded, recording each transcript in `Artefacts and notes`:

1. Can `transition.state.before` be declared `tracing::field::Empty` on
   `apply_continuation_chunk` and recorded at entry only when a pending prefix
   exists, and does the capture subscriber distinguish "declared, unrecorded"
   from "recorded"? If not, shrink the boundary set to two and record it.
2. How many return paths does each boundary have, and what is the closed
   outcome vocabulary? Fix the labels and the row count for `INV-presence`.
3. Can the capture subscriber be reached from `src/wrap` by widening its module
   to `pub(crate)` under `#[cfg(test)]`, without moving it?
4. Does an in-crate `rstest-bdd` scenario compile under
   `strict-compile-time-validation`?

Also record the Statelet commit SHA to pin, the resolved `tracing-attributes`
version, and that `make check-fmt`, `make lint`, `make test`, and `make verus`
pass at S2 before any change. Go or no-go: any probe that would breach a
tolerance stops the work.

### `EP-M1` plain-`tracing` arm on continuation handling

Assigned: `REQ-continuation`, `REQ-ordinary-rust`, `INV-fidelity`,
`INV-presence`, `INV-vocabulary`, `INV-nesting`, `INV-noninterference`,
`INV-preservation`. Commit `T1` is test-only: it makes the capture subscriber
reachable and changes no expectation. Commit `T2` follows red, green, refactor.
Red: add `src/wrap/continuation_transition_tests.rs`, the property module, the
feature file, and the snapshot test; run the focused tests and see them fail
because no boundary span exists. Green: add
`#[tracing::instrument(level = "trace", skip_all, fields(...))]` with dotted
literal field names to the boundaries from `EP-M0`, one
`Span::current().record` per return path, a local inherent `label` on
`ContinuationMode`, and a local `fn` projecting `SpanStateUpdate` to its
outcome label. Refactor only if a lint requires it, within tolerance. Apply the
negative controls of `Verification plan`, observe each fail, and revert each.
Run the upstream gates.

### `EP-M2` Statelet conventions arm and publication

Assigned: `INV-label`, `INV-identity`, `REQ-unmerged`. Cherry-pick S3 and S4 so
the `ProcessBuffer` conventions and the pinned `statelet` dependency arrive
unchanged in content; re-pin the dependency to the SHA recorded in `EP-M0` only
if the 2.2.1 pin no longer builds, and record why. Commit `T3` replaces the
inherent `label` with `impl statelet::StateName for ContinuationMode` and the
dotted literals with the braced `statelet::fields` constants. No test
expectation changes; the snapshot is byte-identical. Run the upstream gates at
`T3`. With `OD-2`, push the branch once, open one draft pull request titled as
a spike that must not merge, record the first hosted run's check results and
run identifiers, then close it unmerged.

### `EP-M3` the 2.2.2 validation note and documentation

Assigned: `REQ-note-222`, `GAP-221-closure`. Resolve `OD-5` first. In Statelet,
create `docs/validation-notes/2.2.2-mdtablefix-continuation.md` by copying the
fenced block from the template. The heading carries "(unmerged spike)". Fill
the register from the base revision as `OD-3` directs, then add the sections
the 2.2.1 note established: `Observations`, `Comparison` (churn per step from
`git diff --numstat`, annotation lines per boundary against body lines,
`record` sites, repeated attribute lines, literals removed or moved),
`Diagnostic questions` (base against the two arms), `Field-name form`,
`Identifier pressure`, and `Findings against`. `Identifier pressure` answers
whether any consumer needed equality, ordering, stability, or compact encoding
of a label, and records that the contract has no after-state field although the
mode changes inside two boundaries. `Findings against` answers the 2.2.1
questions again and adds: did the conventions unify the nine inconsistent
`trace!` keys, or merely sit beside them?

Add a dated addendum to ADR 0009 (S1 may be empty when the state is already a
named type; a later spike may stack on a published spike commit provided
nothing published is rewritten). Update `docs/contents.md`,
`docs/validation-notes/README.md` if the note list is described there, and
`docs/design.md` §12 with one sentence pointing at the note. Verify each cited
SHA through `gh api`. Tick roadmap 2.2.2 once the gates pass. This milestone is
the first Statelet implementation pull request.

### `EP-M4` three-arm measurement

Assigned: `REQ-measure`, `GAP-protocol`. The arms are the base `15463fb…`
(original), `T2` (plain `tracing`, both subjects), and `T3` (conventions, both
subjects). Under `OD-4` (a), add one further spike-only commit holding a
workflow that checks out the three SHAs into separate directories, runs
`cargo fetch --locked` for each, and then times clean debug builds in
alternating order, at least five samples per arm, plus two extra base samples
as the A/A control; it builds each arm once with `--release --locked` and
records the byte size of the `mdtablefix` binary and of the `rlib`. The
workflow prints every sample. That commit changes no source and is cited as a
measurement harness, not as a comparison arm. Under `OD-4` (b) or (c), the same
commands are run by hand. Record every sample, the medians, the A/A spread, the
toolchain, the runner image, and the cache state. A difference inside the A/A
spread is recorded as "not distinguishable". Nothing is measured against the
§11.7 macro budget; that budget belongs to Phase 4.

### `EP-M5` the exit-register contract represents a decided gate

Assigned: `GAP-tick`, `INV-gate-decided`. Red: in a new file
`tests/v0_1_exit_register_contract/decisions.rs` with cases beside it, add the
truth-table tests against fixture documents; they fail because the contract
rejects every tick. Green: parse a delimited gate-decision register from ADR
0003 (between `<!-- gate-decisions:begin -->` and
`<!-- gate-decisions:end -->`, columns `Gate`, `Decision`, `Record`), and
change the task check so that a gate's task must be unticked when the gate has
no row and ticked when it has one. The per-gate vocabulary for `G1` is the
three values of `D5`; `G2` and `G3` get no vocabulary yet, so a row for either
is rejected until the task that decides it defines one. Add the empty register
to ADR 0003 in a dated addendum that explains the rule; with no rows and no
ticks, the live suite stays green. Document the rule in
`docs/developers-guide.md` under "V0.1 exit-register contract". Keep
`support.rs` under 400 lines.

### `EP-M6` the Phase 2 exit decision and closure

Assigned: `REQ-three-arm`, `REQ-exit`. Write
`docs/validation-notes/2.2.3-phase-2-exit.md`, unmarked (`D7`). It holds: the
three arms and their SHAs; a comparison table drawn from both notes
(boilerplate, diagnostics, tracing fields, identifier pressure); the `EP-M4`
measurements; the design §13.7 test stated as a question (do `StateName`, the
field constants, and local helpers add more than a little over plain
`#[tracing::instrument]`?) with the evidence for and against; the implementer's
recommendation, labelled as such; and a `Decision` section left for the owner.
Present it and stop for `OD-7`. Once the owner decides, record the decision in
the note and add the `G1` row to the ADR 0003 register in the same commit that
ticks roadmap 2.2.3. Update `docs/design.md` §12 (the deferral sentence becomes
a pointer to the result), `docs/users-guide.md` (the sentence that says the
real integration baseline "starts at roadmap task 2.2.1" states where the
result is, using no new fenced block), `docs/developers-guide.md`, and
`docs/contents.md`. If the decision is `Stop: E1 ship nothing`, do not edit the
later roadmap phases; record that roadmap 3.1.1's "unless 2.2.3 chose 'ship
nothing'" clause now applies and leave restructuring to the owner.

## Milestones and plateaus

- `EP-M0`: probes answered, nothing published. Advances `REQ-unmerged`.
  Evidence: four probe transcripts and the baseline gate logs. Conformance: no
  design element changes; `D3` and `D9` confirmed or revised. Recovery: delete
  the scratch clone. Remaining: everything. Compatibility: none.
- `EP-M1`: the local spike branch holds `T1` and `T2` with upstream gates
  green. Discharges `REQ-continuation` and `REQ-ordinary-rust` for the plain
  arm. Evidence: focused red and green transcripts, negative-control
  transcripts, gate logs. Conformance: signatures unchanged; nine `trace!`
  events unchanged; no Statelet dependency. Recovery: the branch is local;
  reset to S2. Remaining: the conventions arm. Compatibility: none.
- `EP-M2`: the spike is published and frozen. Discharges `INV-identity` and
  `REQ-unmerged`. Evidence: `git diff T2..T3 --stat`, the byte-identical
  snapshot, hosted run identifiers. Conformance: Statelet arrives only at the
  cherry-picked S3; nothing merged upstream. Recovery: before the push, reset;
  after it, add a hygiene commit and never rewrite. Remaining: the note.
  Compatibility: none.
- `EP-M3`: Statelet `main` candidate holds the 2.2.2 note; roadmap 2.2.2
  ticked. Discharges `REQ-note-222`. Evidence:
  `committed_state_name_notes_are_usable` passes; `make check-fmt`, `make lint`,
  `make test`, `make markdownlint`, and `make nixie` pass. Conformance: ADR
  text preserved; no public interface change. Recovery: revert the
  documentation commits. Remaining: 2.2.3. Compatibility: none.
- `EP-M4`: samples retained. Discharges `REQ-measure`. Evidence: the run
  identifier or the owner's transcript, with the A/A control. Recovery: rerun;
  a noisy run is recorded, not discarded. Remaining: the decision.
- `EP-M5`: the contract accepts a decided gate and the live suite is green with
  no gate decided. Closes `GAP-tick`. Evidence: red then green for the new
  cases; all existing rejection tests still pass. Conformance: ADR 0003's
  accepted text unchanged; one addendum. Recovery: revert the commit; the
  roadmap is untouched. Compatibility: none; the contract is a private test
  surface and its callers change together.
- `EP-M6`: the decision is on the record and roadmap 2.2.3 is ticked.
  Discharges `REQ-three-arm` and `REQ-exit`. Evidence: the note, the register
  row, the full gates. Recovery: revert the closing commit; the row and the
  tick leave together, restoring the `EP-M5` plateau.

## Concrete steps

Statelet gates, from the worktree root, run sequentially and delegated to the
`scrutineer` agent where available. `pipefail` keeps a failed gate from
appearing to pass through `tee`.

```bash
set -o pipefail
B=2-2-apply-the-non-macro-baseline-to-mdtablefix
make fmt 2>&1 | tee "/tmp/fmt-statelet-$B.out"
make check-fmt 2>&1 | tee "/tmp/check-fmt-statelet-$B.out"
make lint 2>&1 | tee "/tmp/lint-statelet-$B.out"
make test 2>&1 | tee "/tmp/test-statelet-$B.out"
make markdownlint 2>&1 | tee "/tmp/markdownlint-statelet-$B.out"
make nixie 2>&1 | tee "/tmp/nixie-statelet-$B.out"
```

Stage new Markdown files before `make markdownlint`; the spelling gate skips
untracked files. Focused Statelet commands:

```plaintext
Red (EP-M5):   cargo nextest run --test v0_1_exit_register_contract -E 'test(decision)'
               -> the ticked-and-decided case fails: the contract rejects a ticked gate task
Green (EP-M5): the same command -> all decision cases pass
Note (EP-M3):  cargo nextest run --test state_name_consumption_contract \
               -E 'test(=committed_state_name_notes_are_usable)' -> pass
```

Upstream gates, from the scratch clone of `leynos/mdtablefix`, at the base, at
S2, and at each of `T1`, `T2`, and `T3`:

```bash
set -o pipefail
make check-fmt 2>&1 | tee /tmp/check-fmt-mdtablefix-spike.out
make lint 2>&1 | tee /tmp/lint-mdtablefix-spike.out
make test 2>&1 | tee /tmp/test-mdtablefix-spike.out
make verus 2>&1 | tee /tmp/verus-mdtablefix-spike.out
```

Focused upstream commands:

```plaintext
Red (EP-M1):   cargo test --lib continuation_transition -> fails: no boundary span is captured
Green (EP-M1): the same command -> passes; the snapshot is written and reviewed once
Identity (EP-M2): git diff --stat <T2> <T3> -- '*.snap' -> prints nothing
Reachability (EP-M3): gh api repos/leynos/mdtablefix/commits/<sha> --jq .sha -> echoes <sha>
```

Measurement commands for `EP-M4`, per arm, in a directory holding that arm's
checkout, after `cargo fetch --locked`:

```bash
cargo clean
/usr/bin/time -f '%e' cargo build --locked
cargo build --release --locked
stat -c '%s' target/release/mdtablefix target/release/libmdtablefix.rlib
```

On this host the timing is confounded by compile admission and the shared
cache, and `RUSTC_WRAPPER` must not be unset; that is why `OD-4` recommends a
hosted runner.

## Validation and acceptance

Task 2.2.2 is done when all of these hold:

- Upstream `make check-fmt`, `make lint`, `make test`, and `make verus` pass at
  `T2` and at `T3`, with no existing expectation edited.
- The focused continuation tests failed before the attributes were added and
  pass after; each negative control in `Verification plan` was observed to fail
  and was reverted.
- `git diff T2..T3` changes no test expectation, and the snapshot is
  byte-identical.
- The note passes `committed_state_name_notes_are_usable`, cites only full
  SHAs that `gh api` resolves, and answers every `Findings against` question.
- Statelet's gates pass and roadmap 2.2.2 is ticked.

Task 2.2.3 is done when all of these hold:

- Every measurement sample is in the note, with the A/A control and the
  environment.
- The new contract cases went red then green, the existing rejection tests
  still pass, and `make test` passes both with no gate decided and with `G1`
  decided.
- The owner's decision is recorded in the note and in the ADR 0003 register,
  and roadmap 2.2.3 is ticked in the same commit.

Quality criteria: tests as above; verification obligations discharged as
listed, none by proof; lint and type checks clean with no new `#[expect]`
unless recorded as a finding; no performance threshold beyond recording the
measurements; no security surface changes.

Human-only or host-only checks, kept separate from the ordinary gates: the
owner's readings and the `G1` decision (`OD-7`); the measurement run if `OD-4`
(b) is chosen; and publishing the 2.2.1 closure if `OD-5` (c) is chosen.

## Idempotence and recovery

Every Statelet step is a documentation or test edit and can be repeated or
reverted by commit. The scratch clone can be deleted and recreated at any time
before the push in `EP-M2`. The push is the one irreversible step: after it, a
mistake is corrected by a further commit, never by rewriting, and the note
cites whichever commit is then the tip. If hosted checks fail on the draft pull
request, the failure is recorded in the note as evidence and repaired by a
hygiene commit. If the owner chooses `Stop: E1 ship nothing`, no later task is
started and nothing already merged is removed.

## Artefacts and notes

Reconnaissance observations, obtained 2026-12-24 (UTC), not implementation
results:

```plaintext
$ git ls-remote git@github.com:leynos/statelet.git refs/heads/main
59645991115f70d5edf2704aafed196c3437befe	refs/heads/main
$ git -C mdtablefix rev-parse HEAD
ab54c6116d3e2b3f90fc6bb565b4323c1ff6046d
$ git -C mdtablefix merge-base HEAD spike-2-2-1
15463fbb283d633a98cde820497da8bb6fef7adb
$ wc -l src/wrap/continuation.rs src/wrap/continuation/span_state.rs
  302 src/wrap/continuation.rs
  200 src/wrap/continuation/span_state.rs
```

Probe transcripts, red and green evidence, negative-control transcripts, and
measurement samples are added here as the milestones run.

## Interfaces and dependencies

On the spike, at the end of `EP-M2`, these exist and nothing else public
changes:

```rust
impl statelet::StateName for ContinuationMode {
    fn state_name(&self) -> &'static str {
        match self {
            Self::Normalize => "Normalize",
            Self::TightCodeSpan => "TightCodeSpan",
            Self::VerbatimFlush => "VerbatimFlush",
        }
    }
}
```

and, private to `src/wrap/continuation/span_state.rs`, a projection of
`SpanStateUpdate` to a `&'static str` outcome label. Both helpers are local to
`mdtablefix`; neither is proposed for Statelet (design §12: "keep helper
functions local to `mdtablefix` unless they prove generally reusable"). Whether
the projection recurs in a second subject is an observation for the 2.2.3 note,
not a reason to extract it now.

The capture subscriber stays where 2.2.1 put it; it is test-only, local, and
not a shared utility (roadmap task 6.3.1 owns that extraction). The spike's
only new dependency is `statelet`, by Git revision, arriving with the
cherry-picked S3.

In Statelet, `tests/v0_1_exit_register_contract/decisions.rs` owns the
gate-decision register parser and the tick-decision rule. It is a private
test-support module of that one contract; the other contracts do not call it,
and it is not a general Markdown-table utility. The existing delimited-table
reading in `support.rs` is reused for the new register. Statelet gains no
dependency.

## Revision note

- 2026-12-24: initial draft. Reconciled the brief against the tree: task 2.2.1
  is delivered and excluded; its unpublished closure, the pending readings, ADR
  0010's prototype, the missing measurement protocol, and the exit-register
  contract's unticked-gate rule are each assigned to an owner decision or a
  milestone. A design review was applied before delivery; its changes are
  listed in the entry below.
