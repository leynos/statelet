# Document the conventions-only usage pattern (2.1.3)

Status: IMPLEMENTED — 2026-12-03; PR delivery pending.

Branch: `2-1-3-document-the-conventions-only-usage-pattern`.

Roadmap item: 2.1.3 in `docs/roadmap.md`.

This ExecPlan is a living execution plan. Keep its constraints, tolerances,
risks, progress, discoveries, decisions, conformance basis, verification plan,
and outcomes current. Publication of this plan does not authorize execution.

## Purpose / big picture

Statelet supplies naming and observation conventions for state machines owned
by ordinary Rust applications. A transition boundary is the function where an
application handles an input and decides its result. After this work, a reader
can follow a user-guide walkthrough to mark such a boundary with plain
`#[tracing::instrument]`, understand its success and failure observations, and
keep the application's own control flow and helper functions.

The observable result is a discoverable conventions-only recipe linked to the
complete, compiled and executed example already in `src/fields.rs`. That
example uses `StateName`, the five published constants, and a handwritten
`handle_line` function. It returns `Ok("stay")` for its successful call and
`Err("unterminated_row")` for its failing call. It works in today's workspace,
which has neither a `macros` feature nor a `statelet-macros` package. This is a
small illustrative boundary, not a claim that the real `mdtablefix` parser has
been integrated or that the B1 product hypothesis has been validated.

## Constraints

Only this plan and its documentation-index entry are changed during planning.
Await explicit approval before editing the usage guide or executing any
implementation milestone. Leave roadmap 2.1.3 unchecked until implementation
acceptance passes.

Preserve the accepted marker-only boundary: state, events, outputs, errors,
storage, dispatch, and transition decisions belong to the application. Add no
runtime API, shared helper, outcome type, dependency, feature, macro, workspace
member, or subscriber installation. Do not edit the real `mdtablefix` parser;
that work starts at roadmap 2.2.1. Do not turn proposed ADRs 0006–0007 or RFCs
0001–0005 into accepted runtime guarantees.

Preserve ADR 0008's field contract and its provisional value/presence rules.
Labels remain application-owned, and `StateName`'s return-shape decision
remains at 3.2.1. No user-facing promise of automatic recording, transition
ownership, panic/cancellation completion, or filtering-independent capture is
permitted.

Reuse existing executable examples and tests. The README and user-guide fence
loader accepts marked Bash fences only; add no Rust fence to either document,
no generic Markdown compiler, and no nested Cargo invocation inside their
executable examples. Keep completed prerequisite ExecPlans historical.

## Conformance basis

The surveyed repository revision is `481390d8884576136f381b5a16c3aad92490d0af`.
The following references mean their contents at that revision; recheck them at
implementation start if HEAD moves.

- `docs/roadmap.md` 2.1.3 requires 2.1.1 and 2.1.2, both checked complete.
  REQ-usage is its criterion: a useful boundary example without a macro feature.
- `docs/terms-of-reference.md` §§5–7 supplies REQ-ownership: ordinary Rust,
  application-owned machines, and evidence from real use before product growth.
- `docs/design.md` §§3.1–3.2, 6.1, 9, 10, and 11.2 supplies REQ-baseline:
  runtime conventions first, stable names, documented fields, and local helpers.
- `docs/adrs/adr-0002-scope-statelet-to-transition-boundary-marking.md` fixes
  the ownership boundary. ADR 0003's exit register retains the option to ship
  nothing or conventions only. ADR 0004 retains the naming-consumption gate.
- `docs/adrs/adr-0008-publish-the-transition-tracing-field-contract.md`
  supplies REQ-fields: names, location, value safety, declaration, absence, and
  the distinction between an error category and an error-rendering event.

REQ-usage and REQ-baseline map to EP-M1's walkthrough and executed Rustdoc.
REQ-fields maps to EP-M1's field guidance and existing captured-span scenarios.
REQ-ownership maps to EP-M1's local-helper guidance and EP-M2's scope review.
EP-M2 maps the completed evidence back to roadmap 2.1.3 only.

