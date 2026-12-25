# 2.2.1 Annotate `mdtablefix` `ProcessBuffer` with the conventions-only baseline

This ExecPlan (execution plan) is a living document. The sections `Constraints`,
`Tolerances`, `Risks`, `Progress`, `Surprises & discoveries`, `Decision log`,
`Outcomes & retrospective`, `Conformance basis`, and `Verification plan` must
be kept up to date as work proceeds.

Status: COMPLETE (2026-12-19); PR #229 was squash-merged as `7bf8f24` on
2026-12-12, and the follow-up closure on 2026-12-19 ticked `EP-M4` and roadmap
2.2.1 under `D13`. The spike is closed unmerged. The owner's readability
readings remain `PENDING` and are recorded as such; the owner directed both the
merge without them (`D12`) and this closure (`D13`). The plan was APPROVED on
2026-12-11: the owner approved it and answered `OD-1` to `OD-4` with their
recommended options: the three-commit spike (`OD-1`); all three outward actions
in `leynos/mdtablefix` (`OD-2`); the blocked note describing the base commit
(`OD-3` option (b)); and deferral of build-time and artefact-size measurement
to roadmap task 2.2.3 (`OD-4`).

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
events, a silent `handle_fence_line`, and five silent return paths among the
seven in `handle_table_line`.

After this work a reader can observe three things. First, an unmerged *spike
branch* in `leynos/mdtablefix` holding three small commits: one that gives the
buffer's state a named type, one that instruments its three transition
boundaries with plain `tracing` and no Statelet, and one that swaps in
`StateName` and the Statelet field constants. Every branch decision is still
ordinary Rust in the same functions. Second, tests on that branch that capture
the spans and show state, event, and outcome for each boundary. Third, a
validation note in this repository,
`docs/validation-notes/2.2.1-mdtablefix-processbuffer.md`, which passes the
existing `tests/state_name_consumption_contract.rs` contract and compares the
original code, the plain-`tracing` step, and the Statelet step, so roadmap task
2.2.3 can read the difference Statelet itself makes.

The work is allowed to fail cleanly, and the plan expects to learn something
unflattering. The second and third commits emit identical traces by
construction, because the field names are the same strings. Whatever Statelet
adds is therefore a property of the source, not of the diagnostics, and the
note must say how much that is. A blocked or unflattering note is a valid
deliverable; a flattering note the code does not support is not.

Nothing in Statelet's public API changes. No `mdtablefix` release is part of
this task, and nothing merges into `mdtablefix`'s `main` unless the owner
chooses option (a) of `OD-3`.

## Owner decisions and owner-only actions

Implementation must not start until the owner has answered `OD-1` to `OD-4`.
Each has a recommended default, so approval can be one sentence.

- `OD-1` Approve this plan, including the three-commit spike structure
  (decision `D3`). The middle commit builds the plain `#[tracing::instrument]`
  arm that roadmap 2.2.3 compares against; building it now costs little and
  stops the before/after comparison crediting Statelet with what plain
  `tracing` does. Expected result: the owner states approval; the implementer
  sets `Status: APPROVED` and records the date in `Progress`.
- `OD-2` Authorize outward-facing work in a second repository,
  `leynos/mdtablefix`: pushing one branch,
  `statelet-2-2-1-processbuffer-baseline`; opening one draft pull request titled
  `Spike (do not merge): Statelet conventions-only baseline on ProcessBuffer`;
  and, under option (b) of `OD-3`, opening one issue. Recommended: authorize
  all three. The pull request keeps the cited commit reachable
  (`refs/pull/<n>/head` survives closure and branch deletion) and runs hosted
  CI once as independent evidence; the implementer closes it, unmerged, as soon
  as that first run is recorded, so it does not stay open, go stale, or draw
  repeated bot reviews. Alternative: branch only, in which case the owner must
  keep the branch until roadmap task 3.2.1 has read the note.
- `OD-3` Choose what the note's register is allowed to claim (decision `D2`).
  ADR 0004 says a note written before the boolean's promotion to an enum
  *lands* "would find only the boolean and record `state-display-name` as
  `Not a named type`", and that the repair "belongs to the phase that owns the
  annotated code". An enum that exists only on a spike has not landed.
  - (b), recommended: the register describes `mdtablefix` as it is at the base
    commit. `state-display-name` is `Not a named type`; the note blocks,
    contributes nothing to the verdict at task 3.2.1, and links the upstream
    issue. The spike still exercises `StateName` on a spike-only enum and is
    reported in the note's prose sections for task 2.2.3. This needs no change
    to a repository this roadmap does not own.
  - (a): the owner, as `mdtablefix`'s maintainer, first lands the enum
    promotion (spike commit S1, which has no Statelet dependency) through
    `mdtablefix`'s own review, on its own merits. The spike is then rebuilt on
    the merged commit and the register may record `Enumerated`. Choose this
    only if the enum is wanted in `mdtablefix` for its own sake; adopting it
    solely to produce an admissible note is the design-by-evidence ADR 0004
    warns against.
  - (c): record `Enumerated` against the spike-only enum. This requires a
    dated amendment to ADR 0004 admitting spike-only types, which this plan
    does not recommend and does not include.
- `OD-4` Accept the deferral of build-time and artefact-size measurement to
  roadmap task 2.2.3 (decision `D7`). Design §12 lists both among Phase 1
  records, but no task in step 2.2 names them and the only defined format is
  the Phase 4 macro-cost template. If accepted, `EP-M4` adds an explicit
  measurement bullet to roadmap task 2.2.3 so the deferral cannot be lost.
  Alternative: the owner asks for the measurement here, which adds a milestone
  and must be planned before approval.

Actions only the owner can take, none of which block implementation:

- Judge reviewability and the field-name form. The note records mechanical
  measures; whether the annotated boundaries are easier to find, and whether
  the braced constant form hurts readability, are human readings. The exact
  action is in `EP-M4`.
- Decide whether any part of the spike is later proposed for merge into
  `mdtablefix`. The Statelet commit cannot merge as written (`AXIOM-4`).
- At roadmap task 3.2.1, judge the note under ADR 0004.

## Constraints

- Implementation begins only after `OD-1` to `OD-4` are answered. Planning may
  add only this file and its `docs/contents.md` index entry.
- `mdtablefix`'s `main` is never pushed to by this work. The spike branch is
  never merged, and never rebased, amended, or force-pushed once pushed. ADR
  0004: "This record never instructs a Phase 2 engineer to land a refactor in a
  repository this roadmap does not own."
- Branch logic stays in ordinary Rust, in the functions that hold it today.
  No dispatcher, transition table, wrapper function, inner function, closure
  wrapper, event enum introduced only for Statelet, or macro is added. The
  predicates of `handle_table_line` and their order are load-bearing (its
  rustdoc says so) and are not edited, reordered, merged, or moved. No
  function's signature or return type changes.
- `mdtablefix`'s observable output is unchanged for every input, and its
  three existing `debug!` events keep their messages and field names.
- Statelet's `src/`, `Cargo.toml`, `Cargo.lock`, `Makefile`, and tests are not
  modified. `StateName` derive support stays out (design §6.1 defers it), so
  the implementation on the spike is handwritten.
- `docs/phase-2-validation-note-template.md` is not edited. The note register
  has exactly four rows in the template's order. Everything else the note
  records goes under its own second-level headings after the register.
- The bet table in `docs/design.md` §11.1 is bound byte-exactly by
  `tests/v0_1_exit_register_contract.rs`; do not add, remove, or re-pad a row.
  The roadmap title of task 2.2.1 is bound by ADR 0004 gate S1 and must keep
  the fragment ``Annotate `mdtablefix` `ProcessBuffer` `` exactly once.
- Accepted ADRs are not rewritten, and completed ExecPlans are not edited.
  ADR 0002's stale `mdtablefix` path and derive-based illustration stay as
  written; the note cites the real path.
- Both repositories cap code files at 400 lines, require a `//!` module
  comment on every module including test modules, document private items, deny
  Clippy warnings, forbid `#[allow]`, and require diagnostic messages on
  assertions.
- Dependencies authorized on the spike, and only at commit S3 or the test
  commit that needs them: one normal dependency,
  `statelet = { git = "https://github.com/leynos/statelet", rev = "<sha>" }`,
  pinned by full commit SHA; and one dev-dependency, `tracing-core` with
  `default-features = false`, which the lockfile already resolves and which a
  capture subscriber needs to implement `Subscriber::current_span`. Nothing
  else.
- No secret, raw line content, or source text enters a span field. Field
  values are static string literals recorded as strings, not `Debug` output
  (ADR 0008).
- Follow `~/.claude/CLAUDE.md` for GitHub access: standard `/usr/bin/gh` and
  SSH pushes as `leynos`, clean environment, never the Lody client.

## Tolerances (exception triggers)

ExecPlan files are excluded from every count below, including this file.

Budgets were set after surveying the code and the plan history recorded in
`Context and orientation`. Two repositories change, so each has its own base
and its own independent limits. All limits measure churn (additions plus
deletions): the Statelet side is documentation, where a rewrite costs a
reviewer as much as an addition, and the spike must stay "small enough that a
maintainer would plausibly accept it" (design §12).

Classification is by purpose. Code: `*.rs`. Configuration: `Cargo.toml`,
`Cargo.lock`, and `*.snap` snapshot files. Documentation: `docs/**` and
`README.md`.

Statelet, measured against the approved-plan commit recorded in `Progress`:

```bash
git diff --numstat <approved-plan-sha> -- ':!docs/execplans'
git diff --name-only <approved-plan-sha> -- ':!docs/execplans' | wc -l
```

- Files: more than 9 non-ExecPlan files. Seven are named in `EP-M4`; earlier
  plans each needed one or two unplanned documentation-sync files.
- Code: any change at all (limit zero).
- Configuration: any change at all (limit zero).
- Documentation: more than 480 changed lines. Estimate: note 150, new ADR
  110, design §12 paragraph 15, developers' guide pointer 15, validation-notes
  README rule 20, contents index 8, roadmap 6; total 324.

`mdtablefix` spike, measured against the pinned base commit recorded in
`Progress`:

```bash
git diff --numstat <base>..<cited>
git diff --name-only <base>..<cited> | wc -l
```

- Files: more than 12 files. Nine are planned: the two buffer files, three
  new test-module files, one snapshot, the manifest, the lockfile, and room for
  one proptest regression file.
