# 2.2.1 Annotate `mdtablefix` `ProcessBuffer` with the conventions-only baseline

This ExecPlan (execution plan) is a living document. The sections `Constraints`,
`Tolerances`, `Risks`, `Progress`, `Surprises & discoveries`, `Decision log`,
`Outcomes & retrospective`, `Conformance basis`, and `Verification plan` must
be kept up to date as work proceeds.

Status: DRAFT (design review in progress; awaiting owner approval and the owner
decisions listed under `Owner decisions and owner-only actions`)

Branch: `2-2-1-annotate-mdtablefix-processbuffer-with-conventions-only-baseline`

Roadmap item: `2.2.1` in `docs/roadmap.md` (the primary roadmap; the proposed
companion roadmap reuses the number for unrelated work, see issue 135).

## Purpose / big picture

Statelet is a small Rust crate that helps maintainers mark *transition
boundaries* — the functions where a handwritten state machine reads its current
state, receives an event, and decides what happens next — without taking over
their control flow. Today the crate publishes two things: the `StateName` trait
(`src/lib.rs`), which gives a state a stable `&'static str` label, and five
tracing field-name constants in `statelet::fields` (`src/fields.rs`):
`transition.name`, `transition.state.before`, `transition.event`,
`transition.outcome`, and `transition.error`. Using only those, plus local
helper functions and the ordinary `#[tracing::instrument(fields(...))]`
attribute from the `tracing` crate, is called the *conventions-only baseline*.

Roadmap task 2.2.1 applies that baseline to real code for the first time. The
subject is `ProcessBuffer`, the table-buffering state machine in the separate
repository `leynos/mdtablefix` (a Markdown table formatter). At
`mdtablefix@15463fbb283d633a98cde820497da8bb6fef7adb` it lives in
`src/process/buffer/mod.rs` (287 lines), tracks its state as a private
`in_table: bool`, and is driven by `walk_fences_and_tables` in
`src/process/pipeline.rs`. Its diagnostics are uneven: three ad hoc `debug!`
events, a silent `handle_fence_line`, and five silent return paths in
`handle_table_line`.

After this work a reader can observe three things. First, a commit on an
unmerged *spike branch* in `leynos/mdtablefix` in which `ProcessBuffer`'s state
is a named type implementing `StateName`, each of its three transition
boundaries carries one `#[tracing::instrument]` attribute with the documented
fields, and every branch decision is still ordinary Rust in the same function
bodies. Second, tests on that branch that capture the spans through the public
`mdtablefix::process` API and show state, event, and outcome for each boundary.
Third, a validation note in this repository,
`docs/validation-notes/2.2.1-mdtablefix-processbuffer.md`, which passes the
existing `tests/state_name_consumption_contract.rs` contract and records a
before/after reviewability comparison that roadmap task 2.2.3 can read.

The work is allowed to fail cleanly. If the honest observation is that the
conventions add little over a local `#[tracing::instrument]` annotation, or that
`ProcessBuffer` has no nameable state, the note records exactly that. A
blocked or unflattering note is a valid deliverable; a flattering note that the
code does not support is not.

Nothing in Statelet's public API changes. No `mdtablefix` release, and no merge
into `mdtablefix`'s `main`, is part of this task.

## Owner decisions and owner-only actions

Implementation must not start until the owner has answered `OD-1` to `OD-4`.
Each has a recommended default so approval can be a single sentence.

- `OD-1` Approve this plan. Expected result: the owner states approval; the
  implementer sets `Status: APPROVED` and records the date in `Progress`.
- `OD-2` Authorize outward-facing work in a second repository. The implementer
  needs to push one branch, `statelet-2-2-1-processbuffer-baseline`, to
  `leynos/mdtablefix` and open one draft pull request there titled
  `Spike (do not merge): Statelet conventions-only baseline on ProcessBuffer`.
  Recommended: authorize both. The draft pull request is what keeps the cited
  commit reachable (`refs/pull/<n>/head` survives branch deletion) and runs
  `mdtablefix`'s hosted CI as independent evidence. Alternative: branch only,
  in which case the owner must not delete the branch while the note is live
  evidence (until roadmap task 3.2.1 has read it).
- `OD-3` Choose the state subject (decision `D2`). Recommended: on the spike
  branch only, promote `in_table: bool` to a private two-variant enum
  `BufferMode { Text, Table }` as an isolated behaviour-preserving commit, then
  annotate. ADR 0004 names this exact enum as the form task 2.2.1's note would
  enumerate. Alternative: leave the boolean, annotate with fields only, and
  commit a note whose `state-display-name` status is `Not a named type`; that
  note blocks, contributes nothing to the verdict at task 3.2.1, and cannot use
  `StateName` at all, which the roadmap task asks for.
- `OD-4` Accept the deferral of build-time and artefact-size measurement
  (decision `D6`). Design §12 lists them among Phase 1 records, but no roadmap
  task in step 2.2 names them and no Phase 2 format exists. Recommended:
  measure once at task 2.2.3, when `ProcessBuffer` and continuation handling
  are both annotated. Alternative: the owner asks for an interim measurement
  here, which adds a milestone and must be planned before approval.

Actions only the owner can take, none of which block implementation:

- Decide whether any part of the spike is later proposed for merge into
  `mdtablefix`. This plan assumes not; the spike's Git dependency on an
  unpublished crate makes it unpublishable as written (see `AXIOM-4`).
- Judge reviewability. The note records mechanical proxies; whether a reviewer
  "can identify transition boundaries faster than before" is a human reading of
  the before/after diff. The exact action is in `EP-M3`.
- At roadmap task 3.2.1, judge whether the strings the note lists are the ones
  the annotated code returns. ADR 0004 reserves that judgement for the reviewer.

## Constraints

- Implementation begins only after `OD-1` to `OD-4` are answered. Planning may
  add only this file and its `docs/contents.md` index entry.
- `mdtablefix`'s `main` branch is never pushed to, and the spike branch is
  never merged, rebased after citation, or force-pushed after the note cites
  one of its commits. ADR 0004: "This record never instructs a Phase 2 engineer
  to land a refactor in a repository this roadmap does not own."
- Branch logic stays in ordinary Rust. No dispatcher, transition table, event
  enum introduced only for Statelet, or macro is added. The predicates and
  their order in `handle_table_line` are load-bearing (its own rustdoc says so)
  and must not be reordered, merged, or moved into another function.
- `mdtablefix`'s observable output is unchanged for every input: the same
  lines, in the same order, with the same table markers.