No new governing standard or ADR is needed: this work explains existing
accepted decisions. If explaining the pattern requires changing those
decisions, record a proposed deviation and stop for approval.

## Context and orientation

Start with `docs/contents.md` and `docs/repository-layout.md`. Public source is
small: `src/lib.rs` exports `StateName` and `fields`; `src/fields.rs` contains
five constants and a complete fallible boundary Rustdoc example. That example
already uses `skip_all`, explicit entry fields, `tracing::field::Empty` for
late fields, bounded error labels, and assertions on both return paths.

`docs/users-guide.md` has state-naming and field-reference sections but lacks a
single task-oriented walkthrough joining them. Its existing link to
`src/fields.rs` is the canonical executable-example route. Add a dedicated
conventions-only section that introduces that example and walks through its
actual identifiers. Do not duplicate its Rust source in Markdown.

`tests/transition_fields.rs` assembles an external-crate-shaped test suite.
`tests/transition_fields/downstream.rs` owns `Mode`, `Decision::label`,
`ParseFailure::category`, `handle_line`, `handle_line_with_literals`, `decide`,
`handle_fence`, `handle_undeclared`, and `handle_early_return`. Its private
`decide` helper illustrates a helper that deliberately records on its caller's
span; it is not a library reuse surface. `capture.rs` owns the scoped capture
subscriber, `forms.rs` tests observations, and `behaviour*.rs` binds
`tests/features/transition_fields.feature`. `docs_agree.rs` guards agreement of
field-name lists. Keep the existing field-reference section separate from the
new walkthrough so its scoped agreement check remains meaningful.

`tests/documented_examples/loader.rs` owns `load_document`,
`load_non_empty_document`, and the two-document inventory. It rejects every
unmarked fence and every non-Bash fence. `runner.rs` owns shell execution.
There is no reason to extend these interfaces for a prose walkthrough linking
to an already executed Rustdoc example.

The prior 2.1.1 plan chose the same guide-to-Rustdoc route. The completed 2.1.2
plan reserved usage guidance, including `#[instrument(err)]` and `otel.name`,
for 2.1.3. Its original 20-file/1,300-net-code-line budget grew to a recorded
23-file/1,963-net-code-line implementation because contract fixtures and
support were larger than estimated; the earlier topology plan also grew from
900 to 1,736 added Rust lines. Those histories argue against rebuilding the
existing harness for this documentation increment. This plan has no code or
configuration allowance.

## Behavioural contracts before implementation

C1: The documented path uses only existing public runtime names and ordinary
`tracing`; no instruction requires a Statelet macro package or `macros`
feature. The application chooses every field value and retains its transition
result.

C2: With the boundary span enabled, `handle_line` records the entry name, state
label, and input class. A successful call records `stay`; a failing call
records the bounded `unterminated_row` category and returns that error. This is
this example's choice, not a global rule that outcome and error are mutually
exclusive. An infallible boundary does not declare `transition.error`.

C3: Late fields must exist in the span's declaration. Absence means only that
no value was captured; an early `?` can return an error without recording it.
`Span::current()` resolves the nearest enabled span, which can be a parent when
the boundary is filtered out. Do not promise exact targeting under those
conditions or across a helper that enters its own span.

C4: The recipe uses `skip_all` and deliberate stable projections; secrets, raw
inputs, and arbitrary error text never become recommended field values. A
label-returning helper remains a project-local query. A recording helper
performs an explicit side effect and must document which span it targets.
Statelet does not enforce purity or payload independence of `StateName`.

A small independent description suffices: for an application invocation with
state label S and semantic input label E, the application produces result R.
Observation records selected labels on the enabled boundary span and must not
be described as choosing R. The example's two witnesses are its explicit
success and failure calls. This work adds no new transition relation or
unbounded invariant, and makes no universal non-interference theorem about
arbitrary subscribers or application label functions.

## Proposed documentation change

