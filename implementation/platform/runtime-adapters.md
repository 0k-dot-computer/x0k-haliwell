# Adapters, instances, handles and budgets

```turtle folio:document
implementation:platform\/runtime-adapters a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "What a runtime gives the machine and what the machine gives a run. An adapter declares its capabilities as data and makes an instance per cog; an instance runs under a slice of the adapter's own budget units and comes back with a step: the effects it issued, in order, then where it stopped. A run's handlers are installed before it starts, each a capability the machine minted and a handle the cog holds, an index only the machine resolves." ;
    x0k:concerns "shared-runtime", "adapters", "budgets", "capabilities", "handles" ;
    x0k:cites implementation:platform\/runtime,
        implementation:platform\/runtime-plan ;
    x0k:implements architecture:machine-of-cogs,
        architecture:core-and-edges ;
    x0k:motivatedBy intent:ee2d8c8f-9786-df30-2d9c-7eeb77758a77 ;
    folio:tangleCrate "crates/x0k-runtime" ;
    folio:tangleRoot "src/adapter.rs" .
```

The machine (`x0k:implementation/platform/runtime`) never runs a program.
An adapter, one per runtime, makes an instance for each cog, and the
embedding process runs it: a PLAN instance holds `Rc` values and swaps its
evaluator's thread-locals in and out, so it cannot leave the thread that
made it, and a machine that held instances could not move between threads.
The machine sees only what an instance reports when it stops. This
appendix is the contract between the two sides, and the two things the
machine hands a run: its handles and its budget.

## What an adapter declares

`machine-of-cogs` §6 lists what each runtime can do and what the machine
supplies where one cannot. The declaration is data the machine reads, so
admission can refuse what an adapter cannot carry: a cog whose origin
requires containment is never placed on an adapter that shares its
process's crashes.

```x0k:transclude {ref="x0k:architecture/machine-of-cogs#6-two-adapters-one-machine"}
```

<a name="chunk-adapter-imports"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#adapter-imports`</sub>

```rust {#adapter-imports}
//! What a runtime gives the machine: an adapter, and an instance per cog.
use x0k_runtime_contract::shape::Pinner;
use x0k_runtime_contract::{Datum, EdgeFailure, EffectResult};

use crate::budget::Units;
use crate::ids::{ClosurePin, Handle, OpName, Ticket};
use crate::install::{Install, Table};
use crate::row::Refused;
```

<a name="chunk-adapter-caps"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#adapter-caps`</sub>

```rust {#adapter-caps}
/// What an adapter declares it can do (`machine-of-cogs` §6), as data.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct AdapterCaps {
    pub name: &'static str,
    /// The units its budgets are counted in.
    pub units: &'static [&'static str],
    /// Whether the adapter contains a program's crashes, so a fault in one
    /// cannot take the embedding process down. A linked evaluator does not,
    /// and runs no cog whose origin requires containment.
    pub contains_crashes: bool,
    /// Whether an instance stopped at a wait can be written as bytes and
    /// made again from them. Without it a cog resumes by replay alone.
    pub snapshots: bool,
}
```

An adapter holds its programs, so it is the adapter that says what a cog's
closed procedure is (`core-and-edges` §5): the program applied to its input
and to a binding for each handler installed, pinned. PLAN pins the
saturated application itself. An adapter whose programs are not PLAN values
describes the procedure as a PLAN value, the artifact's identity, the input
and the bindings, and pins the description; it never pins less than that,
since a pin that misses what runs names nothing. The machine asks for the
pin at admission and records it on the `admit` row.

An adapter makes instances from programs it holds; an instance runs from
where it stands under a slice and reports a step. An adapter that declares
snapshots also writes an instance stopped at a wait as bytes and makes it
again from them, on any worker: that is the only way a cog's instance
moves. One that does not resumes by replay alone, and loses nothing but
time.

<a name="chunk-adapter-trait"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#adapter-trait`</sub>

```rust {#adapter-trait}
/// One runtime. The embedder holds it, not the machine: its programs and
/// instances may be bound to the thread that made them.
pub trait Adapter {
    type Program;
    type Instance: Instance;

    fn caps(&self) -> AdapterCaps;

    /// What pins a shape, where this adapter knows the pin a shape's
    /// fingerprint is (`x0k:implementation/platform/value-shapes`). An
    /// adapter that knows none keeps this default, and its machine records
    /// no derivation of an edge's answer type.
    fn shape_pinner() -> Option<std::sync::Arc<dyn Pinner + Send + Sync>> where Self: Sized {
        None
    }

    /// The pin of the closed procedure `program`, admitted as `named`,
    /// comes to applied to `input` and to each install's binding
    /// (`Install::binding`), in handle order: equal for equal procedures,
    /// on every platform. `named` serves only an adapter whose programs
    /// carry no identity of their own.
    fn close(&mut self, named: &str, program: &Self::Program, input: &Datum, installs: &[Install])
        -> Result<ClosurePin, Fault>;

    /// A fresh instance of `program` on `input`, holding the handles in
    /// `table`, its first issue taking `next`.
    fn start(&mut self, program: &Self::Program, input: &Datum, table: &Table, next: Ticket)
        -> Result<Self::Instance, Fault>;

    /// An instance of `program` made again from bytes its
    /// `Instance::snapshot` wrote, standing where that instance stood and
    /// holding the handles in `table`.
    fn restore(&mut self, program: &Self::Program, table: &Table, snapshot: &[u8]) -> Result<Self::Instance, Fault> {
        let _ = (program, table, snapshot);
        Err(Fault(format!("the {} adapter makes no instance from a snapshot", self.caps().name)))
    }
}
```

<a name="chunk-adapter-instance"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#adapter-instance`</sub>

```rust {#adapter-instance}
/// One cog's running program. The embedder runs it; the machine sees only
/// the steps it posts back.
pub trait Instance {
    /// Run from where the instance stands, spending at most `slice`.
    fn run(&mut self, resume: Resume, slice: &Units) -> Step;

    /// The instance as bytes, while it is stopped at a wait: all a cog
    /// needs to move to another worker, or to resume without replaying.
    /// `None` when it cannot be written.
    fn snapshot(&self) -> Option<Vec<u8>> {
        None
    }

    /// Answer the reduction `reduce`, counted as [`Step::reduce`] counts,
    /// that it has no stop, for `why`, whenever the run reaches it: a
    /// replay of an interrupt its record pins there. An instance that
    /// reports no `reduce` is never armed.
    fn arm(&mut self, reduce: u64, why: String) {
        let _ = (reduce, why);
    }
}
```

## How an instance goes on, and what it reports

An instance is set going from its entry, after a spent slice, with the one
answer a wait heard, with what a check found, or with the refusal of a
wait or check that named something not outstanding. What it hears for an effect is the effect's value, or the
final outcome that is not one. Each failure and each refused wait also
reads as a sentence, which is what a runtime that hands a program text,
as the PLAN adapter does, gives it: `refused: the counter is closed`,
never the Rust spelling of the value.

An instance whose slice ran out may instead be set going interrupted:
someone outside asked the machine to stop what it was running, and the
machine stopped it at the end of that slice. An adapter that holds a
reduction apart for its program (`machine-of-cogs` §6) answers that
reduction with why it has no stop, so the program outlives it; one that
holds nothing apart there answers the next reduction it would hold apart
the same way, without running it. An adapter that holds nothing apart
goes on as after a spent slice.