- Statelet's `src/`, `Cargo.toml`, `Cargo.lock`, `Makefile`, and tests are not
  modified. `StateName` derive support stays out (design §6.1 defers it), so the
  `StateName` implementation on the spike is handwritten.
- `docs/phase-2-validation-note-template.md` is not edited. The note register
  has exactly four rows in the template's order; a fifth row is rejected by the
  contract. Everything else the note records goes under its own second-level
  headings after the register.
- The bet table in `docs/design.md` §11.1 is bound byte-exactly by
  `tests/v0_1_exit_register_contract.rs`; do not add, remove, or re-pad a row.
  The roadmap title of task 2.2.1 is bound by ADR 0004 gate S1 and must keep
  the fragment ``Annotate `mdtablefix` `ProcessBuffer` `` exactly once.
- Accepted ADRs are not rewritten. ADR 0002's stale `mdtablefix` path
  (`src/process/buffer.rs`) and its derive-based illustration stay as written;
  the note cites the real path.
- Completed ExecPlans are historical and are not edited.
- Both repositories cap code files at 400 lines, require a `//!` module
  comment on every module including test modules, deny Clippy warnings, forbid
  `#[allow]`, and require diagnostic messages on assertions. `mdtablefix`
  additionally requires `test_macros::traced_test` wherever `tracing-test` is
  used; this plan does not use `tracing-test` (see `D5`).
- Dependencies authorized on the spike: one normal dependency,
  `statelet = { git = "https://github.com/leynos/statelet", rev = "<sha>" }`,
  pinned by full commit SHA. Nothing else. `tracing`, `rstest`, `rstest-bdd`,
  `insta`, `proptest`, `googletest`, and `pretty_assertions` are already
  declared by `mdtablefix`.
- No secrets, raw line content, or source text enters a span field. Field
  values are static string literals chosen by the application, recorded as
  strings, not `Debug` output (ADR 0008).
- Follow `~/.claude/CLAUDE.md` for GitHub access: standard `/usr/bin/gh` and
  SSH pushes, clean environment, never the Lody client.

## Tolerances (exception triggers)

ExecPlan files are excluded from every count below, including this file.

Budgets were set after surveying the code and the plan history recorded in
`Context and orientation`. Two repositories change, so each has its own base
and its own independent limits. All limits measure churn (additions plus
deletions), because the Statelet side is documentation where a rewrite is as
costly to review as an addition, and the spike must stay "small enough that a
maintainer would plausibly accept it" (design §12).

Classification is by purpose. Code: `*.rs` and `tests/features/*.feature`.
Configuration: `Cargo.toml`, `Cargo.lock`, and `*.snap` snapshot files.
Documentation: `docs/**` and `README.md`.

Statelet, measured against the approved-plan commit recorded in `Progress`:

```bash
git diff --numstat <approved-plan-sha> -- ':!docs/execplans'
git diff --name-only <approved-plan-sha> -- ':!docs/execplans' | wc -l
```

- Files: more than 6 non-ExecPlan files.
- Code: any change at all (limit zero).
- Configuration: any change at all (limit zero).
- Documentation: more than 320 changed lines. Estimate: note 110, design §12
  paragraph 25, developers' guide subsection 45, users' guide sentence 6,
  contents index 6, roadmap tick 2; total 194, with contingency for the
  observation prose, which is the least predictable part.

`mdtablefix` spike, measured against the pinned base commit recorded in
`Progress`:

```bash
git diff --numstat <mdtablefix-base-sha>..HEAD
git diff --name-only <mdtablefix-base-sha>..HEAD | wc -l
```

- Files: more than 12 files.
- Code: more than 650 changed lines. Estimate: `src/process/buffer/mod.rs` 95,
  `src/process/buffer/tests.rs` 50, capture helper 130, transition tests 150,
  property tests 110, feature file and bindings 80; total 615. The estimate
  already includes the split forced by the 400-line cap, the cause of the 2.1.2
  overrun.
- Configuration: more than 60 changed lines (manifest 3, lockfile about 10,
  one snapshot about 30).
- Documentation: any change at all (limit zero). The spike is not for merge,
  so `mdtablefix`'s guides must not describe it.
- The change to `src/process/buffer/mod.rs` alone: more than 120 changed
  lines. This is the diff a maintainer reads; exceeding it is itself evidence
  about boilerplate and must be recorded in the note before continuing.

Common triggers:

- Interface: any change to a public item of either crate.
- Dependencies: any dependency beyond the one authorized, or any new package
  in `mdtablefix`'s `Cargo.lock` other than `statelet`.
- Architecture: recording an outcome requires reordering, merging, or
  extracting the predicates of `handle_table_line`; or a test needs
  `ProcessBuffer` or `BufferMode` made more visible than `pub(super)`.
- Behaviour: any existing `mdtablefix` test, snapshot, or doctest needs an
  expectation changed, other than the mechanical `in_table` to `mode` edits in
  `src/process/buffer/tests.rs`.
- Iterations: a gate still fails after three fix attempts.
- Time: none is set; gates queue behind shared compiler admission.
- Ambiguity: the tracing facade behaves differently from an axiom in
  `Verification plan`.

Enforce each category independently. Spare capacity in one does not offset
another.

## Risks

- Risk: the note's `Enumerated` status describes a spike, not `mdtablefix`
  `main`, and is read at task 3.2.1 as if it described shipped code. Severity:
  high. Likelihood: medium. Mitigation: the note's `Observations` section
  states the base commit, that `main` still holds `in_table: bool`, and that
  the enum exists only on the cited spike commit.
- Risk: the cited commit becomes unreachable. Severity: high. Likelihood: low.
  Mitigation: `OD-2` draft pull request; full 40-character SHA; never
  force-push after citation; `EP-M3` re-checks reachability through the GitHub
  API.
- Risk: spans change the text of existing tracing snapshots, because
  `tracing-test` prints enclosing span context on each event line. Severity:
  medium. Likelihood: low; no existing snapshot captures a `ProcessBuffer`
  event. Mitigation: `EP-M0` records the baseline; any snapshot change trips
  the Behaviour tolerance.
- Risk: recording an outcome on every return path of `handle_table_line` (it
  has eight) spreads `record` calls through the body. Severity: medium.
  Likelihood: high. Mitigation: `D4` fixes one recording site per boundary; if
  that cannot be had without touching the predicates, stop, because that
  finding is the answer to "is a macro needed" and belongs in the note.
- Risk: instrumenting a per-line function costs time in production.
  Severity: low. Likelihood: medium. Mitigation: spans are created at `TRACE`
  level so a disabled callsite costs one cached interest check; no performance
  claim is made and none is needed for an unmerged spike. Measurement is
  deferred by `D6`.