- Code: more than 1,000 changed lines. Estimate: `src/process/buffer/mod.rs`
  110, `src/process/buffer/tests.rs` 55, capture subscriber 260, transition
  table tests 190, property and snapshot tests 150; total 765. Statelet's own
  capture subscriber is 305 lines with the documentation both repositories
  require, which is why the helper is not estimated lower. The 2.1.2 plan
  overran its code budget by about 77 per cent; this limit carries about 30 per
  cent contingency over an estimate that already counts the files the 400-line
  cap forces.
- Configuration: more than 70 changed lines.
- Documentation: any change at all (limit zero). The spike is not for merge,
  so `mdtablefix`'s guides must not describe it.
- `src/process/buffer/mod.rs` alone: more than 140 changed lines. This is the
  diff a maintainer reads. Exceeding it is evidence about boilerplate and is
  recorded in the note before work continues.

Common triggers:

- Interface: any change to a public item of either crate, or any change to a
  signature in `ProcessBuffer`.
- Dependencies: anything beyond the two authorized, or any new package in
  `mdtablefix`'s `Cargo.lock` other than `statelet`.
- Architecture: recording an outcome needs anything the Constraints forbid;
  or a test needs an item made more visible than `pub(super)`.
- Behaviour: any existing `mdtablefix` test, snapshot, doctest, or contract
  test needs an expectation changed, other than the mechanical `in_table` to
  `mode` edits in `src/process/buffer/tests.rs`. A manifest-reading contract
  test rejecting the Git dependency is the anticipated case: stop, do not edit
  the contract test, and report it to the owner as a finding about adopting an
  unpublished Statelet.
- Iterations: a gate still fails after three fix attempts.
- Time: none is set; gates queue behind shared compiler admission.
- Ambiguity: the tracing facade behaves differently from an axiom in
  `Verification plan`.

Enforce each category independently. Spare capacity in one does not offset
another.

## Risks

- Risk: the note is read at task 3.2.1 as describing shipped `mdtablefix`
  code when it describes a spike. Severity: high. Likelihood: medium.
  Mitigation: `OD-3`; the note's first-level heading carries "(unmerged
  spike)"; any evidence cell citing a spike commit says "unmerged spike" in the
  cell itself.
- Risk: the comparison becomes advocacy. Severity: high. Likelihood: medium.
  Mitigation: the three-commit structure isolates Statelet's own delta; the
  measures and questions are fixed in this plan before any code exists; the
  note has a mandatory `Findings against` section.
- Risk: the cited commit becomes unreachable. Severity: high. Likelihood: low.
  Mitigation: the `OD-2` pull request; full 40-character SHAs; no rewriting
  after push; `EP-M4` re-checks reachability through the GitHub API.
- Risk: recording at each return path spreads `record` calls through the
  bodies (thirteen sites, see `D4`) and they drift. Severity: medium.
  Likelihood: high. Mitigation: none is wanted. The spread is the baseline's
  real cost and the main input to the macro question; the tests pin each site
  and the note counts them.
- Risk: new spans change the text of existing `tracing-test` assertions,
  because its formatter prefixes enclosing spans to each event line. Severity:
  medium. Likelihood: low. Mitigation: `EP-M0` searches for tests that read
  `ProcessBuffer` events; a changed expectation trips the Behaviour tolerance.
- Risk: `mdtablefix` processes on other threads, so a thread-scoped capture
  subscriber misses spans. Severity: medium. Likelihood: low. Mitigation:
  `EP-M0` searches the `process_stream_opts` call path for `rayon` use; if
  present, the tests drive `walk_fences_and_tables` directly.
- Risk: a nested span declares the same field names as its parent, so a
  subscriber that filters the inner callsite sees the inner `record` land on
  the outer span (`src/fields.rs` documents this). Severity: low. Likelihood:
  medium. Mitigation: record it in the note as a cost of the baseline.
- Risk: instrumenting a per-line function costs time. A late
  `Span::current().record` reaches the thread-local dispatcher on every call
  even when no subscriber is interested. Severity: low for an unmerged spike.
  Likelihood: high. Mitigation: no performance claim is made; measurement is
  deferred by `D7`; the note states the mechanism as a cost.
- Risk: the Git dependency cannot be fetched because of the Lody credential
  helper. Severity: low. Likelihood: medium. Mitigation: prefix every Cargo and
  Make command with `env GIT_CONFIG_COUNT=0`; `statelet` is public.
- Risk: `mdtablefix`'s lints reject the instrumented functions. Severity:
  medium. Likelihood: medium. Mitigation: fix at source; an item-scoped,
  reasoned `#[expect]` is a last resort and is counted in the note.
- Risk: hosted CI on the spike pull request fails for reasons unrelated to
  the change (operating-system matrix, coverage upload, CodeScene), or bots
  review it. Severity: low. Likelihood: high. Mitigation: record the first
  run's result per job and act on none of it; do not reply to bot comments; do
  not merge `main` into the branch; close the pull request after recording.
- Risk: `mdtablefix` `main` moves during implementation. Severity: low.
  Likelihood: high. Mitigation: pin the base once at `EP-M0`; the note cites
  commits, not branches.

## Progress

- [x] (2026-12-11T01:42Z) Branch confirmed as
  `2-2-1-annotate-mdtablefix-processbuffer-with-conventions-only-baseline`,
  based on `origin/main` at `ea3fbbdfaac14f999d2f04a40af1da0c290ec898`; no
  remote branch of that name existed.
- [x] (2026-12-11T01:42Z) Reconnaissance complete: Statelet code surface, note
  contract, upstream `ProcessBuffer` at
  `mdtablefix@15463fbb283d633a98cde820497da8bb6fef7adb`, past plan budgets.
- [x] (2026-12-11T01:49Z) Initial draft committed; Markdown gates green.
- [x] (2026-12-11T01:56Z) Design review by three expert reviewers applied;
  see `Revision note`.
- [x] (2026-12-11) `OD-1` to `OD-4` answered by the owner: approve the
  three-commit spike (`OD-1`); authorize one branch, one draft pull request,
  and one issue in `leynos/mdtablefix` (`OD-2`); note register describes the
  base commit and blocks on `state-display-name: Not a named type` (`OD-3`
  option (b)); defer build-time and artefact-size measurement to task 2.2.3
  (`OD-4`). Plan marked `APPROVED` against the current revision.
- [x] `EP-M0` Preflight: host tools, spike clone, pinned base, baseline gates.
  - [x] (2026-12-11) Host tools present (`whitaker`, `yamllint`, `actionlint`,
    `rg`, `uv`, `mold`, `cargo`); 322 GB free on the filesystem holding
    `$HOME` and `/tmp`; SSH authenticates as `leynos`.
  - [x] (2026-12-11) Spike clone created at
    `~/spikes/mdtablefix-statelet-2-2-1`; branch
    `statelet-2-2-1-processbuffer-baseline` cut from `origin/main` at base
    `15463fbb283d633a98cde820497da8bb6fef7adb`; Statelet pin recorded as
    `ea3fbbdfaac14f999d2f04a40af1da0c290ec898`.
  - [x] (2026-12-11) Preflight answers: `tracing-attributes` resolves to
    0.1.31; no `rayon` or `par_iter` under `src/process`, `src/table.rs`, or
    `src/reflow.rs`; no test or snapshot reads a `ProcessBuffer` event; no
    manifest-reading test rejects a Git dependency; the binary exposes no
    span-printing switch, so `D6`'s revisit condition does not fire.
  - [x] (2026-12-12T00:03Z) Untouched-base `make check-fmt` exited 0; log
    `/tmp/base-check-fmt-mdtablefix-statelet-2-2-1.out`.
  - [x] (2026-12-12T00:23Z) Untouched-base `make lint` exited 0
    (`GATE_EXIT=0`); log `/tmp/base-lint-mdtablefix-statelet-2-2-1.out`. The
    Clippy stage finished in 39m 34s and the Whitaker Dylint build in 36m 35s,
    almost all of it queued behind shared compiler admission.
  - [x] (2026-12-12T00:51Z) Untouched-base `make test` exited 0
    (`GATE_EXIT=0`); log
    `/tmp/base-test-mdtablefix-statelet-2-2-1.out`. Delegated to a fresh
    scrutineer after the original gate-runner's session ended while `make lint`
    was still running; the orphaned lint process finished successfully and was
    not duplicated. The base build spent most of its time queued; the eleven
    trybuild fixtures alone took about twenty minutes.
- [x] `EP-M1` Spike commit S1: `BufferMode` promotion, behaviour preserved.
  - [x] (2026-12-12T01:10Z) S1 committed as `a16f04b`; only
    `src/process/buffer/mod.rs` and `src/process/buffer/tests.rs` changed,
    and `cargo check --lib` passed.
  - [x] (2026-12-12T02:03Z) S1 gates green: `make check-fmt`, `make lint`,
    and `make test` each exited 0; logs `/tmp/s1-*-mdtablefix-statelet-2-2-1.out`.
    The test gate took about 32 minutes, most of it the rebuilt trybuild
    fixtures.
- [x] `EP-M2` Spike commit S2: plain `tracing` instrumentation and tests.
  - [x] (2026-12-12T02:14Z) Red observed: with the tests and `label` present
    but no instrumentation, 30 buffer tests pass and 17 transition tests fail,
    each with "captured no boundary span"; log
    `/tmp/red-s2-mdtablefix-statelet-2-2-1.out` (`RED_EXIT=101`).
  - [x] (2026-12-12T02:16Z) Green: the three attributes and thirteen `record`
    lines make 47 focused tests pass; the snapshot is committed. Log
    `/tmp/green6.out` and the four earlier green logs.
  - [x] (2026-12-12T02:20Z) Negative control 1 (state-before declared empty
    and recorded after the mode assignment): the text-to-table row fails with
    `Some("Table")` where `Text` is required, and `INV-chain` fails with a
    shrunk one-line counter-example, `["| a | b |"]`; logs
    `/tmp/control1-table-mdtablefix-statelet-2-2-1.out` and
    `/tmp/control1-chain-mdtablefix-statelet-2-2-1.out`. Reverted.
  - [x] (2026-12-12T02:22Z) Negative control 2 (delete the `released_blank`
    `record`): the row fails with `None` instead of `released_blank`; log
    `/tmp/control2-mdtablefix-statelet-2-2-1.out`. Reverted.
  - [x] (2026-12-12T02:24Z) Negative control 3 (delete the `outcome`
    declaration, keep its `record`): the row fails with `None` for
    `transition.outcome`, showing the silent drop (`AXIOM-2`); log
    `/tmp/control3b-mdtablefix-statelet-2-2-1.out`. Reverted.
  - [x] (2026-12-12T02:30Z) A parallel-suite race made `INV-chain` fail
    intermittently: a thread-local capture shares the process-wide callsite
    interest cache with `tracing-test` tests, so a concurrent cache rebuild
    could hide a span. Fixed by installing `tracing-test`'s global subscriber
    once in the capture helper; five consecutive focused runs then passed.
  - [x] (2026-12-12T02:36Z) S2 committed as `596a0dc`, amended after Clippy
    found `match_same_arms` and a redundant closure in the property helper.
    The commit is 1,009 changed code lines, above the 1,000-line spike code
    budget; the overrun is recorded in the note's `Comparison` as evidence of
    the baseline's boilerplate, not concealed.
  - [x] (2026-12-12T03:17Z) S2 gates green: `make check-fmt`, `make lint`, and
    `make test` each exited 0; logs `/tmp/s2b-*-mdtablefix-statelet-2-2-1.out`.
    The test gate ran 72 suites with 3,273 passing and 0 failing.