Add a `Conventions-only usage pattern` section to `docs/users-guide.md`, after
the field reference and before Quick start. Link the complete example in
`../src/fields.rs` and explain the following sequence in prose:

1. Keep the existing application boundary and its return type. Implement
   `StateName` with explicit literals for the application-owned state.
2. Add plain `#[tracing::instrument(skip_all, fields(...))]`. Identify
   `handle_line`, `Mode::Normalize`, and `table_row` in the linked example.
   Declare late fields before recording them. Link ADR 0008 rather than copying
   its table or making a second normative list of field names.
3. Walk through both calls: the success result and its outcome label, then the
   error result and bounded category. Explain that recording happens before
   returning and that early propagation can bypass it. Distinguish the
   example's return assertions from actual subscriber evidence.
4. Explain application-local helpers without presenting test fixtures as
   supported APIs. A helper may classify a decision or record a bounded value;
   its owner and callers must keep that responsibility explicit. Prefer
   label-only helpers where they avoid implicit current-span dependencies. No
   extraction into a public Statelet abstraction is authorized.
5. Explain the two dependency roles: the application uses Statelet's current
   runtime API and brings its own `tracing` integration. Preserve the existing
   resolved `tracing`/`tracing-attributes` compatibility guidance. There is no
   `macros` feature to enable or disable. Statelet installs no global recorder
   or subscriber; the application must enable the boundary span to observe it.
6. Explain that `#[instrument(err)]` emits a separate event with rendered
   error data; it neither fills `transition.error` nor safely replaces a
   bounded category. Do not recommend it for sensitive error displays.
   `otel.name` belongs to an optional exporter integration, is not one of
   Statelet's five fields, and is not required by this recipe. Do not prescribe
   exporter configuration or promise OpenTelemetry status behaviour.
7. Finish with the off-ramp: this is sufficient if conventions solve the
   problem; macros and crate publication remain evidence-gated. Link design
   §11.2 and distinguish the illustrative example from the real parser baseline
   still to be collected in 2.2.

Update `docs/design.md` §11.2 with a short link to the recipe and a record that
it reuses the already executable example. Update `docs/developers-guide.md`
with the maintenance rule: keep runnable Rust in Rustdoc, user-guide prose
linked to it, and field semantics in ADR 0008; describe private helper
ownership and prohibit promoting test fixtures into runtime utilities for this
task. Keep the detailed `Decision::label`, `ParseFailure::category`, and
`decide` fixture references in developer maintenance guidance only. Update
`docs/contents.md` to make the walkthrough discoverable through its existing
user-guide entry. No new maintained translations are known; check the index at
implementation start and synchronize any that now exist.

## Verification plan

The independent contracts C1–C4 are documentation and integration claims. There
are no new semantic lemmas or contractual business algorithms selected for
formal verification. Verus, Kani, and property testing are unwarranted for this
increment; no proof milestone or speculative proof scaffolding is planned. Do
not add `assume`, `admit`, external proof bodies, or trusted shortcuts. If a
later scope change introduces an unbounded pure invariant, return to the plan,
sketch its model and satisfiable premises, and obtain approval before adding a
Verus milestone with its explicit verification command.

External assumptions are Cargo's documented feature selection, Rustdoc's
execution of runnable fences, and tracing's documented field declaration,
filtering, and recording behaviour. Treat those interfaces as assumptions, not
implementations to prove. The repository's use of them is exercised below.

V1 discharges C1: run `make check-topology` and `make feature-matrix`, then
`cargo test --workspace --doc --no-default-features`. The latter runs the exact
published example with no default features; unlike the ordinary all-feature
suite it names the no-default configuration explicitly. Confirm success and
non-zero executed doctests, and inspect Cargo metadata to confirm that the
workspace still declares no macro feature or macro dependency. The example must
not be `ignore`, `no_run`, or excluded by a macro condition. Use the existing
meaningful negative controls in V2; no temporary source mutation is needed for
this prose-only task.