- Risk: the Git dependency cannot be fetched in the agent environment because
  of the Lody credential helper. Severity: low. Likelihood: medium. Mitigation:
  run Cargo with `env GIT_CONFIG_COUNT=0`; `statelet` is a public repository.
- Risk: `mdtablefix`'s lints reject the instrumented functions (its Whitaker
  suite scores complexity; its Clippy configuration differs from Statelet's).
  Severity: medium. Likelihood: medium. Mitigation: fix at source; a lint
  expectation is a last resort that must be item-scoped, reasoned, and recorded
  in the note as a cost of the baseline.
- Risk: the reviewability comparison becomes advocacy. Severity: medium.
  Likelihood: medium. Mitigation: `Observations` reports counts produced by
  named commands, lists costs beside benefits, and leaves the judgement to the
  owner.
- Risk: `mdtablefix` `main` moves during implementation. Severity: low.
  Likelihood: high (Dependabot is active). Mitigation: pin the base once at
  `EP-M0`; do not rebase the spike; the note cites commits, not branches.

## Progress

- [x] (2026-12-11T01:42Z) Branch confirmed as
  `2-2-1-annotate-mdtablefix-processbuffer-with-conventions-only-baseline`,
  based on `origin/main` at `ea3fbbdfaac14f999d2f04a40af1da0c290ec898`; no
  remote branch of that name existed.
- [x] (2026-12-11T01:42Z) Reconnaissance complete: Statelet code surface, note
  contract, upstream `ProcessBuffer` at
  `mdtablefix@15463fbb283d633a98cde820497da8bb6fef7adb`, past plan budgets.
- [x] (2026-12-11T01:42Z) Initial draft written.
- [ ] Design review applied and plan published as a draft pull request.
- [ ] `OD-1` to `OD-4` answered by the owner.
- [ ] `EP-M0` Preflight: spike checkout, pinned base, baseline gates.
- [ ] `EP-M1` Spike commit S1: `BufferMode` promotion, behaviour preserved.
- [ ] `EP-M2` Spike commit S2: `StateName`, instrumentation, tests; pushed.
- [ ] `EP-M3` Statelet: validation note, documentation, gates, roadmap tick.

## Surprises & discoveries

- Observation: upstream `ProcessBuffer` moved. Statelet's ADR 0002 cites
  `src/process/buffer.rs` and ADR 0004's illustration cites `src/process.rs`;
  the live path is `src/process/buffer/mod.rs`. Evidence: the GitHub tree at
  `mdtablefix@15463fbb283d633a98cde820497da8bb6fef7adb`. Impact: the note cites
  the live path; the ADRs are historical and stay as written.
- Observation: the local Lody mirror of `mdtablefix` is three months stale
  (`f900447`, 2026-09-13). Evidence: `git log -1` in the mirror against the
  GitHub API. Impact: `EP-M0` clones from GitHub, not from the mirror.
- Observation: Statelet's manifest says `publish = false`, and crates.io
  refuses packages with dependencies outside crates.io. Evidence: `Cargo.toml`;
  the Cargo Book, "Specifying Dependencies". Impact: the spike can only live on
  an unmerged branch (`D1`).
- Observation: the note contract admits four fields, but ADR 0008 asks this
  note to record which field-name form `mdtablefix` used, and roadmap 2.2.1
  asks for a before/after comparison. Evidence: ADR 0008 "Outstanding
  decisions"; `tests/state_name_consumption_contract/parse.rs` bounds the
  register at the next second-level heading. Impact: both go in sections after
  the register (`D7`).
- Observation: a span with no event inside it is invisible to `tracing-test`,
  which `mdtablefix` uses for all tracing tests. Evidence: `tracing-test`
  captures formatted event lines. Impact: the spike needs its own small capture
  subscriber (`D5`), and its size is evidence for the note.
- Observation: no contract ties ticking roadmap 2.2.1 to a note existing.
  Evidence: a code-graph search of the test suite for roadmap-completion checks
  found them only in the macro-cost and exit-register contracts. Impact: the
  tick is guarded by this plan's `EP-M3` acceptance alone.

## Decision log