<a name="chunk-adapter-resume"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#adapter-resume`</sub>

```rust {#adapter-resume}
/// How an instance is set going.
#[derive(Clone, Debug, PartialEq)]
pub enum Resume {
    /// From its entry.
    Begin,
    /// After `Then::Exhausted`, where it stopped.
    Continue,
    /// After `Then::Wait`: the effect's result, or why it gave none.
    Heard { ticket: Ticket, result: Result<EffectResult, EffectFailure> },
    /// After `Then::Check`: which of the named effects have answers it has
    /// not heard. Hearing them still takes a wait.
    Ready { tickets: Vec<Ticket> },
    /// The wait or check was refused, by name.
    Refused(WaitRefused),
    /// After `Then::Exhausted`, interrupted from outside for `why`: the
    /// reduction it holds apart, or the next one, answers that it has no
    /// stop.
    Interrupted { why: String },
}
```

<a name="chunk-adapter-answer"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#adapter-answer`</sub>

```rust {#adapter-answer}
/// Why an effect gave its program no result. A program hears an effect as
/// `Result<EffectResult, EffectFailure>`: the result a handler gave, or one
/// of these.
#[derive(Clone, Debug, PartialEq)]
pub enum EffectFailure {
    /// The edge was asked and gave no result, saying how far it got.
    Edge(EdgeFailure),
    /// The machine refused the request before any handler.
    Refused(Refused),
    /// The program withdrew the effect; nothing of it is performed again.
    Withdrawn,
    /// The capability behind the effect's handle was revoked.
    Revoked(Handle),
}

#[derive(Clone, Debug, PartialEq, Eq)]
pub enum WaitRefused {
    /// It named a ticket that is not outstanding: never issued, heard or
    /// withdrawn.
    NotOutstanding(Ticket),
    /// It named nothing.
    Empty,
    /// It would close a cycle: cogs, by execution, each waiting only on
    /// calls to the next, none of them on anything else that could answer.
    Cycle(Vec<String>),
}

impl std::fmt::Display for EffectFailure {
    /// An edge's failure as its kind and its own words; the machine's
    /// refusal, a withdrawal and a revocation each as a sentence.
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            EffectFailure::Edge(failure) => write!(f, "{}: {}", failure.kind(), failure.reason()),
            EffectFailure::Refused(refused) => write!(f, "the machine refused it: {refused}"),
            EffectFailure::Withdrawn => f.write_str("it was withdrawn"),
            EffectFailure::Revoked(handle) => write!(f, "the capability behind handle {} was revoked", handle.0),
        }
    }
}

impl std::fmt::Display for WaitRefused {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            WaitRefused::NotOutstanding(ticket) => write!(f, "ticket {} is not outstanding", ticket.0),
            WaitRefused::Empty => f.write_str("it named no ticket"),
            WaitRefused::Cycle(cogs) => write!(f, "it would close a cycle of waits: {}", cogs.join(" -> ")),
        }
    }
}
```

A step is a batch: the effects the run issued or withdrew, in order, then
where it stopped. Issuing and withdrawing do not stop a run, so a runtime that can issue without
stopping reports several effects in one step; a call that issues one
effect and waits on it is a step of one issue and a wait.

<a name="chunk-adapter-step"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#adapter-step`</sub>

```rust {#adapter-step}
/// What one run did: its effects in order, then where it stopped.
#[derive(Clone, Debug, PartialEq)]
pub struct Step {
    pub ops: Vec<Op>,
    pub then: Then,
    pub spent: Units,
    /// Which of its reductions an interrupt taken where the run stopped
    /// would answer, counted from the instance's last hearing: the one it
    /// holds apart, else the next. `None` for an adapter that runs no
    /// reduction apart, whose interrupts are pinned by spend.
    pub reduce: Option<u64>,
}
```

<a name="chunk-adapter-op"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#adapter-op`</sub>

```rust {#adapter-op}
/// What a run did without stopping.
#[derive(Clone, Debug, PartialEq)]
pub enum Op {
    /// Add an effect to the set, under the next ticket.
    Issue { ticket: Ticket, handle: Handle, op: OpName, arg: Datum },
    /// Take an effect out of the set: no wait hears it, and the machine
    /// cancels what can still be cancelled.
    Withdraw { ticket: Ticket },
}
```

A check is a stop: the machine answers it from the outstanding set, so the
instance cannot. Running out of slice is a stop like any other, and not an
effect: nothing is written, and the machine runs the instance again.

<a name="chunk-adapter-then"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#adapter-then`</sub>

```rust {#adapter-then}
/// Where a run stopped.
#[derive(Clone, Debug, PartialEq)]
pub enum Then {
    /// Hear one answer among `on`, by the visibility rule.
    Wait { on: Vec<Ticket> },
    /// Find which of `on` have answers, without waiting. Journaled.
    Check { on: Vec<Ticket> },
    /// The slice ran out. Not an effect, and not a row.
    Exhausted,
    Finished(Datum),
    Faulted(Fault),
}
```

<a name="chunk-adapter-fault"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#adapter-fault`</sub>

```rust {#adapter-fault}
/// A program or adapter failure that ends the cog.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct Fault(pub String);
```

## Pure evaluation and frozen native adapters

A query or view projector needs no cog, no journal and no replay
(`machine-of-cogs` §2): it reduces an input `Datum` to an output `Datum`
through whichever `Adapter` the host carries (PLAN, WebAssembly, frozen
native Rust, or a future runtime), holding an empty capability table.
Any attempt to issue or wait on an effect is refused by name.

<a name="chunk-adapter-pure"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#adapter-pure`</sub>

