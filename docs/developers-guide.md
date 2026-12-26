# Developer Guide

This guide explains the contributor workflow and implementation tooling for the
generated Statelet project.

## Normative references

- [Technical design](design.md) defines crate boundaries, public API decisions,
  and validation gates.
- [Repository layout](repository-layout.md) explains the top-level files,
  directories, and ownership boundaries.
- [Documentation contents](contents.md) indexes the full documentation set.

## Generated project shape

Statelet uses Rust 2024, a pinned nightly toolchain, strict lint settings, and
documented starter code. The current repository is a library project and renders
`src/lib.rs`.

## StateName trait reuse

`statelet::StateName` is a projection over application-owned state, not a state
store. An application owns its enums, transitions, and explicit `match` arms;
its state types may implement the trait when their labels need to be
observable. The runtime crate supplies only the trait and its method, so
Statelet does not own state storage, transition machinery, identifiers, tracing
adapters, or outcome vocabulary.

Reuse the trait from the application crate rather than adding a shared Statelet
fixture. An example enum in a test or doctest stays local to that test and must
not be exported as a parser model or a shared runtime utility. Consumers depend
on the `&'static str` projection alone; they must not assume the label matches
`Debug` output, a numeric discriminant, or a type name. Labels are chosen and
preserved by the implementor, and the trait cannot enforce that policy for
downstream implementations.

## Transition field contract

`statelet::fields` publishes the five `transition.*` tracing field names that
[ADR 0008](adrs/adr-0008-publish-the-transition-tracing-field-contract.md)
makes semver-relevant. The constants are the crate's only copy of the strings:
applications and a future macro reference them rather than restating a dotted
literal, and nothing else in `src/` redefines one. A new field needs an ADR
0008 amendment, a new constant, and the agreement test's expected set widened
in the same change. The constants carry `#[doc(alias = "<dotted name>")]` so a
Rustdoc search for the literal still finds them.

The dotted field-name form stays documented as an equal alternative because the
braced constant form needs both a `tracing` facade whose macros accept braced
names and a resolved `tracing-attributes` 0.1.31 or later — in practice
`tracing` 0.1.43 or later (`tracing` 0.1.42 is yanked) with
`tracing-attributes` 0.1.31 or later. Do not delete either form from the guide
or the rustdoc while both work.

`tests/transition_fields.rs` compiles as an external crate, so it proves the
published surface rather than crate internals. Its `contract` child pins each
constant to a literal written in the test and parses the manifest with the
existing `toml` dev-dependency, so it reads files only through `include_str!`.
Its `docs_agree` child reads every document that names the fields and fails
when one drifts. The capture subscriber in `capture.rs` is test-only and local
to this suite: it is not the structured recorder proposed for roadmap 6.3.1,
and a second suite that needs one should promote it deliberately rather than
import this copy. Fixtures are called only inside `capture`, because a span
created outside a scoped dispatcher can be discarded and an absence assertion
would then pass for the wrong reason.

Roadmap task 2.1.3's conventions-only walkthrough lives in the
[user's guide](users-guide.md#conventions-only-usage-pattern). It links to the
compiled `statelet::fields` Rustdoc example. Keep runnable Rust in Rustdoc and
the user-guide prose linked to it; a Rust fence in the guide would be rejected
by the documented-example loader. Field semantics stay in
[ADR 0008](adrs/adr-0008-publish-the-transition-tracing-field-contract.md), and
the walkthrough links there rather than restating the table.

The fixtures in `tests/transition_fields/downstream.rs` — `Mode`,
`Decision::label`, `ParseFailure::category`, `handle_line`, and the private
`decide` helper that records on its caller's span — are application-shaped test
data, not supported APIs. This task authorizes no extraction of an outcome
type, recorder, or other runtime utility from them. A recording helper must
document which span it targets; a label-only helper such as `Decision::label`
avoids an implicit current-span dependency.

`#[tracing::instrument]` expands to a span guard whose `log`-fallback branch
adds branching the fixture did not write. This repository does not suppress it:
cognitive complexity is gated by Whitaker's macro-aware lint (see the lint
baseline section), which scores the source rather than the expansion, so the
instrumented fixtures need no expectation. Do not add a Clippy
`cognitive_complexity` expectation to them; Clippy no longer gates that lint,
and an unfulfilled expectation fails the build.

`tracing-core` is declared with `default-features = false`: its default
features add the optional `valuable` package to `Cargo.lock`, and `tracing`
already enables the `tracing-core/std` feature the capture subscriber needs.
Check `git diff Cargo.lock` after touching these dev-dependencies; the only
expected change is the two-line dependency list in the `statelet` package
record.

## Local Workflow

Install `rustup` and `uv` first. Local repository Python gateways use managed
CPython 3.14. Native Linux development builds need `clang` and the pinned
`mold` linker; coverage also needs `lld`. The local linker installer requires
`curl`, `sha256sum`, and `tar`. Markdown lint installation needs Node.js and
`npm`.

Run `make install-build-tools` to provision the pinned Rust toolchain,
components, and Linux linker, then `make check-build-tools` to verify them.
Install the Markdown tools with `make install-mdtablefix` and
`make install-markdownlint`. In CI, the shared `setup-rust` action owns the
linkers and `make install-rust-toolchain` installs only additional repository
components. Install the published Nextest binary for `make test` and the
`cargo-audit` binary for `make audit` without source fallback:

```sh
cargo binstall --no-confirm --strategies crate-meta-data,quick-install cargo-nextest
cargo binstall --no-confirm --strategies crate-meta-data,quick-install cargo-audit
```

Install the pinned feature-matrix tool with `make install-cargo-hack`. The
`make feature-matrix` target checks that the installed version matches the
repository pin before running any Cargo checks.

