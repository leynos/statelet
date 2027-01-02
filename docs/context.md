# statelet context

Status: Draft v0.2

Audience: Maintainers, contributors, and reviewers working on `statelet`
requirements, design, implementation, and documentation.

Companion documents:

- `docs/terms-of-reference.md`
- `docs/design.md`
- `docs/roadmap.md`
- `docs/adrs/adr-0004-define-the-statename-consumption-evidence.md`
- `docs/phase-2-validation-note-template.md`

Last substantive revision: 2026-09-19

## Purpose

This document defines the vocabulary used by `statelet` design documents and
implementation work. Terms here are normative: when another project document
uses one of these terms, it should mean the definition recorded here.

## Glossary

### State machine

Explicit stateful logic that changes behaviour according to a current state and
input. In `statelet`, a state machine is normally expressed with project-owned
Rust enums, structs, methods, and `match` expressions.

### Ordinary Rust state machine

A state machine whose state, events, errors, storage, and dispatch flow remain
owned by the user's crate. The code should still look like ordinary Rust after
`statelet` is applied.

### State

The value, mode, phase, or variant that determines how a state machine
interprets input. A state may be a field, enum variant, wrapper type, or
computed expression in user code.

### Event

The input or trigger being handled by a transition boundary. `statelet` does
not require users to define a single event enum; an event may be a function
argument, parsed line, command, protocol message, timer tick, or domain value.

### Transition boundary

A method or function where stateful logic decides to stay in the current state,
move to another state, emit output, ignore input, or fail.

### Transition contract

The declared shape of a transition boundary, including how it identifies state,
which event or input it handles, whether it is fallible, which outcome type it
returns, and which observability fields it emits.

### Transition attribute defaults

The candidate `#[statelet::transition]` attribute takes `key = expression`
arguments. `state` and `event` are required; `outcome`, `error`, `fallible`,
`infallible`, `name`, `level`, and `span` are optional. Unless overridden, the
level is `TRACE`, the transition name is the annotated function's identifier,
argument capture is off (`skip_all`), state naming comes from `StateName`,
fallibility is inferred from the visible return shape, and an outcome is
recorded only from an explicit projection. The attribute does not exist yet;
[design §6.3](design.md) is the active statement of the proposed API.

### Fallibility inference

The attribute's syntactic rule for deciding whether a boundary needs error
instrumentation: a visible `Result<T, E>` (including `std` and `core` paths) is
fallible unless its error type is `Infallible`; unit and ordinary non-`Result`
returns are infallible; an opaque return such as an alias or generic parameter
gets no automatic error instrumentation. Explicit `fallible` and `infallible`
overrides cover opaque shapes, and a contradictory override is a compile error.

### Transition label

The candidate runtime helper trait `TransitionLabel` that turns a macro `state`
or `event` expression into an optional low-cardinality label: `StateName`
implementors use `state_name` for effective types `T`, `&T`, `Option<T>`, and
`Option<&T>` (an absent state leaves the field unset), and a literal
`&'static str` stands for itself. It is a design candidate for roadmap task
4.1.2, not part of the current runtime API.

### Non-macro baseline

The required first validation shape for `statelet`: documented conventions,
`StateName`, stable tracing field names, local helpers, and ordinary
`#[tracing::instrument(fields(...))]` annotations. The macro must beat this
baseline before it earns publication.

### Bet register

The explicit list of product and technical assumptions that must be tested
before the affected API ships. In `statelet`, the register covers macro value,
attribute grammar, fallibility checking, topology, and validation-example
representativeness.

### v0.1 exit

One of the three mutually exclusive release scopes Statelet may deliver as
v0.1, selected by a stated verdict on bets B1 and B2 at a named roadmap gate.
It is not a test exit criterion. See
[ADR 0003](adrs/adr-0003-record-the-v0-1-exit-register.md).

### Transition outcome

The value returned by a transition boundary to describe the visible result of
handling input. An outcome may report staying in state, moving between states,
emitting output, ignoring input, or domain-specific completion.

### Transition-table ownership

A design where the crate owns the declared transition graph and generates
state/event structure from it. This is out of scope for `statelet`; crates such
as `stateless`, `smlang`, and `state-machines` already serve that product shape.

### Fallible transition

A transition boundary whose signature reports domain failure with `Result`. The
design treats fallibility as part of the transition contract, not as an
implementation detail hidden inside the function body.

