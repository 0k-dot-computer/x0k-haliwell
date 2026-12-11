# The machine of cogs

```turtle folio:document
implementation:platform\/runtime a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "x0k-runtime: the machine every running part of x0k shares. A cog performs effects through handles the machine minted; each effect it issues joins its outstanding set and a withdrawal takes one out; answers are written to its journal as they land, and a wait hears the earliest written answer among the effects it names, so what a cog heard is a fold of its journal and a replay hears the same; a check that does not wait is an input row. The machine is a sans-IO state machine: events in with a clock reading, commands out, no thread, clock or file, so it builds for wasm32-unknown-unknown and an embedder drives it from any event loop." ;
    x0k:concerns "shared-runtime", "machine", "cogs", "effects", "journal", "wasm" ;
    x0k:cites implementation:platform\/runtime-recovery,
        implementation:platform\/runtime-tape,
        implementation:platform\/runtime-first-of,
        implementation:platform\/runtime-adapters,
        implementation:platform\/runtime-rows,
        implementation:platform\/runtime-conformance,
        implementation:platform\/runtime-plan,
        implementation:platform\/runtime-contract,
        implementation:platform\/datum-cbor,
        implementation:platform\/runtime-library ;
    x0k:constrainedBy architecture:core-and-edges,
        architecture:plan-vm-public-surface ;
    x0k:implements architecture:machine-of-cogs,
        architecture:execution-journal,
        architecture:effect-identity ;
    x0k:motivatedBy intent:ee2d8c8f-9786-df30-2d9c-7eeb77758a77 ;
    folio:tangleCrate "crates/x0k-runtime" ;
    folio:tangleRoot "src/lib.rs" .
```

Everything x0k runs on your device runs as **cogs** on one machine. A cog
is a program with its own state, its own journal and its own handlers. It
reaches the world one way only: it performs an effect, through a handle
the machine gave it, and the machine writes the effect down before
anything happens.

Take Alice's assistant cog. It puts a question to a model, and because
models can be slow it also sets a timer. Both effects are now
**outstanding**. That set, the effects a cog has issued and not yet heard,
is the one primitive the machine gives a program. Issuing adds to it.
Withdrawing takes one out, and the machine cancels whatever can still be
cancelled. Waiting names some of the set and hears exactly one answer.
Everything else a program wants — the clock, input, a child, a read of a journal — is an
effect some handler answers.

Answers arrive whenever the world sends them, and the machine writes each
into the cog's journal as it lands. The cog hears answers only when it
waits, and a wait hears **the earliest written answer, among the effects it
names, that the cog has not heard yet**. That rule is what makes many
effects in flight safe. If the model answers first, its row is earlier and
Alice's cog hears the model; if the timer fires first, it hears the timer.
Either way, which answer the cog heard is a fact you can read off the
journal. After a crash the machine runs the program again against that
journal: the program performs the same effects in the same order, because
it is deterministic over what it heard; the machine matches each to its
recorded row; and each wait hears the same answer, because the rows are
the same. Nothing about timing survives into what the program saw. A cog
that wants to look without waiting can check; the check is written down
as an `input` row, so a replay sees what the live run saw.

**The machine does no I/O.** It is a state machine. It takes events — a cog
stopped, an answer arrived, rows became durable — each with a clock
reading the embedder supplies, and answers with commands: append this row,
wait until the rows up to here are durable, run this cog for this slice,
perform this effect through this handler. The process around it carries
the commands out: natively a tokio runtime with worker threads, in a
browser the page's event loop. Handlers keep their own asynchrony and post
each answer back as an event. Because the machine never touches a file, a
thread or a clock, the same code runs in both places, and a test drives it
through any interleaving and any crash it likes
(`x0k:implementation/platform/runtime-conformance`).

**Three parts share the work.** The machine holds the directory of cogs,
each cog's handle table, its outstanding set and the fold of its journal.
An adapter, one per runtime, makes instances
(`x0k:implementation/platform/runtime-adapters`; PLAN's is
`x0k:implementation/platform/runtime-plan`). An instance runs one cog's
program; the embedding process holds it, because a PLAN instance cannot
leave the thread that made it. The machine has the process run an instance
for a slice of budget; the instance comes back with the effects it issued
or withdrew, in order, and where it stopped: waiting, checking, finished,
failed, or out of slice.

**Two things are not effects.** Running out of a slice is the adapter
stopping the cog so another can run; nothing is written, and the cog goes
on later. Waiting is the cog's own business, and writes nothing either,
because what a wait hears follows from rows already written. Everything
else is a row, and the journal's rows are of five kinds
(`x0k:implementation/platform/runtime-rows`): the `admit` that opens it,
recording the handlers installed before the run; `input` for what arrives;
`eff` and `eff_result` for each effect and its answer; `evolve`; and the
one `terminal`.

**Recovery is the machine's, written once**
(`x0k:implementation/platform/runtime-recovery`). On resume the machine
folds the journal, and for every effect with an `eff` row and no final
answer applies the one rule its operation declared: replay a recorded
answer, perform an observation once more, put a consequential effect to
its handler's probe, park what nothing can settle. A world-changing effect
is performed only after its `eff` row is durable, so after any crash the
world holds nothing the journal does not name.

```x0k:transclude {ref="x0k:architecture/machine-of-cogs#7-how-a-cog-runs"}
```

## The contract

- **One writer.** The machine writes every row of a cog's journal and knows
  each row's position before the store does. A store refuses an append
  whose position is not its head; the machine stops that cog rather than
  write a second history.
- **What a cog heard is a fold of its journal.** An effect's final answer
  is written when it lands; a wait hears the earliest written, unheard
  answer among the effects it names; a wait writes nothing.
- **A withdrawal and a check are rows.** A withdrawal is an effect on the
  machine's own interface; a check is an `input` row recording what it
  found. A withdrawn effect is never heard and never performed again.
- **An effect is named by where it was first issued**: its execution and
  the position of its first `eff` row (`effect-identity` §2). A later
  attempt is a row naming the first.
- **Nothing world-changing runs ahead of its record.** The `Perform` of a
  world-changing attempt waits for `Durable` past its `eff` row.
- **No I/O, no thread, no clock, no evaluator.** The crate depends on the
  contract, the journal's names and `tracing` alone, and builds for
  `wasm32-unknown-unknown`, which `tools/wasm32-check` holds.

<a name="chunk-manifest"></a><sub>[`Cargo.toml`](../../crates/x0k-runtime/Cargo.toml) · `#manifest`</sub>

```toml {#manifest file="Cargo.toml"}
[package]
name = "x0k-runtime"
version = "0.1.0"
edition = { workspace = true }
license = "MIT"
description = "The machine of cogs: cogs, the effects each has outstanding, and the journal that records them. Sans-IO, evaluator-free, and built for wasm32-unknown-unknown as well as natively."
repository = "https://github.com/0k-dot-computer/x0k-haliwell"
readme = "../../README.md"
keywords = ["haliwell", "wasm", "wasmtime", "capabilities", "sandbox"]

[dependencies]
# A root execution's id is the BLAKE3 of its admission's canonical bytes.
blake3 = "1"
x0k-journal = { path = "../x0k-journal", version = "0.1.0" }
x0k-runtime-contract = { path = "../x0k-runtime-contract", version = "0.1.0" }
tracing = { workspace = true }

[dev-dependencies]
tracing-subscriber = { workspace = true }
# The suite runs under wasm32 as well, in node, through wasm-bindgen-test-runner.
[target.'cfg(target_arch = "wasm32")'.dev-dependencies]
wasm-bindgen-test = "0.3"

[features]
# The simulated embedder and its fake world, for an adapter's own suite.
sim = []
```

The crate's modules, one per idea of this chapter and its appendixes:

<a name="chunk-runtime-lib"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#runtime-lib`</sub>

```rust {#runtime-lib}
//! The machine of cogs (`corpora/x0k/implementation/platform/runtime.md`):
//! cogs, the effects each has outstanding, and the journal that records
//! them. Sans-IO: events in, commands out; no evaluator, thread, clock or
//! file.

pub mod adapter;
pub mod answers_withdrawn;
pub mod budget;
pub mod checkpoint;
mod children;
pub mod first_of;
mod invocation;
pub mod ids;
pub mod install;
pub mod machine;
mod open;
pub mod recovery;
pub mod row;
pub mod row_datum;
pub mod sealed;
pub mod set;
#[cfg(any(test, feature = "sim"))]
pub mod sim;
mod evolve;
pub mod tape;
#[cfg(test)]
mod conformance;

pub use adapter::{
    eval_pure, Adapter, AdapterCaps, EffectFailure, Fault, Instance, NativeAdapter,
    NativeInstance, NativeProgram, Op, Resume, Step, Then,
};
pub use evolve::{Elsewhere, EvolveRefused};
pub use invocation::{reply_in, request_of, Failed, FailedKind, Reply};
pub use machine::{Command, Event, InputClass, Machine, Unanswered};
```

## The names

The machine deals in a handful of names. A cog has two. Its `CogId` is
durable: the journal's id, hierarchical (a spawned child is its parent's id
and the spawn's position), written in every row and the same after a
resume. Its `CogSlot` is the machine's own and never journaled: where the
directory files the cog this run, a dense index a resumed cog may get anew.
The machine keeps a map from the one to the other. A `Ticket`, the
machine's other unjournaled name, is the n-th effect a cog issued. A ticket is an ordinal rather than the
effect's row position because an adapter hands it to the program as soon as
the program issues the effect, before the machine has written anything; an
ordinal is the same on every replay because the program's issues are. The
machine maps each ticket to the position of its first `eff` row, and that
position is the effect's name.

<a name="chunk-ids-doc"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#ids-doc`</sub>

```rust {#ids-doc}
//! The names the machine deals in.
pub use x0k_journal::CogId;
```

<a name="chunk-ids-cog"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#ids-cog`</sub>

```rust {#ids-cog}
/// Where this machine's directory files a cog. Machine-local and never
/// journaled: a resumed cog may get another one. The durable name is the
/// [`CogId`].
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct CogSlot(pub u64);

/// A row's ordinal in its own cog's journal, the `admit` row's 0.
pub type Position = u64;

/// The cog-local ordinal of an issued effect: the n-th issue the cog made.
/// Deterministic on replay because the program is.
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct Ticket(pub u32);
```

A handle is an index into the cog's own table, so it can be neither forged
nor carried to another cog: the machine resolves it, and it means nothing
anywhere else (`core-and-edges`, "Authority is what a cog is handed").

<a name="chunk-ids-handle"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#ids-handle`</sub>

```rust {#ids-handle}
/// An index into the cog's table of installed handlers. Means nothing
/// outside its cog; only the machine resolves it.
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct Handle(pub u32);

/// A capability the machine minted, machine-wide.
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct CapabilityId(pub u64);
```

An effect's tag is its interface's pin and the operation, never the
handler: a host that installs a newer handler for the interface finds the
same effect and replays its answer.

<a name="chunk-ids-tag"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#ids-tag`</sub>

```rust {#ids-tag}
/// The content identity of an interface value.
#[derive(Clone, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct InterfacePin(pub String);

/// An operation of an interface.
#[derive(Clone, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct OpName(pub String);

/// An effect's tag: its interface's pin and the operation, never the
/// handler (`effect-identity` §2).
#[derive(Clone, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct Tag {
    pub interface: InterfacePin,
    pub op: OpName,
}

/// The pin of the machine's own interface: the effects a program performs
/// on its own outstanding set, `withdraw` among them, are tagged with it. It
/// is the interface's lineage, the pin of `0 "x0k" "Machine"`, the same pin
/// a program's `eff x0k/Machine` block declares (the PLAN adapter's
/// `machine_interface` gives it, and a test holds the two equal).
pub const MACHINE_INTERFACE: &str = "21a84d06f109bf6b212b33eb3dad2d49cd676c1143b37d4da97d6443642c2f05";

/// How the machine spelled its own interface in the withdraw rows it wrote
/// before interfaces were named by lineage. A journal recorded then holds
/// it for life, and is read as [`MACHINE_INTERFACE`].
pub const MACHINE_INTERFACE_V1: &str = "x0k:machine/v1";

/// Whether `pin` names the machine's own interface, in either spelling.
pub fn is_machine_interface(pin: &str) -> bool {
    pin == MACHINE_INTERFACE || pin == MACHINE_INTERFACE_V1
}

/// An effect's name: its execution and the position of its first `eff`
/// row. A later attempt is a new row naming `first`; the name stays.
#[derive(Clone, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct EffectName {
    pub cog_id: CogId,
    pub first: Position,
}
```

The clock reading is the only time the machine knows, and it reaches no
program; it only orders rows (`execution-journal` §7).

<a name="chunk-ids-now"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#ids-now`</sub>

```rust {#ids-now}
/// A clock reading the embedder hands in with each event. It stamps a
/// row's `mclock` and reaches no program.
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, PartialOrd, Ord)]
pub struct Now(pub u64);
```

A cog runs a **closed procedure**: its program applied to its input and to a
binding for every handler it was installed with (`core-and-edges` §5, §7).
The closed procedure's pin is its identity and the provenance of everything
it produced. On PLAN it is the pin of that saturated application itself; an
adapter whose programs are not PLAN values describes the procedure as a PLAN
value and pins the description. Only the adapter holds the program, so the
machine asks it for the pin when it admits a cog, records the pin on the
`admit` row, and names it on every result row the cog's journal holds. The
pin is not one of the identity fields a root cog's id hashes: the cog id
names the admission, the pin names what it runs.

<a name="chunk-ids-closure"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#ids-closure`</sub>

```rust {#ids-closure}
/// The pin of a cog's closed procedure: what its program, its input and
/// the bindings of its handlers come to, as the adapter that runs it pins
/// them. Equal closed procedures have equal pins, on every platform.
#[derive(Clone, Debug, Default, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct ClosurePin(pub String);
```

## The outstanding set

The set holds each outstanding effect's state by ticket, and, separately,
the answers that have arrived and not been heard, keyed by the row they
arrived at. That second map is the whole of the visibility rule: hearing
is taking the smallest row among the tickets named.

<a name="chunk-set-doc"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#set-doc`</sub>

```rust {#set-doc}
//! A cog's set of outstanding effects, and the rule by which a wait hears
//! one of them.
use std::collections::BTreeMap;

use crate::adapter::WaitRefused;
use crate::ids::{Position, Ticket};
use crate::row::AttemptResult;
```

<a name="chunk-set-state"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#set-state`</sub>

```rust {#set-state}
/// Where one outstanding effect stands.
#[derive(Clone, Debug, PartialEq)]
pub enum State {
    /// Issued; no final outcome yet.
    Open,
    /// Recovery cannot settle it; only its path through the program waits.
    Parked,
    /// Its final outcome arrived at `row`, not yet heard.
    Arrived { row: Position, outcome: AttemptResult },
}
```

<a name="chunk-set-struct"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#set-struct`</sub>

```rust {#set-struct}
/// One cog's outstanding effects, by ticket.
#[derive(Clone, Debug, Default, PartialEq)]
pub struct Outstanding {
    effects: BTreeMap<Ticket, State>,
    /// Final outcomes arrived and not yet heard, by the row they arrived at.
    arrived: BTreeMap<Position, Ticket>,
    next: u32,
}
```

Issuing takes the next ticket, whatever comes of the effect: a refused
effect is still issued, and its refusal is its answer, written as a row
and heard like any other.

<a name="chunk-set-issue"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#set-issue`</sub>

```rust {#set-issue}
impl Outstanding {
    /// The ticket the next issue takes.
    pub fn next_ticket(&self) -> Ticket {
        Ticket(self.next)
    }

    pub fn state(&self, ticket: Ticket) -> Option<&State> {
        self.effects.get(&ticket)
    }

    /// Add an effect under the next ticket.
    pub fn issue(&mut self) -> Ticket {
        let ticket = self.next_ticket();
        self.next += 1;
        self.effects.insert(ticket, State::Open);
        ticket
    }
```

An answer that arrives for a ticket no longer outstanding is still a row in
the journal; it is simply never heard. Parking marks an effect recovery
cannot settle, so that only the program's path through it waits.

<a name="chunk-set-arrive"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#set-arrive`</sub>

```rust {#set-arrive}
    /// Record the final outcome for `ticket` that arrived at `row`. `false`
    /// when the ticket is not outstanding: the row stands, unheard.
    pub fn arrive(&mut self, ticket: Ticket, row: Position, outcome: AttemptResult) -> bool {
        let Some(state) = self.effects.get_mut(&ticket) else { return false };
        *state = State::Arrived { row, outcome };
        self.arrived.insert(row, ticket);
        true
    }

    /// Mark `ticket` parked: no answer comes until a resolution does.
    pub fn park(&mut self, ticket: Ticket) {
        if let Some(state @ State::Open) = self.effects.get_mut(&ticket) {
            *state = State::Parked;
        }
    }
```

Withdrawing takes an effect out of the set. An answer already arrived
for it is dropped unheard, and one that arrives later finds no ticket to
reach.

<a name="chunk-set-withdraw"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#set-withdraw`</sub>

```rust {#set-withdraw}
    /// Take `ticket` out of the set: no wait hears it, and an answer that
    /// already arrived for it is dropped unheard. Answers what it stood at,
    /// when it was outstanding.
    pub fn withdraw(&mut self, ticket: Ticket) -> Option<State> {
        let state = self.effects.remove(&ticket)?;
        if let State::Arrived { row, .. } = &state {
            self.arrived.remove(row);
        }
        Some(state)
    }
```

A wait that names nothing, or names an effect already heard, is refused by
name rather than left to hang.

<a name="chunk-set-hear"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#set-hear`</sub>

```rust {#set-hear}
    /// A wait or a check names at least one effect, and only outstanding
    /// ones.
    fn named(&self, on: &[Ticket]) -> Result<(), WaitRefused> {
        if on.is_empty() {
            return Err(WaitRefused::Empty);
        }
        match on.iter().find(|ticket| !self.effects.contains_key(ticket)) {
            Some(ticket) => Err(WaitRefused::NotOutstanding(*ticket)),
            None => Ok(()),
        }
    }

    /// The visibility rule: the earliest arrived, unheard outcome among
    /// `on`, which leaves the set. `Ok(None)`: nothing named has arrived.
    pub fn hear(&mut self, on: &[Ticket]) -> Result<Option<(Ticket, AttemptResult)>, WaitRefused> {
        self.named(on)?;
        let Some((&row, &ticket)) = self.arrived.iter().find(|(_, ticket)| on.contains(ticket)) else {
            return Ok(None);
        };
        self.arrived.remove(&row);
        match self.effects.remove(&ticket) {
            Some(State::Arrived { outcome, .. }) => Ok(Some((ticket, outcome))),
            _ => Ok(None),
        }
    }
```

A check names effects as a wait does, and answers which of them have
arrived unheard, in the order they arrived. It hears nothing: the set is
the same after it.

<a name="chunk-set-ready"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#set-ready`</sub>

```rust {#set-ready}
    /// A check: which of `on` have arrived unheard, in arrival order. It
    /// hears nothing, so the set is unchanged.
    pub fn ready(&self, on: &[Ticket]) -> Result<Vec<Ticket>, WaitRefused> {
        self.named(on)?;
        Ok(self.arrived.values().filter(|ticket| on.contains(ticket)).copied().collect())
    }
}
```

The claim the rule rests on is checked directly. Three effects are
outstanding; their answers arrive in each of the six orders, with the
program's three waits placed every way among the arrivals. A wait that
finds nothing blocks until the next arrival. The order the live program
hears is then compared with a replay that holds every row at once: they
are the same in all 384 runs.

<a name="chunk-set-tests"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#set-tests`</sub>

```rust {#set-tests}
#[cfg(test)]
mod tests {
    use super::*;
    use x0k_runtime_contract::Datum;
    // Under wasm32 the suite's tests run through wasm-bindgen-test.
    #[cfg(target_arch = "wasm32")]
    use wasm_bindgen_test::wasm_bindgen_test as test;

    fn answer(n: u64) -> AttemptResult {
        AttemptResult::Returned(Datum::Integer(n.into()))
    }

    fn three() -> Outstanding {
        let mut set = Outstanding::default();
        for _ in 0..3 {
            set.issue();
        }
        set
    }

    /// What a program that has not heard everything waits on: the rest.
    fn unheard(set: &Outstanding) -> Vec<Ticket> {
        (0..3).map(Ticket).filter(|ticket| set.state(*ticket).is_some()).collect()
    }

    /// One live run: three effects outstanding (rows 1 to 3), and
    /// `events` interleaving their answers' arrivals (`Some(i)`) with the
    /// program's three waits (`None`). A wait that finds nothing blocks, so
    /// the next arrival is heard as it lands. Answers the order heard and
    /// the journal of arrivals.
    fn live(events: &[Option<u32>]) -> (Vec<Ticket>, Vec<(Position, u32)>) {
        let mut set = three();
        let (mut heard, mut journal, mut row, mut blocked) = (Vec::new(), Vec::new(), 4, 0);
        for event in events {
            match event {
                Some(i) => {
                    set.arrive(Ticket(*i), row, answer(u64::from(*i)));
                    journal.push((row, *i));
                    row += 1;
                    if blocked > 0 {
                        if let Some((ticket, _)) = set.hear(&unheard(&set)).expect("names outstanding effects") {
                            heard.push(ticket);
                            blocked -= 1;
                        }
                    }
                }
                None => match set.hear(&unheard(&set)).expect("names outstanding effects") {
                    Some((ticket, _)) => heard.push(ticket),
                    None => blocked += 1,
                },
            }
        }
        (heard, journal)
    }

    /// The same program replayed: every recorded arrival folded first, then
    /// its three waits.
    fn replayed(journal: &[(Position, u32)]) -> Vec<Ticket> {
        let mut set = three();
        for (row, i) in journal {
            set.arrive(Ticket(*i), *row, answer(u64::from(*i)));
        }
        (0..3).map(|_| set.hear(&unheard(&set)).expect("outstanding").expect("arrived").0).collect()
    }

    #[test]
    fn many_outstanding_one_order_heard() {
        let orders = [[0, 1, 2], [0, 2, 1], [1, 0, 2], [1, 2, 0], [2, 0, 1], [2, 1, 0]];
        for order in orders {
            // Each of the three waits placed before any of the arrivals.
            for placement in 0..(1u32 << 6) {
                let (mut events, mut placed) = (Vec::new(), 0);
                for (slot, i) in order.iter().enumerate() {
                    for _ in 0..((placement >> (2 * slot)) & 3) {
                        if placed < 3 {
                            events.push(None);
                            placed += 1;
                        }
                    }
                    events.push(Some(*i));
                }
                events.extend(std::iter::repeat_n(None, 3 - placed));
                let (heard, journal) = live(&events);
                assert_eq!(heard, replayed(&journal), "order {order:?}, events {events:?}");
            }
        }
    }


    #[test]
    fn a_wait_names_only_outstanding_effects() {
        let mut set = three();
        set.arrive(Ticket(1), 4, answer(1));
        assert_eq!(set.hear(&[]), Err(WaitRefused::Empty));
        assert_eq!(set.hear(&[Ticket(1)]).map(|heard| heard.map(|(ticket, _)| ticket)), Ok(Some(Ticket(1))));
        assert_eq!(set.hear(&[Ticket(1)]), Err(WaitRefused::NotOutstanding(Ticket(1))), "a heard effect has left");
    }

    #[test]
    fn a_check_hears_nothing_and_a_withdrawn_effect_is_never_heard() {
        let mut set = three();
        set.arrive(Ticket(2), 4, answer(2));
        set.arrive(Ticket(0), 5, answer(0));
        assert_eq!(set.ready(&[Ticket(0), Ticket(1), Ticket(2)]), Ok(vec![Ticket(2), Ticket(0)]), "in arrival order");
        assert_eq!(set.ready(&[Ticket(0), Ticket(1), Ticket(2)]), Ok(vec![Ticket(2), Ticket(0)]), "a check consumed nothing");
        assert!(matches!(set.withdraw(Ticket(2)), Some(State::Arrived { row: 4, .. })));
        assert_eq!(set.hear(&[Ticket(0), Ticket(1)]).map(|heard| heard.map(|(ticket, _)| ticket)), Ok(Some(Ticket(0))));
        assert!(!set.arrive(Ticket(2), 6, answer(2)), "a late answer to a withdrawn effect is recorded, never heard");
        assert_eq!(set.hear(&[Ticket(2)]), Err(WaitRefused::NotOutstanding(Ticket(2))));
    }
}
```