CI provisions Whitaker through the approved shared `install-whitaker` action.
For local setup, follow the existing
[standalone installation](whitaker-users-guide.md#standalone-installation-recommended)
guide, including its `cargo-dylint` and `dylint-link` prerequisites. Local
`make lint` requires the installed `whitaker` executable on `PATH`. Whitaker's
installer-managed toolchain is separate from Statelet's development toolchain.

Use `make all` for formatting, linting, typechecking, tests, the
dependency-topology check, feature matrix, workflow contracts, and spelling.
`make lint` runs rustdoc, Clippy, Whitaker, and the Python lint gateways.
`make test` requires the binary-installed cargo-nextest runner and runs the
Python workflow contracts under managed CPython 3.14, then the topology and
feature-matrix command-boundary suites. The feature-matrix boundary suite
requires `cargo-hack`. `make audit` derives the Rust workspace root with
`cargo metadata`, extracts its manifests under the same managed interpreter,
and runs `cargo audit` once from the workspace root. `make coverage` uses
`cargo llvm-cov` with `lld`.

The generated `Makefile` exposes these public targets:

- `make all` runs formatting checks, linting, typechecking, tests, the
  pinned-input topology check, the feature matrix, and spelling, in that order.
- `make check-fmt` verifies Rust formatting and Markdown formatting.
- `make lint` runs rustdoc, Clippy, Whitaker, Pylint, and the pinned df12
  Python lints. Rust warnings are denied.
- `make typecheck` runs `ty` over every repository Python source and Cargo
  check over the Rust targets.
- `make test` runs cargo-nextest, Cargo doctests, Python workflow contracts,
  then the topology and feature-matrix command-boundary suites in sequence,
  even when invoked with `make -j`. The workflow contracts use pinned
  dependencies and managed CPython 3.14.
- `make feature-matrix` checks the statelet library with no default features,
  the default configuration, each declared feature separately, and all
  features. It requires the pinned `cargo-hack`; install it with
  `make install-cargo-hack`. Absent features such as `tracing` or `serde` are
  not checked until they are declared.
- `make install-cargo-hack` installs the pinned `cargo-hack` release, and
  `make check-cargo-hack` fails unless the installed version matches the pin.
  `make feature-matrix` runs that preflight before any Cargo check, so a stale
  or missing tool is reported instead of silently changing the matrix.
- CI installs the pinned `cargo-hack` tool and runs `make feature-matrix` after
  the topology check. It runs `make test-feature-matrix-command` after coverage
  and the topology command-boundary suite, without inheriting coverage
  instrumentation.
- The Makefile's `_FEATURE_MATRIX_RUSTFLAGS` and `_FEATURE_MATRIX_CARGO_ARGS`
  are private to the matrix recipe. Other targets retain their own flag and
  package selection rather than depending on these variables.
- `make test-feature-matrix-command` runs the ignored command-boundary cases
  sequentially. Its private helper under `tests/feature_matrix_command/` is
  owned by that suite alone; it invokes the real Make target against isolated
  Cargo fixtures, preserves caller `RUSTFLAGS`, and removes each owned fixture
  root before asserting the captured results.
- `make topology-check` applies the dependency-topology policy to Cargo's
  metadata for this workspace. `make check-topology` is the same check with the
  repository manifest pinned, and `make test-topology-command` runs the
  command-boundary cases sequentially. The `#[ignore]`d cases are selected only
  by the dedicated target: `make test` runs that target after its ordinary
  routes, and a bare nextest run never starts a nested Cargo process.
- `make build` builds the debug target.
- `make release` builds the release target.
- `make coverage` writes `lcov.info` using `cargo llvm-cov` and `lld`.
- `make audit` derives the Rust workspace root with `cargo metadata`, parses
  it with managed CPython 3.14, and runs `cargo audit` once from that root.
- `make lint-python` runs Pylint and every message in the pinned
  `df12-python-lints` release over Python files under `.github`, `tests`,
  `scripts`, `benches`, and `benchmarks`.
- `make typecheck-python` runs the pinned `ty` typechecker over the same
  discovered files. Both gateways use managed CPython 3.14; their versions and
  the complete source inventory are defined in the Makefile. Both recipes share
  a failure-aware discovery boundary: an incomplete filesystem traversal aborts
  before either checker runs, and successful filenames are sorted and passed as
  separate arguments. The root `.python-version` selects 3.14 for direct `uv`
  script launches; the [scripting standards](scripting-standards.md) describe
  the managed shebang, lint, typecheck, and test policy without suppressions.
- Workflow contract readers stay under `tests/workflow_contracts`. The
  `suite_provisioning.py` module owns command and runner classification, while
  `suite_discovery.py` owns graph traversal and route inventory for those
  contracts. `markdown_ci_contract.py` and `whitaker_contracts.py` own their
  invocation policies; `workflow_reading.py` provides generic YAML and job
  parsing, `mock_wiring.py` evaluates Make recipes without running them, and
  `topology_wiring_contract.py` holds the topology gate's wiring evidence and
  findings while `topology_wiring_test.py` holds its gold case and negative
  controls. Shared CV-005 coverage policy stays in the pinned upstream library.
  Private helpers split shape validation and individual findings within their
  owning module. These support modules remain test-only; runtime code and
  unrelated document contracts must not depend on them.

- `make markdownlint` checks Markdown files.
- `make spelling` runs the pinned `typos-config-builder gate`, which
  regenerates `typos.toml` from the shared en-GB-oxendict dictionary, checks
  all tracked files, and applies the shared phrase corrections. It never checks
  `typos.toml` for drift.
- `make nixie` validates Mermaid diagrams.

The ADR 0003 and ADR 0004 integration contracts keep their parsing helpers
private to their respective test roots. A borrowed source-document bundle may
group the specific documents a quoted-clause check reads together; its callers
remain the owning contract and its negative controls. ADR 0004's fixed-width
table mapper belongs to its register parser and is reused only by that parser's
typed register-row constructors. Neither helper is a general Markdown parser:
malformed text remains a deliberate test input, and each contract continues to
report its own exact repair message. ADR 0004's note policy shares one
status-row lookup across contribution and cell validation so those checks
cannot silently disagree about which register row a cell selects. Blocking
still scans every matching row: an inadmissible duplicate must block a note.
The register's existing multiset-state type owns its column values and expected
outcome prefix; totality checks and note aggregation reuse that mapping.

GitHub Actions Act validation lives in `.github/workflows/act-validation.yml`.
The main `.github/workflows/ci.yml` workflow deliberately does not run
`make test WITH_ACT=1`; the separate Act workflow runs those slower
container-backed checks in parallel.

Install the published test runner with cargo-binstall's binary-only strategy
before running `make test` locally. The preflight reports this command when the
runner is absent:

```sh
cargo binstall --no-confirm --strategies crate-meta-data,quick-install cargo-nextest
```

## Tested user-facing examples

The executable fences in `README.md` and `docs/users-guide.md` are the current
user-facing examples. Each fence has a unique `<!-- tested-example: ... -->`
marker. The integration test at `tests/documented_examples.rs` loads the
published Markdown through `tests/documented_examples/loader.rs`, rejects
unmarked or malformed fences and duplicate identifiers, and runs each Bash
example from the repository root. The behaviour-driven scenarios in
`tests/features/documented_examples.feature` use the same loader. Register any
additional user-facing Markdown document in the loader's inventory. Its
`Document` descriptor binds compiled Markdown to its repository path for
diagnostics. Keep the parser and its state private to this test harness; both
test entry points use the shared loader, and it is not a general Markdown API.

`tests/documented_examples/runner.rs` owns execution. Its private
`CommandRunner` port exists so the runner's failure handling is exercised with
a simulated shell, while `BashRunner` stays the only implementation that spawns
`bash` from the checkout root. Keep that port scoped to this harness: it is not
a repository-wide command-execution abstraction, and a second caller should
reuse the harness rather than widen it. The parser's regression and property
cases live in `loader_cases.rs`; the runner's execution cases live in
`runner_cases.rs`.

Keep example commands deterministic and safe to run repeatedly. Do not put
`make all` or another test-running command in a fenced example: `make test`
executes these examples, so that would recurse. For comprehensive validation,
refer readers to `make all` in prose.

## V0.1 exit-register contract

`tests/v0_1_exit_register_contract.rs` owns the integration-test scenarios for
ADR 0003. Its private `tests/v0_1_exit_register_contract/support.rs` child owns
only the pure Markdown parser and policy predicates used by those scenarios.
Its private `tests/v0_1_exit_register_contract/support/split_case.rs` child,
called only by `support.rs`, owns the R1 companion-document split-case policy.
Its private `tests/v0_1_exit_register_contract/fixtures.rs` child owns the
canonical valid-register fixture shared by the integration scenarios. Its
private `tests/v0_1_exit_register_contract/regression_controls.rs` child owns
edge-case parser and citation scenarios. Keep these modules test-only: do not
reuse them from runtime code or other document contracts. A future contract
with different document grammar should own its own parser, policy, and
regression boundary rather than extending these children.

The register is machine-checked against the cited design passages, glossary,
and roadmap gates. Changes to design sections 11.1, 11.2, 13.6, or 13.7, or to
roadmap tasks 2.2.3, 3.1.3, or 4.3.1, must update ADR 0003 and its test
together when `make test` reports deliberate document drift.

Each ADR 0003 gate binds a roadmap task by its number, and that task may be
open or completed. The binding stays numeric because ADR 0003's gate table
states task numbers and the roadmap calls its numbers stable identifiers, so a
renumbering that strands a gate must fail loudly. The roadmap must hold exactly
one task line with the bound number, and a duplicate fails the contract. A
completed gate task is not a failure: a gate task is completed when its
decision is recorded, and the contract reads the checklist mark `- [ ]` or
`- [x]` before the number. Complete roadmap tasks with `mapsplice complete`,
which writes the `- [x]` mark and keeps the task's number in place. The gate
mutation tests build their fixtures from a controlled roadmap, so they keep
testing absence, renumbering, and duplication after a live gate task is
completed.

The contract test keeps `googletest` and `pretty_assertions` test-only. It uses
`googletest` for matcher-based assertions that identify the affected verdict
combination, and `pretty_assertions` for readable diffs when parsed document
rows differ. Neither dependency belongs in the runtime crate.

## StateName consumption contract

`tests/state_name_consumption_contract.rs` owns the integration-test scenarios
for [ADR 0004](adrs/adr-0004-define-the-statename-consumption-evidence.md). Its
child modules each own one invariant class rather than a share of the text:
`parse.rs` holds the one delimited-table syntax function, `types.rs` the
register vocabulary and the `ParseError` messages, `claims.rs` what an evidence
cell's words say — a citation, a consumer, a required property, or the strings
an `Enumerated` cell must list — and `policy.rs` what those answers oblige,
naming admissibility, the note verdict, and the four obligations each cell
carries. The checks that bind two documents to each other are one module per
binding: `clauses.rs` for quoted-clause resolution, `registers.rs` for the
cross-register checks and the status register's own consistency, and
`roadmap.rs` for the roadmap's task-record grammar, the gate table, and the
success criterion. `notes.rs` holds the scan of `docs/validation-notes/` and
the scratch roots its controls scan instead, and `fixtures.rs` the row
constants the negative controls build documents from. `claim_properties.rs` is
not a scenario module: it holds the property suite over the evidence predicates
— generated properties rather than named scenarios. That module is why
`proptest` appears under `[dev-dependencies]` in `Cargo.toml`: the evidence
predicates read arbitrary text, so their invariants are properties rather than
cases, and `proptest` is the only dependency the contract adds. It is test-only
and reaches no shipped binary.

The scenarios sit in seven modules, one per invariant class, so that the
400-line cap binds each part of the contract alike:

- `anchor_scenarios.rs` — the template and the roadmap as bindings: does the
  blank form instantiate the register, and does the roadmap still carry the
  nouns the register maps?
- `claims_scenarios.rs` — what an evidence cell may say: accepted citation
  shapes, and the words a cell may and may not use for a consumer or a property.
- `clause_scenarios.rs` — whether the clauses ADR 0004 quotes still resolve, and
  against which task's record a roadmap quotation is bound; the subject is the
  quotation, where `anchor_scenarios.rs` resolves a gate fragment.
- `criterion_scenarios.rs` — which copy of a sentence is the success criterion
  when the same clause is quoted in more than one document.
- `note_scenarios.rs` — a note's cells and the verdict they resolve to,
  including the blocking statuses and the contradictions.
- `register_scenarios.rs` — how the registers parse, and their internal
  consistency.
- `scan_scenarios.rs` — the directory scan: which files it reads, what an
  unreadable or absent directory means, and the end-to-end path over a
  populated scratch tree.

A note drawn from a repository this roadmap does not own follows
[ADR 0009](adrs/adr-0009-record-the-unmerged-spike-rule-for-validation-evidence.md):
the cited commits come from an unmerged spike branch, the register describes
what has landed, and the
[validation notes README](validation-notes/README.md#writing-a-note) states the
citation rule.

The contract reads ADR 0004, the template, `docs/design.md`, `docs/roadmap.md`,
and `docs/adrs/adr-0002-scope-statelet-to-transition-boundary-marking.md` with
`include_str!` and parses them. Four edits break it by design, and each reports
where to repair the document rather than what Rust expects:

- Changing a register's field names, statuses, admissibility flags, or
  contributions. Both the blocking set and the verdict are read from the
  register, so ADR 0004 and `fixtures.rs` must change together.
- Rewording roadmap task 1.1.3's success criterion, or removing a criterion
  noun a register field maps. The task text is the link between the roadmap and
  the instrument.
- Rewording the three clauses ADR 0004 quotes in its evidence section, or moving
  one to a different section of its source.
- Changing the template's fields or their order. The template is the schema
  every future note instantiates.

The gate table binds gates to roadmap tasks by title *fragment*, not by task
number, so completing a bound task or renumbering the roadmap does not break
the build. That is deliberate: the project's `mapsplice` tooling renumbers
tasks, and a numeric binding would freeze four numbers — the four gates S1 to
S4 ADR 0004's table names. ADR 0003's exit register reaches the opposite
conclusion for its own three because there the roadmap numbering is
load-bearing rather than incidental, and the two are not in conflict: each
binds by the identifier its decision actually consumes.

### The one lint exemption

`dylint.toml` exempts exactly one module —
`state_name_consumption_contract::notes` — from Whitaker's
`no_std_fs_operations`, which denies `std::fs` in integration-test crates. The
lint cannot be suppressed by any Rust attribute; a `dylint.toml` entry is the
only working mechanism, and the path-scoped form is the narrower one. The
exemption is confined to `notes.rs` so that every parser, policy predicate and
invariant check in this contract stays under the lint. The exemption carries
its rationale in the `dylint.toml` comment beside it.

`camino` enumerates the directory (`read_dir_utf8`) and yields a path per
entry, but has no content-read API, so the content read is the one operation
that needs `std::fs`.

### Filling a note

A Phase 2 engineer copies `docs/phase-2-validation-note-template.md` to
`docs/validation-notes/<task>-<subject>.md` and commits the filled copy with
the work that produced it. The template is never edited to record an
observation: editing it changes the schema for every future note and breaks the
contract that checks the form against the register it instantiates.

A note declares which contract owns it with a marker comment on a line of its
own, which is what lets several unrelated decisions share one directory. A file
without the `<!-- state-name-note -->` marker is ignored by this contract
entirely, including a note written for another decision.

A note that selects a blocking status is still committed, still useful and
still checked. It resolves to `Not resolved`, names the blocking field and
status, and contributes nothing to the verdict. Such a note is never deleted to
make the suite pass: a blocked note that names its blocker is a finding, and
the finding is the point.

## Macro cost benchmark notes

Copy the fenced register from
[`docs/macro-cost-benchmark-note-template.md`](macro-cost-benchmark-note-template.md)
to a task-named file in `docs/validation-notes/`. The benchmark contract uses
`<!-- macro-cost-note -->`, separate from ADR 004's StateName marker. Record
the real `mdtablefix` and synthetic 20-transition comparisons as independent
notes; the G3 roadmap task selects both notes for the same macro and design
revisions. Put selected-note links in each completed task's `Success:`
criterion. The private roadmap parser treats the least-indented child dash
bullets as direct task items; a nested `Success:` does not select evidence.

`tests/macro_cost_note_contract.rs` owns the private benchmark schema and its
capability-filesystem boundary. The schema helpers stay inside this integration
test because they encode this register and its roadmap links; do not promote
them to a shared Markdown parser or reuse the StateName policy. The per-opener
placeholder check belongs only to this contract's lexical policy; it is not a
general Rust or Markdown parser. The directory reader treats a missing notes
directory as empty before Phase 4, and reports enumeration or file-read errors
with the affected path. The contract's private `evidence.rs` child handles only
the `Field | Value | Evidence` register. ADR 003's separate five-column
exit-register parser keeps its own schema and validation rules.

The macro-cost contract keeps field names, table values and evidence prose as
borrowed text until validation. Unknown or duplicate fields and placeholder
values must remain available so the contract can report the exact input that
needs repair. Its `types.rs` child names the roles that cross function
boundaries — task identifier, document path, revision, source line, field name
and table cell — as copyable `&str` wrappers. Construct them with a tuple
literal at the point where text is read. The wrappers assert no invariant and
keep the raw value reachable, so they are role names rather than validating
types; do not add fallible constructors or turn them into a general text
library.

The contract binds roadmap tasks 4.2.2 and 4.3.1 by number and checks required
phrases in design section 11.7 and each task body. Renumbering or rewording
those bindings requires updating the contract and its fixtures alongside the
live documents.

## Dependency-topology check

`make topology-check` runs `tests/topology_check.rs`, which applies a closed
policy to Cargo's own metadata for this workspace. `make check-topology` is the
form that pins the repository manifest and ignores any fixture override, and
`make test-topology-command` runs the command-boundary cases after the ordinary
tests.

Routine validation reaches both forms. `make all` runs `make check-topology`
after tests and before the feature matrix and spelling, so the pinned form runs
without an operator remembering it. `make test` ends with
`make test-topology-command` and `make test-feature-matrix-command`, after
nextest, the doctests, and the workflow contracts. CI mirrors that split: a
`Check declared dependency topology` step runs `make check-topology` once
between the nextest installation and the audit, a
`Test the topology command boundary` step runs `make test-topology-command`
after the coverage action, and a `Test the feature matrix command boundary`
step runs `make test-feature-matrix-command` after the topology
command-boundary step. CI also runs `make feature-matrix` after the topology
check. The command-boundary steps are deliberately separate from coverage: each
boundary case starts a nested Cargo process, and the steps therefore avoid the
coverage action's environment — its instrumentation, its `RUSTFLAGS`, and its
clang/lld linker settings. The avoidance is scoped to that environment, not to
flags generally: the recipe still composes any `RUSTFLAGS` it inherits, and the
harness hands Make the caller's original value so the nested recipe composes
them only once.

`tests/workflow_contracts/topology_wiring_test.py` holds that wiring contract,
with the evaluation and finding functions in the sibling
`topology_wiring_contract.py`. It evaluates `make -n` output for `all`, `test`,
and `check-topology` and parses CI with the strict workflow reader, so the live
repository and each negative control are judged by the same finding functions.
`tests/workflow_contracts/mock_wiring.py` owns the single `make -n` and
recipe-folding boundary that this contract, the CV-005 contract, and the build
standard share. Fifteen mutations — an unpinned `make all`; a missing,
conditional, or misordered CI check step; a missing command step; a missing or
unguarded test gate; a missing caller-flags copy; an inherited coverage
environment at step, job, or workflow scope; an open policy selector; an early
success line; and a parallel composite target — must each be reported. Deleting
the CI step from the real workflow was observed to fail the contract before it
was restored, so the negative control holds against the repository and not only
in memory.

The modules own distinct concerns and must stay that way:

- `tests/topology_check/policy.rs` is pure. It reads a metadata `Value` and
  returns `Ok(())` or the first `TopologyViolation`, and never prints, spawns,
  or decides a process status. Every rule lives here, so a case never needs
  Cargo.
- `tests/topology_check/metadata.rs` is the acquisition adapter and the only
  place the check touches process state. It reads `CARGO` and the optional
  `STATELET_TOPOLOGY_MANIFEST_PATH`, runs
  `cargo metadata --no-deps --format-version 1`, checks the exit status before
  parsing stdout, and returns a `MetadataError` that stays distinguishable from
  a policy rejection.
- `tests/topology_check/fixtures.rs` and `policy_cases.rs` hold the accepted
  document and the named partitions. `claim_properties.rs` holds metamorphic
  properties over the same evaluator, and `behaviour.rs` the `rstest-bdd`
  scenarios from `tests/features/topology_check.feature`.
- `tests/topology_command.rs` is the only place the *command* is exercised. Its
  cases are `#[ignore]`d because each starts a nested Cargo process, so a
  routine or coverage run must never select them. The dedicated gate selects
  them with `--run-ignored only --no-tests fail --test-threads=1`.

The command-boundary harness passes the fixture as
`TOPOLOGY_MANIFEST_PATH=<path>` on the make command line, not as an exported
environment variable. The recipe assigns `STATELET_TOPOLOGY_MANIFEST_PATH` from
that variable, so an environment value is overwritten and every case would
check the repository manifest while reporting success. `make test` and
`make test-topology-command` clear the variable at their own boundary with
`env -u`, and `check-topology` pins the repository manifest *after* the nested
`topology-check` target's assignment, so a stray value cannot redirect routine
validation. The topology wiring contract also evaluates
`make -n check-topology TOPOLOGY_MANIFEST_PATH=<healthy fixture>` and requires
the repository manifest in the printed recipe, which fails if the pin is
softened to a default rather than an override.

Two test modules hold every waiver of the repository's `disallowed_methods`
policy for `std::env::var*`, each through scoped `#[expect]` attributes that
carry a reason. `tests/topology_check/metadata.rs` reads the Cargo executable
and the manifest override; `tests/topology_command/harness.rs` reads the
caller's `RUSTFLAGS` and the copy the recipe keeps beside it. The waiver is not
general: a test binary has no caller that could inject those inputs, and the
environment is the only channel through which they arrive. Read the environment
anywhere else and the lint should catch it.

`cap-std` is a development dependency because the harness writes fixture
manifests through an opened capability handle (`Dir::create_ambient_dir_all`
followed by `create_dir_all` and `write` on the handle). Ambient `std::fs`
writes would trip Whitaker's `no_std_fs_operations` lane, and the capability
handle also confines a fixture path that escapes the scratch directory.

When the check fails, read the message before changing the policy. A
`MetadataError` means the check could not *see* metadata — usually a manifest
path that does not exist or a Cargo that refused to parse it — and no policy
was consulted. A `TopologyViolation` names both the violated rule and the
repair. Adding the first macro package is an evidence-led roadmap change, not a
Makefile edit, and the diagnostic says so.

## Development build standard

LLVM is the default codegen backend: the estate standard dropped Cranelift,
with review due 14 May 2027 (see the
[concordat decision record](https://github.com/leynos/concordat/blob/main/docs/adrs/adr-0004-cranelift-is-not-part-of-the-rust-build-standard.md)).
Uncommenting the selection in `.cargo/config.toml` is a persistent opt-in and
must come with an update to `tests/codegen_backend_contract.rs`. For a one-off
opt-in, pass `--config 'profile.dev.codegen-backend="cranelift"'`; Cranelift
does not unwind, so no test may rely on a caught panic under it, and an
inherited `CARGO_PROFILE_*_CODEGEN_BACKEND` can still select it. Cargo
development builds use the parallel frontend (`-Zthreads=8`) and Linux
clang/linker setup configured in `.cargo/config.toml`. Cargo takes `RUSTFLAGS`
from one source; assigning it replaces the config's build and target Rust
flags, while the configured linker selection remains active. Make's development
recipes compose inherited flags with `STANDARD_RUSTFLAGS` to retain the
parallel frontend and Linux linker argument. The lint, typecheck, test, and
coverage targets also add `-D warnings`; `make build` does not. The pinned
linker binary is installed and checked locally by `make install-build-tools` and
`make check-build-tools`. CI's pinned `setup-rust` action owns the Linux
linkers; the following `make install-rust-toolchain` installs Statelet's
additional Rust components without downloading the linker again.

The Linux linker selector assumes native compilation, where clang targets the
host. A cross-compilation to another Linux target would also match the selector
and needs an explicit target compiler and sysroot; Statelet does not configure
cross-compilation today.

The development profile also follows the dev-build footprint standard: it sets
`incremental = false` and `debug = 0` in `Cargo.toml`, and `.cargo/config.toml`
sets the native Cargo key `[unstable] embed-metadata = false`, which
`nightly-2026-07-31` and later pins use to avoid duplicated metadata in `.rlib`
files; Cargo still produces the corresponding `.rmeta` metadata. Do not replace
it with a raw `rustc` metadata flag; those broke build scripts.
`tests/dev_build_footprint.rs` holds the three settings.

Release builds use Cargo's LLVM release profile. Coverage uses LLVM code
generation and `lld` because coverage instrumentation is LLVM-specific; the
local target and shared CI action provide that override. Without it, Cranelift
rejects coverage instrumentation:

```text
error: `-Cinstrument-coverage` is LLVM specific and not supported by Cranelift
```

The diagram covers direct Cargo development commands and the Make development,
coverage, release, and Whitaker routes. Direct Cargo commands use Cargo's
configured Rust flags when `RUSTFLAGS` is unset. A direct Cargo release command
follows that same configuration path for Rust flags; the release branch below
describes `make release`.

```mermaid
flowchart TD
    accTitle: Rust flags and linker paths
    accDescr: Direct Cargo defaults, Make development, coverage, release, and Whitaker flag and linker routes.
    Start[Direct Cargo development command or Make target] --> Assigned{RUSTFLAGS assigned?}
    Assigned -->|No| Config[Cargo configuration Rust flags]
    Assigned -->|Direct Cargo with caller flags| Caller["LLVM dev profile; caller RUSTFLAGS replace config flags"]
    Assigned -->|Development Make target| Compose[Inherited flags plus STANDARD_RUSTFLAGS]
    Assigned -->|Coverage Make target| Coverage[Coverage flags and LLVM backend]
    Assigned -->|Release Make target| Release["Inherited RUSTFLAGS or empty; no added standard flags"]
    Assigned -->|Whitaker Make target| Whitaker[RUSTFLAGS empty]
    Config --> Fast["Parallel frontend; LLVM dev profile"]
    Compose --> Fast
    Fast --> Linux{Native Linux target?}
    Linux -->|Yes| Mold["Configured clang linker; mold argument in selected flags"]
    Linux -->|No| Platform[Cargo default platform linker]
    Caller --> CallerLinux{Linux target?}
    CallerLinux -->|Yes| CallerClang["Configured clang linker; caller flags apply"]
    CallerLinux -->|No| Platform
    Coverage --> CoverageLinker[clang with lld]
    Release --> ReleaseProfile[Cargo LLVM release profile]
    ReleaseProfile --> ReleaseLinker["Cargo linker selection; inherited flags may include mold"]
    Whitaker --> WhitakerTool["Installer-managed toolchain; no development flags"]
```

*Figure 1: Direct Cargo commands use configured Rust flags only when
`RUSTFLAGS` is unset; caller assignments replace those flags. Development Make
targets append `STANDARD_RUSTFLAGS`, with `-D warnings` added by lint,
typecheck, test, and coverage but not `make build`. Coverage uses LLVM with
`lld`. `make release` adds no standard flags, but retains inherited caller
flags and Cargo's LLVM release profile. Whitaker clears `RUSTFLAGS` and uses
its installer-managed toolchain. Caller `RUSTFLAGS` do not replace the Cargo
development profile's codegen backend. The configured Linux clang linker
remains active independently of `RUSTFLAGS`; other targets use Cargo's default
platform linker.*

Whitaker uses its installer-managed toolchain and does not receive the
repository's development `RUSTFLAGS`. `make lint-whitaker` sets
`DYLINT_RUSTFLAGS=-Dwarnings` instead (one word, as the Make contract parses
recipe assignments), which Dylint applies only to the analysed crates, so a
Whitaker finding (for example one from the experimental
`macro_aware_cognitive_complexity` lint) fails the gate rather than printing a
warning. The toolchain and CI routes are checked by the build and workflow
contracts.

## Lint baseline

The authoritative Rust lint tables live in the root `Cargo.toml`, with Clippy
complexity thresholds and disallowed-method details in `clippy.toml`. The
selected Concordat package versions and the approved environment-access
extension are recorded in the
[baseline execution record](rust-baseline-execution.md). Statelet is currently
a single crate and uses `[lints.*]` tables. If it becomes a workspace, move the
shared tables to `[workspace.lints.*]` and make every member inherit them with
`[lints] workspace = true`; do not create a workspace just to match an example.

Fix findings at source. A suppression needs a narrow, valid scope and a reason
tied to evidence; fixtures and helpers do not become exempt merely because a
test consumes them. Keep direct environment reads and mutations behind injected
configuration or process-state dependencies. Recognized test bodies may use
`expect` with a reason, while shared fixtures and setup helpers remain
fallible. Whitaker's experimental `macro_aware_cognitive_complexity` gates
cognitive complexity at `max_complexity = 9`, CodeScene's ceiling;
`dylint.toml` opts in with
`[whitaker] experimental = ["macro_aware_cognitive_complexity"]`. Clippy no
longer gates it, because its `cognitive_complexity` scores code after macro
expansion and counts branching a macro generated. Fix a finding by extracting
named helpers, never by raising the threshold. The other ceilings are 4
arguments, 70 lines, and 4 levels of nesting. `rust-toolchain.toml` pins the
nightly components for Clippy, rustfmt, LLVM tools, Cranelift, and
rust-analyzer.

## Markdown tooling

`make fmt` and `make check-fmt` use `mdtablefix` 0.6.1. Install that exact
Cargo package with `make install-mdtablefix`. CI installs the same version
through the pinned shared action. Install `markdownlint-cli2` 0.23.2 locally
with `make install-markdownlint`; it installs the exact package version bundled
by the pinned CI action. The Makefile records both versions, so update them
only alongside their CI action pin and bundled package version.

## Spelling policy

The tracked `typos.toml` is generated from the shared estate dictionary and the
repository-specific `typos.local.toml` overlay. Never edit generated entries by
hand. Add only narrow repository terminology to the overlay.

`make spelling` runs `typos-config-builder gate`, pinned by
`TYPOS_CONFIG_BUILDER_VERSION` in the `Makefile`. The gate regenerates
`typos.toml`, runs its pinned Typos release over all tracked files, and
enforces the shared phrase corrections, which Typos cannot express because it
splits hyphenated phrases into separate words. Commit the regenerated file; a
tracked `typos.toml` is never checked for drift, because the shared dictionary
is live. The builder refreshes the shared dictionary into the untracked
`.typos-oxendict-base.toml` cache only when the authority is newer, records
refresh metadata in `.typos-oxendict-base.json`, and reuses a valid local cache
when the authority is unavailable.

Quoted APIs and identifiers retain their upstream spelling; put them in
backticks or fenced code blocks where practical rather than adding broad
word-level exceptions.

## Coverage publication

Main owns both persistent coverage outputs, following concordat's CV-005 rule.
Pull requests measure coverage in `ci.yml` with `with-ratchet: 'true'` and
`publish-artefact: 'false'`, so they check the ratchet against the stored
baseline and do nothing else: no pull request uploads a report, runs
`cs-coverage`, receives `CS_ACCESS_TOKEN`, or contacts `codescene.io`.
CodeScene accepts an upload only for an analysed branch, which a pull request
head is not, and its check mode fails on every project whose coverage gates are
off. What the split takes off the pull request is the call to the service; the
CLI archive is already pinned by digest.

`.github/workflows/coverage-main.yml` is the one publisher. It runs on a push to
`main` and on dispatch. A push to `main` writes the ratchet baseline; a
dispatch reads the stored baseline without advancing it. The workflow uploads
to CodeScene only when both hold:

- a `Check CodeScene token` step, whose sole command is
  `echo "available=${{ secrets.CS_ACCESS_TOKEN != '' }}" >> "$GITHUB_OUTPUT"`,
  reports the token as set; the expression is evaluated before the shell runs,
  so the step binds nothing;
- `github.ref == 'refs/heads/main'`, since a dispatch may name any branch.

The upload passes the token only as `access-token`, never through an `env`: the
upload action is composite and hands its step's `env` to the nested steps it
runs. The concurrency group is `${{ github.workflow }}-${{ github.ref }}` and
never cancels. Runs for the same ref never overlap, and a newer trigger
replaces an older pending run rather than queueing behind it. Runs on other
refs may overlap a `main` run, but the upload's ref conjunct keeps them from
publishing. GitHub does not promise to start runs in trigger order, so this
does not guarantee commit order. A manual re-run of an older run keeps its SHA
and its run id: it republishes that commit's coverage to CodeScene. Its
baseline cache key is the original run's, so it saves a baseline only when that
entry is absent: the original run saved none, or the entry has expired or been
evicted. Two gaps are known and accepted. A Dependabot pull request merged by
the automerge workflow with `GITHUB_TOKEN` fires no push, so it publishes
nothing until the next push to `main` (shared-actions #518). A dispatch that
replaces a pending push uploads coverage, but `generate-coverage` saves the
baseline only on a push, so the baseline stays behind until the next push
(shared-actions #518).

`make test-workflow-contracts` holds the rule by running
`cv005-contracts check`, the shared contract library in `leynos/shared-actions`
(`packages/cv005-contracts`), from a full commit named by `CV005_CONTRACTS_REF`
in the Makefile, then the mutation-testing and build-standard pytest contracts
in `tests/workflow_contracts/`. A fix to the rules is therefore a pin bump. The
target needs `uv`, which fetches the Python 3.13 the library runs under. The
repository's one parameter is its `repository` name in `.github/cv005.toml`.
The library proves each clause against breaching fixtures as well as against
the real workflows: the pull-request clauses run over every workflow a pull
request can reach through local `uses:` calls, the host and token clauses read
every scalar in each document, the upload condition is split on `&&` with any
`||` refused, and workflows are parsed with duplicate keys refused.

[`cv005_wiring_test.py`](../tests/workflow_contracts/cv005_wiring_test.py)
holds the local wiring: the pin is a full commit, the target runs the pinned
checker with `check --repository .` under Python 3.13, `.github/cv005.toml`
names this repository, `make all` includes the target, and CI runs it. The
decision is recorded in
[ADR 0005](adrs/adr-0005-adopt-the-shared-cv-005-contract-library.md).

## Workflow pins and Dependabot

Dependabot owns the upgrade of GitHub Actions and reusable workflows, including
calls into `leynos/shared-actions`. Contract tests that assert a caller's exact
commit SHA create a lockstep dependency: every time Dependabot opens a bump PR,
the test fails until a human edits the pinned constant to match. That defeats
the purpose of automated dependency updates and turns a routine bump into a
manual chore.

Contract tests may still verify the *shape* of a reusable-workflow caller. They
must not verify the specific SHA value.

- Do assert the workflow references the correct reusable workflow path.
- Do assert the ref is pinned to a full 40-character commit SHA, not a
  mutable branch such as `main` or `rolling`.
- Do assert the expected `on:` triggers, least-privilege `permissions:`, and
  the inputs the caller relies on.
- Do not hard-code the current SHA value as an expected string. Match it with
  a pattern instead.
- Do not fail a test purely because Dependabot bumped the pinned SHA.

```python
import re

SHA_RE = re.compile(r"^[0-9a-f]{40}$")

def test_uses_pinned_full_sha(caller_step):
    ref = caller_step["uses"].split("@")[-1]
    assert SHA_RE.match(ref), f"expected a 40-hex commit SHA, got {ref!r}"
```

If a workflow's behaviour genuinely depends on a feature only present from a
particular commit onwards, express that as a comment or a changelog note, not
as a test assertion on the SHA string.

### Security audit ignores

Security audit jobs may set `CARGO_AUDIT_IGNORES` for narrowly scoped RustSec
advisories that affect unused or tooling-only dependency paths. Keep each
ignore tied to a documented runtime impact analysis, and remove it when the
affected dependency leaves the graph or the project starts using the advised
runtime path.

## Mutation-testing workflow contract tests

This repository runs scheduled, informational mutation testing through a thin
[caller workflow](../.github/workflows/mutation-testing.yml). It delegates to
the shared reusable workflow
`leynos/shared-actions/.github/workflows/mutation-cargo.yml`. The heavy lifting
— running `cargo-mutants` and summarizing survivors — lives in
`shared-actions`; this repository carries only declarative configuration. The
run is **informational only**: it never gates a pull request. Survivors are
reported through the job summary and downloadable artefacts so they can be
triaged into tests, not enforced as a blocking check.

The workflow runs on a **daily schedule** and on **manual dispatch**; select a
branch in the Actions "Run workflow" control to exercise a feature branch.

The caller passes a small set of configuration inputs, each carrying intent:

- `extra-args` — arguments forwarded to `cargo-mutants` (here
  `--all-features`) so the mutation run matches the CI test baseline
  (`CARGO_FLAGS = --all-targets --all-features`); a mismatch would report
  feature-gated code as untested.
- `install-mold` and `install-clang-lld` — both `'true'`, so `setup-rust`
  installs `clang`, `lld`, and `mold` before mutation runs, mirroring the
  linker setup that `.cargo/config.toml` makes mandatory for every cargo build;
  without them, mutated builds would fail before a single mutant could be
  tested. CI, coverage-main and act-validation pass the same two inputs to
  their own `setup-rust` steps instead of an `apt-get` step.

The `uses:` reference pins the shared workflow to a full 40-character commit
SHA rather than a branch or tag, so a force-push upstream cannot silently
change what runs here. The contract test asserts only that the pin is a full
commit SHA, not a particular value, so Dependabot bumps it automatically
without any accompanying test edit.

Because the caller is configuration rather than code, a contract test in
[mutation_testing_test.py](../tests/workflow_contracts/mutation_testing_test.py)
pins the shape it must uphold, failing the pull request when the caller drifts
— repointing the pin at a branch, widening the token scope, or dropping the
linker setup or feature configuration — rather than letting the breakage
surface only in a scheduled run. The test module self-skips when the workflow
file is absent, so it does not fail in working copies that omit `.github/`. Run
it locally with `make test-workflow-contracts`. The test validates:

- the `uses:` reference targets `mutation-cargo.yml` pinned to a full commit
  SHA;
- the job is named `mutation` and is the only job in the workflow;
- the `with:` block carries exactly the expected `extra-args`,
  `install-mold`, `install-clang-lld`, and component-only `setup-commands`;
- job permissions are least-privilege (`contents: read`, `id-token: write`)
  and the workflow-level default token scope is empty;
- `concurrency` serializes runs per ref without cancelling one in progress;
  and
- the triggers keep the daily schedule and a plain `workflow_dispatch` with no
  legacy branch input.

## Consumer workflow parsing

`tests/workflow_contracts/workflow_reading.py` is private support for the local
build-tool, Markdown, mutation, and Act invocation contracts. It parses YAML
without losing duplicate keys or ambiguous booleans, enumerates jobs and steps,
and classifies local workflow references. Only those consumer contracts may use
it. Coverage publication and token policy remain in the pinned shared CV-005
library; local tests must not duplicate that policy.

## YAML lint

`make lint` runs `make yamllint` and `make actionlint` as prerequisites.
`make yamllint` runs `yamllint --strict` over every tracked `.yml` and `.yaml`
file, reading `.yamllint.yml`, which extends the estate base
`.yamllint-estate.yml` (a verbatim copy of the concordat canon; do not edit
it). The base ignores Helm chart templates (`**/charts/**/templates/`), so a
tracked file there is passed to yamllint but not checked, and a local `ignore`
in `.yamllint.yml` replaces that entry rather than adding to it. Run it from
the repository root, because yamllint resolves `extends` against the current
directory. `make actionlint` checks the GitHub Actions workflows, accepting the
runner labels in `.github/actionlint.yaml`, and runs ShellCheck over their Bash
and `sh` `run:` scripts when it is on `PATH` (it skips PowerShell steps).

Install the tools locally at the versions CI uses:
`uv tool install yamllint==1.38.0`, and the `actionlint` 1.7.12 and
`shellcheck` 0.11.0 release binaries (a package manager's builds can differ and
change what the lint reports). CI installs the same pinned versions with the
`install-yaml-lint` action of `leynos/shared-actions` before it runs
`make lint`. The `YAMLLINT` and `ACTIONLINT` variables name the commands when
they are not on `PATH`.
