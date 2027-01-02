# statelet technical design

Status: Draft v0.2 after design review

Audience: Maintainers and contributors implementing or reviewing the initial
`statelet` crate design.

Companion documents:

- `docs/terms-of-reference.md`
- `docs/context.md`
- `docs/roadmap.md`
- `docs/adrs/adr-0001-select-proving-ground-candidates.md`
- `docs/adrs/adr-0002-scope-statelet-to-transition-boundary-marking.md`
- `docs/adrs/adr-0003-record-the-v0-1-exit-register.md`
- `docs/adrs/adr-0004-define-the-statename-consumption-evidence.md`
- `docs/adrs/adr-0008-publish-the-transition-tracing-field-contract.md`
- `docs/phase-2-validation-note-template.md`

Last substantive revision: 2026-09-19

## 1. Design context

`statelet` is a transition-boundary toolkit for ordinary Rust state machines.
It exists for codebases that already want explicit Rust enums, structs,
methods, and `match` expressions, but want shared discipline around transition
contracts, fallibility, and observability.

[ADR 0002](adrs/adr-0002-scope-statelet-to-transition-boundary-marking.md) is
the canonical authority for the boundary between Statelet's transition marking
and framework ownership.

The design deliberately avoids the full state-machine framework shape. It does
not own dispatch, storage, events, lifecycle hooks, async orchestration,
typestate, or graph validation. Existing crates such as `statig`, `rust-fsm`,
`smlang`, `sfsm`, `typed-fsm`, `finny`, `stateless`, and `macro-machines`
already cover those product shapes. `stateless` is especially relevant because
it already offers a zero-cost transition-table macro that separates structure
from behaviour. `statelet` must therefore stay out of transition-table
ownership and focus on marking boundaries in code that already exists.

The first technical test is not whether `statelet` can model every finite state
machine. The test is whether it can improve real transition-heavy code,
especially `mdtablefix` `ProcessBuffer` and continuation handling, without
making that code look alien.

The design review exposed two low-confidence bets that now control sequencing:
whether users want a crate at all for this problem, and whether a
`#[transition]` macro adds enough value over `#[tracing::instrument]` plus a
small conventions crate. The implementation must answer those bets before
publishing a macro API.

## 2. Goals and non-goals

### 2.1 Goals

- Provide a small runtime crate with transition naming and observability
  conventions that can stand without a proc macro.
- Build a non-macro `mdtablefix` baseline using `tracing::instrument`, helper
  functions, and any runtime vocabulary before implementing the macro.
- Add an attribute macro only after the baseline shows repetitive boilerplate
  that a macro can remove without hiding control flow.
- Generate transition-specific observability only when the relevant feature is
  enabled.
- Infer fallibility from conventional return shapes in the first macro slice,
  with explicit `fallible` and `infallible` overrides where the shape is opaque.
- Keep branch logic, state mutation, event modelling, and domain errors in
  user code.
- Keep dependency topology acyclic and checked in routine validation from the
  first commit that introduces a second crate or feature matrix.

### 2.2 Non-goals

- No generated dispatcher.
- No required event enum.
- No required state-machine object.
- No guard/action DSL.
- No graph-first syntax.
- No typestate API.
- No initial claim of `no_std`, interrupt-safety, or embedded suitability.
- No diagram generation in v0.1.
- No transition-table ownership.
- No published `TransitionOutcome` enum unless a validation spike proves that
  users or macros actually consume it.

## 3. Design decisions

### 3.1 Sequence the runtime crate before the macro crate

Decision: start implementation with the runtime/conventions crate. Introduce
`statelet-macros` only after the `mdtablefix` baseline proves that a macro beats
`#[tracing::instrument]` plus helper functions by a stated margin.

Rust procedural macros must be defined in a `proc-macro` crate and cannot be
used from the crate where they are defined. If `statelet` ships a macro, the
split is a Rust language constraint. The split is not justified before the
macro earns its place. This sequence keeps the maintenance and dependency
topology cost proportional to proven value.

[ADR 0010](adrs/adr-0010-authorize-a-narrow-transition-attribute-prototype.md)
authorizes a narrow, optional prototype of the attribute macro from the Phase 2
`mdtablefix` evidence ahead of that sequence. The prototype does not relax the
shipping sequence or the publication gate: `statelet-macros` is introduced only
if the baseline comparison and the later validations justify it.

### 3.2 Make the runtime crate the vocabulary owner

Decision: `statelet` owns public traits, documentation, feature flags, tracing
field contracts, and any runtime vocabulary that survives validation.
`statelet-macros`, if added, owns token parsing and generated wrapper code only.

This keeps the runtime API usable without procedural macros and prevents macro
implementation detail from becoming the public contract. It also creates the
strongest baseline against which the macro must compete.

### 3.3 Prefer attribute macros over a graph DSL

Decision: if the macro gate passes, the macro surface is
`#[statelet::transition(...)]` for functions and methods. The project never
exposes a transition-table macro.

The user job is to mark existing transition boundaries, not to re-express the
state machine as a table. An attribute macro can wrap a function while leaving
the function body visible to reviewers. A transition-table macro would compete
with `stateless` and with graph-first crates rather than with local convention.

### 3.4 Treat tracing as an integration, not the core model

Decision: the runtime crate's first useful integration is `tracing`. Whether the
`tracing` feature is enabled by default is a release decision made after the
conventions-only baseline. The no-default-feature build must remain useful for
state naming and documentation.

Cargo default features are hard to remove without breaking downstream users.
The ToR calls observability central, but not every state machine consumer wants
a tracing dependency. The design should make tracing easy and documented
without making it unavoidable.

### 3.5 Defer diagrams and transition-table metadata

Decision: v0.1 records no graph metadata and generates no diagrams.

Diagram metadata risks pulling the crate toward graph ownership. That is the
line where `statelet` starts competing with existing frameworks and DSLs. The
`mdtablefix` spike should happen before any graph-shaped feature is accepted.

## 4. Workspace topology

The initial repository should contain only crates that earn a boundary. The
runtime crate earns a boundary immediately. The macro crate earns one only if
the baseline gate passes.

<!-- markdownlint-disable MD013 -->

