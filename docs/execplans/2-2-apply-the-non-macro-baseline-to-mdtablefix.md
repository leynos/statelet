# 2.2 Apply the non-macro baseline to `mdtablefix`: continuation handling and the Phase 2 exit

This ExecPlan (execution plan) is a living document. The sections `Constraints`,
`Tolerances`, `Risks`, `Progress`, `Surprises & discoveries`, `Decision log`,
`Outcomes & retrospective`, `Conformance basis`, and `Verification plan` must
be kept up to date as work proceeds.

Status: APPROVED (2026-12-24), revision 6; implementation started. The owner
approved the plan for implementation on 2026-12-24 after answering `OD-1` to
`OD-8`; `OD-9` (the `G1` decision) was answered on 2027-01-02 as
`Continue: provisional E3` (`D40`).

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
reports its decisions through nine `trace!` events that spell the mode's field
key three ways (`mode`, `continuation_mode`, and `pending.continuation_mode`).
After the spike, a reader of a trace can see, for every continuation line,
which boundary handled it, which `ContinuationMode` the pending prefix held on
entry, and which outcome the boundary chose, in one consistent shape:

```plaintext
apply_continuation_chunk event=continuation_line before=Normalize outcome=split
  update_span_state event=chunk_joined before=Normalize outcome=closed_and_reopened
  reopen_pending_span event=span_reopened before=Normalize outcome=still_deferring
```

The event and outcome labels above were provisional until `EP-M0` fixed them
against the real return paths (`D15`); the three labels shown are the fixed
ones.

Task 2.2.3 then decides gate `G1` of the v0.1 exit register (ADR 0003): whether
the `mdtablefix` baseline is strong enough to continue. It compares the
original code, plain `#[tracing::instrument]`, and the Statelet conventions,
measures the build time and artefact size that task 2.2.1 deferred here, and
records the owner's decision. "Ship nothing" is a valid, successful outcome,
and the 2.2.1 evidence already leans towards it: the constants-only step
answered no diagnostic question that plain `tracing` had not answered.

Observable success: `docs/validation-notes/2.2.2-mdtablefix-continuation.md`
passes the `StateName` note contract; an unmerged spike branch in
`leynos/mdtablefix` carries the comparison arms with passing gates;
`docs/validation-notes/2.2.3-phase-2-exit.md` records the comparison, a
non-functioning mockup of the proposed attribute applied to the same code, the
benchmark of adoption friction, observability, and maintenance burden, and the
decision; the roadmap contract accepts a completed gate task; and
`make check-fmt`, `make lint`, and `make test` pass in Statelet with roadmap
tasks 2.2.2 and 2.2.3 completed through `mapsplice`.

Existing behaviour is preserved throughout. `mdtablefix` output does not change
for any input, no function signature changes, and nothing merges into
`mdtablefix`'s `main`. In Statelet, no public API changes.

### Names used throughout

The published 2.2.1 spike commits in `leynos/mdtablefix` are called S1 to S4:
S1 named `ProcessBuffer`'s state, S2 added plain `tracing`, S3 added the
Statelet conventions, and S4 was test hygiene. Their base on `main` is called
*the base*. This plan adds new spike commits called T1 to T4 and H, and two
replays called S3′ and S4′ (the same changes as S3 and S4, cherry-picked onto
the new branch and therefore carrying new commit identifiers). Full identifiers
are in `Context and orientation`. Wyvern and scrutineer are agent roles on the
owner's host: Wyvern does read-only reconnaissance, and scrutineer runs the
repository gates and reports their logs.

## Illustration: three boundaries in four forms

The owner directed (`OD-7`, revised by `OD-10`) that the proposed
`#[statelet::transition]` attribute is not built in this step, and that its
difference from the conventions is shown by a *non-functioning mockup* applied
to the same code. A mockup here means source text that has never been compiled:
no such macro exists. The revised attribute grammar and defaults are in design
§§6.3, 7, and 8 and in `D31` to `D35`; the complete four-form comparison of all
three boundaries (`apply_continuation_chunk`, `update_span_state`, and
`reopen_pending_span`) is in the 2.2.3 note, with the original undecorated
code, handwritten structured tracing, Statelet conventions, and the proposed
macro, each in a single listing.

The revised attribute for a fallible transition is two arguments:

```rust
#[statelet::transition(
    state = self.mode,
    event = event,
)]
fn handle_line(&mut self, event: Event) -> Result<Decision, Error> {
    // Existing implementation.
}
```

For an infallible transition with an explicit outcome projection, the
straightforward `update_span_state` boundary reads:

```rust
#[statelet::transition(
    state = pending.continuation_mode,
    event = "chunk_joined",
    outcome = SpanStateUpdate::outcome_label,
)]
pub(super) fn update_span_state(
    continuation: &str,
    continuation_offset: usize,
    pending: &mut PendingPrefix,
) -> SpanStateUpdate {
    let chunk = ContinuationChunk::new(continuation, continuation_offset);
    let raw_fence = pending.open_fence_len.unwrap_or(0);
    match scan_continuation_span_state(continuation, raw_fence) {
        Some(new_fence) if new_fence > 0 => {
            record_open_span(
                chunk,
                OpenSpan {
                    raw: raw_fence,
                    new: new_fence,
                },
                pending,
            );
            SpanStateUpdate::StillOpen
        }
        _ => resolve_closed_span(chunk, raw_fence, pending),
    }
}
```

The mockup moves the transition name to the annotated function's identifier,
defaults the level to `TRACE`, and captures no arguments (`skip_all`). The
`reopen_pending_span` mockup uses the same shape with a small `bool`
projection. The unit-returning `apply_continuation_chunk` keeps three
early-return outcomes as explicit records because its return value cannot
distinguish them; `D35` binds the span handle with `span = transition_span` and
records through the companion `statelet::record!` helper so a filtered inner
span cannot misattribute a late record. The 2.2.3 note shows the complete body
for each credible explicit-outcome approach and reports residual
instrumentation without ellipses.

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
  `2-2-1-mark-execplan-and-roadmap-complete` (dated 2026-12-19, `+01:00`),
  based on an older `main`. Its message says the owner directed it; that
  direction is not on the public record, so publishing it is `OD-6`. Task 2.2.2
  "Requires 2.2.1", so the tick must land before 2.2.2 is marked done.
- Two owner readings in the 2.2.1 note remain `PENDING` (reviewability, and the
  braced field-name form). Task 2.2.3 compares reviewability, so the readings
  are needed there or must be explicitly waived (`OD-9`).
- ADR 0010 (accepted 2026-12-12) authorizes a narrow, optional
  `#[statelet::transition]` prototype ahead of the roadmap sequence, and says
  to run it against continuation handling "when those tasks run". No prototype
  exists: `src/` holds only `lib.rs` and `fields.rs`, and the workspace has no
  `statelet-macros` package. The owner directed that it is not built here and
  that a non-functioning mockup on the same code illustrates the difference
  (`OD-7`, `D12`). ADR 0010's continuation run stays owed if `G1` continues.
- Design §12 and roadmap 2.2.3 defer build-time and artefact-size measurement
  here (`D7` in the 2.2.1 plan). No measurement command, script, or Makefile
  target exists in either repository. The owner directed that the benchmark
  cover adoption friction, observability, and maintenance burden, against the
  undecorated baseline and the mockup (`D13`). Build time and artefact size are
  still recorded, because roadmap 2.2.3 asks for them by name.
- The exit-register contract is out of step with how the roadmap is edited.
  `tests/v0_1_exit_register_contract/support.rs` binds `G1` to task `2.2.3`,
  and its `check_gate_tasks` function requires the literal line prefix
  `- [ ] 2.2.3.`, so completing the task as the roadmap instructs fails the
  gate-binding tests. The project edits its roadmap with `leynos/mapsplice`,
  whose `complete` command turns `- [ ]` into `- [x]` and may append a done
  marker to the title. A rule that forbids that edit prevents no failure: a
  decided gate is the normal end of a gate. The owner directed that the
  machinery align with `mapsplice` and carry no constraint without value, so
  `EP-M5` removes the rule instead of building a register around it (`D14`).
- The installed `mapsplice` exports `docs/roadmap.md` without error
  (`format_version` 4), so the roadmap already has the required shape. Three
  test crates each read the roadmap with their own line grammar. The other two
  already tolerate completion: the `StateName` contract binds by title
  fragment, and the macro-cost contract reads both marks. One documented rule
  is stale: `docs/documentation-style-guide.md` forbids footnotes in
  roadmap-shaped Markdown because `mapsplice` "rejects footnote references",
  and the installed `mapsplice` now accepts them.
- In 2.2.1, the plain-`tracing` step S2 already used the dotted `transition.*`
  field names and an outcome per return path. Those names *are* Statelet's
  documented field contract, so the S2-to-S3 difference measured only "the
  trait and the constants", not "the conventions". Design §13.7 names the
  comparator as plain `#[tracing::instrument(fields(state = %self.mode))]`.
  This plan adds that bare arm for continuation handling (`D11`, `OD-4`).
- ADR 0002 and upstream ADR 0004 cite stale paths. `ProcessBuffer` lives at
  `src/process/buffer/mod.rs`, and `ContinuationMode` at
  `src/wrap/paragraph/pending.rs`. ADR 0009 already corrects ADR 0002 without
  editing it; this plan cites the current paths and edits neither record.
- ADR 0003 says `G1` "may provide an early off-ramp", and its "Outstanding
  decisions" keep the choice of exit open "until G2 and G3", while roadmap
  2.2.3 says the note "chooses one of the three exits". The owner accepted the
  vocabulary that honours ADR 0003's reservation (`OD-8`).

## Owner decisions

The owner answered `OD-1` to `OD-8` on 2026-12-24 (UTC), accepting the
recommended option except where a direction is recorded below. `OD-9` was
answered on 2027-01-02 (`D40` to `D44`).

- `OD-1`: approved, including that task 2.2.1 is not repeated, the spike
  branch structure of `D1`, and the ADR 0009 addendum that permits it (`EP-M0`
  lands that addendum before anything is pushed upstream).
- `OD-2`: authorized. Outward work in `leynos/mdtablefix` is one new unmerged
  branch `statelet-2-2-continuation-baseline`; one draft pull request, closed
  unmerged once its first hosted runs are recorded; further pushes only as
  hygiene commits if a hosted check fails; and at most one issue recording the
  upstream observations in `Surprises & discoveries`, with no action requested.
  Each push runs upstream's `build-test` job on a paid `ubicloud-standard-4`
  runner and its Verus job.
- `OD-3`: the 2.2.2 note's register reads `ContinuationMode` at the base as
  `state-display-name: Enumerated` (the enum is a named type on `main`, and its
  derived `Debug` already yields `Normalize`, `TightCodeSpan`, and
  `VerbatimFlush` in landed trace events); `identifier-need: None`;
  `metrics-cardinality: Bounded`; and `tracing-use: Partial`. The note says the
  labels come from landed `Debug` output, not from a `StateName` implementation.
- `OD-4`: the spike carries a bare plain-`tracing` commit (T2) before the
  documented-fields commit (T3).
- `OD-5`: build time and artefact size are measured on a GitHub-hosted
  `ubuntu-latest` runner, through a workflow file that exists only on the spike
  branch's final commit H and runs on that push.
- `OD-6`: the content of local commit `2ddde40` is cherry-picked onto a fresh
  branch from `origin/main` and opened as its own small pull request at the
  start of implementation. The roadmap tick in it must equal what
  `mapsplice complete docs/roadmap.md 2.2.1` produces. If it is still unmerged
  when the 2.2.2 pull request is ready, the 2.2.2 pull request is stacked on it.
- `OD-7`: the ADR 0010 prototype is not built or run inside step 2.2.
  Direction: illustrate the difference with a non-functioning mockup applied to
  the same code (`D12`), and benchmark against it (`D13`).
- `OD-8`: a `G1` decision is one of `Stop: E1 ship nothing`,
  `Continue: provisional E2`, or `Continue: provisional E3`. The recommended
  record form (a new ADR holding a machine-checked gate-decision register) is
  withdrawn under the owner's direction on roadmap machinery: the decision is
  recorded in the 2.2.3 note and by completing the roadmap task, and no ADR is
  added or amended (`D14`).
- `OD-9` (answered 2027-01-02): the owner chose `G1` =
  `Continue: provisional E3 (conventions and macros)` and rejected the
  implementer's `Stop: E1` recommendation. The decision authorizes the work
  needed to evaluate the proposed macro and retains every macro admission gate;
  it does not authorize publication or waive a later admission criterion. The
  owner also recorded the four outstanding assessments (`D41`), six additional
  prototype requirements (`D42`), the revised evaluation criteria, and the
  evidence required for the next decision: the `wireframe` second validation
  example, then the ADR 0010 prototype against the real validation examples
  (`D44`). The owner identified that equivalent diagnostic information across
  the handwritten, conventions, and macro forms is an expected correctness
  property, so Statelet must not need additional diagnostic information to
  justify its existence; where an existing gate appears to require it as the
  sole justification for automation, the conflict is recorded for owner review
  and the gate is not silently weakened (`D43`).
- `OD-10` (2026-12-26): the owner's design direction "simplify the transition
  attribute and commit to sensible defaults". The candidate attribute is
  `#[statelet::transition(state = <expr>, event = <expr>)]` with optional
  `outcome = <projection>`, `error = <projection>`, bare `fallible` or
  `infallible`, `name = "..."`, `level = ...`, and `span = <ident>`. Defaults:
  TRACE, the annotated function name, `skip_all`, fallibility inferred
  syntactically, `StateName` state naming, automatic error instrumentation for
  supported fallible returns, and explicit outcome projection. The direction
  does not waive the macro admission gate and does not authorize building or
  publishing `statelet-macros`; the `G1` decision remains `OD-9` (`D31` to
  `D36`).
- `OD-11` (2027-01-02): the owner accepted the recorded budget exceptions
  `D16`, `D18`, `D20`, `D30`, `D37`, and `D38`. The re-measured figures and the
  PR #251 review repair covered by this acceptance are recorded in `D39`.

Two further directions were given with those answers. The roadmap validation
machinery must align with the structure `leynos/mapsplice` requires, without
constraints that bring no value. And the benchmark must cover adoption
friction, observability, and maintenance burden, against the current
undecorated baseline and the mockup.

The value test applied throughout this revision is the one the project's design
guidance states: for each obligation, name the decision it informs, the failure
it prevents or detects, the property it establishes, or the external
requirement it satisfies; if none can be named, omit it.

## Constraints

- Nothing merges into `leynos/mdtablefix`'s `main`, and no published spike
  commit is rebased, amended, or force-pushed (ADR 0009). The published 2.2.1
  commits are reused as ancestors or replayed by cherry-pick, never rewritten.
- `mdtablefix` behaviour is preserved: no predicate, branch order, function
  signature, return value, or output changes, and the nine existing `trace!`
  invocations under `src/wrap/continuation.rs` and `src/wrap/continuation/`
  keep their text exactly.
- No state type is introduced for Statelet's sake (ADR 0004). The subject of
  the annotation is the existing `ContinuationMode`. The implicit pending state
  (`ParagraphState::pending_prefix`, `PendingPrefix::open_fence_len`,
  `PendingPrefix::tail_reflow`) is not promoted to an enum.
- No procedural macro, no `statelet-macros` package, no dispatcher, and no
  event enum. Branch logic stays in ordinary Rust (roadmap 2.2; design §12).
- No `#[tracing::instrument]` is added under `src/wrap/inline/` or
  `src/wrap/tokenize/`; upstream ADR 0015 routes those modules through its
  `Observer` port. Continuation handling is outside that rule.
- No commit before S3′ depends on Statelet, and the Statelet dependency is
  pinned by a full 40-character commit SHA (ADR 0009).
- Statelet's public API, `Cargo.toml` dependencies, and features do not change.
  Statelet gains no runtime dependency.
- Accepted ADR text is preserved. ADR 0009 changes only by a dated addendum,
  and ADR 0003 is not edited. `docs/phase-2-validation-note-template.md` and
  `docs/macro-cost-benchmark-note-template.md` are not edited.
- The mockup is never compiled and is never committed as source to any branch
  of either repository. It appears only as fenced text in Statelet
  documentation, and every block opens with a comment saying it is a mockup.
- Roadmap completion edits are made with `mapsplice complete`, previewed to
  standard output first, and must change only the addressed checkbox marker.
- A benchmark cell holds a value read from a recorded command, or a value
  marked as predicted. A predicted value is never presented as observed.
- Completed ExecPlans are historical and are not edited, including the 2.2.1
  plan (its closure is `OD-6`, a separate commit).
- No Rust source file exceeds 400 lines. `support.rs` in
  `tests/v0_1_exit_register_contract/` is at 398, so the contract change must
  not grow it.
- `docs/users-guide.md` and `README.md` may gain only fenced blocks that are
  `bash` and carry a `<!-- tested-example: ... -->` marker;
  `tests/documented_examples.rs` rejects any other fence there.
- Compile admission is never bypassed: `RUSTC_WRAPPER` is not unset or
  overridden on this host, including for measurements.
- The roadmap boxes for 2.2.2 and 2.2.3 stay unticked until their acceptance
  evidence exists. This planning pull request ticks nothing.
- Implementation is a separate step from this planning change and starts from
  `EP-M0`.

## Tolerances (exception triggers)

ExecPlan files are excluded from every count below, including this file. All
limits measure churn (additions plus deletions) from `git diff --numstat`.
Categories are enforced independently; spare capacity in one does not offset
another.

Statelet, compared with the merge base on `origin/main`, summed over the three
implementation pull requests and counted per pull request with
`git diff --numstat "$(git merge-base origin/main HEAD)" HEAD`, excluding
`docs/execplans/`:

- Files: more than 14 distinct non-ExecPlan files triggers escalation.
- Code (`tests/**/*.rs`, `src/**`, `Makefile` recipes, `scripts/`): more than
  150 lines. `src/` is expected to stay at zero; any `src/` change escalates.
- Configuration (`Cargo.toml`, `Cargo.lock`, `.github/`, `*.toml`): more than
  0 lines.
- Documentation (`docs/**` except ExecPlans, `README.md`): more than 950
  lines.

`mdtablefix` spike, counting only the new commits T1 to T4 and H and any
hygiene commit (S3′ and S4′ replay published evidence and are excluded), with
`git diff --numstat <parent> <commit>` summed per category:

- Files: more than 14 distinct files across the new commits.
- Code (`src/**`, `tests/**`, feature files, snapshots): more than 1,200
  lines.
- Configuration (`Cargo.toml`, `Cargo.lock`, `.github/`): more than 120 lines,
  which admits the measurement workflow of `OD-5` (a).
- Documentation: more than 0 lines.
- Production annotation lines: more than 60 in `src/wrap/continuation.rs`,
  more than 30 in `src/wrap/continuation/span_state.rs`, and more than 25 in
  `src/wrap/paragraph/pending.rs`; and no file passes 400 lines.

Common triggers, in either repository:

- Interface: any change to a function signature, to the visibility of a
  production item, or to Statelet's public API. Widening `#[cfg(test)]` items
  for test reach is not a production change.
- Dependencies: any dependency other than the pinned `statelet` Git dependency
  that arrives with S3′.
- Behaviour: any existing `mdtablefix` test, snapshot, or Verus proof changes
  result, or any existing expectation must be edited.
- Architecture: annotating a boundary needs a refactor beyond adding an
  attribute, `record` calls, and a local label helper; or the Whitaker
  complexity limit (9) or the 70-line function limit forces a split of a
  production function.
- Iterations: a gate still fails after three fix attempts.
- Ambiguity: the register reading, the comparator, the measurement venue, or
  the `G1` decision would have to be chosen by the implementer.

These budgets rest on the survey in `Context and orientation`. Task 2.2.1
exceeded all three of its estimates without a recorded approval, so the
estimates here start from its actual figures, not its budgets.

## Risks

- Risk: the spike shows the conventions add little, and the temptation is to
  dress the note. Severity: high. Likelihood: medium. Mitigation: the note
  carries a mandatory `Findings against` section with fixed questions, the
  commit structure isolates each step's delta mechanically, and "ship nothing"
  is named as a successful outcome in this plan's purpose.
- Risk: the owner's decision (`OD-9`) is slow, and the repository is left in a
  half-state. Severity: medium. Likelihood: medium. Mitigation: three separate
  pull requests (`D10`); `EP-M5` is complete in itself; `EP-M6` opens only
  after the decision. If `OD-9` is unanswered, work stops with nothing unmerged
  except the prepared note.
- Risk: annotation pushes a continuation function past a lint threshold.
  Severity: medium. Likelihood: medium. Mitigation: the architecture tolerance
  stops the work; a forced split is a finding for the note, not something to
  engineer around.
- Risk: measurement noise exceeds the difference between arms. Severity:
  medium. Likelihood: high, since the conventions arm adds one dependency-free
  crate to a lockfile of several hundred packages. Mitigation: only the
  affected crates are rebuilt in the timed step, a same-code control with a
  full sample count sets the noise floor, every sample is retained, and the
  reporting rule is fixed in advance: a difference at or below the control's
  range is "not distinguishable", which is not a claim of "no cost".
- Risk: the measurement workflow fails upstream lint or workflow contracts, or
  the runner's toolchain setup differs from upstream CI. Severity: medium.
  Likelihood: medium. Mitigation: `EP-M0` probes the workflow against upstream's
  `make lint` and contract suite locally before publication; if it cannot pass,
  `OD-5` falls back to (b) or (c) before the push.