```rust {#adapter-pure}
/// Evaluate a pure `program` on `adapter` with no capabilities and no cog
/// journal. Any effect issue, wait, check or budget exhaustion fails.
pub fn eval_pure<A: Adapter>(
    adapter: &mut A,
    program: &A::Program,
    input: &Datum,
    slice: &Units,
) -> Result<Datum, Fault> {
    let empty = Table::default();
    let mut instance = adapter.start(program, input, &empty, Ticket(0))?;
    let step = instance.run(Resume::Begin, slice);
    if !step.ops.is_empty() {
        return Err(Fault(format!(
            "pure evaluation on {} refused: program issued {} effect(s)",
            adapter.caps().name,
            step.ops.len()
        )));
    }
    match step.then {
        Then::Finished(value) => Ok(value),
        Then::Faulted(fault) => Err(fault),
        Then::Exhausted => Err(Fault(format!(
            "pure evaluation on {} exhausted budget slice",
            adapter.caps().name
        ))),
        Then::Wait { .. } | Then::Check { .. } => Err(Fault(format!(
            "pure evaluation on {} refused: program waited on an effect",
            adapter.caps().name
        ))),
    }
}

/// A compiled native Rust function wrapped as an [`Adapter`] program so a
/// frozen fast path shares the exact same contract as PLAN, WASM and any
/// future runtime.
#[derive(Clone)]
pub struct NativeProgram {
    name: String,
    eval: std::sync::Arc<dyn Fn(&Datum) -> Result<Datum, Fault> + Send + Sync>,
}

impl NativeProgram {
    pub fn new(
        name: impl Into<String>,
        eval: impl Fn(&Datum) -> Result<Datum, Fault> + Send + Sync + 'static,
    ) -> Self {
        Self { name: name.into(), eval: std::sync::Arc::new(eval) }
    }

    pub fn name(&self) -> &str {
        &self.name
    }
}

impl std::fmt::Debug for NativeProgram {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.debug_struct("NativeProgram").field("name", &self.name).finish()
    }
}

/// Runtime adapter executing frozen native [`NativeProgram`] functions.
#[derive(Clone, Copy, Debug, Default)]
pub struct NativeAdapter;

/// One running [`NativeProgram`] instance.
pub struct NativeInstance {
    eval: std::sync::Arc<dyn Fn(&Datum) -> Result<Datum, Fault> + Send + Sync>,
    input: Datum,
}

impl Adapter for NativeAdapter {
    type Program = NativeProgram;
    type Instance = NativeInstance;

    fn caps(&self) -> AdapterCaps {
        AdapterCaps {
            name: "native",
            units: &[],
            contains_crashes: false,
            snapshots: false,
        }
    }

    fn close(
        &mut self,
        named: &str,
        program: &Self::Program,
        input: &Datum,
        installs: &[Install],
    ) -> Result<ClosurePin, Fault> {
        let mut h = blake3::Hasher::new();
        h.update(b"native-closure-v1\0");
        h.update(named.as_bytes());
        h.update(b"\0");
        h.update(program.name.as_bytes());
        h.update(b"\0");
        h.update(&input.to_cbor());
        for install in installs {
            h.update(b"\0");
            h.update(&install.binding().to_cbor());
        }
        Ok(ClosurePin(format!("b3:{}", h.finalize().to_hex())))
    }

    fn start(
        &mut self,
        program: &Self::Program,
        input: &Datum,
        _table: &Table,
        _next: Ticket,
    ) -> Result<Self::Instance, Fault> {
        Ok(NativeInstance { eval: std::sync::Arc::clone(&program.eval), input: input.clone() })
    }
}

impl Instance for NativeInstance {
    fn run(&mut self, resume: Resume, _slice: &Units) -> Step {
        let then = match resume {
            Resume::Begin => match (self.eval)(&self.input) {
                Ok(value) => Then::Finished(value),
                Err(fault) => Then::Faulted(fault),
            },
            other => Then::Faulted(Fault(format!(
                "native pure instance received unexpected resume: {other:?}"
            ))),
        };
        Step { ops: Vec::new(), then, spent: Units::default(), reduce: None }
    }
}

#[cfg(test)]
mod pure_tests {
    use super::*;
    use crate::ids::InterfacePin;

    struct EffectfulAdapter;
    struct EffectfulInstance;

    impl Adapter for EffectfulAdapter {
        type Program = ();
        type Instance = EffectfulInstance;
        fn caps(&self) -> AdapterCaps {
            AdapterCaps { name: "test-effectful", units: &[], contains_crashes: true, snapshots: false }
        }
        fn close(&mut self, _: &str, _: &(), _: &Datum, _: &[Install]) -> Result<ClosurePin, Fault> {
            Ok(ClosurePin("b3:test".into()))
        }
        fn start(&mut self, _: &(), _: &Datum, _: &Table, _: Ticket) -> Result<EffectfulInstance, Fault> {
            Ok(EffectfulInstance)
        }
    }

    impl Instance for EffectfulInstance {
        fn run(&mut self, _: Resume, _: &Units) -> Step {
            Step {
                ops: vec![Op::Issue {
                    ticket: Ticket(0),
                    handle: Handle(0),
                    op: OpName("read".into()),
                    arg: Datum::Null,
                }],
                then: Then::Wait { on: vec![Ticket(0)] },
                spent: Units::default(),
                reduce: None,
            }
        }
    }

    #[test]
    fn eval_pure_runs_native_program_and_propagates_faults() {
        let mut adapter = NativeAdapter;
        let ok_prog = NativeProgram::new("echo", |input| Ok(input.clone()));
        let input = Datum::Text("hello".into());
        assert_eq!(eval_pure(&mut adapter, &ok_prog, &input, &Units::default()), Ok(input.clone()));

        let err_prog = NativeProgram::new("fail", |_| Err(Fault("boom".into())));
        assert_eq!(eval_pure(&mut adapter, &err_prog, &input, &Units::default()), Err(Fault("boom".into())));

        let pin_a = adapter.close("p", &ok_prog, &input, &[]).unwrap();
        let pin_b = adapter.close("p", &ok_prog, &input, &[]).unwrap();
        let pin_c = adapter.close("p", &err_prog, &input, &[]).unwrap();
        assert_eq!(pin_a, pin_b);
        assert_ne!(pin_a, pin_c);
        let _ = InterfacePin("unused".into());
    }

    #[test]
    fn eval_pure_refuses_effectful_program() {
        let mut adapter = EffectfulAdapter;
        let err = eval_pure(&mut adapter, &(), &Datum::Null, &Units::default()).unwrap_err();
        assert!(err.0.contains("refused: program issued"), "{}", err.0);
    }
}
```

<a name="chunk-adapter-module"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#adapter-module` · assembles [adapter-imports](#chunk-adapter-imports) · [adapter-caps](#chunk-adapter-caps) · [adapter-trait](#chunk-adapter-trait) · [adapter-instance](#chunk-adapter-instance) · [adapter-resume](#chunk-adapter-resume) · [adapter-answer](#chunk-adapter-answer) · [adapter-step](#chunk-adapter-step) · [adapter-op](#chunk-adapter-op) · [adapter-then](#chunk-adapter-then) · [adapter-fault](#chunk-adapter-fault) · [adapter-pure](#chunk-adapter-pure)</sub>

```rust {#adapter-module file="src/adapter.rs"}
<<adapter-imports>>

<<adapter-caps>>

<<adapter-trait>>

<<adapter-instance>>

<<adapter-resume>>

<<adapter-answer>>

<<adapter-step>>

<<adapter-op>>

<<adapter-then>>

<<adapter-fault>>

<<adapter-pure>>
```

## Handles

A cog reaches only the handlers it was handed (`core-and-edges`,
"Authority is what a cog is handed"). Each is installed before the run as
an interface, the declaration of each of its operations, the handler that
answers it, and the argument scopes the grant carries, which the machine
holds every request to before any handler.
The machine mints a capability for each and gives the cog the next index
into its table; the index is the handle, and it means nothing outside that
cog.

<a name="chunk-install-doc"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#install-doc`</sub>

```rust {#install-doc}
//! Installing: the step before a run that hands it its handlers. Each
//! install is a capability the machine minted and a handle in the cog's
//! table; running never installs.
use std::collections::BTreeMap;

pub use x0k_runtime_contract::shape::DeclaredShapes;
use x0k_runtime_contract::shape::{Compiled, Fingerprint, Pinner, ShapeFault, Shaped, Use, Verdict, RULES_VERSION};
use x0k_runtime_contract::{
    ArgumentPlaces, ArgumentScopes, Binding, Datum, Declaration, DurabilityClass, EffectCeiling, OperationId, Recovery, Withdrawal,
};

use crate::ids::{CapabilityId, Handle, InterfacePin, OpName, Position};
use crate::row::Refused;
```

What answers an interface is a native edge, named by the artifact binding
it was admitted under. The binding is provenance: the effect's tag names
the interface, never the handler.

<a name="chunk-install-handler"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#install-handler`</sub>