| Crate                    | Publish              | Responsibility                                                                                | May depend on                                                                  |
| ------------------------ | -------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `statelet`               | Yes                  | Runtime traits, tracing field contract, conventions documentation, and any proven vocabulary  | External runtime dependencies; optionally `statelet-macros` for re-export only |
| `statelet-macros`        | Yes, only after gate | Attribute and derive macros, syntax parsing, generated token output, compile-time diagnostics | `statelet`, `syn`, `quote`, `proc-macro2`, diagnostic helpers                  |
| `statelet-test-support`  | No, only if needed   | Shared test fixtures for compile tests and examples                                           | `statelet`; optionally `statelet-macros` as a dev dependency                   |
| `examples/*`             | No                   | Realistic consumer crates, including the `mdtablefix` validation spike if vendored locally    | `statelet` as a consumer would                                                 |
| `xtask` or tooling crate | No, only if needed   | Dependency-topology checks that cannot be expressed cleanly in Makefile targets               | Cargo metadata crates and process helpers                                      |

<!-- markdownlint-enable MD013 -->

The first implementation should start with `statelet` only. Add
`statelet-macros` after the macro gate passes. Add `statelet-test-support` or
`xtask` only when tests duplicate enough setup or topology checks to justify
the split.

## 5. Dependency rules

The workspace dependency graph must obey these rules:

- `statelet-macros` may depend on `statelet`, but may not exist until the
  macro baseline gate passes.
- `statelet` must not require `statelet-macros` for its core runtime API.
- If `statelet` re-exports macros, that dependency must be optional and
  feature-gated.
- Test crates and examples may depend on both `statelet` and
  `statelet-macros`.
- No support crate may depend on a crate that already depends on it.
- Generated-code tests must compile as downstream users, not by reaching into
  private macro internals.

The routine gate must include a dependency-topology check. At minimum, it
should run `cargo tree --workspace --edges normal,build,dev` and a focused
reverse-dependency inspection for `statelet`, `statelet-macros`, and any
support crate. If that is too noisy, the project should add a small validation
tool that consumes `cargo metadata` and fails on forbidden workspace edges.

## 6. Public API

### 6.1 State naming

The runtime crate exposes a state naming trait:

```rust
pub trait StateName {
    fn state_name(&self) -> &'static str;
}
```

Roadmap task 2.1.1 implements this trait by hand and documents it with
handwritten examples. The trait has no supertraits, default method, associated
items, or sealing, so a downstream crate can implement it for its own enum
without implementing `Debug` or any other trait. Derive support is deferred
until the macro baseline gate passes, so the derive below describes the
intended later surface rather than an exported macro:

```rust
#[derive(StateName)]
enum ContinuationMode {
    Normalize,
    TightCodeSpan,
    VerbatimFlush,
}
```

The derive macro, once that gate passes, should support enums first. Struct
support can wait until a real use case needs it. The generated names should
default to variant names and allow explicit renames later only if examples
prove the need.

Implementors own the stability of the labels they return. The trait fixes the
return lifetime and type, but it cannot enforce that a name remains meaningful
after a variant rename or that an implementation is free of side effects. An
implementation should therefore use explicit string literals for deliberate
labels rather than deriving them from `Debug`, `Display`, type names, or
numeric discriminants. A derived label can follow the implementation detail
instead of the variant name, or stay unchanged across a rename; an explicit
literal changes only when the implementor changes it.

The `mdtablefix` baseline must scrutinize whether `&'static str` is enough for
the first slice. If instrumentation, metrics, or downstream dashboards need a
stable numeric discriminant or other low-cardinality identifier, record that
before publishing `StateName`. The default remains `&'static str` until a real
example consumes something stronger.

What that scrutiny records, and the rule that reads several such records into
an outcome, are fixed by
[ADR 0004](adrs/adr-0004-define-the-statename-consumption-evidence.md) and the
[validation note template](phase-2-validation-note-template.md) it is
instantiated from. This section states the requirement; those documents state
the instrument, and neither pronounces the verdict. That remains roadmap task
3.2.1's decision, taken against evidence this section cannot foresee.

### 6.2 Transition outcome vocabulary

Do not publish `TransitionOutcome` in the first implementation slice. The
design review identified a compatibility risk: if the macro does not produce or
consume the type, the enum becomes documentation-only public API.

The implementation may prototype a private or example-local outcome enum while
building the `mdtablefix` baseline:

```rust
enum TransitionOutcome<O = ()> {
    Stay(O),
    Move(O),
    Emit(O),
    Ignore,
}
```

Publishing a crate-level outcome type requires one of these proofs:

- the non-macro baseline uses the type in real transition code and reviewers
  find it clearer than a project-local `Decision` enum;
- the macro consumes the type to produce observability without extra user
  boilerplate;
- the macro produces the type in a way that does not force users to reshape
  their domain result model.

If the type is published, do not include duplicated current state in `Stay`.
The macro should read state from the declared state expression rather than
making users restate `self.mode` in their return value.

### 6.3 Attribute macro

The user-facing macro, if the gate passes, takes conventional Rust attribute
syntax with `key = expression` arguments. An ordinary fallible transition needs
only two:

```rust
#[statelet::transition(
    state = self.mode,
    event = event,
)]
fn handle_line(&mut self, event: Event) -> Result<Decision, Error> {
    // ordinary Rust
}
```

`state` and `event` are required. Each takes a Rust expression parsed as a
`syn::Expr`, not a string literal or a string-based expression language. This
preserves spans, keeps IDE rename and completion behaviour closer to ordinary
Rust, and avoids the stringly-typed contract called out by the design review.

An infallible transition with an explicit outcome projection adds one argument:

```rust
#[statelet::transition(
    state = pending.continuation_mode,
    event = "chunk_joined",
    outcome = SpanStateUpdate::outcome_label,
)]
fn update_span_state(
    continuation: &str,
    continuation_offset: usize,
    pending: &mut PendingPrefix,
) -> SpanStateUpdate {
    // ordinary Rust
}
```

The optional arguments are:

- `outcome = <projection>`: an inherent method or free function path, or a
  closure, called on a shared borrow of the returned value to produce a
  `&'static str` label. The generated code borrows the result for the
  projection and returns the original value unchanged; a non-`Copy`,
  non-`Clone` return type must work. It is the only way the macro records
  `transition.outcome`; the macro never infers a domain outcome from the return
  shape (ADR 0010). A function returning unit has no value to project, so its
  outcome stays an explicit record (§7). An application-side exhaustive match
  over its own enum gives Rust's exhaustiveness checking; it is not a Statelet
  guarantee, and a new variant without an updated projection fails to compile
  in the application's projection, not in the macro.
- `error = <projection>`: a path or closure called on a shared borrow of the
  returned error to produce a bounded category label. Without it the macro
  still declares `transition.error` for a supported fallible return, but
  records no category on the error path.
