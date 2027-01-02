# Documentation contents

[Documentation contents](contents.md) is the index for Statelet's documentation
set.

## Project guides

- [User guide](users-guide.md) explains the current user-facing Statelet
  status, expected user model, conventions-only boundary walkthrough, and
  design signposts.
- [Developer guide](developers-guide.md) explains the local workflow and
  implementation tooling for contributors.
- [Repository layout](repository-layout.md) explains the generated project's
  top-level files, directories, and ownership boundaries.
- [Documentation style guide](documentation-style-guide.md) defines the
  spelling, structure, Markdown, Architecture Decision Record (ADR), Request
  for Comments (RFC), and roadmap conventions used by this documentation set.
- [Phase 2 validation note template](phase-2-validation-note-template.md) is
  the blank form a Phase 2 engineer copies to record a `StateName` consumption
  observation; it is the schema ADR 0004's rule reads, not design material.
- [Macro cost benchmark note template](macro-cost-benchmark-note-template.md)
  is the blank form for the real `mdtablefix` and synthetic 20-transition cost
  comparisons; its private contract guards the Phase 4 evidence prerequisites.
- [Validation notes directory](validation-notes/README.md) is the directory
  those filled forms are committed to, and explains how a note is named and
  marked.
- [2.2.1 `ProcessBuffer` validation
  note](validation-notes/2.2.1-mdtablefix-processbuffer.md) records the
  conventions-only observation on `mdtablefix`, blocks on the unnamed upstream
  state, and reports the unmerged spike in its prose sections.
- [2.2.2 continuation validation
  note](validation-notes/2.2.2-mdtablefix-continuation.md) records the
  conventions-only observation on `mdtablefix` continuation handling and
  reports the unmerged spike in its prose sections.
- [2.2.3 Phase 2 exit
  note](validation-notes/2.2.3-phase-2-exit.md) records the four-form
  comparison, the revised-attribute mockup, the owner's assessments, and the
  `G1` decision `Continue: provisional E3 (conventions and macros)`; it is an
  unmarked gate-decision note.

## Execution plans

- [`docs/execplans/`](execplans/) holds the living design-and-delivery
  documents written before larger tasks:
  - [Record the transition-boundary scope decision as an ADR](execplans/1-1-1-record-the-transition-boundary-scope-decision-as-an-adr.md)
    carries ADR 0002 from its question to its acceptance criteria.
  - [Record the three possible v0.1 exits](execplans/1-1-2-record-the-three-possible-v0-1-exits.md)
    carries ADR 0003 and the exit register that selects among them.
  - [Define the `StateName` consumption question](execplans/1-1-3-define-state-name-consumption-question.md)
    carries ADR 0004 and the contract test that guards it.
  - [Add the single-crate topology-check placeholder](execplans/1-2-1-topology-check-placeholder.md)
    carried the metadata-based local and CI gate for roadmap task 1.2.1 from
    proposal to implementation.
  - [Add the current-crate feature matrix](execplans/1-2-2-feature-matrix-command.md)
    is the approved design-and-delivery plan for roadmap task 1.2.2.

  - [Add a benchmark note template for macro cost budgets](execplans/1-2-3-macro-cost-benchmark-note-template.md)
    specifies the delivered cost evidence form and Phase 4 completeness
    checks; EP-M1 and EP-M2 are complete.

  - [Implement StateName and handwritten examples](execplans/2-1-1-state-name-trait-examples.md)
    records the approved and delivered runtime trait and examples for task
    2.1.1, including their local verification.
  - [Publish the transition tracing field contract](execplans/2-1-2-transition-tracing-field-contract.md)
    records the approved and delivered field contract and constants for task
    2.1.2, including their local and hosted verification.

  - [Document the conventions-only usage pattern](execplans/2-1-3-document-the-conventions-only-usage-pattern.md)
    records the approved and delivered user-guide walkthrough for task 2.1.3,
    including its local verification.

  - [Annotate `mdtablefix` `ProcessBuffer` with the conventions-only baseline](execplans/2-2-1-annotate-mdtablefix-processbuffer-with-conventions-only-baseline.md)
    records the approved and delivered task 2.2.1: the unmerged spike, the
    blocked validation note, the comparison evidence, and the closure recorded
    under `D13` with the owner's readings still pending.

## Product and design

- [Terms of reference](terms-of-reference.md) defines the problem space,
  intended users, market gap, scope, and validation test for Statelet.
- [Context](context.md) defines the working glossary and document map for the
  initial Statelet design work.
- [Technical design](design.md) defines the initial crate split, macro
  contract, feature policy, and validation strategy.
- [State representation and observability
  design](state-representation-and-observability-design.md) proposes
  refinements for project-owned state models, naming, transition fields,
  outcome labels, and asynchronous macro validation.
- [Roadmap](roadmap.md) translates the terms of reference and technical design
  into sequenced delivery phases, dependencies, and validation tasks.
- [State representation and observability
  roadmap](state-representation-and-observability-roadmap.md) sequences the
  focused evidence needed to accept or reject the proposed representation and
  observability refinements.

## Decision records

