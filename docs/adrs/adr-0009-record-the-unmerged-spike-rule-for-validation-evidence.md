# Architectural decision record (ADR) 0009: Record validation evidence from an unmerged spike in a repository Statelet does not own

## Status

Accepted, 2026-12-11. Validation evidence for a repository this roadmap does
not own is collected on an unmerged spike branch, and the note's register
describes what has landed rather than what the spike added.

## Date

2026-12-11.

## Context and problem statement

Roadmap task 2.2.1 applies Statelet's conventions-only baseline to
`ProcessBuffer`, the table-buffering state machine in `leynos/mdtablefix`. ADR
0004 reads a `StateName` validation note against what has *landed*: a note
written before a state's promotion to a named type lands "would find only the
boolean and record `state-display-name` as `Not a named type`", and the repair
"belongs to the phase that owns the annotated code". ADR 0004 also states that
its record "never instructs a Phase 2 engineer to land a refactor in a
repository this roadmap does not own."

At `mdtablefix@15463fbb283d633a98cde820497da8bb6fef7adb`, `ProcessBuffer` in
`src/process/buffer/mod.rs` holds its state as `in_table: bool`. `StateName`
needs a named type, so exercising the trait on the real parser path requires a
type that does not exist upstream. `mdtablefix`'s own roadmap does not propose
that type: its task 1.2.1 covers booleans "with more than two meaningful
outcomes", and `in_table` is two-valued. The enum would therefore exist, at
first, for Statelet's sake.

Statelet's manifest sets `publish = false`. crates.io refuses a package with a
dependency outside crates.io, so a `mdtablefix` commit that depends on Statelet
cannot be published or merged into `mdtablefix` as written.

Two failure modes follow. First, a note could cite a commit that never landed
and be read later as describing shipped code. Second, a single before/after
diff could credit Statelet with the work ordinary `#[tracing::instrument]`
does, because the instrumentation and the trait adoption would arrive together.

## Decision drivers

- Evidence must come from the real `mdtablefix` parser path, not a vendored
  copy (roadmap 2.2.1; design §12).
- No refactor lands in a repository this roadmap does not own unless that
  repository's owner chooses it for its own sake (ADR 0004).
- The comparison must isolate what Statelet adds from what plain `tracing`
  adds (design §§11.2, 13.6, 13.7).
- The cited evidence must stay reachable after the spike ends.
- A note must not become advocacy: the design must not be chosen by the
  evidence it would yield.

## Requirements

### Functional requirements

- The annotation is applied to the real `ProcessBuffer` in `leynos/mdtablefix`.
- The spike records which state labels, events, and outcomes the conventions
  produce, and compares the original code, a plain-`tracing` step, and the
  Statelet step.
- The register in the note describes `mdtablefix` as it is at the cited base
  revision.

### Technical requirements

- The spike lives on a branch that is never merged into `mdtablefix`'s `main`.
- The Statelet dependency, if any, is pinned by full commit SHA and exists only
  on the final spike commit.
- The cited commit is reachable from a durable reference even after the branch
  is retired.
- The note cites commits, not branches, using full 40-character SHAs.

## Options considered

### Option A: one before/after diff in an unmerged branch

The branch carries the enum, the instrumentation, and the Statelet dependency
in one commit, and the note compares it with the base.

Rejected. The diff attributes the enum and all of `tracing`'s work to Statelet,
so the comparison cannot answer what the conventions add. It also makes the
reviewability question unreadable, because the reader cannot see how much of
the change is ordinary Rust.

### Option B: a three-commit spike, with a blocked note

The branch carries three commits: S1 gives the state a named type, S2 adds plain
`#[tracing::instrument]` and the tests, and S3 replaces the plain form with
`StateName` and the `statelet::fields` constants. The note's register describes
the base commit and records `state-display-name: Not a named type`, so the note
blocks and contributes nothing to the task 3.2.1 verdict. The spike's own
observations are reported in prose sections after the register.

Chosen. `git diff S2..S3` is the Statelet-attributable delta; tests passing
unchanged across it is itself evidence. Nothing lands in `mdtablefix`, and the
note cannot be read as describing shipped code.