V2 discharges C2 and the declaration/early-return portions of C3: reuse
`tests/transition_fields` under `make test`. Its `rstest` tables and
`rstest-bdd` scenarios observe real captured fields, not only configuration
text. Require a captured span before checking values; empty captures must fail.
The success, failure, infallible, undeclared-field, and early-error cases are
witnesses and negative controls. The undeclared field must be absent despite an
attempted record, and the early-return case must return an error while the late
field is absent. Doctests alone do not prove capture. The fixtures are separate
from the published example; review that the recipe describes only their shared
field contract, not equivalence of arbitrary application logic. The
filtered-parent hazard has one specific capture test, where a late record
reaches an enabled ancestor, but that test does not establish a general
targeting guarantee. Nested-helper targeting remains an upstream-interface
assumption checked against ADR 0008 and source guidance. Retain those coverage
limits.

V3 discharges C4: review every proposed recommendation against ADR 0008 and
check that the linked example still uses `skip_all` and explicit safe labels.
The existing fixture capture tests protect field recording; source review
protects the new prose. No test can prove arbitrary future callers avoid secret
values. A claim of general secrecy or purity is a review failure.

V4 discharges discoverability: follow the user-guide link to the complete
example and compare the prose's two outcomes with the executed assertions. Run
`make test` to preserve the published Bash-example contract and the field-list
agreement checks. No new documentation parser, source-string test, or duplicate
BDD runner is warranted for a prose-only addition.

Use the existing `rstest`, `rstest-bdd`, `googletest`, and `pretty_assertions`
coverage rather than adding dependencies. There is no new multivariant output
for `insta`, no new workflow for an end-to-end harness, and no new input-space
invariant for `proptest`. Existing integration, behavioural, and
command-boundary suites remain required. If the example itself needs executable
changes beyond this plan, stop and revise the code budget and red/green test
strategy first.

### Reused behavioural specification

The following existing specification in
`tests/features/transition_fields.feature` is reused unchanged for C2/C3 and
EP-M1. It is not a request for new steps or another runner. Its infallible and
undeclared-field scenarios also remain part of the full suite.

```gherkin
Feature: Transition tracing fields with ordinary instrument
  A downstream transition boundary instrumented with plain
  tracing::instrument records the contracted transition fields on its span.

  Scenario: A fallible transition that succeeds records its outcome
    Given a fallible boundary in state "Normalize" handling a "table_row" input
    When the boundary returns the outcome "stay"
    Then the boundary span records the transition name "handle_line"
    And the span records state "Normalize", event "table_row", and outcome "stay" as strings
    And the span does not record a transition error
    And the span records exactly the expected fields

  Scenario: A fallible transition that fails records its error category
    Given a fallible boundary in state "Normalize" handling a "table_row" input
    When the boundary returns the error category "unterminated_row"
    Then the boundary span records the transition error "unterminated_row" as a string
    And this fixture records no transition outcome
    And the span records exactly the expected fields

  Scenario: An error propagated before recording leaves no error field
    Given a fallible boundary that propagates errors with the question-mark operator
    When the boundary fails before recording its error category
    Then the boundary returns an error
    And the boundary span exists but does not record a transition error
    And the span records exactly the expected fields
```

## Milestones and plateaus

### EP-M1: Publish the walkthrough against the existing example

After approval, verify prerequisites and capture baseline gates before editing.
Read the example and its captured-span tests together. Implement the proposed
user-guide, design, developer-guide, and index edits as one coherent change.
Check C1–C4 and V1–V4. This is prose-only work: Red-Green-Refactor is not
applicable to a new executable behaviour because none is introduced. Use the
missing walkthrough as the baseline review gap, the executed existing example
as the acceptance witness, and V2's existing semantic negative controls as
evidence that absence is not confused with success. Do not write an artificial
substring test for prose.

Acceptance is a reader following the guide to the complete example, observing
both stated return results, and understanding local-helper and capture limits.
Run the full sequential gate sequence below and record terminal results before
committing. Review conformance to REQ-usage, REQ-fields, and REQ-baseline. If
postponed here, the guide is useful and validated; roadmap completion remains
for EP-M2. Recovery is to correct or revert only this milestone's own edits.