- [ADR 0001: Select proving ground candidates](adrs/adr-0001-select-proving-ground-candidates.md)
  proposes `wireframe` as the primary proving ground after `mdtablefix`, with
  `weaver`, `netsuke`, and `ddlint` ranked as narrower or weaker candidates.
- [ADR 0002: Scope Statelet to transition-boundary marking](adrs/adr-0002-scope-statelet-to-transition-boundary-marking.md)
  defines the marker-only ownership boundary that keeps Statelet out of
  framework responsibilities.
- [ADR 0003: Record the v0.1 exit register](adrs/adr-0003-record-the-v0-1-exit-register.md)
  defines every v0.1 release scope and the evidence gate that selects it.
- [ADR 0004: Define the StateName consumption evidence](adrs/adr-0004-define-the-statename-consumption-evidence.md)
  defines what a `StateName` consumption observation records and the rule that
  reads one note, or several, into an outcome at task 3.2.1.
- [ADR 0005: Adopt the shared CV-005 contract library](adrs/adr-0005-adopt-the-shared-cv-005-contract-library.md)
  records the move from a local copy of the CV-005 contract to the pinned
  shared check.
- [ADR 0006: Stable transition and outcome names](adrs/adr-0006-stable-transition-and-outcome-names.md)
  proposes extending naming-consumption evidence without changing ADR 0004's
  accepted register or the pending `StateName` return-shape verdict.
- [ADR 0007: Refine representation and observability
  contracts](adrs/adr-0007-refine-representation-and-observability-contracts.md)
  proposes stronger prerequisites and field semantics for payload-carrying
  states, semantic labels, domain outcomes, and asynchronous boundaries.
- [ADR 0008: Publish the transition tracing field contract](adrs/adr-0008-publish-the-transition-tracing-field-contract.md)
  publishes the five `transition.*` tracing field names as semver-relevant
  operational API, with their location, presence, value, and extension rules.
- [ADR 0009: Record validation evidence from an unmerged spike in a
  repository Statelet does not
  own](adrs/adr-0009-record-the-unmerged-spike-rule-for-validation-evidence.md)
  fixes the three-commit spike shape, the blocked register, and the citation
  rules for evidence collected outside this repository.
- [ADR 0010: Authorize a narrow transition attribute
  prototype](adrs/adr-0010-authorize-a-narrow-transition-attribute-prototype.md)
  authorizes an optional `#[statelet::transition]` prototype from the 2.2.1
  evidence without approving publication, the spike's merge, or any release
  gate; its 2027-01-02 addendum records the `Continue: provisional E3` decision
  and six additional prototype requirements.

## Observation integration proposals

These RFCs remain proposed; none describes an implemented runtime API.

- [RFC 0001: Transition capture semantics](rfcs/rfc-0001-separate-transition-capture-return-and-outcome-semantics.md)
  separates entry/post-state capture, return classification, and domain outcome.
- [RFC 0002: Explicit observation context](rfcs/rfc-0002-expose-explicit-observation-context-and-extension-points.md)
  proposes exact invocation targets and caller-owned extension fields.
- [RFC 0003: Observational non-interference](rfcs/rfc-0003-make-observational-non-interference-a-tested-contract.md)
  defines semantic preservation, projection counts, and ownership controls.
- [RFC 0004: Structured test consumption](rfcs/rfc-0004-add-a-structured-observation-consumption-path-for-tests.md)
  proposes a local recorder and explicit completeness requirements for evidence.
- [RFC 0005: Incomplete completion and cancellation](rfcs/rfc-0005-describe-incomplete-completion-without-owning-lifecycle.md)
  separates return, unwinding, and incomplete observation while deferring async.

## Rust reference material

- [Reliable testing in Rust via dependency injection](reliable-testing-in-rust-via-dependency-injection.md)
  explains how to keep tests deterministic by injecting environment, clock,
  filesystem, and other external dependencies.
- [Rust doctest Don't Repeat Yourself guide](rust-doctest-dry-guide.md)
  explains how to write maintainable, executable Rust documentation examples.
- [Rust testing with `rstest` fixtures](rust-testing-with-rstest-fixtures.md)
  explains fixture-based, parameterized, and asynchronous testing with `rstest`.

## Engineering practice

- [Rust baseline execution record](rust-baseline-execution.md) tracks the
  single-PR hardening work, policy evidence, gates and open decisions.
- [Complexity antipatterns and refactoring strategies](complexity-antipatterns-and-refactoring-strategies.md)
  explains cognitive complexity, the bumpy-road antipattern, and refactoring
  approaches for maintainable code.
- [Scripting standards](scripting-standards.md) explains the preferred Python
  scripting stack, command execution patterns, and test expectations for helper
  scripts.

## Imported tooling references

- [`rstest-bdd` user guide](rstest-bdd-users-guide.md) is an imported snapshot
  of prior proc-macro crate documentation used as Statelet design reference
  material.
- [`lading` user guide](lading-users-guide.md) is an imported snapshot of
  release-workflow tooling documentation used to inform dependency and release
  validation decisions.
- [`whitaker` user guide](whitaker-users-guide.md) is an imported snapshot of
  lint tooling documentation used to inform local validation and hygiene
  decisions.