- D1. Decision: the annotation lives on an unmerged spike branch in
  `leynos/mdtablefix` that depends on Statelet through a Git dependency pinned
  by `rev`. Rationale: the task says "the real `mdtablefix` parser path", and
  the note's evidence shape is `<repo>@<sha>:<path>`. Vendoring `ProcessBuffer`
  into a Statelet `examples/` crate (design §4 permits it "if vendored
  locally") was rejected: the type depends on `mdtablefix`'s classifier, table
  reflow, and wrap modules, so a vendored copy would be a rewrite, and its
  evidence would cite Statelet, not `mdtablefix`. A path dependency was
  rejected as unreproducible. Copying the trait into `mdtablefix` was rejected
  because it would not exercise the crate. Date/Author: 2026-12-11, planning
  agent.
- D2. Decision (pending `OD-3`): promote `in_table: bool` to
  `BufferMode { Text, Table }` on the spike only, as a separate first commit,
  with a handwritten `StateName` implementation returning `"Text"` and
  `"Table"`. Rationale: `StateName` needs a named type; ADR 0004's illustration
  names this enum and these labels as the form the 2.2.1 note takes; separating
  the commit lets a reader see the promotion's cost apart from the
  annotation's. It is not a refactor landed upstream, so ADR 0004's prohibition
  holds. The strongest alternative, a blocked `Not a named type` note against
  untouched code, is honest but produces no `StateName` evidence and leaves
  task 3.2.1 with one fewer admissible note. Date/Author: 2026-12-11, planning
  agent.
- D3. Decision: annotate exactly three boundaries: `handle_table_line`,
  `handle_fence_line`, and `flush`. Rationale: these are the methods that read
  or write the mode. `new` constructs; `push_out` never touches the mode;
  `push_verbatim` and `finish` only delegate to `flush`, so a span on them
  would nest a second span around the same transition. Each exclusion is
  recorded in the note. Date/Author: 2026-12-11, planning agent.
- D4. Decision: each boundary records its outcome at exactly one site, by
  keeping the existing body as written and recording from its result. The
  outcome vocabulary is fixed before the tests are written and is bounded: at
  most four labels per boundary, lower-case `snake_case` static literals.
  Candidate vocabulary, to be confirmed in `EP-M2` and recorded here:
  `handle_table_line`: `opened`, `buffered`, `released`, `passed`;
  `handle_fence_line`: `emitted`, `declined`; `flush`: `empty`, `reflowed`,
  `rejected`, `verbatim`. Rationale: one site per boundary keeps the diff small
  and keeps field recording from drifting between return paths. If the body's
  result cannot distinguish the labels without touching the predicates, the
  Architecture tolerance fires; that outcome is evidence, not a defect to
  engineer around. Date/Author: 2026-12-11, planning agent.
- D5. Decision: the spike's tracing tests are integration tests in
  `mdtablefix`'s `tests/` directory, driving the public
  `mdtablefix::process::process_stream_opts`, with a small local capture
  subscriber built on `tracing::subscriber::with_default`. Rationale: the
  public API is the boundary that owns the promise; `tracing-test` cannot see
  spans that contain no event; Statelet's own capture subscriber is documented
  as local and not for import. The helper's line count is recorded in the note
  as the test cost of the baseline, which bears on RFC 0004 and roadmap task
  6.3.1. Date/Author: 2026-12-11, planning agent.
- D6. Decision (pending `OD-4`): build-time and artefact-size measurement is
  deferred to roadmap task 2.2.3. Rationale: neither 2.2.1 nor 2.2.2 names it;
  the only defined format is the Phase 4 macro-cost template, whose candidate
  identity requires a macro revision that does not exist; measuring half the
  baseline would mislead. Date/Author: 2026-12-11, planning agent.
- D7. Decision: the note carries three second-level sections after the
  register: `Observations`, `Reviewability comparison`, and `Field-name form`.
  Rationale: the register is bounded by the next second-level heading, so the
  sections are outside the contract and cannot break it, yet travel with the
  note that tasks 2.2.3 and 3.2 read. Date/Author: 2026-12-11, planning agent.
- D8. Decision: no Verus proof and no Kani harness; property tests carry the
  quantified obligations. See `Verification plan` for the reasoning and the
  condition under which this is revisited. Date/Author: 2026-12-11, planning
  agent.
- D9. Decision: the spike uses the braced constant form
  (`{statelet::fields::TRANSITION_NAME} = ...`) on all three boundaries, and
  the note shows one attribute rewritten in the dotted-literal form beside it.
  Rationale: with dotted literals the spike would not consume
  `statelet::fields` at all, so the constants are the form under test; the
  side-by-side answers ADR 0008's outstanding question. `mdtablefix`'s lock
  already resolves `tracing` 0.1.44 and `tracing-attributes` 0.1.31, which the
  braced form needs. Date/Author: 2026-12-11, planning agent.

## Outcomes & retrospective

Not started. At completion, compare the result with `Purpose`, record the final
measured churn in both repositories against `Tolerances`, and state which
register statuses the observation produced and why.

## Context and orientation

Two repositories are involved. Paths are relative to the repository named.

Statelet (`leynos/statelet`, this repository):

- `src/lib.rs` (80 lines): `pub trait StateName` with one required method,
  `fn state_name(&self) -> &'static str`.
- `src/fields.rs` (127 lines): the five `pub const` field names, and the
  compiled conventions-only example as a doctest.
- `docs/users-guide.md`, section "Conventions-only usage pattern": the
  walkthrough delivered by task 2.1.3. Read it before writing spike code.
- `docs/phase-2-validation-note-template.md`: the blank note form.
- `docs/validation-notes/README.md`: how to write a note. The directory holds
  no note yet.
- `tests/state_name_consumption_contract.rs` and its module directory: the
  contract. Its scenario `committed_state_name_notes_are_usable` scans
  `docs/validation-notes/` at test time and checks every file that carries the
  line `<!-- state-name-note -->`.
- `docs/adrs/adr-0004-define-the-statename-consumption-evidence.md`: the rule
  that reads notes; `docs/adrs/adr-0008-...md`: the field contract.

What the contract checks in a note, as read from the test sources: the header
row is exactly `| Field | Status | Evidence |`; exactly four data rows in the
order `state-display-name`, `identifier-need`, `metrics-cardinality`,
`tracing-use`; each status is one the ADR 0004 status register lists for that
field; no cell contains `TBD`; each evidence cell contains a backticked citation
`repo@revision:path` whose revision is 4 to 40 hexadecimal characters; an
`Enumerated` `state-display-name` cell reads citation, then the state in
backticks, then `returns` or `yields`, then each label in backticks; the
`identifier-need` cell names a consumer from the search set (subscriber,
tracing, metrics, recorder, model checker, documentation) or says none exist,
and its mention of a property (equality, stability, ordering, compact encoding)
agrees with its status. A literal `|` inside a cell breaks the row. The file
name, the first-level heading, and the `Roadmap task:` line are not checked by
code.

`mdtablefix` (`leynos/mdtablefix`, public, default branch `main`), at
`15463fbb283d633a98cde820497da8bb6fef7adb`:

- `src/process/buffer/mod.rs` (287 lines): `ProcessBuffer`, with fields `out`,
  `table_lines`, `buf`, `in_table`, `ellipsis`, `code_emphasis`, and methods
  `new`, `push_out`, `finish`, `flush`, `push_verbatim`, `handle_fence_line`,
  `handle_table_line`. All are `pub(super)`.
- `src/process/buffer/tests.rs` (323 lines): unit tests; 22 mentions of
  `in_table`, two fixtures that build the struct by literal.
- `src/process/pipeline.rs`: `walk_fences_and_tables`, the only production
  caller.
- `src/process/mod.rs`: public `process_stream_opts`, `process_stream_inner`,
  `process_stream`, `process_stream_no_wrap`, and `Options`.
- `Cargo.toml`: package `mdtablefix` 0.6.1, workspace with `test-macros`,
  toolchain `nightly-2026-11-13`; `tracing = "0.1"` is a normal dependency.
- `docs/adrs/0004-state-machine-abstractions.md` and
  `docs/developers-guide.md` §1: `mdtablefix`'s own decision to keep its state
  machines explicit, and its local pattern (event-shaped methods, small enums
  where a boolean hides intent, tracing at non-obvious branches). The spike is
  consistent with that pattern and does not change those documents.
- Gates: `make check-fmt`, `make lint`, `make test`. `make test` begins with
  `cargo fetch --locked`, so the lockfile must be committed with the manifest.
  `make verus` exists but covers the classifier, fence, and plan kernels, none
  of which the spike touches.

The Statelet `Makefile` also mentions `mdtablefix` 0.6.1. That is the formatter
binary used by `make fmt`; it is unrelated to the spike.

Budget history. Nine earlier plans were surveyed. Task 2.1.1 allowed 12 files
and 600 net lines and recorded no revision. Task 2.1.2 allowed 20 files and
1,300 net code lines and finished at 24 files and about 2,300; the causes it
records are a miscounted module list (missed scope), splits forced by the
400-line cap (repository constraint), and lint-driven refactors. Task 2.1.3 set
churn budgets of zero code, zero configuration, and 300 documentation lines
across five files and recorded no revision. Tasks 1.1.2 and 1.2.3 each needed
an owner-approved file-count increase of one or two files for documentation
sync. Two lessons shape this plan's budgets: count the files the 400-line cap
will force before estimating, and list every documentation sync target by name.
No earlier plan changed a second repository, so the spike's code budget has no
direct precedent; it is built bottom-up above.

Stale items reconciled against the tree, none of which this task repairs unless
stated:

- Roadmap 2.1.3, the only prerequisite, is ticked on `main` (pull request
  217). Its ExecPlan's status line still says delivery is pending; it is
  historical.
- ADR 0002 illustrates `#[derive(StateName)]`; derive is deferred, so the
  spike writes the implementation by hand.
- ADR 0001 is still `Proposed` although the design and terms of reference
  rely on it. Out of scope.
- Several documents write "ADR 003" or "ADR 004" for ADR 0003 and ADR 0004.
  Out of scope.
- `mdtablefix`'s own state-machine roadmap leaves its tasks 1.2.1 and 1.2.2
  unticked. The spike does not discharge them and must not tick them.
- Design §4 lists `statelet` as published; the manifest says otherwise and ADR
  0003 leaves publication open. Out of scope.

## Conformance basis

Upstream artefacts, all at Statelet commit
`ea3fbbdfaac14f999d2f04a40af1da0c290ec898`:

- `docs/roadmap.md` step 2.2, task 2.2.1.
- `docs/terms-of-reference.md` §§5 to 7.
- `docs/design.md` §§6.1, 9, 11.1, 11.2, 12, 13.6, 13.7.
- ADR 0002 (scope), ADR 0003 (exit register), ADR 0004 (note evidence), ADR
  0008 (field contract). ADR 0006 is `Proposed` and informs label style only.
- `docs/phase-2-validation-note-template.md` and
  `docs/validation-notes/README.md`.

Requirements derived for this plan:

- `REQ-real-path`: the annotation is applied to the real `ProcessBuffer`
  (roadmap 2.2.1; design §12).
- `REQ-conventions`: it uses `StateName`, the documented fields, local
  helpers, and plain `#[tracing::instrument(fields(...))]` (roadmap 2.2.1;
  design §11.2).
- `REQ-ordinary-rust`: branch logic remains ordinary Rust; no dispatcher or
  Statelet-only event enum (roadmap 2.2.1; design §12; terms of reference §7.1).
- `REQ-note`: a validation note in the ADR 0004 shape is committed with
  cited evidence (design §12; ADR 0004 gate S1).
- `REQ-compare`: the note lets a reader compare before and after
  reviewability (roadmap 2.2.1).
- `REQ-field-form`: the note records which field-name form was used (ADR
  0008, outstanding decisions).
- `REQ-not-owned`: no refactor lands in a repository this roadmap does not
  own (ADR 0004, admissibility).
- `REQ-bounded-values`: field values are low-cardinality strings without
  payloads (ADR 0008).

Trace links:

```plaintext
REQ-real-path      -> D1 -> EP-M0, EP-M2 -> mdtablefix@<sha>:src/process/buffer/mod.rs
REQ-conventions    -> D2, D3, D9 -> EP-M2 -> INV-fidelity, INV-presence tests
REQ-ordinary-rust  -> D4 -> EP-M1, EP-M2 -> INV-noninterference; diff review check
REQ-note           -> D7 -> EP-M3 -> committed_state_name_notes_are_usable
REQ-compare        -> D7 -> EP-M3 -> note section "Reviewability comparison"
REQ-field-form     -> D9 -> EP-M3 -> note section "Field-name form"
REQ-not-owned      -> D1 -> EP-M2 -> spike pull request is draft and unmerged
REQ-bounded-values -> D4 -> EP-M2 -> INV-vocabulary test
```

## Verification plan

### Abstract model

The model is written before the code so the annotation can be checked against
something other than itself.

A buffer has a mode `m` in `{Text, Table}`. Three boundaries observe it. Each
completed call to a boundary `b` produces one observation
`(name, before, event, outcome)` where `name` identifies `b`, `before` is the
label of the mode held when the call began, `event` is a fixed class for `b`,
and `outcome` is drawn from a finite set `O(b)`. Write `label` for the function
from modes to strings, and `next(b, before, outcome)` for the mode the buffer
holds after the call. `next` is a table over the finite set of observations and
is written in the test, independently of the production code, from the rustdoc
of each method.

### Invariants and lemmas

- `INV-label`: `label` is total and injective, with range
  `{"Text", "Table"}`. What must be shown: each variant returns its literal and
  the two differ.
- `INV-fidelity`: for every boundary call, `before` equals `label(m)` for the
  mode `m` held at entry, not the mode after the call.
- `INV-presence`: every completed boundary call yields a span that declares
  and carries `transition.name`, `transition.state.before`, `transition.event`,
  and `transition.outcome`, and does not declare `transition.error` (all three
  boundaries are infallible).
- `INV-vocabulary`: every recorded `outcome` is a member of `O(b)`, and every
  member of `O(b)` is reachable.
- `INV-chain`: in the observation sequence of one document, each
  observation's `before` equals `label(next(...))` of the previous observation,
  and the first is `"Text"`. This is the lemma that connects `INV-fidelity` to
  arbitrary inputs: a `before` recorded after mutation, or a mislabelled
  outcome, breaks the chain.
- `INV-noninterference`: for every input and every `Options` value used, the
  output of `process_stream_opts` is identical whether or not a subscriber is
  installed and whatever level it enables. Field expressions run only when the
  span is enabled, so this is where an annotation that mutates, panics, or
  reorders would show.
- `INV-preservation`: the spike's output equals the base commit's output for
  every input. What must be shown: the `BufferMode` promotion is a renaming
  under the bijection `false` to `Text`, `true` to `Table`.

### Axioms

- `AXIOM-1`: `#[tracing::instrument]` evaluates `fields(...)` expressions at the
  beginning of the function body, and accepts dotted names, braced constant
  names, and empty fields recorded later (tracing documentation for
  `attr.instrument`). Exercised by the `INV-fidelity` test.
- `AXIOM-2`: `Span::record` on an undeclared field drops the value silently
  (ADR 0008; Statelet's `AXIOM-undeclared-dropped` control). Exercised by the
  `INV-presence` negative control.
- `AXIOM-3`: `tracing::subscriber::with_default` scopes a subscriber to the
  current thread for the closure's duration, and callsite interest is rebuilt
  when the dispatcher changes. Exercised by every capture test; the helper calls
  `tracing::callsite::rebuild_interest_cache` as Statelet's does.
- `AXIOM-4`: crates.io refuses packages that depend on code outside crates.io
  (the Cargo Book). Not exercised; it is why the spike is unmergeable.
- `AXIOM-5`: `mdtablefix`'s existing suites are a faithful specification of its
  output. Not re-verified; `INV-preservation` leans on it.

### Methods, artefacts, and non-vacuity

All artefacts are on the `mdtablefix` spike branch unless stated.

`INV-label`: two `rstest` cases in `src/process/buffer/tests.rs`, asserting
each literal with `googletest` and that the two differ. A finite two-point
domain needs no property test. Negative control: swapping the two literals
fails both cases.

`INV-fidelity` and `INV-presence`: an `rstest` table in
`tests/process_buffer_transitions.rs` with one row per (prior mode, boundary,
input class), each asserting the full captured field set with
`pretty_assertions`, and asserting `transition.error` is not declared. Rows
must include, at minimum: a table row from `Text`; a pipe continuation from
`Table`; a blank line from `Table`; a block-prefixed pipe line from `Table`; an
indented pipe line from `Table`; a non-table line from `Text`; a fence marker
from each mode; a non-marker line offered to `handle_fence_line`; a flush of an
empty buffer; a flush of a valid table; a flush of an invalid table candidate.
Non-vacuity: each row first asserts that exactly the expected number of spans
was captured, so an absent span cannot satisfy an absence assertion. Negative
controls, run once and recorded in `Progress`, then reverted: move the `before`
expression after the mutation (expect the `Text`-to-`Table` row to fail);
delete one field declaration (expect `AXIOM-2`'s silent drop to fail the
presence row).

`INV-vocabulary`: one deterministic test walks a fixture document that reaches
every label in every `O(b)` and asserts the set of observed labels equals the
declared set, both directions. This is also the reachability witness for the
property tests below.

`INV-chain` and `INV-noninterference`: `proptest` properties in
`tests/process_buffer_transition_props.rs`. The generator builds documents of 0
to 24 lines from a weighted alphabet of line classes: table row, pipe-led
delimiter, bare delimiter, pipe continuation without a leading pipe, blank,
prose, fence marker, block-prefixed pipe line, quoted pipe line, indented pipe
line. Non-vacuity: no `prop_assume` filtering; the `INV-vocabulary` fixture is
expressed in the same alphabet, which shows every outcome is generable; a
seeded-fault run (record `before` after mutation) must make `INV-chain` fail
with a shrunk counter-example of at most three lines. Bound and gap: 24 lines
and one alphabet; inputs outside the alphabet (HTML tables, front matter) are
covered only by `AXIOM-5`.

`INV-preservation`: `mdtablefix`'s full existing suite passing at commit S1
with no expectation changed except the mechanical edits in
`src/process/buffer/tests.rs`. Evidence: `make test` exit status at the base
and at S1, and `git diff --stat <base>..S1` showing only the two buffer files.
Residual gap: this is sampled evidence resting on `AXIOM-5`; no differential
oracle against the base binary is built, because the promotion is a two-point
renaming the compiler checks exhaustively at each `match`.

Snapshot: one `insta` snapshot of the observation sequence for the
`INV-vocabulary` fixture, rendered one observation per line. The transition
trace is the multivariant output this work introduces, and the snapshot is the
artefact the note's diagnostics comparison points at. It contains only static
labels, so it needs no normalization.

End-to-end: no new test. The command-line interface gains no flag and its
output is unchanged; the existing `assert_cmd` and CLI snapshot suites are the
end-to-end regression and must pass unmodified.

Statelet side: the existing scenario `committed_state_name_notes_are_usable` is
the test. Red: commit the note form with its `TBD` cells and observe the
scenario fail naming `TBD`. Green: fill the cells. No new Rust is added to
Statelet.

### Formal verification decision

Verus is not warranted. The work introduces no contractual business logic and
no lemma over an unbounded domain that a pure kernel could carry: `label` is a
two-arm total match the compiler already checks; the quantified obligations
(`INV-chain`, `INV-noninterference`) are relations between a string-processing
pipeline and a tracing subscriber, neither of which Verus can model without
replacing them by trusted stubs, which would assume the property rather than
prove it. Kani is not warranted for the same reason in bounded form: the
pipeline is dominated by heap strings and vectors, the known solver cliff, and
the tracing macros expand to atomics and thread-local dispatch that Kani
sequentializes.

This is revisited if implementation extracts a pure decision function, for
example one mapping (mode, line class, flags) to an outcome. That domain is
finite and small, and a Kani harness over it would then be proportionate. The
Architecture tolerance already stops work before such an extraction, so the
revisit happens in the plan, not in the code. No `assume`, `admit`, or trusted
proof body is to be introduced under any circumstances, and no proof command is
a gate for this plan.

### Suggested behaviour-driven development (BDD) feature

Proposed path on the spike:
`tests/features/process_buffer_transitions.feature`, bound with `rstest-bdd` in
`tests/process_buffer_transitions_bdd.rs`. It serves `REQ-conventions` and
`REQ-ordinary-rust` and is delivered in `EP-M2`.

```gherkin
Feature: ProcessBuffer transition boundaries are observable
  Maintainers can see state, event, and outcome for each table-buffer
  transition without the formatter's output changing.

  Scenario: A table row opens a table run
    Given a capturing tracing subscriber
    When the document "| a | b |" then "|---|---|" then "| 1 | 2 |" is processed
    Then the first "handle_table_line" transition starts in state "Text"
    And its outcome is "opened"
    And the next "handle_table_line" transition starts in state "Table"

  Scenario: A blank line releases the table run
    Given a capturing tracing subscriber
    When a valid table followed by a blank line is processed
    Then a "flush" transition starting in state "Table" has outcome "reflowed"
    And the following "handle_table_line" transition starts in state "Text"

  Scenario: An invalid table candidate is rejected verbatim
    Given a capturing tracing subscriber
    When a lone pipe row followed by prose is processed
    Then a "flush" transition has outcome "rejected"
    And the processed output equals the input

  Scenario: No transition reports an error field
    Given a capturing tracing subscriber
    When any fixture document is processed
    Then no transition declares "transition.error"

  Scenario: Observation does not change the output
    Given a fixture document containing a table, a fence, and prose
    When it is processed with and without a capturing subscriber
    Then both outputs are identical
```

The outcome labels in the feature follow `D4` and change with it.

## Plan of work

### `EP-M0` Preflight (prototype; nothing pushed)

Assigned: `REQ-real-path`. Create a fresh clone of `leynos/mdtablefix` outside
`/tmp` (for example `~/spikes/mdtablefix-statelet-2-2-1`), record
`git rev-parse origin/main` as the pinned base in `Progress`, and create the
branch `statelet-2-2-1-processbuffer-baseline` from it. Run `mdtablefix`'s
three gates on the untouched base and keep the logs; these are the "before"
evidence and the baseline for the Behaviour tolerance. Record the Statelet
commit to pin (`git rev-parse origin/main` in this repository). Confirm with
`cargo tree -i tracing-attributes` that the resolved version is 0.1.31 or later.

End state: a clean spike checkout with green baseline logs. Decision gate: if
the base gates fail, stop and report; do not annotate a red tree. Recovery:
delete the clone. Conformance check: base SHA and Statelet SHA recorded.

### `EP-M1` Spike commit S1: promote the mode (refactor under green)

Assigned: `REQ-ordinary-rust`, `INV-preservation`. In
`src/process/buffer/mod.rs`, add a private documented enum `BufferMode` with
variants `Text` and `Table`, replace the field `in_table: bool` with
`mode: BufferMode`, and replace each read and write one for one. Do not touch a
predicate or its order. Update `src/process/buffer/tests.rs` mechanically. The
three existing `debug!` events keep their field name `in_table` and record a
boolean derived from the mode, so no event changes shape. No Statelet
dependency yet.

End state: `mdtablefix` gates green; diff confined to the two buffer files.
Acceptance: the commands in `Concrete steps`, plus
`git diff --name-only <base>..HEAD` listing exactly those two files. Recovery:
`git reset --hard <base>` on the unpushed branch.

### `EP-M2` Spike commit S2: conventions, tests, publication

Assigned: `REQ-conventions`, `REQ-bounded-values`, `REQ-not-owned`, `INV-label`
to `INV-noninterference`. Work test-first.

Red: add the capture helper, the `rstest` table, the vocabulary fixture and
snapshot, the property tests, and the feature file with its bindings. Run the
focused tests; they must fail because no span exists (for the capture tests,
"expected 1 span, captured 0"). Record the failing output in `Progress`.

Green: add the pinned `statelet` dependency to `Cargo.toml` and commit the
resulting `Cargo.lock`. Implement `StateName` for `BufferMode` by hand. Add one
`#[tracing::instrument(level = "trace", skip_all, fields(...))]` attribute to
each of the three boundaries, declaring `transition.name`,
`transition.state.before` from `self.mode.state_name()`, `transition.event`,
and an empty `transition.outcome`, in the braced constant form. Record the
outcome at one site per boundary (`D4`), using label-only local helpers kept in
`mdtablefix` (design §12: helpers stay local unless they prove reusable).
Confirm the vocabulary in `D4` and update this plan if it changed.

Refactor: only what the lints require. Run the negative controls from
`Verification plan`, record each failure message, and revert each.

Publish (requires `OD-2`): push the branch over SSH and open the draft pull
request with the body stating that it is evidence for Statelet roadmap 2.2.1,
must not be merged, and links to this plan.

End state: spike gates green locally; draft pull request open; hosted CI result
recorded (a hosted failure caused only by supply-chain policy on the Git
dependency is recorded, not worked around). Recovery: before publication, reset
the local branch; after publication, add commits, never rewrite. If the spike
is abandoned, close the pull request with a comment and commit no note.

### `EP-M3` Statelet: note, documentation, gates

Assigned: `REQ-note`, `REQ-compare`, `REQ-field-form`.

Red: create `docs/validation-notes/2.2.1-mdtablefix-processbuffer.md` by
copying the fenced block from the template verbatim, and run the focused
contract test; it must fail on `TBD`.

Green: fill the four rows from what the spike shows, citing
`mdtablefix@<full S2 sha>:src/process/buffer/mod.rs`. The statuses are
observations, not targets: this plan expects `Enumerated`, `Bounded`, and
`Full`, but if the code shows otherwise the note says so. For
`identifier-need`, walk the ADR 0004 search set against `mdtablefix` at the
cited commit (its tracing subscriber set-up, its `metrics` recorder, any model
checker, its generated documentation) and record what consumes the label and
whether any consumer needs equality, stability across releases, ordering, or
compact encoding. The spike's own tests compare labels as strings; say so
plainly and let the status follow.

Then write the three sections. `Observations`: the base commit, that `main`
holds a boolean, the boundaries annotated and those excluded with reasons, that
no fallible boundary exists in `ProcessBuffer`, and anything that surprised.
`Reviewability comparison`: for the base commit and the S2 commit, the output
of each command below, then costs and benefits in prose. `Field-name form`: the
form used, one attribute shown in both forms, and whether the braces hurt.

```bash
git -C <spike> diff --numstat <base>..<S2> -- src/process/buffer/mod.rs
git -C <spike> grep -c 'TRANSITION_NAME' <S2> -- src/process/buffer/mod.rs
git -C <spike> grep -c -E 'debug!|trace!' <base> -- src/process/buffer/mod.rs
git -C <spike> grep -c 'record(' <S2> -- src/process/buffer/mod.rs
wc -l <spike>/tests/process_buffer_transitions/capture.rs
```

Documentation in the same pull request: a paragraph in `docs/design.md` §12
recording `D1`, `D2`, and `D6`; a subsection "Validation spikes in external
repositories" in `docs/developers-guide.md` under "StateName consumption
contract" giving the procedure (pin both commits, unmerged branch, draft pull
request, full SHA, never rewrite after citation, clean Git environment for
Cargo); the last sentence of "Decide whether to go further" in
`docs/users-guide.md` changed to link the note; `docs/contents.md` indexing the
note. Then run the gates. Tick roadmap 2.2.1 by direct edit as the last commit,
only when everything above is green (`mapsplice replace` is known to fail on
this roadmap because later tasks require 2.1.3 and 2.2.1).

Owner action for `REQ-compare`: read
`https://github.com/leynos/mdtablefix/compare/<base>...<S2>` restricted to
`src/process/buffer/mod.rs`, and state in the Statelet pull request review
whether the transition boundaries are easier to find than at the base. Expected
result: a recorded yes or no; either is acceptable evidence.

End state: Statelet gates green, note committed, roadmap ticked. Recovery:
revert the Statelet commits; the spike is untouched by a revert. A committed
note is never deleted to make a suite pass.

## Concrete steps

Run from the repository named. Capture every gate with `tee` under
`set -o pipefail`, so the exit status is the gate's and not `tee`'s. In the
agent environment, delegate full gate runs to the `scrutineer` subagent and run
each repository's gates sequentially.

`mdtablefix` spike (`EP-M0` to `EP-M2`):

```bash
set -o pipefail
env GIT_CONFIG_COUNT=0 make check-fmt 2>&1 | tee /tmp/check-fmt-mdtablefix-statelet-2-2-1.out
env GIT_CONFIG_COUNT=0 make lint 2>&1 | tee /tmp/lint-mdtablefix-statelet-2-2-1.out
env GIT_CONFIG_COUNT=0 make test 2>&1 | tee /tmp/test-mdtablefix-statelet-2-2-1.out
```

Expected: each exits 0. Focused runs during red and green:

```bash
cargo test --all-features --test process_buffer_transitions
cargo test --all-features --test process_buffer_transition_props
cargo test --all-features --test process_buffer_transitions_bdd
cargo test --all-features --lib process::buffer
```

Expected at red: the three integration targets fail; the library tests pass.
Expected at green: all pass. Scope check before publication:

```bash
git diff --name-only <base>..HEAD | grep -E '^(verus/|docs/|src/classify)' ; test $? -eq 1
```

Expected: no output and exit 0, showing no proof source, guide, or classifier
kernel changed.

Statelet (`EP-M3`), with `<branch>` the current branch name:

```bash
set -o pipefail
cargo nextest run --all-features --test state_name_consumption_contract 2>&1 \
  | tee /tmp/note-contract-statelet-<branch>.out
make fmt 2>&1 | tee /tmp/fmt-statelet-<branch>.out
make check-fmt 2>&1 | tee /tmp/check-fmt-statelet-<branch>.out
make markdownlint 2>&1 | tee /tmp/markdownlint-statelet-<branch>.out
make nixie 2>&1 | tee /tmp/nixie-statelet-<branch>.out
make lint 2>&1 | tee /tmp/lint-statelet-<branch>.out
make test 2>&1 | tee /tmp/test-statelet-<branch>.out
```

Expected: the focused contract run fails at red with a message naming `TBD` and
passes at green; every `make` target exits 0. `make markdownlint` is the only
target that reaches the spelling gate; if it regenerates `typos.toml` for
reasons unrelated to this work, do not commit that churn here. After
`make fmt`, check `git diff --stat` for any file this plan does not name,
`docs/design.md` §11.1 above all.

Human-run reachability check, separate from the gates:

```bash
gh api repos/leynos/mdtablefix/commits/<S2 sha> --jq .sha
```

Expected: the same 40-character SHA. No proof or host-only command applies.

## Validation and acceptance

The task is done when all of the following hold:

- The spike pull request in `leynos/mdtablefix` is open as a draft, unmerged,
  and its head contains S1 and S2.
- On S2, `make check-fmt`, `make lint`, and `make test` exit 0, and the
  focused targets above pass; each negative control was observed to fail and
  was reverted.
- `git diff <base>..<S2> -- src/process/buffer/mod.rs` shows every predicate
  of `handle_table_line` unchanged and in the same order.
- In Statelet, `committed_state_name_notes_are_usable` failed on the unfilled
  note and passes on the filled one, and `make check-fmt`, `make lint`,
  `make test`, `make markdownlint`, and `make nixie` exit 0.
- The note cites a 40-character SHA that the GitHub API resolves, and its
  three prose sections are present.
- Both sets of tolerances were measured and recorded in
  `Outcomes & retrospective`.
- Roadmap 2.2.1 is ticked in the final commit, and not before.

## Idempotence and recovery

Every command above can be rerun. The spike clone can be deleted and recreated
from the pushed branch. Remove the clone's `target/` directory once the task is
complete; build output must never be written under `/tmp`. If a gate fails
after three attempts, stop and record the state in `Progress`.

## Out of scope

- Continuation handling (`src/wrap/continuation.rs` and its helpers): roadmap
  2.2.2.
- Choosing a Phase 2 exit, or comparing against a plain
  `#[tracing::instrument]` arm without Statelet: roadmap 2.2.3.
- Build-time and artefact-size measurement (`D6`).
- Any macro, derive, outcome type, recorder, or helper added to Statelet.
- Merging, releasing, or documenting anything in `mdtablefix`; ticking
  `mdtablefix` roadmap tasks.
- Repairing the stale items listed in `Context and orientation`.
- Promoting Statelet's test capture subscriber to a shared utility (roadmap
  6.3.1, RFC 0004).