### EP-M2: Reconcile evidence and mark the task done

Review the complete diff, links, dependency surface, and tolerance counts.
Confirm no new accepted semantics leaked in from proposed RFCs. Reconcile all
upstream references and record residual limits, notably that no real parser
integration or publication decision was made. Mark only roadmap 2.1.3 as done
using the repository's existing completed-item syntax and the `mapsplice`
skill; do not mark 2.2 work complete. Update this plan's progress and outcomes.

Run the full gate sequence again after these edits, including V1's
no-default-features doctests. Commit only after success. The plateau is a fully
validated documentation task with traceable evidence and accurate roadmap
status. Revert this milestone alone if necessary; do not discard unrelated
work. Implementation PR delivery follows the `pr-babysitting` skill if
requested as part of the approved delivery scope.

## Concrete steps and acceptance commands

Run commands from the repository root on the named branch. Use the shared Cargo
cache and inherited compiler admission; never unset wrappers or start duplicate
builds to bypass a queue. Formatting, checks, lint, and tests run sequentially.
A scrutineer agent owns full gate runs when delegated. Capture logs with Bash
`pipefail` so a successful `tee` cannot hide a failed command. Set a distinct
run label for each baseline or milestone run; never overwrite earlier logs.

```bash
set -e -o pipefail
GATE_RUN=ep-m1-candidate-1  # Change for each baseline, milestone, or retry.
make fmt 2>&1 | tee /tmp/statelet-213-${GATE_RUN}-fmt.out
make check-fmt 2>&1 | tee /tmp/statelet-213-${GATE_RUN}-check-fmt.out
make markdownlint 2>&1 | tee /tmp/statelet-213-${GATE_RUN}-markdownlint.out
make nixie 2>&1 | tee /tmp/statelet-213-${GATE_RUN}-nixie.out
make lint 2>&1 | tee /tmp/statelet-213-${GATE_RUN}-lint.out
make test 2>&1 | tee /tmp/statelet-213-${GATE_RUN}-test.out
make check-topology 2>&1 | tee /tmp/statelet-213-${GATE_RUN}-topology.out
make feature-matrix 2>&1 | tee /tmp/statelet-213-${GATE_RUN}-feature-matrix.out
cargo test --workspace --doc --no-default-features 2>&1 | tee /tmp/statelet-213-${GATE_RUN}-doc-no-default.out
```

Stop on any non-zero command and preserve its log; execute each subsequent
command only after the previous one succeeds. The final direct Cargo command is
needed because the Make test recipe fixes doctests to `--all-features`. It
inherits `.cargo/config.toml` and the compiler wrappers; Make's extra
warning-denial flags are still checked by the ordinary gates. No build target
belongs under `/tmp`; that directory holds logs only. Report disk exhaustion or
unhealthy admission rather than modifying host services.

For a focused existing-suite run during investigation, use
`make test TEST_FLAGS='--test transition_fields --no-tests fail'`; note that
Make still runs doctests and the Python and command-boundary suites afterwards.
Do not mistake that selection for a full `make test` pass. Successful gates
must have terminal exit zero, and semantic suites must run tests, not merely
compile. Record command, candidate revision, and log for every acceptance item.

`make markdownlint` includes spelling and may regenerate `typos.toml`. Inspect
all formatter changes; do not commit unrelated churn. If the generated spelling
configuration changes independently of this task, follow AGENTS.md's separate
base-PR requirement rather than folding it into this plan or implementation.

## Tolerances (exception triggers)

Measure implementation against the approved plan commit, recording its SHA
before EP-M1. Exclude ExecPlans from every file and line count. Use
`git diff --numstat <approved-plan-sha>` and `git diff --name-only` to classify
all remaining changes once by purpose. These are churn budgets (additions plus
deletions), not net budgets; deletions cannot subsidize unrelated growth.