A checkpoint holds the set as its effects and where each stands; the
arrival order is read back off the rows the arrived ones name.

<a name="chunk-set-rebuilt"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#set-rebuilt`</sub>

```rust {#set-rebuilt}
impl Outstanding {
    /// Every effect in the set and where it stands, by ticket.
    pub(crate) fn entries(&self) -> &BTreeMap<Ticket, State> {
        &self.effects
    }

    /// The set holding `effects`, its next issue taking `next`: what a
    /// checkpoint holds, made whole again.
    pub(crate) fn rebuilt(effects: BTreeMap<Ticket, State>, next: Ticket) -> Outstanding {
        let arrived = effects.iter()
            .filter_map(|(ticket, state)| match state {
                State::Arrived { row, .. } => Some((*row, *ticket)),
                _ => None,
            })
            .collect();
        Outstanding { effects, arrived, next: next.0 }
    }
}
```

<a name="chunk-set-module"></a><sub>[`src/set.rs`](../../crates/x0k-runtime/src/set.rs) · `#set-module` · assembles [set-doc](#chunk-set-doc) · [set-state](#chunk-set-state) · [set-struct](#chunk-set-struct) · [set-issue](#chunk-set-issue) · [set-arrive](#chunk-set-arrive) · [set-withdraw](#chunk-set-withdraw) · [set-hear](#chunk-set-hear) · [set-ready](#chunk-set-ready) · [set-rebuilt](#chunk-set-rebuilt) · [set-tests](#chunk-set-tests)</sub>

```rust {#set-module file="src/set.rs"}
<<set-doc>>

<<set-state>>

<<set-struct>>

<<set-issue>>

<<set-arrive>>

<<set-withdraw>>

<<set-hear>>

<<set-ready>>

<<set-rebuilt>>

<<set-tests>>
```

## Events and commands

The embedder tells the machine what happened, and the machine tells the
embedder what to do. An event about a cog the directory no longer runs is
ignored, which makes a late answer for a stopped cog harmless.

<a name="chunk-machine-imports"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-imports`</sub>

```rust {#machine-imports}
//! The machine: a state machine over cogs. Events in, commands out.
use std::collections::{BTreeMap, BTreeSet, VecDeque};
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::Arc;

use x0k_journal::Recorded;
use x0k_runtime_contract::shape::Pinner;
use x0k_runtime_contract::{Binding, Datum, DurabilityClass, EdgeFailure, EffectCeiling, EffectResult, Probed, Reference, Withdrawal};

use crate::adapter::{AdapterCaps, EffectFailure, Fault, Op, Resume, Step, Then};
use crate::budget::{Budget, Units};
use crate::checkpoint::Checkpoint;
use crate::ids::{
    CapabilityId, ClosurePin, CogSlot, EffectName, CogId, Handle, InterfacePin, Now, OpName, Position, Tag, Ticket,
    MACHINE_INTERFACE,
};
use crate::install::{HandlerRef, Install, MachineHandler, Table};
use crate::recovery::Attempt;
use crate::row::{AdmitBody, Body, EffBody, Ended, InputBody, AttemptResult, Refused, ResultBody, Row, Sealed};
use crate::row_datum::admit_identity;
use crate::answers_withdrawn::{digest_given, shown};
pub use crate::sealed::Unopened;
use crate::set::{Outstanding, State};
```

<a name="chunk-machine-event"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-event`</sub>

```rust {#machine-event}
/// Why a reply's row could not be read back.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum RowUnread {
    /// The journal holds no row at the position.
    Missing,
    /// The row holds no reply.
    NoReply,
    /// The store could not give the row back, in its words.
    Store(String),
    /// The row is sealed, and did not open.
    Sealed(Unopened),
}

impl std::fmt::Display for RowUnread {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            RowUnread::Missing => f.write_str("the journal holds no row there"),
            RowUnread::NoReply => f.write_str("the row holds no reply"),
            RowUnread::Store(why) => write!(f, "the store could not read it: {why}"),
            RowUnread::Sealed(unopened) => write!(f, "it is sealed, and {unopened}"),
        }
    }
}

/// What the embedder tells the machine.
#[derive(Clone, Debug, PartialEq)]
pub enum Event {
    /// The rows a `Command::Read` named: with a checkpoint, those from its
    /// last covered position on; without, every row.
    Read { cog: CogSlot, rows: Vec<Recorded<Row>>, checkpoint: Option<Checkpoint> },
    /// The pin the adapter gave the closed procedure a `Command::Close`
    /// named, or why it gave none.
    Closed { cog: CogSlot, closure: Result<ClosurePin, Fault> },
    /// An instance ran and stopped.
    Stepped { cog: CogSlot, step: Step },
    /// What `Command::Snapshot` made of the instance, if it could.
    Snapshotted { cog: CogSlot, at: Position, bytes: Option<Vec<u8>> },
    /// A handler finished the attempt at `attempt`. Edges post this when
    /// they finish; nothing about their waiting reaches the machine.
    /// `typed` is the spelling of the type the handler wrote a returned
    /// answer from, when it wrote it from one; it is never recorded.
    Answered { cog: CogSlot, attempt: Position, outcome: AttemptResult, binding: Option<Binding>, recorded: Option<Datum>, typed: Option<Datum> },
    /// A message, or a wake, arriving for the attempt at `attempt` of an
    /// effect on a machine-installed handler. `id` is the sender's: the same
    /// message sent again is heard once.
    Arrived { cog: CogSlot, attempt: Position, id: String, value: Datum },
    /// A probe's finding for an attempt with no outcome.
    Probed { cog: CogSlot, attempt: Position, probed: Probed },
    /// The row a `Command::ReadReply` named, or why it could not be read.
    ReplyRead { cog: CogSlot, at: Position, row: Result<Row, RowUnread> },
    /// What each sealed row a `Command::Open` named holds, by position, or
    /// why it did not open.
    Opened { cog: CogSlot, opened: Vec<(Position, Result<Datum, Unopened>)> },
    /// The store's durable watermark for `cog_id` reached `upto`.
    Durable { cog_id: CogId, upto: Position },
    /// The capability behind `handle` in the cog's table was revoked by
    /// whoever granted it. Written as an `input` row.
    Revoked { cog: CogSlot, handle: Handle },
    /// Interrupt what the cog is running, for `why`: the reduction its
    /// adapter holds apart answers that it has no stop. `heard` is the last
    /// row heard from outside that the asker saw, `None` for whatever the
    /// cog has heard now; an interrupt aimed at what the cog has already
    /// heard past, or one pending when it hears anything more, is dropped,
    /// so it never lands on a turn its asker did not see. It is taken at the
    /// end of the slice the cog is running, and written then as an `input`
    /// row at what the cog had spent.
    Interrupt { cog: CogSlot, why: String, heard: Option<Position> },
    /// Stop the cog where it stands. Writes nothing; its journal resumes it.
    Stop { cog: CogSlot },
    /// End the cog from outside, on request: its terminal row says it was
    /// closed for `why`, and a later shell that opens it finds it ended.
    End { cog: CogSlot, why: String },
    /// The embedder could not carry out a command for the cog: a store
    /// refused an append (another writer, a stale head) or a program would
    /// not load.
    Failed { cog: CogSlot, why: String },
}
```

Commands of one answer are carried out in order. `Append` hands a row to
the store and returns before the row is durable; `WaitDurable` is what
starts a commit.

<a name="chunk-machine-command"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-command`</sub>

```rust {#machine-command}
/// What an input from outside the machine may do to its cog's state, as
/// the caller declares it (`operation-surface` §12): what its outcome waits
/// for before it is reported.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum InputClass {
    /// It may change the cog's state: the outcome waits for what a replay
    /// of its turn could not make again.
    Write,
    /// It only reads: the outcome waits only for the state it read, and its
    /// turn is refused every operation declared above a query.
    Read,
}

/// Who an arrival comes from, which decides what it waits on.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub(crate) enum Heard {
    /// A cog's call, a join or a channel's message: its row is flushed on
    /// its own account.
    Inside,
    /// A caller outside the machine, and what it declared the input does:
    /// its row waits for its outcome's flush, if any.
    Outside(InputClass),
}

/// Why an input from outside was told no value: its cog ended before
/// replying, or replied that the call failed.
#[derive(Clone, Debug, PartialEq)]
pub enum Unanswered {
    Ended(Ended),
    Failed(crate::invocation::Failed),
}

/// What the machine has the embedder do. Commands of one answer are
/// carried out in order; an `Append` returns before its row is durable.
#[derive(Clone, Debug, PartialEq)]
pub enum Command {
    /// Read `cog_id`'s rows; answer `Event::Read`. When `checkpoint` allows
    /// and one is kept, answer with the newest kept checkpoint and the rows
    /// from its last covered position on; else every row.
    Read { cog: CogSlot, cog_id: CogId, checkpoint: bool },
    /// Write `row` as `cog_id`'s row at `position`, refusing unless that is
    /// its head, under the writer's lease. With `seal`, the row is a sealed
    /// call's: its content is sealed under that call's key and written only
    /// so, and a seal refused writes nothing and answers `Failed`.
    Append { cog_id: CogId, position: Position, row: Row, seal: Option<String> },
    /// Open each of `cog_id`'s sealed `rows`, as its journal holds them;
    /// answer `Opened`.
    Open { cog: CogSlot, cog_id: CogId, rows: Vec<(Position, Row)> },
    /// Once `cog_id`'s row at `after` is durable, destroy the key of each of
    /// `calls`: their answers are withdrawn.
    Destroy { cog_id: CogId, after: Position, calls: Vec<String> },
    /// Start a commit if none in flight covers `position`; answer `Durable`.
    WaitDurable { cog_id: CogId, position: Position },
    /// Have the adapter pin the closed procedure: `program` applied to
    /// `input` and to a binding for each install, in handle order; answer
    /// `Closed`. Nothing is written before the answer.
    Close { cog: CogSlot, adapter: &'static str, program: String, input: Datum, installs: Vec<Install> },
    /// Make the cog's instance from its entry.
    Start { cog: CogSlot, adapter: &'static str, program: String, input: Datum, table: Table, next: Ticket },
    /// Make the cog's instance from a snapshot, standing at its wait.
    Restore { cog: CogSlot, adapter: &'static str, program: String, table: Table, snapshot: Vec<u8> },
    /// Write the instance, stopped at a wait, as bytes; answer `Snapshotted`.
    Snapshot { cog: CogSlot, at: Position },
    /// Keep `checkpoint` beside `cog_id`'s journal, in place of any older one.
    /// It is a cache: losing it costs a replay and nothing else.
    Keep { cog_id: CogId, checkpoint: Checkpoint },
    /// Run the instance under `slice`; answer `Stepped`. With `armed`, the
    /// instance is first armed to answer that reduction interrupted, for
    /// that reason (`Instance::arm`): a replay of an interrupt pinned there.
    Run { cog: CogSlot, resume: Resume, slice: Units, armed: Option<(u64, String)> },
    /// Perform an attempt through its handler; answer `Answered`. With
    /// `again`, the attempt was answered by reference and is read again:
    /// the handler answers what that reference reads, and performs nothing.
    Perform { cog: CogSlot, effect: EffectName, attempt: Position, handler: HandlerRef, tag: Tag, arg: Datum,
        again: Option<Datum> },
    /// Probe whether the attempt happened; answer `Probed`.
    Probe { cog: CogSlot, effect: EffectName, attempt: Position, handler: HandlerRef, tag: Tag, arg: Datum },
    /// Cancel what can still be cancelled of a withdrawn attempt. Nothing
    /// answers: a late answer is recorded and never heard.
    Cancel { cog: CogSlot, attempt: Position, handler: HandlerRef },
    /// Tell `channel`'s sender that its message `id` is recorded durably,
    /// so it stops resending it.
    Acknowledge { cog: CogSlot, channel: String, id: String },
    /// The cog ended or stopped: drop its instance.
    Release { cog: CogSlot, ended: Option<Ended> },
    /// Report to the caller of the input `id`, from outside the machine,
    /// its outcome: the reply of the cog `cog_id` that heard it, or how
    /// that cog ended before replying, when whether it acted is unknown.
    Report { cog_id: CogId, id: String, outcome: Result<Datum, Unanswered> },
    /// Read `cog_id`'s row at `at` back: the row holding a reply a caller
    /// asks for again, whose value this process does not hold. Answer
    /// `ReplyRead`.
    ReadReply { cog: CogSlot, cog_id: CogId, at: Position },
    /// Tell the caller of the input `id` that the cog `cog_id` replied to
    /// it and the row holding that reply cannot be read back, and why: the
    /// call was answered, and its answer is lost.
    Unreadable { cog_id: CogId, id: String, why: String },
    /// Tell the caller who gave `cog_id` the input `id` that another cog,
    /// `heard_by`, not one of `cog_id`'s own, holds that id: the input is
    /// refused, and `cog_id` never hears it.
    Misdirected { cog_id: CogId, id: String, heard_by: CogId },
    /// Tell the caller of the input `id` that the answers `cog_id` gave under it were withdrawn: it is refused.
    Withdrawn { cog_id: CogId, id: String },
    /// Tell the shell's operator what `cog_id`'s run showed and no row
    /// records. Nothing answers, and a replay never notices it again.
    Notice { cog_id: CogId, notice: Notice },
}

/// What the machine notices and records nowhere: telemetry for its shell.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum Notice {
    /// A value was refused at the boundary although the verdict the
    /// install recorded says every value its writer may send fits: the
    /// verdict, or the rules it was reached under, does not hold for
    /// this value. `side` is "argument" or "answer".
    RefusedWhereTotal { op: String, side: &'static str, fails: String },
}
```

A launcher names a new execution by its program, adapter, interpreter
configuration, input and the handlers it installs. Whether the code's
origin requires containment is the launcher's to say; a linked evaluator
shares its process's crashes, so the machine refuses to place such code on
one (`machine-of-cogs` §3).

<a name="chunk-machine-spec"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-spec`</sub>

```rust {#machine-spec}
/// A new execution, as a launcher names it.
#[derive(Clone, Debug, PartialEq)]
pub struct CogSpec {
    pub adapter: &'static str,
    pub program: String,
    pub interpreter: Datum,
    pub input: Datum,
    /// Installed before the run and recorded with it, in handle order.
    pub installs: Vec<Install>,
    pub budget: Budget,
    pub nonce: String,
    /// Whether the code's origin requires containment.
    pub contained: bool,
    /// Whether the program declares it rests on its input: its receives
    /// carry no state, wherever nothing of it is under way it holds nothing
    /// past `input`, and its first effect from its entry is its receive, so
    /// a resume may start it again there
    /// (`x0k:implementation/platform/runtime-evolve`, "The boundary").
    /// Recorded in its `admit` row, outside its identity.
    pub rests_on_input: bool,
}
```

<a name="chunk-machine-admit-refused"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-admit-refused`</sub>

```rust {#machine-admit-refused}
/// Why an execution was not admitted or opened, by rule.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum AdmitRefused {
    UnknownAdapter(String),
    /// The origin requires containment, and the adapter shares its
    /// process's crashes (`machine-of-cogs` §3).
    NeedsContainment,
    /// The execution already has a writer here.
    Running(CogId),
    /// An install the machine will not hold, by name: why.
    Install { name: String, why: String },
}
```

<a name="chunk-machine-open-refused"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-open-refused`</sub>

```rust {#machine-open-refused}
/// Why a journal does not resume, by rule.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum OpenRefused {
    /// The rows are not this machine's record of `cog_id`: no `admit` at 0,
    /// an id its admission does not hash to, a row that does not fold.
    Forged(String),
    /// The admission names another adapter than the one opening it.
    Pins { admitted: String, running: String },
    /// A replayed effect differs from its recorded `eff` row, or the
    /// program ended with recorded effects not yet made again: it is not
    /// deterministic over its answers, or not the admitted program. Or a
    /// program that declared it rests on its input issued something other
    /// than its receive first, at `at`, which was never written.
    Diverged { at: Position },
    /// The adapter issued a ticket out of order.
    Ticket { issued: Ticket, next: Ticket },
}
```

<a name="chunk-machine-status"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-status`</sub>

```rust {#machine-status}
/// Where a cog stands, for the directory.
#[derive(Clone, Debug, PartialEq)]
pub enum Status {
    Opening,
    Running,
    Waiting(Vec<Ticket>),
    Ended(Ended),
    Refused(OpenRefused),
    Stopped(String),
}
```

## A cog, as the directory holds it

For each effect the cog holds what it named and every attempt; for each
attempt's row, the effect it belongs to. `replay` is the queue of the
program's recorded effects not yet made again, which is all that tells a
replaying cog from a live one.

<a name="chunk-machine-issued"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-issued`</sub>

```rust {#machine-issued}
/// One effect the cog performed: what it named, and every attempt.
#[derive(Clone, Debug, PartialEq)]
pub(crate) struct Issued {
    pub(crate) ticket: Ticket,
    pub(crate) tag: Tag,
    pub(crate) handle: Handle,
    pub(crate) arg: Datum,
    pub(crate) class: DurabilityClass,
    pub(crate) attempts: Vec<Attempt>,
    /// Withdrawn: never performed again, never heard.
    pub(crate) withdrawn: bool,
    /// Issued in this run and neither heard nor withdrawn yet: what the
    /// bound on outstanding effects counts.
    pub(crate) counted: bool,
    /// The call whose key seals its rows, when it was issued while a
    /// sealed call was under way (`x0k:implementation/platform/runtime-sealed-calls`).
    pub(crate) sealed: Option<String>,
}

/// One arrival on a receive, as its row says: whether its caller declared
/// it a read, and whether it opened a turn of its own.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub(crate) struct Served {
    pub(crate) read: bool,
    pub(crate) opens_turn: bool,
}
```

<a name="chunk-machine-cog"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-cog`</sub>

```rust {#machine-cog}
/// What a resume reads again before the program runs: a result its row
/// recorded as a reference to its content, never the content.
#[derive(Clone, Debug, PartialEq, Eq)]
pub(crate) enum Reread {
    /// A journal read at `row`: how many rows it read, and their digest.
    Rows { row: Position, count: u64, digest: String },
    /// A load at `row` of the seed whose pin is `pin`.
    Seed { row: Position, pin: String },
    /// An answer at `row` to an operation declared answered by reference:
    /// the reference its handler gave, and the answer's digest.
    Answer { row: Position, reference: Datum, digest: String },
}

impl Reread {
    /// The reference a handler reads again, for an answer it gave by one.
    pub(crate) fn again(&self) -> Option<Datum> {
        match self {
            Reread::Answer { reference, .. } => Some(reference.clone()),
            Reread::Rows { .. } | Reread::Seed { .. } => None,
        }
    }
}

/// One cog as the directory holds it.
pub(crate) struct Cog {
    pub(crate) cog_id: CogId,
    pub(crate) adapter: &'static str,
    pub(crate) program: String,
    pub(crate) input: Datum,
    pub(crate) table: Table,
    pub(crate) budget: Budget,
    pub(crate) set: Outstanding,
    /// Every effect, by the position of its first `eff` row.
    pub(crate) issued: BTreeMap<Position, Issued>,
    /// Each attempt's `eff` row, to the effect's first.
    pub(crate) attempts: BTreeMap<Position, Position>,
    /// Each ticket's effect, by its first position.
    pub(crate) tickets: BTreeMap<Ticket, Position>,
    /// Each recorded withdrawal's row, to the effect it withdrew.
    pub(crate) withdrawals: BTreeMap<Position, Position>,
    /// Each recorded check's row not yet made again: the effects it named
    /// and those ready.
    pub(crate) checks: BTreeMap<Position, (Vec<Position>, Vec<Position>)>,
    /// Each recorded interrupt's row not yet met again: what the cog had
    /// spent when it was taken, in the units its runs are bounded by, why,
    /// and the reduction it answered, where its adapter counts them.
    pub(crate) interrupts: BTreeMap<Position, (Units, String, Option<u64>)>,
    /// Which reduction an interrupt taken now would answer, as the last
    /// step reported it.
    pub(crate) reduce_at: Option<u64>,
    /// The program's recorded issues, withdrawals, checks and interrupts
    /// not yet made again, oldest first: while any remain, the program is
    /// replaying.
    pub(crate) replay: VecDeque<Position>,
    /// The effects the journal left without a final answer, settled once
    /// the program has caught up with its record.
    pub(crate) unsettled: Vec<Position>,
    /// The next position: the machine is the journal's one writer.
    pub(crate) head: Position,
    pub(crate) mclock: u64,
    /// The machine's clock, shared by every cog it runs: each row any of
    /// them writes is stamped past every row written before it, so the
    /// union of the machine's journals has one order.
    pub(crate) clock: Arc<AtomicU64>,
    /// A child not yet known to have a journal: its admission, written if
    /// reading its journal finds none.
    pub(crate) spawned: Option<AdmitBody>,
    /// An admission waiting for the adapter to pin its closed procedure:
    /// written, with the pin, once `Event::Closed` answers.
    pub(crate) closing: Option<AdmitBody>,
    /// The pin of the closed procedure the cog runs, from its `admit` row:
    /// what every result row it writes names.
    pub(crate) closure: ClosurePin,
    /// For a child: its parent, the spawn effect's first position, and
    /// whether it was detached from the parent's scope.
    pub(crate) parent: Option<(CogSlot, Position, bool)>,
    /// The machine's capability counter, for a handle minted mid-run.
    pub(crate) capabilities: Arc<AtomicU64>,
    /// Each request it has replied to, by the caller's identity, and the
    /// row that holds the reply: its `reply` effect, or the evolve row of a
    /// call that faulted. A caller asking again is answered from that row.
    pub(crate) replied: BTreeMap<String, Position>,
    /// The replies whose values this process holds, by the caller's
    /// identity: those it replied, and those it read back. A cache of the
    /// rows `replied` names, never written to a checkpoint or folded.
    pub(crate) replies: BTreeMap<String, crate::invocation::Reply>,
    /// Reply rows asked to be read back and not yet read; and why each
    /// reply whose row could not be read is lost, by the caller's identity.
    pub(crate) reading: BTreeSet<Position>,
    pub(crate) unreadable: BTreeMap<String, String>,
    /// The requests whose answers were withdrawn: heard, never answered again.
    pub(crate) withdrawn_answers: BTreeSet<String>,
    /// The last row a replay could not make again: the arrival of an input
    /// that may have written, or the receive closing a turn that observed
    /// or performed something. A read stands on it.
    pub(crate) unmade: Option<Position>,
    /// Whether the turn since the cog's last receive observed or performed
    /// anything.
    pub(crate) observed: bool,
    /// The positions of the arrivals and interrupts it has heard, in order.
    pub(crate) heard_at: BTreeSet<Position>,
    /// An interrupt asked for and not yet taken, and why.
    pub(crate) interrupting: Option<String>,
    /// Each read heard in this process, by its caller's id, and what it
    /// stands on: `unmade` as it arrived. Forgotten at a restart, which
    /// only makes a read asked again wait as a write does.
    pub(crate) reads: BTreeMap<String, Option<Position>>,
    /// Each arrival on one of its receives, by its row: what an issue's
    /// turn answers. Read back from the rows on resume.
    pub(crate) served: BTreeMap<Position, Served>,
    pub(crate) durable: Option<Position>,
    /// World-changing attempts waiting for their `eff` row to be durable.
    pub(crate) gated: BTreeMap<Position, Position>,
    pub(crate) spent: Units,
    /// The total each child it spawned was handed, by the spawn's first
    /// position.
    pub(crate) handed: BTreeMap<Position, Units>,
    pub(crate) status: Status,
    /// Whether the adapter writes instances as bytes, and every how many
    /// rows a waiting cog is checkpointed; `None` never.
    pub(crate) snapshots: bool,
    pub(crate) checkpoint_every: Option<u64>,
    /// Whether the embedder keeps every seed its load handler answers, by
    /// pin, so a load's row records the pin rather than the seed.
    pub(crate) seeds_kept: bool,
    /// The position the newest checkpoint covers up to.
    pub(crate) checkpointed: Position,
    /// The cog's last row, whose digest names a checkpoint's head.
    pub(crate) last: Option<Row>,
    /// A checkpoint whose snapshot is being made: where, the head's digest,
    /// and the cog's state there.
    pub(crate) snapshotting: Option<(Position, String, Datum)>,
    /// Each arrival heard by its sender's id, at its row.
    pub(crate) arrivals: BTreeMap<String, Position>,
    /// Arrival rows not yet acknowledged: the channel and the id.
    pub(crate) unacked: BTreeMap<Position, (String, String)>,
    /// Journal reads and loads the fold found recorded as references, by
    /// attempt. Each is read again before the program runs.
    pub(crate) rereading: BTreeMap<Position, Reread>,
    /// How the instance is made once every journal read is read again.
    pub(crate) opening: Option<Opening>,
    /// An evolve waiting for the adapter to pin the closed procedure it
    /// names: the program, and the receive it closes.
    pub(crate) evolving: Option<(String, Position)>,
    /// The ticket the instance's first effect takes when it is made from
    /// its entry: 0, or the next one at the cog's last evolve.
    pub(crate) start_ticket: Ticket,
    /// Whether its admission declared the program rests on its input; an
    /// evolve to another program or pin starts one that declared nothing.
    pub(crate) rests_on_input: bool,
    /// The sealed call under way: from its arrival to its reply, every row
    /// the cog writes is sealed under its key.
    pub(crate) sealing: Option<String>,
    /// The sealed rows its opening read, as the journal holds them, by
    /// position: what a resume opens. Never written to a checkpoint.
    pub(crate) sealed_rows: BTreeMap<Position, Row>,
    /// The sealed rows a resume asked to open and not yet opened.
    pub(crate) unopened: BTreeSet<Position>,
    /// The sealed calls of an ended cog of its family whose answers this
    /// cog withdrew for it: their keys are this cog's to destroy.
    pub(crate) sealed_for: BTreeSet<String>,
}
```

An opened cog makes its instance one of two ways, once every journal read
its rows recorded has been read again.

<a name="chunk-machine-opening"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-opening`</sub>

```rust {#machine-opening}
/// How an opened cog's instance is made: from its entry, replaying, or
/// from a checkpoint's snapshot, standing at its wait.
#[derive(Clone, Debug, PartialEq)]
pub(crate) enum Opening {
    Start,
    Restore { snapshot: Vec<u8>, waiting: Vec<Ticket> },
}
```

A root execution's id is the BLAKE3 of its admission's canonical bytes
(`x0k:implementation/platform/datum-cbor`), so a launcher that admits the
same program, input, handlers and nonce twice names the same execution,
and a journal whose admission does not hash to its id is refused.

<a name="chunk-machine-struct"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-struct`</sub>

```rust {#machine-struct}
/// The machine. `Send`, holds no thread, reads no clock, does no I/O.
pub struct Machine {
    pub(crate) adapters: BTreeMap<&'static str, AdapterCaps>,
    pub(crate) cogs: BTreeMap<CogSlot, Cog>,
    pub(crate) slots: BTreeMap<CogId, CogSlot>,
    pub(crate) next_cog: u64,
    /// The machine's capability counter, shared by every cog it runs.
    pub(crate) capabilities: Arc<AtomicU64>,
    pub(crate) checkpoint_every: Option<u64>,
    pub(crate) seeds_kept: bool,
    pub(crate) clock: Arc<AtomicU64>,
    /// Calls not yet answered, by the caller's effect identity.
    pub(crate) calls: BTreeMap<String, crate::invocation::Call>,
    /// Requests not yet handed to a receive, by the execution they reach,
    /// in the order they arrived: calls and inputs alike.
    pub(crate) queued: BTreeMap<CogId, VecDeque<crate::invocation::Queued>>,
    /// Each served execution's receives not yet answered: the cog and the
    /// attempt.
    pub(crate) listening: BTreeMap<CogId, Vec<(CogSlot, Position)>>,
    /// Joins not yet answered, by the execution joined: the joining cog,
    /// the join's first position and its attempt.
    pub(crate) joins: BTreeMap<CogId, Vec<(CogSlot, Position, Position)>>,
    /// Inputs from outside the machine whose outcomes are not yet reported,
    /// by the caller's id: the execution given each, the input, and its
    /// class.
    pub(crate) inputs: BTreeMap<String, (CogId, Datum, InputClass)>,
    /// The request of each input from outside that is a sealed call,
    /// sealed by the embedder, until a receive hears it.
    pub(crate) sealed_inputs: BTreeMap<String, Sealed>,
    /// For each execution holding an outcome a caller outside the machine
    /// waits on, the position a durability wait was asked for, so it is
    /// asked once.
    pub(crate) report_waits: BTreeMap<CogId, Position>,
    /// What pins a shape, when the embedder supplies one: with it,
    /// admission records each edge's answer type as a derivation.
    pub(crate) pinner: Option<Arc<dyn Pinner + Send + Sync>>,
}
```

<a name="chunk-machine-root-id"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-root-id`</sub>

```rust {#machine-root-id}
/// The id of a root execution: the BLAKE3 of its admission's identity
/// fields, in their canonical bytes (`effect-identity` §1).
pub fn root_id(admit: &AdmitBody) -> CogId {
    CogId::new(format!("b3:{}", blake3::hash(&admit_identity(admit).to_cbor()).to_hex()))
}
```

<a name="chunk-machine-directory"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-directory`</sub>

```rust {#machine-directory}
impl Machine {
    /// A machine that runs cogs on `adapters`.
    pub fn new(adapters: Vec<AdapterCaps>) -> Machine {
        Machine {
            adapters: adapters.into_iter().map(|caps| (caps.name, caps)).collect(),
            cogs: BTreeMap::new(),
            slots: BTreeMap::new(),
            next_cog: 0,
            capabilities: Arc::new(AtomicU64::new(0)),
            checkpoint_every: None,
            seeds_kept: false,
            clock: Arc::new(AtomicU64::new(0)),
            calls: BTreeMap::new(),
            queued: BTreeMap::new(),
            listening: BTreeMap::new(),
            joins: BTreeMap::new(),
            inputs: BTreeMap::new(),
            sealed_inputs: BTreeMap::new(),
            report_waits: BTreeMap::new(),
            pinner: None,
        }
    }

    /// Checkpoint a waiting cog once `rows` rows have been written since its
    /// last checkpoint, on adapters that write instances as bytes.
    pub fn checkpoint_every(&mut self, rows: u64) {
        self.checkpoint_every = Some(rows.max(1));
    }

    /// The embedder keeps every seed its load handler answers, under its
    /// pin, for as long as the journals that load it: from here on a load's
    /// row records the pin, and a resume loads the seed again.
    pub fn seeds_kept_by_pin(&mut self) {
        self.seeds_kept = true;
    }

    /// Pin shapes with `pinner` from here on, so admission records the
    /// answer type of each edge that writes its answers from one, and its
    /// answers that carry that type need no walk (`Install::resolve`).
    pub fn pin_shapes_with(&mut self, pinner: Arc<dyn Pinner + Send + Sync>) {
        self.pinner = Some(pinner);
    }

    /// Where `cog` stands, while the directory holds it.
    pub fn status(&self, cog: CogSlot) -> Option<&Status> {
        self.cogs.get(&cog).map(|cog| &cog.status)
    }

    /// The execution `cog` writes.
    pub fn cog_id(&self, cog: CogSlot) -> Option<&CogId> {
        self.cogs.get(&cog).map(|cog| &cog.cog_id)
    }

    /// The pin of the closed procedure `cog` runs, once its admission is
    /// written or read.
    pub fn closure(&self, cog: CogSlot) -> Option<&ClosurePin> {
        self.cogs.get(&cog).map(|cog| &cog.closure).filter(|closure| !closure.0.is_empty())
    }

    /// The install behind `handle` in `cog`'s table, when the machine
    /// minted it there.
    pub fn installed(&self, cog: CogSlot, handle: Handle) -> Option<&Install> {
        self.cogs.get(&cog)?.table.resolve(handle).map(|installed| &installed.install)
    }

    /// Every install in `cog`'s table, in the order the machine minted
    /// them, each with what its operations' two sides resolved to as recorded.
    pub fn installs(&self, cog: CogSlot) -> Vec<&Install> {
        self.cogs.get(&cog).map(|cog| cog.table.view().map(|(_, install)| install).collect()).unwrap_or_default()
    }

    /// The first positions of the cog's effects that recovery parked.
    pub fn parked(&self, cog: CogSlot) -> Vec<Position> {
        let Some(cog) = self.cogs.get(&cog) else { return Vec::new() };
        cog.issued.iter()
            .filter(|(_, issued)| cog.set.state(issued.ticket) == Some(&crate::set::State::Parked))
            .map(|(first, _)| *first)
            .collect()
    }

    /// The row of the arrival whose call's turn issued the effect `cog_id`
    /// first issued at `first`; `None` for an effect no call's turn issued
    /// ("The call whose turn performed an effect").
    pub fn call_of(&self, cog_id: &CogId, first: Position) -> Option<Position> {
        self.cogs.get(&self.cog_of(cog_id)?)?.call_of(first)
    }
}
```

## Admitting a cog

Admission enters the cog in the directory and has the adapter pin its
closed procedure (`Command::Close`); nothing is written until the adapter
answers. With the pin, the machine mints a handle for each install and
writes the `admit` row recording them and the pin; installing is a step
before the run, and the run never installs (`core-and-edges`, "Authority is
what a cog is handed"). Then the instance starts. An adapter that cannot pin
the procedure cannot run it either: the cog stops, and nothing is written. A
spawned child is closed the same way, once reading its journal finds none.

<a name="chunk-machine-enter"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-enter`</sub>

```rust {#machine-enter}
impl Machine {
    /// A cog the directory holds no execution for yet.
    pub(crate) fn enter(&mut self, cog_id: CogId, adapter: &'static str, budget: Budget) -> Result<CogSlot, AdmitRefused> {
        let (adapter, snapshots) = self.adapters.get_key_value(adapter).map(|(name, caps)| (*name, caps.snapshots))
            .ok_or_else(|| AdmitRefused::UnknownAdapter(adapter.to_string()))?;
        if self.slots.contains_key(&cog_id) {
            return Err(AdmitRefused::Running(cog_id));
        }
        let id = CogSlot(self.next_cog);
        self.next_cog += 1;
        self.slots.insert(cog_id.clone(), id);
        self.cogs.insert(id, Cog {
            cog_id, adapter, program: String::new(), input: Datum::Null, table: Table::default(), budget,
            set: Outstanding::default(), issued: BTreeMap::new(), attempts: BTreeMap::new(),
            tickets: BTreeMap::new(), withdrawals: BTreeMap::new(), checks: BTreeMap::new(), interrupts: BTreeMap::new(),
            replay: VecDeque::new(), unsettled: Vec::new(), head: 0, mclock: 0, clock: self.clock.clone(), spawned: None,
            closing: None, evolving: None, start_ticket: Ticket(0), rests_on_input: false, closure: ClosurePin::default(), parent: None, capabilities: self.capabilities.clone(), replied: BTreeMap::new(), replies: BTreeMap::new(),
            reading: BTreeSet::new(), unreadable: BTreeMap::new(), unmade: None, observed: false, heard_at: BTreeSet::new(), interrupting: None, reduce_at: None, reads: BTreeMap::new(), served: BTreeMap::new(), durable: None, gated: BTreeMap::new(),
            spent: Units::default(), handed: BTreeMap::new(), status: Status::Opening, snapshots, checkpoint_every: self.checkpoint_every,
            seeds_kept: self.seeds_kept,
            checkpointed: 0, last: None, snapshotting: None, arrivals: BTreeMap::new(), unacked: BTreeMap::new(),
            rereading: BTreeMap::new(), opening: None, withdrawn_answers: BTreeSet::new(),
            sealing: None, sealed_rows: BTreeMap::new(), unopened: BTreeSet::new(), sealed_for: BTreeSet::new(),
        });
        Ok(id)
    }
```

<a name="chunk-machine-install"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-install`</sub>

```rust {#machine-install}
    /// Mint a handle in `table` for each install, in order.
    pub(crate) fn install(&mut self, table: &mut Table, installs: Vec<Install>) -> Vec<Handle> {
        installs.into_iter().map(|install| {
            table.mint(install, CapabilityId(self.capabilities.fetch_add(1, Ordering::Relaxed) + 1))
        }).collect()
    }
```

<a name="chunk-machine-admit"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-admit`</sub>

```rust {#machine-admit}
    /// Admit a new execution: have the adapter pin its closed procedure,
    /// then install its handlers, write its `admit` row recording them and
    /// the pin, and start its instance.
    pub fn admit(&mut self, spec: CogSpec) -> Result<(CogSlot, Vec<Command>), AdmitRefused> {
        let caps = self.adapters.get(spec.adapter).ok_or_else(|| AdmitRefused::UnknownAdapter(spec.adapter.into()))?;
        if spec.contained && !caps.contains_crashes {
            return Err(AdmitRefused::NeedsContainment);
        }
        let mut installs = spec.installs.clone();
        for (at, install) in installs.iter_mut().enumerate() {
            let why = install.unfit().or_else(|| spec.installs[..at].iter().any(|held| held.name == install.name)
                .then(|| "another install holds the same name".to_string()))
                .or_else(|| install.resolve(self.pinner.as_deref().map(|pinner| pinner as &dyn Pinner)));
            if let Some(why) = why {
                return Err(AdmitRefused::Install { name: install.name.clone(), why });
            }
        }
        let admit = AdmitBody {
            program: spec.program.clone(), adapter: spec.adapter.to_string(), interpreter: spec.interpreter,
            input: spec.input.clone(), installs, nonce: spec.nonce, parent: None, closure: None,
            rests_on_input: spec.rests_on_input,
        };
        let id = self.enter(root_id(&admit), spec.adapter, spec.budget)?;
        let mut out = Vec::new();
        self.close(id, admit, &mut out);
        Ok((id, out))
    }

    /// Hold `admit` until the adapter pins the closed procedure it names.
    pub(crate) fn close(&mut self, id: CogSlot, admit: AdmitBody, out: &mut Vec<Command>) {
        let cog = self.cogs.get_mut(&id).expect("entered");
        out.push(Command::Close {
            cog: id, adapter: cog.adapter, program: admit.program.clone(), input: admit.input.clone(),
            installs: admit.installs.clone(),
        });
        cog.closing = Some(admit);
    }

    /// The adapter's answer to `Command::Close`: with the pin, admit the
    /// cog; without one, stop it, having written nothing.
    fn closed(&mut self, now: Now, id: CogSlot, closure: Result<ClosurePin, Fault>, out: &mut Vec<Command>) {
        if self.evolved(now, id, &closure, out) {
            return;
        }
        let Some(cog) = self.cogs.get_mut(&id) else { return };
        let Some(mut admit) = cog.closing.take() else { return };
        match closure {
            Ok(closure) => {
                admit.closure = Some(closure);
                self.begin(now, id, admit, out);
            }
            Err(fault) => cog.halt(id, Status::Stopped(format!("its procedure has no pin: {}", fault.0)), out),
        }
    }

    /// Install a new execution's handlers, write its `admit` row recording
    /// them and its closed procedure's pin, and start its instance.
    pub(crate) fn begin(&mut self, now: Now, id: CogSlot, admit: AdmitBody, out: &mut Vec<Command>) {
        let mut table = Table::default();
        self.install(&mut table, admit.installs.clone());
        let cog = self.cogs.get_mut(&id).expect("entered");
        cog.program = admit.program.clone();
        cog.input = admit.input.clone();
        cog.table = table;
        cog.closure = admit.closure.clone().unwrap_or_default();
        cog.rests_on_input = admit.rests_on_input;
        cog.append(now, Body::Admit(admit), out);
        cog.start(id, out);
    }
```

## The one entry point

Every event goes through `on`. Each arm hands the cog it names to the step
that event drives.

<a name="chunk-machine-on"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-on`</sub>

```rust {#machine-on}
    /// The one entry point for everything that happens to the machine.
    pub fn on(&mut self, now: Now, event: Event) -> Vec<Command> {
        let mut out = Vec::new();
        let waiting = self.waiting();
        match event {
            Event::Read { cog, rows, checkpoint } => self.opened(now, cog, rows, checkpoint, &mut out),
            Event::Closed { cog, closure } => self.closed(now, cog, closure, &mut out),
            Event::Durable { cog_id, upto } => {
                if let Some((id, cog)) = self.slots.get(&cog_id).and_then(|id| self.cogs.get_mut(id).map(|cog| (*id, cog))) {
                    cog.durable(id, upto, &mut out);
                }
            }
            Event::Stepped { cog, step } => self.with_cog(cog, &mut out, |cog, id, out| cog.stepped(now, id, step, out)),
            Event::Snapshotted { cog, at, bytes } =>
                self.with_cog(cog, &mut out, |cog, _, out| cog.snapshotted(at, bytes, out)),
            Event::Answered { cog, attempt, outcome, binding, recorded, typed } => {
                match self.cogs.get_mut(&cog) {
                    Some(held) if held.rereading.contains_key(&attempt) => held.reread(now, cog, attempt, outcome, recorded.as_ref(), &mut out),
                    _ => self.with_cog(cog, &mut out,
                        |cog, id, out| cog.answered(now, id, attempt, outcome, binding, recorded, typed, out)),
                }
            }
            Event::Arrived { cog, attempt, id, value } =>
                self.with_cog(cog, &mut out, |cog, slot, out| cog.arrived(now, slot, attempt, id, value, Heard::Inside, None, out)),
            Event::Probed { cog, attempt, probed } =>
                self.with_cog(cog, &mut out, |cog, id, out| cog.probed(now, id, attempt, probed, out)),
            // Whatever the cog's status: a caller may ask again of a cog that has ended.
            Event::ReplyRead { cog, at, row } => {
                if let Some(held) = self.cogs.get_mut(&cog) {
                    held.reply_read(at, row);
                }
            }
            Event::Opened { cog, opened } => {
                if let Some(held) = self.cogs.get_mut(&cog).filter(|held| held.status == Status::Opening) {
                    held.rows_opened(now, cog, opened, &mut out);
                }
            }
            Event::Revoked { cog, handle } => self.with_cog(cog, &mut out, |cog, _, out| cog.revoke(now, handle, out)),
            Event::Interrupt { cog, why, heard } => self.with_cog(cog, &mut out, |cog, _, _| cog.interrupt(why, heard)),
            Event::Stop { cog } => self.with_cog(cog, &mut out, |cog, id, out| cog.halt(id, Status::Stopped("stopped".into()), out)),
            Event::End { cog, why } =>
                self.with_cog(cog, &mut out, |cog, id, out| cog.ended_by(now, id, Ended::Closed(why), out)),
            Event::Failed { cog, why } => self.with_cog(cog, &mut out, |cog, id, out| cog.halt(id, Status::Stopped(why), out)),
        }
        self.route(now, &mut out);
        self.refuse_cycles(&waiting, &mut out);
        out
    }
```

<a name="chunk-machine-with-cog"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-with-cog`</sub>

```rust {#machine-with-cog}
    fn with_cog(&mut self, id: CogSlot, out: &mut Vec<Command>, act: impl FnOnce(&mut Cog, CogSlot, &mut Vec<Command>)) {
        if let Some(cog) = self.cogs.get_mut(&id) {
            if matches!(cog.status, Status::Running | Status::Waiting(_)) {
                act(cog, id, out);
            }
        }
    }
}
```

<a name="chunk-machine-answer"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-answer`</sub>

```rust {#machine-answer}
/// What a program hears for a final outcome: the effect's result, or why it
/// gave none.
fn heard_result(outcome: AttemptResult) -> Result<EffectResult, EffectFailure> {
    match outcome {
        AttemptResult::Returned(value) => Ok(EffectResult::of(value)),
        AttemptResult::Failed(failure) => Err(EffectFailure::Edge(failure)),
        AttemptResult::Refused(Refused::Revoked(handle)) => Err(EffectFailure::Revoked(handle)),
        AttemptResult::Refused(refused) => Err(EffectFailure::Refused(refused)),
        AttemptResult::NotSent(detail) => Err(EffectFailure::Edge(EdgeFailure::NotPerformed(detail))),
        AttemptResult::Unknown { detail, .. } => Err(EffectFailure::Edge(EdgeFailure::Unknown(detail))),
        // A resume opens a sealed answer before the program hears it.
        AttemptResult::Sealed { .. } =>
            Err(EffectFailure::Edge(EdgeFailure::Unknown("a sealed answer was not opened before it was heard".into()))),
    }
}
```

Appending stamps the row's `mclock`: one past the last row any of the
machine's cogs wrote, and no less than the clock reading the event
arrived with.

<a name="chunk-machine-append-start"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-append-start`</sub>

```rust {#machine-append-start}
impl Cog {
    /// Write `body` as the next row: the machine is the one writer, so it
    /// knows the position before the store does.
    pub(crate) fn append(&mut self, now: Now, body: Body, out: &mut Vec<Command>) -> Position {
        self.append_sealed(now, body, None, out)
    }

    /// `append`, for a row whose content `sealed` already holds sealed, as
    /// a sealed call's arrival does. A row the embedder is to seal stands
    /// as no checkpoint's head: the machine never holds it as written.
    pub(crate) fn append_sealed(&mut self, now: Now, body: Body, sealed: Option<Sealed>, out: &mut Vec<Command>) -> Position {
        self.append_marked(now, body, sealed.map_or(crate::sealed::Marked::ByRow, crate::sealed::Marked::Sealed), out)
    }

    /// `append`, sealing the row as `marked` says.
    pub(crate) fn append_marked(&mut self, now: Now, body: Body, marked: crate::sealed::Marked, out: &mut Vec<Command>) -> Position {
        let position = self.head;
        self.head += 1;
        let last = self.clock.load(Ordering::Relaxed).max(self.mclock);
        self.mclock = (last + 1).max(now.0);
        self.clock.fetch_max(self.mclock, Ordering::Relaxed);
        let (row, seal) = self.as_written(Row { mclock: self.mclock, body, sealed: None }, marked);
        self.last = seal.is_none().then(|| row.clone());
        out.push(Command::Append { cog_id: self.cog_id.clone(), position, row, seal });
        position
    }

    pub(crate) fn start(&mut self, id: CogSlot, out: &mut Vec<Command>) {
        out.push(Command::Start {
            cog: id, adapter: self.adapter, program: self.program.clone(), input: self.input.clone(),
            table: self.table.clone(), next: self.start_ticket,
        });
        let armed = self.armed();
        out.push(Command::Run { cog: id, resume: Resume::Begin, slice: self.next_slice(), armed });
        self.status = Status::Running;
    }
```

A slice that runs out writes nothing: the cog is commanded to run again,
behind every cog already commanded to run. That is the whole scheduler.
The embedder carries runs out in the order they are commanded, and slicing
keeps any one cog from holding a worker past its slice, so a cog that
computes forever shares the workers with the rest.

<a name="chunk-machine-run-halt"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-run-halt`</sub>

```rust {#machine-run-halt}
    /// Run the instance again, under the next slice. The embedder carries
    /// runs out in the order they are commanded, so a cog whose slice ran
    /// out runs again only after every cog commanded to run before it:
    /// round-robin over the runnable cogs.
    pub(crate) fn run(&mut self, id: CogSlot, resume: Resume, out: &mut Vec<Command>) {
        self.status = Status::Running;
        let armed = self.armed();
        out.push(Command::Run { cog: id, resume, slice: self.next_slice(), armed });
    }

    /// While the program replays toward an interrupt its record pins at a
    /// reduction, that reduction and why: taken off the replay here, since
    /// the instance, armed with it, answers it wherever its run reaches it.
    fn armed(&mut self) -> Option<(u64, String)> {
        let front = *self.replay.front()?;
        let (_, why, reduce) = self.interrupts.get(&front)?;
        let armed = ((*reduce)?, why.clone());
        self.replay.pop_front();
        self.interrupts.remove(&front);
        Some(armed)
    }

    /// What the next run may spend: the budget's next slice, and, while the
    /// program replays toward an interrupt its record holds, no more than
    /// takes it to the spend the interrupt was taken at.
    fn next_slice(&self) -> Units {
        let mut slice = self.budget.next_slice(&self.spent);
        if let Some((upto, _, None)) = self.replay.front().and_then(|front| self.interrupts.get(front)) {
            slice.cut_to(upto, &self.spent);
        }
        slice
    }

    pub(crate) fn halt(&mut self, id: CogSlot, status: Status, out: &mut Vec<Command>) {
        let ended = match &status {
            Status::Ended(ended) => Some(ended.clone()),
            _ => None,
        };
        self.status = status;
        out.push(Command::Release { cog: id, ended });
    }
```

A step is its issues and withdrawals, in order, then its stop. After the
ops of a step, recovery settles what the journal left unanswered, once the
program has caught up with its record
(`x0k:implementation/platform/runtime-recovery`). A slice that ran out
with a unit's total spent ends the cog `Exhausted`.

<a name="chunk-machine-stepped"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-stepped`</sub>

```rust {#machine-stepped}
    fn stepped(&mut self, now: Now, id: CogSlot, step: Step, out: &mut Vec<Command>) {
        self.spent = self.spent.plus(&step.spent);
        self.reduce_at = step.reduce;
        for op in step.ops {
            let done = match op {
                Op::Issue { ticket, handle, op, arg } => self.issue(now, id, ticket, handle, op, arg, out),
                Op::Withdraw { ticket } => self.withdraw(now, id, ticket, out),
            };
            if let Err(refused) = done {
                return self.halt(id, Status::Refused(refused), out);
            }
        }
        self.settle_once_caught_up(now, id, out);
        match step.then {
            Then::Wait { on } => self.wait(id, on, out),
            Then::Check { on } => self.check(now, id, on, out),
            Then::Exhausted => match self.budget.spent_unit(&self.spent) {
                Some(unit) => self.end(now, id, Ended::Exhausted(unit), out),
                None => match self.interrupt_due(now, out) {
                    Ok(Some(why)) => self.run(id, Resume::Interrupted { why }, out),
                    Ok(None) => self.run(id, Resume::Continue, out),
                    Err(diverged) => self.halt(id, Status::Refused(diverged), out),
                },
            },
            Then::Finished(value) => self.end(now, id, Ended::Value(value), out),
            Then::Faulted(fault) => {
                if !self.rolled_back(now, id, &fault.0, out) {
                    self.end(now, id, Ended::Faulted(fault.0), out);
                }
            }
        }
    }

    /// Once the program has made its recorded effects again, settle every
    /// effect it left without a final answer and did not withdraw. Waiting
    /// until then lets a withdrawal the crash cut off be made again first.
    pub(crate) fn settle_once_caught_up(&mut self, now: Now, id: CogSlot, out: &mut Vec<Command>) {
        if !self.replay.is_empty() {
            return;
        }
        for first in std::mem::take(&mut self.unsettled) {
            self.settle(now, id, first, out);
        }
    }
}
```

## Interrupting a run

A program running a term it did not write, as the REPL session runs a
form, may run it forever: a slice stops it for a moment and the next
slice goes on. Only the machine sees where a run can be stopped, at the
end of a slice, so stopping one is the machine's to do (`machine-of-cogs`
§6): someone outside asks it to interrupt the cog, and at the end of the
slice that is running it sets the instance going interrupted, and the
reduction its adapter holds apart answers that it has no stop. The
program goes on; only the term it ran is stopped.

When an interrupt was taken is the outside world's, so it is written, as
an `input` row (`execution-journal` §1). What pins it is what the program
can observe of it: which of its reductions answered that it had no stop,
counted from the last time the program heard anything. No jet changes that
count, while a jet changes how many steps reach it, so a replay under a
build that jets other laws arms the instance with that reduction before it
runs on, and the instance answers it interrupted wherever its run reaches
it. The row keeps what the cog had spent as well. An adapter that runs no
reduction apart counts none; its interrupts are pinned by that spend: a
replay runs the program to exactly it and sets it going interrupted there,
and a replay that has spent past it has diverged. A row written before
reductions were counted carries no count and replays by spend.

An interrupt is aimed at what its asker saw the cog hear: one that comes
after the cog has heard something more is dropped, and so is one still
waiting when the cog hears anything more. A REPL that interrupts the form
it saw running never stops the next one. A cog that has ended has
nothing to interrupt, and neither does one whose runs are not bounded,
since its slice never ends; an interrupt waits on it, written nowhere,
until the cog hears something more.

<a name="chunk-machine-interrupt"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-interrupt`</sub>

```rust {#machine-interrupt}
impl Cog {
    /// An interrupt asked for, aimed past `heard`: held until the end of
    /// the slice the cog is running, unless the cog has heard past it.
    pub(crate) fn interrupt(&mut self, why: String, heard: Option<Position>) {
        let last = self.heard_at.last().copied();
        if matches!(self.status, Status::Ended(_)) || heard.is_some_and(|heard| last > Some(heard)) {
            return;
        }
        self.interrupting = Some(why);
    }

    /// The interrupt a run that spent its slice is set going under, if any.
    /// While the program replays, it is the one its record holds at this
    /// spend, and past that spend the replay has diverged. Once it has
    /// caught up, it is the one asked for, written now at what the cog has
    /// spent in the units its runs are bounded by.
    fn interrupt_due(&mut self, now: Now, out: &mut Vec<Command>) -> Result<Option<String>, OpenRefused> {
        let spent = |unit: &String| self.spent.0.get(unit).copied().unwrap_or(0);
        if let Some(&front) = self.replay.front() {
            let Some((upto, why, None)) = self.interrupts.get(&front) else { return Ok(None) };
            if upto.0.iter().any(|(unit, upto)| spent(unit) > *upto) {
                return Err(OpenRefused::Diverged { at: front });
            }
            if !upto.0.iter().all(|(unit, upto)| spent(unit) == *upto) {
                return Ok(None);
            }
            let why = why.clone();
            self.replay.pop_front();
            self.interrupts.remove(&front);
            return Ok(Some(why));
        }
        let Some(why) = self.interrupting.take() else { return Ok(None) };
        let bounded = self.budget.next_slice(&Units::default());
        let upto = Units(bounded.0.keys().map(|unit| (unit.clone(), spent(unit))).collect());
        let reduce = self.reduce_at;
        let at = self.append(now, Body::Input(InputBody::Interrupted { spent: upto, why: why.clone(), reduce }), out);
        self.heard_at.insert(at);
        self.unmade = Some(at);
        Ok(Some(why))
    }
}
```

## Issuing an effect

While the program replays, an issue is matched against the next recorded
effect: same ticket, handle, operation, and argument bytes. A mismatch means
the program is not the one recorded, or not deterministic over its answers,
and the cog is refused rather than allowed to write a history the journal
does not hold. Once the queue is empty the issue is live: its `eff` row is
written first, whatever comes of it, and an effect the machine refuses — a
handle it never minted, a capability revoked before the issue, an
operation the interface does not declare, an operation declared above a
query in the turn of a read, an argument out of the operation's shape, an
argument outside a scope the grant holds for it, one more than the bound
on outstanding effects — is answered with its refusal rather than
performed. Whatever the handler is, a live edge, a test double or a tape,
it never hears of a refused request: authority is checked before any
handler. A read's turn runs from the arrival, on one of the cog's
receives, of an input its caller declared a read (`InputClass::Read`), to
the cog's next receive; the cog's own receives and replies are its turn's
frame and are not held to it. Each is decided by what
stood at the issue's position: the bound counts effects issued and neither
heard nor withdrawn in this run, a revocation counts from its own row, and
a read's turn from its arrival's row, which records that its caller
declared it a read, so a replaying program meets the same refusal at the
same issue; if the
crash cut it off before its refusal was written, the refusal is written then.

A program that declared it rests on its input
(`x0k:implementation/platform/runtime-evolve`, "The boundary") issues its
receive first from its entry. A live first issue that is anything else
stops the cog as diverged before its row is written, so a resume that
starts such a program fresh never makes its first effect a second time.

<a name="chunk-machine-issue"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-issue`</sub>

```rust {#machine-issue}
impl Cog {
    /// Why the machine answers the issue at `at` itself, before any
    /// handler: a handle it never minted, a capability revoked before it, an
    /// operation the interface does not declare, an operation above a query
    /// in the turn of a read, an argument out of shape, an argument outside
    /// the grant's scopes, or the bound on outstanding effects. Each is
    /// decided by what stood at `at`: the count the bound counts rises with
    /// every issue and falls with every hearing and withdrawal, a revocation
    /// counts from its row, and a read's turn from its arrival's row, so a
    /// replaying program meets the same refusal at the same issue.
    pub(crate) fn refusal(&self, handle: Handle, op: &OpName, arg: &Datum, at: Position) -> Option<Refused> {
        let cap = self.budget.outstanding.unwrap_or(u32::MAX);
        let Some(installed) = self.table.resolve(handle) else { return Some(Refused::NoSuchHandle(handle)) };
        let misfit = || installed.misfit_argument(op, arg);
        if installed.revoked.is_some_and(|revoked| revoked < at) {
            return Some(Refused::Revoked(handle));
        }
        let Some(declared) = installed.install.ops.get(op) else {
            return Some(Refused::NotAnOperation { handle, op: op.0.clone() });
        };
        let serves = matches!(installed.install.handler, HandlerRef::Machine(MachineHandler::Serve));
        // A replayed issue is refused by the seal it was issued under.
        let sealing = self.issued.get(&at).map_or(self.sealing.as_deref(), |issued| issued.sealed.as_deref());
        if let Some(refused) = self.sealed_turn_refusal(&installed.install.handler, op, arg, sealing) {
            return Some(refused);
        }
        if !serves && declared.side_effect() > EffectCeiling::ReadOnly && self.in_read_turn(at) {
            return Some(Refused::PastCeiling {
                op: op.0.clone(), class: declared.side_effect(), ceiling: EffectCeiling::ReadOnly });
        }
        if let Some(fails) = misfit() {
            return Some(Refused::Unshaped { op: op.0.clone(), fails });
        }
        if let Some(outside) = installed.install.outside_scope(op, arg) {
            return Some(outside);
        }
        if self.issued.values().filter(|issued| issued.counted).count() >= cap as usize {
            return Some(Refused::OverOutstanding { cap });
        }
        None
    }

    /// One issue: matched against its recorded row while the program
    /// replays, else written, checked, and performed or refused. A replayed
    /// issue the crash cut off before its refusal was written is refused now.
    #[allow(clippy::too_many_arguments)]
    fn issue(&mut self, now: Now, id: CogSlot, ticket: Ticket, handle: Handle, op: OpName, arg: Datum,
        out: &mut Vec<Command>) -> Result<(), OpenRefused> {
        if let Some(first) = self.replay.pop_front() {
            let refused = self.refusal(handle, &op, &arg, first);
            let same = self.issued.get(&first).is_some_and(|issued| issued.ticket == ticket
                && issued.handle == handle && issued.tag.op == op && issued.arg.to_cbor() == arg.to_cbor());
            if !same {
                return Err(OpenRefused::Diverged { at: first });
            }
            self.issued.get_mut(&first).expect("matched above").counted = true;
            let unanswered = self.issued[&first].attempts.iter().all(|attempt| attempt.outcome.is_none());
            if let (Some(refused), true) = (refused, unanswered) {
                self.unsettled.retain(|at| *at != first);
                self.record(now, id, first, AttemptResult::Refused(refused), None, None, false, out);
            }
            return Ok(());
        }
        if ticket != self.set.next_ticket() {
            return Err(OpenRefused::Ticket { issued: ticket, next: self.set.next_ticket() });
        }
        let refused = self.refusal(handle, &op, &arg, self.head);
        if let Some(Refused::Unshaped { fails, .. }) = &refused {
            self.notice_where_total(handle, &op, &arg, true, fails, out);
        }
        let installed = self.table.resolve(handle);
        let declared = installed.and_then(|installed| installed.install.ops.get(&op));
        let interface = installed.map_or(InterfacePin(String::new()), |installed| installed.install.interface.clone());
        let class = declared.map_or(DurabilityClass::WorldChanging, |declared| declared.durability());
        let serves = matches!(installed.map(|installed| &installed.install.handler), Some(HandlerRef::Machine(MachineHandler::Serve)));
        let receives = serves && op.0 == "next";
        if self.rests_on_input && ticket == self.start_ticket && !receives {
            return Err(OpenRefused::Diverged { at: self.head });
        }
        let tag = Tag { interface, op };
        let body = EffBody { tag: tag.clone(), handle: Some(handle), arg: arg.clone(), class, attempt_of: None };
        let sealed = self.sealing.clone();
        let first = self.append(now, Body::Eff(body), out);
        let ticket = self.set.issue();
        self.attempts.insert(first, first);
        self.tickets.insert(ticket, first);
        self.issued.insert(first, Issued {
            ticket, tag, handle, arg, class, attempts: vec![Attempt { at: first, outcome: None }], withdrawn: false,
            counted: true, sealed,
        });
        if receives {
            if std::mem::take(&mut self.observed) {
                self.unmade = Some(first);
            }
        } else if !serves {
            self.observed = true;
        }
        match refused {
            None => self.perform_when_durable(now, id, first, first, out),
            Some(refused) => self.record(now, id, first, AttemptResult::Refused(refused), None, None, false, out),
        }
        Ok(())
    }
```

## Withdrawing and checking

A withdrawal is itself an effect, on the machine's own interface: an `eff`
row naming the effect withdrawn, then, at once, its answer saying what came
of it, and beside the answer, what withdrawing it means. An attempt still
waiting for its row to be durable is never performed; one already handed
to its handler gets a `Cancel`, which ends
the waiting and never an action already begun (`execution-journal` §1). An
answer that lands afterwards is recorded and never heard.

What withdrawing means is each operation's to say, beside its classes
(`operation-surface` §12):
- **cancelled:** the handler stops it, and nothing happened;
- **best effort:** it may still complete, and its late answer is recorded,
  never heard;
- **unknown:** how far it got cannot be known, so it is surfaced to its
  owner and never asked again.

A read changes nothing, so withdrawing one cancels it without its saying
so. The machine's own handlers say it themselves: a call to another cog, a
spawn and an egress are best effort, and the rest are cancelled. An act
that says nothing cannot be withdrawn. Its withdrawal is answered
`not-withdrawable`, and the effect stays outstanding for the program to
hear or withdraw no further. Beside every other withdrawal's answer the
row records the meaning that applied, so the journal says which while the
answer stays what it was. A replay decides from the
same declaration, and the outstanding set hears a recorded withdrawal only
where the replay makes it. A wait the program made before withdrawing
hears what it heard.

A wait hears a failure the way it hears any final answer. Whether a
failure ends a race is the program's to decide: one that races several
effects routes a failure as it routes any answer, and withdraws the rest
when it chooses.

<a name="chunk-machine-withdraw"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-withdraw`</sub>

```rust {#machine-withdraw}
    /// One withdrawal: an effect on the machine's own interface, its `eff`
    /// row naming the effect withdrawn and its answer, written at once,
    /// saying what came of it and what withdrawing it means. An attempt
    /// still waiting for durability is never performed; one being performed
    /// is cancelled where it can be. An act that says nothing of
    /// withdrawing it stays outstanding.
    fn withdraw(&mut self, now: Now, id: CogSlot, ticket: Ticket, out: &mut Vec<Command>) -> Result<(), OpenRefused> {
        let first = self.tickets.get(&ticket).copied();
        if let Some(recorded) = self.replay.pop_front() {
            return match self.withdrawals.get(&recorded).copied() {
                Some(withdrew) if Some(withdrew) == first => {
                    if self.withdrawal_of(withdrew).is_some() {
                        self.set.withdraw(ticket);
                        if let Some(issued) = self.issued.get_mut(&withdrew) {
                            issued.counted = false;
                        }
                    }
                    Ok(())
                }
                _ => Err(OpenRefused::Diverged { at: recorded }),
            };
        }
        let Some(first) = first else { return Err(OpenRefused::Ticket { issued: ticket, next: self.set.next_ticket() }) };
        let tag = Tag { interface: InterfacePin(MACHINE_INTERFACE.into()), op: OpName("withdraw".into()) };
        let body = EffBody { tag, handle: None, arg: Datum::Integer(first.into()), class: DurabilityClass::ReadLocal,
            attempt_of: None };
        let at = self.append(now, Body::Eff(body), out);
        self.withdrawals.insert(at, first);
        // An act that says nothing of what withdrawing it means stays
        // outstanding, and the row says so.
        let Some(withdrawal) = self.withdrawal_of(first) else {
            let answer = Datum::Map([("withdrawn".to_string(), Datum::Text("not-withdrawable".into()))].into_iter().collect());
            let body = ResultBody { answers: at, outcome: AttemptResult::Returned(answer), binding: None, recorded: None,
                by_probe: false, closure: self.closure.clone() };
            self.append(now, Body::EffResult(body), out);
            return Ok(());
        };
        let came = match self.set.withdraw(ticket) {
            None => "not-outstanding",
            Some(State::Arrived { .. }) => "answered-unheard",
            Some(State::Open | State::Parked) => {
                let gated: Vec<Position> = self.gated.iter().filter(|(_, of)| **of == first).map(|(at, _)| *at).collect();
                for attempt in &gated {
                    self.gated.remove(attempt);
                }
                let latest = self.issued[&first].attempts.last().map(|attempt| (attempt.at, attempt.outcome.is_none()));
                match latest {
                    Some((_, true)) if !gated.is_empty() => "never-performed",
                    Some((attempt, true)) => {
                        let handler = self.table.resolve(self.issued[&first].handle)
                            .map(|installed| installed.install.handler.clone());
                        if let Some(handler) = handler {
                            out.push(Command::Cancel { cog: id, attempt, handler });
                        }
                        "cancel-sent"
                    }
                    _ => "not-performing",
                }
            }
        };
        if let Some(issued) = self.issued.get_mut(&first) {
            issued.withdrawn = true;
            issued.counted = false;
        }
        let answer = Datum::Map([("withdrawn".to_string(), Datum::Text(came.into()))].into_iter().collect());
        let recorded = Datum::Map([("withdrawal".to_string(), Datum::Text(withdrawal.as_str().into()))].into_iter().collect());
        let body = ResultBody { answers: at, outcome: AttemptResult::Returned(answer), binding: None, recorded: Some(recorded),
            by_probe: false, closure: self.closure.clone() };
        self.append(now, Body::EffResult(body), out);
        Ok(())
    }

    /// What withdrawing the effect first issued at `first` means: its
    /// handler's own for the machine's handlers, its operation's
    /// declaration for an edge. `None` when it cannot be withdrawn.
    pub(crate) fn withdrawal_of(&self, first: Position) -> Option<Withdrawal> {
        let issued = self.issued.get(&first)?;
        let installed = self.table.resolve(issued.handle)?;
        match &installed.install.handler {
            HandlerRef::Machine(handler) => Some(handler.withdrawal()),
            HandlerRef::Edge(_) => installed.install.ops.get(&issued.tag.op).and_then(|declared| declared.withdrawal()),
        }
    }
```

A check writes an `input` row naming the effects it asked about and those
whose answers had arrived unheard. Its position is what matters: it pins
where, among the arrivals, the check happened. A replaying check is handed
the answer its row recorded.

<a name="chunk-machine-check"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-check`</sub>

```rust {#machine-check}
    /// A check: which named effects have answers the program has not heard,
    /// written as an `input` row whose position pins where in arrival order
    /// it happened. A replayed check hands back what its row recorded.
    fn check(&mut self, now: Now, id: CogSlot, on: Vec<Ticket>, out: &mut Vec<Command>) {
        let firsts: Vec<Position> = on.iter().filter_map(|ticket| self.tickets.get(ticket).copied()).collect();
        let ticket_of = |cog: &Cog, at: &Position| cog.issued.get(at).map(|issued| issued.ticket);
        if let Some(recorded) = self.replay.pop_front() {
            return match self.checks.remove(&recorded) {
                Some((named, ready)) if named == firsts => {
                    let tickets = ready.iter().filter_map(|at| ticket_of(self, at)).collect();
                    self.run(id, Resume::Ready { tickets }, out);
                }
                _ => self.halt(id, Status::Refused(OpenRefused::Diverged { at: recorded }), out),
            };
        }
        match self.set.ready(&on) {
            Ok(tickets) => {
                let ready = tickets.iter().filter_map(|ticket| self.tickets.get(ticket).copied()).collect();
                self.append(now, Body::Input(InputBody::Check { on: firsts, ready }), out);
                self.run(id, Resume::Ready { tickets }, out);
            }
            Err(refused) => self.run(id, Resume::Refused(refused), out),
        }
    }
```

A world-changing attempt waits for its row to be durable; a read or a
reproducible local write is performed at once (`effect-identity` §3).

<a name="chunk-machine-perform"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-perform`</sub>

```rust {#machine-perform}
    /// A world-changing attempt waits for its `eff` row to be durable; any
    /// other is performed at once. The machine's clock answers inline, with
    /// the time the event that issued the read arrived with.
    pub(crate) fn perform_when_durable(&mut self, now: Now, id: CogSlot, first: Position, attempt: Position,
        out: &mut Vec<Command>) {
        if self.handler_of(first) == Some(&HandlerRef::Machine(MachineHandler::Clock)) {
            let time = AttemptResult::Returned(Datum::Integer(now.0.into()));
            return self.record(now, id, attempt, time, None, None, false, out);
        }
        if self.issued[&first].class.waits() && self.durable.is_none_or(|durable| durable < attempt) {
            self.gated.insert(attempt, first);
            out.push(Command::WaitDurable { cog_id: self.cog_id.clone(), position: attempt });
        } else {
            out.push(self.perform(id, first, attempt, false));
        }
    }

    /// The handler the effect first issued at `first` was issued to.
    pub(crate) fn handler_of(&self, first: Position) -> Option<&HandlerRef> {
        self.table.resolve(self.issued.get(&first)?.handle).map(|installed| &installed.install.handler)
    }

    /// Whether the effect first issued at `first` is one of the cog's
    /// receives or replies.
    pub(crate) fn serves(&self, first: Position) -> bool {
        matches!(self.handler_of(first), Some(HandlerRef::Machine(MachineHandler::Serve)))
    }

    /// The arrival whose turn an issue at `at` is in: the last arrival on
    /// one of the cog's receives before `at`, when the cog issued no receive
    /// between them.
    fn served_turn(&self, at: Position) -> Option<(Position, &Served)> {
        let (&arrived, served) = self.served.range(..at).next_back()?;
        let received = self.issued.range(arrived + 1..at).any(|(first, issued)| issued.tag.op.0 == "next" && self.serves(*first));
        (!received).then_some((arrived, served))
    }

    /// Whether an issue at `at` is in the turn of a read: after the last
    /// arrival on one of the cog's receives before `at`, which its caller
    /// declared a read, and before the cog's next receive.
    fn in_read_turn(&self, at: Position) -> bool {
        self.served_turn(at).is_some_and(|(_, served)| served.read)
    }

    /// The arrival of the call whose turn the effect first issued at
    /// `first` was issued in: the turn's arrival, when it opened a turn of
    /// its own and the call was not replied to, nor rolled back, before
    /// `first`. `None` for an effect no call's turn issued: one issued
    /// before the cog's first receive, after the call's reply or its
    /// rollback or the cog's next receive, or after an arrival that came
    /// while the cog ran, waited on anything else or held an earlier call.
    pub(crate) fn call_of(&self, first: Position) -> Option<Position> {
        let (arrived, served) = self.served_turn(first)?;
        let (id, _) = self.arrivals.iter().find(|(_, at)| **at == arrived)?;
        let ended = self.replied.get(id).is_some_and(|replied| *replied < first);
        (served.opens_turn && !ended).then_some(arrived)
    }

    /// Whether the effect first issued at `first` is an operation an edge's
    /// interface declares answered by reference.
    pub(crate) fn by_reference_of(&self, first: Position) -> bool {
        let Some(issued) = self.issued.get(&first) else { return false };
        self.table.resolve(issued.handle).is_some_and(|installed| matches!(installed.install.handler, HandlerRef::Edge(_))
            && installed.install.ops.get(&issued.tag.op).is_some_and(x0k_runtime_contract::Declaration::by_reference))
    }

    pub(crate) fn perform(&self, id: CogSlot, first: Position, attempt: Position, probe: bool) -> Command {
        let issued = &self.issued[&first];
        let handler = self.table.resolve(issued.handle).map(|installed| installed.install.handler.clone())
            .expect("an admitted effect names an installed handle");
        let effect = EffectName { cog_id: self.cog_id.clone(), first };
        let (tag, arg) = (issued.tag.clone(), issued.arg.clone());
        if probe {
            Command::Probe { cog: id, effect, attempt, handler, tag, arg }
        } else {
            let again = self.rereading.get(&attempt).and_then(Reread::again);
            Command::Perform { cog: id, effect, attempt, handler, tag, arg, again }
        }
    }
```

<a name="chunk-machine-durable"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-durable`</sub>

```rust {#machine-durable}
    fn durable(&mut self, id: CogSlot, upto: Position, out: &mut Vec<Command>) {
        self.durable = Some(self.durable.map_or(upto, |durable| durable.max(upto)));
        let durable_arrivals: Vec<Position> = self.unacked.range(..=upto).map(|(at, _)| *at).collect();
        for at in durable_arrivals {
            if let Some((channel, message)) = self.unacked.remove(&at) {
                out.push(Command::Acknowledge { cog: id, channel, id: message });
            }
        }
        let released: Vec<(Position, Position)> = self.gated.range(..=upto).map(|(at, first)| (*at, *first)).collect();
        for (attempt, first) in released {
            self.gated.remove(&attempt);
            out.push(self.perform(id, first, attempt, false));
        }
    }
```

## Hearing

A wait hears by the rule, or the cog waits. When a final answer arrives for
an effect a waiting cog names, the wait is tried again, which hears it.

Once the program has heard an effect, its answer is never handed to the
program again: a replay hands it again from its row, and a restored
instance stands past it. So the cog lets go of the answer's value, keeping
what it came to (returned, failed, refused), and of an edge effect's
argument. What it reads after the program has heard stays:
- a receive's argument, the state a rolled-back or evolved call stands at
  again, and its request's caller, whom that call is answered;
- whom a reply went to, which a caller who asks again is answered by; the
  reply's value is read back from its row (see "Calls between cogs");
- a spawn's argument, which adopts its child on open.
A replay hears as the live run did, so a cog resumed from its first row
lets go of the same. The cog, and every checkpoint of it, grows by a small
constant per effect, never by what an answer or an argument held. What
remains (each effect's position, tag and handle, and the arrivals and
reply positions kept for callers who ask again) grows with the cog's
history, by a constant per effect however large its answers and replies.

<a name="chunk-machine-wait"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-wait`</sub>

```rust {#machine-wait}
    /// Hear by the visibility rule, or wait until something named arrives.
    pub(crate) fn wait(&mut self, id: CogSlot, on: Vec<Ticket>, out: &mut Vec<Command>) {
        match self.set.hear(&on) {
            Ok(Some((ticket, outcome))) => {
                if let Some(first) = self.tickets.get(&ticket).copied() {
                    self.heard(first);
                }
                self.run(id, Resume::Heard { ticket, result: heard_result(outcome) }, out)
            }
            Ok(None) => {
                self.status = Status::Waiting(on);
                self.checkpoint(id, out);
            }
            Err(refused) => self.run(id, Resume::Refused(refused), out),
        }
    }

    /// The program has heard the effect first issued at `first`: no longer
    /// counted as outstanding, and let go of what nothing reads now. Its
    /// answers keep what they came to and none of their values, but a
    /// receive's caller; its argument goes, but a receive's and a spawn's,
    /// and of a reply's, all but whom it went to: its row holds its value.
    fn heard(&mut self, first: Position) {
        let kept = match self.handler_of(first) {
            Some(HandlerRef::Machine(MachineHandler::Serve)) => Some(self.issued[&first].tag.op.0 == "next"),
            Some(HandlerRef::Machine(MachineHandler::Spawn)) => Some(false),
            _ => None,
        };
        let Some(issued) = self.issued.get_mut(&first) else { return };
        issued.counted = false;
        if kept.is_none() {
            issued.arg = Datum::Null;
        } else if issued.tag.op.0 == "reply" {
            if let Datum::Map(reply) = std::mem::take(&mut issued.arg) {
                issued.arg = Datum::Map(reply.into_iter().filter(|(name, _)| name == "to").collect());
            }
        }
        for attempt in &mut issued.attempts {
            if let Some(AttemptResult::Returned(value)) = &mut attempt.outcome {
                *value = match (kept, std::mem::take(value)) {
                    (Some(true), Datum::Map(request)) => Datum::Map(request.into_iter().filter(|(name, _)| name == "from").collect()),
                    _ => Datum::Null,
                };
            }
        }
    }
```

<a name="chunk-machine-record"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-record`</sub>

```rust {#machine-record}
    /// Write what attempt `attempt` came to, an answer held to its shape; a
    /// final outcome arrives in the set and may wake the cog.
    #[allow(clippy::too_many_arguments)]
    pub(crate) fn record(&mut self, now: Now, id: CogSlot, attempt: Position, outcome: AttemptResult, binding: Option<Binding>,
        recorded: Option<Datum>, by_probe: bool, out: &mut Vec<Command>) {
        self.record_typed(now, id, attempt, outcome, binding, recorded, by_probe, None, out);
    }

    /// `record`, for an answer its handler wrote from the type `typed`
    /// spells, when it wrote it from one.
    #[allow(clippy::too_many_arguments)]
    fn record_typed(&mut self, now: Now, id: CogSlot, attempt: Position, outcome: AttemptResult, binding: Option<Binding>,
        recorded: Option<Datum>, by_probe: bool, typed: Option<&Datum>, out: &mut Vec<Command>) {
        let first = self.attempts[&attempt];
        let heard = self.shaped_answer(first, outcome, binding.as_ref(), typed, out);
        let (heard, written, recorded) = self.referenced(first, heard, recorded);
        let cost = crate::budget::recorded_units(recorded.as_ref(), "cost");
        let body = ResultBody { answers: attempt, outcome: written.clone(), binding, recorded, by_probe,
            closure: self.closure.clone() };
        let row = self.append(now, Body::EffResult(body), out);
        // A sealed call's answer is held by its kind; its row holds the rest.
        let written = self.held_sealed(first, written);
        if !self.charge(now, id, &cost, out) {
            self.arrive_at(id, first, attempt, row, written, heard, out);
        }
    }

    /// What the program hears of an answer, what its row records, and what
    /// is recorded beside it. A journal read and a kept seed are recorded
    /// as their references. An answer to an operation declared answered by
    /// reference is recorded as the reference its handler named beside it,
    /// under `reference`, with the answer's digest, and the reference
    /// leaves what is recorded beside the outcome. An answer whose handler
    /// named no reference fails.
    fn referenced(&self, first: Position, heard: AttemptResult, recorded: Option<Datum>)
        -> (AttemptResult, AttemptResult, Option<Datum>) {
        if !self.by_reference_of(first) {
            let written = self.recorded_reference(first, &heard).map_or_else(|| heard.clone(), AttemptResult::Returned);
            return (heard, written, recorded);
        }
        let AttemptResult::Returned(answer) = &heard else { return (heard.clone(), heard, recorded) };
        // The digest its edge gives, keyed where the answer must not be guessed from it.
        let digest = digest_given(recorded.as_ref(), answer);
        let mut beside = match recorded {
            Some(Datum::Map(fields)) => fields,
            _ => BTreeMap::new(),
        };
        let (reference, _) = (beside.remove("reference"), beside.remove("answer_digest"));
        let beside = (!beside.is_empty()).then_some(Datum::Map(beside));
        let Some(reference) = reference else {
            let failed = AttemptResult::Failed(EdgeFailure::Refused(format!(
                "{} is declared answered by reference, and its handler named no reference beside its answer",
                self.issued[&first].tag.op.0)));
            return (failed.clone(), failed, beside);
        };
        let written = AttemptResult::Returned(Datum::Map(BTreeMap::from([
            ("reference".to_string(), reference),
            ("digest".to_string(), Datum::Text(digest)),
        ])));
        (heard, written, beside)
    }

    /// Add what an answer cost to what the cog has spent. Once a total is
    /// reached in any dimension, the cog ends exhausted there, at the
    /// answer that reached it, which it never hears: `true` then.
    fn charge(&mut self, now: Now, id: CogSlot, cost: &Units, out: &mut Vec<Command>) -> bool {
        if cost.0.is_empty() {
            return false;
        }
        self.spent = self.spent.plus(cost);
        let live = self.replay.is_empty() && matches!(self.status, Status::Running | Status::Waiting(_));
        match (live, self.budget.spent_unit(&self.spent)) {
            (true, Some(unit)) => {
                self.end(now, id, Ended::Exhausted(unit), out);
                true
            }
            _ => false,
        }
    }

    /// The final or interim outcome of the attempt at `attempt`, written at
    /// `row` as `written`: a final one arrives in the set as `heard`, and
    /// may wake the cog.
    #[allow(clippy::too_many_arguments)]
    pub(crate) fn arrive_at(&mut self, id: CogSlot, first: Position, attempt: Position, row: Position, written: AttemptResult,
        outcome: AttemptResult, out: &mut Vec<Command>) {
        let issued = self.issued.get_mut(&first).expect("an attempt names its effect");
        if let Some(held) = issued.attempts.iter_mut().find(|held| held.at == attempt) {
            held.outcome = Some(written);
        }
        if outcome.is_final() {
            let ticket = issued.ticket;
            let woken = self.set.arrive(ticket, row, outcome)
                && matches!(&self.status, Status::Waiting(on) if on.contains(&ticket));
            if woken {
                if let Status::Waiting(on) = std::mem::replace(&mut self.status, Status::Running) {
                    self.wait(id, on, out);
                }
            }
        }
    }
```

An answer to an attempt that already has one is a duplicate and changes
nothing. An answer that is not final — a handler reporting it never sent
the effect — goes to the recovery rule.

<a name="chunk-machine-answered"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-answered`</sub>

```rust {#machine-answered}
    #[allow(clippy::too_many_arguments)]
    fn answered(&mut self, now: Now, id: CogSlot, attempt: Position, outcome: AttemptResult, binding: Option<Binding>,
        recorded: Option<Datum>, typed: Option<Datum>, out: &mut Vec<Command>) {
        let Some(&first) = self.attempts.get(&attempt) else { return };
        let settled = self.issued[&first].attempts.iter().any(|held| held.at == attempt && held.outcome.is_some());
        if settled {
            return;
        }
        let is_final = outcome.is_final();
        self.record_typed(now, id, attempt, outcome, binding, recorded, false, typed.as_ref(), out);
        if !is_final {
            self.settle(now, id, first, out);
        }
    }
```

A cog ends with its one `terminal` row, which waits on durability like
anything else that leaves the process. A program that ends while recorded
effects remain to be made again is not the program the journal recorded.
An embedder ends a cog from outside with `Event::End`, the way the
machine ends a child whose scope closed, except that what ended it was a
request and not a fault: the terminal row says it was closed, for the
reason given. A cog still opening is only stopped.

<a name="chunk-machine-end"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-end`</sub>

```rust {#machine-end}
    /// End a cog whose scope closed: a terminal row if it was running, a
    /// stop if it had not yet opened.
    pub(crate) fn close(&mut self, now: Now, id: CogSlot, why: &str, out: &mut Vec<Command>) {
        self.ended_by(now, id, Ended::Faulted(why.to_string()), out)
    }

    /// End a cog from outside as `ended` says: a terminal row if it was
    /// running, a stop if it had not yet opened.
    pub(crate) fn ended_by(&mut self, now: Now, id: CogSlot, ended: Ended, out: &mut Vec<Command>) {
        match self.status {
            Status::Running | Status::Waiting(_) => {
                let position = self.append(now, Body::Terminal(ended.clone()), out);
                out.push(Command::WaitDurable { cog_id: self.cog_id.clone(), position });
                self.halt(id, Status::Ended(ended), out);
            }
            Status::Opening => {
                let why = match &ended {
                    Ended::Faulted(why) | Ended::Closed(why) | Ended::Exhausted(why) => why.clone(),
                    Ended::Value(_) => "ended".to_string(),
                };
                self.halt(id, Status::Stopped(why), out)
            }
            _ => {}
        }
    }

    fn end(&mut self, now: Now, id: CogSlot, ended: Ended, out: &mut Vec<Command>) {
        if let Some(first) = self.replay.front() {
            let at = *first;
            return self.halt(id, Status::Refused(OpenRefused::Diverged { at }), out);
        }
        let position = self.append(now, Body::Terminal(ended.clone()), out);
        out.push(Command::WaitDurable { cog_id: self.cog_id.clone(), position });
        self.halt(id, Status::Ended(ended), out);
    }
}
```

<a name="chunk-machine-cog-of"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-cog-of`</sub>

```rust {#machine-cog-of}
impl Machine {
    /// The cog that writes `cog_id`, while the directory holds one.
    pub fn cog_of(&self, cog_id: &CogId) -> Option<CogSlot> {
        self.slots.get(cog_id).copied()
    }
}
```

A waiting cog that has caught up with its record, with enough rows written
since its last checkpoint, is checkpointed: the machine holds its own
state at that head and has the instance written as bytes. When the bytes
come back, before anything else has moved the instance, the two are kept
together beside the journal (`x0k:implementation/platform/runtime-recovery`,
"Checkpoints").

A checkpoint is due early once an answer by reference has arrived past
the last one. A resume reads every such answer again, and replays every
call, past its checkpoint. A serving cog checkpointed at its first
receive after such an answer resumes reading again at most the answers of
the call under way, however many calls it has served. A carried cell
reads by reference on every call, so it is checkpointed at every receive.

<a name="chunk-machine-checkpoint"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-checkpoint`</sub>

```rust {#machine-checkpoint}
impl Cog {
    /// Checkpoint a waiting cog that has caught up with its record, once
    /// enough rows stand past its last checkpoint, or an answer by
    /// reference does: have the instance written, and hold the cog's state
    /// at this head until it is.
    fn checkpoint(&mut self, id: CogSlot, out: &mut Vec<Command>) {
        let due = self.checkpoint_every.is_some_and(|every| {
            self.head >= self.checkpointed + every || self.referenced_since_checkpoint()
        });
        if !(due && self.snapshots && self.replay.is_empty() && self.snapshotting.is_none()) {
            return;
        }
        // A serving cog is checkpointed at its receive, where its state is all
        // it holds, and never while a sealed call is under way, one of its
        // effects awaits its answer, or one of its answers waits unheard.
        if self.mid_call() || self.sealing.is_some() || self.sealed_unanswered() || self.sealed_unheard() {
            return;
        }
        let (Some(last), Status::Waiting(on)) = (&self.last, &self.status) else { return };
        let fold = crate::checkpoint::fold_of(self, on);
        self.snapshotting = Some((self.head, crate::checkpoint::row_digest(last), fold));
        out.push(Command::Snapshot { cog: id, at: self.head });
    }

    /// Whether an effect issued past the last checkpoint was answered by
    /// reference: its answer is read again by a resume from that
    /// checkpoint. Only the effects since it are looked at.
    fn referenced_since_checkpoint(&self) -> bool {
        self.issued.range(self.checkpointed..).any(|(first, issued)| {
            self.by_reference_of(*first) && issued.attempts.iter().any(|attempt| attempt.outcome.is_some())
        })
    }

    /// The instance's bytes for the checkpoint at `at`: keep it.
    fn snapshotted(&mut self, at: Position, bytes: Option<Vec<u8>>, out: &mut Vec<Command>) {
        let Some((pending, head, fold)) = self.snapshotting.take() else { return };
        if let (true, Some(instance)) = (pending == at, bytes) {
            self.checkpointed = at;
            out.push(Command::Keep { cog_id: self.cog_id.clone(), checkpoint: Checkpoint { at, head, instance, fold } });
        }
    }
}
```

A revocation arrives from whoever granted the capability and is written
as an `input` row; an issue after that row is refused, while an effect
already issued on the handle stands. A handler's answer is held to its
operation's shape before it is written: an answer out of shape is recorded
as the machine's refusal, whether a handler gave it or a probe found it,
so a replay hears the same.

<a name="chunk-machine-revoke"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-revoke`</sub>

```rust {#machine-revoke}
impl Cog {
    /// Record `handle` revoked, as an `input` row; an issue after the row
    /// is refused, and an effect already issued on it stands.
    fn revoke(&mut self, now: Now, handle: Handle, out: &mut Vec<Command>) {
        if self.table.resolve(handle).is_some_and(|installed| installed.revoked.is_none()) {
            let at = self.append(now, Body::Input(InputBody::Revoked { handle }), out);
            self.table.revoke(handle, at);
        }
    }

    /// A handler's answer, held to its operation's shape: one out of shape
    /// is recorded as the machine's refusal, and never reaches the program.
    /// An answer its install vouches for, by the type `typed` spells and
    /// the artifact `by` (`Installed::answer_vouched`), is not walked; a
    /// debug build walks it anyway and notices a misfit, refusing nothing.
    fn shaped_answer(&self, first: Position, outcome: AttemptResult, by: Option<&Binding>, typed: Option<&Datum>,
        out: &mut Vec<Command>) -> AttemptResult {
        let issued = &self.issued[&first];
        match (outcome, self.table.resolve(issued.handle)) {
            (AttemptResult::Returned(value), Some(installed)) if installed.answer_vouched(&issued.tag.op, typed, by) => {
                if cfg!(debug_assertions) {
                    if let Some(fails) = installed.misfit_answer(&issued.tag.op, &value) {
                        out.push(Command::Notice {
                            cog_id: self.cog_id.clone(),
                            notice: Notice::RefusedWhereTotal { op: issued.tag.op.0.clone(), side: "answer (vouched)", fails },
                        });
                    }
                }
                AttemptResult::Returned(value)
            }
            (AttemptResult::Returned(value), Some(installed)) => match installed.misfit_answer(&issued.tag.op, &value) {
                Some(fails) => {
                    self.notice_where_total(issued.handle, &issued.tag.op, &value, false, &fails, out);
                    AttemptResult::Refused(Refused::Unshaped { op: issued.tag.op.0.clone(), fails })
                }
                None => AttemptResult::Returned(value),
            },
            (outcome, _) => outcome,
        }
    }

    /// Notice a refusal of `value`, given to or answered for `op`, where
    /// the verdict the install recorded says every value fits.
    fn notice_where_total(&self, handle: Handle, op: &OpName, value: &Datum, argument: bool, fails: &str, out: &mut Vec<Command>) {
        if self.table.resolve(handle).is_some_and(|installed| installed.refused_where_total(op, value, argument)) {
            let side = if argument { "argument" } else { "answer" };
            out.push(Command::Notice {
                cog_id: self.cog_id.clone(),
                notice: Notice::RefusedWhereTotal { op: op.0.clone(), side, fails: fails.to_string() },
            });
        }
    }
}
```

A handle minted mid-run, for a child or for a capability handed over in a
value, is written as an `input` row, so a replay mints the same handle at
the same point.

<a name="chunk-machine-grant"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-grant`</sub>

```rust {#machine-grant}
impl Cog {
    /// Mint a handle in this cog's table for `install`, mid-run: a child
    /// it spawned, or a capability another cog handed it in a value. The
    /// `input` row records it, so a replay mints the same handle.
    pub(crate) fn grant(&mut self, now: Now, install: Install, out: &mut Vec<Command>) -> Handle {
        let capability = CapabilityId(self.capabilities.fetch_add(1, Ordering::Relaxed) + 1);
        let handle = self.table.mint(install.clone(), capability);
        self.append(now, Body::Input(InputBody::Granted { handle, install }), out);
        handle
    }
}
```

## Arrivals, journal reads, egress

A message arrives for an attempt of a receive, under the id its sender
gave it. It is written as an `input` row answering the attempt, which
says whether a caller outside the machine declared it a read, and the
sender is acknowledged only once that row is durable; until then the
sender keeps sending. A message heard before is not heard again: the
attempt it reached for listens on, and the sender is acknowledged again if
its row is already durable. So a message lost with its row in a crash is
sent again and heard once, and one whose row survived is acknowledged on
resume.

### The call whose turn performed an effect

An edge sometimes has to know which call an effect was issued for: a cell's
cog that opens a session on an asker's behalf stamps the session with that
asker, and the asker is the one whose call's turn issued the open. The
machine answers it by journal position (`call_of`), never by what is in
flight when the edge runs: a world-changing effect is performed only once
its row is durable, on a pool, after a crash again, while the cog may
already be serving another call.

What must hold: an effect issued in the turn of call N answers N's
arrival; an effect issued in no call's turn answers none; an effect
performed again after a crash answers what it answered before; and an
effect a cog issues for one call is never answered as another's. The turn
runs from the arrival, on one of the cog's receives, to the cog's next
receive, its reply to the call, or the call's rollback when it faulted.
It is a call's own only when the arrival came while the cog waited, had
nothing unheard but that receive, and had replied to every call it heard
before: then no earlier call's effect, wake or unreplied request is left
for the cog to act on in the turn. A cog that heard a call while it ran,
while an earlier effect, a second receive or a wake was still unheard, or
while it held an earlier call unreplied, may act on the earlier work
after the arrival's row, so its turn answers none. What the machine
cannot see is state a program carries in its own memory from a turn it
replied to: an effect it issues in call N's turn from what call M left
behind answers N. The stamp names the call that let the effect happen,
and a cell that must not act on one asker's state for another holds that
rule itself. Its arrival row records
which (`opens_turn`), as it records a read, so a resume answers the same
without the state the cog was in. An effect before the cog's first
receive, after its reply, or at the top of its loop woken by anything but
a call answers none. The query reads only positions the machine holds,
writes no row, and costs a range scan over the turn's issues.

<a name="chunk-machine-arrivals"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-arrivals`</sub>

```rust {#machine-arrivals}
impl Cog {
    /// A message or a wake for the attempt at `attempt`. One heard before,
    /// by its sender's id, is not heard again: the attempt it reached for
    /// listens on, and the sender is acknowledged again once its row is
    /// durable. Otherwise it is written as an `input` row answering the
    /// attempt, and its sender acknowledged once that row is durable. A
    /// caller outside the machine (`Heard::Outside`) is told nothing of the
    /// arrival: its row is made durable by the flush the input's outcome
    /// waits for, and asks for none of its own. A read leaves nothing a
    /// replay could not make again; anything else may have written. A
    /// sealed call's arrival comes with its request already `sealed`, and
    /// is written so (`x0k:implementation/platform/runtime-sealed-calls`).
    #[allow(clippy::too_many_arguments)]
    pub(crate) fn arrived(&mut self, now: Now, id: CogSlot, attempt: Position, message: String, value: Datum,
        heard: Heard, sealed: Option<Sealed>, out: &mut Vec<Command>) {
        let Some(&first) = self.attempts.get(&attempt) else { return };
        let answered = self.issued[&first].withdrawn
            || self.issued[&first].attempts.iter().any(|held| held.at == attempt && held.outcome.is_some());
        let channel = match self.handler_of(first) {
            Some(HandlerRef::Machine(MachineHandler::Ingress { channel })) => Some(channel.clone()),
            _ => None,
        };
        if let Some(&row) = self.arrivals.get(&message) {
            if let (Some(channel), true) = (channel, self.durable.is_some_and(|durable| durable >= row)) {
                out.push(Command::Acknowledge { cog: id, channel, id: message });
            }
            if !answered {
                out.push(self.perform(id, first, attempt, false));
            }
            return;
        }
        if answered {
            return;
        }
        if let Some(why) = self.unsealable(first, &message, sealed.is_some()) {
            return self.halt(id, Status::Stopped(why), out);
        }
        let read = heard == Heard::Outside(InputClass::Read);
        // What the cog does next is this arrival's alone when it waits,
        // nothing it issued but this receive is still unheard, and every
        // call it heard before is replied to or withdrawn.
        let opens_turn = self.serves(first) && matches!(self.status, Status::Waiting(_))
            && self.issued.iter().all(|(at, issued)| *at == first || !issued.counted)
            && self.arrivals.iter().filter(|(_, at)| self.served.contains_key(at))
                .all(|(id, _)| self.replied.contains_key(id) || self.withdrawn_answers.contains(id));
        let body = InputBody::Arrival { answers: attempt, id: message.clone(), value: value.clone(), read, opens_turn };
        let written = match &sealed {
            Some(_) => AttemptResult::Sealed { call: message.clone(), kind: crate::row::FinalKind::Returned },
            None => AttemptResult::Returned(value.clone()),
        };
        let row = self.append_sealed(now, Body::Input(body), sealed, out);
        self.arrivals.insert(message.clone(), row);
        self.heard_at.insert(row);
        if self.serves(first) {
            self.served.insert(row, Served { read, opens_turn });
        }
        // Anything heard is past what an interrupt's asker saw.
        self.interrupting = None;
        match heard {
            Heard::Outside(InputClass::Read) => {
                self.reads.insert(message.clone(), self.unmade);
            }
            _ => self.unmade = Some(row),
        }
        if let Some(channel) = channel {
            self.unacked.insert(row, (channel, message));
        }
        if heard == Heard::Inside {
            out.push(Command::WaitDurable { cog_id: self.cog_id.clone(), position: row });
        }
        self.arrive_at(id, first, attempt, row, written, AttemptResult::Returned(value), out);
    }
```

### Answers recorded as references

A journal read's row records a reference to what it read, the execution,
how many rows and their digest, never the rows themselves; the program
hears the rows. A resume reads them again before the program runs, and
stops the cog if the journal no longer holds the same rows.

A load is recorded the same way when the embedder keeps every seed it
loads under its pin, as the native shell's store does: its row holds the
pin, never the seed, so a session's journal does not grow by the bytes of
every form it runs (`execution-journal` §1: a row records what happened,
and a seed named by its pin is already recorded wherever its pin is kept).
An embedder that keeps no seeds, as a judge's bench, records the seed. The
program hears the seed. A resume loads it again from the store the
machine's load handler reads, before the program runs, and stops the cog,
naming the pin and the row, if the store no longer holds it or holds
other bytes under it. A load whose answer does not hash to its pin is
recorded as it came, for the program to refuse. Egress needs
nothing of its own: its send changes the world, so it waits on the
watermark like any world-changing effect, and is probed by the effect's name.

An edge's read is recorded the same way when its interface declares it
answered by reference (`x0k:implementation/platform/runtime-contract`,
"What an operation declares"). Its handler names, beside each answer and
under `reference`, a reference that reads the same answer again, such as
a cursor at the read's cut. The row records that reference and the
answer's digest, and the reference is taken out of what is recorded beside
the outcome. The attempt holds the same, so a checkpoint carries no answer
either. The program hears the answer. If the handler names no reference,
the answer fails: the machine has nothing it may record in its place.

A resume reads each such answer again before the program runs. It hands
the handler the reference (`Command::Perform`'s `again`), and the
handler answers what it reads and performs nothing. An answer read again
with another digest, and a read again that fails, stop the cog, so a
resume never hears an answer the first run did not. The stop names the
row, the edge's artifact and the reference, and then both digests or the
edge's failure.

<a name="chunk-machine-journal-reference"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#machine-journal-reference`</sub>

```rust {#machine-journal-reference}
    /// An answer as its row records it, when its row records a reference
    /// rather than its content: a journal read's rows by execution, count
    /// and digest; a load's seed by the pin it was loaded under, when it
    /// hashes to that pin.
    fn recorded_reference(&self, first: Position, heard: &AttemptResult) -> Option<Datum> {
        match (self.handler_of(first), heard) {
            (Some(HandlerRef::Machine(MachineHandler::JournalRead)), AttemptResult::Returned(Datum::List(rows))) => {
                Some(Datum::Map(BTreeMap::from([
                    ("exec".to_string(), self.issued[&first].arg.clone()),
                    ("rows".to_string(), Datum::Integer((rows.len() as u64).into())),
                    ("digest".to_string(), Datum::Text(answer_digest(&Datum::List(rows.clone())))),
                ])))
            }
            (Some(HandlerRef::Machine(MachineHandler::Load)), AttemptResult::Returned(Datum::Bytes(seed))) if self.seeds_kept => {
                let loaded = &self.issued[&first].arg;
                let Datum::Reference(Reference::Value { identity, .. }) = loaded else { return None };
                (blake3::hash(seed).to_hex().as_str() == identity).then(|| loaded.clone())
            }
            _ => None,
        }
    }

    /// What a recorded reference names, read again on resume: the first
    /// `rows` of what a journal holds now must be what was read, a seed
    /// loaded again must hash to its pin, and an answer read again by its
    /// reference must have the digest the answer had. An answer its handler
    /// says is gone (`NotSent`) ends the turn it belongs to, by name, and
    /// the cog goes on. Once everything is read again, the instance is made.
    fn reread(&mut self, now: Now, id: CogSlot, attempt: Position, outcome: AttemptResult, given: Option<&Datum>, out: &mut Vec<Command>) {
        let Some(recorded) = self.rereading.remove(&attempt) else { return };
        let first = self.attempts[&attempt];
        let (row, read) = match recorded {
            Reread::Rows { row, count, digest } => {
                let content = match outcome {
                    AttemptResult::Returned(Datum::List(rows)) if rows.len() as u64 >= count => {
                        Datum::List(rows.into_iter().take(count as usize).collect())
                    }
                    _ => Datum::Null,
                };
                let read = AttemptResult::Returned(content);
                let digest_of = |reference: &Datum| match reference {
                    Datum::Map(fields) => fields.get("digest").cloned(),
                    _ => None,
                };
                if self.recorded_reference(first, &read).as_ref().and_then(digest_of) != Some(Datum::Text(digest)) {
                    return self.halt(id, Status::Stopped(format!("the journal read at {row} no longer reads the same rows")), out);
                }
                (row, read)
            }
            Reread::Seed { row, pin } => match outcome {
                AttemptResult::Returned(Datum::Bytes(seed)) if blake3::hash(&seed).to_hex().as_str() == pin => {
                    (row, AttemptResult::Returned(Datum::Bytes(seed)))
                }
                _ => {
                    let why = format!("the seed {pin} loaded at {row} is no longer held under its pin");
                    return self.halt(id, Status::Stopped(why), out);
                }
            },
            Reread::Answer { row, reference, digest } => {
                let artifact = match self.handler_of(first) {
                    Some(HandlerRef::Edge(binding)) => binding.artifact.clone(),
                    _ => "an unbound handler".to_string(),
                };
                // A sealed call's reference holds its content: a stop names it only as sealed.
                let reference = match self.issued[&first].sealed {
                    Some(_) => "(sealed)".to_string(),
                    None => shown(&reference),
                };
                match outcome {
                    AttemptResult::Returned(answer) if digest_given(given, &answer) == digest => (row, AttemptResult::Returned(answer)),
                    AttemptResult::Returned(answer) => {
                        let why = format!("the answer at {row} from {artifact}, read again by its reference {reference}, \
                            is not the answer it was: it reads {}, where {digest} was recorded", digest_given(given, &answer));
                        return self.halt(id, Status::Stopped(why), out);
                    }
                    AttemptResult::NotSent(gone) if self.turn_abandoned(now, id, first, &gone, out) => return,
                    failed => {
                        let failure = match failed {
                            AttemptResult::Failed(failure) => format!("{failure:?}"),
                            other => format!("{other:?}"),
                        };
                        let why = format!("the answer at {row} from {artifact} could not be read again by its reference \
                            {reference}: {failure}");
                        return self.halt(id, Status::Stopped(why), out);
                    }
                }
            }
        };
        let ticket = self.issued[&first].ticket;
        self.set.arrive(ticket, row, read);
        if self.rereading.is_empty() && self.unopened.is_empty() {
            if let Some(opening) = self.opening.take() {
                self.open_finished(now, id, opening, out);
            }
        }
    }
}

/// An answer's digest: the BLAKE3 of its canonical bytes.
pub(crate) fn answer_digest(answer: &Datum) -> String {
    format!("b3:{}", blake3::hash(&answer.to_cbor()).to_hex())
}
```

<a name="chunk-machine-module"></a><sub>[`src/machine.rs`](../../crates/x0k-runtime/src/machine.rs) · `#machine-module` · assembles [machine-imports](#chunk-machine-imports) · [machine-event](#chunk-machine-event) · [machine-command](#chunk-machine-command) · [machine-spec](#chunk-machine-spec) · [machine-admit-refused](#chunk-machine-admit-refused) · [machine-open-refused](#chunk-machine-open-refused) · [machine-status](#chunk-machine-status) · [machine-issued](#chunk-machine-issued) · [machine-cog](#chunk-machine-cog) · [machine-opening](#chunk-machine-opening) · [machine-struct](#chunk-machine-struct) · [machine-root-id](#chunk-machine-root-id) · [machine-directory](#chunk-machine-directory) · [machine-enter](#chunk-machine-enter) · [machine-install](#chunk-machine-install) · [machine-admit](#chunk-machine-admit) · [machine-on](#chunk-machine-on) · [machine-with-cog](#chunk-machine-with-cog) · [machine-answer](#chunk-machine-answer) · [machine-append-start](#chunk-machine-append-start) · [machine-run-halt](#chunk-machine-run-halt) · [machine-stepped](#chunk-machine-stepped) · [machine-interrupt](#chunk-machine-interrupt) · [machine-issue](#chunk-machine-issue) · [machine-withdraw](#chunk-machine-withdraw) · [machine-check](#chunk-machine-check) · [machine-perform](#chunk-machine-perform) · [machine-durable](#chunk-machine-durable) · [machine-wait](#chunk-machine-wait) · [machine-record](#chunk-machine-record) · [machine-answered](#chunk-machine-answered) · [machine-end](#chunk-machine-end) · [machine-cog-of](#chunk-machine-cog-of) · [machine-checkpoint](#chunk-machine-checkpoint) · [machine-revoke](#chunk-machine-revoke) · [machine-arrivals](#chunk-machine-arrivals) · [machine-journal-reference](#chunk-machine-journal-reference) · [machine-grant](#chunk-machine-grant)</sub>

```rust {#machine-module file="src/machine.rs"}
<<machine-imports>>

<<machine-event>>

<<machine-command>>

<<machine-spec>>

<<machine-admit-refused>>

<<machine-open-refused>>

<<machine-status>>

<<machine-issued>>

<<machine-cog>>

<<machine-opening>>

<<machine-struct>>

<<machine-root-id>>

<<machine-directory>>

<<machine-enter>>

<<machine-install>>

<<machine-admit>>

<<machine-on>>

<<machine-with-cog>>

<<machine-answer>>

<<machine-append-start>>

<<machine-run-halt>>

<<machine-stepped>>

<<machine-interrupt>>

<<machine-issue>>

<<machine-withdraw>>

<<machine-check>>

<<machine-perform>>

<<machine-durable>>

<<machine-wait>>

<<machine-record>>

<<machine-answered>>

<<machine-end>>

<<machine-cog-of>>

<<machine-checkpoint>>

<<machine-revoke>>

<<machine-arrivals>>

<<machine-journal-reference>>

<<machine-grant>>
```

## Children

A cog reaches another cog only through a handle the machine minted for
that cog; knowing an execution's id grants nothing. A cog spawns another
through a machine-installed handler and is answered at once with a handle
to the child, minted in its table. The child holds only the handles its
parent handed it, by capability reference, minted again in its own table;
a handle to its parent when the spawn asks for one; and what lets it
serve, since only a cog holding a handle to it can call it.

The child's execution id is derived from the spawn's position in its
parent's journal, so a replayed spawn names the same child, and that is
what makes recovery adopt rather than start again. On resume, a spawn left
unanswered is performed again, and every answered spawn's child is held
again: its journal is read, one found is adopted and runs on from its own
rows, and only none found starts the child, from an `admit` row naming its
parent.

A `join` through a cog's handle is answered when that cog ends, with how,
as an `input` arrival under the join's own identity, so it is heard once.
When a cog ends, every child it did not detach ends with it; a withdrawn
spawn ends its child too.

The machine answers these itself, among the commands an event produced:
it takes out a spawn's, a call's and a join's perform and cancellation,
and acts on every end it releases.

<a name="chunk-children-imports"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#children-imports`</sub>

```rust {#children-imports}
//! Children: a cog spawned by another, its parent handed a handle to it,
//! adopted after a crash rather than started again, joined when it ends,
//! and closed with its parent's scope
//! (`corpora/x0k/implementation/platform/runtime.md`).
use std::collections::BTreeMap;

use x0k_runtime_contract::{Datum, Reference};

use crate::ids::{CogSlot, Handle, Now, Position};
use crate::install::{HandlerRef, Install, MachineHandler};
use crate::machine::{Cog, Command, Heard, Machine, Status};
use crate::row::{AdmitBody, Ended, AttemptResult, Refused};
```

<a name="chunk-children-route"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#children-route`</sub>

```rust {#children-route}
impl Machine {
    /// Carry out what the machine itself answers among `out`: a spawn, a
    /// call, a join, a receive and a reply, their cancellations, and a
    /// cog's end, which answers every join on it and closes its scope.
    /// Calls are handed out once nothing else is left. What these command
    /// in turn is routed the same way.
    pub(crate) fn route(&mut self, now: Now, out: &mut Vec<Command>) {
        let mut at = 0;
        loop {
            if at == out.len() {
                let mut delivered = Vec::new();
                self.deliver(now, &mut delivered);
                if delivered.is_empty() {
                    return;
                }
                out.extend(delivered);
            }
            let mut more = Vec::new();
            match &out[at] {
                Command::Perform { handler: HandlerRef::Machine(MachineHandler::Spawn), .. } => {
                    if let Command::Perform { cog, effect, attempt, arg, .. } = out.remove(at) {
                        self.spawn(now, cog, effect.first, attempt, &arg, &mut more);
                    }
                }
                Command::Cancel { handler: HandlerRef::Machine(MachineHandler::Spawn), .. } => {
                    if let Command::Cancel { cog, attempt, .. } = out.remove(at) {
                        self.withdraw_child(now, cog, attempt, &mut more);
                    }
                }
                Command::Perform { handler: HandlerRef::Machine(MachineHandler::Cog { .. } | MachineHandler::Serve), .. } => {
                    if let Command::Perform { cog, effect, attempt, handler, tag, arg, .. } = out.remove(at) {
                        self.invocation(now, cog, effect.first, attempt, &handler, &tag.op.0, arg, &mut more);
                    }
                }
                Command::Cancel { handler: HandlerRef::Machine(MachineHandler::Cog { .. }), .. } => {
                    if let Command::Cancel { cog, attempt, .. } = out.remove(at) {
                        self.calls.retain(|_, call| (call.caller, call.attempt) != (cog, attempt));
                        for joining in self.joins.values_mut() {
                            joining.retain(|(joiner, _, held)| (*joiner, *held) != (cog, attempt));
                        }
                    }
                }
                Command::Release { cog, ended: Some(ended) } => {
                    let (cog, ended) = (*cog, ended.clone());
                    at += 1;
                    self.joined(now, cog, &ended, &mut more);
                    self.close_scope(now, cog, &mut more);
                }
                _ => at += 1,
            }
            out.extend(more);
        }
    }
```

<a name="chunk-children-spawn"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#children-spawn`</sub>

```rust {#children-spawn}
    /// A spawn's attempt: the child at the id the spawn's position derives,
    /// held, and the parent answered at once with a handle to it, minted
    /// in its table. Its own handles are the parent's it was handed, and,
    /// when asked, one to its parent.
    fn spawn(&mut self, now: Now, parent: CogSlot, first: Position, attempt: Position, arg: &Datum, out: &mut Vec<Command>) {
        let Some(held) = self.cogs.get(&parent) else { return };
        let admit = match child_admission(held, first, arg) {
            Ok(admit) => admit,
            Err(refused) => {
                let cog = self.cogs.get_mut(&parent).expect("held above");
                return cog.record(now, parent, attempt, AttemptResult::Refused(refused), None, None, false, out);
            }
        };
        let cog_id = held.cog_id.child(first);
        let asked = spawn_field(arg, "budget").map(crate::budget::units_of).unwrap_or_default();
        let handed = held.budget.carved(&held.spent, &asked).total;
        if let Some(handed) = &handed {
            self.cogs.get_mut(&parent).expect("held above").handed.insert(first, handed.clone());
        }
        self.adopt(parent, first, admit, matches!(spawn_field(arg, "detach"), Some(Datum::Bool(true))), out);
        let cog = self.cogs.get_mut(&parent).expect("held above");
        let handle = cog.grant(now, cog_install(&cog_id.to_string()), out);
        let answer = AttemptResult::Returned(Datum::Reference(Reference::Capability(handle.0)));
        let recorded = handed.map(|handed| Datum::Map(BTreeMap::from([("budget".to_string(), crate::budget::spelled(&handed))])));
        cog.record(now, parent, attempt, answer, None, recorded, false, out);
    }

    /// Hold the child spawned at `first`: the one the directory holds, or
    /// else read its journal, adopting one found and starting from `admit`
    /// only when none is.
    fn adopt(&mut self, parent: CogSlot, first: Position, admit: AdmitBody, detach: bool, out: &mut Vec<Command>) {
        let held = &self.cogs[&parent];
        let cog_id = held.cog_id.child(first);
        if self.slots.contains_key(&cog_id) {
            return;
        }
        let budget = match held.handed.get(&first) {
            Some(handed) => crate::budget::Budget { total: Some(handed.clone()), ..held.budget.clone() },
            None => held.budget.clone(),
        };
        let adapter = held.adapter;
        let Ok(child) = self.enter(cog_id.clone(), adapter, budget) else { return };
        let cog = self.cogs.get_mut(&child).expect("entered");
        cog.spawned = Some(admit);
        cog.parent = Some((parent, first, detach));
        out.push(Command::Read { cog: child, cog_id, checkpoint: true });
    }

    /// After a cog opens: hold every child its answered spawns started, so
    /// a crash leaves no child behind and starts none twice.
    pub(crate) fn adopt_children(&mut self, id: CogSlot, out: &mut Vec<Command>) {
        let Some(cog) = self.cogs.get(&id) else { return };
        if !matches!(cog.status, Status::Opening | Status::Running | Status::Waiting(_)) {
            return;
        }
        let spawned: Vec<(Position, AdmitBody, bool)> = cog.issued.iter()
            .filter(|(first, issued)| cog.handler_of(**first) == Some(&HandlerRef::Machine(MachineHandler::Spawn))
                && issued.attempts.iter().any(|attempt| matches!(attempt.outcome, Some(AttemptResult::Returned(_)))))
            .filter_map(|(first, issued)| child_admission(cog, *first, &issued.arg).ok()
                .map(|admit| (*first, admit, matches!(spawn_field(&issued.arg, "detach"), Some(Datum::Bool(true))))))
            .collect();
        for (first, admit, detach) in spawned {
            self.adopt(id, first, admit, detach, out);
        }
    }
```

<a name="chunk-children-join"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#children-join`</sub>

```rust {#children-join}
    /// A cog ended: every join on it is answered with how, as an arrival
    /// under the join's own identity, so it is heard once.
    fn joined(&mut self, now: Now, ended_cog: CogSlot, ended: &Ended, out: &mut Vec<Command>) {
        let cog_id = self.cogs[&ended_cog].cog_id.clone();
        for (joiner, first, attempt) in self.joins.remove(&cog_id).unwrap_or_default() {
            self.answer_join(now, ended_cog, ended, joiner, first, attempt, out);
        }
    }

    /// Answer the join at `attempt` with how `target` ended, handing over
    /// any handle its value carries.
    #[allow(clippy::too_many_arguments)]
    pub(crate) fn answer_join(&mut self, now: Now, target: CogSlot, ended: &Ended, joiner: CogSlot, first: Position,
        attempt: Position, out: &mut Vec<Command>) {
        if !self.cogs.get(&joiner).is_some_and(|cog| matches!(cog.status, Status::Running | Status::Waiting(_))) {
            return;
        }
        let id = format!("joined:{}:{first}", self.cogs[&target].cog_id);
        match self.hand_over(now, target, &settlement(ended), joiner, out) {
            Ok(value) => {
                let cog = self.cogs.get_mut(&joiner).expect("held above");
                cog.arrived(now, joiner, attempt, id, value, Heard::Inside, None, out);
            }
            Err(refused) => {
                let cog = self.cogs.get_mut(&joiner).expect("held above");
                cog.record(now, joiner, attempt, AttemptResult::Refused(refused), None, None, false, out);
            }
        }
    }
```

<a name="chunk-children-scope"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#children-scope`</sub>

```rust {#children-scope}
    /// A cog ended: every child it did not detach that still runs ends
    /// with it.
    fn close_scope(&mut self, now: Now, parent: CogSlot, out: &mut Vec<Command>) {
        let children: Vec<CogSlot> = self.cogs.iter()
            .filter(|(_, cog)| matches!(cog.parent, Some((of, _, false)) if of == parent))
            .map(|(id, _)| *id)
            .collect();
        for child in children {
            if let Some(cog) = self.cogs.get_mut(&child) {
                cog.close(now, child, "the scope that spawned it closed", out);
            }
        }
    }

    /// A spawn withdrawn: its child ends.
    fn withdraw_child(&mut self, now: Now, parent: CogSlot, attempt: Position, out: &mut Vec<Command>) {
        let Some(&first) = self.cogs.get(&parent).and_then(|cog| cog.attempts.get(&attempt)) else { return };
        let child = self.cogs.iter().find(|(_, cog)| cog.parent.is_some_and(|(of, at, _)| of == parent && at == first));
        if let Some((&child, _)) = child {
            let cog = self.cogs.get_mut(&child).expect("found above");
            cog.close(now, child, "its spawn was withdrawn", out);
        }
    }
```

A value crossing from one cog to another carries handles that mean
something only in the sender's table. Each is minted again in the
receiver's, for the same install, and the value rewritten to name it
there; that is how two cogs are introduced, by one handing the other a
handle inside a value. A handle the sender does not hold, or holds
revoked, stops the crossing.

<a name="chunk-children-hand-over"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#children-hand-over`</sub>

```rust {#children-hand-over}
    /// `value`, crossing from cog `from` to cog `to`: every handle it
    /// carries, which means something only in `from`'s table, is minted
    /// again in `to`'s for the same install, and the value rewritten to
    /// name it there. A handle `from` does not hold, or held revoked, stops
    /// the crossing.
    pub(crate) fn hand_over(&mut self, now: Now, from: CogSlot, value: &Datum, to: CogSlot, out: &mut Vec<Command>)
        -> Result<Datum, Refused> {
        let mut carried = Vec::new();
        handles_in(value, &mut carried);
        let mut minted = BTreeMap::new();
        for handle in carried {
            if minted.contains_key(&handle) {
                continue;
            }
            let installed = self.cogs[&from].table.resolve(Handle(handle)).ok_or(Refused::NoSuchHandle(Handle(handle)))?;
            if installed.revoked.is_some() {
                return Err(Refused::Revoked(Handle(handle)));
            }
            let install = installed.install.clone();
            let receiver = self.cogs.get_mut(&to).expect("a receiving cog is held");
            minted.insert(handle, receiver.grant(now, install, out).0);
        }
        Ok(renamed(value, &minted))
    }
}
```

<a name="chunk-children-fields"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#children-fields`</sub>

```rust {#children-fields}
fn spawn_field<'a>(arg: &'a Datum, name: &str) -> Option<&'a Datum> {
    match arg {
        Datum::Map(fields) => fields.get(name),
        _ => None,
    }
}

/// The install of a handle to the cog running `cog_id`.
pub(crate) fn cog_install(cog_id: &str) -> Install {
    MachineHandler::Cog { cog_id: cog_id.to_string() }.install(&format!("cog:{cog_id}"))
}

/// The admission of the child spawned at `first` with `arg`: the parent's
/// installs for each handle it names as a capability reference, held at
/// the spawn, in order; then what lets it serve, since only a cog holding a
/// handle to it can call it; then one to the parent when `parent` asks; or
/// why the spawn is out of shape.
fn child_admission(parent: &Cog, first: Position, arg: &Datum) -> Result<AdmitBody, Refused> {
    let unshaped = |fails: String| Refused::Unshaped { op: "spawn".into(), fails };
    let handles = match spawn_field(arg, "handles") {
        None => Vec::new(),
        Some(Datum::List(handles)) => handles.clone(),
        Some(_) => return Err(unshaped("its handles are not a list".into())),
    };
    let mut installs = handles.iter().map(|handle| match handle {
        Datum::Reference(Reference::Capability(handle)) => parent.table.resolve(Handle(*handle))
            .filter(|installed| installed.revoked.is_none_or(|revoked| revoked > first))
            .map(|installed| installed.install.clone())
            .ok_or_else(|| unshaped(format!("it hands on handle {handle}, which the parent does not hold"))),
        _ => Err(unshaped("a handle it hands on is not a capability".into())),
    }).collect::<Result<Vec<_>, _>>()?;
    installs.push(MachineHandler::Serve.install("Serve"));
    if matches!(spawn_field(arg, "parent"), Some(Datum::Bool(true))) {
        installs.push(MachineHandler::Cog { cog_id: parent.cog_id.to_string() }.install("Parent"));
    }
    Ok(AdmitBody {
        program: match spawn_field(arg, "program") {
            Some(Datum::Text(program)) => program.clone(),
            _ => String::new(),
        },
        adapter: parent.adapter.to_string(), interpreter: Datum::Null,
        input: spawn_field(arg, "input").cloned().unwrap_or(Datum::Null), installs, nonce: String::new(),
        parent: Some((parent.cog_id.clone(), first)), closure: None, rests_on_input: false,
    })
}

/// Every capability a value carries, in order.
fn handles_in(value: &Datum, found: &mut Vec<u32>) {
    match value {
        Datum::Reference(Reference::Capability(handle)) => found.push(*handle),
        Datum::List(items) => items.iter().for_each(|item| handles_in(item, found)),
        Datum::Map(fields) => fields.values().for_each(|item| handles_in(item, found)),
        _ => {}
    }
}

/// `value` with each capability renamed by `minted`.
fn renamed(value: &Datum, minted: &BTreeMap<u32, u32>) -> Datum {
    match value {
        Datum::Reference(Reference::Capability(handle)) =>
            Datum::Reference(Reference::Capability(minted.get(handle).copied().unwrap_or(*handle))),
        Datum::List(items) => Datum::List(items.iter().map(|item| renamed(item, minted)).collect()),
        Datum::Map(fields) => Datum::Map(fields.iter().map(|(name, item)| (name.clone(), renamed(item, minted))).collect()),
        other => other.clone(),
    }
}

/// How a cog ended, as a join hears it.
fn settlement(ended: &Ended) -> Datum {
    let (how, field, value) = match ended {
        Ended::Value(value) => ("value", "value", value.clone()),
        Ended::Faulted(why) => ("faulted", "why", Datum::Text(why.clone())),
        Ended::Exhausted(unit) => ("exhausted", "unit", Datum::Text(unit.clone())),
        Ended::Closed(why) => ("closed", "why", Datum::Text(why.clone())),
    };
    Datum::Map(BTreeMap::from([("ended".to_string(), Datum::Text(how.into())), (field.to_string(), value)]))
}
```

<a name="chunk-children-module"></a><sub>[`src/children.rs`](../../crates/x0k-runtime/src/children.rs) · `#children-module` · assembles [children-imports](#chunk-children-imports) · [children-route](#chunk-children-route) · [children-spawn](#chunk-children-spawn) · [children-join](#chunk-children-join) · [children-scope](#chunk-children-scope) · [children-hand-over](#chunk-children-hand-over) · [children-fields](#chunk-children-fields)</sub>

```rust {#children-module file="src/children.rs"}
<<children-imports>>

<<children-route>>

<<children-spawn>>

<<children-join>>

<<children-scope>>

<<children-hand-over>>

<<children-fields>>
```

## Calls between cogs

A cog serves operations through a machine-installed handler: `next`
answers with the next request a caller sends, as an arrival, and `reply`
answers one. Another cog calls it through a handle bound to it. The
caller's `eff` row and the arrival the server hears are one effect, under
the caller's effect identity, so a call made again after a crash is the
same request: a server that heard it does not hear it again, and a server
that replied answers it from the reply its journal recorded. Calls, joins,
receives and replies are performed again rather than asked again on
resume, since each reaches what it names by identity.

A server keeps each reply by the position of the row that holds it, its
`reply` effect or the evolve row of a call that faulted, and never its
value: its checkpoints grow by a position per caller, however large the
replies. The value is held only until its caller is told. A caller asking
again is answered from the row, read back once; a row that cannot be read
back answers it by name, that it was answered and the answer is lost
(`Command::Unreadable`), never as an outcome unknown and never by
silence. So what a caller asking again is told, its reply, holds as long
as the journal holds the reply's row. Journals are never compacted today. A
compaction that drops a reply's row is a breaking change to this, and must
bring a named answer for each caller whose reply it drops, as
`Unreadable` names one, before it drops the row.

<a name="chunk-invocation-imports"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#invocation-imports`</sub>

```rust {#invocation-imports}
//! Calls between cogs. A cog reaches another only through a handle the
//! machine minted for that cog: an execution's id grants nothing. The
//! caller's `eff` row and the server's `input` arrival are one effect,
//! under the caller's identity, so a call made again after a crash reaches
//! the same request, and a request answered before is answered from the
//! reply the server recorded (`corpora/x0k/implementation/platform/runtime.md`).
use std::collections::{BTreeMap, BTreeSet, VecDeque};

use x0k_runtime_contract::{Datum, EdgeFailure};

use crate::adapter::{Resume, WaitRefused};
use crate::ids::{CogSlot, CogId, Now, Position, Ticket};
use crate::install::{HandlerRef, MachineHandler};
use crate::machine::{Cog, Command, Heard, InputClass, Machine, RowUnread, Status, Unanswered};
use crate::row::{AttemptResult, Body, Row, Sealed};
use crate::set::State;
```

<a name="chunk-invocation-call"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#invocation-call`</sub>

```rust {#invocation-call}
/// A call not yet answered: who made it, the execution its handle reaches,
/// and what it sends, in the caller's handles.
#[derive(Clone, Debug, PartialEq)]
pub(crate) struct Call {
    pub(crate) caller: CogSlot,
    pub(crate) attempt: Position,
    pub(crate) target: CogId,
    pub(crate) arg: Datum,
}

/// A request waiting for a receive of the execution it reaches, by its id.
#[derive(Clone, Debug, PartialEq)]
pub(crate) enum Queued {
    /// A cog's call, in `Machine::calls`.
    Call(String),
    /// An input from outside the machine, in `Machine::inputs`.
    Input(String),
}

/// A request about to be handed to a receive as `{from: id, arg}`, and,
/// for a call, its caller and the call's attempt.
struct Handing {
    id: String,
    arg: Datum,
    heard: Heard,
    caller: Option<(CogSlot, Position)>,
}

/// What a serving cog's receive hears of a request: its caller's `id`, and
/// what it was given. A sealed call's embedder seals exactly this.
pub fn request_of(id: &str, arg: Datum) -> Datum {
    Datum::Map(BTreeMap::from([("from".to_string(), Datum::Text(id.to_string())), ("arg".to_string(), arg)]))
}

pub(crate) fn arg_field<'a>(arg: &'a Datum, name: &str) -> Option<&'a Datum> {
    match arg {
        Datum::Map(fields) => fields.get(name),
        _ => None,
    }
}

/// A reply's request and value.
pub(crate) fn reply_of(arg: &Datum) -> Option<(String, Datum)> {
    match (arg_field(arg, "to"), arg_field(arg, "value")) {
        (Some(Datum::Text(to)), Some(value)) => Some((to.clone(), value.clone())),
        _ => None,
    }
}

/// The reply a row holds, and whom it went to: a `reply` effect's
/// argument, or the failure an evolve row answers a faulted call with.
/// The shell reads it to know when a turn it clocks has replied.
pub fn reply_in(body: &Body) -> Option<(String, Datum)> {
    match body {
        Body::Eff(eff) => reply_of(&eff.arg),
        Body::Evolve(Datum::Map(fields)) => fields.get("failed").and_then(reply_of),
        _ => None,
    }
}

/// What a reply says its call came to: the value it answered, and, for a
/// call that failed, how far it got. A cog that called it hears the value;
/// a caller from outside is told the failure.
#[derive(Clone, Debug, PartialEq)]
pub struct Reply {
    pub value: Datum,
    pub failed: Option<Failed>,
}

/// A call that failed, and whether anything it asked may have happened.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct Failed {
    pub kind: FailedKind,
    pub why: String,
}

/// How far a failed call got: `Refused`, nothing it asked happened;
/// `Unknown`, something it asked may have.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum FailedKind {
    Refused,
    Unknown,
}

impl FailedKind {
    pub fn as_str(self) -> &'static str {
        match self {
            FailedKind::Refused => "refused",
            FailedKind::Unknown => "unknown",
        }
    }
}

impl std::fmt::Display for Failed {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "the call failed ({}): {}", self.kind.as_str(), self.why)
    }
}

impl Failed {
    /// The reply argument that answers the call `to` with this failure:
    /// the `{error}` value every reader of a reply reads, and the failure
    /// beside it, which only a reader that knows it reads.
    pub fn reply(&self, to: &str) -> Datum {
        Datum::Map(BTreeMap::from([
            ("to".to_string(), Datum::Text(to.to_string())),
            ("value".to_string(), Datum::Map(BTreeMap::from([("error".to_string(), Datum::Text(self.why.clone()))]))),
            ("failed".to_string(), Datum::Map(BTreeMap::from([
                ("kind".to_string(), Datum::Text(self.kind.as_str().to_string())),
                ("why".to_string(), Datum::Text(self.why.clone())),
            ]))),
        ]))
    }
}

/// The failure a reply argument carries beside its value, if any. A kind
/// it does not spell is read as `Unknown`: whether anything happened is
/// not said.
pub(crate) fn failed_of(arg: &Datum) -> Option<Failed> {
    let failed = arg_field(arg, "failed")?;
    let kind = match arg_field(failed, "kind") {
        Some(Datum::Text(kind)) if kind == "refused" => FailedKind::Refused,
        _ => FailedKind::Unknown,
    };
    let why = match arg_field(failed, "why") {
        Some(Datum::Text(why)) => why.clone(),
        _ => "the call failed and said nothing more".to_string(),
    };
    Some(Failed { kind, why })
}

/// A reply argument's caller and what it says: [`reply_of`], with the
/// failure beside the value.
pub(crate) fn reply_with(arg: &Datum) -> Option<(String, Reply)> {
    let (to, value) = reply_of(arg)?;
    Some((to, Reply { value, failed: failed_of(arg) }))
}

/// The reply a row holds, with its failure, as [`reply_in`] reads it.
pub(crate) fn reply_held_in(body: &Body) -> Option<(String, Reply)> {
    match body {
        Body::Eff(eff) => reply_with(&eff.arg),
        Body::Evolve(Datum::Map(fields)) => fields.get("failed").and_then(reply_with),
        _ => None,
    }
}

impl Cog {
    /// The row at `at`, read back for a caller asking again: its reply is
    /// held for the caller `replied` names at it; when the row cannot be
    /// read, or holds no reply to that caller, why the reply is lost.
    pub(crate) fn reply_read(&mut self, at: Position, row: Result<Row, RowUnread>) {
        self.reading.remove(&at);
        let held = row.and_then(|row| reply_held_in(&row.body).ok_or(RowUnread::NoReply));
        let callers: Vec<String> = self.replied.iter().filter(|(_, replied)| **replied == at).map(|(to, _)| to.clone()).collect();
        for to in callers {
            match &held {
                Ok((replied_to, value)) if *replied_to == to => {
                    self.replies.insert(to, value.clone());
                }
                Ok((replied_to, _)) => {
                    self.unreadable.insert(to, format!("the row at {at} holds a reply to {replied_to}"));
                }
                Err(why) => {
                    self.unreadable.insert(to, format!("the reply at row {at} could not be read back: {why}"));
                }
            }
        }
    }
}

/// The last row of `held` that the outcome of the input `id`, of `class`,
/// stands on and a replay could not make again: what must be durable
/// before the outcome is reported. `None` while its turn is under way.
///
/// - A read stands on the state it read: the cog's `unmade` row as it
///   arrived, and on nothing when there was none.
/// - A turn that performed no effect but its receive and its reply, and
///   heard no other input, stands on its arrival: replayed from there, the
///   program derives the same reply (`execution-journal` §8).
/// - Any other turn stands on the first receive the cog made after the
///   reply, or on its last row once it has ended: the results it observed
///   are asked again on a replay, possibly with other answers.
///
/// A reply the cog holds no effect for came back with a checkpoint; then
/// everything the cog has written stands for it, once the cog is at a
/// receive or has ended.
fn reported_after(held: &Cog, id: &str, class: InputClass) -> Option<Waits> {
    if let (InputClass::Read, Some(stands)) = (class, held.reads.get(id)) {
        return Some(stands.map_or(Waits::Nothing, Waits::Through));
    }
    let serves = |at: Position, op: &str| matches!(held.handler_of(at), Some(HandlerRef::Machine(MachineHandler::Serve)))
        && held.issued.get(&at).is_some_and(|issued| issued.tag.op.0 == op);
    let ended = matches!(held.status, Status::Ended(_));
    let last = held.head.checked_sub(1);
    let replied_at = held.replied.get(id).copied().filter(|at| serves(*at, "reply"));
    let (Some(replied_at), Some(&arrived)) = (replied_at, held.arrivals.get(id)) else {
        let at_receive = held.issued.keys().next_back().is_some_and(|at| serves(*at, "next"));
        return (ended || at_receive).then_some(last).flatten().map(Waits::Through);
    };
    let pure = held.issued.range(arrived + 1..replied_at).next().is_none()
        && held.heard_at.range(arrived + 1..replied_at).next().is_none();
    if pure {
        return Some(Waits::Through(arrived));
    }
    held.issued.range(replied_at + 1..).map(|(at, _)| *at).find(|at| serves(*at, "next"))
        .or(if ended { last } else { None }).map(Waits::Through)
}

/// What an outcome waits for before it is reported.
enum Waits {
    /// Nothing: it stands on no row a crash could lose.
    Nothing,
    /// Its row at this position, durable.
    Through(Position),
}

/// Whether the server's replies are what its replay made: it has opened,
/// and a running one has replayed every row it replays, so a refusal a
/// crash lost is made again. Until then its replies are the fold's, which
/// counts a sealed reply not yet opened as a reply to its seal's call. A cog
/// that ended or stopped replays nothing more.
fn replies_stand(held: &Cog) -> bool {
    match held.status {
        Status::Opening => false,
        Status::Running | Status::Waiting(_) => held.replay.is_empty(),
        _ => true,
    }
}
```

<a name="chunk-invocation-perform"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#invocation-perform`</sub>

```rust {#invocation-perform}
impl Machine {
    /// A call or a join through a cog's handle, or a receive or a reply,
    /// as the machine answers each.
    #[allow(clippy::too_many_arguments)]
    pub(crate) fn invocation(&mut self, now: Now, cog: CogSlot, first: Position, attempt: Position, handler: &HandlerRef,
        op: &str, arg: Datum, out: &mut Vec<Command>) {
        let Some(held) = self.cogs.get(&cog) else { return };
        match (handler, op) {
            (HandlerRef::Machine(MachineHandler::Cog { cog_id }), "call") => {
                let (id, target) = (format!("invoke:{}:{first}", held.cog_id), CogId::new(cog_id.clone()));
                if self.calls.insert(id.clone(), Call { caller: cog, attempt, target: target.clone(), arg }).is_none() {
                    self.queued.entry(target).or_default().push_back(Queued::Call(id));
                }
            }
            (HandlerRef::Machine(MachineHandler::Cog { cog_id }), _) => {
                let target = CogId::new(cog_id.clone());
                let ended = self.slots.get(&target)
                    .and_then(|id| match &self.cogs[id].status {
                        Status::Ended(ended) => Some((*id, ended.clone())),
                        _ => None,
                    });
                match ended {
                    Some((id, ended)) => self.answer_join(now, id, &ended, cog, first, attempt, out),
                    None => self.joins.entry(target).or_default().push((cog, first, attempt)),
                }
            }
            (HandlerRef::Machine(MachineHandler::Serve), "reply") => {
                let server = self.cogs.get_mut(&cog).expect("held above");
                // A reply to a call whose answers were withdrawn is made, and holds nothing.
                let reply = reply_with(&arg).filter(|(to, _)| !server.withdrawn_answers.contains(to));
                if let Some((to, value)) = reply {
                    server.replied.insert(to.clone(), first);
                    server.replies.insert(to, value);
                }
                server.record(now, cog, attempt, AttemptResult::Returned(Datum::Null), None, None, false, out);
            }
            (HandlerRef::Machine(MachineHandler::Serve), _) => {
                let cog_id = held.cog_id.clone();
                self.listening.entry(cog_id).or_default().push((cog, attempt));
            }
            _ => {}
        }
    }
```

A caller outside the machine is reported its input's outcome only once no
later process over the journal can report otherwise (`execution-journal`
§8, leaks wait), and it waits for no more than that. After a machine crash
the cog resumes from its durable rows: what the program derived comes back
the same, while an input and a result it observed (a clock, a read) are lost
or asked again with another answer. So the outcome waits for the last row
of its turn a replay could not make again:

- a read waits for the rows before its arrival, the state it read: they are
  durable already unless a write it read is still being flushed, so a read
  reports at once, and never reports a write a crash could still lose;
- a write whose turn performed no effect but its receive and reply waits for
  its arrival, from which a replay derives the same reply;
- a write whose turn observed or performed anything waits for the cog's next
  receive after the reply, or its end, and with it every row of the turn. A caller whose input's cog ended without
replying is told so once the cog's last row, its end, is durable, so a later
process never finds that cog still running. Until then the machine asks
once for the row to be made durable and holds the report; the cog itself
goes on to its next input at once.

What this costs is one flush per reported outcome, the least a promise to
survive a crash can cost, and no more: the input's arrival asks for no
flush of its own, since nothing outside learns of it before the outcome (a
call between cogs still flushes its arrival, which the caller's journal
leans on), and the journal's one flush makes every row written before it durable, so the
outcomes of many callers and cogs ride on one flush. A cog never waits on
durability, and a call between cogs is not held. That call is answered into
the caller's journal under that journal's own watermark: a crash that keeps
the caller's result but loses the server's turn is still open.

The machine hands calls out once nothing else is left to route.

A serving cog takes one request at a time, and the rest wait for it. They
are handed to its receives in the order they arrived at the machine, calls
from other cogs and inputs from outside alike, whatever their ids. A
caller's ids are its own to choose, so an order by id would let a caller
whose ids sort first keep every other caller waiting for as long as it kept
giving. Each execution keeps the requests not yet handed in a queue, so
handing costs what it hands, not what is waiting. A request heard, answered
or withdrawn meanwhile leaves the queue when it comes up, and so does a call
whose caller has stopped, since a stopped cog never runs again in this
machine. A receive the cog has withdrawn may still be listed as waiting. A
request handed to it is not heard, so it goes back to the head of the queue
for the cog's next receive.

<a name="chunk-invocation-deliver"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#invocation-deliver`</sub>

```rust {#invocation-deliver}
    /// Answer every call its server has replied to, and hand each request
    /// still waiting to a receive its server has waiting. A request the
    /// server has heard already is not handed again: its reply answers it.
    /// Handles carried each way are minted again for the cog receiving
    /// them; one the sender does not hold refuses the call.
    pub(crate) fn deliver(&mut self, now: Now, out: &mut Vec<Command>) {
        self.report_outcomes(out);
        let replied: Vec<(String, CogSlot, CogSlot, Position)> = self.calls.iter().filter_map(|(id, call)| {
            let server = *self.slots.get(&call.target)?;
            let running = self.cogs.get(&call.caller).is_some_and(|cog| matches!(cog.status, Status::Running | Status::Waiting(_)));
            (running && replies_stand(&self.cogs[&server]) && self.cogs[&server].replied.contains_key(id))
                .then(|| (id.clone(), server, call.caller, call.attempt))
        }).collect();
        for (id, server, caller, attempt) in replied {
            // The reply's value, held here or read back from its row first.
            let held = &self.cogs[&server];
            let value = match (held.replies.get(&id), held.unreadable.get(&id)) {
                (Some(reply), _) => Ok(reply.value.clone()),
                (None, Some(why)) => Err(why.clone()),
                (None, None) => {
                    let at = held.replied[&id];
                    self.read_reply(server, at, out);
                    continue;
                }
            };
            self.calls.remove(&id);
            if let Some(held) = self.cogs.get_mut(&server) {
                held.replies.remove(&id);
                held.unreadable.remove(&id);
            }
            let held = &self.cogs[&caller];
            let answered = held.attempts.get(&attempt).and_then(|first| held.issued.get(first))
                .is_some_and(|issued| issued.attempts.iter().any(|held| held.at == attempt && held.outcome.is_some()));
            if !answered {
                let outcome = match value {
                    Ok(value) => self.hand_over(now, server, &value, caller, out)
                        .map_or_else(AttemptResult::Refused, AttemptResult::Returned),
                    Err(why) => AttemptResult::Failed(EdgeFailure::Unknown(why)),
                };
                let held = self.cogs.get_mut(&caller).expect("held above");
                held.record(now, caller, attempt, outcome, None, None, false, out);
            }
        }
        self.hand_queued(now, out);
    }

    /// Hand the requests waiting for each execution to the receives it has
    /// waiting, in the order they arrived. One already heard, answered,
    /// withdrawn or given to another execution, or a call whose caller has
    /// stopped, leaves the queue as it comes up.
    fn hand_queued(&mut self, now: Now, out: &mut Vec<Command>) {
        let ready: Vec<CogId> = self.queued.keys()
            .filter(|target| self.listening.get(*target).is_some_and(|listening| !listening.is_empty()))
            .cloned().collect();
        for target in ready {
            while let Some(queued) = self.queued.get(&target).and_then(VecDeque::front).cloned() {
                let Some(&server) = self.slots.get(&target) else { break };
                let held = &self.cogs[&server];
                // A cog being evolved takes no request until the evolve is made or dropped.
                if held.evolving.is_some() || !matches!(held.status, Status::Running | Status::Waiting(_)) {
                    break;
                }
                let Some((listener, attempt)) = self.listening.get(&target).and_then(|listening| listening.first()).copied()
                else { break };
                let handing = match queued {
                    Queued::Input(id) => match self.inputs.get(&id) {
                        Some((given, arg, class)) if *given == target && !held.arrivals.contains_key(&id) =>
                            Some(Handing { arg: arg.clone(), heard: Heard::Outside(*class), caller: None, id }),
                        _ => None,
                    },
                    Queued::Call(id) => match self.calls.get(&id) {
                        Some(call) if call.target == target && !held.arrivals.contains_key(&id)
                            && self.cogs.get(&call.caller)
                                .is_some_and(|cog| matches!(cog.status, Status::Running | Status::Waiting(_))) =>
                            Some(Handing { arg: call.arg.clone(), heard: Heard::Inside,
                                caller: Some((call.caller, call.attempt)), id }),
                        _ => None,
                    },
                };
                if let Some(queue) = self.queued.get_mut(&target) {
                    queue.pop_front();
                }
                let Some(Handing { id, arg, heard, caller }) = handing else { continue };
                let arg = match caller {
                    Some((caller, called)) => match self.hand_over(now, caller, &arg, listener, out) {
                        Ok(arg) => arg,
                        Err(refused) => {
                            self.calls.remove(&id);
                            let held = self.cogs.get_mut(&caller).expect("a caller is held");
                            held.record(now, caller, called, AttemptResult::Refused(refused), None, None, false, out);
                            continue;
                        }
                    },
                    None => arg,
                };
                if let Some(listening) = self.listening.get_mut(&target) {
                    listening.remove(0);
                }
                let request = request_of(&id, arg);
                let sealed = match caller {
                    None => self.sealed_inputs.get(&id).cloned(),
                    Some(_) => None,
                };
                let server = self.cogs.get_mut(&listener).expect("a listener is held");
                server.arrived(now, listener, attempt, id.clone(), request, heard, sealed, out);
                if server.arrivals.contains_key(&id) {
                    self.sealed_inputs.remove(&id);
                } else {
                    // A receive answered or withdrawn already hears nothing: the
                    // request goes back to the head of the queue for the next.
                    let queued = if caller.is_some() { Queued::Call(id) } else { Queued::Input(id) };
                    self.queued.entry(target.clone()).or_default().push_front(queued);
                }
            }
            if self.queued.get(&target).is_some_and(VecDeque::is_empty) {
                self.queued.remove(&target);
            }
        }
    }
```

A cog waiting only on calls to other cogs, which wait only on calls in
turn, back to it, can never be answered. The wait that closes such a cycle
is refused, naming the cycle's executions. A cog that also waits on a
receive is not in one: a request may yet arrive from outside the cycle.

An input from outside the machine is given under its caller's id, and the
id is the caller's across the machine. Given under an id one cog has
heard, or holds waiting, its outcome is that cog's even when it is given to
another, as when a cell's cog is replaced: the reply that cog made, or, if
it ended without replying, how it ended, because whether it acted is
unknown. The cog it was given to never hears it, so no effect it made runs
twice. That holds only within the target's **family**, the cogs the caller
says stand for it: the ones a cell's cog replaced. Given under an id a cog
outside the family holds, the input is refused at once
(`Command::Misdirected`), naming the id, the cog it was given to and the
cog that holds it, and nothing runs: a caller that reused its id on another
cog is told so, never answered with another cog's reply. Only a cog the
machine holds can report an outcome, or refuse one, this way, so after a
restart a host that replaced cogs opens the ones it replaced; each opens
ended.

**What must hold.** An input given under an id a cog outside the target's
family heard or holds is refused, and the target hears nothing; given
again to the cog that heard it, or to one whose family holds that cog, it
is answered that cog's outcome, in this process and after a restart.

<a name="chunk-invocation-cycles"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#invocation-cycles`</sub>

```rust {#invocation-cycles}
    /// Give the serving cog `target`, from outside the machine, the input
    /// `arg` under its caller's `id`: it reaches a receive of the cog's as
    /// `{from: id, arg}`, as a cog's call does, and its outcome is
    /// reported by `Command::Report`. The id is the caller's and is taken
    /// once: given again under it, in this process or after a crash, the
    /// outcome comes from the reply the cog recorded, or from the input it
    /// already holds, and the cog never hears it twice. A caller's ids are
    /// its own to keep apart from one another; a cog's calls are named
    /// `invoke:`, which no caller uses. An id heard or held by another cog
    /// is refused (`Command::Misdirected`); `input_of_family` names the
    /// cogs whose hearing counts as `target`'s own. `class` is what the
    /// caller declares the input may do, a read or a write, and decides
    /// what its outcome waits for. An id whose answers were withdrawn is
    /// refused (`Command::Withdrawn`), its value never looked at.
    pub fn input(&mut self, now: Now, target: &CogId, id: &str, arg: Datum, class: InputClass) -> Vec<Command> {
        self.input_of_family(now, target, id, arg, class, &[])
    }

    /// [`Machine::input`], where `family` are the cogs `target` stands
    /// for, as a cell's new cog stands for the cogs it replaced: given to
    /// `target` under an id one of them heard, that cog reports it and
    /// `target` never hears it. An id a cog outside `target` and its family
    /// heard or holds is refused, naming the id and both cogs.
    pub fn input_of_family(&mut self, now: Now, target: &CogId, id: &str, arg: Datum, class: InputClass, family: &[CogId])
        -> Vec<Command> {
        self.given(now, target, id, arg, None, class, family)
    }

    /// [`Machine::input_of_family`], for a sealed call: `sealed` is its
    /// request, `request_of(id, arg)`, already sealed under the call's key
    /// by the embedder. From its arrival to its reply every row the cog
    /// writes is sealed under that key
    /// (`x0k:implementation/platform/runtime-sealed-calls`).
    #[allow(clippy::too_many_arguments)]
    pub fn sealed_input_of_family(&mut self, now: Now, target: &CogId, id: &str, arg: Datum, sealed: Sealed, class: InputClass,
        family: &[CogId]) -> Vec<Command> {
        self.given(now, target, id, arg, Some(sealed), class, family)
    }

    /// Whether a cog heard a request under `id`, or withdrew the answers
    /// given under it: an input given under it is answered from what the
    /// cog recorded, or refused, and never heard again, so it is never
    /// sealed again.
    pub fn knows_call(&self, id: &str) -> bool {
        self.cogs.values().any(|held| held.arrivals.contains_key(id) || held.withdrawn_answers.contains(id))
    }

    /// An input given from outside, sealed or not.
    #[allow(clippy::too_many_arguments)]
    fn given(&mut self, now: Now, target: &CogId, id: &str, arg: Datum, sealed: Option<Sealed>, class: InputClass,
        family: &[CogId]) -> Vec<Command> {
        let heard = self.cogs.values().find(|held| held.arrivals.contains_key(id)).map(|held| held.cog_id.clone());
        if let Some(cog_id) = self.cogs.values().find(|held| held.withdrawn_answers.contains(id)).map(|held| held.cog_id.clone()) {
            return vec![Command::Withdrawn { cog_id, id: id.to_string() }];
        }
        let holder = heard.clone().or_else(|| self.inputs.get(id).map(|(given, ..)| given.clone()));
        if let Some(heard_by) = holder.filter(|holder| holder != target && !family.contains(holder)) {
            return vec![Command::Misdirected { cog_id: target.clone(), id: id.to_string(), heard_by }];
        }
        let given = heard.clone().unwrap_or_else(|| target.clone());
        let waiting = self.inputs.get(id).is_some_and(|(before, ..)| *before == given);
        self.inputs.insert(id.to_string(), (given, arg, class));
        // Only a request a receive will hear keeps its sealed form.
        match sealed.filter(|_| heard.is_none()) {
            Some(sealed) => self.sealed_inputs.insert(id.to_string(), sealed),
            None => self.sealed_inputs.remove(id),
        };
        if heard.is_none() && !waiting {
            self.queued.entry(target.clone()).or_default().push_back(Queued::Input(id.to_string()));
        }
        let mut out = Vec::new();
        self.route(now, &mut out);
        out
    }

    /// Have the row at `at` of `server`'s journal read back, once: it holds
    /// a reply a caller asks for again whose value this process does not hold.
    fn read_reply(&mut self, server: CogSlot, at: Position, out: &mut Vec<Command>) {
        let Some(cog) = self.cogs.get_mut(&server) else { return };
        if cog.reading.insert(at) {
            out.push(Command::ReadReply { cog: server, cog_id: cog.cog_id.clone(), at });
        }
    }

    /// Report each input's outcome its server has replied to, or heard and
    /// ended without replying to.
    fn report_outcomes(&mut self, out: &mut Vec<Command>) {
        let inputs: Vec<(String, CogId, InputClass)> =
            self.inputs.iter().map(|(id, (target, _, class))| (id.clone(), target.clone(), *class)).collect();
        for (id, target, class) in inputs {
            let Some(&server) = self.slots.get(&target) else { continue };
            let held = &self.cogs[&server];
            if !replies_stand(held) {
                continue;
            }
            // An outcome is reported once the turn that settled it is behind
            // the cog and durable, so no later process contradicts it.
            if let Some(&at) = held.replied.get(&id) {
                let (Some(waits), durable) = (reported_after(held, &id, class), held.durable) else { continue };
                let reportable = match waits {
                    Waits::Nothing => true,
                    Waits::Through(settled) => self.may_report(&target, durable, settled, out),
                };
                if !reportable {
                    continue;
                }
                // The reply's value, held here or read back from its row first.
                let held = &self.cogs[&server];
                let told = match (held.replies.get(&id), held.unreadable.get(&id)) {
                    (Some(value), _) => Ok(value.clone()),
                    (None, Some(why)) => Err(why.clone()),
                    (None, None) => {
                        self.read_reply(server, at, out);
                        continue;
                    }
                };
                self.inputs.remove(&id);
                self.sealed_inputs.remove(&id);
                if let Some(cog) = self.cogs.get_mut(&server) {
                    cog.reads.remove(&id);
                    // Told once; asked again, it is read back from its row.
                    cog.replies.remove(&id);
                    cog.unreadable.remove(&id);
                }
                out.push(match told {
                    Ok(Reply { failed: Some(failed), .. }) => Command::Report { cog_id: target, id, outcome: Err(Unanswered::Failed(failed)) },
                    Ok(reply) => Command::Report { cog_id: target, id, outcome: Ok(reply.value) },
                    Err(why) => Command::Unreadable { cog_id: target, id, why },
                });
                continue;
            }
            if let (true, Status::Ended(ended)) = (held.arrivals.contains_key(&id), &held.status) {
                let (ended, durable, last) = (ended.clone(), held.durable, held.head.checked_sub(1));
                let Some(last) = last else { continue };
                if self.may_report(&target, durable, last, out) {
                    self.inputs.remove(&id);
                    self.sealed_inputs.remove(&id);
                    out.push(Command::Report { cog_id: target, id, outcome: Err(Unanswered::Ended(ended)) });
                }
            }
        }
    }

    /// Whether an outcome `target` settled, standing behind its row at
    /// `settled`, may be reported to its caller: once that row is durable.
    /// Until it is, a durability wait for it is asked, once.
    fn may_report(&mut self, target: &CogId, durable: Option<Position>, settled: Position, out: &mut Vec<Command>)
        -> bool {
        if durable.is_some_and(|durable| durable >= settled) {
            return true;
        }
        if self.report_waits.get(target).is_none_or(|asked| *asked < settled) {
            self.report_waits.insert(target.clone(), settled);
            out.push(Command::WaitDurable { cog_id: target.clone(), position: settled });
        }
        false
    }

    /// Every waiting cog and what it waits on.
    pub(crate) fn waiting(&self) -> BTreeMap<CogSlot, Vec<Ticket>> {
        self.cogs.iter()
            .filter_map(|(id, cog)| match &cog.status {
                Status::Waiting(on) => Some((*id, on.clone())),
                _ => None,
            })
            .collect()
    }

    /// The cogs a waiting cog calls, when calls are all it waits on; `None`
    /// when anything else it waits on could answer it.
    fn waits_only_on_calls(&self, id: CogSlot) -> Option<Vec<CogSlot>> {
        let cog = self.cogs.get(&id)?;
        let Status::Waiting(on) = &cog.status else { return None };
        on.iter().map(|ticket| {
            let first = cog.tickets.get(ticket)?;
            let issued = cog.issued.get(first)?;
            match (cog.handler_of(*first), issued.tag.op.0.as_str(), cog.set.state(*ticket)) {
                (Some(HandlerRef::Machine(MachineHandler::Cog { cog_id })), "call", Some(State::Open)) =>
                    self.slots.get(&CogId::new(cog_id.clone())).copied(),
                _ => None,
            }
        }).collect()
    }

    /// A wait begun in this event that closes a cycle of cogs, each waiting
    /// only on calls to the next, is refused, naming them: none of them
    /// could ever be answered. A cog that also waits on a receive is not in
    /// a cycle, since a request may yet arrive.
    pub(crate) fn refuse_cycles(&mut self, before: &BTreeMap<CogSlot, Vec<Ticket>>, out: &mut Vec<Command>) {
        let begun: Vec<CogSlot> = self.waiting().into_iter()
            .filter(|(id, on)| before.get(id) != Some(on))
            .map(|(id, _)| id)
            .collect();
        for id in begun {
            let Some(cycle) = self.cycle_through(id) else { continue };
            let names = cycle.iter().map(|member| self.cogs[member].cog_id.to_string()).collect();
            let cog = self.cogs.get_mut(&id).expect("waiting above");
            cog.run(id, Resume::Refused(WaitRefused::Cycle(names)), out);
        }
    }

    /// The cogs from `start` around a cycle of call-only waits back to it.
    fn cycle_through(&self, start: CogSlot) -> Option<Vec<CogSlot>> {
        let mut path = vec![start];
        let mut seen = BTreeSet::from([start]);
        let mut frontier = vec![(start, self.waits_only_on_calls(start)?, 0)];
        while let Some((_, targets, next)) = frontier.last_mut() {
            let Some(&target) = targets.get(*next) else {
                frontier.pop();
                path.pop();
                continue;
            };
            *next += 1;
            if target == start {
                return Some(path);
            }
            if seen.insert(target) {
                if let Some(onward) = self.waits_only_on_calls(target) {
                    path.push(target);
                    frontier.push((target, onward, 0));
                }
            }
        }
        None
    }
}
```

<a name="chunk-invocation-module"></a><sub>[`src/invocation.rs`](../../crates/x0k-runtime/src/invocation.rs) · `#invocation-module` · assembles [invocation-imports](#chunk-invocation-imports) · [invocation-call](#chunk-invocation-call) · [invocation-perform](#chunk-invocation-perform) · [invocation-deliver](#chunk-invocation-deliver) · [invocation-cycles](#chunk-invocation-cycles)</sub>

```rust {#invocation-module file="src/invocation.rs"}
<<invocation-imports>>

<<invocation-call>>

<<invocation-perform>>

<<invocation-deliver>>

<<invocation-cycles>>
```

Every row any cog writes is stamped from one clock the machine's cogs
share, past every row written before it. A cause is written before what
it causes, a spawn before the child's admission and a child's end before
its settlement, so the union of the machine's journals, ordered by that
stamp, is one order that keeps every journal's own.

<a name="chunk-ids-module"></a><sub>[`src/ids.rs`](../../crates/x0k-runtime/src/ids.rs) · `#ids-module` · assembles [ids-doc](#chunk-ids-doc) · [ids-cog](#chunk-ids-cog) · [ids-handle](#chunk-ids-handle) · [ids-tag](#chunk-ids-tag) · [ids-now](#chunk-ids-now) · [ids-closure](#chunk-ids-closure)</sub>

```rust {#ids-module file="src/ids.rs"}
<<ids-doc>>

<<ids-cog>>

<<ids-handle>>

<<ids-tag>>

<<ids-now>>

<<ids-closure>>
```

<a name="chunk-runtime-module"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime/src/lib.rs) · `#runtime-module` · assembles [runtime-lib](#chunk-runtime-lib)</sub>

```rust {#runtime-module file="src/lib.rs"}
<<runtime-lib>>
```

## What this does not do yet

What holds is the hard part. The machine writes a cog's record and reads
it back as the only authority on what the cog heard, and a crash at any
boundary between two commands, of the process or of the whole machine,
resumes to the same end without performing any world-changing effect
twice. Around that core:

- A resume reads from the cog's newest checkpoint, not from its first row
  (`x0k:implementation/platform/runtime-recovery`, "Checkpoints"). A cog
  that serves from a state is checkpointed at its receive, the same
  boundary where it may take a new program
  (`x0k:implementation/platform/runtime-evolve`).
- A budget bounds a run's slice, the cog's total, and how many effects it
  may have outstanding (`x0k:implementation/platform/runtime-adapters`,
  "Budgets"). A total bounds what the cog's effects cost as well as what
  it computes: an answer whose edge says what it cost is charged when it
  is recorded, and a child's total is carved from what its parent has
  left. Runs are carried out in the order they are commanded, so runnable
  cogs take turns a slice at a time.
- The machine installs handlers of its own: the clock and its wakes,
  ingress and egress, reads of another execution's journal, loads by pin,
  children, calls and joins through a cog's handle, and a serving cog's
  receive and reply ("Children", "Calls between cogs"). A cog reaches
  another only through a handle. A wait that closes a cycle is refused,
  and a serving cog hears the requests waiting for it in the order they
  arrived.
- A run can be interrupted from outside ("Interrupting a run"). An
  outcome is reported to a caller outside the machine only once no later
  process can contradict it. A load's row holds its seed's pin wherever
  the embedder keeps seeds.
- An argument and an answer are held to the shapes their install states,
  and a revoked handle refuses every issue after its revocation.

What is not done yet belongs to the machine's readiness work for its most
demanding client (intent `919031bb`):

- A total bounds what an edge reports an answer cost, but a child's part
  is not taken out of what its parent has left, so a parent and its
  children can together spend past the parent's total (intent `9a7c00da`).
- Most installs state no shapes, so most values cross an interface
  unchecked (intent `e1a14765`).
- A cog holds the handles it was admitted with. One can be revoked while
  it runs, but none can be granted (intent `d2836a23`).
- Most edges do not yet say what withdrawing their acts means, so those
  acts cannot be withdrawn.
- A program cannot be run against a recorded journal to find where it
  first asks something different (intent `dfd310cb`).
- Observing a cog means asking its host or reading its journal. A cog
  publishes no status as facts for a view to answer (intent `e4bf45eb`).
- A cog that serves from a state is not checkpointed while a call is
  under way, so a resume replays the turn since its receive
  (intent `1d89e2e5`).
- Two cogs' journals agree about a call between them because the server's
  arrival is flushed. The general rule for which journal becomes durable
  first, and for recovering when they disagree, is open (intent `1a361115`).