- `fallible` or `infallible`: a bare override where the return shape obscures
  fallibility. The rules are in §8.
- `name = "literal"`: overrides the default transition name, which is the
  annotated function's identifier.
- `level = "trace"` (or `"debug"`, `"info"`, `"warn"`, `"error"`) or a path
  such as `tracing::Level::DEBUG`: overrides the default `TRACE` level.
- `span = <ident>`: binds the boundary span handle to `<ident>` for explicit
  late records through the focused outcome-recording helper (§7).

The defaults are chosen so ordinary applications never restate them: `TRACE`,
the annotated function name, argument capture disabled (`skip_all`),
fallibility inferred from the return shape, `StateName` state naming, error
instrumentation enabled for supported fallible returns, and explicit outcome
projection where a value can supply one. A reviewer can read the transition
without mentally expanding the instrumentation.

State and event label resolution is the one place that needs a small runtime
helper. `state` must accept an expression with effective type `T`, `&T`,
`Option<T>`, or `Option<&T>` where `T: StateName`: `T` records the state name
without unnecessarily moving the value, `&T` records it through the reference,
and the two `Option` forms record it only when present. An absent state leaves
`transition.state.before` unset. The macro must not invent a state named `None`,
`Unknown`, `Absent`, or an equivalent placeholder, and must preserve the
difference from an application state whose legitimate name describes absence.
The event expression likewise accepts a bare `&'static str` label, a
low-cardinality label type, or an optional label.

The prototype investigates a type-directed projection mechanism so that
generated Rust code handles these forms without the procedural macro resolving
Rust types; coherence, inference, borrowing, and trait-bound implications are
evaluated before selecting the implementation. No separate expression language
or additional attribute syntax is introduced for optional state. A candidate
runtime trait, `TransitionLabel`, offers
`fn transition_label(&self) -> Option<&'static str>`; its impl set must cover
the four state forms above and the event label forms without overlapping impls,
which the prototype establishes. A `None` label records nothing, so a
conditional state stays absent rather than guessed. `TransitionLabel` is a
design candidate for the macro slice, not part of the current runtime API;
roadmap task 4.1.2 evaluates it with the other macro requirements.

An application-level accessor is an ordinary state expression too:

```rust
#[statelet::transition(
    state = state.continuation_mode(),
    event = "continuation_line",
    span = transition_span,
)]
```

The boundary is that the application owns the meaning and location of its
state, Statelet owns the observation, naming, and recording of that state, and
Rust owns expression evaluation, borrowing, and type checking. The prototype
compares the accessor with the inline projection and with a free projection
function, counting the accessor's own support cost.

## 7. Macro expansion contract

The `#[statelet::transition]` macro wraps the original function body but must
preserve the user's control flow, ownership, borrowing, and evaluation order.

The macro may:

- parse the annotated function or method signature;
- infer fallibility from the visible return shape and accept `fallible` or
  `infallible` overrides (§8);
- evaluate configured state and event expressions once per required
  observation at the transition boundary;
- preserve borrowing and evaluation semantics: observing the state must not
  extend a borrow into the body, so a function can still borrow an optional
  projection and then mutate or replace the containing object, including before
  an early return; temporaries, non-`Copy` state types, and expressions with
  observable evaluation effects are tested; and no allocation, cloning, or
  formatting is added merely for the instrumentation. Disabled-span behaviour
  is documented;
- emit tracing fields when the `tracing` feature is enabled;
- record the projected outcome or error when a projection is supplied;
- preserve attributes that should remain on the function;
- produce compile errors with spans on invalid macro input.

The macro must not:

- rewrite branch logic into a transition table;
- introduce a dispatcher;
- require a state enum or event enum;
- require a specific error type;
- require `TransitionOutcome` as the only return type;
- hide domain errors behind a crate-defined error type;
- parse state or event expressions from string literals or a string-based
  expression language;
- infer a domain outcome from the return value alone (ADR 0010);
- require `Debug`, `Display`, `Clone`, or `Copy` bounds merely to simplify the
  implementation;
- change function visibility or call convention except where wrapping requires
  a private implementation function.

A projected outcome or error must be recorded on values returned through `?`
and explicit early `return` as well as the fall-through expression. The macro
must not wrap the body in a closure for this: rustc rejects returning a borrow
of a captured `&mut self` from an `FnMut` closure (E0502), so a closure wrapper
would break valid methods that return a borrowed value. Where a projection is
present, the expansion emits a private sibling function, `__statelet_inner`,
with the same generics, signature, and body; the outer function creates the
span, enters the guard, calls `__statelet_inner` with the arguments, matches
the returned value to record `outcome` or `error`, and returns it unchanged.
The inner function duplicates the generics and `where` clause so a generic
boundary keeps its own bounds, and a `Self`-using method uses the inherent form
`Self::__statelet_inner(self, ...)`. The inner function is private and does not
change the public calling convention, except that a boundary inside a trait
`impl` cannot carry a sibling inherent method; a trait-impl boundary keeps the
explicit record form with `span = <ident>` instead.

A unit-returning boundary, such as `apply_continuation_chunk` with several
semantically distinct exit paths, cannot project its outcome from a return
value. Its three early-return outcomes stay explicit records. With
`span = transition_span`, the generated span handle is visible in the body, and
a focused outcome-recording interface records the contracted field through that
handle. The preferred form is an ordinary function or method on the bound
handle where a macro adds no benefit:

```rust
transition_span.outcome("emitted_verbatim");
```

An equivalent `statelet::outcome!(transition_span, "emitted_verbatim")` helper
is under evaluation. Either form keeps the explicit association with the
correct transition span and records `statelet::fields::TRANSITION_OUTCOME`
without the developer naming the field. A record through the bound handle is a
no-op when the subscriber disabled the boundary span, and never reaches an
enclosing span; this is the mitigation for the filtered inner span fault in
§9.1 and ADR 0008. Reliance on `Span::current()` is not reintroduced where it
can attribute an outcome to the wrong transition. The remaining instrumentation
is measured honestly, including any extra parameters passed through private
helpers.

Generated code must use absolute paths such as `::statelet::...` by default. If
crate renaming support is needed, use `proc-macro-crate` rather than relying on
a hard-coded local crate name. This follows the Rust Reference warning that
procedural macros are unhygienic.

## 8. Fallibility declarations

Fallibility is inferred syntactically from conventional return shapes. The
macro recognizes:

- `Result<T, E>`, `std::result::Result<T, E>`, and `core::result::Result<T, E>`,
  including absolute paths such as `::std::result::Result<T, E>`;