Code budget: zero lines and zero files, including executable examples, tests,
and build scripts. Configuration budget: zero lines and zero files, including
manifests, lockfiles, workflows, and generated spelling settings. Documentation
budget: at most five non-ExecPlan files and 300 changed lines, covering the
users' guide, design, developer guide, contents, and roadmap. The expected
walkthrough is 100–140 lines, cross-links and maintenance guidance 40–60 lines,
and the roadmap one line; 300 lines leaves formatting contingency. Rustdoc
executable changes count as code for this plan, not free documentation.
Planning delivery itself may add only this ExecPlan and its index entry.

Stop on a budget breach, missing prerequisite, incompatible field semantics,
new dependency/API requirement, unavailable required gate, or a proposed change
to the Markdown execution harness. Record options and impacts in the decision
log and obtain explicit approval before continuing implementation. Do not
increase budgets silently or fix unrelated baseline failures.

## Risks

The primary risk is presenting existing observations as stronger guarantees:
filtering, early returns, arbitrary label methods, and subscriber behaviour
limit what the conventions can promise. Mitigate with C2–C4 and explicit links
to ADR 0008. A second risk is overbuilding a documentation harness; the
existing Rustdoc route and zero-code budget deliberately prevent that expansion.

Links to source show Rustdoc comments in the repository view. Ensure the guide
identifies the complete example clearly; locally generated Rustdoc from
`make lint` offers the rendered view. Avoid a link to an unpublished docs.rs
release or a fabricated version. The recipe's illustrative parser vocabulary
must not be presented as evidence from the real `mdtablefix` parser.

## Required reading and skills

Read `AGENTS.md`, `docs/documentation-style-guide.md`, the conformance basis,
and `docs/developers-guide.md`. Review these testing references before deciding
that existing evidence is adequate: `docs/rust-testing-with-rstest-fixtures.md`,
`docs/reliable-testing-in-rust-via-dependency-injection.md`,
`docs/rust-doctest-dry-guide.md`,
`docs/complexity-antipatterns-and-refactoring-strategies.md`, and
`docs/rstest-bdd-users-guide.md`.

Use `execplans` to maintain this document, `codegraph-mcp` for structural
navigation, `rust-router` for proportionate Rust verification guidance,
`firecrawl-mcp` for unresolved external facts, and `logisphere-experts` for
review. Use `mapsplice` for the eventual roadmap edit, `commit-message` for
commits, and `pr-creation` for the draft PR. No borrow-sensitive change is
planned, so determining a new borrow-checker posture is unnecessary.

## Idempotence and recovery

Commands may be rerun after fixing a documented failure. Do not retry a queued
build concurrently. No temporary source mutation is planned. Do not commit a
failed candidate. Preserve all unrelated work and generated evidence until its
owner permits removal. A docs-only milestone can be reverted independently; no
persisted data migration exists.

## Progress

- [x] 2026-12-01: Renamed the branch and Lody session as requested.
- [x] 2026-12-01: Wyvern reconnaissance confirmed prerequisites and reuse
      points.
- [x] 2026-12-01: Drafted the bounded plan and verification strategy.
- [x] 2026-12-01: Six expert lenses reviewed the plan; revisions reconciled.
- [x] 2026-12-01: Planning lint and full test gates passed.
- [x] 2026-12-03: Final planning publication on draft PR #217; PR title
      normalized and Lody session renamed.
- [x] 2026-12-03: Explicit approval recorded; plan status changed to APPROVED.
- [x] 2026-12-03: EP-M1 walkthrough, cross-links, and maintenance guidance
      added to `docs/users-guide.md`, `docs/design.md`,
      `docs/developers-guide.md`, and `docs/contents.md`.
- [x] 2026-12-03: EP-M1 candidate gates passed sequentially on the dirty
      candidate at HEAD `9b46023`: check-fmt, markdownlint (including
      spelling), nixie, lint, typecheck, test, check-topology, feature-matrix,
      and `cargo test --workspace --doc --no-default-features`. `make test`
      ran 440 nextest tests, 3 doctests, 515 workflow tests plus 5 subtests,
      3 topology boundary tests, and 18 feature-matrix boundary tests. Logs
      are `/tmp/statelet-213-ep-m1-candidate-1-*.out`.
