# Validation notes

This directory holds the validation notes Statelet requires for its
evidence-gated decisions. A validation note is the record a validation task
produces: the observations that task made, written down in a shape a later
decision can read.

Notes live here, one file per task, named `<task>-<subject>.md` — for example
`2.2.1-mdtablefix-processbuffer.md`. The directory is shared by decisions in
Phases 2, 3, and 4; a note declares which contract it belongs to with a marker
comment, so a note written for one decision is not read as evidence for another.

## Writing a note

1. Create a file here named `<task>-<subject>.md` after the task that produced
   the note and the subject it observed — `2.2.1-mdtablefix-processbuffer.md`,
   for example. Copy the fenced block from
   `docs/phase-2-validation-note-template.md` into it, marker comment and all,
   rather than the whole template file: the prose around that block is
   instructions for the person filling the form, not part of the note.
2. Fill every cell. A cell that still reads `TBD` is an incomplete note and
   will fail the contract test that owns it.
3. Cite where each observation was made, as `<repo>@<sha>:<path>`. A status
   with no citation is an assertion, not an observation.
4. Commit the note with the work that produced it, in the same pull request.
5. A note drawn from a spike in a repository this roadmap does not own follows
   [ADR 0009](../adrs/adr-0009-record-the-unmerged-spike-rule-for-validation-evidence.md):
   cite full 40-character SHAs, say "unmerged spike" in the heading and in
   every cell citing a spike-only commit, and let the register describe what
   has landed.

Never edit the template to record an observation. The template is the blank
form; editing it changes the schema for every future note and breaks the
contract that checks the form against the register it instantiates.

## Macro cost benchmark notes

For the Phase 4 macro cost comparisons associated with tasks 4.2.1 and 4.2.2,
copy the fenced register from
[`docs/macro-cost-benchmark-note-template.md`](../macro-cost-benchmark-note-template.md)
to `4.2.1-mdtablefix-macro-cost.md` or `4.2.2-synthetic-macro-cost.md`. Keep
the `<!-- macro-cost-note -->` marker and fill every row with a value and
revision-bound evidence. Use `mdtablefix` for the real comparison and
`synthetic-20` for the fixture with exactly 20 annotated transitions. The 4.2.1
usefulness validation note is separate from its macro cost note.

The real note may be committed before the synthetic note. Its
`stress-fixture-results` value must be exactly
`Not applicable: real comparison`. Empty cells and values beginning with the
case-insensitive marker words `TBD`, `TODO`, `pending`, or `N/A` are
incomplete. Standalone angle-bracket placeholders are incomplete, including
inside backtick spans. Expansion text may use attached Rust generics such as
`Option<Foo>`; do not use an attached form such as `Type<sha>` to represent
missing evidence. Only the `review` row may say
`Pending: G3 decision not yet recorded`. Record unavailable measurements with a
cited failure record and an `Inconclusive` verdict. Do not use illustrative or
fabricated measurements as committed evidence.

The `macro-cost-note` marker opts a note into the macro cost contract. A
completed 4.2.2 roadmap claim selects one synthetic note; the G3 claim at 4.3.1
selects one real and one synthetic note bound to the same macro and design
revisions. Other contracts ignore these notes.

## Which contracts read this directory

- `tests/state_name_consumption_contract.rs` reads notes carrying the
  `<!-- state-name-note -->` marker. Those are the notes for roadmap task
  1.1.3's instrument and its `StateName` return-shape decision at task 3.2.1.
  The rule those notes are read under is
  `docs/adrs/adr-0004-define-the-statename-consumption-evidence.md`.
- `tests/macro_cost_note_contract.rs` reads notes carrying the
  `<!-- macro-cost-note -->` marker. It checks required values, revision-bound
  citations, the synthetic annotation count and the selected roadmap evidence.

Further contracts will read notes carrying their own markers. A note is ignored
by every contract whose marker it does not declare.

## The marker declares the contract

A note's marker comment is its interface. It is what lets several unrelated
decisions share one directory without one decision's notes failing another
decision's checks. Adding a marker to a file is therefore a decision to have
that file checked by the owning contract, and the file must satisfy it.

A gate-decision note, such as `2.2.3-phase-2-exit.md`, is deliberately
unmarked: no contract reads it, and it records a gate decision rather than a
consumption or cost register.