```rust {#install-handler}
/// What answers an interface. A program cannot tell which.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum HandlerRef {
    /// A native edge, by the artifact binding it was admitted under.
    Edge(Binding),
    /// One of the machine's own handlers.
    Machine(MachineHandler),
}
```

Some handlers the machine installs itself (`machine-of-cogs` §7): a clock, a
wake, ingress, journal reads, egress, and a loader that resolves a pin to
the bytes of its seed, so code crosses between cogs as a reference to its
pin and becomes a value in the receiving cog's own evaluator (the PLAN
adapter turns the bytes into the value and checks they are the pin's). They are installed like any
other, so a cog reaches one only through a handle it was handed, and
their operations carry declarations like any other. Only the clock the
machine answers itself, from the time the event that issued the read
arrived with, since it reads no clock of its own. The rest the embedder
carries out; a message on an ingress channel and a wake are answered by
an `input` arrival, so recovery listens again for them rather than asking
again, because their senders send again.

<a name="chunk-install-machine-handler"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#install-machine-handler`</sub>

```rust {#install-machine-handler}
/// The handlers the machine installs itself. The clock it answers inline,
/// from the time the event that issued the read arrived with; the rest the
/// embedder carries out, answering as for any handler, except that an
/// arrival or a wake is answered by an `input` row (`Event::Arrived`).
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum MachineHandler {
    /// `now`: the time.
    Clock,
    /// `at t`: answered once the time reaches `t`.
    Wake,
    /// `receive`: the next message on `channel`, acknowledged to its sender
    /// once its row is durable.
    Ingress { channel: String },
    /// `read exec`: another execution's rows, recorded as a reference.
    JournalRead,
    /// `load pin`: the seed bytes of the value `pin`, a `plan-seed`
    /// reference, names. The pin is content: loading it again gives the
    /// same bytes.
    Load,
    /// `send value`: `value` out on `channel`, once its row is durable.
    Egress { channel: String },
    /// `spawn {program, input, handles, parent, detach}`: a child cog,
    /// answered at once with a handle to it.
    Spawn,
    /// One cog, bound into the handle: `call arg` sends a request it
    /// serves, answered by its reply, and `join` is answered when it ends,
    /// with how. A handle is the only way to reach another cog: a cog
    /// knowing an execution's id holds nothing by it.
    Cog { cog_id: String },
    /// `next`: the next request a caller sends, `{from, arg}`, as an
    /// arrival; `reply {to, value}`: the answer to request `to`.
    Serve,
}

impl MachineHandler {
    /// What the handler is called in rows, and its operations.
    pub fn kind(&self) -> (&'static str, &'static [&'static str]) {
        match self {
            MachineHandler::Clock => ("clock", &["now"]),
            MachineHandler::Wake => ("wake", &["at"]),
            MachineHandler::Ingress { .. } => ("ingress", &["receive"]),
            MachineHandler::JournalRead => ("journal", &["read"]),
            MachineHandler::Load => ("load", &["load"]),
            MachineHandler::Egress { .. } => ("egress", &["send"]),
            MachineHandler::Spawn => ("spawn", &["spawn"]),
            MachineHandler::Cog { .. } => ("cog", &["call", "join"]),
            MachineHandler::Serve => ("serve", &["next", "reply"]),
        }
    }

    /// Whether recovery performs it again under its attempt rather than
    /// asking again: an arrival's sender resends, and a spawn, a call and a
    /// reply name what they reach by identity, so doing one again reaches
    /// the same thing.
    pub fn arrives(&self) -> bool {
        matches!(self, MachineHandler::Wake | MachineHandler::Ingress { .. } | MachineHandler::Spawn
            | MachineHandler::Cog { .. } | MachineHandler::Serve)
    }

    /// The install a program names `name`. Every operation is an
    /// observation of the world but egress, which changes it, waits for
    /// durability, and is probed by the effect's name; and a spawn, which
    /// writes only the child's journal, at an id its replay derives again.
    pub fn install(self, name: &str) -> Install {
        let (kind, ops) = self.kind();
        let declared = match self {
            MachineHandler::Egress { .. } => Declaration::new(EffectCeiling::NonIdempotent,
                Recovery::Consequential { probe: true }, DurabilityClass::WorldChanging),
            MachineHandler::Spawn | MachineHandler::Cog { .. } | MachineHandler::Serve =>
                Declaration::new(EffectCeiling::IdempotentWrite, Recovery::Observation, DurabilityClass::WriteLocal),
            _ => Declaration::new(EffectCeiling::ReadOnly, Recovery::Observation, DurabilityClass::ReadLocal),
        }.expect("the machine's declarations are consistent");
        Install {
            interface: InterfacePin(format!("x0k:machine/{kind}")),
            name: name.to_string(),
            ops: ops.iter().map(|op| (OpName(op.to_string()), declared)).collect(),
            handler: HandlerRef::Machine(self),
            scopes: ArgumentScopes::default(),
            shapes: BTreeMap::new(),
        }
    }

    /// What withdrawing one of its requests means. The machine's own
    /// handlers say it here rather than in their declarations, so every
    /// install a cog has already recorded spells, and so pins, as before.
    /// A call to another cog may still be served, a spawned child may
    /// already have acted, and an egress may already have gone; anything
    /// else changes nothing when withdrawn.
    pub fn withdrawal(&self) -> Withdrawal {
        match self {
            MachineHandler::Cog { .. } | MachineHandler::Spawn | MachineHandler::Egress { .. } => Withdrawal::BestEffort,
            _ => Withdrawal::Cancelled,
        }
    }
}

/// Where the seeds a load reads are kept, by pin: a load's row names the
/// pin, so whatever reads a journal back reads the seeds from here.
pub trait SeedSource {
    /// The seed `pin` names, or none when none is kept under it.
    fn seed(&self, pin: &str) -> Option<Vec<u8>>;
}

/// Seeds held in memory, as the simulated world holds them.
impl SeedSource for BTreeMap<String, Vec<u8>> {
    fn seed(&self, pin: &str) -> Option<Vec<u8>> {
        self.get(pin).cloned()
    }
}

/// Every seed the loads in `rows` gave, by the pin each load named: the
/// seed its row recorded, or, where the row recorded only the pin, the
/// seed `held` keeps under it. What a reader of a journal hands the loader
/// of a later process.
pub fn seeds_loaded(rows: &[x0k_journal::Recorded<crate::row::Row>], held: &dyn SeedSource) -> BTreeMap<String, Vec<u8>> {
    use crate::row::{AttemptResult, Body, EffBody, ResultBody};
    use x0k_runtime_contract::Reference;
    let (mut loads, mut seeds) = (BTreeMap::new(), BTreeMap::new());
    for recorded in rows {
        match &recorded.row.body {
            Body::Eff(EffBody { tag, arg: Datum::Reference(Reference::Value { identity, .. }), .. }) if tag.op.0 == "load" => {
                loads.insert(recorded.position, identity.clone());
            }
            Body::EffResult(ResultBody { answers, outcome: AttemptResult::Returned(Datum::Bytes(seed)), .. }) => {
                if let Some(pin) = loads.get(answers) {
                    seeds.insert(pin.clone(), seed.clone());
                }
            }
            Body::EffResult(ResultBody {
                answers, outcome: AttemptResult::Returned(Datum::Reference(Reference::Value { identity, .. })), ..
            }) if loads.get(answers) == Some(identity) => {
                if let Some(seed) = held.seed(identity) {
                    seeds.insert(identity.clone(), seed);
                }
            }
            _ => {}
        }
    }
    seeds
}
```