- Risk: the hosted checks on the draft pull request are read as attesting the
  spike commits. Severity: medium. Likelihood: medium. Mitigation: the note
  states that `pull_request` checks attest the merge of the spike with upstream
  `main`, which has moved by eight commits since the base, and that the local
  gates and the push-triggered run attest the commits themselves.
- Risk: the 2.2.2 register is read as crediting Statelet with a landed name.
  Severity: medium. Likelihood: low. Mitigation: `OD-3`; the note says the
  labels come from landed `Debug` output, and every cell citing a spike commit
  says "unmerged spike".
- Risk: a spike-only commit becomes unreachable. Severity: medium. Likelihood:
  low. Mitigation: everything is pushed once, before the draft pull request is
  closed, so its head keeps H reachable; the note cites full SHAs; `EP-M4`
  checks each through the GitHub API.
- Risk: removing the unticked rule hides a real defect. Severity: medium.
  Likelihood: low. Mitigation: the two failures the binding does detect, a
  bound task that is deleted and a bound task whose number moves, keep their
  rejection tests; only the rule with no named failure is removed.
- Risk: the mockup flatters the macro, because text that is never compiled
  shows benefits and hides costs. Severity: high. Likelihood: high. Mitigation:
  `Benchmark protocol` lists the costs a mockup cannot show and reports them as
  unmeasured on the mockup's side, never as zero; every mockup cell is marked
  predicted; and the mockup's line counts come from applying it as a patch in a
  scratch checkout, not from estimation.
- Risk: the benchmark's judgement measures drift towards the expected answer.
  Severity: medium. Likelihood: medium. Mitigation: the question set, the
  change scenarios, and the scoring rules are fixed in this plan before any arm
  exists, and each score cites the captured output or the diff it rests on.

## Progress

- [x] (2026-12-24T16:40Z) Branch, base, and remote state confirmed; the session
  branch renamed to `2-2-apply-the-non-macro-baseline-to-mdtablefix`.
- [x] (2026-12-24T17:20Z) Reconnaissance completed by a Wyvern team: the 2.2.1
  plan and note, Statelet code and tests, design documents, gates and CI, the
  note contracts, and upstream continuation handling.
- [x] (2026-12-24T17:55Z) First draft committed as `4863049`.
- [x] (2026-12-24T19:00Z) Design review by a three-reviewer expert panel
  applied (revision 2).
- [x] (2026-12-24T20:10Z) Owner answered `OD-1` to `OD-8` with three
  directions; revision 3 applies them.
- [x] (2026-12-24T18:55Z) Owner approved the plan for implementation.
- [x] (2026-12-24T21:10Z) `EP-M0` preflight, probes, the ADR 0009 addendum, and
  the 2.2.1 closure. PR #250 merged as `5c7ef43`; S2 baseline gates green;
  probes recorded in `Artefacts and notes`; `D15` fixes labels and row counts.
- [x] (2026-12-25T02:05Z) `EP-M1` plain-`tracing` arms on continuation handling
  (T1, T2, T3). T1 (`99293e7`), T2 (`1b42ede`), and T3 (`b6581b3`) are all
  gate-green: check-fmt, lint, test, and verus passed at each, and T3's test
  run passed 3,303 tests with 0 failures and doctests green. The first T3 form
  (`7c3293c`) failed lint and test and was amended after `D17` and the
  pre-existing idempotence finding recorded below.
- [x] (2026-12-25T01:35Z) `EP-M2` Statelet conventions arm (S3′, S4′, T4).
  S3′ (`0f3ac4d`) and S4′ (`53eab8a`) applied cleanly and are gate-green; T4
  (`55f4e78`) is gate-green: check-fmt, lint, test (3,303 passed, 0 failed, 21
  ignored, 72 suite results, doctests green), and verus (234 verified, 0
  errors) all passed.
- [x] (2026-12-25T05:15Z) `EP-M3` publication, the build measurement run (H),
  and the benchmark's observed cells; draft pull request closed unmerged. Both
  hosted runs are recorded (run 1 failed at the release-size step on `8877137`,
  run 2 passed on the hygiene commit `84fd5cb`), every pull-request check on
  `84fd5cb` passed, PR `leynos/mdtablefix#789` is closed unmerged, and all SHAs
  resolve. The observed cells of `Benchmark protocol` for B, P, F, and C are
  recorded under `Benchmark observations`.
- [x] (2026-12-25T08:30Z) `EP-M4` the 2.2.2 validation note written at
  `docs/validation-notes/2.2.2-mdtablefix-continuation.md`; the
  `committed_state_name_notes_are_usable` contract test passes; roadmap 2.2.2
  completed with `mapsplice`; `D19` and `D20` recorded. Statelet gates
  check-fmt, lint, test, markdownlint, and nixie pass on this commit.
- [x] (2026-12-26T00:30Z) Assessment repair round on #249: the 2.2.2 note's
  diagnostic comparison now carries span-only and combined-output readings with
  the formatted-event capture recorded; the `empty_chunk` generator exception
  and the filtered-span `INV-presence` scope are recorded (`D21` to `D23`). The
  companion `EP-M5` uniqueness repair is recorded as `D24` and lands on #251
  (pushed at #251 head `da6081f`, 2026-12-26T01:15Z).
- [x] (2026-12-26T01:25Z) Second assessment repair round on #249:
  `INV-vocabulary` is scoped to runs with every boundary span enabled (`D25`),
  and the classification acceptance criterion names the keys the companion test
  checks, with the observed counts recorded in the note (`D26`). Statelet docs
  gates pass on this commit.
- [x] (2026-12-26T01:58Z) Third assessment repair round on #249: the
  classification obligation and acceptance wording distinguish span counts from
  case counts and name the required keys, matching the spike test (`D27`).
  Statelet docs gates pass on this commit.
- [x] (2026-12-26T02:05Z) Fourth assessment repair round on #249: the nesting
  observation puts `reopen_pending_span` at depth 1 beside `update_span_state`;
  the note's measurement paragraph points at the plan's recorded evidence and
  calls the 2.2.3 note pending; the acceptance text names `emitted_verbatim` as
  a boolean flag (`D28`). Statelet docs gates pass on this commit.
- [x] (2026-12-26T02:20Z) Fifth assessment repair round on #249: the note's
  classification paragraph now aligns with `D28`, calling `emitted_verbatim` a
  boolean flag and naming the span-count keys (`D29`). Statelet docs gates pass
  on this commit.
- [x] (2026-12-26T06:35Z) `EP-M5` reader audit and footnote check recorded
  under `Artefacts and notes`; `D30` records the #251 code-churn deviation (171
  lines against 150). PR #251 is approved and clean at `7f82e90`; its formal
  CodeRabbit review is queued (`comenq` `925943e3`).
- [ ] `EP-M5` roadmap contract aligned with `mapsplice` (PR #251 at `7f82e90`
  approved and clean; awaiting the formal CodeRabbit review and merge; reader
  audit recorded below).
- [ ] `EP-M6` mockup and benchmark recorded; owner decision `OD-9` recorded in
  the 2.2.3 note; the note and guides updated; roadmap 2.2.3 completed. The
  note is prepared on branch `2-2-6-phase-2-exit-decision`; the decision
  record, guide updates, and roadmap completion are in progress (`D44`).
- [x] (2026-12-26T10:00Z) Owner direction `OD-10` recorded in `D31` to `D36`,
  `## Owner decisions`, `## Illustration`, `EP-M6`, and this revision note. The
  candidate attribute grammar and defaults are reconciled across
  `docs/design.md`, `docs/terms-of-reference.md`, `docs/context.md`,
  `docs/roadmap.md`, ADRs 0002/0007/0008/0010, the observability companion
  documents, and the 2.2.3 note. No proc macro, runtime API change, or
  dependency change is made.
- [x] (2027-01-02T16:46Z) Owner accepted the recorded budget exceptions
  `D16`, `D18`, `D20`, `D30`, `D37`, and `D38` (`OD-11`); the re-measured
  figures and the PR #251 review repair are recorded in `D39`. The 2.2.3 note
  is now at `de6a0e7` on branch `2-2-6-phase-2-exit-decision`.
- [x] (2027-01-02) Owner answered `OD-9` with `G1` of
      `Continue: provisional E3 (conventions and macros)`, and recorded the
      four outstanding assessments,
      six additional prototype requirements, revised evaluation criteria, and
      the next-decision evidence in `D40` to `D44`. `EP-M6` now records the
      decision in the 2.2.3 note and completes roadmap 2.2.3.

## Surprises & discoveries

- Observation: the exit-register contract requires `- [ ] 2.2.3.`, so the
  roadmap's own instruction to complete the task breaks the suite. Evidence:
  `tests/v0_1_exit_register_contract/support.rs`, `GATES` and
  `check_gate_tasks`. Impact: `EP-M5` removes the rule (`D14`).
- Observation: the installed `mapsplice` (reporting version 0.1.0) has
  `complete` and `export` commands, which the local skill notes do not list.
  `mapsplice export docs/roadmap.md` succeeds and reports task 1.1.1 as `done`
  and tasks 2.2.1 to 2.2.3 as `open`. `complete --detail` takes a one-based
  ordinal, not text. A scratch roadmap with a footnote reference and definition
  was completed without error. Evidence: commands run 2026-12-24 (UTC). Impact:
  roadmap edits in this plan use `mapsplice complete`, and the style guide's
  footnote exception is stale.
- Observation: `ContinuationMode` is already a named enum on `mdtablefix`
  `main`, unlike `ProcessBuffer`'s `in_table: bool`. Evidence:
  `src/wrap/paragraph/pending.rs` at the base. Impact: no state-naming commit
  is needed, and the 2.2.2 note need not block (`D2`, `OD-3`).
- Observation: every continuation boundary is infallible. None returns
  `Result`; rejection is a `None`, a `false`, or a silent return. Impact: no
  `transition.error` field is declared, which satisfies roadmap 2.2.2's
  "fallible or infallible … if the code exposes one naturally".
- Observation: `apply_continuation_chunk`'s "no pending prefix" exit is
  unreachable from production. All three callers establish that a prefix is
  pending before calling. Evidence: `src/wrap/mod.rs`
  `try_blockquote_fast_path` and `src/wrap/pending.rs`
  `resolve_or_fallback_continuation` and `handle_pending_continuation`, read at
  upstream `main`. Impact: the entry mode is always available in production;
  the exit is covered by one unit row labelled defensive, and the note records
  the unreachability.
- Observation: `update_span_state` returning `Flush` does not flush. Its caller
  `apply_span_update` flushes only when the source broke the line or tail
  reflow is disallowed, and that caller is not a boundary. Impact: the outcome
  label is `ready_to_flush` (`D15`), and `apply_span_update` reports the outer
  boundary's effect as `flushed` or `kept_buffering` through `Span::current()`.
- Observation: `update_span_state` changes the mode only on two of its paths:
  when a still-open chunk also closes and reopens a span (to `VerbatimFlush`),
  and when the span resolves (to the flush mode). The `ClosedAndReopened`
  return leaves the mode unchanged. Impact: the sample trace and the fidelity
  cases follow that.
- Observation: the paths this plan touches are unchanged upstream between the
  base and current `main`. Evidence: `git diff --stat 15463fb ab54c61`, limited
  to `src/wrap`, `src/process`, `Cargo.toml`, `Cargo.lock`,
  `rust-toolchain.toml`, `Makefile`, and `test-macros`, printed nothing. Other
  paths did change across those eight commits, including `verus/` and
  `.github/`. Impact: the base can be reused (`D1`), and hosted `pull_request`
  checks attest a merge result, not the spike commits.
- Observation: on `main`, `leading_run_needs_space`'s `opener_at_eol` argument
  is `false` at both production call sites, so one match arm is unreachable
  from production; the module documentation of
  `src/wrap/continuation/spacing.rs` and `src/wrap/tracing_adapter.rs` each
  make a claim the code contradicts. Evidence: Wyvern reading of upstream
  `main`; not independently re-verified. Impact: candidate content for the
  optional upstream issue (`OD-2`); the spike does not fix them.
- Observation: CodeGraph indexed the Statelet worktree but indexed no files of
  the scratch `mdtablefix` clone. Impact: upstream code was read with `Read`,
  `Grep`, `git`, and `gh api`; the limitation is recorded as instructed.
- Observation: GitHub's trigger reference says a `push` workflow runs for
  "workflows that are not merged into the default branch", while
  `workflow_dispatch` and several other events need the file on the default
  branch. Evidence: GitHub Docs, "Events that trigger workflows", read
  2026-12-24. Impact: the measurement workflow triggers on `push` (`EP-M3`).
- Observation: the upstream `main` tip is still
  `ab54c6116d3e2b3f90fc6bb565b4323c1ff6046d` and the four published SHAs
  resolve in the scratch clone; `S2` is `596a0dc`, `S3` and `S4` descend from
  it. The drift from the base to `main` touches 58 files, none under `src/wrap`,
  `src/process`, `Cargo.toml`, `Cargo.lock`, `rust-toolchain.toml`,
  `Makefile`, or `test-macros`; outside `src/` and `tests/` it touches
  `.concordat`, `.github/`, `AGENTS.md`, `docs/`, and `verus/lib.rs`. Evidence:
  probe transcript (2026-12-24, 20:55 UTC). Impact: the base is reusable (`D1`).
- Observation: `S3`'s Statelet pin `ea3fbbdfaac14f999d2f04a40af1da0c290ec898`
  is reachable from GitHub and cached, and a cherry-pick of `S3` onto `S2`
  passes `cargo check --all-targets --all-features` with `-D warnings`. The
  resolved `tracing` is 0.1.44 and `tracing-attributes` 0.1.31. Evidence: probe
  transcript. Impact: `AXIOM-attributes` holds and `EP-M2` can proceed.
- Observation: the `ClosedAndReopened` arm of `update_span_state` is reachable
  only when the pending prefix holds no open span (`open_fence_len: None`, the
  tail-deferred shape): a chunk that closes nothing and opens a span still open
  at its end splits at that opener. With a held fence of 1 or 2 the bounded
  search found no `ClosedAndReopened` case. The `already_closed` return of
  `reopen_pending_span` was not reached through the production arm by the same
  search (2,313 `ClosedAndReopened` cases, all returning false). Evidence:
  probe 2. Impact: `reopen_pending_span`'s `already_closed` row is driven
  directly and marked defensive, like the no-pending exit.
- Observation: at T4 the Statelet conventions changed only three production
  files (`continuation.rs`, `span_state.rs`, `pending.rs`): the inherent
  `ContinuationMode::label` became `impl statelet::StateName`, and the dotted
  `transition.*` literals became braced `statelet::fields` constants with
  `state_name()` calls. No test or snapshot file changed; the snapshot hash and
  the `trace!` text are identical at S4′ and T4, and each inner boundary still
  has one production call site. Evidence: `git diff --stat 53eab8a 55f4e78`,
  snapshot SHA-256, and `trace!` extraction, 2026-12-25 UTC. Impact:
  `INV-identity` holds at T4. The T4 gates passed: `make check-fmt` (18s),
  `make lint` (329s), `make test` (525s; 3,303 passed, 0 failed, 21 ignored, 72
  suite results, 45 doctests), and `make verus` (7s; 234 verified, 0 errors).
  Logs `/tmp/{check-fmt,lint,test,verus}-mdtablefix-spike-22-t4.out`.
- Observation: the S3 and S4 replays applied cleanly onto T3 with no conflict:
  S3′ `0f3ac4d` and S4′ `53eab8a`. The S3′ patch text is identical to S3 on
  `Cargo.lock`, `Cargo.toml`, and `transition_tests.rs`, and the
  `src/process/buffer/mod.rs` patch lines are identical; the only file
  difference is T1's test-only `pub(crate) mod transition_capture;` line. S4′'s
  two test files are byte-identical to S4's. Evidence: `git show` and
  `git diff` of both pairs, 2026-12-25 UTC. Impact: the replays are
  content-identical as `D1` records.
- Observation: the smallest test route under `src/wrap` to the capture
  subscriber is a `#[cfg(test)]` re-export
  `pub(crate) use buffer::transition_capture;` in `src/process/mod.rs`,
  `pub(crate) mod transition_capture;` under `#[cfg(test)]` in
  `src/process/buffer/mod.rs`, and its items widened to `pub(crate)`. No
  production item changes visibility, because every widened item and the module
  declaration sit under `#[cfg(test)]`. Evidence: probe 3. Impact: `EP-M1` T1
  uses this route.
- Observation: an in-crate `rstest-bdd` scenario compiles and passes under
  `strict-compile-time-validation` when its fixture carries
  `#[test_macros::allow_fixture_expansion_lints]` and the bindings
  `include_str!` the feature file. Evidence: probe 4 (one scenario, 1 passed).
  Impact: `D9`'s first two scenarios are bound in-crate (`D9` outcome).
- Observation: the candidate measurement workflow passes `yamllint --strict`,
  `actionlint`, `cv005-contracts check --repository .`, and the upstream
  workflow-contract suites (134 + 6 + 4 + 21 + 7 + 39 passed) when staged. It
  needs `setup-rust@0606ca899ce2995a0c4bc78e660e80832e6e8855` with
  `install-mold: 'true'` and `use-sccache: false`, and asserts `RUSTC_WRAPPER`
  is empty. Evidence: probe 5. Impact: `OD-5` (a) remains available for `EP-M3`.
- Observation: instrumenting `apply_continuation_chunk` with a bare
  `#[tracing::instrument(...)]` makes upstream `make lint` fail with a rustc
  internal compiler error in Whitaker's `bumpy_road_function`:
  `bumpy-road segment lines lie outside function range (segment=59..=59, function=65..=80)`.
  Cause: `tracing-attributes` 0.1.31 emits a hidden
  `if false { let __tracing_attr_fake_return: () = loop {}; return ...; }`
  type-inference edge spanned at the function identifier whenever the return
  type is implicit; with a multi-line signature that identifier line lies above
  the body span, and the lint raises a delayed bug on the out-of-range segment.
  No later release removes the edge (0.1.32 is latest), and no upstream
  instrumented function has an implicit unit return with a multi-line
  signature, which is why S2 passed. Evidence:
  `/tmp/lint-mdtablefix-spike-22-t2.out`,
  `rustc-ice-2026-12-24T21_30_07-97663.txt`. Impact: `D16`.
- Observation: an explicit `-> ()` return type on `apply_continuation_chunk`
  moves the generated edge span inside the body; with a reasoned
  `#[expect(clippy::unused_unit, ...)]` the item compiles under `-D warnings`
  and `make lint` passes (rc=0). The type is unchanged (`()` either way), and a
  call site sees no difference. Evidence:
  `/tmp/lint-mdtablefix-spike-22-t2b.out`. Impact: `D16`; a finding for the
  2.2.2 note and a candidate for the one allowed upstream issue (`OD-2`).
- Observation: a tail-deferred bullet (`open_fence_len: None`), not a checklist
  item whose span is open at end of line, is what reaches the
  `ClosedAndReopened` arm: the second scenario of the feature file states that
  precondition. With a held fence of 1 or 2 the longer bounded search (length
  up to 6) still found no `ClosedAndReopened` case. Evidence: brute-force run
  in the scratch clone, 2026-12-25 UTC. Impact: the feature wording was
  corrected at T3.
- Observation: at T3 the deterministic snapshot shows `update_span_state` and
  `reopen_pending_span` as siblings at depth 1 beneath
  `apply_continuation_chunk`. `update_span_state` returns before
  `apply_continuation_chunk` calls `reopen_pending_span`, so the reopen is not
  nested inside the update. Evidence:
  `src/wrap/snapshots/continuation-transition-sequence.snap`. Impact: the
  structural nesting claim of `Verification plan` is visible in one snapshot,
  and the snapshot corrects the earlier description of a depth-2 reopen.
- Observation: the T3 test-file line budget forced the in-crate scenario
  bindings into `src/wrap/continuation_tests.rs` (323 lines) rather than a
  tenth file, keeping the distinct-file union at 13 (14 with H) within
  tolerance. Evidence: `git diff --name-only 596a0dc` plus untracked files.
  Impact: `EP-M3` can add H without exceeding the tolerance.
- Observation: at T3 `make lint` failed Whitaker `bumpy_road_function` on
  `apply_span_update` (two complexity bumps: the `if/else` expressions that
  returned an outcome label inside the `ClosedAndReopened` and `Flush` match
  arms). The `else` expressions added extra depth segments that pushed the
  function over the bump threshold; the T2 body without them passed. Evidence:
  `/tmp/lint-mdtablefix-spike-22-t3.out`. Impact: `D17` restructures the two
  arms to compute a boolean and label it in small local helpers.
- Observation: the `empty_chunk` outcome row (`join_chunk_with_spacing`
  returning `None`) is driven only directly in the return-path table; the
  property generator never produces an empty chunk because every generated line
  is non-empty. A negative control that deleted the `empty_chunk` `record`
  failed only the direct table row, and one that renamed an unlisted label on
  that path passed the property tests. Evidence: negative controls NC4 and NC7,
  2026-12-25 UTC. Impact: the direct table row is the guard for that path; the
  note records the property generator's limit.