- `Infallible` error types where the path is visible, including
  `std::convert::Infallible` and `core::convert::Infallible`;
- implicit unit, explicit unit, and ordinary non-`Result` returns, which need
  no error instrumentation.

When the return shape is opaque — a type alias, generic parameter, associated
type, `impl Trait`, or qualified path — the macro omits automatic error
instrumentation unless the developer supplies `fallible` or `error =`.

`fallible` and `infallible` are explicit overrides:

- `fallible` generates an `Ok`/`Err` match so the Rust type checker establishes
  that the return type is a `Result`-compatible shape. An alias of the standard
  `Result` is accepted, because the macro does not resolve the alias.
- `infallible` suppresses error instrumentation. A visible `Result` return with
  `infallible`, or a visible non-`Result` return with `fallible`, is a
  contradiction and a compile error with a span on the attribute argument or
  return type.
- Supplying both `fallible` and `infallible`, or `error =` with `infallible`,
  is rejected the same way.

The limitations of syntactic inference are documented: a shadowed `Result`
name, a type alias, a custom result type, and an uninhabited error type are not
recognized automatically, and the explicit override is the supported route for
each. Type-directed inference was investigated and rejected: stable Rust has no
specialization, so it would need new trait bounds (including on aliases the
macro cannot name), the autoref tricks tested in the 2.2 design probe do not
scale to generic results, and the complexity is disproportionate for an edge
case.

When the visible return is a supported fallible `Result`, the macro declares
`transition.error` as `tracing::field::Empty`. It records a bounded category
only when `error = <projection>` is supplied and the returned value is `Err`;
the projection receives a shared borrow of the error. A `?` early return still
returns `Err` and passes through the macro's `Ok`/`Err` match, so the
projection records its category for that path too. An infallible boundary omits
the field entirely.

The compile errors must point at the fallibility argument or return type, not
at the whole function. `syn` span information and `trybuild` snapshots are the
verification mechanism for those diagnostics.

## 9. Observability

### 9.1 Field contract

Five field names are the published transition tracing contract:

- `transition.name` — the boundary's stable label.
- `transition.state.before` — the label of the observed state; the
  `StateName::state_name` label is recommended.
- `transition.event` — a stable label for the handled input; a
  low-cardinality semantic class is recommended.
- `transition.outcome` — the label of the result the boundary produced.
- `transition.error` — the bounded category of a returned error.

These field names are public operational API. Dashboards, alerts, and log
queries may depend on them. Renaming or changing their meaning is
semver-relevant even if Rust type checking cannot detect the break.

[ADR 0008](adrs/adr-0008-publish-the-transition-tracing-field-contract.md)
holds the single source of each field's meaning, presence rule, and value rule,
together with the semantic-versioning and prefix-ownership rules. Beyond the
`transition.` prefix claim on boundary spans, the runtime crate publishes the
names as the constants in [`statelet::fields`](../src/fields.rs), so a
downstream crate can name a field through the compiler. The dotted field-name
form is an equal alternative.

Roadmap task 2.1.2 publishes this contract; roadmap task 2.1.3 owns the
user-facing conventions-only usage pattern.

### 9.2 Generated instrumentation

The `tracing` feature should generate transition-specific instrumentation. It
should not duplicate every option in `tracing-attributes::instrument`.

The default generated fields are those of §9.1. With the defaults of §6.3, a
boundary span carries `transition.name` from the annotated function's
identifier, `transition.state.before` from the state expression through
`TransitionLabel`, and `transition.event` from the event expression through the
same trait. It declares `transition.outcome` as `tracing::field::Empty` when
`outcome =` is supplied, and `transition.error` as `tracing::field::Empty` for
a supported fallible return. The span level defaults to `TRACE`.

State and event expressions are evaluated at most once per required
observation, and only when the span is enabled. The macro borrows for naming
instead of cloning, formats nothing, and adds no broad `Debug`, `Display`,
`Clone`, or `Copy` bound. A projection receives a shared borrow of the returned
value or error, so it cannot consume the value the caller receives.

The macro should use `tracing` spans or events directly, not nest
`#[tracing::instrument]` inside the generated output. `tracing-attributes`
already handles generic function instrumentation; `statelet` adds state
transition semantics.

The macro's span handle is the supported way to record a late outcome from a
body whose return value cannot supply one: `span = <ident>` makes the handle
visible, and the focused outcome-recording helper records `transition.outcome`
through it (§7). A record through `Span::current()` instead targets the nearest
enabled span; when a subscriber filters out the boundary's own span, that
record can land on an enclosing boundary that declares the same field, and the
value is then not the boundary's own (§9.1, ADR 0008).

## 10. Feature policy

The initial feature set should be:

<!-- markdownlint-disable MD013 -->

| Feature   | Default                   | Purpose                                     | Design rule                                                              |
| --------- | ------------------------- | ------------------------------------------- | ------------------------------------------------------------------------ |
| `macros`  | No until gate passes      | Re-export `statelet-macros` from `statelet` | May depend on `statelet-macros`; must not be needed for runtime-only use |
| `tracing` | Open                      | Enable transition-specific tracing output   | Adds `tracing`; does not change transition semantics                     |
| `derive`  | Same decision as `macros` | Enable `StateName` derive re-export         | Must not pull in tracing                                                 |
| `serde`   | No                        | Serialize runtime vocabulary if needed      | Must not affect macro expansion                                          |

<!-- markdownlint-enable MD013 -->

The `macros` and `derive` defaults are one decision, not two. If macro
re-export is enabled by default, `StateName` derive follows the same path. If
macro re-export is not default, users depend on `statelet-macros` explicitly.
This keeps feature reasoning simple and avoids two interacting toggles for
macro surface.

The `tracing` default is decided after the conventions baseline. Observability
is the product's main value, but default dependencies are sticky. The design
must record the chosen default and its trade-off before v0.1 is published.

The design must not include mutually exclusive features unless no alternative
exists. Cargo features unify across dependency graphs, so incompatible features
create downstream coordination problems.

## 11. Validation strategy

Validation is part of the design, not an implementation afterthought.

### 11.1 Bet register

The design review identified the following bets. Each bet must have an
evidence-producing gate before the affected API is published.

<!-- markdownlint-disable MD013 -->