<a name="chunk-install-install"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#install-install`</sub>

```rust {#install-install}
/// One install, as an assembly or a launcher names it.
#[derive(Clone, Debug, PartialEq)]
pub struct Install {
    pub interface: InterfacePin,
    /// The interface's name as a program declares it (a Gallowglass `eff`
    /// block's name). A scripted program binds its calls by it; the PLAN
    /// adapter binds by `interface`.
    pub name: String,
    pub ops: BTreeMap<OpName, Declaration>,
    pub handler: HandlerRef,
    /// The grant's argument scopes, carried by the capability. The machine
    /// holds every request to them at its boundary, before any handler.
    pub scopes: ArgumentScopes,
    /// The shapes an operation's argument and answer are held to, where
    /// the interface states them.
    pub shapes: BTreeMap<OpName, OpShape>,
}
```

An interface may state the shape of an operation's argument and of its
answer, each spelled in the shape language
(`x0k:implementation/platform/value-shapes`). The machine holds values to
them at the boundary, whatever the adapter, because only some adapters type
their interfaces and a handler's answer is not the program's to trust. A
spelling that is no shape (the metaschema is closed, so a feature it does
not know is one) is refused at admission, as is an install with no
operations or a name another install holds: a program binds its calls by
name.

An argument's shape is compiled for `Use::Argument` and an answer's for
`Use::Answer`, so a struct that leaves its openness unsaid is closed where
a program sends it and open where a handler answers. Each is compiled once,
when the handle is minted, and a value is checked as the `Datum` it is: one
walk over the compiled table, which never changes the value and builds the
place's name only when the value misfits.

A shape reaches an install from two sides
(`x0k:architecture/value-shapes` §4). `arg` and `answer` are the program's:
what it expects to send and to hear, its contract, spelled into the cog's
identity with the rest of the install. `declared` is the handler's: what
the edge that answers says it takes and gives (`Dispatcher::shape_of`). It
is evidence recorded beside the install, and a cog's id does not hash it,
so an edge that starts declaring a shape, or widens one, moves no cog's id.
The machine holds a crossing value to each shape that is stated. Recovery
installs from the row, so a replay checks against the shape that stood when
the cog was admitted, whatever the edge declares by then.

Where an operation has both sides, admission resolves them once
(`Verdict::resolve`): the argument as the program writes it against what
the handler reads, the answer as the handler writes it against what the
program reads. A pair that is Disjoint refuses the install by name, since no
call could cross. Otherwise the verdict and the rules version it was
reached under are recorded beside the install with the declared shapes,
outside the cog's identity. A value at a place a Partial verdict names is
refused when it crosses, by the check below. Recovery installs from the row
and reads the verdict there; it never resolves again, so a journal does not
depend on the rules of the machine that replays it.

An edge that writes its answers from a Rust type declares that type's
spelling too (`DeclaredShapes::typed`). Where the machine has a pinner,
admission resolves that spelling against each reader of the answer and
records the **derivation** beside the verdicts: the artifact the edge was
admitted under, the type's fingerprint, and a verdict against each reader.
An answer is then not walked when it carries the same spelling
(`EffectResult::typed`), its edge is that artifact, the rules are these,
and every verdict is Total (`x0k:architecture/value-shapes` §2). The skip
is per answer: an answer the same edge writes raw carries no spelling and is
walked. An answer from another artifact is walked until a derivation is
recorded for it. What decides the skip is never written: the `result` row
records the answer as it was heard.

**What must hold.** An install's cog id is the same with a declared shape
as without one, and the same whatever its verdict; a recorded verdict is
read back, never recomputed; admitting one spec twice records one verdict;
 and a value that misfits a declared shape is refused at
the same issue in every run of that journal. An answer goes unwalked only
when it carries the type its install's derivation names, from that
derivation's artifact, under the rules it was reached under, with every
verdict Total.

**What must hold (a cost bound).** A check translates nothing: one argument
check at the boundary costs less than translating that argument to JSON
does, which is what a check through a JSON Schema pays before it looks at
anything.

<a name="chunk-install-shape"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#install-shape`</sub>

```rust {#install-shape}
/// The shapes an operation's argument and its answer are held to, each as
/// its spelling, and where in its argument each argument a grant may bound
/// lies. The machine checks every stated shape at the boundary, whatever
/// the adapter: a value a program sends and an answer a handler gives
/// cross only in shape.
#[derive(Clone, Debug, Default, PartialEq)]
pub struct OpShape {
    /// What the program expects to send, part of its contract.
    pub arg: Option<Datum>,
    /// What the program expects to hear, likewise.
    pub answer: Option<Datum>,
    /// As the edge declares them (`Dispatcher::argument_places`).
    pub places: ArgumentPlaces,
    /// What the handler declares it takes and gives: evidence beside the
    /// install, outside the cog's identity.
    pub declared: DeclaredShapes,
    /// What resolving the two sides came to when the cog was admitted:
    /// evidence, likewise. `None` where either side states no shape.
    pub resolved: Option<Resolved>,
}

/// What resolving an operation's two sides came to, and the rules it was
/// reached under. A side is `None` where the program or the handler states
/// no shape for it.
#[derive(Clone, Debug, PartialEq)]
pub struct Resolved {
    pub rules: u32,
    pub arg: Option<Verdict>,
    pub answer: Option<Verdict>,
    /// The handler's answer type against each reader of the answer, where
    /// the handler writes its answers from a type.
    pub derived: Option<Derivation>,
}

/// What the type a handler writes its answers from came to against each
/// reader of them: the artifact it was admitted under, the type's
/// fingerprint, and its verdict against the handler's declared answer and
/// then the program's, each that is stated.
#[derive(Clone, Debug, PartialEq)]
pub struct Derivation {
    pub artifact: String,
    pub fingerprint: Fingerprint,
    pub against: Vec<Verdict>,
}

impl OpShape {
    /// Each shape stated for this operation: what it is a shape of, its
    /// spelling and the use it is compiled for.
    fn stated(&self) -> impl Iterator<Item = (&'static str, &Datum, Use)> {
        [
            ("argument", &self.arg, Use::Argument),
            ("answer", &self.answer, Use::Answer),
            ("declared argument", &self.declared.arg, Use::Argument),
            ("declared answer", &self.declared.answer, Use::Answer),
        ].into_iter().filter_map(|(what, spelling, use_)| Some((what, spelling.as_ref()?, use_)))
    }
}

/// What the answer type `shape`'s handler, admitted as `artifact`,
/// declares comes to against each reader of the answer; `None` where it
/// declares none, the type spells no shape, or `pinner` cannot pin it.
fn derivation_of(shape: &OpShape, artifact: &str, pinner: &dyn Pinner) -> Option<Derivation> {
    let derived = compiled(shape.declared.derived_answer.as_ref()?, Use::Answer).ok()?;
    let fingerprint = derived.fingerprint(pinner).ok()?;
    let against = [&shape.declared.answer, &shape.answer].into_iter().flatten()
        .map(|reader| compiled(reader, Use::Answer).map_or_else(
            |fault| Verdict::Disjoint(format!("$: the reader spells no shape: {fault}")),
            |reader| Verdict::resolve(&derived, &reader)))
        .collect();
    Some(Derivation { artifact: artifact.to_string(), fingerprint, against })
}

/// `spelling` compiled for `use_`, or why it spells no shape.
fn compiled(spelling: &Datum, use_: Use) -> Result<Compiled, ShapeFault> {
    Shaped::read(spelling)?.compile(use_)
}

/// What `writer` resolves to against `reader`, both read for `use_`;
/// `None` where either is not stated or spells no shape.
fn verdict_of(writer: &Option<Datum>, reader: &Option<Datum>, use_: Use) -> Option<Verdict> {
    let (writer, reader) = (compiled(writer.as_ref()?, use_).ok()?, compiled(reader.as_ref()?, use_).ok()?);
    Some(Verdict::resolve(&writer, &reader))
}

impl Install {
    /// Resolve each operation's two sides and record what they came to,
    /// and, with a `pinner`, what an edge's answer type came to against
    /// the answer's readers; `Some` with why, where one side is Disjoint
    /// and the install cannot be held. Admission calls it once; a replay
    /// reads what it recorded.
    pub fn resolve(&mut self, pinner: Option<&dyn Pinner>) -> Option<String> {
        let artifact = match &self.handler {
            HandlerRef::Edge(binding) => Some(binding.artifact.clone()),
            HandlerRef::Machine(_) => None,
        };
        for (op, shape) in &mut self.shapes {
            let arg = verdict_of(&shape.arg, &shape.declared.arg, Use::Argument);
            let answer = verdict_of(&shape.declared.answer, &shape.answer, Use::Answer);
            for (what, verdict) in [("argument", &arg), ("answer", &answer)] {
                if let Some(Verdict::Disjoint(place)) = verdict {
                    return Some(format!("{}'s {what} cannot cross: the program's shape and its handler's are disjoint at {place}", op.0));
                }
            }
            let derived = artifact.as_deref().zip(pinner).and_then(|(artifact, pinner)| derivation_of(shape, artifact, pinner));
            shape.resolved = (arg.is_some() || answer.is_some() || derived.is_some())
                .then_some(Resolved { rules: RULES_VERSION, arg, answer, derived });
        }
        None
    }

    /// Each operation whose two sides `self` recorded spelled as `admitted`
    /// spells them, and whose recorded resolution differs from the one
    /// `admitted` came to: the operation, then the recorded resolution and
    /// the admitted one. The same spellings under the same rules resolve
    /// the same, so any difference is a verdict or a rules version moving.
    pub fn verdicts_changed(&self, admitted: &Install) -> Vec<(OpName, Option<Resolved>, Option<Resolved>)> {
        self.shapes.iter().filter_map(|(op, recorded)| {
            let now = admitted.shapes.get(op)?;
            let spelled = (&recorded.arg, &recorded.answer, &recorded.declared) == (&now.arg, &now.answer, &now.declared);
            (spelled && recorded.resolved != now.resolved).then(|| (op.clone(), recorded.resolved.clone(), now.resolved.clone()))
        }).collect()
    }
}
```