### Infallible transition

A transition boundary whose signature does not report domain failure with
`Result`. Panics are not considered part of the declared transition contract.

### State name

A low-cost name for a state used in diagnostics, tracing fields, and generated
documentation. A state name is not required to be the same as `Debug` output.
Stability across releases is an intended property, not a settled one: whether a
name suffices or a separate stable identifier is needed is the question roadmap
task 3.2.1 decides from the validation notes defined in
[ADR 0004](adrs/adr-0004-define-the-statename-consumption-evidence.md).

### State identifier

A stable value distinguishing one state from another for machine consumption;
distinct from a state name, which is a human-readable label. Whether `statelet`
needs one, or whether a state name suffices for v0.1, is the question roadmap
task 3.2.1 decides. See
[ADR 0004](adrs/adr-0004-define-the-statename-consumption-evidence.md).

### Transition instrumentation

Generated observability around a transition boundary. For `statelet`, this
means transition-specific fields such as state, event, transition name,
outcome, and error. It does not mean a general replacement for
`tracing::instrument`.

### Transition field contract

The five `tracing` field names a transition boundary records, published as
semver-relevant operational API: `transition.name`, `transition.state.before`,
`transition.event`, `transition.outcome`, and `transition.error`. The contract
fixes their names, location on the boundary span, meaning, presence, and value
shape, but not the label vocabulary any application puts in them. It is stated
once in
[ADR 0008](adrs/adr-0008-publish-the-transition-tracing-field-contract.md) and
exported as the constants in `statelet::fields`; the design records the names
in §9.1.

### Framework

A crate that owns the state-machine object, dispatch model, lifecycle, or graph
semantics. `statelet` is not a framework.

### Domain-specific language

A macro or language surface where the transition graph is declared outside
ordinary Rust control flow. In this project, `DSL` is reserved for this
graph-first style, not for a small attribute that marks ordinary Rust methods.

### Runtime crate

The publishable crate that exposes user-facing types, traits, feature-gated
integrations, documentation, and optionally macro re-exports. For this project,
the runtime crate is expected to be named `statelet`.

### Proc-macro crate

A Rust crate with `proc-macro = true` that exposes procedural macros. A
proc-macro crate normally depends on runtime/support crates, but those crates
must not depend back on it in a way that creates a cycle.

### Support crate

A crate that holds shared implementation detail, test helpers, policy enums, or
developer tooling. A support crate should exist only when it prevents a real
cycle or keeps a stable boundary testable.

### Dependency topology

The directed graph of crate dependencies across runtime, proc-macro,
test-helper, example, and generated-code crates. The topology must stay acyclic
and understandable.

### Circular dependency

A dependency cycle between crates. Circular dependencies are especially risky
in proc-macro work because macro crates, runtime crates, examples, and
test-support crates can easily start depending on each other for convenience.

### Feature flag

A Cargo feature used to add optional capability or integration. In `statelet`,
feature flags should be additive and should not create incompatible variants of
the core transition contract.

### Maintenance safety

Protection against drift in transition naming, instrumentation, fallibility,
and review conventions. Maintenance safety is not a claim of formal graph
safety or typestate correctness.

### Graph safety

Compile-time proof that a state-machine graph admits only declared transitions.
This is a non-goal for initial `statelet` unless later metadata can provide it
without reshaping user code.

### Typestate

A Rust API pattern that encodes state in types so invalid operation order does
not compile. Typestate is out of scope for `statelet` because the target use
case is dynamic stateful logic written as ordinary Rust.

### `mdtablefix` validation spike

The design validation exercise that applies `statelet` to `mdtablefix`
transition-heavy code, especially `ProcessBuffer` and continuation handling.
The spike passes only if `statelet` improves reviewability or diagnostics
without converting the code into a framework or graph-first DSL.

### `rstest-bdd` prior art

The previously implemented Rust proc-macro project in this project family. It
informs `statelet` crate-boundary, compile-diagnostic, and dependency-topology
decisions, especially the risk of circular dependencies.

### Validation note

The record a validation task produces, instantiated from
`docs/phase-2-validation-note-template.md` and committed to
`docs/validation-notes/`, carrying the marker comment its contract test keys
on. A validation note is evidence, not a verdict; the rule that reads one note,
or several, is
[ADR 0004](adrs/adr-0004-define-the-statename-consumption-evidence.md).