| Bet | Claim                                                                         | Confidence | Required evidence                                                                             |
| --- | ----------------------------------------------------------------------------- | ---------- | --------------------------------------------------------------------------------------------- |
| B1  | A real segment prefers handwritten state machines and wants shared convention | Low-medium | `mdtablefix` plus one second non-toy example both improve without framework adoption          |
| B2  | `#[transition]` beats `#[tracing::instrument]` plus helper functions          | Low        | A head-to-head `mdtablefix` baseline comparison states the concrete value added by the macro  |
| B3  | The attribute argument grammar is acceptable to ordinary Rust users           | Medium     | `key = expression` tokens are real expressions; diagnostics point at user-written expressions |
| B4  | Fallibility inference and explicit overrides help more than they annoy        | Medium     | Syntactic inference covers conventional returns; explicit overrides and limits are tested     |
| B5  | Dependency topology stays acyclic and feature leakage is catchable            | High       | CI runs feature-matrix and topology checks from the first macro-crate commit                  |
| B6  | `mdtablefix` is representative enough to generalize the wedge                 | Low-medium | A second validation example is named before release and evaluated before publishing the macro |

<!-- markdownlint-enable MD013 -->

ADR 0003 records how final B1 and B2 verdicts map to the three v0.1 exit scopes
and their roadmap gates.

The following sequence diagram shows how `make test` runs the ADR 0003 contract
and traces each document and policy check before reporting a result.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Make as make_test
    participant Test as v0_1_exit_register_contract
    participant ADR as adr_003_v0_1_exit_register_md
    participant Design as design_md
    participant Roadmap as roadmap_md
    participant Terms as terms_of_reference_md
    participant Context as context_md

    Dev->>Make: make test
    Make->>Test: run v0_1_exit_register_contract
    Test->>ADR: include_str!("docs/adrs/adr-0003-record-the-v0-1-exit-register.md")
    Test->>Design: include_str!("docs/design.md")
    Test->>Roadmap: include_str!("docs/roadmap.md")
    Test->>Terms: include_str!("docs/terms-of-reference.md")
    Test->>Context: include_str!("docs/context.md")
    Test->>Test: parse_register(adr_body)
    Test->>Test: check_totality(rows)
    Test->>Test: check_dominance(rows)
    Test->>Test: check_quoted_clauses(adr_body, design_body, terms_body, context_body)
    Test->>Test: check_gate_bindings(rows, roadmap_body)
    Test->>Dev: report pass/fail with repair hints
```

*Figure: A developer runs `make test`; the contract test reads the ADR, design,
terms of reference, context, and roadmap, parses the register, applies
totality, dominance, citation, and gate checks, then reports a pass or failure
with repair guidance.*

### 11.2 Baseline comparison

Before implementing `statelet-macros`, build the `mdtablefix` baseline without
`#[transition]`. The baseline may use:

- `StateName`;
- documented `transition.*` tracing field names;
- project-local helper functions;
- `#[tracing::instrument(fields(...))]`;
- a project-local outcome enum if the code already benefits from one.