### Option C: land the enum upstream first

`mdtablefix`'s owner lands S1 through that repository's own review, and the
spike is rebuilt on the merged commit.

Viable only if the owner wants the enum for its own sake. Adopting it solely to
make the note admissible would choose the design by the evidence it yields,
which ADR 0004 refuses. Not chosen for task 2.2.1.

### Option D: admit spike-only types in ADR 0004

An amendment would let a note record `Enumerated` against a type that exists
only on a spike.

Rejected. It would make the register describe an artefact rather than landed
code, and the task 3.2.1 reviewer would read "the state can return these
labels" about a type that `mdtablefix` does not have.

| Topic                       | Option A | Option B     | Option C |
| --------------------------- | -------- | ------------ | -------- |
| Lands in `mdtablefix`       | No       | No           | Yes      |
| Isolates Statelet's delta   | No       | Yes          | Yes      |
| Note register admissible    | No       | No (blocked) | Yes      |
| Needs owner action upstream | No       | No           | Yes      |

*Table 1: Comparison of the spike shapes considered.*

## Decision outcome / proposed direction

A validation spike in a repository this roadmap does not own follows these
rules.

- The spike lives on an unmerged branch. It is never merged into that
  repository's `main`, and once published it is never rebased, amended, or
  force-pushed.
- The branch separates, in commit order, (S1) the state-naming change, (S2)
  plain `#[tracing::instrument]` and the tests, and (S3) the Statelet
  conventions. S1 has no Statelet dependency.
- The note's register describes the base revision that has landed. A state
  that remains an unnamed type upstream is recorded as `Not a named type`, and
  the note blocks and names the upstream issue. Spike-only observations go
  after the register, in sections the ADR 0004 contract does not read.
- Every evidence cell cites a full 40-character SHA, and any cell citing a
  spike-only commit says "unmerged spike" in the cell.
- One draft pull request, or an equivalent durable ref, keeps the cited
  commit reachable; it is closed unmerged once its first hosted CI run has been
  recorded, so it cannot go stale or draw repeated bot reviews.
- The note's first-level heading carries "(unmerged spike)".

The rule is recorded here rather than in ADR 0004 because it governs how a
spike is run and cited, not what makes a note admissible. ADR 0004's status
register and aggregation register are unchanged.

This record also corrects, without editing, ADR 0002's statement that
`mdtablefix`'s roadmap "already proposes promoting that boolean to a small
enum". That repository's roadmap does not propose it: task 1.2.1 addresses
booleans with more than two meaningful outcomes. ADR 0002 remains the
historical record it is; the correction lives here, where the later decision is
made.

## Goals and non-goals

- Goals:
  - Collect evidence from the real parser path without landing code in a
    repository Statelet does not own.
  - Separate Statelet's contribution from plain `tracing`'s.
  - Keep the cited evidence reachable and unmistakably marked as unmerged.
- Non-goals:
  - Amending ADR 0004's status or aggregation registers.
  - Proposing the Statelet dependency upstream.
  - Deciding whether any spike commit should later be proposed to
    `mdtablefix`; that is its owner's decision.
  - Measuring build time or artefact size; roadmap task 2.2.3 owns those
    measurements.

## Migration plan

- Task 2.2.1 applies the rule to `ProcessBuffer`; the note is
  `docs/validation-notes/2.2.1-mdtablefix-processbuffer.md`.
- Task 2.2.2 applies it to continuation handling.
- Task 4.2.1 applies it to the real macro-cost comparison, which uses the same
  subject.

## Known risks and limitations

- A citation can be misread as describing landed code. The heading, the
  blocked register, and every cell that says "unmerged spike" are the
  mitigations.
- A spike-only commit can become unreachable. The durable ref and full SHAs
  are the mitigations.
- A spike can drift from the base while it is developed. The base is pinned
  once, and the note cites commits rather than branches.
- The note blocks, so task 3.2.1 gains no admissible evidence from this task
  alone; that is the honest result, and it is recorded as a finding rather than
  repaired by loosening the register.

## Outstanding decisions