- [x] `EP-M3` Spike commit S3: Statelet conventions; branch published.
  - [x] (2026-12-12T03:27Z) S3 applied: the handwritten `StateName`
    implementation, the braced `statelet::fields` constants in the three
    attributes and thirteen records, and the pinned Git dependency. The
    focused suite passes 47 tests and the snapshot is byte-identical; log
    `/tmp/green-s3-mdtablefix-statelet-2-2-1.out`. Focused Clippy passed.
  - [x] (2026-12-12T03:36Z) S3 committed as `134e9ad`. Measured churn:
    `src/process/buffer/mod.rs` +28/-28 (56), whole tree +41/-31 (72), four
    files. Totals against the plan's budgets: 1,021 changed code lines against
    1,000, and 80 configuration lines against 70, both recorded in the note's
    `Comparison`.
  - [x] (2026-12-12T03:39Z) S3 `make check-fmt` and `make lint` exited 0;
    logs `/tmp/s3-check-fmt-...out` and `/tmp/s3-lint-...out`.
  - [x] (2026-12-12T03:58Z) S3 `make test` exited 0; log
    `/tmp/s3-test-mdtablefix-statelet-2-2-1.out`.
  - [x] (2026-12-12T04:09Z) Milestone CodeRabbit CLI review completed on
    `base..S3` with three findings. The eleven changed assertions in `tests.rs`
    genuinely lack the required diagnostics. The `drop` call on the `Copy`
    boolean returned by `handle_fence_line` did not reproduce the claimed
    warning in the bare tail arm on the pinned nightly, but the trivial
    `let _ =` form was adopted anyway. The third, that the Git-only `statelet`
    dependency blocks crates.io publication, is the intended unmerged-spike
    design (`D1`, `OD-3(b)`, ADR 0009) and is declined with that ground.
  - [x] (2026-12-12T04:14Z) Hygiene commit S4 `d921e8c` adds the assertion
    messages and replaces the `Copy`-type `drop`; the three comparison commits
    are unchanged and the focused suite still passes 47 tests. S4 is the cited
    tip, and its three gates are green (`GATE_EXIT=0`); logs
    `/tmp/s4-*-mdtablefix-statelet-2-2-1.out`. A fresh milestone review over
    `base..S4` completed with zero findings.
  - [x] (2026-12-12T05:26Z) The spike branch was pushed at `d921e8c`; draft
    [PR #771](https://github.com/leynos/mdtablefix/pull/771) was opened and its
    first hosted CI run was green: `build-test`, Verus `verify`, the seven CI
    matrix jobs, and CodeScene all succeeded. The non-check
    `dependabot-automerge` run ended `startup_failure` with zero jobs and no
    logs. The draft was closed unmerged at 2026-12-12T05:26:15Z, and upstream
    issue [#772](https://github.com/leynos/mdtablefix/issues/772) records the
    unnamed state.
- [x] `EP-M4` Statelet: validation note, ADR, documentation, roadmap tick.
  - [x] (2026-12-12T05:40Z) The note was created with `TBD` cells and
    `committed_state_name_notes_are_usable` failed naming `TBD`; the filled
    note passes 110/110 contract tests. Logs
    `/tmp/note-contract-red-statelet-2-2-1.out` and
    `/tmp/note-contract-green-statelet-2-2-1.out`.
  - [x] (2026-12-12T06:40Z) Full Statelet gates green at `748ecfc`:
    `make check-fmt`, `make lint`, `make test`, `make markdownlint`, and
    `make nixie` each ended `GATE_EXIT=0`; logs
    `/tmp/final-*-statelet-2-2-1.out`.
  - [x] (2026-12-12T08:20Z) Prerequisite PR #232 (`serde_json` 1.0.157) merged
    to `main` as `1b0f596fbba26f03a15b158c1244de5772cb40fb`. The branch was
    rebased with `git rebase --onto origin/main efb132d`; the replayed tree is
    identical to the pre-rebase head `f67e32f` (empty `git diff`). Rebased head
    `7b7b4562bd54f59c3d051beaff8c5d3e99cd6920` was force-pushed with lease, the
    tracking ref refreshed, and PR #229 retargeted to `main`. Hosted CI is
    green on that head: `build-test` run 48949347639 (6m24s), `act-validation`
    run 48949347637 (2m16s), CodeScene, and Gecko. All five local gates exited
    0 on `7b7b456`: `make check-fmt`, `make lint`, `make test` (440 nextest,
    3 doctests, workflow contracts, topology command, and 18 feature-matrix
    cases), `make markdownlint`, and `make nixie`; logs
    `/tmp/final2-*-statelet-2-2-1.out`.
  - [x] (2026-12-12T09:00Z) The owner (Payton) authorized a narrow, optional
    `#[statelet::transition]` proc-macro prototype from this task's evidence:
    43 annotation and recording lines across three methods, 13 manual outcome
    sites, and a constants-only variant that changed neither the burden nor the
    trace. ADR 0010 records the decision and its limits. The authorization
    ticks no roadmap task, does not approve publishing or merging the spike,
    does not satisfy a release gate, and does not supply the pending
    readability readings. The prototype is authorized but not started here.
  - [x] (2026-12-12T11:15Z) The ExecPlan completeness assessment (comment
    7650404348) returned not clear with three findings: the no-subscriber
    property relied on the global capture subscriber; the note omitted the
    S2..S4 comparison and trace/end-of-input evidence; and ADR 0009's
    dependency rule said "final spike commit" while S3 introduces the
    dependency and S4 retains it. Repairs: a local `Dispatch::none()` control
    passed and was reverted (spike unchanged at `d921e8c`); the note gained the
    S2..S4 row and snapshot trace lines; ADR 0009 gained a dated addendum.
    Reassessment requested.
  - [x] (2026-12-12T11:55Z) The reassessment (comment 7651011934) addressed
    the no-subscriber and ADR 0009 findings, but held the trace-evidence
    finding open: the rejected `flush` example omitted its snapshot
    indentation and parent, and the `before=Text outcome=empty` line alone did
    not show an end-of-input table closure. The note now shows the indented
    `released_blank` parent pairs and an EOF table-closure line from a local
    probe (`flush` with `before=Table outcome=reflowed`), and states the
    snapshot line's limit. Second reassessment requested.
  - [x] (2026-12-12T13:40Z) The final whole-plan assessment (comment
    7652347766) found the churn figure stale (712 lines, not 638; 232 over the
    budget, and 520 even without ADR 0010) and the label-swap negative control
    unrecorded. Updated the retrospective and ran the control: both
    `mode_label_is_the_variant_name` cases fail with `Actual: "Table", which
    isn't equal to "Text"` and the converse, `mode_labels_differ` still passes,
    the patch is reverted, and the spike remains at `d921e8c`; log
    `/tmp/control4-label-swap-mdtablefix-statelet-2-2-1.out`. Final
    reassessment requested.
  - [x] (2026-12-19T01:39Z) The owner's two readings were not supplied before
    the merge; `D12` recorded the merge with the tick deferred. A subsequent
    owner direction directed this follow-up, on branch
    `2-2-1-mark-execplan-and-roadmap-complete` cut from `origin/main` at
    `7bf8f2429829828c12788ceb4900e7862bb816da`, to mark this ExecPlan complete
    and tick roadmap 2.2.1. `D13` records that closure. The note keeps
    `Owner's reading: PENDING`; the readings remain an open owner action and
    are not claimed as supplied.

## Surprises & discoveries

- Observation: upstream `ProcessBuffer` moved. Statelet's ADR 0002 cites
  `src/process/buffer.rs` and ADR 0004's illustration cites `src/process.rs`;
  the live path is `src/process/buffer/mod.rs`. Evidence: the GitHub tree at
  the pinned commit. Impact: the note cites the live path; the ADRs are
  historical and stay as written.
- Observation: ADR 0002 says `mdtablefix`'s roadmap "already proposes
  promoting that boolean to a small enum". It does not. Its task 1.2.1 covers
  "boolean transition parameters or return values" with "more than two
  meaningful outcomes"; `in_table` is a two-valued field. Evidence: `mdtablefix`
  `docs/state-machine-abstractions-roadmap.md` at the pinned commit. Impact:
  on the evidence available, `BufferMode` would exist for Statelet's sake,
  which is why `OD-3` recommends option (b) and why the note counts commit S1
  as an adoption cost.
- Observation: the local Lody mirror of `mdtablefix` is three months stale.
  Evidence: `f900447` (2026-09-13) against the GitHub API. Impact: `EP-M0`
  clones from GitHub.
- Observation: Statelet's manifest says `publish = false`, and crates.io
  refuses packages with dependencies outside crates.io. Evidence: `Cargo.toml`;
  the Cargo Book, "Specifying Dependencies". Impact: the Statelet commit can
  only live on an unmerged branch (`D1`).
- Observation: the note contract admits four fields, but ADR 0008 asks this
  note to record the field-name form and the roadmap asks for a comparison.
  Evidence: ADR 0008 "Outstanding decisions"; the contract bounds the register
  at the next second-level heading. Impact: both go in sections after the
  register (`D8`).
- Observation: `tracing-test`, which `mdtablefix` uses for every tracing
  test, cannot see a span that contains no event. Evidence: it captures
  formatted event lines. Impact: the spike needs its own capture subscriber
  (`D5`), and its size is evidence for the note.
- Observation: `flush`'s branch for a non-empty buffer outside table mode
  cannot be reached through the driver: lines enter `buf` only while the mode
  is, or becomes, table mode. Evidence: the two `buf.push` sites in
  `src/process/buffer/mod.rs`; found by design review. Impact: the tests that
  cover that branch must set fields directly, so they live inside the crate
  (`D5`); the correlated-state finding goes in the note.
- Observation: no contract ties ticking roadmap 2.2.1 to a note existing.
  Evidence: a code-graph search of the test suite for roadmap-completion checks
  found them only in the macro-cost and exit-register contracts. Impact: the
  tick is guarded by `EP-M4`'s acceptance alone.
- Observation: `make spelling` did not read this file while it was untracked
  and failed once it was staged. Evidence: two runs either side of `git add`.
  Impact: stage new documents before trusting the Markdown gates.
- Observation: the gate-runner's session ended while its foreground
  `make lint` child was still queued, and the child survived and finished with
  `GATE_EXIT=0`. Evidence: the log's final marker arrived after the session
  ended. Impact: resume from the log's `GATE_EXIT` marker rather than rerunning
  an orphaned gate; only the remaining gate needs a new owner.
- Observation: `tracing::subscriber::with_default` is thread-local, but the
  callsite interest cache is process-wide. A parallel `tracing-test` rebuild
  could hide one of the capture's spans and make `INV-chain` fail on a valid
  input. Evidence: the property passed alone and failed in the full suite with
  a shrunk input that replayed cleanly; five runs passed after installing
  `tracing-test`'s global subscriber once in the capture helper. Impact: the
  spike's tests depend on a process-global interest guard, another cost of the
  baseline worth reporting.
- Observation: S2 alone changed 1,011 code lines, above the whole-spike
  1,000-line code budget. The capture subscriber and the exhaustive field table
  are larger than estimated; the module docs the two repositories require are a
  material part of that. Impact: the overrun is recorded in the note's
  `Comparison` as evidence of the baseline's cost, and the plan does not hide
  it by trimming the tests it promised.

## Decision log

- D1. Decision: the annotation lives on an unmerged spike branch in
  `leynos/mdtablefix`; its last commit depends on Statelet through a Git
  dependency pinned by `rev`. Rationale: the task says "the real `mdtablefix`
  parser path", and the note's evidence shape is `<repo>@<sha>:<path>`.
  Vendoring `ProcessBuffer` into a Statelet `examples/` crate (design §4
  permits it "if vendored locally") was rejected: the type depends on
  `mdtablefix`'s classifier, table reflow, and wrap modules, so a copy would be
  a rewrite whose evidence cites Statelet. A path dependency was rejected as
  unreproducible. Copying the trait into `mdtablefix` was rejected because it
  would not exercise the crate. The decision sets a precedent for tasks 2.2.2,
  3.1.2, and 4.2.1, so `EP-M4` records it as an ADR. Date/Author: 2026-12-11,
  planning agent.
- D2. Decision (resolved by `OD-3` option (b), 2026-12-11): the spike promotes
  `in_table: bool` to a private enum `BufferMode { Text, Table }` so the
  conventions can be exercised, but the note's register describes the base
  commit, records `Not a named type`, and blocks. Rationale: `StateName` needs
  a named type, so the spike needs the enum to test the conventions at all. ADR
  0004 reads a note against what has landed; an enum that lives only on a spike
  has not. The first draft of this plan recorded `Enumerated` against the spike
  and argued that this yields one more admissible note; review rejected that as
  choosing the design by the evidence it yields. Date/Author: 2026-12-11,
  planning agent after design review.
- D3. Decision: the spike is three commits. S1 promotes the mode. S2 adds
  `#[tracing::instrument]` with dotted-literal field names and an inherent
  `label` method, with no Statelet dependency, and adds all tests. S3 adds the
  dependency, replaces `label` with a handwritten `StateName` implementation,
  and replaces the dotted literals with the braced constants. Rationale: design
  §13.6 and §13.7 and terms of reference §7.1 test the conventions against plain
  `#[tracing::instrument]`, not against silence. A single base-to-final diff
  would credit Statelet with the enum and with everything `tracing` does.
  `git diff S2..S3` is the Statelet-attributable delta, and the tests passing
  unchanged across it is itself a finding. Date/Author: 2026-12-11, planning
  agent after design review.
- D4. Decision: each boundary records `transition.outcome` at every return
  path, with one static literal per site, by
  `tracing::Span::current().record(...)` placed immediately before the existing
  `return` or at the end of the arm. Nothing else in the bodies changes. The
  vocabulary is fixed here, by site, in source order:
  - `handle_table_line`: the `opens_table_run` arm records `buffered`; the
    not-in-table arm `passed`; the blank-line arm `released_blank`; the
    block-boundary arm `released_block`; the indented-content arm
    `released_indented`; the pipe-or-structural arm `buffered`; the final
    fall-through `released_other`.
  - `handle_fence_line`: the non-marker arm records `declined`; the marker
    path `emitted`.
  - `flush`: the empty-buffer arm records `empty`; the invalid-candidate arm
    `rejected`; the reflow path `reflowed`; the not-in-table arm `verbatim`.
  That is thirteen sites and twelve distinct labels. `transition.event` is a
  fixed literal per boundary: `table_line` and `flush_requested`; for
  `handle_fence_line` it is `fence_marker` or `other_line`, projected from the
  `is_fence_marker` argument by a label-only local helper. Rationale:
  `#[tracing::instrument]` offers no hook after the body, and its `ret` option
  emits a separate event, not a field. The first draft asked for one recording
  site per boundary; review showed that needs a wrapper or inner function
  (forbidden: it moves the branch logic), or a derivation from the return value
  that cannot tell the release reasons apart and has nothing to read for
  `flush`, which returns `()`. Recording per return path matches the published
  walkthrough, keeps every predicate where it is, and makes the baseline's
  boilerplate and drift risk visible instead of hiding it. A table row arriving
  in table mode also takes the `opens_table_run` arm, so "opened" is not a
  separate label: a reader derives it from `transition.state.before`.
  Date/Author: 2026-12-11, planning agent after design review.
- D5. Decision: the spike's tracing tests are unit tests inside the crate,
  in `#[cfg(test)]` child modules of `src/process/buffer/`, with one local
  capture subscriber. Property tests call `crate::process::process_stream_opts`
  from there. Rationale: the instrumented boundaries are `pub(super)`, one
  outcome is reachable only by setting private fields, and a helper shared
  between integration-test binaries would trip `dead_code` under denied
  warnings with `#[allow]` forbidden. `tracing-test` cannot see spans without
  events, and Statelet's capture subscriber is documented as local and not for
  import. The helper's line count goes in the note as the test cost of the
  baseline (it bears on RFC 0004 and roadmap task 6.3.1). Date/Author:
  2026-12-11, planning agent after design review.
- D6. Decision: no new `rstest-bdd` feature file is added on the spike.
  Rationale: `mdtablefix`'s behaviour-driven layer drives the compiled binary
  through `assert_cmd`, and the binary's output does not change. The new
  behaviour is visible only to an in-process tracing subscriber on private
  boundaries. Binding scenarios in `tests/` would need a second copy of the
  capture subscriber. The acceptance scenarios are written in
  `Verification plan` in Gherkin and each is mapped to a named test. Revisit
  condition, checked at `EP-M0`: if the binary already exposes a switch that
  prints spans, one scenario through the binary becomes applicable and this
  decision is reopened with the owner. Date/Author: 2026-12-11, planning agent
  after design review.
- D7. Decision (accepted by `OD-4`, 2026-12-11): build-time and artefact-size
  measurement is deferred to roadmap task 2.2.3, and `EP-M4` adds a bullet to
  that task saying so. Rationale: neither 2.2.1 nor 2.2.2 names it; the only
  defined format is the Phase 4 macro-cost template, whose candidate identity
  needs a macro revision; measuring half the baseline would mislead.
  Date/Author: 2026-12-11, planning agent.
- D8. Decision: after the register the note carries five second-level
  sections: `Observations`, `Comparison`, `Diagnostic questions`,
  `Field-name form`, and `Findings against`. Rationale: the register is bounded
  by the next second-level heading, so these sections cannot break the
  contract, yet travel with the note that tasks 2.2.3 and 3.2 read.
  Date/Author: 2026-12-11, planning agent.
- D9. Decision: no Verus proof and no Kani harness; exhaustive tables and
  property tests carry the obligations. See `Verification plan`. Date/Author:
  2026-12-11, planning agent.
- D10. Decision: S3 uses the braced constant form
  (`{statelet::fields::TRANSITION_NAME} = ...`) on all three boundaries.
  Rationale: with dotted literals S3 would not consume `statelet::fields`, so
  the constants are the form under test, and S2 already shows the dotted form
  on the same code. `mdtablefix`'s lock resolves `tracing` 0.1.44 and
  `tracing-attributes` 0.1.31, which the braced form needs. Whether the braces
  hurt reviewability is the owner's reading, not the author's. Date/Author:
  2026-12-11, planning agent.
- D11. Decision: a fourth, test-hygiene commit follows the three comparison
  commits after the milestone review. The review found missing assertion
  diagnostics on lines the mechanical S1 edit had touched and a `drop` call on a
  `Copy` boolean; both are fixed at source in S4 without changing any
  comparison commit or test expectation. Rationale: the three-commit structure
  isolates Statelet's delta, so a hygiene commit on top preserves it while
  answering the review. The cited tip is S4, and its gates are run separately.
  Date/Author: 2026-12-12, implementation agent after the milestone review.
- D12. Decision (owner-directed, 2026-12-12): merge the pull request with the
  owner's two readability readings still pending, and defer the roadmap 2.2.1
  tick to a follow-up commit once the readings are supplied. Rationale: the
  owner requested the readings, then directed the pull request to be merged
  without supplying them while recording the narrow attribute prototype
  authorization in ADR 0010. The note keeps `Owner's reading: PENDING`. This
  record is a deviation from the original end state; it is not a claim that the
  readings were supplied or that task 2.2.1 is complete in the roadmap.
  Date/Author: 2026-12-12, implementation agent recording the owner's direction.
- D13. Decision (owner-directed, 2026-12-19): mark this ExecPlan complete and
  tick roadmap task 2.2.1 in a follow-up pull request, with the owner's two
  readability readings still `PENDING`. Rationale: PR #229 delivered the
  approved scope and was squash-merged on 2026-12-12 (`7bf8f24`); `D12`
  deferred only the tick, not the delivery. The owner has now directed the
  closure explicitly, as at roadmap task 1.1.3 (`D74` in that plan). This
  supersedes `D12`'s deferral, not its content: the readings were not supplied,
  ADR 0010 authorizes only a narrow prototype and not publication, the
  `mdtablefix` spike remains unmerged, and no release gate is claimed. The
  validation note keeps `Owner's reading: PENDING`. Date/Author: 2026-12-19,
  implementation agent recording the owner's direction.

## Outcomes & retrospective

Delivered. The spike branch holds S1 (`a16f04b`), S2 (`596a0dc`), S3
(`134e9ad`), and the test-hygiene commit S4 (`d921e8c`); the cited tip is S4.
Draft PR #771 was pushed, its first hosted CI run was green, and it was closed
unmerged. Upstream issue #772 records the unnamed state.

The register describes the base commit: `state-display-name: Not a named type`
(blocking), `identifier-need: None`, `metrics-cardinality: Bounded`, and
`tracing-use: None`. The note therefore resolves to `Not resolved`, as ADR 0004
requires for a state that has not landed.

Measured churn, net `git diff --numstat` from each base to its tip:

- Statelet: 8 non-ExecPlan files (limit 9); 712 changed documentation lines
  against a 480-line budget; code and configuration unchanged. The 232-line
  excess is ADR 0010 (192 lines, not in the original estimate), ADR 0009
  growing to 249 lines against an estimate of 110, and the validation note
  growing to 216 against 150. Excluding ADR 0010 the churn is still 520 lines.
- `mdtablefix`: 8 files (limit 12); 1,056 changed code lines against a 1,000
  budget; 80 configuration lines against 70; documentation unchanged (limit
  zero); `src/process/buffer/mod.rs` +90/-13 (103 lines) against 140. The code
  and configuration overruns are recorded in the note's `Comparison` as
  evidence of the baseline's boilerplate.
- The three-commit state chain and the fixed field vocabulary are exercised by
  the exhaustive table, the snapshot, and three properties. The findings
  against the baseline: the traces at S2 and S4 are identical; Statelet adds no
  diagnostic question over plain `tracing`; it removes 25 production field-name
  literals but leaves the labels and the tests' four field-name literals; one
  `record` line per return path; annotation and `record` lines are 33.6 per
  cent of the boundary body lines; no lint expectation was needed.

The owner's two readings — reviewability and the field-name form — were not
supplied. The note records them as pending, and on 2026-12-12 the owner
directed the pull request to be merged with the roadmap tick deferred (`D12`).
On 2026-12-19 the owner directed this follow-up closure (`D13`), which marks
the plan complete and ticks roadmap task 2.2.1 while the readings stay
`PENDING`. Every other acceptance criterion is evidenced above.

## Context and orientation

Two repositories are involved. Paths are relative to the repository named.

Statelet (`leynos/statelet`, this repository):

- `src/lib.rs` (80 lines): `pub trait StateName` with one required method,
  `fn state_name(&self) -> &'static str`.
- `src/fields.rs` (127 lines): the five `pub const` field names, and the
  compiled conventions-only example as a doctest.
- `docs/users-guide.md`, section "Conventions-only usage pattern": the
  walkthrough delivered by task 2.1.3. Read it before writing spike code.
- `tests/transition_fields/capture.rs` (305 lines): Statelet's own test
  capture subscriber. Read it as a model; do not import it.
- `docs/phase-2-validation-note-template.md` and
  `docs/validation-notes/README.md`: the blank note form and how to fill it.
  The directory holds no note yet.
- `tests/state_name_consumption_contract.rs` and its module directory: the
  contract. Its scenario `committed_state_name_notes_are_usable` scans
  `docs/validation-notes/` at test time and checks every file that carries the
  line `<!-- state-name-note -->`.
- `docs/adrs/adr-0004-define-the-statename-consumption-evidence.md`: the rule
  that reads notes. `docs/adrs/adr-0008-...md`: the field contract.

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
agrees with its status. A literal vertical bar inside a cell breaks the row. A
blocked status makes the note resolve to "not resolved"; it does not fail the
test. The file name, the first-level heading, and the `Roadmap task:` line are
not checked by code.

`mdtablefix` (`leynos/mdtablefix`, public, default branch `main`), at
`15463fbb283d633a98cde820497da8bb6fef7adb`:

- `src/process/buffer/mod.rs` (287 lines): `ProcessBuffer`, with fields `out`,
  `table_lines`, `buf`, `in_table`, `ellipsis`, `code_emphasis`, and methods
  `new`, `push_out`, `finish`, `flush`, `push_verbatim`, `handle_fence_line`,
  `handle_table_line`. All are `pub(super)`. `flush` returns `()`;
  `handle_fence_line` returns `bool`; `handle_table_line` returns
  `Option<String>`.
- `src/process/buffer/tests.rs` (323 lines): unit tests; 22 mentions of
  `in_table`, two fixtures that build the struct by literal.
- `src/process/pipeline.rs`: `walk_fences_and_tables`, the only production
  caller. For each line it calls `handle_fence_line`; inside a fence it calls
  `push_out`; otherwise it calls `handle_table_line` and, when that returns a
  line, `flush` and then `push_out`. It ends with `finish`, which calls `flush`.
  `handle_table_line` itself calls `flush` on four of its paths, and
  `handle_fence_line` reaches `flush` through `push_verbatim`, so `flush` spans
  appear both nested and at top level.
- `src/process/mod.rs`: public `process_stream_opts` and `Options`.
- `Cargo.toml`: package `mdtablefix` 0.6.1, workspace with `test-macros`,
  toolchain `nightly-2026-11-13`; `tracing = "0.1"` is a normal dependency.
  Statelet has no dependencies, no unstable features, and no `rust-version`, so
  it compiles under that toolchain.
- `docs/adrs/0004-state-machine-abstractions.md` and
  `docs/developers-guide.md` §1: `mdtablefix`'s own decision to keep its state
  machines explicit, and its local pattern. The spike is consistent with that
  pattern and does not change those documents.
- Gates: `make check-fmt`, `make lint`, `make test`. `make test` runs
  `cargo fetch --locked` and then `cargo test`, so the lockfile is committed
  with the manifest. `make lint` needs `whitaker`, `yamllint`, `actionlint`,
  `rg`, and `uv` on the host. `make verus` covers kernels the spike does not
  touch.

The Statelet `Makefile` also mentions `mdtablefix` 0.6.1. That is the formatter
binary used by `make fmt`; it is unrelated to the spike.

Budget history. Nine earlier plans were surveyed. Task 2.1.1 allowed 12 files
and 600 net lines and recorded no revision. Task 2.1.2 allowed 20 files and
1,300 net code lines and finished at 24 files and about 2,300; the causes it
records are a miscounted module list (missed scope), splits forced by the
400-line cap (repository constraint), and lint-driven refactors. Task 2.1.3 set
churn budgets of zero code, zero configuration, and 300 documentation lines
across five files and recorded no revision. Tasks 1.1.2 and 1.2.3 each needed
an owner-approved increase of one or two files for documentation sync. Three
lessons shape this plan's budgets: count the files the 400-line cap forces
before estimating; list every documentation target by name and leave room for
two more; and size test helpers from a real example. No earlier plan changed a
second repository, so the spike's code budget has no direct precedent and is
built bottom-up.

Stale items reconciled against the tree, none of which this task repairs unless
stated:

- Roadmap 2.1.3, the only prerequisite, is ticked on `main` (pull request
  217). Its ExecPlan's status line still says delivery is pending; it is
  historical.
- ADR 0002's claim about `mdtablefix`'s roadmap, and its file path, are stale
  (see `Surprises & discoveries`). The new ADR in `EP-M4` records the
  correction without editing ADR 0002.
- ADR 0002 and ADR 0004 illustrate `#[derive(StateName)]`; derive is
  deferred, so the spike writes the implementation by hand.
- ADR 0001 is still `Proposed` although the design and terms of reference
  rely on it. Out of scope.
- Several documents write "ADR 003" or "ADR 004" for ADR 0003 and ADR 0004.
  Out of scope.
- `mdtablefix`'s own state-machine roadmap leaves its tasks 1.2.1 and 1.2.2
  unticked. The spike does not discharge them and must not tick them.
- Design §4 lists `statelet` as published; the manifest says otherwise and
  ADR 0003 leaves publication open. Out of scope.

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
  reviewability, against plain `tracing` as well as the original (roadmap 2.2.1
  and 2.2.3; design §13.6 and §13.7).
- `REQ-field-form`: the note records which field-name form was used (ADR
  0008, outstanding decisions).
- `REQ-not-owned`: no refactor lands in a repository this roadmap does not
  own, and a note is read against what has landed (ADR 0004, admissibility).
- `REQ-bounded-values`: field values are low-cardinality strings without
  payloads (ADR 0008).

Trace links:

```plaintext
REQ-real-path      -> D1 -> EP-M0, EP-M3 -> mdtablefix@<cited>:src/process/buffer/mod.rs
REQ-conventions    -> D3, D4, D10 -> EP-M2, EP-M3 -> INV-label, INV-fidelity, INV-presence tests
REQ-ordinary-rust  -> D4 -> EP-M1 to EP-M3 -> predicate-diff check; INV-noninterference
REQ-note           -> D2, D8 -> EP-M4 -> committed_state_name_notes_are_usable
REQ-compare        -> D3, D8 -> EP-M4 -> note sections Comparison, Diagnostic questions
REQ-field-form     -> D10 -> EP-M4 -> note section Field-name form
REQ-not-owned      -> D1, D2 -> EP-M3, EP-M4 -> pull request unmerged; register per OD-3
REQ-bounded-values -> D4 -> EP-M2 -> INV-vocabulary test
```

## Verification plan

### Abstract model

The model is written before the code, so the annotation is checked against
something other than itself.

A buffer has a mode `m` in `{Text, Table}`. Three boundaries observe it. Each
completed call to a boundary `b` produces one observation
`(name, before, event, outcome, depth)`, where `before` is the label of the
mode held when the call began, `outcome` is drawn from the finite set `O(b)`
fixed in `D4`, and `depth` is 0 for a call made by the driver and 1 for a
`flush` made from inside another boundary. Write `label` for the function from
modes to strings. For top-level observations write `next(b, outcome)` for the
mode the buffer holds afterwards. `next` is written in the test from each
method's rustdoc, independently of the production code: `handle_table_line`
leaves `Table` after `buffered` and `Text` after anything else;
`handle_fence_line` leaves the mode unchanged after `declined` and `Text` after
`emitted`; `flush` always leaves `Text` through the driver.

### Invariants and lemmas

- `INV-label`: `label` is total and injective, with range
  `{"Text", "Table"}`.
- `INV-fidelity`: for every boundary call, `before` equals `label(m)` for the
  mode held at entry, not the mode after the call.
- `INV-presence`: every completed boundary call yields a span that declares
  and carries `transition.name`, `transition.state.before`, `transition.event`,
  and `transition.outcome`, and does not declare `transition.error` (all three
  boundaries are infallible).
- `INV-vocabulary`: every recorded `outcome` is a member of `O(b)`, and every
  member of `O(b)` is recorded by some test.
- `INV-chain`: among the depth-0 observations of one document, in creation
  order, the first `before` is `"Text"` and each later `before` equals
  `label(next(...))` of the one preceding it.
- `INV-nesting`: every depth-1 `flush` observation has the same `before` as
  its parent, and its parent is a `handle_table_line` whose outcome begins
  `released_`, or a `handle_fence_line` with outcome `emitted`.
- `INV-noninterference`: for every generated input, the output of
  `process_stream_opts` is identical under three conditions: no subscriber, a
  capture subscriber enabling `TRACE`, and a subscriber whose maximum level is
  `DEBUG`.
- `INV-preservation`: the output at S1 equals the output at the base for
  every input. What must be shown: the promotion is a renaming under the
  bijection `false` to `Text`, `true` to `Table`.

`INV-chain` cannot detect a wrong label that shares its `next` with the right
one (for example `released_blank` recorded where `released_block` belongs).
Label correctness per site is owned by the table tests, not the property.

### Axioms

- `AXIOM-1`: `#[tracing::instrument]` evaluates `fields(...)` expressions at
  the beginning of the function body, and accepts dotted names, braced constant
  names, and empty fields recorded later (`tracing` documentation,
  `attr.instrument`). Exercised by the `INV-fidelity` tests.
- `AXIOM-2`: `Span::record` on an undeclared field drops the value silently
  (ADR 0008). Exercised by the `INV-presence` negative control.
- `AXIOM-3`: `tracing::subscriber::with_default` scopes a subscriber to the
  current thread; `Span::current()` works only if the subscriber implements
  `current_span`; callsite interest is cached process-wide and must be rebuilt
  with `tracing::callsite::rebuild_interest_cache` when the dispatcher changes.
  Exercised by every capture test.
- `AXIOM-4`: crates.io refuses packages that depend on code outside
  crates.io (the Cargo Book). Not exercised; it is why S3 cannot merge.
- `AXIOM-5`: `mdtablefix`'s existing suites are a faithful specification of
  its output. Not re-verified; `INV-preservation` leans on it.

### Methods, artefacts, and non-vacuity

All artefacts are on the spike branch. New modules are `#[cfg(test)]` children
of `src/process/buffer/`: `transition_capture.rs` (the subscriber),
`transition_tests.rs` (tables and snapshot), and `transition_props.rs`
(properties). The subscriber records, for each span that declares
`transition.name`, its declared field names, recorded values with whether each
arrived as a string or as `Debug`, and its parent; it keeps an enter-and-exit
stack so `current_span` is correct for nested spans. Spans without
`transition.name` are ignored, so unrelated instrumentation cannot disturb a
count.

`INV-label`: two `rstest` cases asserting each literal with `googletest` and
that the two differ; written against `label` at S2 and repointed to
`state_name` at S3. A two-point domain needs no property test. Negative
control: swapping the literals fails both.

`INV-fidelity` and `INV-presence`: an `rstest` table calling each boundary
directly on a buffer built in a stated state, one row per return site in `D4`
(thirteen rows), plus a second row for the `opens_table_run` arm entered in
table mode. Each row asserts the full field set of the boundary's own span with
`pretty_assertions`, that every value arrived as a string, and that
`transition.error` is not declared. Non-vacuity: each row first asserts the
exact number of spans captured per boundary name, nested `flush` included, so
an absent span cannot satisfy an absence assertion. Negative controls, each run
once, its failure message recorded in `Progress`, then reverted: declare
`transition.state.before` empty and record it after the mode is assigned (the
text-to-table row must fail); delete one outcome `record` line (its row must
fail on a missing value); delete one field declaration while keeping its
`record` (the row must fail, showing `AXIOM-2`).

`INV-vocabulary`: a test collecting the outcomes recorded across the table rows
and asserting set equality with the declared `O(b)` in both directions.
`flush`'s `verbatim` is reachable only by setting fields directly, and the row
says so in a comment.

`INV-chain`, `INV-nesting`, and `INV-noninterference`: `proptest` properties.
The generator builds documents of 0 to 24 lines from a weighted alphabet of
line classes: table row, pipe-led delimiter, bare delimiter, pipe continuation
without a leading pipe, blank, prose, fence marker, block-prefixed pipe line,
quoted pipe line, indented pipe line. Non-vacuity: no `prop_assume` filtering;
a deterministic fixture written in the same alphabet reaches every outcome the
driver can reach (all but `verbatim`), which shows the generator can produce
them; and the seeded fault used for `INV-fidelity` must make `INV-chain` fail
with a shrunk counter-example of at most three lines. The interest cache is
rebuilt before each condition of `INV-noninterference`. Honest limit: after a
capture run in the same process a "no subscriber" run may still evaluate field
expressions, so the property claims equal output under each condition, not that
the expressions never ran. Bound and gap: 24 lines and one alphabet; inputs
outside it (HTML tables, front matter) rest on `AXIOM-5`.

`INV-preservation`: `mdtablefix`'s full existing suite passing at S1 with no
expectation changed except the mechanical edits in
`src/process/buffer/tests.rs`. Evidence: `make test` exit status at the base
and at S1, and `git diff --stat <base>..<S1>` listing only the two buffer
files. Residual gap: sampled evidence resting on `AXIOM-5`; no differential
oracle against the base binary is built, because the promotion is a two-point
renaming the compiler checks at each `match`.

Snapshot: one `insta` snapshot of the observation sequence for the
deterministic fixture, one observation per line, indented by depth. The
transition trace is the multivariant output this work introduces, and the
snapshot is the artefact the note's `Diagnostic questions` section reads. It
holds only static labels and needs no normalization. It is created at S2 and
must be byte-identical at S3.

End-to-end: no new test. The binary gains no flag and its output is unchanged;
the existing `assert_cmd` and CLI snapshot suites are the end-to-end regression
and must pass unmodified.

Statelet side: the existing scenario `committed_state_name_notes_are_usable` is
the test. Red: create the note form with its `TBD` cells, uncommitted, and
observe the scenario fail naming `TBD`. Green: fill the cells. No new Rust is
added to Statelet.

### Formal verification decision

Verus is not warranted. The work introduces no contractual business logic and
no lemma over an unbounded domain that a pure kernel could carry. `label` is a
two-arm total match the compiler already checks. The quantified obligations
relate a string-processing pipeline to a tracing subscriber; Verus could model
neither without trusted stubs, which would assume the property instead of
proving it. Kani is not warranted for the bounded form either: the pipeline is
dominated by heap strings and vectors, the known solver cliff, and the tracing
macros expand to atomics and thread-local dispatch that Kani treats as
sequential.

Every finite obligation here has at most fourteen points and is discharged by
an exhaustive `rstest` table. The decision is revisited only if implementation
introduces a pure decision function whose domain is too large to tabulate; the
Constraints already forbid extracting one, so the revisit would happen in this
plan, with the owner, not in the code. No `assume`, `admit`, or trusted proof
body is to be introduced, and no proof command is a gate for this plan.

### Acceptance scenarios

`D6` explains why these are not bound with `rstest-bdd`. Each is exercised by
the named test in `src/process/buffer/transition_tests.rs` or
`transition_props.rs`.

```gherkin
Feature: ProcessBuffer transition boundaries are observable
  Maintainers can see state, event, and outcome for each table-buffer
  transition without the formatter's output changing.

  Scenario: A table row is buffered from text mode
    Given an empty buffer in "Text" mode
    When the line "| a | b |" is handled as a table line
    Then one "handle_table_line" transition is captured
    And it starts in state "Text" with outcome "buffered"

  Scenario: A blank line releases a table run
    Given a buffer in "Table" mode holding a valid table
    When a blank line is handled as a table line
    Then the "handle_table_line" transition has outcome "released_blank"
    And a nested "flush" transition starts in state "Table" with outcome "reflowed"

  Scenario: An invalid table candidate is rejected
    Given a buffer in "Table" mode holding one pipe row
    When the buffer is flushed
    Then the "flush" transition has outcome "rejected"

  Scenario: No transition declares an error field
    Given the deterministic fixture document
    When it is processed under a capturing subscriber
    Then no captured transition declares "transition.error"

  Scenario: Observation does not change the output
    Given a generated document
    When it is processed with no subscriber, a capturing subscriber, and a debug-level subscriber
    Then all three outputs are identical
```

They map, in order, to the table rows for the first three, the fixture snapshot
test for the fourth, and the `INV-noninterference` property for the fifth. The
committed `INV-noninterference` property runs its `bare` case with the capture
helper's process-global subscriber installed. The no-subscriber scenario is
reproduced by applying the control patch recorded in the
[validation note](../validation-notes/2.2.1-mdtablefix-processbuffer.md) to the
spike clone and running
`cargo test --lib transition_props::observation_does_not_change_the_output`;
the control passed and the patch is not committed to the spike (ADR 0009).

## Plan of work

### `EP-M0` Preflight (prototype; nothing pushed)

Assigned: `REQ-real-path`. Check the host first, because a missing tool fails a
gate exactly as a real defect does:

```bash
for tool in whitaker yamllint actionlint rg uv mold cargo; do command -v "$tool" || echo "MISSING $tool"; done
df -h "$HOME" /tmp
/usr/bin/ssh -T git@github.com
```

Expected: no `MISSING` line, free space on both filesystems, and a greeting
naming `leynos`. Then clone to the fixed path
`~/spikes/mdtablefix-statelet-2-2-1` (not under `/tmp`, and not indexed in
CodeGraph):

```bash
GIT_SSH_COMMAND=/usr/bin/ssh /usr/bin/git clone git@github.com:leynos/mdtablefix.git \
  ~/spikes/mdtablefix-statelet-2-2-1
cd ~/spikes/mdtablefix-statelet-2-2-1
git rev-parse origin/main
git switch -c statelet-2-2-1-processbuffer-baseline origin/main
```

Record that SHA as `<base>` in `Progress`, and record the Statelet commit to pin
(`git rev-parse origin/main` in this repository). Run `mdtablefix`'s three
gates on the untouched base and keep the logs as the "before" evidence. Then
answer five questions and record each answer:

```bash
env GIT_CONFIG_COUNT=0 cargo tree -i tracing-attributes
git grep -n -E 'par_iter|rayon' -- src/process src/table.rs src/reflow.rs
git grep -n -E 'ProcessBuffer|table-mode on|flushing on block boundary' -- '*.snap' src tests \
  | grep -v '^src/process/buffer/mod.rs'
git grep -n -l -E 'Cargo\.toml|\[dependencies\]|git *=' -- tests
git grep -n -E 'tracing|log-level|verbose' -- src/main.rs src/command.rs
```

Expected, in order: version 0.1.31 or later; no parallel iteration on the
buffer's path (if there is, tests drive `walk_fences_and_tables` directly); no
test or snapshot reading a `ProcessBuffer` event (if there is, name it in
`Risks`); the list of contract tests that read the manifest, to be read before
S3; and whether the binary can print spans (the `D6` revisit condition). A
`git grep` with no match prints nothing and exits 1; that is the expected
result for the second and third.

End state: a clean clone with green baseline logs and the five answers
recorded. Decision gate: if the base gates fail, stop and report; do not
annotate a red tree. Recovery: delete the clone. Conformance check: `<base>`
and the Statelet SHA are recorded. Remaining gaps: everything.

### `EP-M1` Spike commit S1: promote the mode (refactor under green)

Assigned: `REQ-ordinary-rust`, `INV-preservation`. In
`src/process/buffer/mod.rs`, add a private documented enum `BufferMode` with
variants `Text` and `Table`, replace the field `in_table: bool` with
`mode: BufferMode`, and replace each read and write one for one. Do not touch a
predicate or its order. Update `src/process/buffer/tests.rs` mechanically. The
three `debug!` events keep the field name `in_table` and record
`matches!(self.mode, BufferMode::Table)`.

Under option (a) of `OD-3` this commit is instead proposed to `mdtablefix` as
its own ordinary pull request, and work pauses until the owner merges it; the
spike branch is then recreated from the merged commit, which becomes `<base>`
for S2 and S3 while the original base stays the "before".

End state: `mdtablefix` gates green; `git diff --name-only <base>..HEAD` lists
exactly the two buffer files. Recovery: `git reset --hard <base>` on the
unpushed branch. Conformance check: no predicate line appears in the diff.
Remaining gaps: no instrumentation yet.

### `EP-M2` Spike commit S2: plain `tracing` and the tests

Assigned: `REQ-conventions` (the `tracing` half), `REQ-bounded-values`,
`INV-fidelity` to `INV-noninterference`. Work test-first.

Red: add `tracing-core` as a dev-dependency, then the capture subscriber, the
table tests, the vocabulary test, the properties, and the snapshot test. Run
the focused command in `Concrete steps`; the transition tests must fail with
"expected 1 span, captured 0" or the equivalent, and the existing buffer tests
must still pass. Record the failing output in `Progress`.

Green: add an inherent `const fn label(self) -> &'static str` to `BufferMode`.
Add one attribute to each of `handle_table_line`, `handle_fence_line`, and
`flush`: `#[tracing::instrument(level = "trace", skip_all, fields(...))]`,
declaring `transition.name`, `transition.state.before = self.mode.label()`,
`transition.event`, and `transition.outcome = tracing::field::Empty` as dotted
literals. Add the thirteen `record` lines of `D4`. Accept the snapshot with
`INSTA_UPDATE=always`, read it, and delete any `.snap.new` file.

Refactor: only what the lints require. Run the negative controls, record each
failure message, and revert each.

End state: gates green; the snapshot committed. Recovery: reset to S1.
Conformance check: the vocabulary in the code equals `D4`; if implementation
had to change it, `D4` and the acceptance scenarios are updated in the same
session. Remaining gaps: no Statelet yet.

### `EP-M3` Spike commit S3: Statelet conventions, then publication

Assigned: `REQ-conventions`, `REQ-real-path`, `REQ-not-owned`, `INV-label`.
This is a refactor under green: no test expectation may change.

Read the manifest-reading contract tests found in `EP-M0`. Add the pinned
`statelet` dependency and commit the regenerated `Cargo.lock`
(`env GIT_CONFIG_COUNT=0 cargo update -p statelet` or the first build writes it;
`git diff Cargo.lock` must show only the `statelet` package and its entry in
`mdtablefix`'s dependency list). Replace `label` with
`impl statelet::StateName for BufferMode`, and replace each dotted field name
with its `statelet::fields` constant in braces. Repoint the `INV-label` cases to
`state_name`. The snapshot must not change.

Publish (requires `OD-2`). `<cited>` is the head of the branch at this point;
nothing is committed to the branch afterwards.

```bash
remote=git@github.com:leynos/mdtablefix.git
spike=statelet-2-2-1-processbuffer-baseline
GIT_SSH_COMMAND=/usr/bin/ssh /usr/bin/git push "$remote" "HEAD:refs/heads/$spike"
GIT_SSH_COMMAND=/usr/bin/ssh /usr/bin/git ls-remote "$remote" "refs/heads/$spike"
/usr/bin/gh pr create --draft --repo leynos/mdtablefix --base main --head "$spike" \
  --title 'Spike (do not merge): Statelet conventions-only baseline on ProcessBuffer' \
  --body-file <file>
```

Expected: the remote head equals `git rev-parse HEAD`, and a draft pull request
number is printed. The body says the branch is evidence for Statelet roadmap
2.2.1, must not be merged, and links this plan. Wait for the first hosted CI
run, record each job's result in `Progress`, then close the pull request
unmerged with a comment naming the recorded run. Under option (b) of `OD-3`,
also open the upstream issue describing the unnamed state, and record its
number.

End state: S1, S2, and S3 pushed; the pull request closed and unmerged; CI
results recorded. Recovery: before the push, reset locally. After the push
nothing is rewritten: a defect found later is recorded in the note as a defect
of the cited commit, or the spike is abandoned by commenting on the pull
request and committing no note. Conformance check: the scope check in
`Concrete steps` passes and `git diff <S2>..<S3>` touches no test expectation.
Remaining gaps: the note.

### `EP-M4` Statelet: note, ADR, documentation, gates

Assigned: `REQ-note`, `REQ-compare`, `REQ-field-form`.

Red: create `docs/validation-notes/2.2.1-mdtablefix-processbuffer.md` by
copying the fenced block from the template verbatim. Add "(unmerged spike)" to
its first-level heading. Stage it, run the focused contract test, and see it
fail on `TBD`. Do not commit it in that state.

Green: fill the four rows. The statuses are observations, not targets, and this
plan predicts none of them. Under option (b) of `OD-3` every cell describes
`mdtablefix` at `<base>` and cites
`mdtablefix@<base>:src/process/buffer/mod.rs`; `state-display-name` is
`Not a named type`. Under option (a) the cells cite `<cited>` and each says
"unmerged spike" for whatever is not on `main`. For `identifier-need`, walk the
ADR 0004 search set against `mdtablefix` at the cited commit (its tracing
subscriber set-up, its `metrics` recorder, any model checker, its generated
documentation) and record what consumes a state label and whether any consumer
needs equality, stability across releases, ordering, or compact encoding. The
spike's own tests compare labels as strings; a test written by the note's
author is not a consumer, and the cell says so.

Then the five sections, each built from commands whose output is pasted in:

- `Observations`: `<base>`, `<S1>`, `<S2>`, `<cited>`; that `main` holds a
  boolean and that `mdtablefix`'s roadmap does not propose the enum, so S1 is
  an adoption cost; the boundaries annotated and those excluded with reasons
  (`new` constructs, `push_out` never touches the mode, `push_verbatim` and
  `finish` only delegate to `flush`); that `ProcessBuffer` has no fallible
  boundary; that `flush`'s `verbatim` arm is unreachable through the driver;
  that `transition.event` repeats `transition.name` wherever the method is
  already named for its event; the nested same-name field hazard; the first CI
  run's results.
- `Comparison`: for each of `<base>..<S1>`, `<S1>..<S2>`, and
  `<S2>..<cited>`, the `git diff --numstat` of `src/process/buffer/mod.rs` and
  of the whole tree; annotation lines per boundary; the number of `record`
  sites; the lines repeated across the three attributes; the number of
  hand-typed field-name and label literals that must agree between code and
  tests at S2 and at `<cited>`; the capture subscriber's line count; any
  `#[expect]` the lints forced.
- `Diagnostic questions`: for each question below, whether a captured trace
  alone answers it at `<base>`, at `<S2>`, and at `<cited>`, with the trace
  line that answers it. (1) Which boundary handled this line? (2) Was the
  buffer in a table run when the line arrived? (3) Why did this table run
  close: blank line, new block, indented code, other text, fence, or end of
  input? (4) Was a table candidate reflowed or rejected? (5) Did a fence marker
  interrupt a table run? (6) Did a line pass through with no table handling?
- `Field-name form`: one attribute at S2 and the same attribute at
  `<cited>`, side by side, and the owner's recorded reading.
- `Findings against`: an explicit yes or no, with evidence, for each of
  these. Are the traces at S2 and `<cited>` identical? Does `<cited>` answer
  any diagnostic question S2 does not? Does `<S2>..<cited>` remove any
  hand-typed literal, or only move it? Did recording outcomes need more than
  one line per return path? Do annotation and `record` lines exceed a quarter
  of the three boundaries' body lines? Did any lint need an expectation? Each
  "no value" answer is reported as it stands; together they are the
  "conventions add little" evidence design §13.7 asks task 2.2.3 to weigh.

Documentation in the same pull request:

- A new ADR, numbered next after the highest in `docs/adrs/` at the time
  (check open pull requests for a colliding number first), recording `D1`,
  `D2`, and `D3` as the rule for validation spikes in repositories this roadmap
  does not own, and correcting ADR 0002's claim about `mdtablefix`'s roadmap.
  Follow `docs/documentation-style-guide.md` for the template.
- `docs/design.md` §12: one paragraph referencing that ADR and `D7`.
- `docs/validation-notes/README.md`, under "Writing a note": the citation
  rule (full SHA; unmerged spikes labelled as such; the register describes what
  has landed).
- `docs/developers-guide.md`, under "StateName consumption contract": a
  short pointer to the ADR and the README rule.
- `docs/contents.md`: index the note and the ADR; update this plan's entry.
- `docs/roadmap.md`: the measurement bullet on task 2.2.3 (`D7`), and, as
  the last commit and only when everything else is green, the tick on 2.2.1 by
  direct edit (`mapsplice replace` is known to fail here because later tasks
  require this one).

`docs/users-guide.md` is not changed: no behaviour or public interface changes,
and its sentence that the real baseline "starts at roadmap task 2.2.1" stays
true until task 2.2.3 decides.

Owner action for `REQ-compare` and `REQ-field-form`: read
`https://github.com/leynos/mdtablefix/compare/<base>...<cited>` for
`src/process/buffer/mod.rs`, then state in the Statelet pull request review (1)
whether the transition boundaries are easier to find than at the base, and (2)
whether the braced field names read worse than the dotted ones. Expected
result: two recorded answers, each yes or no, copied into the note before the
roadmap tick. Either answer is acceptable evidence. Superseded by `D13`: the
owner closed the task without the readings, and the note keeps them as
`PENDING`.

End state: Statelet gates green, note and ADR committed, roadmap ticked.
Recovery: revert the Statelet commits; the spike is untouched by a revert. A
committed note is never deleted to make a suite pass. Conformance check: every
requirement in `Conformance basis` has its evidence; tolerances measured in
both repositories. Remaining gaps: none for this task.

## Concrete steps

Run from the repository named. Capture every gate with `tee` under
`set -o pipefail`, so the exit status is the gate's and not `tee`'s. In the
agent environment, delegate full gate runs to the `scrutineer` subagent, and
run one repository's gates at a time, in the order shown. Expect long waits
behind shared compiler admission; a queued build is not a failure.

`mdtablefix` spike, at the base and after each of S1, S2, and S3:

```bash
set -o pipefail
env GIT_CONFIG_COUNT=0 make check-fmt 2>&1 | tee /tmp/check-fmt-mdtablefix-statelet-2-2-1.out
env GIT_CONFIG_COUNT=0 make lint 2>&1 | tee /tmp/lint-mdtablefix-statelet-2-2-1.out
env GIT_CONFIG_COUNT=0 make test 2>&1 | tee /tmp/test-mdtablefix-statelet-2-2-1.out
```

Expected: each exits 0. The focused run during red and green:

```bash
set -o pipefail
env GIT_CONFIG_COUNT=0 cargo test --all-features --lib process::buffer 2>&1 \
  | tee /tmp/focus-mdtablefix-statelet-2-2-1.out
```

Expected at red: the tests under `process::buffer::transition_` fail and those
under `process::buffer::tests` pass. Expected at green: all pass. The focused
run uses different compiler flags from `make test` and so rebuilds; use it
sparingly. Scope check before publication:

```bash
changed=$(git diff --name-only <base>..HEAD) || exit 1
! grep -E '^(verus/|docs/|src/classify)' <<<"$changed"
```

Expected: no output and exit 0, showing that no proof source, guide, or
classifier kernel changed. A failing `git diff` exits non-zero instead of
passing silently.

Statelet (`EP-M4`), with `<branch>` the current branch name:

```bash
set -o pipefail
env GIT_CONFIG_COUNT=0 cargo nextest run --all-features --test state_name_consumption_contract 2>&1 \
  | tee /tmp/note-contract-statelet-<branch>.out
make fmt 2>&1 | tee /tmp/fmt-statelet-<branch>.out
make check-fmt 2>&1 | tee /tmp/check-fmt-statelet-<branch>.out
make markdownlint 2>&1 | tee /tmp/markdownlint-statelet-<branch>.out
make nixie 2>&1 | tee /tmp/nixie-statelet-<branch>.out
make lint 2>&1 | tee /tmp/lint-statelet-<branch>.out
env GIT_CONFIG_COUNT=0 make test 2>&1 | tee /tmp/test-statelet-<branch>.out
```

Expected: the focused contract run fails at red with a message naming `TBD` and
passes at green; every `make` target exits 0. Stage new files before running
`make markdownlint`: it is the only target that reaches the spelling gate, and
the gate skips untracked files. If it regenerates `typos.toml` for reasons
unrelated to this work, do not commit that churn here. After `make fmt`, check
`git diff --stat` for any file this plan does not name, `docs/design.md` §11.1
above all.

Human-run reachability check, separate from the gates:

```bash
/usr/bin/gh api repos/leynos/mdtablefix/commits/<cited> --jq .sha
```

Expected: the same 40-character SHA. No proof or host-only command applies.

## Validation and acceptance

The task is done when all of the following hold:

- The spike pull request in `leynos/mdtablefix` exists, is closed and
  unmerged, and its head `<cited>` contains S1, S2, and S3.
- At each of S1, S2, and `<cited>`, `make check-fmt`, `make lint`, and
  `make test` exited 0; each negative control was observed to fail and was
  reverted; the snapshot is identical at S2 and `<cited>`.
- `git diff <base>..<cited> -- src/process/buffer/mod.rs` shows no predicate
  of `handle_table_line` changed or moved, and no signature changed.
- In Statelet, `committed_state_name_notes_are_usable` failed on the
  unfilled note and passes on the filled one, and `make check-fmt`, `make lint`,
  `make test`, `make markdownlint`, and `make nixie` exit 0.
- The note cites 40-character SHAs that the GitHub API resolves, its five
  prose sections are present, and every `Findings against` question is
  answered. Superseded by `D13`: the owner's two readings were not supplied and
  are recorded as `PENDING`.
- Both sets of tolerances were measured and recorded in
  `Outcomes & retrospective`.
- Roadmap 2.2.1 is ticked in the final commit, and not before. The owner's
  two readability readings are recorded in the note. In this delivery the
  readings were not supplied; `D12` deferred the tick and `D13` closed the task
  on the owner's direction with the readings still `PENDING`.

## Idempotence and recovery

Every command above can be rerun. The spike clone can be deleted and recreated
from the pushed branch. Remove the clone's `target/` directory when the task is
complete; build output is never written under `/tmp`. If a gate fails after
three attempts, stop and record the state in `Progress`.

## Artefacts and notes

Evidence to keep, by reference in `Progress`: the base gate logs; the red and
green focused-test outputs; each negative control's failure message; the first
hosted CI run's job results; the commit SHAs `<base>`, `<S1>`, `<S2>`,
`<cited>`, and the pinned Statelet SHA; the pull request and issue numbers.

## Out of scope

- Continuation handling (`src/wrap/continuation.rs` and its helpers):
  roadmap 2.2.2.
- Choosing a Phase 2 exit: roadmap 2.2.3. This task builds the plain
  `tracing` arm for that comparison and reports measures; it draws no verdict.
- Build-time and artefact-size measurement (`D7`).
- Any macro, derive, outcome type, recorder, or helper added to Statelet.
- Releasing or documenting anything in `mdtablefix`; ticking `mdtablefix`
  roadmap tasks; merging anything there except S1 under option (a) of `OD-3`,
  which is the owner's act.
- Amending ADR 0004 (option (c) of `OD-3`).
- Repairing the stale items listed in `Context and orientation`.
- Promoting Statelet's test capture subscriber to a shared utility (roadmap
  6.3.1, RFC 0004).

## Required reading and skills

Documents: `docs/design.md`, `docs/users-guide.md`, `docs/developers-guide.md`,
`docs/documentation-style-guide.md`, `docs/rstest-bdd-users-guide.md`,
`docs/rust-testing-with-rstest-fixtures.md`,
`docs/reliable-testing-in-rust-via-dependency-injection.md`,
`docs/rust-doctest-dry-guide.md`,
`docs/complexity-antipatterns-and-refactoring-strategies.md`; and in
`mdtablefix`: `AGENTS.md`, `docs/developers-guide.md` §1 and its tracing-test
sections, `docs/adrs/0004-state-machine-abstractions.md`.

Skills: `execplans`, `rust-router`, then `rust-state-machines` and
`rust-unit-testing`; `proptest` for the properties; `codegraph-mcp` for
navigation in Statelet; `arch-decision-records` is not used, because this
repository's ADR template is the style guide's; `commit-message`; `pr-creation`;
`en-gb-oxendict`. `kani` and `verus` were loaded during planning and declined
for the reasons in `Verification plan`. `firecrawl-mcp` was used during
planning to confirm `AXIOM-1` and `AXIOM-4` against the `tracing` and Cargo
documentation. Planning restricted code exploration to `codegraph-mcp` as
requested; `mdtablefix`'s sources were read from GitHub at the pinned commit,
because that repository is not in the code graph.

## Interfaces and dependencies

Statelet: no interface changes. `mdtablefix` spike: no public interface changes
and no signature changes. Private additions in `src/process/buffer/mod.rs`, in
the form they take at S3:

```rust
/// Whether the pending buffer is ordinary text or a table candidate.
#[derive(Clone, Copy)]
enum BufferMode {
    Text,
    Table,
}

impl statelet::StateName for BufferMode {
    fn state_name(&self) -> &'static str {
        match self {
            Self::Text => "Text",
            Self::Table => "Table",
        }
    }
}
```

The derive list is illustrative; derive only what the code uses. No
compatibility layer is needed: `ProcessBuffer` is private to
`mdtablefix::process` and its one caller is unchanged.

## Revision note

2026-12-11, revision 2 (design review applied before owner review). Three
expert reviewers examined the first draft for tracing and verification
soundness, evidence integrity, and executability. What changed and why:

- The register no longer claims `Enumerated` against a spike-only enum by
  default; `OD-3` now offers three options and recommends the blocked note,
  because ADR 0004 reads notes against what has landed.
- The spike became three commits with a plain-`tracing` step, because a
  single before/after diff credited Statelet with `tracing`'s work.
- Outcome recording moved from "one site per boundary" to one `record` per
  return path with a vocabulary fixed by site, because the single-site form
  needed a forbidden wrapper and could not serve `flush`.
- `INV-chain` was restated over top-level spans and `INV-nesting` added,
  because `flush` nests inside the other boundaries.
- Tests moved inside the crate and the `rstest-bdd` feature was replaced by
  mapped acceptance scenarios; `tracing-core` was authorized as a
  dev-dependency; budgets were re-estimated from a real capture subscriber.
- The reviewability measures were replaced by per-step diffs, fixed
  diagnostic questions, and a mandatory `Findings against` section.
- The spike-location decision is now recorded as an ADR in `EP-M4`, and the
  users' guide is left unchanged.
- Commands were corrected: environment prefixes, a scope check that cannot
  pass on a failed `git diff`, host preflight, and publication steps.

Effect on remaining work: none has started; the owner decisions changed from
the first draft and must be answered against this revision.