- [x] 2026-12-03: EP-M2 reconciled the complete diff, ticked roadmap 2.1.3
      with the existing completed-item syntax, and updated the documentation
      index. `mapsplice` could not perform the checkbox toggle safely (see
      Surprises & discoveries).
- [x] 2026-12-03: EP-M2 candidate gates passed sequentially at HEAD
      `35ac868` plus the EP-M2 working tree: check-fmt, markdownlint
      (including spelling), nixie, lint, typecheck, test, check-topology,
      feature-matrix, and `cargo test --workspace --doc --no-default-features`.
      `make test` ran 440 nextest tests, 3 doctests, 515 workflow tests plus
      5 subtests, 3 topology boundary tests, and 18 feature-matrix boundary
      tests. Logs are `/tmp/statelet-213-ep-m2-candidate-2-*.out`.
- [x] 2026-12-03: ExecPlan completeness assessment returned one valid
      deviation: the user guide named the `Decision::label` test fixture,
      which the approved plan reserved for developer guidance. Removed the
      fixture name and corrected V2's filtered-parent evidence description.
- [x] 2026-12-03: Repair candidate gates passed sequentially: check-fmt,
      markdownlint (including spelling), nixie, lint, typecheck, test,
      check-topology, feature-matrix, and the no-default-features doctests.
      Logs are `/tmp/statelet-213-ep-m2-candidate-3-*.out`.

## Surprises & discoveries

The user-guide harness rejects Rust fences rather than ignoring them. Both
prerequisite plans already chose links to compiled Rustdoc, making that route
established practice. The published boundary example and captured-span suite
already provide the executable material this task needs; duplicating them would
add maintenance cost without strengthening the documentation outcome.