- Whether any part of the spike is later proposed to `mdtablefix` for its own
  sake. Only that repository's owner can decide it.
- Whether task 3.2.1 reads a spike-only observation as supporting evidence
  when the register blocks. Under ADR 0004 it contributes nothing to the
  verdict; the prose sections remain available to a reader, not to the
  aggregation rule.

## Architectural rationale

Statelet is a marker over application-owned state machines. Its evidence
instrument must be able to observe a real application without taking ownership
of that application's design. This rule keeps the dependency arrow pointing
outward: Statelet learns from `mdtablefix` and publishes a note; it does not
land a refactor there to make its own register admissible. It also keeps the
comparison honest by making the plain-`tracing` arm an explicit artefact rather
than an assumption. The block is the ADR 0004 admissibility rule working as
designed, not a failure to be engineered around.

## References

- Roadmap task 2.2.1 and 2.2.3.
- [ADR 0002](adr-0002-scope-statelet-to-transition-boundary-marking.md),
  [ADR 0004](adr-0004-define-the-statename-consumption-evidence.md), and
  [ADR 0008](adr-0008-publish-the-transition-tracing-field-contract.md).
- Design §§11.2, 12, 13.6, and 13.7.
- `mdtablefix@15463fbb283d633a98cde820497da8bb6fef7adb`,
  `src/process/buffer/mod.rs`.

## Addendum

### 2026-12-12: the dependency rule names its introduction commit

The technical requirement above says the Statelet dependency "exists only on
the final spike commit". The published chain introduces it on S3 and retains it
on the S4 test-hygiene commit, so "final" is ambiguous. The rule is clarified:
the dependency is introduced on the third comparison commit (S3), and a later
hygiene commit may retain it provided it changes no comparison commit and no
test expectation. No commit before S3 depends on Statelet. The evidence is the
published chain `a16f04b7ed6f547ac3ce1f8072e26a45230ebbb7`,
`596a0dc329a62eae8f0ce85764ad24632a51089e`,
`134e9ad77bc62feeccf73fff95151a15ff265b15`, and
`d921e8c82b776023c12ea5f4ee94f06af61cd9c4`; this addendum preserves the
accepted text rather than rewriting it.

### 2026-12-12: the base-only register rule is scoped to StateName notes

The decision outcome says "the note's register describes the base revision that
has landed". That rule governs the `StateName` register defined by ADR 0004. A
note whose own contract defines a different register, such as the real and
synthetic macro-cost notes for roadmap tasks 4.2.1 and 4.2.2, fills that
register with the values its template requires, including the macro revision
and measured spike results. Spike-only observations that a register does not
require still go after it. This addendum preserves the accepted text rather
than rewriting it.

### 2026-12-24: the spike shape is clarified for a named state and a replayed chain

Task 2.2.2 applies the rule to `mdtablefix` continuation handling on the
unmerged spike branch `statelet-2-2-continuation-baseline`, stacked on the
published 2.2.1 commit S2 `596a0dc329a62eae8f0ce85764ad24632a51089e`. Four
clarifications follow from that shape, recorded here because the decision
outcome above does not name them; the accepted text is preserved.

- An S1 that names the state is empty when the state is already a named type at
  the base. `ContinuationMode` is an enum in `src/wrap/paragraph/pending.rs` at
  the base `15463fbb283d633a98cde820497da8bb6fef7adb`, so no state-naming
  commit is made. The published 2.2.1 chain keeps its four commits unchanged.
- A later spike may stack on a published spike commit rather than start from the
  base. Starting at S2 reuses the published capture subscriber and gives both
  notes one pinned base; every cited commit remains reachable from its own
  durable ref.
- A second conventions commit (T4, the continuation arm) retains the Statelet
  dependency introduced on the replayed S3, because the arm stacks on S3 and
  both arms must hold the same dependency to be compared. No commit before the
  replayed S3 depends on Statelet.
- A replayed commit is cited by both identifiers: the published original and
  the replay. A cherry-pick gives a new commit identifier for content-identical
  changes, so the note cites each replay beside its original and states that
  the content is identical.