Roadmap task 2.1.3 publishes a conventions-only usage walkthrough for exactly
that baseline, in the
[user guide](users-guide.md#conventions-only-usage-pattern). The walkthrough
links to the complete example already compiled and executed in `src/fields.rs`;
it does not copy the Rust source into Markdown, so the executable example keeps
one maintained home.

The macro gate passes only if the design note can state, in one paragraph, what
`#[transition]` adds over that baseline. Acceptable added value includes
removing repeated field capture, preventing field-name drift, preserving
consistent entry/exit logging, or reducing boilerplate enough that the
annotated code is easier to review. If the baseline is the more honest result,
the macro crate does not ship in v0.1.

The owner's `OD-9` decision of 2027-01-02 (2.2 ExecPlan `D40`, `D43`) records
that equivalent diagnostic information across the handwritten, conventions, and
macro forms is an expected correctness property: Statelet does not need to add
diagnostic information to justify its existence. The comparison therefore
assesses the ergonomic and maintenance benefit separately from diagnostic
equivalence, and the diagnostic-gain wording in §12's pass criteria is recorded
for owner review rather than weakened here.

The comparison measures or assesses, for each relevant implementation:
developer-written instrumentation lines; instrumentation tokens where
formatting affects line counts; repeated field declarations and outcome labels;
application-specific supporting helpers; changes to production function
signatures and bodies; explicit recording sites; instrumentation remaining
inside application control flow; the number of locations to change for a policy
change; the work to instrument an additional transition; the work when a new
return path or outcome variant appears; omissions detected by the compiler,
only by tests, or nowhere; the quality and location of diagnostics for
incorrect macro usage; and how quickly a reviewer can identify the state,
event, and outcome semantics without expanding generated code. One-off
infrastructure costs are distinguished from recurring per-transition costs, and
both small-scale adoption and the cumulative effect of several transitions are
included without assuming a favourable adoption volume. The macro is compared
directly with handwritten structured tracing as well as with the
conventions-only implementation.

### 11.3 Compile-time diagnostics

Use `trybuild` for macro misuse and compiler-output stability if the macro gate
passes:

- invalid `state` expression syntax;
- invalid `event` expression syntax;
- a contradictory `fallible` override on a visible non-`Result` return;
- a contradictory `infallible` override on a visible `Result` return;
- `fallible` and `infallible` supplied together;
- `error =` supplied with `infallible`;
- `outcome =` on a return type that supplies no value to project;
- unsupported item kind;
- renamed crate path support using `proc-macro-crate`;
- diagnostics that land on user-written expression tokens, not synthetic string
  reparses;
- supported `async fn` only if the implementation claims support.

Each compile-fail fixture should target one diagnostic. If rustc output varies
across stable releases, reduce the fixture until the volatile suggestion text
is not part of the assertion.

### 11.4 Pass tests

Use pass tests for supported macro shapes:

- free functions;
- inherent methods with `&self`;
- inherent methods with `&mut self`, including one that returns a borrowed
  value from `self`, to guard the private-inner-function expansion against a
  closure wrapper;
- fallible transitions with a visible `Result`, including `?` and early
  `return` paths that record `transition.outcome` and `transition.error`;
- infallible transitions with visible unit, explicit unit, and ordinary
  non-`Result` returns;
- an explicit `fallible` override on an alias of `Result`;
- an opaque return with no override, which compiles with no error
  instrumentation;
- `outcome =` as a path and as a closure, and `error =` as a path and as a
  closure;
- an inherent outcome projection method and a free function projection, with a
  non-`Copy`, non-`Clone` return type borrowed for projection and returned
  unchanged;
- borrowed and optional state projections for `T`, `&T`, `Option<T>`, and
  `Option<&T>`, with the absent case leaving `transition.state.before` unset;
- an application-level state accessor expression and a free projection
  function;
- a function that borrows an optional state projection, then mutates or
  replaces the containing object before an early return, plus a temporary state
  expression and an expression with an observable evaluation effect evaluated
  once;
- `span = <ident>` with the focused outcome-recording helper
  (`transition_span.outcome(...)` or `statelet::outcome!`) on a unit-returning
  boundary;
- generic functions only after a real example requires them;
- tracing-enabled builds;
- no-default-feature builds.

### 11.5 Feature combinations

`make feature-matrix` is the local library-check entrypoint, available before
optional features exist, as specified in the
[task 1.2.2 execution plan](execplans/1-2-2-feature-matrix-command.md). It
checks no-default features, the default configuration, each declared feature in
isolation, and all features together. The repository pins `cargo-hack` at
0.6.45; install it with `make install-cargo-hack`. The command checks the
installed version before running the matrix. `cargo-hack` includes declared
optional-dependency features in its isolated rows. The named `tracing` and
`serde` configurations are therefore checked only after those features are
declared; an absent feature is not reported as a successful check.

This is a finite set of library compilation configurations, not an exhaustive
feature powerset or proof of resolved dependency-graph policy. The separate
topology check continues to enforce the declared dependency boundary.

Use `cargo-hack` or an equivalent from the first feature-matrix commit, not
after the matrix becomes painful. Manual inspection is not enough for the
feature-leak risk called out by the design review.

`make test` runs the ignored `make test-feature-matrix-command` boundary suite
after the topology command-boundary suite. The tests use isolated package
fixtures and the real Make target to check selected configurations, failures,
and preservation of fixture manifests.

Routine validation also runs the matrix directly: `make all` invokes
`make feature-matrix` after `make check-topology` and before spelling. CI
installs the pinned `cargo-hack` tool and runs the same matrix after topology
validation. CI runs `make test-feature-matrix-command` after coverage and the
topology command-boundary step, without coverage instrumentation. Workflow
contracts guard the Make and CI wiring, matrix arguments, and serialization so
the finite checks remain part of routine validation.

### 11.6 Dependency topology

`make topology-check` is a private integration-test-backed gate for the initial
single-package state, implemented under the
[task 1.2.1 execution plan](execplans/1-2-1-topology-check-placeholder.md). It
consumes `cargo metadata --no-deps --format-version 1`, requires the sole
workspace member to be the `statelet` runtime library with a library target,
and rejects declared `statelet-macros` dependencies — and a declared dependency
on `statelet` itself — even when renamed, optional, build-kind, or
target-specific. External testing proc macros remain permitted. The check is
not a schema reader: it evaluates declarations, so a feature that would leave
an edge inactive does not make that edge acceptable. Additional workspace
members require a deliberate policy revision; the placeholder does not claim to
validate a future resolved graph or feature leakage, and its success message
says so.

The check is part of routine validation rather than an optional operator step:
`make all` runs the pinned-input `make check-topology` form after tests, then
runs the feature matrix and spelling; `make test` ends with
`make test-topology-command` followed by `make test-feature-matrix-command`
after the ordinary routes. CI runs topology validation followed by the feature
matrix, and runs both command-boundary targets after coverage.
`tests/workflow_contracts/topology_wiring_test.py` holds that wiring, including
a negative control for each clause, so a Makefile or workflow edit that
disconnects the gate fails the workflow contracts.

That future revision must reconcile the allowed directions in sections 4–5: an
optional runtime-to-macro re-export cannot coexist with a reciprocal
macro-to-runtime edge that creates a cycle. Resolve
[issue 112](https://github.com/leynos/statelet/issues/112) before defining that
later workspace policy, as roadmap 1.2.1 requires; the single-crate placeholder
does not resolve it. Macro admission remains an evidence-led decision, never a
command-line bypass or an inferred roadmap checkbox. The later admission change
must also reconcile task 4.1.1's reference to 3.1.3 choosing “ship macro” with
ADR 0003's distinction between B1 at 3.1.3 and the B2 publication decision at
4.3.1.

The dependency-topology gate must fail on forbidden workspace cycles or
unexpected edges. `rstest-bdd` showed that macro, runtime, harness, examples,
and test-support crates can grow complex quickly. `statelet` should keep the
first topology small and checked.

The minimum manual gate is:

```text
cargo tree --workspace --edges normal,build,dev
cargo tree --workspace --edges features
cargo tree --workspace --duplicates
```

The required automated gate consumes `cargo metadata` and fails on forbidden
workspace edges. Manual `cargo tree` output may aid debugging, but it is not
the acceptance mechanism. `lading` and `whitaker` can mitigate this class of
problem, but their existence does not remove the need for direct topology tests
in this repository.

### 11.7 Compile-time and binary-size budget

The `mdtablefix` spike and a synthetic stress fixture must measure build-time
and binary-size impact before the macro is accepted. The real spike proves
usefulness on production-shaped code; the synthetic fixture checks scaling
beyond the handful of transitions that `mdtablefix` may expose. The initial
budget is:

- the marginal clean-debug build-time cost per annotated transition stays
  below 0.5% of the downstream crate's non-macro baseline on a 20-transition
  synthetic fixture;
- the release binary or library artefact grows by no more than 2% compared with
  the non-macro baseline;
- generated code size stays understandable in `cargo expand` for one annotated
  fallible transition and one annotated infallible transition.

If these budgets are too strict or too loose in practice, revise the numbers in
the design note before relaxing the gate. Do not ship the macro without a
stated cost budget.

Record the real and synthetic comparisons with the
[macro cost benchmark note template](macro-cost-benchmark-note-template.md).
Its evidence-completeness contract reads selected-note links from each task's
`Success:` criterion and binds them to roadmap tasks 4.2.2 and 4.3.1 and to the
evaluated macro and design revisions. A complete note supplies evidence; it
does not certify measurement validity or choose a v0.1 exit. Reviewers retain
the G3 decision under ADR 003.

## 12. `mdtablefix` validation spike

The `mdtablefix` spike is the first acceptance test for usefulness. It has two
phases.

Phase 1 builds the non-macro baseline:

- annotate `ProcessBuffer` and continuation handling with ordinary
  `#[tracing::instrument(fields(...))]`;
- use any runtime `StateName` or field-name conventions that `statelet` would
  publish;
- keep helper functions local to `mdtablefix` unless they prove generally
  reusable;
- record the boilerplate, reviewability, diagnostics, build time, and artefact
  size.

Phase 2 may apply the proposed macro API only if Phase 1 shows repetitive
boilerplate or drift risk that a macro can remove. The macro spike must apply
the proposed API to:

- `ProcessBuffer` line handling;
- continuation mode handling;
- at least one fallible transition if the code has one;
- at least one infallible transition.

The macro spike passes only if all of these are true:

- branch logic remains in ordinary Rust;
- no generated dispatcher appears;
- no event enum is introduced only to satisfy `statelet`;
- reviewers can identify transition boundaries faster than before;
- diagnostics or tracing fields show state, event, and outcome information that
  was not already available in a consistent form;
- the diff is small enough that a maintainer would plausibly accept it.
- it beats the non-macro baseline by a stated margin;
- it stays inside the compile-time and binary-size budget in §11.7.

The pass criteria above are the adopted gate text. The owner's `OD-9` rationale
of 2027-01-02 treats equivalent diagnostic information across the handwritten,
conventions, and macro forms as an expected correctness property, so the
diagnostic-gain criterion is in tension with that rationale; the conflict and
the proposed correction (treat equivalent diagnostics as correctness
preservation and assess ergonomic and maintenance benefit separately) are
recorded for owner review in the 2.2 ExecPlan (`D43`) and the 2.2.3 note, and
the gate text is not changed here.

The ADR 0010 prototype additionally accepts the six requirements recorded in
the ADR 0010 addendum of 2027-01-02 and the 2.2.3 note: borrowed and optional
state projections; preserved borrowing and evaluation semantics;
application-level state accessors; inherent outcome projection methods; focused
residual outcome recording; and a recorded future `StateletOutcome` derive
investigation. The comparison criteria are in §11.2.

The spike fails if the most honest result is a local helper function or
`tracing::instrument` annotation without `statelet`.

The second non-toy validation candidate is tracked by
`docs/adrs/adr-0001-select-proving-ground-candidates.md`. That ADR selects
`wireframe`'s connection actor and active-output transitions as the primary
proving ground after `mdtablefix`, with `weaver` as the next targeted pocket if
another candidate is needed. Before publishing the macro, the project must
either validate `statelet` in the accepted second example or record why the
candidate changed.

Both phases of this spike, and the second-example validation that follows,
record their observations as validation notes. The blank form is
`docs/phase-2-validation-note-template.md`, the filled notes live in
`docs/validation-notes/`, and the rule that reads them is
[ADR 0004](adrs/adr-0004-define-the-statename-consumption-evidence.md).
Recording is a step of the validation task, not a separate exercise: a spike
whose observation is not written down in this shape has produced no evidence
the return-shape decision can read. The continuation observation made at
roadmap task 2.2.2 is recorded in
[the 2.2.2 validation note](validation-notes/2.2.2-mdtablefix-continuation.md).

Build-time and artefact-size measurement is deferred from roadmap task 2.2.1 to
task 2.2.3 (decision `D7` in that task's ExecPlan): the only defined format is
the Phase 4 macro-cost template, whose candidate identity needs a macro
revision. Validation spikes in repositories this roadmap does not own follow
[ADR 0009](adrs/adr-0009-record-the-unmerged-spike-rule-for-validation-evidence.md):
an unmerged three-commit branch, and a note whose register describes what has
landed rather than what the spike added.

At roadmap task 2.2.3 the owner decided gate `G1` as
`Continue: provisional E3 (conventions and macros)` on 2027-01-02 (2.2 ExecPlan
`OD-9`, `D40`). The comparison, the revised-attribute mockup, and the owner's
four assessments are recorded in the
[2.2.3 Phase 2 exit note](validation-notes/2.2.3-phase-2-exit.md). The exit
authorizes the work needed to evaluate the proposed macro and retains every
macro admission gate; it does not publish the macro. The next evidence is the
`wireframe` second validation example (roadmap 3.1) and then the ADR 0010
prototype exercised against the real validation examples, with the six
additional prototype requirements and the extended comparison criteria recorded
in the 2.2.3 note and the ADR 0010 addendum of 2027-01-02. Roadmap 2.2.3 is
complete.

## 13. Failure modes

### 13.1 Macro hides control flow

If the macro moves predicates or side effects out of the function body,
`statelet` has crossed into DSL territory. The design prevents this by limiting
the macro to boundary instrumentation and syntactic contract checks.

### 13.2 Diagnostics point at the wrong code

Bad macro diagnostics are worse than ordinary Rust errors. The macro parser
must preserve spans for attribute arguments and return types, and `trybuild`
must lock down the user-facing output that matters.

### 13.3 Feature creep turns the crate into a framework

Requests for dispatch, graph validation, entry/exit hooks, lifecycle, async
orchestration, or typestate should be redirected to existing crates unless a
new ToR revision changes the product boundary.

### 13.4 Dependency cycles appear through convenience re-exports

Optional macro re-exports are useful but dangerous. The topology gate must
catch cycles and unexpected support-crate edges before they become release
constraints.

### 13.5 Tracing becomes mandatory by accident

The default build and no-default-feature build must compile without `tracing`.
Any public type that requires `tracing` belongs behind the `tracing` feature.

### 13.6 Macro is only `instrument` with extra steps

If the macro cannot beat the baseline in §11.2, the project ships the
conventions/runtime crate and defers `statelet-macros`. This is a successful
validation outcome, not a failed implementation.

### 13.7 Conventions baseline is also too weak

If `StateName`, documented transition fields, and local helpers add little over
plain `#[tracing::instrument(fields(state = %self.mode))]` in either validation
example, the project should ship nothing and keep the pattern local. That is
the B1 failure case and must be treated as a valid discovery outcome. ADR 0003
registers this outcome as exit E1 and §13.6 as exit E2.

### 13.8 Attribute syntax looks alien

String-encoded expressions are forbidden because they break the product thesis:
they lose editor support, produce weaker spans, and make ordinary Rust look
like a mini DSL. Attribute arguments use conventional `key = expression` syntax
with real expression tokens (§6.3). A short common case — `state = ...`,
`event = ...` — keeps the attribute readable without expanding the
instrumentation.

### 13.9 Feature leakage appears without a cycle

Feature unification can pull `tracing` or macro dependencies into builds where
users disabled them even when the dependency graph is acyclic. The
feature-matrix and topology gates must check for leaks, not only cycles.

## 14. Deferred decisions

The implementation should resolve these before publishing v0.1:

- Whether `statelet` re-exports macros by default.
- Whether `statelet-macros` ships in v0.1 or waits for a later release.
- Whether any `TransitionOutcome` type is published at all.
- Whether tracing is a default feature.
- Whether `StateName` derive follows the `macros` feature or requires an
  explicit proc-macro dependency.
- Whether `async fn` support is explicitly tested in v0.1 or documented as
  unsupported. The default answer is unsupported until tracing across `.await`
  is proven safe and unsurprising.
- Whether `StateName` returns `&'static str`, or a value carrying a stronger
  stability guarantee, as decided by roadmap task 3.2.1 from the validation
  notes defined in ADR 0004.
- Whether `transition.outcome` is recorded when a boundary returns an error.
  ADR 0008 leaves it unspecified until proposed RFC 0001 is resolved; the
  revised `outcome =` projection applies to the returned value, so a fallible
  boundary records no projected outcome on its `Err` path unless it records one
  explicitly.
- Whether `TransitionLabel` and the focused outcome-recording helper
  (`transition_span.outcome(...)` or `statelet::outcome!`) are accepted into
  the runtime API, and whether a trait-impl boundary's explicit-record form
  needs a further helper. Both are design candidates for roadmap task 4.1.2;
  the runtime crate does not expose them now.
- Whether an outcome derive such as `#[derive(StateletOutcome)]` with
  `#[statelet(rename_all = "snake_case")]` and renamed variants is worth
  designing. This is a recorded possible future investigation (2.2 ExecPlan
  `D42`), not implemented and not a prerequisite for the transition macro or
  the current admission decision. Its questions include naming stability,
  explicit overrides, payload-bearing variants, exhaustiveness, and the
  consequences of renaming Rust identifiers.
- Project licence, MSRV, and crates.io metadata.

## Appendix A. Comparison with `stateless`

`stateless` is the closest current crate to the dangerous edge of `statelet`'s
scope. It is not a direct duplicate of the revised proposal, but it defines the
line `statelet` must not cross.

The useful comparison is:

```text
stateless: declare the transition graph; get generated State/Event structure.

statelet: keep the existing Rust code; mark and instrument transition
boundaries.
```

`stateless` is a compact structural FSM generator. Its `statemachine!` macro
takes a declarative transition table and generates state and event enums plus
transition lookup. It is the better fit when the transition graph is clean
enough to list directly and the user wants generated structure around that
graph.

`statelet` should remain a compact transition-boundary convention and
instrumentation toolkit. It is the better fit when the state machine is already
embedded in ordinary Rust methods and converting it to a transition table would
hide the domain predicates, parser context, side effects, or error handling
that reviewers need to see.

Use `stateless` when:

- the state graph is the centre of the design;
- the project wants generated `State` and `Event` enums;
- transition lookup, valid-event enumeration, or DOT output are useful;
- compile-time validation of the declared table is part of the value.

Consider `statelet` only when:

- the transition code should stay inside existing Rust methods;
- branch logic, side effects, and domain predicates are more important than a
  central graph;
- the team wants stable state names and transition tracing fields;
- `#[tracing::instrument(fields(...))]` plus helpers is useful but repetitive.

This makes the product boundary operational:

- `stateless` asks for the transition structure.
- `statelet` labels the transition boundary.

If `statelet` starts generating states or events, owning valid transitions,
enumerating valid events, generating diagrams from declared transitions, or
claiming graph safety, it has moved into `stateless` territory. At that point,
the design should either stop or choose `stateless` as the better-shaped tool.

The `mdtablefix` and second-example validation gates must therefore ask a
specific question: does the target code become clearer by staying handwritten
and gaining transition-boundary observability, or would a transition table be
the more honest model? The first answer supports `statelet`; the second answer
points to `stateless` or another graph-first crate.

## Appendix B. References

- `docs/terms-of-reference.md`
- `docs/context.md`
- Rust Reference, procedural macros:
  `https://doc.rust-lang.org/reference/procedural-macros.html`
- Cargo Book, workspaces:
  `https://doc.rust-lang.org/cargo/reference/workspaces.html`
- Cargo Book, features:
  `https://doc.rust-lang.org/cargo/reference/features.html`
- Cargo Book, `cargo tree`:
  `https://doc.rust-lang.org/cargo/commands/cargo-tree.html`
- `tracing-attributes::instrument` documentation:
  `https://docs.rs/tracing-attributes/latest/tracing_attributes/attr.instrument.html`
- `syn` documentation:
  `https://docs.rs/syn/latest/syn/`
- `quote` documentation:
  `https://docs.rs/quote/latest/quote/`
- `trybuild` documentation:
  `https://docs.rs/trybuild/latest/trybuild/`
- `rstest-bdd` repository:
  `https://github.com/leynos/rstest-bdd/`
- `stateless` documentation:
  `https://docs.rs/stateless`

## Appendix C. Proposed observation integration contracts

The Trasic investigation motivates five Request for Comments (RFC) documents
and a naming ADR. All remain proposed; listing them here does not change the
field contract in section 9, the accepted ADR 0004 evidence instrument, or the
publication exits in ADR 0003.

- [RFC 0001](rfcs/rfc-0001-separate-transition-capture-return-and-outcome-semantics.md)
  separates entry and post-state capture, return classification, and domain
  outcomes.
- [RFC 0002](rfcs/rfc-0002-expose-explicit-observation-context-and-extension-points.md)
  proposes exact invocation targets, short capture borrows, and caller-owned
  context.
- [RFC 0003](rfcs/rfc-0003-make-observational-non-interference-a-tested-contract.md)
  makes observational non-interference testable and states callback and
  ownership limits.
- [RFC 0004](rfcs/rfc-0004-add-a-structured-observation-consumption-path-for-tests.md)
  proposes structured test consumption, late-field handling, and explicit
  evidence completeness.
- [RFC 0005](rfcs/rfc-0005-describe-incomplete-completion-without-owning-lifecycle.md)
  distinguishes return, observed unwinding, and incomplete capture without
  owning cleanup.
- [ADR 0006](adrs/adr-0006-stable-transition-and-outcome-names.md) proposes
  extending naming-consumption evidence to transition and domain-outcome names.

Roadmap Phase 6 records review, handwritten validation, adoption, and
conditional macro/async work. It preserves `mdtablefix` and `wireframe` as the
proving sequence; Trasic supplies supplementary evidence only. No public
observer, handle wrapper, outcome enum, or additional crate follows
automatically. Accepted changes must update the governing sections before their
API ships.

The opposing runtime/proc-macro edges currently permitted by sections 4 and 5
are tracked separately in
[issue 112](https://github.com/leynos/statelet/issues/112). The RFC
documentation does not resolve that topology contradiction or claim a failure
in the current single-crate production dependency graph.