Authority is checked at the same boundary. A grant may bound an argument
of an operation to scopes (`x0k:implementation/platform/runtime-contract`,
"argument scopes"); the install carries them, and the machine holds each
request to them before any handler is asked, whether that handler is a
live edge, a test double or a tape. A tape answers with what a recording
heard; if it held the scopes itself, a re-run under a narrower grant would
hear recorded data its grant may not read. The check is the contract's own
(`ArgumentPlaces::bounded`, then `ArgumentScopes::outside`), and an
install's shapes carry, per operation, the places its edge declares each
bounded argument lies (a settle's `entry.stream`, a process call's
declared id), so a scope refuses a request alike here and under a host's
admission. An argument no place is declared for is the text field of
that name in the effect's argument map; a place that gives nothing, or a
field missing or not text, gives no value, and a scope refuses an
argument given none. A handler that also holds its scopes keeps doing
so, as defence in depth.

<a name="chunk-install-scope"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#install-scope`</sub>

```rust {#install-scope}
impl Install {
    /// Why the grant's argument scopes refuse `arg` given to `op`, as the
    /// machine records it; `None` when every scope admits it.
    pub fn outside_scope(&self, op: &OpName, arg: &Datum) -> Option<Refused> {
        if self.scopes.is_empty() {
            return None;
        }
        let refused = |argument: String, value: Option<String>| {
            Refused::OutsideArgumentScope { op: op.0.clone(), argument, value }
        };
        let Ok(operation) = OperationId::new(&self.interface.0, &op.0) else {
            // `unfit` keeps such an install out of every table; were one
            // to reach it, nothing it bounds passes unchecked.
            let argument = self.scopes.0.values().flat_map(|arguments| arguments.keys()).next().cloned();
            return Some(refused(argument.unwrap_or_default(), None));
        };
        let (bounded, optional) = match self.shapes.get(op) {
            Some(shape) => (shape.places.bounded(arg), shape.places.optional()),
            None => (ArgumentPlaces::default().bounded(arg), Vec::new()),
        };
        self.scopes.outside(&operation.command(), &bounded, &optional).map(|(argument, value)| refused(argument, value))
    }
}
```

<a name="chunk-install-check"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#install-check`</sub>

```rust {#install-check}
impl Install {
    /// Why this install cannot be held: no operations, a shape for an
    /// operation it does not declare, a shape the machine cannot check
    /// whole, or argument scopes on an interface whose operations no
    /// operation id names. A shape or a scope it could not check would let
    /// values past unchecked.
    pub fn unfit(&self) -> Option<String> {
        if self.ops.is_empty() {
            return Some("it declares no operations".into());
        }
        if !self.scopes.is_empty() {
            if let Some(op) = self.ops.keys().find(|op| OperationId::new(&self.interface.0, &op.0).is_err()) {
                return Some(format!("its scopes bound {}, which names no operation id", op.0));
            }
        }
        for (op, shape) in &self.shapes {
            if !self.ops.contains_key(op) {
                return Some(format!("it shapes {}, which it does not declare", op.0));
            }
            for (what, spelling, use_) in shape.stated() {
                if let Err(fault) = compiled(spelling, use_) {
                    return Some(format!("its shape for {}'s {what}: {fault}", op.0));
                }
            }
        }
        None
    }
}
```

A closed procedure binds each install as a value (`core-and-edges` §5).
An edge's binding is a descriptor: the interface's pin, the edge, and the
route, which is the name the program's calls reach it by. A machine
handler's names the handler and what it is bound to. The grant's scopes and
the admission are not in it: a grant decides whether a cog may run, never
what it produces.

<a name="chunk-install-binding"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#install-binding`</sub>

```rust {#install-binding}
impl Install {
    /// The value a closed procedure binds this install as.
    pub fn binding(&self) -> Datum {
        let text = |value: &str| Datum::Text(value.to_string());
        let mut fields = BTreeMap::from([
            ("interface".to_string(), text(&self.interface.0)),
            ("route".to_string(), text(&self.name)),
        ]);
        match &self.handler {
            HandlerRef::Edge(binding) => {
                fields.insert("edge".into(), text(&binding.artifact));
            }
            HandlerRef::Machine(handler) => {
                fields.insert("machine".into(), text(handler.kind().0));
                match handler {
                    MachineHandler::Ingress { channel } | MachineHandler::Egress { channel } => {
                        fields.insert("channel".into(), text(channel));
                    }
                    MachineHandler::Cog { cog_id } => {
                        fields.insert("cog".into(), text(cog_id));
                    }
                    _ => {}
                }
            }
        }
        Datum::Map(fields)
    }
}
```

