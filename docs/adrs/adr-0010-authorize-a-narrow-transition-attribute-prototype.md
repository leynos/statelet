# Architectural decision record (ADR) 0010: Authorize a narrow transition attribute prototype

## Status

Accepted. On 2026-12-12 the repository owner (Payton) authorized a narrow,
optional `#[statelet::transition]` proc-macro prototype. The authorization
covers a prototype only. It is not approval to publish or merge the
`mdtablefix` spike, it does not supply the pending owner readability readings,
and it does not satisfy any release gate.

## Date

2026-12-12.

## Context and problem statement

Roadmap task 2.2.1 applied the conventions-only baseline to `ProcessBuffer` in
`leynos/mdtablefix` on an unmerged spike branch
([ADR 0009](adr-0009-record-the-unmerged-spike-rule-for-validation-evidence.md)).
The spike's evidence is recorded in the
[2.2.1 validation note](../validation-notes/2.2.1-mdtablefix-processbuffer.md).

The evidence names a specific cost:

- 43 annotation and recording lines across the three annotated boundaries
  (`handle_table_line`, `handle_fence_line`, and `flush`).
- 13 manual outcome sites, one per return path, for 12 distinct labels.
- The constants-only variant (spike commit S3) changed neither that burden nor
  the captured trace.

Design §11.2 requires the macro to state, in one paragraph, the concrete value
it adds over the conventions baseline. Design §3.1 sequences the runtime crate
before the macro crate, and roadmap Phase 4 starts only when Phase 3 chooses
"ship macro". The Phase 2 evidence is now specific enough that the owner
considers the macro's central claim testable earlier, without adopting the
macro or changing the product boundary.

## Decision drivers

- Remove the measured repetition in field capture and outcome recording.
- Do not introduce a dispatcher or hide domain branches.
- Keep explicit outcome selection where identical Rust returns carry different
  domain meanings.
- Keep the runtime crate usable without procedural macros.
- Preserve the existing validation evidence and every later gate.

## Requirements

### Functional requirements

- Provide a narrow `#[statelet::transition]` attribute that can capture the
  declared `transition.*` fields and record an outcome at an existing boundary.
- Remove repetitive field capture and recording only. Do not add a dispatcher,
  an event enum, lifecycle hooks, graph metadata, or a transition-table surface.
- Keep predicates, side effects, and branch structure visible in the annotated
  function body.
- Keep the outcome an explicit user choice where identical return shapes have
  different meanings. The macro must not infer a domain outcome from the return
  value alone.
- Keep the attribute optional: the runtime crate must build and remain useful
  with no macro dependency.

### Technical requirements

- Preserve the existing snapshot check: the captured transition sequence must
  stay byte-identical between the plain-`tracing` form and the macro form.
- Preserve the non-interference invariant: annotated code returns the same
  values and produces the same domain effects.
- Preserve nested and filtered span isolation: a filtered inner span must not
  let a late record land on the parent span.
- Carry the prototype into the continuation (`mdtablefix`, roadmap 2.2.2) and
  `wireframe` (roadmap 3.1) validations before any publication decision.
- Retain the compile-time and binary-size gates (design §11.7; roadmap tasks
  4.2.2 and 4.3.1).
- Use real expression tokens and `trybuild` diagnostics (design §§11.3 and
  13.8).

## Options considered

### Option A: keep the current sequence and defer the macro

The macro is considered only after Phase 3 chooses "ship macro".

This preserves the gate exactly as written, but delays testing the claim that
the 2.2.1 evidence now makes concrete, and the repetition remains unaddressed
while the later validations run.

### Option B: authorize a narrow, optional prototype now

The prototype tests whether repetitive capture and recording can be removed
without hiding control flow. It is an experiment, not adoption.

This tests the claim early and produces evidence for bets B2 to B5. It risks
premature investment and prototype bias in the Phase 3 exit, which the limits
below are intended to contain.

### Option C: adopt and publish the macro now

Rejected. There is no continuation or `wireframe` evidence, no compile-time or
binary-size measurement, no diagnostics suite, and the `mdtablefix` spike is
unmerged.

| Topic                             | Option A | Option B            | Option C |
| --------------------------------- | -------- | ------------------- | -------- |
| Tests the measured repetition     | No       | Yes, as a prototype | Yes      |
| Changes the shipping sequence     | No       | No                  | Yes      |
| Satisfies a release gate          | No       | No                  | No       |
| Risks hiding the product boundary | No       | Contained by scope  | Yes      |