Firecrawl checked the upstream
[`tracing::instrument` documentation](https://docs.rs/tracing/latest/tracing/attr.instrument.html)
on 2026-12-01. It confirms `skip_all`, late field declaration, and the
separate error event emitted by `err`. This supports the guide distinction; it
does not establish any new Statelet contract or exporter behaviour. The upstream
[`tracing-opentelemetry` documentation](https://docs.rs/tracing-opentelemetry/latest/tracing_opentelemetry/)
was also checked: `otel.name` is an integration-specific override of the span
name sent to OpenTelemetry exporters, not a required Statelet field.

The installed `mapsplice` fails `replace docs/roadmap.md 2.1.3 ...` with
`dependency anchor 2.1.3 was not found in the target roadmap`, because tasks
2.2.1 and 6.2.1 carry `Requires 2.1.3` and reference resolution runs after the
anchor is removed. `insert --after 2.1.2` succeeds but inserts blank lines
between tasks and their sub-bullets and re-indents unrelated sub-bullets in
2.2.1 and 6.2.1. Neither is acceptable churn for a one-character state change,
so roadmap 2.1.3 was ticked with the existing `- [x]` syntax and no numbering
or dependency reference changed.

## Decision log

D1, 2026-12-01: Reuse the complete `src/fields.rs` example, linking it from a
new task-oriented walkthrough. A second executable example or Markdown Rust
runner is unnecessary because the required success/failure boundary already
exists and is tested. This keeps the implementation documentation-only.

D2, 2026-12-01: Keep local-helper guidance explanatory and application-owned.
The existing fixture demonstrates label projections and recording helpers; no
generic recorder, public outcome enum, or shared utility is introduced.

D3, 2026-12-01: Use executed Rustdoc, captured integration observations,
existing behavioural negative cases, and focused prose review. No formal proof
is warranted because the change introduces no new algorithm or invariant.

D4, 2026-12-01: Community-of-experts review accepted the reuse approach.
Pandalump and Wafflecat kept fixture details in developer guidance and removed
an unnecessary source mutation. Telefono and Buzzy Bee narrowed the no-macro
claim to Statelet and distinguished tested absence cases from filtering
assumptions. Doggylump and Dinolump required fail-fast commands, distinct log
names, and embedded existing behavioural scenarios. All findings were applied;
the trade-off is one canonical example with explicit prose review, rather than
a duplicate executable guide. No runtime scope or proof requirement changed.

D5, 2026-12-03: EP-M1's baseline evidence is the planning validation recorded
at the plan commit rather than a fresh pre-edit run; the candidate gate run
followed the documentation edits. The executable state is identical, so this is
a recorded process variance, not a scope change. The first `make fmt` reflowed
the new prose and later `mdtablefix --check` runs are clean; the long inline
documentation links exceed 80 columns only where Markdown lint's non-strict
line-length mode permits an unwrappable link.

D6, 2026-12-03: Tick roadmap 2.1.3 with the repository's existing checkbox
syntax instead of a `mapsplice` structural edit. The only intended change is
the checklist state; `mapsplice` either fails closed on the downstream
`Requires 2.1.3` references or rewrites unrelated spacing, so no structural
edit is justified.

D7, 2026-12-03: The hosted ExecPlan completeness assessment's single finding
was applied. The user guide now describes a label-only helper generically
instead of naming the `Decision::label` fixture, and V2 distinguishes the
specific filtered-parent capture test from a general targeting guarantee. The
assessment's clarification matches `capture_tests.rs` and does not change the
documented contract.

## Outcomes & retrospective

The reviewed planning outcome is a documentation-only recipe reusing the
existing compiled example and semantic tests. All six expert perspectives
converged after the revisions recorded in D4. No usage guidance, runtime code,
roadmap completion, or implementation proof is delivered by this plan-only
change. Planning validation passed on 2026-12-01: `make lint` completed
Rustdoc, Clippy, Whitaker, Pylint, and docstring coverage. `make test` passed
440 Nextest tests, three doctests, 515 workflow tests and five subtests, three
topology command tests, and all 18 feature-matrix command cases. The latter
suite took 6,095.775 seconds under shared build contention; its slow notices
were not failures. Whitaker emitted an unused Cargo configuration-key warning
for `unstable.embed-metadata` on its managed toolchain, but completed normally.
Logs are `/tmp/statelet-213-planning-lint.out` and
`/tmp/statelet-213-planning-test.out`. Final prose checks and publication
results belong in the draft PR validation record.

Implementation was authorized on 2026-12-03. EP-M1 added the user-guide
walkthrough, the design and developer-guide cross-links, and the contents
entry. EP-M2 reconciled the complete diff, ticked roadmap 2.1.3, and confirmed
that no runtime API, dependency, feature, macro, or parser change was
introduced. The work reuses the existing compiled example and captured-span
suite; no formal proof obligation applies because the change introduces no
algorithm or invariant. Residual limits: the example is illustrative rather than
`mdtablefix` evidence, filtered-parent and nested-helper targeting remain
upstream-interface assumptions, and roadmap 2.2 remains open.

Post-EP-M2 candidate gates passed on 2026-12-03 at HEAD `35ac868` plus the
EP-M2 working tree: check-fmt, markdownlint (including spelling), nixie, lint,
typecheck, test, check-topology, feature-matrix, and the no-default-features
doctests. `make test` ran 440 nextest tests, 3 doctests, 515 workflow tests
plus 5 subtests, 3 topology boundary tests, and 18 feature-matrix boundary
tests. Logs are `/tmp/statelet-213-ep-m2-candidate-2-*.out`. Hosted CI and
review evidence belong to the PR record.

## Revision note

- 2026-12-01: Initial draft based on completed prerequisites and existing
  executable documentation. Implementation remains approval-gated.

- 2026-12-01: Applied the six-lens expert review; strengthened evidence
  boundaries and execution instructions without expanding implementation scope.

- 2026-12-01: Recorded successful planning gates and the shared-build delay;
  no implementation scope or acceptance criterion changed.

- 2026-12-03: Marked approved; EP-M1 delivered the walkthrough and EP-M2
  completed the roadmap and index reconciliation.