<a name="chunk-install-table"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#install-table`</sub>

```rust {#install-table}
/// A cog's table of installed handlers; a handle is an index into it.
#[derive(Clone, Debug, Default, PartialEq)]
pub struct Table {
    entries: Vec<Installed>,
}

#[derive(Clone, Debug, PartialEq)]
pub struct Installed {
    pub install: Install,
    pub capability: CapabilityId,
    /// The row that recorded the capability's revocation, once it is
    /// revoked: an issue after it is refused.
    pub revoked: Option<Position>,
    /// Each operation's shapes, compiled once when the handle was minted.
    shapes: BTreeMap<OpName, HeldShape>,
}

/// An operation's shapes, each compiled once for its use: the program's,
/// then the handler's, where each is stated.
#[derive(Clone, Debug, PartialEq)]
struct HeldShape {
    arg: Vec<Checker>,
    answer: Vec<Checker>,
}

/// A shape compiled, or a spelling that is none. Admission refuses an
/// install whose shape cannot be checked whole, and says why.
#[derive(Clone, Debug, PartialEq)]
enum Checker {
    Compiled(Compiled),
    Unreadable,
}

impl HeldShape {
    fn of(shape: &OpShape) -> HeldShape {
        let held = |of: Use| shape.stated().filter(|(_, _, use_)| *use_ == of)
            .map(|(_, spelling, use_)| compiled(spelling, use_).map_or(Checker::Unreadable, Checker::Compiled))
            .collect();
        HeldShape { arg: held(Use::Argument), answer: held(Use::Answer) }
    }
}

/// Where `value` first fails one of `checkers`, named `what`; `None` when
/// it fits them all or no shape is stated. A spelling that is no shape lets
/// nothing past.
fn misfit_of(checkers: &[Checker], value: &Datum, what: &str) -> Option<String> {
    checkers.iter().find_map(|checker| match checker {
        Checker::Compiled(compiled) => compiled.check(value).err().map(|misfit| format!("{what}: {misfit}")),
        Checker::Unreadable => Some(format!("{what}'s shape cannot be checked whole")),
    })
}

impl Installed {
    /// Whether `value`, given to `op` (`argument`) or answered for it,
    /// fits the shape of the side that writes it and misfits the side that
    /// reads it, although the install recorded that side as Total. Only an
    /// unsound verdict, or one reached under other rules, lets that happen.
    pub fn refused_where_total(&self, op: &OpName, value: &Datum, argument: bool) -> bool {
        let (Some(held), Some(shape)) = (self.shapes.get(op), self.install.shapes.get(op)) else { return false };
        let resolved = shape.resolved.as_ref();
        let (verdict, checkers) = match argument {
            true => (resolved.and_then(|resolved| resolved.arg.as_ref()), &held.arg),
            false => (resolved.and_then(|resolved| resolved.answer.as_ref()), &held.answer),
        };
        let [program, handler] = checkers.as_slice() else { return false };
        let (writer, reader) = if argument { (program, handler) } else { (handler, program) };
        verdict == Some(&Verdict::Total)
            && misfit_of(std::slice::from_ref(writer), value, "").is_none()
            && misfit_of(std::slice::from_ref(reader), value, "").is_some()
    }

    /// Where `arg`, given to `op`, fails the operation's argument shape.
    pub fn misfit_argument(&self, op: &OpName, arg: &Datum) -> Option<String> {
        misfit_of(self.shapes.get(op).map_or(&[], |shape| &shape.arg), arg, "the argument")
    }

    /// Where `answer`, given for `op`, fails the operation's answer shape.
    pub fn misfit_answer(&self, op: &OpName, answer: &Datum) -> Option<String> {
        misfit_of(self.shapes.get(op).map_or(&[], |shape| &shape.answer), answer, "the answer")
    }

    /// Whether an answer for `op` that the artifact `by` wrote from the
    /// type spelled `typed` needs no walk: the type is the one the install
    /// recorded a derivation of for that artifact, under these rules, and
    /// it resolved Total against every reader of the answer. An answer
    /// written raw carries no type and is walked, whatever its handler
    /// declared.
    pub fn answer_vouched(&self, op: &OpName, typed: Option<&Datum>, by: Option<&Binding>) -> bool {
        let (Some(typed), Some(by), Some(shape)) = (typed, by, self.install.shapes.get(op)) else { return false };
        let Some(resolved) = shape.resolved.as_ref().filter(|resolved| resolved.rules == RULES_VERSION) else { return false };
        resolved.derived.as_ref().is_some_and(|derived| derived.artifact == by.artifact
            && shape.declared.derived_answer.as_ref() == Some(typed)
            && !derived.against.is_empty() && derived.against.iter().all(|verdict| *verdict == Verdict::Total))
    }
}
```

A capability can be revoked. The table records the row that revoked it,
so a replay decides each issue by what stood at its own position.

<a name="chunk-install-mint"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#install-mint`</sub>

```rust {#install-mint}
impl Table {
    /// Mint the next handle, for `install`.
    pub fn mint(&mut self, install: Install, capability: CapabilityId) -> Handle {
        let shapes = install.shapes.iter().map(|(op, shape)| (op.clone(), HeldShape::of(shape))).collect();
        self.entries.push(Installed { install, capability, revoked: None, shapes });
        Handle(self.entries.len() as u32 - 1)
    }

    /// What `handle` resolves to, when the machine minted it here.
    pub fn resolve(&self, handle: Handle) -> Option<&Installed> {
        self.entries.get(handle.0 as usize)
    }

    /// Record `handle`'s capability revoked at `at`; `false` when it was not
    /// minted here or is already revoked.
    pub fn revoke(&mut self, handle: Handle, at: Position) -> bool {
        match self.entries.get_mut(handle.0 as usize) {
            Some(entry) if entry.revoked.is_none() => {
                entry.revoked = Some(at);
                true
            }
            _ => false,
        }
    }

    /// Every revoked handle, and the row that revoked it.
    pub fn revocations(&self) -> impl Iterator<Item = (Handle, Position)> + '_ {
        self.entries.iter().enumerate()
            .filter_map(|(index, entry)| entry.revoked.map(|at| (Handle(index as u32), at)))
    }

    /// Every handle and its install, in handle order.
    pub fn view(&self) -> impl Iterator<Item = (Handle, &Install)> {
        self.entries.iter().enumerate().map(|(index, entry)| (Handle(index as u32), &entry.install))
    }
}
```