- Observation: `make test` at T3 failed the pre-existing
  `tests/idempotence_properties.rs::cli_formatting_reaches_a_fixed_point` with
  a saved seed (document `"1. aa\n   10. aa\n[^1]: aa ...\n-----\n- - -\n"`,
  mask 129, flags `["--wrap","--headings"]`). Reproducing the same seed at T2
  `1b42ede`, S2 `596a0dc`, and the true base `15463fb` fails identically: the
  first pass keeps a footnote-continuation paragraph and the `-----` thematic
  break, the second turns the paragraph into a `##` heading and drops the
  break. Evidence: `/tmp/idem-regress.txt`, `/tmp/idem-t3.out`,
  `/tmp/idem-t2.out`, `/tmp/idem-s2.out`, `/tmp/idem-base.out`. Impact: a
  pre-existing upstream latent defect, not caused by the spike; the test is not
  edited, and the defect is a candidate for the one allowed upstream issue
  (`OD-2`).
- Observation: the first hosted measurement run `51705594304` (push of
  `8877137`) failed at the release-size step after the cold builds and all 24
  rebuild samples had printed. Cold builds: base 21,655, base-control 21,453,
  t3 21,666, t4 21,847 ms; samples ranged 1,571 to 1,679 ms (file
  `/tmp/bench-obs/run1-samples.txt`, log
  `/tmp/measure-run-51705594304-failed.log`). Cause: this Cargo nightly
  (`1.102.0-nightly`) emits the library rlib at
  `target/release/build/mdtablefix/<hash>/out/libmdtablefix-<hash>.rlib`, not
  `target/release/libmdtablefix.rlib` (`--message-format=json` gives
  `target/release/build/mdtablefix/700b410cf775cb1f/out/libmdtablefix-700b410cf775cb1f.rlib`).
  Also on `8877137`: CI run `51705619307` `build-test` passed, Verus
  `51705619375` passed, and `CodeScene Code Health Review (main)` failed
  (`continuation_transition_tests.rs` 9.39 for Excess Number of Function
  Arguments and String Heavy Function Arguments;
  `continuation_transition_props.rs` 9.84 for Bumpy Road Ahead in
  `record_counts`). Impact: `EP-M3` allows one hygiene commit and one further
  push (`84fd5cb`).
- Observation: the hygiene commit `84fd5cb` fixes the release-size lookup with
  `find "$arm/target/release" -name 'libmdtablefix-*.rlib' -print -quit` (+2/-1
  lines) and lifts both flagged files to CodeScene 10.00 without changing any
  expectation: the test file gains a `Boundary` enum for the span name and
  event labels, groups the table-row arguments into tuples, and derives the
  `"  {text}"` source line in `capture_chunk` (390 lines); the property file
  extracts `update_count_key` from `record_counts` (395 lines). Focused tests
  pass (25) and the library clippy is clean. Evidence: `cs check` both files
  (10.00), working tree of `/tmp/mdtablefix-spike-22`, 2026-12-25 UTC.
- Observation: tolerance deviation. Code churn summed over T1, T2, T3, T4, and
  H is 1,540 lines (+1,404/-136), above the 1,200-line limit; T3 alone is
  1,223. The hygiene commit adds 162 lines, taking it to 1,702 (+1,489/-213).
  Distinct files stay at 14 (at the limit) and configuration at 119 of 120
  lines. The breach was found while repairing the hosted failures and is
  recorded here for the owner (`D18`).