## Required reading and skills

Documents: `docs/design.md`, `docs/users-guide.md`, `docs/developers-guide.md`,
`docs/rstest-bdd-users-guide.md`, `docs/rust-testing-with-rstest-fixtures.md`,
`docs/reliable-testing-in-rust-via-dependency-injection.md`,
`docs/rust-doctest-dry-guide.md`,
`docs/complexity-antipatterns-and-refactoring-strategies.md`, and in
`mdtablefix`: `AGENTS.md`, `docs/developers-guide.md` §1,
`docs/adrs/0004-state-machine-abstractions.md`.

Skills: `execplans`, `rust-router`, then `rust-state-machines` and
`rust-unit-testing`; `proptest` for the properties; `nextest`; `codegraph-mcp`
for navigation; `commit-message`; `pr-creation`; `en-gb-oxendict`. `kani` and
`verus` were loaded during planning and declined for the reasons in
`Verification plan`; reload them only if the revisit condition is met. During
planning, `leta` was not used: the request restricted code exploration to
`codegraph-mcp`.

## Interfaces and dependencies

Statelet: no interface changes. `mdtablefix` spike: no public interface
changes. Private additions in `src/process/buffer/mod.rs`:

```rust
/// Whether the pending buffer is ordinary text or a table candidate.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
enum BufferMode {
    Text,
    Table,
}

impl statelet::StateName for BufferMode {
    fn state_name(&self) -> &'static str { /* "Text" or "Table" */ }
}
```

The derive list is illustrative; derive only what the code uses. One new
dependency, `statelet`, pinned by `rev`. No compatibility layer is needed:
`ProcessBuffer` is private to `mdtablefix::process` and its one caller is
unchanged.

## Revision note

2026-12-11: initial draft. No earlier revision exists.