<a name="chunk-install-module"></a><sub>[`src/install.rs`](../../crates/x0k-runtime/src/install.rs) · `#install-module` · assembles [install-doc](#chunk-install-doc) · [install-handler](#chunk-install-handler) · [install-machine-handler](#chunk-install-machine-handler) · [install-install](#chunk-install-install) · [install-shape](#chunk-install-shape) · [install-scope](#chunk-install-scope) · [install-check](#chunk-install-check) · [install-binding](#chunk-install-binding) · [install-table](#chunk-install-table) · [install-mint](#chunk-install-mint)</sub>

```rust {#install-module file="src/install.rs"}
<<install-doc>>

<<install-handler>>

<<install-machine-handler>>

<<install-install>>

<<install-shape>>

<<install-scope>>

<<install-check>>

<<install-binding>>

<<install-table>>

<<install-mint>>
```

## Budgets

A budget is counted in its adapter's units, which never convert: a PLAN
step and a WebAssembly fuel unit measure different things. A slice is what
one run may spend before the adapter stops it; slicing is how one event
loop shares itself among many cogs, and it is never journaled, because
where a run was cut is not part of what it did. The bound on outstanding
effects is part of the budget too, and an issue past it is answered with a
refusal. A total bounds what the cog spends in all: no run is sliced past
what the total leaves, and the run that spends the last of a unit ends the
cog `Exhausted`, naming the unit.

A total may also bound what the cog's effects cost: money, tokens, wall
time, whatever dimensions its edges report. An edge says what an answer
cost beside it, under `cost`, as a map from each dimension to a whole
amount in that dimension's smallest unit. The machine charges the cog
when it records the answer, so the journal holds each effect's cost, and
a fold of the journal charges the same. The answer that reaches a total
ends the cog `Exhausted`, naming the dimension, and the cog never hears
it. A cost is charged only when its answer is recorded: an attempt a
crash left unanswered and asked again was charged once, for the answer
that was written.

A spawn may name a budget for its child. The child's total is carved from
the parent's: in each dimension the parent bounds, the lesser of what the
spawn names and what the parent has left. The total is recorded beside the
spawn's answer, so a crash adopts the child under the same one. The handed
part is not yet taken out of what the parent has left, so a parent and its
children spending at once can together pass the parent's total (intent
`9a7c00da`).

<a name="chunk-budget-doc"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#budget-doc`</sub>

```rust {#budget-doc}
//! Budgets, in each adapter's own units, never converted.
use std::collections::BTreeMap;

use x0k_runtime_contract::Datum;
```

<a name="chunk-budget-units"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#budget-units`</sub>

```rust {#budget-units}
/// Amounts by unit name, as an adapter declares its units
/// (`plan.steps`, `plan.bytes`).
#[derive(Clone, Debug, Default, PartialEq, Eq)]
pub struct Units(pub BTreeMap<String, u64>);

impl Units {
    /// `self` with `more` added, unit by unit.
    pub fn plus(&self, more: &Units) -> Units {
        let mut sum = self.0.clone();
        for (unit, amount) in &more.0 {
            let held = sum.entry(unit.clone()).or_insert(0);
            *held = held.saturating_add(*amount);
        }
        Units(sum)
    }

    /// `self`, a run's allowance, cut so the run spends no unit of `upto`
    /// past it, having spent `spent`. A unit `upto` does not name is left
    /// as it is.
    pub fn cut_to(&mut self, upto: &Units, spent: &Units) {
        for (unit, upto) in &upto.0 {
            let left = upto.saturating_sub(spent.0.get(unit).copied().unwrap_or(0));
            let bound = self.0.entry(unit.clone()).or_insert(left);
            *bound = (*bound).min(left);
        }
    }
}
```

<a name="chunk-budget-budget"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#budget-budget`</sub>

```rust {#budget-budget}
/// What bounds one cog.
#[derive(Clone, Debug, Default, PartialEq, Eq)]
pub struct Budget {
    /// What one run may spend before the instance stops with
    /// `Then::Exhausted`. Not journaled: where a run is sliced is never
    /// part of what it did.
    pub slice: Units,
    /// What the cog may spend in all. A run is never sliced past it, and the
    /// run that spends the last of a unit ends the cog
    /// `Ended::Exhausted(unit)`; `None` bounds nothing.
    pub total: Option<Units>,
    /// How many effects may be outstanding at once; `None` bounds nothing.
    /// An issue past it is answered `Refused::OverOutstanding`.
    pub outstanding: Option<u32>,
}
```

Cutting each slice to what the total leaves is what makes the end land in
the same place however a run is sliced: the adapter stops exactly where
the total runs out, never past it, so a replayed run, cut differently,
ends at the same step with the same rows behind it. Spent units are not
journaled; replay recounts them.

<a name="chunk-budget-next-slice"></a><sub>[`src/adapter.rs`](../../crates/x0k-runtime/src/adapter.rs) · `#budget-next-slice`</sub>

```rust {#budget-next-slice}
impl Budget {
    /// What the next run may spend, having spent `spent`: the slice, cut to
    /// what the total leaves. A unit neither names is unbounded.
    pub fn next_slice(&self, spent: &Units) -> Units {
        let mut slice = self.slice.clone();
        if let Some(total) = &self.total {
            slice.cut_to(total, spent);
        }
        slice
    }

    /// The first unit whose total `spent` has reached.
    pub fn spent_unit(&self, spent: &Units) -> Option<String> {
        self.total.iter().flat_map(|total| &total.0)
            .find(|(unit, total)| spent.0.get(*unit).copied().unwrap_or(0) >= **total)
            .map(|(unit, _)| unit.clone())
    }

    /// A child's budget, carved from this one having spent `spent`: in
    /// each dimension this one bounds, the lesser of what the spawn
    /// `asked` and what is left; in one only the spawn names, what it
    /// asked. The slice and the bound on outstanding effects are this
    /// one's.
    pub fn carved(&self, spent: &Units, asked: &Units) -> Budget {
        let mut total = asked.clone();
        if let Some(own) = &self.total {
            total.cut_to(own, spent);
        }
        Budget { total: (self.total.is_some() || !asked.0.is_empty()).then_some(total), ..self.clone() }
    }
}

/// Amounts by dimension, spelled as a map from each name to a whole
/// number. An amount that is not a whole number is no amount.
pub fn units_of(spelled: &Datum) -> Units {
    let Datum::Map(amounts) = spelled else { return Units::default() };
    Units(amounts.iter().filter_map(|(unit, amount)| match amount {
        Datum::Integer(amount) => amount.to_u64().map(|amount| (unit.clone(), amount)),
        _ => None,
    }).collect())
}

/// `units` spelled as a map from each name to its amount.
pub fn spelled(units: &Units) -> Datum {
    Datum::Map(units.0.iter().map(|(unit, amount)| (unit.clone(), Datum::Integer((*amount).into()))).collect())
}

/// The amounts an answer's handler recorded beside it under `field`:
/// `cost`, what the answer cost, or `budget`, what a spawn handed its
/// child. An answer that records none holds none.
pub fn recorded_units(recorded: Option<&Datum>, field: &str) -> Units {
    match recorded {
        Some(Datum::Map(fields)) => fields.get(field).map(units_of).unwrap_or_default(),
        _ => Units::default(),
    }
}
```

<a name="chunk-budget-module"></a><sub>[`src/budget.rs`](../../crates/x0k-runtime/src/budget.rs) · `#budget-module` · assembles [budget-doc](#chunk-budget-doc) · [budget-units](#chunk-budget-units) · [budget-budget](#chunk-budget-budget) · [budget-next-slice](#chunk-budget-next-slice)</sub>

```rust {#budget-module file="src/budget.rs"}
<<budget-doc>>

<<budget-units>>

<<budget-budget>>

<<budget-next-slice>>
```

The slice size never shows in a journal: the PLAN adapter's suite runs one
program uncut, in slices of a thousand steps and in slices of fifty, and
the three journals hold the same rows
(`x0k:implementation/platform/runtime-plan`). The script adapter's suite
makes the same claim for slices of ten, a thousand and unbounded steps, and
ends a cog on its total under a crash at every boundary
(`x0k:implementation/platform/runtime-conformance`).