*Table 1: Comparison of the options considered.*

## Decision outcome / proposed direction

Option B. The owner authorizes a narrow, optional prototype of
`#[statelet::transition]`. The prototype must show, in one paragraph, what it
adds over the conventions baseline (design §11.2). It ticks no roadmap task:
tasks 4.1.1 to 4.3.2 keep their prerequisites, and the publication decision
remains at 4.3.1.

The authorization does not approve publishing or merging the `mdtablefix`
spike. That spike remains unmerged under ADR 0009, and whether any part of it
is proposed upstream remains the `mdtablefix` owner's decision.

## Goals and non-goals

- Goals:
  - Remove repetitive field capture and outcome recording at transition
    boundaries.
  - Keep the domain branch and the outcome choice visible to a reviewer.
  - Produce evidence for the macro bets without adopting the macro.
- Non-goals:
  - Introducing a dispatcher, event enum, graph metadata, lifecycle, or async
    orchestration (design §13.3).
  - Deciding the macro publication boundary or the v0.1 exit.
  - Supplying the pending owner readability readings for task 2.2.1.
  - Treating a successful prototype as a satisfied release gate.

## Migration plan

1. Build the prototype against the captured boundary shape and the 13 outcome
   sites. Keep it local to the experiment; land nothing in `mdtablefix`.
2. Prove the retained checks: snapshot identity, non-interference, and nested
   and filtered span isolation.
3. Run the prototype against continuation handling (roadmap 2.2.2) and
   `wireframe` (roadmap 3.1) when those tasks run.
4. Measure compile time and binary size against the baseline before the
   publication decision (design §11.7; roadmap 4.2.2).
5. Record the outcome as evidence for bets B2 to B5. If the macro is only
   `#[tracing::instrument]` with extra steps, record that and retain the
   conventions baseline (design §13.6).

## Known risks and limitations

- The macro can hide control flow if it moves predicates or side effects out of
  the body (design §13.1).
- Return-shape inference can collapse distinct outcomes; the explicit-choice
  requirement is the mitigation.
- An early prototype can bias the Phase 3 exit. Recording it as a prototype,
  not adoption, and keeping the baseline comparison is the mitigation.
- Feature leakage can make the macro effectively non-optional (design §13.9).
- The macro may add no value over the baseline (design §13.6); that is a valid
  and useful outcome.

## Outstanding decisions

- Whether the prototype clears bet B2.
- The attribute grammar and the fallibility surface (design §§6.3 and 8).
- The owner's two readability readings for task 2.2.1, which remain pending.

## Architectural rationale

Statelet is a transition-boundary toolkit, not a framework. The prototype is
bounded by that boundary: it may remove the mechanical capture and recording
that the 2.2.1 evidence measured, but it may not move the domain branch or the
outcome decision into generated code. Keeping the runtime crate free of a macro
dependency preserves the strongest baseline against which the macro must
compete, and keeps the decision to ship it proportional to demonstrated value.

## References

- Roadmap tasks 2.2.1, 2.2.2, 3.1, and 4.1-4.3.
- [Design](../design.md) §§3.1-3.3, 11.2-11.7, and 13.1, 13.3, 13.6, 13.8,
  13.9.