- Observation: the second hosted measurement run `51712794317` (push of
  `84fd5cb`) passed, and so did every `pull_request` check on `84fd5cb`: CI
  `51712800425` (`build-test`, `atomic write contract (windows)`,
  `MSRV (Rust 1.89)`, four `binstall packaging` jobs), Verus `51712800394`, and
  CodeScene (<https://codescene.io/projects/85080/delta/results/9049829>). Run
  2 cold builds: base 33,570, base-control 32,509, t3 33,613, t4 33,584 ms. Run
  2 rebuild samples (ms): base 2,186 / 2,228 / 2,231 / 2,236 / 2,257 / 2,332
  (median 2,234, range 2,186 to 2,332); base-control 2,105 / 2,173 / 2,205 /
  2,218 / 2,222 / 2,246 (median 2,212, range 2,105 to 2,246); t3 2,121 / 2,151
  / 2,189 / 2,221 / 2,236 / 2,266 (median 2,205, range 2,121 to 2,266); t4
  2,168 / 2,215 / 2,243 / 2,287 / 2,302 / 2,337 (median 2,265, range 2,168 to
  2,337). Run 2 release sizes (bytes): base and base-control both 8,730,272
  binary and 3,373,902 rlib; t3 8,761,064 binary and 3,449,816 rlib; t4
  8,761,088 binary and 3,449,712 rlib. File `/tmp/bench-obs/run2-samples.txt`,
  log `/tmp/measure-run-51712794317-success.log`.
- Observation: under the interpretation rule fixed in `EP-M3`, no arm differs
  from the base in rebuild time in either run. Run 1: control spread 57 ms
  (base 59), t3 median 1,630 and t4 median 1,656 against base 1,608, so t3
  minus base +22 ms and t4 minus base +48 ms both sit inside the control range.
  Run 2: control spread 141 ms (base 146), t3 median 2,205 and t4 median 2,265
  against base 2,234, so t3 minus base -29 ms and t4 minus base +31 ms both sit
  inside it. Release sizes: t3 and t4 add 30,792 and 30,816 bytes to the binary
  (+0.35 %) and 75,914 and 75,810 bytes to the rlib (+2.25 %); the two base
  copies are byte-identical. Run 1's release sizes are not available because
  the run failed at that step.
- Observation: the second push used the one permitted hygiene commit and one
  further push; the draft pull request `leynos/mdtablefix#789` was closed
  unmerged once both runs and every check were recorded.
- Observation: the `mode` key-spelling count in `Benchmark observations`
  measures the capture subscriber's spans only, because its `event` callback is
  empty. The nine `trace!` events keep their text as `INV-preservation`
  requires, so an ordinary subscriber that formats events and spans shows four
  mode-key spellings for F and C (`continuation_mode`,
  `pending.continuation_mode`, `mode`, and `transition.state.before`), not one.
  Evidence: `src/process/buffer/transition_capture.rs` `event` stub and the
  base capture (`/tmp/bench-obs/capture/arm-B.out`). Impact: the 2.2.2 note
  records it in `Findings against`, and the 2.2.3 note must state the count's
  scope.
- Observation: the ExecPlan completeness assessment found the diagnostic
  comparison scored the base from events and T2 to T4 from span-only capture,
  which made the unchanged events look absent at T2 to T4; the combined-output
  capture shows the same 216 event lines at every arm and the added span
  context. Evidence: `arm-{P,F,C}-events.out`, `event_sections.py`, and the
  assessment reply. Impact: `D21` and the two readings in
  `Benchmark observations`. It also found the `empty_chunk` generator limit
  unreported (`D22`), the filtered-span caveat unscoped in `INV-presence`
  (`D23`), and the `EP-M5` gate check accepting duplicate task lines (`D24`).
  On the new head the second reply accepted those three repairs and found
  `INV-vocabulary` still unscoped under filtered spans (`D25`) and the
  classification acceptance criterion claiming a non-zero count for every path
  (`D26`). Evidence: assessment reply `8080994368`. Impact: `D25` and `D26`,
  and the note's filtered-subscriber and classification observations. The third
  reply accepted `D25` and `D26`'s key list but found the obligation still
  spoke of "cases" rather than span counts, and the acceptance wording did not
  name the required keys (`D27`). Evidence: assessment reply `8081803920`. The
  fourth reply found no spike implementation defect but three documentation
  inaccuracies (`D28`): the depth-2 reopen description (the snapshot shows
  siblings), the note's pointer to an absent 2.2.3 note, and the
  `emitted_verbatim` wording in the acceptance line. Evidence: assessment reply
  `8081994241`. The fifth reply accepted those three corrections and found the
  note's own classification paragraph still calling `emitted_verbatim` a
  required count rather than the boolean flag (`D29`). Evidence: assessment
  reply `8082224723`.
- Observation: `update_span_state` changes the mode on two paths
  (`record_open_span` sets `VerbatimFlush` on a split reopen, and
  `resolve_closed_span` sets the mode from `flush_mode_for`), but the published
  field contract has no `transition.state.after` (ADR 0008). The recorded entry
  mode is the mode before the call. Evidence:
  `src/wrap/continuation/span_state.rs` at the base. Impact: recorded under
  `Identifier pressure` in the 2.2.2 note as a contract gap, not a naming need.

## Decision log

- D1. Decision: the spike branch `statelet-2-2-continuation-baseline` starts at
  the published commit S2 and holds, in order, T1, T2, T3, S3′, S4′, T4, and H.
  Rationale: starting at S2 keeps one pinned base for both notes and reuses the
  published capture subscriber, and placing the continuation plain-`tracing`
  commits before any Statelet dependency yields single commits that hold a
  whole arm for *both* subjects (T3 is plain `tracing` everywhere; T4 is the
  conventions everywhere), which 2.2.3 must compare and measure. The cost is
  stated plainly: the replays S3′ and S4′ carry new commit identifiers, so the
  note cites each beside its published original as a content-identical replay.
  Rejected: stacking on S4, which leaves no commit holding plain `tracing` for
  both subjects; and a fresh branch from current `main`, which replays all four
  2.2.1 commits for no evidential gain. Date/Author: 2026-12-24, planning
  agent; needs `OD-1`.
- D2. Decision: there is no state-naming commit for continuation handling. ADR
  0009's S1 is empty when the state is already a named type at the base.
  `EP-M0` records this and the rest of `D1` as a dated ADR 0009 addendum before
  anything is pushed: an empty S1; a later spike stacking on a published spike
  commit; a second conventions commit (T4) retaining the dependency after S3′;
  and replayed commits cited by both identifiers. Rationale: inventing an enum
  for the implicit pending state would choose the design by the evidence it
  yields, which ADR 0004 refuses. Date/Author: 2026-12-24, planning agent.
- D3. Decision: three boundaries are annotated, subject to `EP-M0`:
  `apply_continuation_chunk`, `update_span_state`, and `reopen_pending_span`.
  Rationale: the first is the per-line entry, the second is the central
  decision that returns `SpanStateUpdate`, and the third re-selects the mode.
  Helpers that only compute (`join_chunk_with_spacing`, the `spacing` queries)
  are excluded, as `push_out` was in 2.2.1. `apply_span_update` is not a
  boundary, but it may record the outer boundary's outcome through
  `Span::current()`, because it is where "kept buffering", "split", and
  "flushed" are finally known; `EP-M0` confirms that this needs no signature
  change, or the note records the gap. `EP-M0` probe 2 confirmed no signature
  change is needed. Date/Author: 2026-12-24.
- D4. Decision: no Verus proof and no Kani harness. Rationale and revisit
  triggers are in `Formal verification decision`. Date/Author: 2026-12-24.
- D5. Decision: the `G1` vocabulary is the owner's, and the owner accepted
  `Stop: E1 ship nothing`, `Continue: provisional E2`, and
  `Continue: provisional E3` (`OD-8`). Date/Author: 2026-12-24; revised in
  revision 3.
- D6. Superseded by `D14` in revision 3. It placed a gate-decision register
  reader in a new contract module.
- D7. Decision: the 2.2.3 note is an unmarked file. Rationale: it is neither a
  `StateName` note nor a macro-cost note; both contracts ignore unmarked files,
  and adding either marker would subject it to the wrong register. Revision 3
  withdrew the check that would have bound the note to a decision register: a
  test that a file contains a string detects nothing that a reviewer of the
  closing pull request does not see. Date/Author: 2026-12-24.
- D8. Decision: build time and artefact size are measured with the statistics
  of `docs/macro-cost-benchmark-note-template.md` (medians of at least five
  paired runs, alternating order, every sample kept, matching release settings)
  without using the template as a form, timing the rebuild of the affected
  crates over warm dependencies instead of a whole clean build. Rationale:
  design §12 says the template's candidate identity needs a macro revision; and
  a whole clean build mostly times the dependency stack, which is identical
  across arms. Revision 3 makes this one part of the wider benchmark of `D13`.
  Date/Author: 2026-12-24.
- D9. Decision: one behaviour scenario, non-interference, is bound under
  `tests/` against the public `wrap_text` boundary. The other scenarios read
  the crate-private capture; they are bound in-crate only if `EP-M0` shows
  `rstest-bdd` 0.6 can bind a feature file from a `#[cfg(test)]` module under
  `strict-compile-time-validation`. The expected result is that they remain
  mapped `rstest` cases, as in 2.2.1 `D6`; either result is recorded here before
  `EP-M1` proceeds. Outcome (`EP-M0`, probe 4): the probe compiled and passed,
  so the first two scenarios are bound in-crate under `src/wrap/` and the third
  under `tests/`. Date/Author: 2026-12-24. Outcome (`EP-M0`, probe 4): the
  in-crate scenario compiled and passed under `strict-compile-time-validation`,
  so the first two scenarios are bound in-crate in `src/wrap` and the third is
  bound under `tests/`.
- D10. Decision: the Statelet work lands as three pull requests: the 2.2.2
  note (`EP-M4`); the contract change alone (`EP-M5`); and the decision with
  its note (`EP-M6`). `EP-M5` depends on nothing upstream and may land first.
  Rationale: evidence, a contract change, and an owner decision deserve
  separate review, and the split leaves no long-lived branch waiting on `OD-9`.
  Date/Author: 2026-12-24.
- D11. Decision: the spike separates a bare plain-`tracing` commit (T2: one
  ad hoc `mode` field, no outcome, no helper) from a documented-fields commit
  (T3: the dotted `transition.*` names, an outcome per return path, local
  helpers, no crate). Rationale: design §13.7's comparator is the bare form,
  and without T2 the comparison cannot say what the field contract itself adds.
  Date/Author: 2026-12-24; needs `OD-4`.
- D12. Decision: the proposed attribute is shown by a non-functioning mockup
  for all three boundaries, written as a patch over commit T4 and recorded as
  fenced text in the 2.2.3 note. The patch is applied only in a scratch
  checkout, to count its lines, and is never built or pushed. Rationale: the
  owner's direction on `OD-7`; a patch over the real code keeps the mockup
  honest about what it changes and makes its size a measured number. Rejected:
  building the ADR 0010 prototype (a different plan, and it delays `G1`); and a
  mockup on an invented example, which would not be "the same code".
  Date/Author: 2026-12-24, owner direction.
- D13. Decision: the benchmark compares the arms on adoption friction,
  observability, and maintenance burden, by the protocol in
  `Benchmark protocol`. The headline comparison is the conventions arm against
  the undecorated baseline and against the mockup; the bare and
  documented-fields arms are reported beside them. Rationale: the owner's
  direction; these three are what an adopter pays and gets, which build time
  alone does not show. Date/Author: 2026-12-24, owner direction.
- D14. Decision: the exit-register contract accepts a bound gate task in
  either completion state, and no gate-decision register, new contract module,
  or new ADR is added. A `G1` decision is recorded in the 2.2.3 note and by
  completing roadmap task 2.2.3. The numeric binding stays, because ADR 0003's
  gate table states task numbers and the roadmap calls its numbers stable
  identifiers; a renumbering that strands a gate is a failure worth detecting.
  Rationale: the owner's direction to align with `mapsplice` and to drop
  constraints without value. The unticked rule names no failure it prevents,
  and the register that revision 2 proposed existed only to work around it.
  Rejected: a `mapsplice export` step in the gates, which would add a pinned
  tool to continuous integration to detect a grammar error that the next
  `mapsplice` edit already reports; and merging the three roadmap readers into
  one, which is a refactor with no failing case behind it. Date/Author:
  2026-12-24, owner direction.
- D15. Decision: the event and outcome labels and the `INV-presence` row counts
  are fixed from the code and the `EP-M0` probes (probe 2) as follows. Events:
  `apply_continuation_chunk` → `continuation_line`; `update_span_state` →
  `chunk_joined`; `reopen_pending_span` → `span_reopened`. Outcome vocabularies:
  `apply_continuation_chunk` → `emitted_verbatim`, `no_pending_prefix`,
  `empty_chunk`, `kept_buffering`, `split`, `flushed`; `update_span_state` →
  `still_open`, `closed_and_reopened`, `ready_to_flush`, projected from
  `SpanStateUpdate` with the payload ignored; `reopen_pending_span` →
  `already_closed`, `still_deferring`. `ready_to_flush` stays the inner label
  because `Flush` does not itself flush; the outer boundary records `flushed`
  only when `apply_span_update` flushes, and `kept_buffering` otherwise.
  `apply_span_update` records the outer outcome through `Span::current()` with
  no signature change, and the entry mode is read as an `Option` on
  `apply_continuation_chunk` so the defensive exit leaves
  `transition.state.before` unrecorded rather than inventing a mode.
  `INV-presence` rows: 13 in total. `apply_continuation_chunk` has 8 rows: two
  shapes of the width-triggered exit (`emitted_verbatim`), the defensive
  no-pending exit (`no_pending_prefix`), the empty-chunk exit (`empty_chunk`),
  `StillOpen` (`kept_buffering`), `ClosedAndReopened` with reopen false
  (`split`), `Flush` that flushes (`flushed`), and `Flush` that does not
  (`kept_buffering`). `update_span_state` has 3 rows (`still_open`,
  `closed_and_reopened`, `ready_to_flush`) and `reopen_pending_span` has 2
  (`already_closed` driven directly, `still_deferring`). The
  `ClosedAndReopened` arm with reopen true has no row: probe 2 found 2,313
  `ClosedAndReopened` chunks and every one returned false from
  `reopen_pending_span`, because `split_reopen_span` reports an opener
  `parse_open_code_span` found unclosed at the chunk's end. The branch is
  recorded as a finding for the note, and `already_closed` is driven directly,
  labelled defensive like the no-pending exit. The fall-through rows share one
  `record` call in `apply_span_update` after the match, because the outcome is
  known only there; deleting that call fails all fall-through rows together,
  which is the non-vacuity limit recorded for this obligation. Rationale: the
  labels are read from the return paths, and the values are recorded at span
  creation before the body runs (`AXIOM-entry`). Date/Author: 2026-12-24,
  implementer, from `EP-M0` evidence.
- D16. Decision: `apply_continuation_chunk` at T2 keeps an explicit `-> ()`
  return type, with a reasoned
  `#[expect(clippy::unused_unit, reason = "...")]`, to work around the Whitaker
  `bumpy_road_function` ICE that the bare `#[tracing::instrument]` triggers on
  a multi-line signature with an implicit unit return. The type is identical
  (`()`), no call site changes, and the attribute/`record`/label budget is
  untouched. Rationale: the alternative was to stop `EP-M1` at T2 with a gate
  red on an upstream tooling defect; the spike exists to measure the
  conventions, and a one-token spelling that keeps all four gates green is a
  finding worth recording rather than a blocker. This is a deviation from the
  tolerance "any change to a function signature" in text only; the plan's owner
  was not reachable through the question dialog at the time (the tool call was
  aborted), so the deviation is recorded here and carried into the 2.2.2 note.
  Rejected: an `#[allow]` attribute (forbidden by `allow_attributes`), an inline
  `/`-free signature reflow (rustfmt enforces the multi-line form), and
  waiting for a `tracing-attributes` or Whitaker fix. The same question does
  not arise at T3, which still records the outcome per return path; if a future
  arm drops the explicit return, the same workaround applies. Candidate for the
  one allowed upstream issue (`OD-2`). Date/Author: 2026-12-24, implementer,
  from T2 gate evidence.
- D17. Decision: at T3, `apply_span_update` labels the `ClosedAndReopened` and
  `Flush` outcomes through two small local `const fn` helpers
  (`split_outcome(reopened)` and `flush_outcome(should_flush)`) instead of
  `if/else` expressions inside the match arms. The arms compute the boolean
  that already decides whether to flush, act on it, and pass it to the helper;
  one `Span::current().record("transition.outcome", outcome)` call stays after
  the match. Rationale: the `if/else` label expressions gave Whitaker
  `bumpy_road_function` two complexity bumps and failed `make lint`
  (`/tmp/lint-mdtablefix-spike-22-t3.out`); the boolean-then-label form keeps
  the same outcomes and the same single record call while passing the suite.
  This stays inside the tolerance "attribute/`record`/local label helper". The
  tests' two mode-label assertions were rewritten to read
  `transition.state.before` from captured spans rather than call the inherent
  `label()` method directly, so `EP-M2` T4 can replace that method with
  `statelet::StateName` without touching a test file. Date/Author: 2026-12-25,
  implementer, from T3 gate evidence.
- D18. Decision: record the code-churn tolerance breach (1,540 lines over
  T1 to T4 and H against the 1,200-line limit; 1,702 with the hygiene commit)
  as a deviation for the owner, and continue rather than stop `EP-M3`.
  Rationale: the excess comes almost entirely from T3's tests, properties,
  feature file, and snapshot, which `Verification plan` requires
  (`INV-presence`, `INV-vocabulary`, `INV-noninterference`, `INV-fidelity`, the
  classification test, and the BDD scenarios); the commits were published at the
  `8877137` push and ADR 0009 forbids rewriting them; and the 2.2.1 note
  already recorded the same pattern of underestimated test scope. The owner
  question dialog is unavailable in this session (an earlier call was aborted
  by the environment), so the deviation is recorded here and carried into the
  2.2.2 note's `Comparison`. Rejected: stopping with the branch published but
  the host failures unrecorded; and trimming tests below the approved
  verification obligations to meet the budget. Date/Author: 2026-12-25,
  implementer.
- D19. Decision: pull request #249 on branch
  `2-2-apply-the-non-macro-baseline-to-mdtablefix` is the delivery vehicle for
  this plan and for `EP-M4`; `EP-M5` remains its own pull request #251, and
  `EP-M6` opens a third pull request only after the owner answers `OD-9`.
  Rationale: the branch already carries the approved plan and milestones
  `EP-M0` to `EP-M3`, its plan commits were pushed to #249, and repository
  precedent (#229) delivered a plan and its implementation in one pull request.
  The constraint that "this planning pull request ticks nothing" described the
  planning state; the owner's `OD-9` stop and the `D10` three-pull-request
  split still hold, with `EP-M5` and `EP-M6` delivered separately. Rejected:
  merging the plan alone and opening a fresh `EP-M4` branch, which would stack
  two layers from one undivided plan, the structure the ExecPlan assessment
  contract says has no whole-plan readiness path; and folding `EP-M5` into
  #249, which would put an independent contract change behind the plan. The
  constraint "This planning pull request ticks nothing" described the planning
  state at revision 3; this decision supersedes it for #249, which ticks
  roadmap 2.2.2 and marks `EP-M4` in `Progress` once its gates pass.
  Date/Author: 2026-12-25, implementer.
- D20. Decision: record the configuration-churn tolerance breach on #249.
  Commit `86697d2538978be0ac184741a212fd56a42357c6` adds three lines to
  `typos.local.toml` and one generated line to `typos.toml` (4 lines) to exempt
  the T2 commit ID `1b42ede87ef802340296a66c71f7d3f87515f237` and its short
  form from the spelling gate, which reads three letters inside the short form
  as a misspelling. The Statelet tolerance allows 0 configuration lines per
  pull request. Rationale: the plan and note record the exact SHA as evidence,
  the generated `typos.toml` is never edited by hand, and an altered identifier
  would falsify evidence. Rejected: spelling `1b42ede` with a zero, and leaving
  the gate red. Date/Author: 2026-12-25, implementer, recorded on reading the
  branch's commits.
- D21. Decision: answer the ExecPlan completeness assessment's three in-scope
  findings by correcting the note and plan, not by changing the published
  spike: the diagnostic questions now carry a span-only reading and a
  combined-output reading, with the formatted-event capture recorded for every
  arm; the `empty_chunk` generator limit is recorded as an exception in `D22`;
  and `INV-presence` is scoped in `D23`. Rationale: ADR 0009 and `OD-2` forbid
  rewriting the published spike commits or pushing non-hygiene changes, and the
  findings are about what the note claims and compares. Rejected: re-running
  the spike with a new generator or adding a new upstream commit. Date/Author:
  2026-12-26, implementer, from the assessment reply.
- D22. Decision: the `INV-vocabulary` non-vacuity criterion "adding an unlisted
  outcome label must fail the vocabulary property" is met for every path the
  generator reaches, and the `empty_chunk` path is an explicit exception
  guarded by the direct return-path table row instead. Evidence: the generator
  builds documents from non-empty lines and never produces an empty chunk; a
  mutation recording `empty_chunk_unlisted` failed
  `chunk_return_paths_record_the_field_set::case_4` and passed
  `recorded_outcomes_stay_in_the_closed_vocabulary` (negative control NC7,
  2026-12-26 UTC, logs `/tmp/bench-obs/capture/nc7-empty-table.out` and
  `nc7-empty-props.out`). The note records the same limit in `Observations`.
  Rationale: `empty_chunk` is driven only by a direct call, and editing the
  published spike's generator would rewrite frozen evidence. Rejected: claiming
  the property covers an unreached path. Date/Author: 2026-12-26, implementer.
- D23. Decision: scope `INV-presence`'s exactly-once attribution to runs in
  which every boundary span is enabled. Under a subscriber that filters an
  inner boundary span while keeping an enabled ancestor, `Span::current()` can
  attribute the inner record to that ancestor before the outer boundary records
  its own outcome, so the ancestor's outcome is recorded twice and the first
  value is overwritten (`AXIOM-tracing`). The filtered-subscriber check of
  `INV-noninterference` asserts output equality only. Rationale:
  `statelet::fields` documents this behaviour of `Span::current()`, and the
  spike cannot change the architecture without a refactor beyond a local
  helper. Rejected: claiming strict attribution under arbitrary filtering
  without a test that enforces it. Date/Author: 2026-12-26, implementer, from
  the assessment finding.
- D24. Decision: `EP-M5` enforces `INV-gate-bound`'s uniqueness as well as
  presence: `check_gate_tasks` counts matching task lines per gate and rejects
  a duplicated task number with a repair message, with a duplicate-task test
  case added to the contract suite. Rationale: the invariant requires exactly
  one task line per gate, and the assessment found `.any(...)` accepts
  duplicates. `support.rs` stays within its line budget. Date/Author:
  2026-12-26, implementer, from the assessment finding on #251.
- D25. Decision: scope `INV-vocabulary` to runs in which every boundary span is
  enabled, matching `D23`. Under a subscriber that filters `update_span_state`
  or `reopen_pending_span` while retaining an enabled ancestor,
  `Span::current()` attributes that boundary's record to
  `apply_continuation_chunk` (`AXIOM-tracing`), whose vocabulary holds none of
  `still_open`, `closed_and_reopened`, or `ready_to_flush`; the vocabulary
  property runs under the capture subscriber, and the outer-only subscriber
  check asserts output equality only. Rationale: the published spike cannot
  change the attribution without a refactor beyond a local helper (ADR 0009,
  `OD-2`), and the property is stated over the supported observing
  configuration. Rejected: claiming vocabulary membership under arbitrary
  filtering without a test that enforces it. Date/Author: 2026-12-26,
  implementer, from the assessment finding.
- D26. Decision: align the classification acceptance criterion with what the
  companion test checks.
  `generated_cases_reach_every_boundary_and_update_outcome` requires non-zero
  counts for `apply_continuation_chunk`, `update_span_state`, the three
  `SpanStateUpdate` outcomes, and the width-triggered verbatim exit;
  `reopen_pending_span` is counted but not required, and `empty_chunk`,
  `no_pending_prefix`, and `already_closed` are reached only by their direct
  return-path table rows. The plan's criterion and obligation text name those
  keys, and the observed counts at the fixed seed are recorded in the note.
  Rationale: the spike is frozen, and the direct table rows are the stated
  guards for the generator-unreachable paths (`D22`). Rejected: claiming a
  non-zero count for every return path, which the test does not check and the
  generator cannot reach for `empty_chunk`. Date/Author: 2026-12-26,
  implementer, from the assessment finding.
- D27. Decision: make the classification obligation and acceptance wording
  distinguish span counts from case counts and name the required keys exactly
  as the spike test does. `record_counts` counts transition spans whose name is
  a boundary or whose `update_span_state` outcome is one of the three update
  labels; the width-triggered `emitted_verbatim` exit is a separate boolean
  flag; the assertion list requires `apply_continuation_chunk`,
  `update_span_state`, `update:still_open`, `update:closed_and_reopened`, and
  `update:ready_to_flush`, together with the `emitted_verbatim` flag, and does
  not require `reopen_pending_span`. Rationale: the previous wording said "how
  many cases reached" and "fails if any count is zero", which overstates what
  the frozen test does; the exception paragraph already states the limit.
  Rejected: editing the published spike test to count cases (ADR 0009). This
  supersedes the "speaks of cases" phrasing in `D26`; its key list stands.
  Date/Author: 2026-12-26, implementer, from the assessment finding.
- D28. Decision: correct the three documentation inaccuracies the fourth
  assessment reply found: the nesting observation now records
  `reopen_pending_span` as a sibling of `update_span_state` at depth 1 beneath
  `apply_continuation_chunk` (the update returns before the reopen call); the
  2.2.2 note's measurement paragraph points to the plan's
  `Benchmark observations` and names the 2.2.3 note as pending; and the
  classification acceptance and obligation text says the width-triggered
  `emitted_verbatim` exit is checked through the separate boolean flag, not a
  span count. Rationale: the snapshot and the spike test are the authorities,
  and the plan and note must match them. Rejected: leaving the depth-2
  description, the pending-note pointer, or the span count for a flag.
  Date/Author: 2026-12-26, implementer, from the assessment finding.
- D29. Decision: align the 2.2.2 note's classification paragraph with `D28`:
  the width-triggered `emitted_verbatim` exit is checked through the test's
  separate boolean flag, and the non-zero requirement covers the
  `apply_continuation_chunk` and `update_span_state` span counts and the three
  `SpanStateUpdate` outcome counts; the observed flag was set. Rationale: the
  note said the test requires a non-zero count for `emitted_verbatim`, which
  the spike test does not. Rejected: leaving the note's wording inconsistent
  with the corrected plan. Date/Author: 2026-12-26, implementer, from the
  assessment finding.
- D30. Decision: record the code-churn tolerance breach on PR #251 (`EP-M5`)
  as a deviation for the owner, and continue. Measured with
  `git diff --numstat 5964599 7f82e90` on the PR's three commits:
  `tests/v0_1_exit_register_contract.rs` +98/−13 (111) and
  `tests/v0_1_exit_register_contract/support.rs` +29/−31 (60) total 171 code
  lines against the 150-line per-pull-request limit. The other categories stay
  inside their limits: 4 files against 14, 16 documentation lines against 950,
  0 configuration lines, 0 `src/` lines, and `support.rs` did not grow
  (`support.rs` went from 398 to 396 lines; the contract test file is at 400
  lines). Rationale: the excess is the test restructuring that CodeScene's
  String Heavy Function Arguments finding on `da6081f` forced (`7f82e90` moved
  25 lines in the contract test and dropped the two string-taking helpers),
  plus the controlled-roadmap fixture `da6081f` added so the gate mutation
  tests keep working after a gate task is completed; the commits are pushed and
  were not rewritten. PR #251's body says `support.rs` is 398 lines "before and
  after"; measured, it is 398 at `5964599` and `dfb0f4c` and 396 at `da6081f`
  and `7f82e90`. The owner question dialog was unavailable in this session, so
  the deviation is recorded here for the owner's disposition. Rejected:
  reverting the CodeScene repair (leaves the hosted CodeScene review red) and
  trimming tests (weakens the absent, renumbered, and duplicated gate-task
  rejections). Date/Author: 2026-12-26, implementer, on measuring the
  pull-request diff.

- D31. Decision: adopt the owner's 2026-12-26 design direction for the
  candidate `#[statelet::transition]` attribute, and reconcile the design,
  terms of reference, ADRs, roadmap, active plan, and 2.2.3 note to one API.
  The attribute takes `key = expression` arguments: required `state = <expr>`
  and `event = <expr>`; optional `outcome = <projection>`,
  `error = <projection>`, bare `fallible` or `infallible` overrides,
  `name = "…"`, `level = ...`, and `span = <ident>`; defaults are TRACE, the
  annotated function name, `skip_all`, `StateName` state naming, fallibility
  inferred from the return shape, and error instrumentation only for supported
  fallible returns. Rationale: the direction removes restatement of information
  the macro can establish, keeps the common case to two arguments, and settles
  event-label and fallibility questions the earlier design deferred. Rejected:
  keeping the `state(...)`/`event(...)` call grammar, requiring
  `tracing(level = "trace")`, `infallible`, or the transition name on every
  use, and `check_return` as a hard syntactic gate. Date/Author: 2026-12-26,
  implementer, from the owner's direction.
- D32. Decision: keep the outcome decision explicit. `outcome = <projection>`
  is the only way the macro records `transition.outcome`; it accepts a path or
  closure called on a shared borrow of the returned value, and is omitted
  rather than guessed where the return value cannot distinguish domain outcomes
  (ADR 0010). Projected outcomes are recorded on values returned through `?`
  and early `return` by a private `__statelet_inner` function with the same
  generics and signature, which preserves borrowing returns; a closure wrapper
  is rejected because rustc rejects returning a borrow of a captured
  `&mut self` from an `FnMut` closure (E0502). Rationale: the inner function
  preserves control flow, ownership, borrowing, and calling convention; closure
  wrapping silently breaks valid signatures. Rejected: type-directed outcome
  inference and closure wrapping. Date/Author: 2026-12-26, implementer.
- D33. Decision: fallibility is inferred syntactically from visible
  `Result<T, E>`, `std::result::Result<T, E>`, and `core::result::Result<T, E>`
  paths, including absolute paths; a visible `Infallible` error type, implicit
  or explicit unit, and ordinary non-`Result` returns need no error
  instrumentation; opaque returns omit automatic error instrumentation unless
  an override is supplied. `fallible` is the only supported error-path
  interception form; its generated `Ok`/`Err` match lets rustc accept an alias
  of `Result`, and contradictory overrides are compile errors with spans on the
  attribute. Rationale: syntactic inference covers the common case without
  trait bounds, and the explicit override carries the rest. Rejected:
  `check_return`, and type-directed inference (no stable specialization;
  coherence and bounds rejected in the 2.2 design probe). Date/Author:
  2026-12-26, implementer.
- D34. Decision: add a candidate runtime label trait (`TransitionLabel` in
  the design, not implemented in this plan) for macro state and event
  labelling: blanket `impl<T: StateName + ?Sized> TransitionLabel for T`
  returning `Some(self.state_name())`, plus `Option<&T>`, `&'static str`, and
  `Option<&'static str>`, resolving by method call in the same crate and
  downstream. An event type that is not a state implements `TransitionLabel`
  directly for its low-cardinality class, and a literal label uses the
  `&'static str` impl. Rationale: `apply_continuation_chunk` has a conditional
  state, and a single macro argument must accept `StateName` states,
  `&'static str` labels, and `Option<&T>` without a second syntax. The four
  impls coexist in the defining crate; a downstream local trait with blanket
  `T: StateName` and `Option<&T>` fails E0119, so the trait must live in
  `statelet`. Rejected: requiring every consumer to write `.state_name()` and
  `map` by hand, and per-call label overrides. Date/Author: 2026-12-26,
  implementer.
- D35. Decision: bind the macro's span handle for explicit late records.
  `span = <ident>` makes the span available in the body, and the companion
  `statelet::record!` macro (a `macro_rules!` helper in the runtime crate, not
  a proc macro) records `transition.outcome`, `transition.error`, or any
  contracted field through that handle. Rationale: a late record through
  `Span::current()` can land on an enabled enclosing span when the subscriber
  disables the inner boundary; a disabled boundary's own handle is a no-op
  because `Span::record` checks its metadata, which never reaches the parent.
  Date/Author: 2026-12-26, implementer.
- D36. Decision: record the direction as `OD-10` in `## Owner decisions`,
  revise `## Illustration` to the four-form comparison, and update `EP-M6` to
  the revised note structure. The macro admission gate is unchanged: nothing is
  implemented or published, `statelet-macros` does not exist, and `G1` remains
  the owner's decision. Rationale: the direction settles ergonomics and
  defaults, not admission. Date/Author: 2026-12-26, implementer, from the
  owner's direction.
- D37. Decision: record the documentation-churn tolerance breach for PR #249
  as a deviation for the owner, and continue. Measured with
  `git diff --numstat "$(git merge-base origin/main HEAD)" -- . ':(exclude)docs/execplans/'`
  after the owner direction reconciliation: 14 distinct non-ExecPlan files and
  969 churn lines against the 950-line documentation limit; before this change
  the branch measured 480 lines. The excess is 19 lines, caused by the
  owner-directed rewrite of design §§6.3, 7, 8, 9.2, 11.1, 11.3, 11.4, 13.8,
  and 14, the three new glossary terms, the roadmap task updates, dated ADR
  amendments, and the observability companion alignment. Code and configuration
  lines are unchanged (0), and the 14-file count equals the limit. Rationale:
  the owner direction explicitly requires reconciling all listed documents to
  one API; trimming the reconciliation to fit the old budget would leave
  contradictory guidance. Rejected: omitting the ADR amendments or glossary
  terms. Date/Author: 2026-12-26, implementer, on measuring the diff.
- D38. Decision: update the `statelet::fields::TRANSITION_EVENT` rustdoc
  sentence that said the event-expression form "is deferred in design §14", and
  record the one-file `src/` touch as a deviation for the owner. The owner
  direction settled the form (`event = <expression>`), so leaving the published
  rustdoc alongside the revised design would give two competing descriptions of
  the event argument. The change is a three-line doc comment in `src/fields.rs`
  and no code, signature, dependency, or feature change; the plan's tolerance
  counts `src/` lines as code and expected zero, so this is a
  documentation-only deviation of 3 lines. Rationale: the design §14 question
  is removed by `D31`, and `cargo doc -D warnings` plus the doctest gate still
  pass. Rejected: leaving the stale sentence, and re-exporting any new runtime
  helper (not done). Date/Author: 2026-12-26, implementer, from the owner
  direction's "one API" requirement.
- D39. Decision: record the owner's acceptance of the budget exceptions
  (`OD-11`) and re-measure the deviations at the current heads. On PR #249 at
  `2a64963` against merge base `5c7ef43`, excluding ExecPlans: documentation is
  952 churn lines across 12 files (2 over the 950-line limit; 486 lines over 11
  files before the 466-line 2.2.2 note), code is 5 lines in `src/fields.rs`
  (+2/−3, the `D38` rustdoc edit; the tolerance expects zero), configuration is
  4 lines over 2 files (`D20`), and there are 15 distinct non-ExecPlan files (1
  over the 14-file limit, the fifteenth being `src/fields.rs`). `D37`'s "969
  churn lines" was the total of documentation and configuration at `19faf92`;
  the documentation portion was 965 there and is 952 at `2a64963`. On PR #251,
  the `D30` code churn was 171 lines at `7f82e90`; the review repair staged for
  the CodeRabbit Property/Proof finding adds
  `tests/v0_1_exit_register_contract/support/property_tests.rs` (96 lines) and
  related edits, taking code churn to 268 lines across 5 files (16
  documentation lines, 0 configuration). The owner accepted the recorded
  exceptions, and the staged repair extends the same `D30` code-churn
  deviation. Rationale: the assessment reads the current measured figures, and
  the owner's disposition closes the open escalation items. Rejected: leaving
  the recorded counts stale after later commits, and trimming documentation or
  tests to meet limits the owner waived. Date/Author: 2027-01-02, implementer,
  from the owner's instruction and a re-measurement.
- D40. Decision: record `OD-9` as answered: `G1` =
  `Continue: provisional E3 (conventions and macros)`. The owner rejected the
  implementer's `Stop: E1 ship nothing` recommendation. The decision authorizes
  the work needed to evaluate the proposed macro, retains the existing macro
  admission gates, and does not authorize publication or waive any later
  admission criterion. The intended product is the declarative instrumentation
  API of `OD-10`; the runtime crate supplies the infrastructure needed to
  support it, and its independent value remains a separate question. The
  implementer's recommendation stays in the 2.2.3 note as historical evidence
  and is marked superseded. Date/Author: 2027-01-02, owner decision, recorded
  by the implementer.
- D41. Decision: record the owner's four assessments for the outstanding Phase
  2 readings in the 2.2.3 note and update the pending readings in the 2.2.1 and
  2.2.2 notes. 2.2.1 field-name form: the dotted field-name form is easier to
  read in an instrumentation attribute; the braced constants add visual noise
  and syntactic structure, so the proposed macro should remove the need for
  application developers to declare field names in ordinary transition
  instrumentation, while constants stay where they give implementation-level
  guarantees. 2.2.1 reviewability: the conventions-only implementation does not
  show a sufficiently compelling improvement over handwritten structured
  tracing; the main opportunity is removing the repetitive instrumentation
  through the macro. 2.2.2 field-name form: the preference for dotted names is
  unchanged when the state expression is more complicated. Macro ergonomics:
  the revised mock-up improves readability and separation of concerns enough to
  justify building and measuring the prototype, especially in
  `update_span_state` and `reopen_pending_span`; the residual instrumentation in
  `apply_continuation_chunk` is a legitimate consequence of its return type
  and distinct exit paths and should keep being investigated without losing
  information or changing semantics. Rationale: `OD-9` asked for the readings
  or a waiver; the owner supplied them. Date/Author: 2027-01-02, owner
  assessment, recorded by the implementer.
- D42. Decision: record the six additional prototype requirements that
  supplement `OD-10` and the ADR 0010 criteria, and extend the prototype
  acceptance criteria with them: (1) borrowed and optional state projections
  `T`, `&T`, `Option<T>`, and `Option<&T>` where `T: StateName`, with an absent
  state leaving the field unset and no invented placeholder state; (2)
  preservation of borrowing and evaluation semantics, with each expression
  evaluated at most once and no added allocation, cloning, or formatting; (3)
  application-level state accessors, including an inherent
  `ParagraphState::continuation_mode(&self) -> Option<&ContinuationMode>` and a
  free projection function, with their supporting cost counted; (4) inherent
  outcome projection methods such as
  `SpanStateUpdate::outcome_label(&self) -> &'static str`, with the result
  borrowed for projection and returned unchanged, exercised by a non-`Copy`,
  non-`Clone` return type; (5) a focused residual outcome-recording interface
  such as `statelet::outcome!(transition_span, "...")` or
  `transition_span.outcome("...")`, preferring an ordinary function where a
  macro adds no benefit and retaining explicit span association; and (6) a
  recorded possible future `#[derive(StateletOutcome)]` design investigation,
  not implemented now and not a prerequisite. Rationale: the owner's direction
  of 2027-01-02. Rejected: implementing the derive now, or resolving Rust types
  inside the procedural macro. Date/Author: 2027-01-02, owner direction.
- D43. Decision: record, for owner review, the conflict between the owner's
  rationale that equivalent diagnostic information across the handwritten,
  conventions, and macro forms is an expected correctness property and the
  design §12 Phase 2 pass criterion that "diagnostics or tracing fields show
  state, event, and outcome information that was not already available in a
  consistent form". The wording in `docs/terms-of-reference.md` §7 ("whether
  reviewability or diagnostics improved") and `docs/context.md` ("improves
  reviewability or diagnostics") does not require information that was
  unavailable before and is satisfied by the conventions or macro form; the
  conflict is with the extra "not already available" condition in design §12
  only. The proposed correction is to treat equivalent diagnostic information
  as correctness preservation and to assess the ergonomic and maintenance
  benefit separately; the gate text is not changed until the owner accepts the
  correction. Rationale: the owner's instruction to identify the conflict and
  propose a correction without silently weakening an existing gate.
  Date/Author: 2027-01-02, implementer, from the owner's `OD-9` rationale.
- D44. Decision: complete `EP-M6` as the Phase 2 exit record: record the
  `OD-9` decision and the four assessments in the 2.2.3 note (and the two
  pending readings in the 2.2.1 and 2.2.2 notes), mark the implementer's
  `Stop: E1` recommendation superseded, complete roadmap 2.2.3 with
  `mapsplice complete`, and reconcile `docs/design.md` §12,
  `docs/users-guide.md`, `docs/validation-notes/README.md`,
  `docs/repository-layout.md`, `docs/contents.md`, and ADR 0010. The next
  evidence for the following decision is the `wireframe` second validation
  example (roadmap 3.1) and then the ADR 0010 prototype exercised against the
  real validation examples, with the additional requirements and revised
  evaluation criteria of `OD-9`; that work proceeds through the roadmap gates
  in dependency order and gets its own ExecPlan. Rationale: the owner's
  instruction to complete `EP-M6` and the applicable Phase 2 roadmap work, then
  proceed through the existing roadmap gates in dependency order. Date/Author:
  2027-01-02, implementer, from the owner's direction.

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
  bound task to be unticked. Its test
  `gate_bindings_reject_ticked_roadmap_task` ticks task 3.1.3 in a fixture and
  asserts an exact message naming that task. Its `gate_task` helper finds the
  gate table by scanning for a three-cell row. It also checks five quoted
  phrases in `docs/design.md` (§§11.1, 11.2, 13.6, 13.7) and one in
  `docs/terms-of-reference.md`. It reads no validation note, and it reads
  documents through compile-time inclusion.
- `tests/macro_cost_note_contract.rs` reads only notes carrying
  `<!-- macro-cost-note -->` and reacts only to roadmap tasks 4.2.2 and 4.3.1.

Statelet's gates are `make check-fmt`, `make lint`, `make test`, and, for
Markdown, `make markdownlint` (which runs `make spelling` first) and
`make nixie`. `make fmt` formats. `make test` runs `cargo nextest run`
`--all-targets --all-features`, the doctests, the workflow contracts, and the
topology and feature-matrix command cases. Test dependencies already present are
`rstest` 0.29.0, `rstest-bdd` 0.6.0, `googletest` 0.14.3, `pretty_assertions`
1.4.1, `proptest` 1.11.0, and `cap-std` 4.0.3. `insta` and `trybuild` are not
dependencies of Statelet and are not added by this plan.

### `mdtablefix`

The upstream repository is `leynos/mdtablefix`. Identifiers, read on 2026-12-24
(UTC):

| Name   | Commit                                     | What it is                              |
| ------ | ------------------------------------------ | --------------------------------------- |
| `main` | `ab54c6116d3e2b3f90fc6bb565b4323c1ff6046d` | Upstream tip at planning time           |
| base   | `15463fbb283d633a98cde820497da8bb6fef7adb` | Base of the 2.2.1 spike                 |
| S1     | `a16f04b7ed6f547ac3ce1f8072e26a45230ebbb7` | Names `ProcessBuffer`'s mode            |
| S2     | `596a0dc329a62eae8f0ce85764ad24632a51089e` | Plain `tracing` on `ProcessBuffer`      |
| S3     | `134e9ad77bc62feeccf73fff95151a15ff265b15` | Statelet conventions on `ProcessBuffer` |
| S4     | `d921e8c82b776023c12ea5f4ee94f06af61cd9c4` | Test hygiene                            |

*Table 1: Upstream commits this plan cites. `EP-M0` re-reads `main` and every
line count below and overwrites them here.* `EP-M0` re-read them on 2026-12-24
at 20:55 UTC: `main` is still `ab54c61`, all four commits resolve, and every
line count below still holds.

Relocate any symbol with `git grep -n '<symbol>' <commit> -- src/wrap`.

`ContinuationMode` is defined in `src/wrap/paragraph/pending.rs` as a
`pub(in crate::wrap)` enum with the variants `Normalize`, `TightCodeSpan`, and
`VerbatimFlush`, deriving `Debug` and `PartialEq`. It is a field of
`PendingPrefix`, which `ParagraphState::pending_prefix` holds as an `Option`.

`src/wrap/continuation.rs` (302 lines) holds the handling:

- `apply_continuation_chunk`, a `pub(super)` function taking `text`,
  `source_line`, `hard_break`, `writer`, and `state`, returns `()`. It has four
  exits: the width-triggered verbatim emission (which itself has two shapes,
  one that flushes a buffer already in `VerbatimFlush` mode and one that takes
  the pending prefix out), no pending prefix, an empty chunk, and the
  fall-through after `apply_span_update`. Its three call sites are in
  `src/wrap/mod.rs` and `src/wrap/pending.rs`. It runs once per continuation
  source line while a prefix is pending.
- `apply_span_update` matches on `update_span_state`'s result and performs the
  effect: nothing, a split through `reopen_pending_span`, or a flush.
- `fn reopen_pending_span(writer, pending, split_at, new_len) -> bool`
  re-seeds the buffer after a close-and-reopen split, re-selects the mode
  (`TightCodeSpan` when the reopened opener sits at end of line, otherwise
  `Normalize`), and returns `true` when the reopened span is already closed. It
  has one call site.

`src/wrap/continuation/span_state.rs` (200 lines) holds the decision:

- `update_span_state`, a `pub(super)` function taking `continuation`,
  `continuation_offset`, and `pending`, returns a `SpanStateUpdate`:
  `StillOpen`, `ClosedAndReopened { split_at, new_len }`, or `Flush`. It has
  one call site.

The subtree emits nine `trace!` events on `main`. `mdtablefix` already depends
on `tracing` 0.1; its dev-dependencies include `rstest` 0.29, `rstest-bdd`
0.6.0 with `strict-compile-time-validation`, `googletest` 0.14,
`pretty_assertions` 1, `insta` 1.47, `proptest` 1.11.0, and `tracing-test` 0.2.
Its feature files live in `tests/features/`. S2 added a structured capture
subscriber at `src/process/buffer/transition_capture.rs` (354 lines), because
`tracing-test` captures formatted events and cannot show a span that records no
event. That module is private inside the private `process::buffer` module, its
items are `pub(super)`, it stores recorded values in a map keyed by field name
(so a second record of one field overwrites the first), and its driver calls
`process_stream_opts`.

Upstream's gates are `make check-fmt`, `make lint`, `make test`
(`cargo test --workspace --all-targets --all-features` plus doctests), and
`make verus`. Its `.cargo/config.toml` forces the `mold` linker and
`-Zthreads=8`, so any hosted build must install the pinned nightly and `mold`,
as upstream `ci.yml` does through its setup action with `install-mold: 'true'`.
No Verus proof and no Kani harness touches continuation handling.

### Budget survey

The 2.2.1 plan budgeted 480 documentation lines in Statelet and used 712; it
budgeted 1,000 code lines and 70 configuration lines upstream and used 1,056
and 80. None of the three overruns has a recorded approval; they were recorded
as findings. The cause in each case was missed scope: test-hygiene work after
review and two ADRs that the plan had not counted. The published spike is 1,102
insertions and 34 deletions over 8 files, of which 354 lines are the capture
subscriber that this plan reuses. The estimates in `Tolerances` assume about
1,000 new upstream code lines (about 60 for T1, 60 for T2, 800 for T3's tests,
properties, snapshot, and annotations, and 70 for T4) against a limit of 1,200.
In Statelet they assume about 60 code lines for the contract change against a
limit of 150, and about 800 documentation lines against a limit of 950: the
2.2.2 note at roughly the 2.2.1 note's 216 lines, the 2.2.3 note at roughly
twice that because it carries the mockup and the benchmark, one addendum, and
guide updates. Revision 3 removed a planned ADR and a contract module, and
added the mockup and benchmark text.

### Documentation and skills to consult

`docs/design.md` §§6.1, 11.1, 11.2, 11.7, 12, 13.6, and 13.7;
`docs/terms-of-reference.md` §7; ADRs 0002, 0003, 0004, 0008, 0009, and 0010;
`docs/documentation-style-guide.md` (the ADR template and amendment rule);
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
  conventions baseline are compared (roadmap 2.2.3; design §§11.2, 13.7).
- `REQ-measure`: build time and artefact size of the plain-`tracing` and
  conventions baselines are measured and recorded (roadmap 2.2.3; design §12).
- `REQ-exit`: the note chooses an exit and cites the evidence; a weak baseline
  stops the roadmap with "ship nothing" (roadmap 2.2.3; design §13.7; ADR 0003
  G1).
- `REQ-unmerged`: evidence comes from the real parser path on an unmerged
  branch, cited by full SHA (ADR 0009).

Gaps observed:

- `GAP-tick`: the exit-register contract rejects a completed gate task, which
  is the edit `mapsplice complete` makes.
- `GAP-protocol`: no benchmark protocol exists for the Phase 2 arms.
- `GAP-mockup`: nothing shows the proposed attribute on the code under study.
- `GAP-221-closure`: the 2.2.1 tick is unpublished.
- `GAP-comparator`: no commit holds the bare form design §13.7 names.

Trace links:

```plaintext
roadmap 2.2.2 -> REQ-continuation, REQ-ordinary-rust -> EP-M1, EP-M2 -> spike tests and gates
design 13.7 -> GAP-comparator, REQ-three-arm -> EP-M1 (T2) -> the bare-arm snapshot
roadmap 2.2.2, ADR 0004 S2 -> REQ-note-222 -> EP-M4 -> committed_state_name_notes_are_usable
ADR 0009 -> REQ-unmerged -> EP-M0, EP-M3, EP-M4 -> the addendum; gh api commit checks
roadmap 2.2.3, design 12 -> REQ-measure, GAP-protocol -> EP-M3, EP-M6 -> samples; benchmark table
roadmap 2.2.3, design 11.2 -> REQ-three-arm, GAP-mockup -> EP-M6 -> the 2.2.3 note's comparison
roadmap 2.2.3, ADR 0003 G1 -> REQ-exit, GAP-tick -> EP-M5, EP-M6 -> gate-binding tests; the note
roadmap 2.2.2 Requires 2.2.1 -> GAP-221-closure -> OD-6, EP-M0 -> roadmap line 2.2.1
```

## Verification plan

The work adds instrumentation to existing logic and one small document
contract. It introduces no new business rule in `mdtablefix`. The obligations
are therefore about *observation*: that what the trace says is true of what the
code did, and that observing changes nothing.

### Abstract model

Model one run of the wrapper, entered through `wrap_text`, as a sequence of
boundary calls. Each call `c` has a boundary name `n(c)`, the mode `m(c)` held
by the pending prefix at entry, and a return path `r(c)` drawn from the finite
set of that boundary's return paths. An *observation* of `c` is the span a
subscriber sees: its declared field names and the values recorded before it
closes. The label function `L` maps the three `ContinuationMode` variants to
three string literals. The outcome function `O` maps each `(n, r)` pair to a
label. For `update_span_state`, `r` is determined by the returned
`SpanStateUpdate` variant, so `O` factors through a projection `P` from
variants to labels. One return path of `apply_continuation_chunk` is a
fall-through whose outcome `apply_span_update` records on the boundary's own
span, so the outer outcome function ranges over the effect that helper produced
(`kept_buffering`, `split`, or `flushed`).

For the Statelet contract, model each gate `g` in `{G1, G2, G3}` with the
roadmap task number ADR 0003 binds it to, and the roadmap as the set of task
lines `mapsplice` recognizes, each with a number and a completion state.

### Invariants and lemmas

- `INV-label`: `L` is total and injective, and each label equals its variant's
  name. Establishes `REQ-note-222`.
- `L-projection`: `P` is total and injective over `SpanStateUpdate`'s three
  variants, ignoring payload.
- `INV-fidelity`: for every call, the recorded `transition.state.before` equals
  `L(m(c))` for the mode at *entry*, including calls whose body changes the
  mode.
- `INV-presence`: when every boundary span is enabled, every observed boundary
  span declares `transition.name`, `transition.state.before`,
  `transition.event`, and `transition.outcome`, and on every return path
  records the outcome exactly once, with the value `O(n(c), r(c))`. Under a
  subscriber that filters an inner boundary span while retaining an enabled
  ancestor, `Span::current()` may attribute that boundary's record to the
  ancestor (`AXIOM-tracing`); strict attribution is not claimed for that case,
  and the filtered-subscriber check of `INV-noninterference` asserts output
  equality only.
- `INV-vocabulary`: when every boundary span is enabled, across arbitrary
  inputs, every recorded outcome is a member of its boundary's closed label
  set. Under a subscriber that filters an inner boundary span while retaining
  an enabled ancestor, `Span::current()` may attribute that boundary's record
  to the ancestor (`AXIOM-tracing`), with an inner label such as `still_open`
  outside the ancestor's vocabulary; the vocabulary claim is not made for that
  case, and the filtered-subscriber check of `INV-noninterference` asserts
  output equality only (`D25`).
- `INV-noninterference`: for every input, the wrapper's output with a
  subscriber installed, including one that disables the inner spans, equals its
  output with no subscriber.
- `INV-preservation`: every test, snapshot, and Verus proof that passes at the
  base passes unchanged at each spike commit, and the text of the nine `trace!`
  invocations is unchanged.
- `INV-identity`: the captured observation sequence is byte-identical between
  T3 and T4, with no test file changed between S4′ and T4.
- `INV-gate-bound`: for every gate, the roadmap holds exactly one task line
  with the bound number, in either completion state. Closes `GAP-tick`.

One structural fact is recorded, not claimed as an invariant.
`update_span_state` and `reopen_pending_span` each have exactly one call site,
both beneath `apply_continuation_chunk`, and the second sits inside the
`ClosedAndReopened` arm. Span nesting therefore holds by construction; a
property over it could fail only if a call site were added. It is recorded by a
`git grep` transcript and shown once in the deterministic snapshot. It is false
for unit tests that drive an inner boundary directly, which produce a span with
no parent, so those tests assert no parent.

### Axioms (trusted, not verified here)

- `AXIOM-tracing`: `Span::current().record` reaches the instrumented function's
  own span when that span is enabled, and may reach an enabled ancestor when it
  is filtered. Source: `tracing` documentation and the `statelet::fields`
  module documentation. Dependent boundary: every `record` call.
- `AXIOM-entry`: `#[tracing::instrument]` evaluates its `fields(...)`
  expressions when the span is created, before the function body runs.
  Dependent boundary: `INV-fidelity`. Exercised by the mode-changing case.
- `AXIOM-attributes`: the resolved `tracing-attributes` accepts dotted and
  braced-constant field names (ADR 0008 states the minimum versions). `EP-M0`
  checks the resolved versions in `Cargo.lock`.
- `AXIOM-github`: a closed, unmerged pull request keeps its head commit
  reachable, and a `push` workflow runs from a branch that is not the default
  branch. Exercised by the `gh api` checks and by the run itself.
- `AXIOM-runner`: a hosted runner gives comparable conditions within one job.
  It is weak; the same-code control exercises it and bounds what may be claimed.
- `AXIOM-insta`: `insta` renders the same value to the same bytes.

### Methods per obligation

- Obligation: `INV-label` and `L-projection`. Method: exhaustive `rstest`
  tables (three rows each) plus a distinctness assertion. Rationale: the
  domains are finite and tiny. Artefact:
  `src/wrap/continuation_transition_tests.rs` on the spike, added at T3.
  Evidence: the focused test fails before the label helper exists and passes
  after. Non-vacuity: swapping two labels, or mapping two variants to one
  label, must fail the table; the mutation is applied, observed to fail, and
  reverted.
- Obligation: `INV-fidelity`. Method: `rstest` cases driving each boundary with
  a `PendingPrefix` in each of the three modes, including the two paths on which
  `update_span_state` changes the mode (a word joined directly to a closing
  fence selects the flush mode; a still-open chunk that also closes and reopens
  selects `VerbatimFlush`). Rationale: the entry mode is a three-valued finite
  input. Non-vacuity: recording the label after the body runs must fail the
  mode-changing cases.
- Obligation: `INV-presence`. Method: one `rstest` row per return path, with
  the row count fixed by `EP-M0` from the code as 13 in `D15`, asserting the
  full field set and a record count of one with `googletest` matchers. T1
  extends the capture subscriber to count records per field, because a map
  keyed by field name cannot show a double record. Rows include the empty-chunk
  exit, both shapes of the width-triggered exit, the defensive "no pending
  prefix" exit, whose test first asserts that the prefix is absent, the two
  `Flush` effects (`flushed` when the source broke the line or tail reflow was
  disallowed, `kept_buffering` otherwise), and the direct defensive drives of
  `reopen_pending_span` (`already_closed`, which probe 2 could not reach through
  `ClosedAndReopened`). `apply_span_update`'s own early return when
  `pending_prefix` is `None` is unreachable: `apply_continuation_chunk` checked
  the same field with no intervening mutation, so it has no row and the note
  lists it with the unreachable exits. Non-vacuity: deleting any one `record`
  call must fail exactly its row; adding a second record on one path must fail
  the count. The fall-through outcomes are recorded at one `record` call in
  `apply_span_update`, so deleting that call fails every fall-through row
  together; that shared failure is recorded as the limit of this non-vacuity
  check.
- Obligation: `INV-vocabulary` and `INV-noninterference`. Method: `proptest`
  over documents built from a weighted alphabet of constructed lines (a
  prefixed opener, a continuation that keeps the span open, one that closes it
  with and without a word joined to the closer, one that closes and reopens,
  and an over-wide continuation) with the wrap width as a generated parameter.
  Rationale: these hold over an open-ended input space. Oracle: the vocabulary
  is stated independently of the code, and is checked only under the capture
  subscriber with every boundary span enabled; under the outer-only subscriber
  an inner record can land on the enabled outer span with a label outside the
  outer vocabulary, so that check asserts output equality only (`D25`).
  Non-interference compares against a run under `Dispatch::none()`, which the
  2.2.1 note showed must be explicit because a process-global subscriber can
  otherwise leak in, and against a run under a subscriber whose level filter
  disables the inner spans. Non-vacuity: `proptest` has no built-in
  classification, so a companion test runs the same strategy through a manual
  `TestRunner` and counts transition spans, not cases: the `record_counts`
  helper increments a span count for each `is_transition()` span whose name is
  a boundary or whose `update_span_state` outcome is one of the three update
  labels, and a separate flag records whether any span carried the
  width-triggered `emitted_verbatim` outcome. The test fails if any required
  count is zero; adding an unlisted outcome label must fail the vocabulary
  property for every path the generator reaches. The counted keys are
  `apply_continuation_chunk`, `update_span_state`, `update:still_open`,
  `update:closed_and_reopened`, and `update:ready_to_flush`, and the
  width-triggered `emitted_verbatim` exit is checked by its own boolean flag;
  `reopen_pending_span` is counted but not required, and the direct-only paths
  are guarded by their return-path table rows (`D26`). These are span counts
  plus that flag, and the required set matches the test's assertion list; no
  case count is claimed. The generator builds documents from non-empty lines
  only and never produces an `empty_chunk`; that path is guarded by the direct
  return-path table row instead. A negative control that recorded an unlisted
  label on the `empty_chunk` path passed the vocabulary property and failed
  `chunk_return_paths_record_the_field_set::case_4`, which is recorded as the
  explicit exception in `D22` rather than a waived path. Regression files are
  committed if `proptest` writes any.
- Obligation: `INV-preservation`. Method: the unchanged upstream suite,
  `make test` and `make verus`, at the base and at each new commit; and a
  mechanical comparison of the `trace!` invocations extracted from the three
  continuation source files at the base and at T4, which must be identical.
  Non-vacuity: the suites already fail on behaviour change, and no expectation
  may be edited (a tolerance trigger); the extraction is shown to find nine
  invocations at the base, and altering one field key must make the comparison
  differ.
- Obligation: `INV-identity`. Method: one `insta` snapshot of the observation
  sequence for a deterministic document, created at T3 and required
  byte-identical at T4, with `git diff --stat <S4′> <T4>` showing no test or
  snapshot file. The tests keep hand-typed literal field names, so the
  constants are checked against an independent spelling. Rationale: a rendered
  sequence across arms is exactly the multivariant consistency a snapshot is
  for. Non-vacuity: a semantic assertion beside the snapshot checks that it
  contains every boundary name and each `SpanStateUpdate` outcome, so an empty
  or truncated snapshot cannot pass. T2 has its own small snapshot of the bare
  form, replaced at T3; that replacement is the red-to-green step of T3, not an
  identity claim.
- Obligation: `INV-gate-bound`. Method: `rstest` cases over fixture roadmaps.
  Accepted: the bound task open; the bound task completed; and the bound task
  completed with a done marker appended to its title, as
  `mapsplice complete --suffix` writes it. Rejected: the bound task absent, and
  the bound task renumbered. Rationale: the rule is a small finite table.
  Artefact: `tests/v0_1_exit_register_contract.rs` and `support.rs`. Evidence:
  the completed-task case fails before the change, because the contract rejects
  any completed gate task, and passes after; the live-document test stays green
  throughout. The existing test `gate_bindings_reject_ticked_roadmap_task`
  asserts the rule being removed, so it is replaced by the acceptance case;
  this is a deliberate change of an expectation in Statelet, not an edit made
  to obtain a pass. Non-vacuity: the absent and renumbered cases must still
  fail, each for its own message.
- Obligation: the three roadmap readers agree with `mapsplice`. Method: a
  one-off audit in `EP-M5`, not a test. For the live roadmap, compare the task
  numbers and completion states each reader recognizes with
  `mapsplice export docs/roadmap.md`, and repeat on a scratch copy in which one
  gate task has been completed with a suffix. Record the comparison in
  `Artefacts and notes`. A reader is changed only if it disagrees. Rationale: a
  standing test would need `mapsplice` in continuous integration (`D14`).

Coverage summary against the test brief. Happy paths: each boundary's ordinary
return paths and the decided-and-ticked gate. Unhappy paths: the gate rejection
cases, the defensive exit, and the negative controls. Edge cases: the empty
chunk, both width shapes, a filtered inner span, and the mode-changing paths.
End-to-end tests are not added: no command-line behaviour, output, or
integration contract changes, and upstream's existing end-to-end suite must
pass unchanged, which is `INV-preservation`. Statelet gains no snapshot test:
`insta` is not a dependency there and nothing it produces is multivariant
output.

### Formal verification decision

No Verus proof and no Kani harness is planned (`D4`). The proof-sketch-first
exercise above was carried out before choosing the implementation, and it shows
why. `L` and `P` are total matches over three variants: the compiler's
exhaustiveness check and a three-row table already cover every input, and a
Verus lemma would restate the definition. The remaining upstream obligations
relate string processing to what a `tracing` subscriber observes; `tracing`
dispatches through atomics and thread-locals, which Kani sequentializes and
Verus does not model, so a proof would cover a model of the code, not the claim.
`INV-gate-bound` is a finite table over documents, with no unbounded domain.
The design review examined this decision independently and agreed that no pure
kernel in scope merits either tool.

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
`tests/features/continuation_transition_fields.feature`. The last scenario is
observable through the public `wrap_text` function and is bound under `tests/`.
The first two read the crate-private capture and are bound in-crate; the
`EP-M0` probe passed, so they are not mapped to `rstest` cases (`D9`). They
serve `REQ-continuation` and `REQ-note-222` in `EP-M1`.

```gherkin
Feature: Continuation handling reports its transition boundaries
  Scenario: A continuation line that keeps a code span open
    Given a checklist item whose inline code span is still open at end of line
    When the next source line continues the span without closing it
    Then the continuation boundary reports the mode it held on entry
    And the span-state boundary reports that the span is still open

  Scenario: A continuation line that closes one span and opens another
    Given a checklist item whose inline code span is still open at end of line
    When the next source line closes that span and opens a new one
    Then the span-state boundary reports a close-and-reopen outcome
    And a reopen boundary is reported beneath the same continuation boundary

  Scenario: Observation does not change the formatted output
    Given a document with a code span that crosses three source lines
    When it is wrapped with and without a subscriber installed
    Then both runs produce the same lines
```

For Statelet, no feature file is proposed for `EP-M5`: the contract's existing
tests are `rstest` cases over documents, and the rule is a truth table with no
user-facing workflow.

## Benchmark protocol

The benchmark answers one question for the `G1` decision: what does an adopter
pay, and what do they get, for each way of marking these boundaries? It has
five columns. B is the undecorated base. P is the bare plain-`tracing` commit
T2. F is the documented-fields commit T3. C is the conventions commit T4. M is
the mockup, a patch over T4 (`D12`). The headline reading is C against B and C
against M; P and F show where C's cost and benefit come from.

Every cell is either *observed*, with the command that produced it recorded
beside the table, or *predicted*, and marked so. Every M cell is predicted
except its line counts, which are observed by applying the patch in a scratch
checkout and running `git diff --numstat`. The subject is the three
continuation boundaries only.

Adoption friction is the cost of going from B to the arm:

| Measure                        | How it is read                                                    |
| ------------------------------ | ----------------------------------------------------------------- |
| Production lines changed       | `git diff --numstat <base> <arm>` over the three production files |
| Annotation lines per boundary  | Attribute lines plus `record` lines, counted by a recorded `grep` |
| Handwritten `record` sites     | `git grep -c 'record(' <arm>` over the three files                |
| Local helpers written          | Each `impl` and function added for labels, listed by name         |
| Packages added to `Cargo.lock` | Package count difference between `<base>` and `<arm>`             |
| Concepts an adopter must know  | Count of ticked rows in the fixed checklist below                 |
| Failed gate runs before green  | Read from the `EP-M1` and `EP-M2` logs; not available for M       |

*Table 3: Adoption-friction measures.*

The concept checklist is fixed now so that it cannot be tuned to an arm: the
`instrument` attribute; `skip_all`; the `fields(...)` syntax; an empty field
with a late `record`; dotted field names; braced constant field names; the
`StateName` trait; the `statelet::fields` constants; the `transition`
attribute's argument grammar; and an outcome projection function.

Observability is what a reader of the trace can answer. The same deterministic
document is wrapped under the capture subscriber for each compiled arm, and
under upstream's existing formatted-event capture for every arm. The capture
subscriber's `event` callback is empty, so its capture is span-only; the base
has no spans, and the nine `trace!` events keep their text at every arm. Each
question is scored `yes`, `partly`, or `no`, with the captured line that
justifies the score, in two readings for P, F, and C: span-only, and combined,
which reads the formatted-event capture and the span capture together. The base
column is its event output in both tables.

1. Which boundary handled this continuation line?
2. Which mode did the pending prefix hold on entry?
3. What did the boundary decide: keep buffering, split, flush, or emit
   verbatim?
4. Did the mode change during the call, and to what?
5. Why was verbatim mode selected?
6. Which source line was involved?
7. Can every transition record be selected by one field-name predicate, with
   no knowledge of function names?
8. Does a call that makes no decision, such as an empty chunk, still leave a
   record?

Three counts accompany the scores: the number of distinct spellings of the mode
key in the captured output; the share of boundary return paths whose outcome is
visible; and the number of fields per transition record. For M, observability
is predicted to equal C exactly, because ADR 0010 requires a byte-identical
capture; the note states that as a prediction and as a finding in its own
right, since it means the attribute adds no observability.

Maintenance burden is the cost of living with the arm. Six change scenarios are
applied to each compiled arm as throwaway edits in a scratch checkout, and by
inspection of the patch for M:

1. Add a fourth `ContinuationMode` variant.
2. Add a return path to `update_span_state`.
3. Rename the function `reopen_pending_span`.
4. Statelet renames the `transition.outcome` field.
5. Annotate a fourth boundary, `apply_span_update`.
6. Remove the annotations and return to B.

For each scenario the table records the number of places that must be edited
and, for the places a maintainer could forget, how each omission surfaces: as a
compiler error, as a test failure, or not at all. An omission that surfaces
nowhere is the cost that matters most, because it is how a trace drifts from
the code. Two static counts are added: string literals that name a field or an
outcome in production code, and the lines each boundary function has left
before the 70-line lint limit.

Build time and artefact size are reported beside these as roadmap 2.2.3
requires, for B, F, and C, by the method of `D8`. They are not available for M.

A mockup shows benefits and hides costs. The note therefore lists, on M's side
and as unmeasured, never as zero: the build cost of a procedural macro and its
dependencies; the quality of its error messages; the effort of reading an
expansion when a trace is wrong; editor support for expressions inside
attribute arguments; and the standing cost to Statelet of maintaining a macro
crate. The note also states which of M's predicted gains depend on syntax that
design §6 does not yet define.

## Plan of work

### `EP-M0` preflight, probes, and prerequisites

Assigned: `REQ-unmerged`, `GAP-221-closure`, `D1`, `D2`, `D3`, `D9`. In
Statelet, carry out `OD-6`, and land the ADR 0009 addendum of `D2` (it may ride
in the closure pull request or its own small one); nothing is pushed upstream
before it merges. Then fetch `leynos/mdtablefix` into a scratch clone under
`/tmp`, confirm the four published SHAs resolve, re-read upstream `main` and
the line counts in `Context and orientation`, and repeat the drift check across
the whole tree, noting which paths outside `src/` changed. Create the local
branch at S2. Answer five questions with throwaway edits that are discarded,
recording each transcript in `Artefacts and notes`:

1. Does `fields(transition.state.before = ...)` evaluate at span creation and
   borrow the `&mut PendingPrefix` argument cleanly on `update_span_state` and
   `reopen_pending_span`; and on `apply_continuation_chunk`, can the entry mode
   be given as an `Option` so the defensive exit leaves the field unrecorded?
2. How many return paths does each boundary have, what is the closed outcome
   vocabulary, and can `apply_span_update` record the outer boundary's outcome
   through `Span::current()` with no signature change? Fix the labels and the
   row count for `INV-presence`.
3. What is the smallest `#[cfg(test)]` route by which tests under `src/wrap`
   reach the capture subscriber: a `#[cfg(test)]` re-export from
   `process::buffer` with its items widened to `pub(crate)`, and a new driver
   that calls `wrap_text`? Confirm no production item's visibility changes.
4. Does an in-crate `rstest-bdd` scenario compile under
   `strict-compile-time-validation`?
5. Does the measurement workflow file pass upstream's `make lint` and its
   workflow-contract suite, and which setup steps does it need to install the
   pinned nightly and `mold` with the compiler cache disabled?

Also record the Statelet pin in S3 and whether it still builds, the resolved
`tracing-attributes` version, and that `make check-fmt`, `make lint`,
`make test`, and `make verus` pass at S2 before any change. Go or no-go: any
probe that would breach a tolerance stops the work.

### `EP-M1` plain-`tracing` arms on continuation handling

Assigned: `REQ-continuation`, `REQ-ordinary-rust`, `GAP-comparator`,
`INV-label`, `L-projection`, `INV-fidelity`, `INV-presence`, `INV-vocabulary`,
`INV-noninterference`, `INV-preservation`.

T1 is test-only: it makes the capture subscriber reachable from `src/wrap`
tests by the route `EP-M0` chose (probe 3: a `#[cfg(test)]` re-export from
`process::mod`, `pub(crate)` on the test-only module and its items), adds
per-field record counting and a `wrap_text` driver, updates the module
documentation that says the helper is local to `src/process/buffer/`, and
changes no expectation.

T2 is the bare arm (`D11`). Red: a small capture test and snapshot expecting a
span per boundary with one `mode` field; it fails because no span exists. Green:
`#[tracing::instrument(level = "trace", skip_all, fields(mode = ?...))]` on
each boundary, using the derived `Debug` and nothing else.

T3 is the documented-fields arm. Red: add
`src/wrap/continuation_transition_tests.rs`, the property module, the
classification test, the feature file with its bindings, and the sequence
snapshot; the focused tests fail because the `transition.*` fields are absent.
Green: replace the bare fields with the four dotted literal names (`D15`), add
one `Span::current().record` per return path, a local inherent `label` on
`ContinuationMode`, and a local function projecting `SpanStateUpdate` to its
outcome label. Refactor only if a lint requires it, within tolerance. Apply the
negative controls of `Verification plan`, observe each fail, and revert each.
Run the upstream gates at T1, T2, and T3.

### `EP-M2` Statelet conventions arm

Assigned: `INV-identity`, `REQ-unmerged`. Cherry-pick S3 and then S4, giving
S3′ and S4′. If either does not apply cleanly, stop and record the conflict; do
not resolve it by editing a published change's content. Run the upstream gates
at S4′. T4 then replaces the inherent `label` with
`impl statelet::StateName for ContinuationMode` and the dotted literals in the
continuation attributes and `record` calls with the braced `statelet::fields`
constants. No test or snapshot file changes. Run the upstream gates at T4.

### `EP-M3` publication and measurement run

Assigned: `REQ-measure`, `GAP-protocol`, `REQ-unmerged`. With `OD-5` (a), add
commit H: one workflow file, triggered by `push` to the spike branch only,
running on `ubuntu-latest`. It installs the pinned nightly and `mold` as
`EP-M0` established, asserts that `RUSTC_WRAPPER` is empty, and checks out four
directories: the base twice (the second is the same-code control), T3, and T4.
For each it runs `cargo fetch --locked` and one full debug build, recording
that cold time for context only. It then takes at least five timed samples per
directory, in alternating order, of rebuilding only the affected crates over
warm dependencies; and it builds each once with `--release --locked` and
records the byte sizes of the `mdtablefix` binary and library. It prints every
sample. H changes no source and is cited as a measurement harness, not as a
comparison arm; it must pass upstream's gates like any other commit.

Push the branch once, open one draft pull request titled as a spike that must
not merge, and wait for the push-triggered measurement run and the
`pull_request` checks. Record every check, run identifier, and sample. Then
close the pull request unmerged. If a hosted check fails for a reason in the
spike, repair it with a hygiene commit and one further push, and record both
runs. Under `OD-5` (b) or (c), H is omitted and the same commands are run by
hand, with the environment recorded.

Interpretation is fixed in advance: report medians and ranges; a difference
between two arms at or below the range of the same-code control is "not
distinguishable"; nothing is measured against the §11.7 macro budget, which
belongs to Phase 4.

With the commits frozen, fill the observed cells of `Benchmark protocol` for B,
P, F, and C: run each recorded command, capture the deterministic document
under each arm, and apply the six change scenarios in a scratch checkout,
discarding each edit after counting. Nothing from this step is pushed.

### `EP-M4` the 2.2.2 validation note

Assigned: `REQ-note-222`. In Statelet, create
`docs/validation-notes/2.2.2-mdtablefix-continuation.md` by copying the fenced
block from the template. The heading carries "(unmerged spike)". Fill the
register from the base as `OD-3` directs, then add the sections the 2.2.1 note
established: `Observations`, `Comparison`, `Diagnostic questions`,
`Field-name form`, `Identifier pressure`, and `Findings against`.

`Comparison` reports churn per step from `git diff --numstat` for base to T2,
T2 to T3, and S4′ to T4, annotation lines per boundary against body lines,
`record` sites, repeated attribute lines, and literals removed or moved. It
cites S3′ and S4′ beside S3 and S4 as content-identical replays, and says which
hosted checks attest a merge result. `Diagnostic questions` compares the base,
T2, T3, and T4. `Identifier pressure` answers whether any consumer needed
equality, ordering, stability, or compact encoding of a label, and records that
the contract has no after-state field although the mode changes on two paths
inside `update_span_state`. `Findings against` answers the 2.2.1 questions
again and adds: did T3 unify the three spellings of the mode key, or merely sit
beside the nine events; what did T3 add over T2, and T4 over T3; and is the
defensive exit's unreachability a sign that the boundary was drawn in the wrong
place?

Update `docs/contents.md` and add one sentence to `docs/design.md` §12 pointing
at the note. Verify each cited SHA through `gh api`. Complete roadmap 2.2.2 with
`mapsplice complete` once the gates pass and the 2.2.1 completion is on `main`
or beneath this branch. `EP-M5` must be on `main` or beneath this branch only
for 2.2.3; completing 2.2.2 does not touch a gate task. This is the first
implementation pull request.

### `EP-M5` the roadmap contract aligns with `mapsplice`

Assigned: `GAP-tick`, `INV-gate-bound`, `D14`. This milestone depends on
nothing upstream and may land before `EP-M1`. Red: replace
`gate_bindings_reject_ticked_roadmap_task` with a case asserting that a
completed gate task is accepted, and add the case with a done marker; both fail
because `check_gate_tasks` requires an open checkbox. Green: change
`check_gate_tasks` to accept `- [ ]` or `- [x]` before the bound number,
followed by a literal dot and space, which is how `mapsplice` recognizes a
task. Reword its message to say the task is absent and to name the repair:
restore the task, or update ADR 0003's gate table if the roadmap was
renumbered. Update the doc comment that says each gate resolves to a "live,
unticked" task. `support.rs` must not grow.

Then run the reader audit of `Verification plan` and record it. Update
`docs/developers-guide.md` under "V0.1 exit-register contract": a bound task
may be open or completed, the binding stays numeric and why, and roadmap
completion is made with `mapsplice complete`. Correct the footnote exception in
`docs/documentation-style-guide.md`, after confirming with the scratch check in
`Concrete steps` that the `mapsplice` in use accepts footnotes; if it does not,
leave the exception and record why. No ADR is added or amended. This is the
second implementation pull request.

### `EP-M6` the mockup, the benchmark, and the Phase 2 exit decision

Assigned: `REQ-three-arm`, `REQ-exit`, `GAP-mockup`, `D12`, `D13`, `OD-10`.
Write the mockup as a patch over T4 covering all three boundaries, using the
revised grammar (`state = <expr>`, `event = <expr>`, explicit `outcome =` or
`span =`), TRACE default, function-name default, and explicit fallibility only
where needed. Apply it in a scratch checkout only, record `git diff --numstat`,
and discard the checkout; do not build it. Fill M's column of
`Benchmark protocol`, marking each predicted cell.

Prepare `docs/validation-notes/2.2.3-phase-2-exit.md`, unmarked (`D7`). Its
first section is a concise comparison in Simplified Technical English, readable
in five minutes by a competent Rust developer. For each of the three functions
(`apply_continuation_chunk`, `update_span_state`, `reopen_pending_span`) it
shows four code listings: the original undecorated implementation, handwritten
structured tracing, Statelet conventions and constants, and the proposed macro
implementation. Supporting helpers appear beside the code they serve; no
listing uses ellipses. A compact comparison table covers attribute lines,
handwritten recording sites, additional helper functions, repeated field names,
repeated outcome labels, required developer-supplied arguments, diagnostic
information gained or lost, changes required when a new return path is
introduced, and omissions the compiler or tests cannot detect. Measured results
are separated from predictions: a non-compiling mock-up establishes neither
compilation cost, diagnostic quality, nor semantic correctness.

The unit-returning `apply_continuation_chunk` has several semantically distinct
exit paths the return value cannot distinguish. The note evaluates practical
explicit-outcome approaches, including a small companion macro or helper, shows
the complete resulting body for each credible approach, and accounts for the
attribution fault when a filtered inner span lets a late `Span::current()`
record land on the enclosing span. It evaluates the cost of changing the
production return type explicitly rather than requiring it.

After that section, the supporting sections hold the arms and their SHAs, the
full mockup patch, the benchmark tables with the command behind every observed
cell, the costs the mockup cannot show, the build-time and size samples with
the same-code control, the design §13.7 test stated as a question (do
`StateName`, the field constants, and local helpers add more than a little over
plain `#[tracing::instrument]`?) with evidence for and against, the status of
ADR 0010's prototype (not built; its continuation run remains owed now that the
decision is to continue), the implementer's recommendation, labelled as such,
and a `Decision` section left for the owner. Commit inventories, hashes,
detailed benchmark procedures, and reproduction instructions move to
appendices. Present it and stop for `OD-9`; the owner answered on 2027-01-02
(`D40`), so the note now records the decision and the assessments (`D41`) and
marks the `Stop: E1` recommendation superseded (`D44`).

Record the `OD-9` decision and the owner's four assessments in the note,
complete roadmap 2.2.3 with `mapsplice complete`, and update the guides in one
commit (`D44`). Update `docs/design.md` §12 (the deferral sentence becomes a
pointer to the result), `docs/users-guide.md` (the sentence that says the real
integration baseline "starts at roadmap task 2.2.1" states where the result is,
using no new fenced block), `docs/validation-notes/README.md` and
`docs/repository-layout.md` (each says every note declares a marker; add that a
gate-decision note is unmarked), `docs/contents.md`, and ADR 0010 (an addendum
recording the `Continue: provisional E3` decision and the six additional
prototype requirements, `D42`). The owner's `OD-9` rationale makes equivalent
diagnostic information an expected correctness property; the conflict with
design §12's pass criterion is recorded for owner review (`D43`), and no gate
text is weakened. Because the decision is not `Stop: E1`, the later roadmap
phases stay; the next evidence is the `wireframe` second validation example
(roadmap 3.1) and then the ADR 0010 prototype exercised against the real
validation examples, with the `OD-9` additional requirements and revised
evaluation criteria, proceeding through the existing roadmap gates in
dependency order under its own ExecPlan (`D44`). This is the third
implementation pull request.

## Milestones and plateaus

- `EP-M0`: prerequisites merged, probes answered, nothing pushed upstream.
  Advances `REQ-unmerged`; closes `GAP-221-closure` when its pull request
  merges. Evidence: five probe transcripts, baseline gate logs, the addendum.
  Conformance: ADR 0009's accepted text unchanged; `D3` and `D9` confirmed or
  revised. Recovery: delete the scratch clone. Compatibility: none.
- `EP-M1`: the local branch holds T1 to T3 with upstream gates green.
  Discharges `REQ-continuation`, `REQ-ordinary-rust`, and `GAP-comparator`.
  Evidence: red and green transcripts for T2 and T3, negative-control
  transcripts, the classification counts, gate logs. Conformance: signatures
  unchanged; `trace!` text unchanged; no Statelet dependency. Recovery: the
  branch is local; reset to S2. Compatibility: none.
- `EP-M2`: the local branch holds S3′, S4′, and T4. Discharges `INV-identity`.
  Evidence: `git diff --stat <S4′> <T4>`, the byte-identical snapshot, gate
  logs at S4′ and T4. Conformance: Statelet arrives only at S3′. Recovery:
  reset to T3. Compatibility: none.
- `EP-M3`: the spike is published once and frozen, with samples retained.
  Discharges `REQ-measure` and `REQ-unmerged`. Evidence: run identifiers, the
  samples, the closed pull request. Conformance: nothing merged upstream.
  Recovery: before the push, reset; after it, add a hygiene commit and never
  rewrite; a noisy run is recorded, not discarded, and may be repeated by
  re-running the workflow.
- `EP-M4`: the 2.2.2 note is merged and roadmap 2.2.2 is ticked. Discharges
  `REQ-note-222`. Evidence: `committed_state_name_notes_are_usable` passes;
  `make check-fmt`, `make lint`, `make test`, `make markdownlint`, and
  `make nixie` pass; `gh api` echoes each SHA. Recovery: revert the
  documentation commits; if a SHA is unreachable, stop and restore reachability
  through the owner before merging.
- `EP-M5`: the contract accepts a completed gate task and the live suite is
  green with every gate task still open. Closes `GAP-tick`. Evidence: red then
  green for the acceptance cases; the absent and renumbered rejections still
  pass; the reader audit. Conformance: no ADR changed. Recovery: revert the
  commit; the roadmap is untouched. Compatibility: none; the contract is a
  private test surface.
- `EP-M6`: the mockup, the benchmark, and the decision are on the record and
  roadmap 2.2.3 is completed. Discharges `REQ-three-arm` and `REQ-exit`; closes
  `GAP-mockup` and `GAP-protocol`. Evidence: the note, with a command behind
  every observed cell; the full gates. Recovery: revert the closing commit; the
  note's decision and the completion leave together.

## Concrete steps

Statelet gates, from the worktree root, run sequentially and delegated to the
scrutineer agent where available. `pipefail` keeps a failed gate from appearing
to pass through `tee`.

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
Red (EP-M5):   cargo nextest run --test v0_1_exit_register_contract -E 'test(gate_bindings)'
               -> the completed-task cases fail: the contract requires an open checkbox
Green (EP-M5): the same command -> all gate-binding cases pass
Note (EP-M4):  cargo nextest run --test state_name_consumption_contract \
               -E 'test(=committed_state_name_notes_are_usable)' -> pass
```

Roadmap completion, previewed before it is applied. The environment variable
makes the preview safe even if a configuration file enables in-place writes:

```bash
MAPSPLICE_IN_PLACE=false mapsplice complete docs/roadmap.md 2.2.2 > /tmp/roadmap-preview.md
diff -u docs/roadmap.md /tmp/roadmap-preview.md    # expect one line: the marker
mapsplice --in-place complete docs/roadmap.md 2.2.2
MAPSPLICE_IN_PLACE=false mapsplice export docs/roadmap.md > /dev/null && echo parses
```

The footnote check for `EP-M5`, in a scratch directory:

```bash
printf '%s\n' '## 1. P' '' '### 1.1. S' '' '- [ ] 1.1.1. Task.[^1]' '' '[^1]: Ref.' > fn.md
MAPSPLICE_IN_PLACE=false mapsplice complete fn.md 1.1.1 > /dev/null && echo accepted
```

Upstream gates, from the scratch clone of `leynos/mdtablefix`, at the base, at
S2, and at each of T1, T2, T3, S4′, T4, and H:

```bash
set -o pipefail
make check-fmt 2>&1 | tee /tmp/check-fmt-mdtablefix-spike.out
make lint 2>&1 | tee /tmp/lint-mdtablefix-spike.out
make test 2>&1 | tee /tmp/test-mdtablefix-spike.out
make verus 2>&1 | tee /tmp/verus-mdtablefix-spike.out
```

Focused upstream commands; replace each name with its commit from the table in
`Artefacts and notes`:

```plaintext
Red (T3):      cargo test --lib continuation_transition -> fails: no transition.* field is captured
Green (T3):    the same command -> passes; the snapshot is written and reviewed once
Identity:      git diff --stat <S4′> <T4> -- '*.snap' 'src/**/*tests*.rs' 'tests/' -> prints nothing
Call sites:    git grep -n 'update_span_state(\|reopen_pending_span(' <T4> -- src -> one call each
Reachability:  gh api repos/leynos/mdtablefix/commits/<commit> --jq .sha -> echoes the commit
```

The `trace!` comparison for `INV-preservation`, run once for the base and once
for T4, whose two outputs must be identical:

```bash
for f in src/wrap/continuation.rs src/wrap/continuation/spacing.rs \
    src/wrap/continuation/span_state.rs; do
  git show "$REV:$f" | awk '/trace!\(/,/\);/'
done
```

Measurement commands for `EP-M3`, in a directory holding one arm's checkout,
after `cargo fetch --locked` and one full `cargo build --locked`:

```bash
cargo clean -p mdtablefix    # for T4, also: cargo clean -p statelet
start=$(date +%s.%N)
cargo build --locked
end=$(date +%s.%N)
echo "sample $(echo "$end - $start" | bc)"
```

and, once per arm:

```bash
cargo build --release --locked
stat -c '%n %s' target/release/mdtablefix target/release/libmdtablefix.rlib
```

This Cargo nightly writes the library rlib to
`target/release/build/mdtablefix/<hash>/out/libmdtablefix-<hash>.rlib`, so on
this toolchain the library size is read by locating it with
`find target/release -name 'libmdtablefix-*.rlib'`.

Upstream sets `embed-metadata = false`, so the library's size excludes its
metadata; the note says so. On this host the timing is confounded by compile
admission and the shared cache, and `RUSTC_WRAPPER` must not be unset; that is
why `OD-5` recommends a hosted runner.

Mockup size for `EP-M6`, in a scratch checkout of T4 that is deleted afterwards
and never built:

```bash
git apply /tmp/mockup.patch
git diff --numstat -- src/wrap
```

## Validation and acceptance

Task 2.2.2 is done when all of these hold:

- Upstream `make check-fmt`, `make lint`, `make test`, and `make verus` pass at
  T1, T2, T3, S4′, T4, and H, with no existing expectation edited.
- The focused continuation tests failed before the fields were added and pass
  after; each negative control in `Verification plan` was observed to fail and
  was reverted (the `empty_chunk` unlisted-label control fails its direct
  return-path table row rather than the vocabulary property; `D22`); the
  classification test reports a non-zero span count for the required keys
  `apply_continuation_chunk`, `update_span_state`, `update:still_open`,
  `update:closed_and_reopened`, and `update:ready_to_flush`, checks the
  width-triggered `emitted_verbatim` exit through its separate boolean flag
  rather than a span count, and does not require `reopen_pending_span` or count
  cases; the direct-only paths are guarded by their return-path table rows
  (`D26`).
- `git diff --stat <S4′> <T4>` shows no test or snapshot file, and the `trace!`
  comparison is identical.
- The note passes `committed_state_name_notes_are_usable`, cites only full
  SHAs that `gh api` resolves, and answers every `Findings against` question.
- Statelet's gates pass and roadmap 2.2.2 is ticked, with 2.2.1 ticked beneath
  it.

Task 2.2.3 is done when all of these hold:

- Every build-time and size sample is in the note, with the same-code control
  and the environment, reported under the rule fixed in `EP-M3`.
- The mockup covers all three boundaries, every mockup block is labelled, and
  no mockup text exists as source on any branch.
- Every benchmark cell is observed with its command recorded, or marked
  predicted; the costs the mockup cannot show are listed.
- The completed-task cases went red then green, the absent and renumbered
  rejections still pass, and `make test` passes both with every gate task open
  and with task 2.2.3 completed.
- The owner's decision is recorded in the note, and roadmap 2.2.3 is completed
  in the same commit by `mapsplice complete`, whose diff is one line.

Quality criteria: tests as above; verification obligations discharged as
listed, none by proof; lint and type checks clean with no new `#[expect]`
unless recorded as a finding; no performance threshold beyond recording the
measurements; no security surface changes.

Human-only or host-only checks, kept separate from the ordinary gates: the
owner's readings and the `G1` decision (`OD-9`); the measurement run if `OD-5`
(b) is chosen; and publishing the 2.2.1 closure if `OD-6` (c) is chosen.

## Idempotence and recovery

Every Statelet step is a documentation or test edit and can be repeated or
reverted by commit. The scratch clone can be deleted and recreated at any time
before the push in `EP-M3`. That push is the one irreversible step: after it, a
mistake is corrected by a further commit, never by rewriting, and the note
cites whichever commit is then the tip. If a cherry-pick fails, abort it with
`git cherry-pick --abort` and escalate. If a `gh api` reachability check fails,
do not merge the note; ask the owner to restore a ref for the commit. If the
draft pull request reports a merge conflict with upstream `main`, the
`pull_request` checks do not run; record that, and rely on the push-triggered
run and the local gates, which attest the commits themselves. If the owner
chooses `Stop: E1 ship nothing`, no later task is started and nothing already
merged is removed.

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
$ git grep -n 'update_span_state(\|reopen_pending_span(' -- src
src/wrap/continuation.rs:166:    match update_span_state(text, continuation_offset, pending) {
src/wrap/continuation.rs:170:            if reopen_pending_span(writer, pending, split_at, new_len) {
src/wrap/continuation.rs:230:fn reopen_pending_span(
src/wrap/continuation/span_state.rs:110:pub(super) fn update_span_state(
```

New spike commits, filled in as they are created:

| Name | Commit    | Contents                                             |
| ---- | --------- | ---------------------------------------------------- |
| T1   | `99293e7` | Test-only: capture reach, record counts, driver      |
| T2   | `1b42ede` | Bare plain `tracing`: one `mode` field per boundary  |
| T3   | `b6581b3` | Documented fields, outcomes, local helpers; no crate |
| S3′  | `0f3ac4d` | Replay of S3                                         |
| S4′  | `53eab8a` | Replay of S4                                         |
| T4   | `55f4e78` | `StateName` and `statelet::fields` on continuation   |
| H    | `8877137` | Measurement workflow only                            |
| Hy.  | `84fd5cb` | Hygiene: release-size lookup and CodeScene findings  |

*Table 2: New spike commits.*

### `EP-M0` probe transcripts

All probes ran in the scratch clone `/tmp/mdtablefix-spike-22` on
`statelet-2-2-continuation-baseline` at `596a0dc` with throwaway edits that
were reverted; the tree was clean at `596a0dc` afterwards. Full diffs are in
`/tmp/probe-ep-m0/` and are not committed.

Prerequisites, 2026-12-24 20:55 UTC:

```plaintext
$ git -C /tmp/mdtablefix-spike-22 rev-parse HEAD origin/main
596a0dc329a62eae8f0ce85764ad24632a51089e
ab54c6116d3e2b3f90fc6bb565b4323c1ff6046d
$ git cat-file -t 15463fb 596a0dc 134e9ad d921e8c   # all: commit
$ git diff --stat 15463fb ab54c61 -- src/wrap src/process Cargo.toml Cargo.lock rust-toolchain.toml Makefile test-macros
(empty)
$ git diff --name-only 15463fb ab54c61 | wc -l
58
$ gh api repos/leynos/mdtablefix/commits/<each of the four>   # all resolved
$ gh api repos/leynos/statelet/commits/ea3fbbdfaac14f999d2f04a40af1da0c290ec898
ea3fbbdfaac1 Document the conventions-only usage pattern (2.1.3) (#217)
$ grep -A1 'name = "tracing-attributes"' Cargo.lock
name = "tracing-attributes"
version = "0.1.31"
```

S2 baseline gates, before any change (`make check-fmt`, `make lint`,
`make test`, `make verus`):

```plaintext
check-fmt: rc=0, 53 files left unchanged                     (/tmp/probe-ep-m0/s2-check-fmt.out)
lint:      EXIT_STATUS=0 DURATION=549s                       (/tmp/lint-mdtablefix-spike-22-statelet-2-2-continuation-baseline.out)
test:      EXIT_STATUS=0 DURATION=1091s, 72 suites, 3273 passed, 0 failed, 21 ignored
           (/tmp/test-mdtablefix-spike-22-statelet-2-2-continuation-baseline.out)
verus:     EXIT_STATUS=0, 234 verified, 0 errors             (/tmp/verus-mdtablefix-spike-22-statelet-2-2-continuation-baseline.out)
```

Statelet pin in S3:

```plaintext
statelet = { git = "https://github.com/leynos/statelet", rev = "ea3fbbdfaac14f999d2f04a40af1da0c290ec898" }
$ git cherry-pick -x 134e9ad   # onto S2 in a throwaway branch
$ cargo check --all-targets --all-features   # rc=0, Finished in 3m 15s (/tmp/probe-ep-m0/probe-s3-check.out)
```

Probe 1: `fields(...)` evaluation and borrowing, and the `Option` entry mode.
Three `#[tracing::instrument(level = "trace", skip_all, fields(...))]`
attributes were added to `apply_continuation_chunk`, `reopen_pending_span`, and
`update_span_state`, with `transition.state.before` given as
`state.pending_prefix.as_ref().map(|p| p.continuation_mode.label())` on the
first and `pending.continuation_mode.label()` on the other two, plus an inherent
`label` on `ContinuationMode`. `cargo check` passed (3m 08s,
`/tmp/probe-ep-m0/probe1-check.out`), so the expressions evaluate at span
creation, borrow `&mut PendingPrefix` cleanly, and the `Option` leaves the
defensive exit unrecorded. Answer: yes to both.

Probe 2: return paths, outcome vocabulary, and `Span::current()` recording. The
three boundaries were instrumented with dotted `transition.*` names,
`transition.outcome = tracing::field::Empty`, and one `Span::current().record`
per return path; `apply_span_update` recorded the outer outcome through
`Span::current()` with no signature change. The capture subscriber's spans were
printed for direct drives of every return path. Key transcript
(`/tmp/probe-ep-m0/probe2-runs4.out`, `probe2-closed-reopened.out`,
`probe2-bruteforce-production.out`):

```plaintext
update_span_state case=still_open returned=StillOpen
still_open update_span_state event=chunk_joined before=Normalize outcome=still_open
update_span_state case=flush_word_tail returned=Flush
flush_word_tail update_span_state event=chunk_joined before=Normalize outcome=ready_to_flush
no_pending_prefix apply_continuation_chunk event=continuation_line before=<unrecorded> outcome=no_pending_prefix
empty_chunk apply_continuation_chunk event=continuation_line before=Normalize outcome=empty_chunk
verbatim_already apply_continuation_chunk event=continuation_line before=VerbatimFlush outcome=emitted_verbatim
width_verbatim apply_continuation_chunk event=continuation_line before=Normalize outcome=emitted_verbatim
normal_fallthrough apply_continuation_chunk event=continuation_line before=Normalize outcome=kept_buffering
normal_fallthrough update_span_state event=chunk_joined before=Normalize outcome=still_open parent=Some(1)
flush_hard_break apply_continuation_chunk event=continuation_line before=Normalize outcome=flushed
flush_no_hard_break apply_continuation_chunk event=continuation_line before=Normalize outcome=kept_buffering
reopen_already_closed reopen_pending_span event=span_reopened before=Normalize outcome=already_closed
reopen_still_deferring reopen_pending_span event=span_reopened before=Normalize outcome=still_deferring
split_outer apply_continuation_chunk event=continuation_line before=Normalize outcome=split
split_outer update_span_state event=chunk_joined before=Normalize outcome=closed_and_reopened parent=Some(1)
split_outer reopen_pending_span event=span_reopened before=Normalize outcome=still_deferring parent=Some(1)
chunks=3905
held=none closed_and_reopened=2313 reopen_true=0 reopen_false=2313
held=one closed_and_reopened=0 reopen_true=0 reopen_false=0
held=two closed_and_reopened=0 reopen_true=0 reopen_false=0
```

The `PROBE2` and `PROBE2PROD` prefixes (each followed by a space in the raw
output) and the `parent=None` suffixes are elided above for width; the raw
output is in the listed logs. The split case needs
`pending.open_fence_len = None` (the tail-deferred shape) and the chunk
`` "aaa `a" ``; with a held fence of 1 or 2 the bounded search over chunks of
length up to 5 from the alphabet `a`, space, backtick, double backtick, and
backslash found no `ClosedAndReopened` case. The brute force fed each
`ClosedAndReopened` result to `reopen_pending_span` and never observed `true`
from the production arm. Answer: `apply_continuation_chunk` has 8 rows and 6
outcome labels, `update_span_state` 3 rows, `reopen_pending_span` 2 rows; 13
rows in all (`D15`); `apply_span_update` records through `Span::current()` with
no signature change.

Probe 3: the smallest `#[cfg(test)]` route to the capture subscriber.
`src/process/buffer/mod.rs` gained
`#[cfg(test)] pub(crate) mod transition_capture;`, `src/process/mod.rs` gained
`#[cfg(test)] pub(crate) use buffer::transition_capture;`, and
`transition_capture.rs` items (`Via`, `CapturedValue`, `CapturedSpan` and its
fields and methods, `CaptureSubscriber`, `capturing`) were widened from
`pub(super)` to `pub(crate)`. A test in `src/wrap/continuation_tests.rs`
imported `crate::process::transition_capture::capturing` and captured spans
from direct drives and from `wrap_text`, which compiled and ran. `git diff`
showed every change under `#[cfg(test)]` or inside the already test-only
module, so no production item's visibility changed. Answer: this is the route,
plus a `wrap_text` driver in `EP-M1` T1.

Probe 4: an in-crate `rstest-bdd` scenario under
`strict-compile-time-validation`. A throwaway `src/wrap/probe_bdd.rs` with
`#[given]`, `#[when]`, `#[then]` step functions, a
`src/wrap/probe_bdd_tests.rs` with `#[rstest::fixture]` and
`#[scenario(path = "tests/features/....feature", name = ...)]`, and a feature
file under `tests/features/` compiled and ran:

```plaintext
running 1 test
test wrap::probe_bdd::tests::keeps_span_open ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 1309 filtered out
```

The fixture needed `#[test_macros::allow_fixture_expansion_lints]` (otherwise
`-D unused_braces` fails the macro expansion, as `tests/bdd_reporting.rs`
documents) and the bindings `include_str!` the feature file so Cargo recompiles
on a feature edit. Answer: yes; see `D9` outcome.

Probe 5: the measurement workflow candidate. The candidate workflow
(`/tmp/probe-ep-m0/measure-build.yml.probe`) uses
`setup-rust@0606ca899ce2995a0c4bc78e660e80832e6e8855` with
`install-mold: 'true'` and `use-sccache: false`, asserts `RUSTC_WRAPPER` is
empty, checks out the base twice plus T3 and T4, and times alternating rebuild
samples of the affected crates. Staged in the clone, it passed:

```plaintext
yamllint --strict: rc=0            (/tmp/probe-ep-m0/probe5-yamllint.out)
actionlint: rc=0                   (/tmp/probe-ep-m0/probe5-actionlint.out)
cv005-contracts check --repository .: rc=0   (/tmp/probe-ep-m0/probe5-cv005.out)
workflow contracts: 134 + 6 + 4 + 21 + 7 + 39 passed, 0 failed
(/tmp/probe-ep-m0/probe5-rust-workflow-tests.out)
```

Answer: it passes; it needs the pinned nightly from `rust-toolchain.toml`
(installed by `setup-rust` reading the checkout) and `mold` via
`install-mold: 'true'`.

Probe transcripts, red and green evidence, negative-control transcripts, and
measurement samples are added here as the milestones run.

### Benchmark observations

Observed 2026-12-25 UTC in four scratch checkouts `/tmp/bench-arms/{B,P,F,C}` at
`15463fb`, `1b42ede`, `b6581b3`, and `55f4e78`. Every throwaway edit was
reverted and each checkout was confirmed clean with `git status --short` after
its scenario. Logs are under `/tmp/bench-obs/`.

```plaintext
# production lines changed, base..arm over the three continuation files
git -C /tmp/bench-arms/<arm> diff --numstat 15463fb HEAD -- \
  src/wrap/continuation.rs src/wrap/continuation/span_state.rs \
  src/wrap/paragraph/pending.rs
# annotation lines, headroom, record sites, literals, packages
python3 /tmp/bench-obs/commands/annotation_lines.py <sha>
python3 /tmp/bench-obs/commands/fn_metrics.py <sha>
git -C /tmp/mdtablefix-spike-22 grep -c 'record(' <sha> -- \
  src/wrap/continuation.rs src/wrap/continuation/span_state.rs
python3 /tmp/bench-obs/commands/literal_count.py <sha>
git -C /tmp/mdtablefix-spike-22 show <sha>:Cargo.lock | grep -c '^name = '
# capture: a throwaway src/wrap/bench_capture.rs registered by a
# #[cfg(test)] #[path = "bench_capture.rs"] mod bench_capture; line in
# src/wrap/continuation.rs, then
cargo test --locked --lib bench_capture -- --nocapture
# formatted-event capture (all arms): the same throwaway module with a
# tracing_test::internal::get_subscriber(MockWriter, "trace") dispatch, then
cargo test --locked --lib bench_capture_events -- --nocapture
python3 /tmp/bench-obs/commands/event_sections.py
# scenarios: throwaway edits, then
cargo check --locked --all-targets --all-features
cargo test --locked --lib continuation      # full --lib for scenario 2
make lint-whitaker                          # scenario 5
```

Adoption friction (`Table 3`), all values observed:

| Measure                        | B       | P                               | F                                                          | C                                                               |
| ------------------------------ | ------- | ------------------------------- | ---------------------------------------------------------- | --------------------------------------------------------------- |
| Production lines changed       | 0       | +18/-1 (19)                     | +129/-9 (138)                                              | +128/-9 (137)                                                   |
| Annotation lines per boundary  | 0       | apply 5, update 1, reopen 1 (7) | apply 16 + 1 shared, update 11, reopen 18 (46)             | same as F (46)                                                  |
| Handwritten `record` sites     | 0       | 0                               | 6 call sites (5 + 1)                                       | 6 call sites (5 + 1)                                            |
| Local helpers written          | none    | none                            | `label`, `outcome_label`, `split_outcome`, `flush_outcome` | `state_name`, `outcome_label`, `split_outcome`, `flush_outcome` |
| Packages added to `Cargo.lock` | 0 (365) | 0 (365)                         | 0 (365)                                                    | 1 (`statelet`, 366)                                             |
| Concepts an adopter must know  | 0/10    | 3/10                            | 6/10                                                       | 8/10                                                            |
| Failed gate runs before green  | 0       | 1 (T2)                          | 2 (T3)                                                     | 0 (T4)                                                          |

*Table 4: Observed adoption-friction cells.*

The concept checklist ticks: P has the `instrument` attribute, `skip_all`, and
the `fields(...)` syntax. F adds an empty field with a late `record`, dotted
field names, and the outcome projection function. C has the `instrument`
attribute, `skip_all`, `fields(...)`, an empty field with a late `record`,
braced constant field names, the `StateName` trait, the `statelet::fields`
constants, and the outcome projection function; it does not write dotted names
in production code. The fixed checklist has no row for the mode-label helper
that F writes as an inherent `label` and C as `StateName`; C's tick counts it
under the trait. The failed gate runs are the first T2 lint run (Whitaker
`bumpy_road_function` ICE, `D16`) and the first T3 form (`7c3293c`: lint and
test); T1 and T4 passed all four gates first time, and S3′ and S4′ applied
cleanly.

Observability, scored `yes`, `partly`, or `no` on the deterministic document
(width 40; the snapshot fixture of `continuation_transition_props.rs`):

Span-only scores, from the capture subscriber whose `event` callback is empty
(the base column is scored from events, since the base has no spans):

| Question                                                     | B (events) | P (span) | F (span) | C (span) |
| ------------------------------------------------------------ | ---------- | -------- | -------- | -------- |
| 1. Which boundary handled this line?                         | no         | yes      | yes      | yes      |
| 2. Which mode did the prefix hold on entry?                  | partly     | yes      | yes      | yes      |
| 3. What did the boundary decide?                             | partly     | no       | yes      | yes      |
| 4. Did the mode change during the call, and to what?         | partly     | no       | no       | no       |
| 5. Why was verbatim mode selected?                           | partly     | no       | no       | no       |
| 6. Which source line was involved?                           | no         | no       | no       | no       |
| 7. One field-name predicate selects every transition record? | no         | partly   | yes      | yes      |
| 8. Does an empty chunk still leave a record?                 | partly     | yes      | yes      | yes      |

*Table 5a: Observed span-only observability scores.*

Combined-output scores, reading the formatted-event capture and the span
capture together. The event output is identical across arms after removing the
span-context prefix: 216 formatted event lines per arm, sha256
`5f894aabe33fb114639f8cbfcc65bcb0c710c1a884e30ad23590ed7afaee971c`, recorded by
`/tmp/bench-obs/commands/event_sections.py`.

| Question                                                     | B (events) | P (events and spans) | F (events and spans) | C (events and spans) |
| ------------------------------------------------------------ | ---------- | -------------------- | -------------------- | -------------------- |
| 1. Which boundary handled this line?                         | no         | yes                  | yes                  | yes                  |
| 2. Which mode did the prefix hold on entry?                  | partly     | yes                  | yes                  | yes                  |
| 3. What did the boundary decide?                             | partly     | partly               | yes                  | yes                  |
| 4. Did the mode change during the call, and to what?         | partly     | partly               | partly               | partly               |
| 5. Why was verbatim mode selected?                           | partly     | partly               | partly               | partly               |
| 6. Which source line was involved?                           | no         | no                   | no                   | no                   |
| 7. One field-name predicate selects every transition record? | no         | partly               | yes                  | yes                  |
| 8. Does an empty chunk still leave a record?                 | partly     | yes                  | yes                  | yes                  |

*Table 5b: Observed combined-output observability scores.*

The formatted-event capture for P, F, and C is in
`/tmp/bench-obs/capture/arm-{P,F,C}-events.out`; it supplies the combined
scores and shows the unchanged events carrying the span context. The script
removes that prefix and compares the remaining event lines: each arm has 216
lines with the same sha256, so the combined reading differs from the base only
by the added span context. Captured lines behind the scores, from
`/tmp/bench-obs/capture/arm-{B,P,F,C}.out` and the single-call captures
`arm-{B,P,F,C}-{empty,verbatim}.out`:

- B, questions 1 and 2: the event names a module, not a boundary function, and
  the mode appears under three keys (`pending.continuation_mode`,
  `continuation_mode`, `mode`).

  ```text
  TRACE mdtablefix::wrap::continuation::span_state: selected continuation
  mode before flushing pending prefix continuation_mode=Normalize raw_fence=1
  ```

- B, questions 3, 4, and 5: the events show a selected mode and the split input
  `opener_at_eol=false new_len=1`; no event reports a kept-buffering decision
  or pairs entry and selected mode. The width path explains itself in the
  single-call capture:

  ```text
  TRACE mdtablefix::wrap::continuation::spacing: checked width-triggered
  verbatim continuation emit=true pending.continuation_mode=VerbatimFlush
  projected_width=53 rest_width=40 closes_pending_span_at_end=true
  open_fence_len=1
  TRACE mdtablefix::wrap::continuation: flushing original lines for
  width-triggered verbatim continuation pending.continuation_mode=VerbatimFlush
  ```

- B, question 8: the empty chunk emits a width-helper event with no boundary
  name, mode, or outcome:

  ```text
  TRACE mdtablefix::wrap::continuation::spacing: checked width-triggered
  verbatim continuation emit=false reason="empty_text"
  ```

- P, questions 1 and 2: the value arrives through `Debug` and is wrapped in
  `Some(...)` on the entry boundary.

  ```text
  span id=1 parent=none name=apply_continuation_chunk declared=["mode"]
  values=["mode=Some(Normalize) (via Debug)"] counts={"mode": 1}
  ```

  Question 8: the same span with `mode=Some(Normalize)` for the empty chunk.
  Question 7 is `partly` because `mode` is also the field name of an unrelated
  span in `src/metrics.rs`. Questions 3, 4, and 5 are `no`: no outcome and no
  after-mode is recorded; the verbatim capture declares only `mode`, with
  `mode=Some(VerbatimFlush) (via Debug)`.

- F and C, questions 1, 2, 3, and 8:

  ```text
  span id=1 parent=none name=apply_continuation_chunk
    declared=["transition.name", "transition.state.before",
              "transition.event", "transition.outcome"]
    values=["transition.event=continuation_line (via Str)",
            "transition.name=apply_continuation_chunk (via Str)",
            "transition.outcome=kept_buffering (via Str)",
            "transition.state.before=Normalize (via Str)"]
    counts={"transition.event": 1, "transition.name": 1,
            "transition.outcome": 1, "transition.state.before": 1}
  ```

  Nested spans carry parent ids 1, 3, 5, and 7, and the empty-chunk capture
  records `transition.outcome=empty_chunk`. Questions 4 and 5 are `no`: the
  entry mode is `Normalize` on the two mode-changing paths and no after-value
  exists, and the verbatim capture reads `outcome=emitted_verbatim` with
  `before=VerbatimFlush` and no reason. Question 7 is `yes`: every transition
  span declares `transition.name`. The F and C span captures are identical in
  names, parents, declared fields, values, delivery methods, and counts.

Three counts. Distinct spellings of the mode key: in span-only capture B 3
(events), P 1 (`mode`), F 1 (`transition.state.before`), C 1; in combined
output B 3, P 3, F 4, C 4 (the three event keys plus
`transition.state.before`). Share of the 13 boundary return paths whose outcome
is visible: B 0/13, P 0/13, F 13/13, C 13/13. Fields per transition record: B 0
(events carry 2 to 6 fields), P 1, F 4, C 4. The deterministic run creates 9
spans per arm for P, F, and C (4 `apply_continuation_chunk`, 4
`update_span_state`, 1 `reopen_pending_span`).

Maintenance burden, six scenarios, each an observed throwaway edit except where
marked n/a:

| Scenario                               | B                                                 | P                                                        | F                                                                            | C                                                        |
| -------------------------------------- | ------------------------------------------------- | -------------------------------------------------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------- |
| 1. Fourth mode variant                 | 1 site; 1 dead-code warning; tests pass           | 1 site; 1 warning; 62 pass                               | 3 sites; 2 E0004 if labels omitted; 88 pass                                  | 3 sites; 2 E0004; 88 pass                                |
| 2. New `update_span_state` return path | 1 site; 1284 pass                                 | 1 site; 1309 pass                                        | 1 site; 88 pass; omitted record surfaces nowhere                             | 1 site; 88 pass; omitted record surfaces nowhere         |
| 3. Rename `reopen_pending_span`        | 2 lines, 1 file; compiled                         | 4 sites, 3 files; test failure if list or snapshot stale | 14 lines, 5 files; compiler on import, tests on name literal                 | 14 lines, 5 files; same as F                             |
| 4. Rename `transition.outcome`         | n/a (no field)                                    | n/a (no field)                                           | 9 production lines, 2 files; 18 tests fail if unedited                       | 0 production lines; 19 tests fail; 50 literal test lines |
| 5. Annotate `apply_span_update`        | 1 attribute + workaround; Whitaker ICE without it | 1 attribute + workaround; ICE                            | attribute, workaround, record retarget; 7 tests fail; 403 lines, needs split | same as F; 404 lines                                     |
| 6. Remove annotations to B             | 0 (already B)                                     | 4 files                                                  | 10 files; orphaned tests if only production reverted                         | 10 files; same as F                                      |

*Table 6: Observed maintenance-burden cells.*

Scenario detail. One: B and P add the variant and pass with one
`variant is never constructed` warning, which `-D warnings` denies; F and C
need the production label match and the test `label_of` match as well, both
caught by E0004, and adding a test row for the new variant is optional
(surfaces nowhere). Two: the new early return compiles in every arm; in F and C
an omitted `record` is silent for an unexercised path
(`continuation == "zzz-unexercised"`, 88 pass) and fails only the deterministic
snapshot when the path is reachable (`"b"`), because it intercepts an existing
fixture chunk, not because a record is missing. Three: P's production-only
rename compiles and fails `bare_arm_reports_one_mode_field_per_boundary`; F and
C fail E0432 on the test import, then five tests (two rows, snapshot, BDD
scenario, vocabulary property) once the import and call are fixed. Four: F's
production rename compiles and fails 18 focused tests (13 rows, 3 properties, 2
BDD); C compiles with a scratch statelet copy whose `TRANSITION_OUTCOME` value
is `"transition.result"` and fails 19 focused tests (13 rows, 3 properties, 2
BDD, 1 ProcessBuffer row). Five: every arm's Whitaker run fails with
`bumpy_road_function` ICE (`segment=157..=157, function=163..=181` in B,
`172..=172` / `178..=196` in P, `203..=203` / `209..=235` in F, `204..=204` /
`210..=236` in C); the `D16` workaround clears it in B and P (314 and 330
lines) but leaves F and C at 403 and 404 lines, failing `module-max-lines`
("Module continuation spans 403 lines, exceeding the allowed 400"). In F and C
the new inner span also captures the existing shared `Span::current().record`,
so the outer boundary's outcome goes unrecorded and seven tests fail until the
record is retargeted. Six: reverting only the production files in F or C
compiles, leaves the new test modules unreferenced because their declarations
lived in `continuation.rs`, and fails the two BDD scenarios; keeping the
declarations fails E0432 on the removed `outcome_label`.

Static counts beside the scenarios. String literals naming a field or an
outcome in the three production files: B 0, P 0, F 19, C 13. Function span
lines (headroom to the 70-line lint limit): B and P apply 22 (48), reopen 41
(29), `apply_span_update` 25 (45), update 22 (48); F and C apply 25 (45),
reopen 50 (20), `apply_span_update` 33 (37), update 24 (46). File lines:
`continuation.rs` 302 / 318 / 383 / 384 and `span_state.rs` 200 / 201 / 225 /
226 for B, P, F, and C.

### `EP-M5` reader audit and footnote check

Run 2026-12-26 UTC with `mapsplice` 0.1.0 over the roadmap at three revisions:
`docs/roadmap.md` on PR #249's branch `1c697df` (2.2.1 and 2.2.2 ticked),
`origin/main` `5c7ef43` (2.2.1 ticked, 2.2.2 open), and PR #251's `7f82e90`
(2.2.1 and 2.2.2 open, as its base `5964599` predates #250). All three audit
runs give the same result for the gate tasks and for Reader B's 52-task
comparison. The script `/tmp/ep-m5-audit/audit.py` reimplements the three
readers from the test sources: Reader A is `check_gate_tasks` in
`tests/v0_1_exit_register_contract/support.rs`, which trims leading whitespace
and matches either checklist mark (`- [ ]` or `- [x]`) before the task number
and a `.`; Reader B is `record_from_line` in
`tests/state_name_consumption_contract/roadmap.rs`; Reader C is `task_status` in
`tests/macro_cost_note_contract.rs`. The comparison is against this command:
`MAPSPLICE_IN_PLACE=false mapsplice export <roadmap>`.

```plaintext
$ python3 -I /tmp/ep-m5-audit/audit.py docs/roadmap.md
mapsplice exported 52 tasks
Reader B (StateName) matched 52 tasks
  gate 2.2.3: mapsplice=open readerA=open readerB=open
  gate 3.1.3: mapsplice=open readerA=open readerB=open
  gate 4.3.1: mapsplice=open readerA=open readerB=open
Reader B vs mapsplice differences: []
Reader B tasks absent from mapsplice export: []
  macro-cost 4.2.2: mapsplice=open readerC=open readerB=open
  macro-cost 4.3.1: mapsplice=open readerC=open readerB=open
```

The scratch copy was made from #249's live roadmap with
`MAPSPLICE_IN_PLACE=false mapsplice complete --suffix "(done)" scratch.md 3.1.3`;
its diff is one task line,
`- [ ] 3.1.3. Decide whether the runtime/conventions crate earns publication.`
becoming the same line as `- [x]` with `(done).` wrapped onto the next line.
The same audit on the scratch copy reports
`gate 3.1.3: mapsplice=done readerA=done readerB=done` and the other two gates
open in all three, with no differences and no absent tasks. All three readers
agree with `mapsplice` on the live document and on the scratch completion, so
none was changed.

Footnote check, with the files in `/tmp/ep-m5-audit/`: `footnote-check.md`,
just written with the plan's exact content (`- [ ] 1.1.1. Task.[^1]` plus
`[^1]: Ref.`), exports with rc 0 and completes with rc 0 to the `- [x]` line,
and the completed output exports with rc 0. `fn2.md` (the task title and a
sub-bullet each carrying a footnote) and `fn3.md` (footnotes with no trailing
period) likewise export and complete with rc 0. `mapsplice` therefore accepts
footnotes, and the exception was removed from
`docs/documentation-style-guide.md` on #251.

Spacing variants, run on copies of the live roadmap. A plain tick and `- [X]`
export with `3.1.3` done; a tab between `]` and the number exports with `3.1.3`
open, but neither Reader A nor Reader B matches it (Reader B matched 51 of 52
tasks); two spaces after `]` make `mapsplice export` fail with rc 1
(`invalid_roadmap`: "roadmap task lists cannot mix numbered checklist items
with ordinary bullet items"). The live roadmap and `mapsplice complete`'s
output both use the single-space form every reader matches. The tab and `[X]`
disagreements are recorded as a finding; the audit's subject is the live
roadmap and a `mapsplice complete` completion, on which all three readers
agree, so no reader was changed.

## Interfaces and dependencies

On the spike, at T4, these exist and no production item's signature or
visibility has changed:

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

in `src/wrap/paragraph/pending.rs`, and, private to
`src/wrap/continuation/span_state.rs`, a projection of `SpanStateUpdate` to a
`&'static str` outcome label. Both helpers are local to `mdtablefix`; neither
is proposed for Statelet (design §12: "keep helper functions local to
`mdtablefix` unless they prove generally reusable"). Whether the projection
recurs in a second subject is an observation for the 2.2.3 note, not a reason
to extract it now.

The capture subscriber stays in `src/process/buffer/`. After T1 it is reachable
from tests elsewhere in the crate through a `#[cfg(test)]` re-export, and its
module documentation says so. It remains test-only and is not a utility shared
between crates; roadmap task 6.3.1 owns that extraction. The spike's only new
dependency is `statelet`, by Git revision, arriving with S3′.

In Statelet, `check_gate_tasks` in
`tests/v0_1_exit_register_contract/support.rs` changes its acceptance rule and
its message; no item is added, moved, or exported. Statelet gains no dependency.
`mapsplice` is used by hand to edit the roadmap and is not added to any gate.

## Revision note

- 2026-12-24 (revision 1): initial draft. Reconciled the brief against the
  tree: task 2.2.1 is delivered and excluded; its unpublished closure, the
  pending readings, ADR 0010's prototype, the missing measurement protocol, and
  the exit-register contract's unticked-gate rule were each assigned to an
  owner decision or a milestone.
- 2026-12-24 (revision 2): design review applied. Three reviewers examined
  structure and contracts, failure modes and operations, and alternatives and
  verification rigour; their verdicts were one "revise" and two "proceed with
  conditions". Changes: the spike gains a bare plain-`tracing` commit (`D11`,
  `OD-4`) and its commit order, replays, and ADR 0009 addendum are stated
  exactly (`D1`, `D2`); the measurement harness is part of the single
  publication push, triggers on `push`, and times affected-crate rebuilds with
  a full same-code control (`EP-M3`, `D8`); the Statelet work is three pull
  requests so that nothing waits on the owner's decision (`D10`); the gate
  vocabulary and record form became owner decisions, with a new ADR recommended
  over an addendum (`OD-8`); the contract design names its own module, a
  four-column register, the preserved messages, and a record-content check
  (`D6`, `D7`); the nesting claim was demoted to a recorded structural fact;
  the "no pending prefix" path was found unreachable and its risk rerated; the
  presence, preservation, vocabulary, and identity checks each gained a
  concrete non-vacuity mechanism; and the sample trace and several counts were
  corrected. The API, the boundary set, and the formal verification decision
  did not change. The milestone order changed: publication now precedes the
  2.2.2 note, and the contract change may land first.
- 2026-12-24 (revision 3): owner answers applied. The owner accepted the
  recommended options for `OD-1` to `OD-8` and gave three directions. First,
  the roadmap validation machinery must align with `leynos/mapsplice` and carry
  no constraint without value: the planned gate-decision register, contract
  module, and ADR 0011 were withdrawn, and `EP-M5` now removes the rule that
  forbade completing a gate task (`D14`). Second, the proposed attribute is
  illustrated by a non-functioning mockup on the same code: one boundary is
  shown in this plan, and all three go in the 2.2.3 note (`D12`). Third, the
  benchmark covers adoption friction, observability, and maintenance burden
  against the undecorated baseline and the mockup, with build time and size
  kept beside it (`D13`). Remaining work is smaller in Statelet and larger in
  the 2.2.3 note; the upstream spike is unchanged. Implementation has not
  started.
- 2026-12-26 (revision 4): owner direction `OD-10` applied. The candidate
  attribute grammar becomes `key = expression` (`state = ...`, `event = ...`,
  optional `outcome = ...`, `error = ...`, `fallible`/`infallible`, `name`,
  `level`, `span`) with TRACE, function-name, `skip_all`, syntactic fallibility
  inference, `StateName` state naming, and explicit outcome projection as
  defaults. `D31` to `D36` record the decisions, `OD-10` records the direction,
  the illustration now shows the revised form, and `EP-M6` rewrites the 2.2.3
  note around a four-form comparison and explicit-outcome approaches. The macro
  admission gate is unchanged: no proc macro is built, `statelet-macros` does
  not exist, and `G1` remains `OD-9`.
- 2027-01-02 (revision 5): the owner's acceptance of the budget exceptions is
  recorded as `OD-11` and `D39`, with the deviations re-measured at #249's head
  `2a64963` and with #251's staged review repair. No scope, API, or milestone
  changed.
- 2027-01-02 (revision 6): owner answered `OD-9` as `G1` =
  `Continue: provisional E3 (conventions and macros)`, rejecting the
  implementer's `Stop: E1` recommendation and recording the four outstanding
  assessments, six additional prototype requirements, the revised evaluation
  criteria, and the next-decision evidence (`D40` to `D44`). `OD-9` is no
  longer pending; the macro admission gates are retained and nothing is
  published. `EP-M6` is completing the 2.2.3 decision record and roadmap 2.2.3.