- [ADR 0002](adr-0002-scope-statelet-to-transition-boundary-marking.md).
- [ADR 0003](adr-0003-record-the-v0-1-exit-register.md).
- [ADR 0004](adr-0004-define-the-statename-consumption-evidence.md).
- [ADR 0008](adr-0008-publish-the-transition-tracing-field-contract.md).
- [ADR 0009](adr-0009-record-the-unmerged-spike-rule-for-validation-evidence.md).
- [2.2.1 validation note](../validation-notes/2.2.1-mdtablefix-processbuffer.md).
- `mdtablefix` draft PR
  [#771](https://github.com/leynos/mdtablefix/pull/771) and issue
  [#772](https://github.com/leynos/mdtablefix/issues/772).

## Addendum

### 2026-12-26: owner settles candidate attribute ergonomics; prototype still not built

The owner's design direction of 2026-12-26 (recorded as `OD-10` in the 2.2
ExecPlan) settles the attribute grammar and fallibility surface left open under
"Outstanding decisions": conventional `key = expression` syntax with required
`state = <expr>` and `event = <expr>`, optional `outcome = <projection>`,
`error = <projection>`, bare `fallible` or `infallible`, `name`, `level`, and
`span = <ident>`; defaults are TRACE, the annotated function name, `skip_all`,
syntactic fallibility inference, `StateName` state naming, automatic error
instrumentation for supported fallible returns, and explicit outcome
projection. The design is stated once in `docs/design.md` §§6.3, 7, and 8.

This settles the requirements for the authorized prototype; it does not build
it. The prototype has still not been built, the retained requirements (snapshot
identity, non-interference, nested and filtered span isolation, the
compile-time and binary-size gates, and `trybuild` diagnostics) are unchanged,
and the publication gate at roadmap task 4.3.1 remains.

### 2027-01-02: `G1` continues with provisional E3; prototype requirements extended

The owner answered gate `G1` (`OD-9` in the 2.2 ExecPlan) on 2027-01-02 with
`Continue: provisional E3 (conventions and macros)`, rejecting the implementer's
`Stop: E1 ship nothing` recommendation. The decision authorizes the work
needed to evaluate the proposed macro and retains every existing macro
admission gate, including the publication gate at roadmap task 4.3.1; it does
not authorize publication or waive a later admission criterion. The intended
product is the declarative instrumentation API of `OD-10`; the runtime crate
supplies the infrastructure needed to support that API, and its independent
value remains a separate question.

The owner extended the prototype acceptance criteria with six requirements
(recorded as `D42` in the 2.2 ExecPlan and in the
[2.2.3 Phase 2 exit note](../validation-notes/2.2.3-phase-2-exit.md)):

1. Support borrowed and optional state projections whose effective types are
   `T`, `&T`, `Option<T>`, and `Option<&T>` where `T: StateName`. An absent
   state leaves `transition.state.before` unset; no placeholder state named
   `None`, `Unknown`, or `Absent` is invented. The macro does not resolve Rust
   types, and no separate expression language or attribute syntax is added for
   optional state. A type-directed projection mechanism is investigated with
   coherence, inference, borrowing, and trait-bound implications.
2. Preserve borrowing and evaluation semantics. Observing the state must not
   extend a borrow into the body, so the boundary can still mutate or replace
   the containing object after the observation, including before an early
   return. Temporary values, non-`Copy` state types, and expressions with
   observable evaluation effects are tested; each expression is evaluated at
   most once per required observation; disabled-span behaviour is documented;
   no allocation, cloning, or formatting is added.
3. Evaluate application-level state accessors (for example
   `state = state.continuation_mode()`) and a free projection function,
   counting their implementation and maintenance cost. The application owns the
   meaning and location of its state, Statelet owns its observation, naming,
   and recording, and Rust owns expression evaluation, borrowing, and type
   checking.
4. Demonstrate inherent outcome projection methods (for example
   `SpanStateUpdate::outcome_label(&self) -> &'static str`) and free-function
   projections. The generated code borrows the result for projection and
   returns the original result unchanged, exercised by a non-`Copy`,
   non-`Clone` return type. Exhaustiveness comes from Rust in the application's
   projection, not from Statelet.
5. Evaluate focused residual outcome recording such as
   `statelet::outcome!(transition_span, "no_pending_prefix")` or
   `transition_span.outcome("no_pending_prefix")`, preferring an ordinary
   function where a macro adds no material benefit, retaining the explicit
   transition-span association, and not reintroducing `Span::current()` where
   it can misattribute an outcome.
6. Record a possible future `#[derive(StateletOutcome)]` investigation
   (`#[statelet(rename_all = "snake_case")]` and renamed variants). Do not
   implement the derive now and do not make it a prerequisite.

The comparison criteria are extended as recorded in `docs/design.md` §11.2. The
owner's rationale treats equivalent diagnostic information across the
handwritten, conventions, and macro forms as an expected correctness property,
so the design §12 criterion that the macro show diagnostics or fields "not
already available in a consistent form" is recorded for owner review with a
proposed correction (`D43`); the gate is not weakened. The prototype has still
not been built. The next evidence is the `wireframe` second validation example
(roadmap 3.1) and then the compiling prototype exercised against the real
validation examples, with the additional requirements and extended criteria
above.
