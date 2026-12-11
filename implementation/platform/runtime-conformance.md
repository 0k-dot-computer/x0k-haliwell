# The machine's conformance suite

```turtle folio:document
implementation:platform\/runtime-conformance a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "A simulated embedder for the machine — an in-memory store with a durable watermark that also takes in, as durable, the rows another store kept of an execution (each as its kind and canonical CBOR, refused by position when cut short, not a machine row, misfiled or out of place), process and machine crashes, handlers whose world outlives every crash, and the loop that carries out the machine's commands one at a time — and the suite it runs: a cog that counts twice and reads a clock once is crashed at every command boundary, both ways, and each resumed run ends the same, performs no world-changing effect twice and none below its record's watermark; and cogs with many effects outstanding, withdrawals and checks hear, under shuffled delivery and every crash, exactly what their journals say they heard. Any adapter runs the same sweep." ;
    x0k:concerns "shared-runtime", "conformance", "recovery", "crash", "simulation" ;
    x0k:cites implementation:platform\/runtime,
        implementation:platform\/runtime-recovery,
        implementation:platform\/runtime-plan ;
    x0k:implements architecture:execution-journal,
        architecture:effect-identity ;
    x0k:motivatedBy intent:ee2d8c8f-9786-df30-2d9c-7eeb77758a77 ;
    folio:tangleCrate "crates/x0k-runtime" ;
    folio:tangleRoot "src/sim.rs" .
```

The machine (`x0k:implementation/platform/runtime`) does no I/O, so a test
can be its embedder. The simulated embedder here carries out one command
at a time and delivers one event at a time, which makes every boundary
between two commands a place a crash can fall, and makes the whole sweep
deterministic. It is compiled with the crate's tests and behind the `sim`
feature, so an adapter's own suite runs the same sweep over its own
programs (`x0k:implementation/platform/runtime-plan`).

## The simulated store

The store keeps each execution's rows as canonical bytes, so every
recovery reads its journal back through the same spelling a real store
holds. Appending refuses a row that is not at the head. A commit makes
every row so far durable; a machine crash loses every row past its
execution's watermark.

A later process finds an execution's rows in a store that outlived the
one that wrote them: the native shell's plain-file journal, or another
store behind the journal interface, each row kept as its kind and its
canonical CBOR (`x0k:implementation/platform/runtime-native`). The store
takes such rows in as durable, so the machine opens the execution on them
through its own recovery, the path a crash takes. It takes a row in only
at the execution's next position, as canonical CBOR of a machine row, and
as the bytes and the kind that row is written as; any other row is refused
by its position and its reason, and nothing past it is taken in. Whether
the rows are this execution's, and whether its program makes them again,
is the machine's to decide when it opens them.

<a name="chunk-sim-imports"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-imports`</sub>

```rust {#sim-imports}
//! A simulated embedder: an in-memory store with a durable watermark and
//! both kinds of crash, handlers that keep what they did to their world,
//! and the loop that carries out the machine's commands. The machine's
//! conformance suite runs on it, under any adapter.
use std::collections::{BTreeMap, BTreeSet, VecDeque};
use std::fmt;

use x0k_journal::{ByteRow, Recorded};
use x0k_runtime_contract::cbor::Malformed;
use x0k_runtime_contract::{
    Binding, Datum, Declaration, EdgeFailure, EffectCeiling, EffectResult, Probed, Reference, Withdrawal,
};

use crate::adapter::{Adapter, AdapterCaps, Fault, Instance, Op, Resume, Step, Then};
use crate::budget::{Budget, Units};
use crate::checkpoint::Checkpoint;
use crate::first_of::{self, FirstOf};
use crate::ids::{ClosurePin, CogSlot, EffectName, CogId, Handle, InterfacePin, Now, OpName, Position, Tag, Ticket};
use crate::install::{HandlerRef, Install, MachineHandler, Table};
use crate::machine::{CogSpec, Command, Event, Machine, Status};
use crate::row::{Body, Ended, AttemptResult, Refused, Row};
use crate::row_datum::NotARow;
```

<a name="chunk-sim-store"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-store`</sub>

```rust {#sim-store}
/// An append refused: its row carries another position than the head.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct StaleHead {
    pub position: u64,
    pub head: u64,
}

/// Every execution's rows as canonical bytes, and how many of each are on
/// stable storage.
#[derive(Clone, Debug, Default)]
pub struct Store {
    rows: BTreeMap<CogId, Vec<Vec<u8>>>,
    durable: BTreeMap<CogId, usize>,
}

impl Store {
    fn append(&mut self, cog_id: &CogId, position: u64, row: &Row) -> Result<(), StaleHead> {
        let rows = self.rows.entry(cog_id.clone()).or_default();
        if position != rows.len() as u64 {
            return Err(StaleHead { position, head: rows.len() as u64 });
        }
        rows.push(row.to_datum().to_cbor());
        Ok(())
    }

    /// Commit every row of `cog_id`; answer the last durable position.
    fn commit(&mut self, cog_id: &CogId) -> Option<u64> {
        let held = self.rows.get(cog_id).map_or(0, Vec::len);
        self.durable.insert(cog_id.clone(), held);
        held.checked_sub(1).map(|last| last as u64)
    }

    /// Every execution the store holds a row of.
    pub fn cog_ids(&self) -> Vec<CogId> {
        self.rows.iter().filter(|(_, rows)| !rows.is_empty()).map(|(cog_id, _)| cog_id.clone()).collect()
    }

    /// How many of `cog_id`'s rows are durable.
    pub fn durable(&self, cog_id: &CogId) -> usize {
        self.durable.get(cog_id).copied().unwrap_or(0)
    }

    /// `cog_id`'s rows, read back through their bytes.
    pub fn read(&self, cog_id: &CogId) -> Vec<Recorded<Row>> {
        self.read_from(cog_id, 0)
    }

    /// Every byte the store holds of `cog_id`'s rows, in order: what a
    /// search of the journal's file reads.
    pub fn bytes(&self, cog_id: &CogId) -> Vec<u8> {
        self.rows.get(cog_id).map(|rows| rows.concat()).unwrap_or_default()
    }

    /// `cog_id`'s rows from position `from` on, read back through their
    /// bytes.
    pub fn read_from(&self, cog_id: &CogId, from: usize) -> Vec<Recorded<Row>> {
        self.rows.get(cog_id).into_iter().flatten().enumerate().skip(from).map(|(position, bytes)| {
            let datum = Datum::from_cbor(bytes).expect("a stored row is canonical");
            let row = Row::from_datum(&datum).expect("a stored row reads back");
            Recorded { execution: cog_id.clone(), position: position as u64, seq: position as u64, row }
        }).collect()
    }

    /// A machine crash: every row past each watermark is lost.
    fn lose_the_uncommitted(&mut self) {
        for (cog_id, rows) in &mut self.rows {
            rows.truncate(self.durable.get(cog_id).copied().unwrap_or(0));
        }
    }

    /// Take in `rows`, which another store kept of `cog_id` as each row's
    /// kind and canonical CBOR, after the rows this store holds of it, all
    /// durable, as a later process finds them. A row refused takes in
    /// nothing past it.
    pub fn take_in(&mut self, cog_id: &CogId, rows: impl IntoIterator<Item = Recorded<ByteRow>>) -> Result<(), NotTaken> {
        let held = self.rows.entry(cog_id.clone()).or_default();
        for recorded in rows {
            let position = recorded.position;
            if position != held.len() as u64 {
                return Err(NotTaken::Stale(StaleHead { position, head: held.len() as u64 }));
            }
            let datum = Datum::from_cbor(&recorded.row.body).map_err(|error| NotTaken::NotCbor { position, error })?;
            let row = Row::from_datum(&datum).map_err(|error| NotTaken::NotARow { position, error })?;
            if row.body.kind() != recorded.row.kind || row.to_datum().to_cbor() != recorded.row.body {
                return Err(NotTaken::Misfiled { position });
            }
            held.push(recorded.row.body);
            self.durable.insert(cog_id.clone(), held.len());
        }
        Ok(())
    }
}

/// A row another store kept that the simulated store does not take in, by
/// its position.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum NotTaken {
    /// It is not the execution's next position.
    Stale(StaleHead),
    /// Its bytes are not canonical CBOR: cut short mid-row, or altered.
    NotCbor { position: u64, error: Malformed },
    /// Its bytes are canonical CBOR of something that is not a machine row.
    NotARow { position: u64, error: NotARow },
    /// It is filed under another kind than its row's, or as other bytes
    /// than the ones its row is written as.
    Misfiled { position: u64 },
}

impl fmt::Display for NotTaken {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            NotTaken::Stale(StaleHead { position, head }) =>
                write!(f, "the row at {position} is not at the head, which is {head}"),
            NotTaken::NotCbor { position, error } => write!(f, "the row at {position} is {error}"),
            NotTaken::NotARow { position, error } => write!(f, "the row at {position} is not a machine row: {}", error.0),
            NotTaken::Misfiled { position } =>
                write!(f, "the row at {position} is not filed as the kind and the bytes its row is written as"),
        }
    }
}

impl std::error::Error for NotTaken {}
```

## A world that remembers

A handler performs an effect on a world that outlives every crash, which is
what makes a crash dangerous: the world may hold an act the journal's last
rows did not reach. The counter keeps each effect it performed by name, so
its probe can say whether one happened, and counts how often each was
performed, so the suite can see that none ran twice. The clock reads the
same time whenever it is read, so an observation asked again answers as the
lost one did.

Most handlers give an attempt its outcome as they perform it. A handler
with its own asynchrony may hold one back and give it with a later
attempt: a tape holds a result until every result its recording wrote
before it has been given (`x0k:implementation/platform/runtime-tape`). So
the world hands each attempt to `give`, which gives back every outcome now
ready, each with what the handler records beside it and the binding it
gives it under; a handler that gives at once need only `perform`. When
the world has nothing else to carry out it calls each handler's `idle`,
which gives back what the handler held for something that will now not
come.

A handler may also decline an attempt: it gives an outcome, a refusal, and
says it declines. Under a first-of
(`x0k:implementation/platform/runtime-first-of`) the next member then
performs the attempt; anywhere else the outcome stands as given.

<a name="chunk-sim-handler"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-handler`</sub>

```rust {#sim-handler}
/// One attempt's outcome as a handler gives it, and what the handler
/// records beside it.
#[derive(Clone, Debug, PartialEq)]
pub struct Given {
    pub effect: EffectName,
    pub attempt: Position,
    pub outcome: AttemptResult,
    pub recorded: Option<Datum>,
    /// The binding the outcome is given under; the attempt's own when
    /// `None`.
    pub binding: Option<Binding>,
    /// The handler declines the attempt: under a first-of the next member
    /// performs it; elsewhere the outcome stands.
    pub declined: bool,
}

/// A handler in the simulated world. Whatever it does to the world stays
/// done across every crash.
pub trait Handler {
    /// Perform `effect`'s attempt, answering its outcome.
    fn perform(&mut self, effect: &EffectName, tag: &Tag, arg: &Datum) -> AttemptResult;
    /// Perform `effect`'s attempt `attempt` and give back every outcome now
    /// ready: this attempt's at once, unless the handler holds it for a
    /// later attempt to give.
    fn give(&mut self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> Vec<Given> {
        vec![Given {
            effect: effect.clone(), attempt, outcome: self.perform(effect, tag, arg), recorded: None, binding: None,
            declined: false,
        }]
    }
    /// Give back what the handler holds for something that will not come:
    /// the world has nothing else to carry out.
    fn idle(&mut self) -> Vec<Given> {
        Vec::new()
    }
    /// The machine refused `effect`, bound to this handler, before any
    /// handler heard of it. A handler that plays a recording counts it, and
    /// gives back every outcome that releases.
    fn refused(&mut self, effect: &EffectName, tag: &Tag, arg: &Datum, refused: &Refused) -> Vec<Given> {
        let _ = (effect, tag, arg, refused);
        Vec::new()
    }
    /// What `reference` reads, for an operation answered by reference: the
    /// answer `effect` was given beside it, read again. A handler that
    /// answers nothing by reference keeps this default, which fails.
    fn reread(&mut self, effect: &EffectName, tag: &Tag, reference: &Datum) -> AttemptResult {
        let _ = (effect, reference);
        AttemptResult::Failed(EdgeFailure::Refused(format!("{} answers nothing by reference", tag.op.0)))
    }
    /// Whether `effect` happened, as far as the world can say.
    fn probe(&mut self, effect: &EffectName) -> Probed;
    /// How many times each effect was performed.
    fn performs(&self) -> BTreeMap<EffectName, u32>;
}
```

<a name="chunk-sim-counter"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-counter`</sub>

```rust {#sim-counter}
/// A counter in the world: `next n` adds `n` and answers the new count.
/// It keeps every effect it performed, by name, so its probe can answer.
#[derive(Clone, Debug, Default)]
pub struct Counter {
    pub count: u64,
    pub performed: BTreeMap<EffectName, u64>,
    pub performs: BTreeMap<EffectName, u32>,
}

impl Handler for Counter {
    fn perform(&mut self, effect: &EffectName, _: &Tag, arg: &Datum) -> AttemptResult {
        let Datum::Integer(by) = arg else { return AttemptResult::Returned(Datum::Null) };
        self.count += by.to_u64().unwrap_or(0);
        self.performed.insert(effect.clone(), self.count);
        *self.performs.entry(effect.clone()).or_default() += 1;
        AttemptResult::Returned(Datum::Integer(self.count.into()))
    }

    fn probe(&mut self, effect: &EffectName) -> Probed {
        match self.performed.get(effect) {
            Some(count) => Probed::Happened(EffectResult::of(Datum::Integer((*count).into()))),
            None => Probed::NotHappened("the counter holds no such effect".into()),
        }
    }

    fn performs(&self) -> BTreeMap<EffectName, u32> {
        self.performs.clone()
    }
}
```

<a name="chunk-sim-clock"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-clock`</sub>

```rust {#sim-clock}
/// A clock that reads the same time whenever it is read: an observation
/// asked again answers as the lost one did.
#[derive(Clone, Debug, Default)]
pub struct Clock {
    pub reads: BTreeMap<EffectName, u32>,
}

impl Handler for Clock {
    fn perform(&mut self, effect: &EffectName, _: &Tag, _: &Datum) -> AttemptResult {
        *self.reads.entry(effect.clone()).or_default() += 1;
        AttemptResult::Returned(Datum::Integer(7u64.into()))
    }

    fn probe(&mut self, _: &EffectName) -> Probed {
        Probed::Unknowable
    }

    fn performs(&self) -> BTreeMap<EffectName, u32> {
        self.reads.clone()
    }
}
```

A ledger answers its reads by reference. `add` appends an entry and
answers how many the ledger holds. `read` answers every entry, and names
how many there were as the reference that reads the same answer again,
however many the ledger holds by then. Each entry's text carries a marker,
so a check can look for an answer's bytes wherever they might be kept. A
ledger that forgets answers every read again as never sent, as a host
that held a read's values only in memory does after a restart.

<a name="chunk-sim-ledger"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-ledger`</sub>

```rust {#sim-ledger}
/// What every ledger entry's text begins with.
pub const LEDGER_ENTRY: &str = "ledger-entry:";

/// A ledger in the world, read by reference. Its adds, by name, answer
/// its probe; its reads again are counted.
#[derive(Clone, Debug, Default)]
pub struct Ledger {
    pub entries: Vec<Datum>,
    pub added: BTreeMap<EffectName, u64>,
    pub performs: BTreeMap<EffectName, u32>,
    pub read_again: u32,
    /// Answer every read again one entry short of its reference: a ledger
    /// that no longer reads what it read.
    pub misreads: bool,
    /// Answer every read again `NotSent`: a ledger that held what it read
    /// only in memory, and lost it.
    pub forgets: bool,
}

impl Ledger {
    fn held(&self) -> Datum {
        Datum::Integer((self.entries.len() as u64).into())
    }
}

impl Handler for Ledger {
    fn perform(&mut self, effect: &EffectName, tag: &Tag, _: &Datum) -> AttemptResult {
        if tag.op.0 != "add" {
            return AttemptResult::Returned(Datum::List(self.entries.clone()));
        }
        self.entries.push(Datum::Text(format!("{LEDGER_ENTRY}{}", self.entries.len())));
        self.added.insert(effect.clone(), self.entries.len() as u64);
        *self.performs.entry(effect.clone()).or_default() += 1;
        AttemptResult::Returned(self.held())
    }

    fn give(&mut self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> Vec<Given> {
        let outcome = self.perform(effect, tag, arg);
        let recorded = (tag.op.0 == "read").then(|| Datum::Map([("reference".to_string(), self.held())].into()));
        vec![Given { effect: effect.clone(), attempt, outcome, recorded, binding: None, declined: false }]
    }

    fn reread(&mut self, _: &EffectName, _: &Tag, reference: &Datum) -> AttemptResult {
        self.read_again += 1;
        if self.forgets {
            return AttemptResult::NotSent("the ledger no longer holds what it read".into());
        }
        let upto = match reference {
            Datum::Integer(upto) => upto.to_u64().unwrap_or(u64::MAX) as usize,
            _ => usize::MAX,
        };
        let upto = if self.misreads { upto.saturating_sub(1) } else { upto };
        match self.entries.get(..upto) {
            Some(entries) => AttemptResult::Returned(Datum::List(entries.to_vec())),
            None => AttemptResult::Failed(EdgeFailure::NotPerformed(format!("the ledger holds fewer than {upto} entries"))),
        }
    }

    fn probe(&mut self, effect: &EffectName) -> Probed {
        match self.added.get(effect) {
            Some(held) => Probed::Happened(EffectResult::of(Datum::Integer((*held).into()))),
            None => Probed::NotHappened("the ledger holds no such add".into()),
        }
    }

    fn performs(&self) -> BTreeMap<EffectName, u32> {
        self.performs.clone()
    }
}

/// The ledger's install: `Ledger.add`, a consequential act with a probe,
/// and `Ledger.read`, a read answered by reference.
pub fn ledger_install() -> Install {
    let add = Declaration::consequential(EffectCeiling::NonIdempotent, true).expect("a consequential act")
        .withdrawn_as(Withdrawal::BestEffort);
    let read = Declaration::read().answered_by_reference().expect("a read is answered by reference");
    let mut install = edge_install("Ledger", "pin:ledger", "add", add, "ledger");
    install.ops.insert(OpName("read".to_string()), read);
    install
}
```

The world is the store and the handlers. It also keeps every world-changing
perform it saw while its effect's row was below the watermark: the gate the
machine promises, observed from outside.

<a name="chunk-sim-world"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-world`</sub>

```rust {#sim-world}
/// What outlives a crash: the store and the handlers' world, every
/// world-changing perform seen below its row's watermark, and the
/// checkpoints kept beside the journals. A checkpoint outlives even the
/// rows it covers: a machine crash can lose those, and then its head no
/// longer stands.
#[derive(Default)]
pub struct World {
    pub store: Store,
    pub handlers: BTreeMap<String, Box<dyn Handler>>,
    /// Artifacts whose effects change the world, held to the gate.
    pub world_changing: Vec<String>,
    pub below_watermark: Vec<EffectName>,
    /// Every attempt the machine asked to cancel.
    pub cancelled: Vec<Position>,
    /// Each outcome reported to a caller outside the machine, by its id:
    /// the reply, or how the cog that heard the input ended before
    /// replying.
    pub outcomes: BTreeMap<String, Result<Datum, crate::machine::Unanswered>>,
    /// Each input answered whose reply could not be read back, and why.
    pub unreadable: BTreeMap<String, String>,
    /// Each input refused because a cog outside its target's family holds
    /// its id: the cog it was given to, and the cog holding it.
    pub misdirected: BTreeMap<String, (CogId, CogId)>,
    /// Each input refused because the answers under its id were withdrawn.
    pub withdrawn: BTreeSet<String>,
    /// Whether the journal has lost the rows replies are read back from.
    pub reply_rows_lost: bool,
    /// What the machine noticed and recorded nowhere, in order.
    pub notices: Vec<crate::machine::Notice>,
    pub kept: BTreeMap<CogId, Checkpoint>,
    /// The admission every handler's answer names as its binding, when a
    /// newer handler set was admitted after a crash; else the install's.
    pub admitted: Option<String>,
    /// Messages waiting on each ingress channel, by sender's id, until
    /// acknowledged; and how often each was delivered.
    pub inbox: BTreeMap<String, Vec<(String, Datum)>>,
    pub deliveries: BTreeMap<String, u32>,
    /// Everything egress sent.
    pub outbox: Vec<Emitted>,
    /// How many journal reads the world answered.
    pub journal_reads: u32,
    /// Seeds by their pin, for the loader to resolve.
    pub pins: BTreeMap<String, Vec<u8>>,
    /// Each first-of an install binds, by its artifact: the members its
    /// binding resolves to.
    pub combinators: BTreeMap<String, FirstOf>,
    /// The keys sealed calls are sealed under
    /// (`x0k:implementation/platform/runtime-sealed-calls`).
    pub keys: crate::sealed::SimKeys,
    /// Each sealed input whose request the keys refused to seal, by its id,
    /// and why: the machine never heard it.
    pub unsealed: BTreeMap<String, crate::sealed::SimRefused>,
}

/// One send out of an egress channel, and how many of its execution's rows
/// were durable when it left.
#[derive(Clone, Debug, PartialEq)]
pub struct Emitted {
    pub channel: String,
    pub effect: EffectName,
    pub attempt: Position,
    pub value: Datum,
    pub durable: usize,
}

impl World {
    pub fn handler<H: Handler + 'static>(mut self, artifact: &str, handler: H, world_changing: bool) -> World {
        self.handlers.insert(artifact.to_string(), Box::new(handler));
        if world_changing {
            self.world_changing.push(artifact.to_string());
        }
        self
    }

    /// Resolve `first_of`'s binding to its members.
    pub fn first_of(mut self, first_of: &FirstOf) -> World {
        self.combinators.insert(first_of.binding().artifact, first_of.clone());
        self
    }
}
```

<a name="chunk-sim-crash"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-crash`</sub>

```rust {#sim-crash}
/// Which crash.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum Crash {
    /// The process dies: every appended row survives.
    Process,
    /// The machine loses power: rows past each watermark are lost.
    Machine,
}
```

The world delivers what is pending as it arose, or shuffled by a seed: any
order a real world could deliver answers in, reproducibly.

<a name="chunk-sim-deliver"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-deliver`</sub>

```rust {#sim-deliver}
/// The order the simulated world delivers what is pending: as it arose,
/// or shuffled by a seed, so answers land in any order a real world could
/// deliver them.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum Deliver {
    InOrder,
    Shuffled(u64),
}
```

## The embedder

One machine, one adapter, its instances, and the world. A step carries out
the next command, else delivers the next event; commands are counted, and a
crash after `n` of them is a crash at that boundary. Crashing keeps only
the world.

A step can also say what it did (`carry`): the command it carried out and
the events that posted back, or the event it delivered and the commands
the machine answered with. A figure that animates the machine draws from
that, one step at a time, and a test reads it to see where a run stands
without reaching into the machine.

<a name="chunk-sim-sim"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-sim`</sub>

```rust {#sim-sim}
/// The embedder, simulated: one machine, one adapter, its instances, and
/// the world, driven one command or event at a time.
pub struct Sim<A: Adapter> {
    pub machine: Machine,
    pub adapter: A,
    pub programs: BTreeMap<String, A::Program>,
    instances: BTreeMap<CogSlot, A::Instance>,
    pub world: World,
    commands: VecDeque<Command>,
    events: VecDeque<Event>,
    now: u64,
    /// Commands carried out so far: the boundaries a crash can fall on.
    pub carried: usize,
    pub deliver: Deliver,
    /// Rows handed to the machine by reads: what resuming cost.
    pub folded: usize,
    /// Instances made from snapshots.
    pub restored: usize,
    /// Answers read again by their references.
    pub read_again: usize,
    /// Reply rows read back for callers asking again.
    pub replies_read: usize,
    /// Sealed rows the keys were asked to open.
    pub opened: usize,
    /// Messages this process has delivered: a new process delivers every
    /// unacknowledged message again, as a sender resends.
    delivered: std::collections::BTreeSet<String>,
    /// Hold every commit until `commit` is called.
    pub defer_commits: bool,
    deferred: Vec<(CogId, Position)>,
    /// Attempts on edges the world holds no handler for, waiting for a
    /// hand. The process's: a crash drops them.
    held: Vec<Held>,
    /// Receives with nothing to deliver yet: the cog, the attempt and the
    /// channel. The process's too.
    listening: Vec<(CogSlot, Position, String)>,
    /// Attempts performed under a first-of, by execution and position. The
    /// process's too: after a crash, recovery offers an effect to the first
    /// member again.
    offered: BTreeMap<(CogId, Position), Offer>,
}

/// One step of the embedder: a command carried out and the events it
/// posted, or an event delivered and the commands the machine answered
/// with.
#[derive(Clone, Debug, PartialEq)]
pub enum Carried {
    Command { command: Command, posted: Vec<Event> },
    Event { event: Event, commanded: Vec<Command> },
}

impl<A: Adapter> Sim<A> {
    pub fn new(adapter: A, programs: BTreeMap<String, A::Program>, world: World) -> Sim<A> {
        let machine = Machine::new(vec![adapter.caps()]);
        Sim { machine, adapter, programs, instances: BTreeMap::new(), world, commands: VecDeque::new(),
            events: VecDeque::new(), now: 0, carried: 0, deliver: Deliver::InOrder, folded: 0, restored: 0, read_again: 0, replies_read: 0,
            opened: 0, delivered: Default::default(), defer_commits: false, deferred: Vec::new(), held: Vec::new(),
            listening: Vec::new(), offered: BTreeMap::new() }
    }

    pub fn admit(&mut self, spec: CogSpec) -> CogSlot {
        let (cog, commands) = self.machine.admit(spec).expect("the cog is admitted");
        self.commands.extend(commands);
        cog
    }

    /// Carry out every commit held back, as the store's next flush would.
    pub fn commit(&mut self) {
        for (cog_id, position) in std::mem::take(&mut self.deferred) {
            self.durable_to(cog_id, position);
        }
    }

    fn durable_to(&mut self, cog_id: CogId, position: Position) {
        if let Some(upto) = self.world.store.commit(&cog_id) {
            if upto >= position {
                self.events.push_back(Event::Durable { cog_id, upto });
            }
        }
    }

    /// Revoke the capability behind `handle` in `cog`'s table.
    pub fn revoke(&mut self, cog: CogSlot, handle: Handle) {
        self.now += 1;
        let commands = self.machine.on(Now(self.now), Event::Revoked { cog, handle });
        self.commands.extend(commands);
    }

    /// End `cog` from outside, saying `why`.
    pub fn end(&mut self, cog: CogSlot, why: &str) {
        self.now += 1;
        let commands = self.machine.on(Now(self.now), Event::End { cog, why: why.to_string() });
        self.commands.extend(commands);
    }

    /// Interrupt what `cog` is running, from outside, saying `why`, aimed
    /// past the row `heard`.
    pub fn interrupt(&mut self, cog: CogSlot, why: &str, heard: Option<Position>) {
        self.now += 1;
        let commands = self.machine.on(Now(self.now), Event::Interrupt { cog, why: why.to_string(), heard });
        self.commands.extend(commands);
    }

    /// Give the serving cog `cog_id` the input `arg` under the caller's
    /// `id`, from outside the machine, as the caller declares it: a read's
    /// outcome waits only for the state it read.
    pub fn input(&mut self, cog_id: &CogId, id: &str, arg: Datum, class: crate::machine::InputClass) {
        self.input_of_family(cog_id, id, arg, class, &[]);
    }

    /// Withdraw the answers under `ids` from whichever of `cogs` heard each.
    pub fn withdraw_answers(&mut self, cogs: &[CogId], ids: &[String]) -> Result<(), crate::answers_withdrawn::WithdrawRefused> {
        self.now += 1;
        Ok(self.commands.extend(self.machine.withdraw_answers(Now(self.now), cogs, ids)?))
    }

    /// [`Sim::input`], for a sealed call: its request is sealed under the
    /// call's key first, and a request the keys refuse to seal is refused
    /// by name, never heard.
    pub fn sealed_input(&mut self, cog_id: &CogId, id: &str, arg: Datum, class: crate::machine::InputClass) {
        // A call the machine already heard or withdrew is never sealed again.
        if self.machine.knows_call(id) {
            return self.input(cog_id, id, arg, class);
        }
        self.now += 1;
        let request = crate::request_of(id, arg.clone());
        match self.world.keys.seal(cog_id, id, crate::sealed::arrival_to_seal(&request)) {
            Ok(chunks) => {
                let sealed = crate::row::Sealed { call: id.to_string(), chunks };
                let commands = self.machine.sealed_input_of_family(Now(self.now), cog_id, id, arg, sealed, class, &[]);
                self.commands.extend(commands);
            }
            Err(refused) => {
                self.world.unsealed.insert(id.to_string(), refused);
            }
        }
    }

    /// [`Sim::input`], `cog_id` standing for the cogs of `family`.
    pub fn input_of_family(&mut self, cog_id: &CogId, id: &str, arg: Datum, class: crate::machine::InputClass, family: &[CogId]) {
        self.now += 1;
        let commands = self.machine.input_of_family(Now(self.now), cog_id, id, arg, class, family);
        self.commands.extend(commands);
    }

    /// Evolve `cog` to `program` at its receive.
    pub fn evolve(&mut self, cog: CogSlot, program: &str) -> Result<(), crate::EvolveRefused> {
        let commands = self.machine.evolve(cog, program)?;
        self.commands.extend(commands);
        Ok(())
    }

    pub fn open(&mut self, cog_id: CogId, budget: Budget) -> CogSlot {
        let (cog, commands) = self.machine.open(cog_id, self.adapter.caps().name, budget).expect("the cog opens");
        self.commands.extend(commands);
        cog
    }

    /// Carry out one command, else deliver one event; `false` when idle.
    pub fn step(&mut self) -> bool {
        self.carry().is_some()
    }

    /// Carry out one command, else deliver one event, and say which, with
    /// what followed from it; `None` when idle.
    pub fn carry(&mut self) -> Option<Carried> {
        if let Some(command) = self.commands.pop_front() {
            self.carried += 1;
            let before = self.events.len();
            self.carry_out(command.clone());
            let posted = self.events.iter().skip(before).cloned().collect();
            return Some(Carried::Command { command, posted });
        }
        if self.events.is_empty() {
            self.idle();
        }
        if self.events.is_empty() {
            return None;
        }
        let at = match &mut self.deliver {
            Deliver::InOrder => 0,
            Deliver::Shuffled(seed) => {
                *seed ^= *seed << 13;
                *seed ^= *seed >> 7;
                *seed ^= *seed << 17;
                (*seed % self.events.len() as u64) as usize
            }
        };
        let event = self.events.remove(at)?;
        self.now += 1;
        let commanded = self.machine.on(Now(self.now), event.clone());
        self.commands.extend(commanded.iter().cloned());
        Some(Carried::Event { event, commanded })
    }

    /// Nothing is left to carry out: each handler gives back what it held
    /// for something that will now not come. Not while commits are held
    /// back, since a watermark still to come can release more.
    fn idle(&mut self) {
        if !self.deferred.is_empty() {
            return;
        }
        let given: Vec<Given> = self.world.handlers.values_mut().flat_map(|handler| handler.idle()).collect();
        for given in given {
            let binding = given.binding.clone();
            if let Some(binding) = binding {
                self.post(given, &binding);
            }
        }
    }

    /// A handler's outcome as the machine's `Answered`, under the binding
    /// it names, else `binding`, with the admission the world admitted
    /// last when a newer one was. An attempt a first-of's member declined
    /// goes to the next member instead, and a result a later member gave
    /// records what each member before it declined with.
    fn post(&mut self, given: Given, binding: &Binding) {
        let Some(cog) = self.machine.cog_of(&given.effect.cog_id) else { return };
        let mut recorded = given.recorded;
        if let Some(offer) = self.offered.get_mut(&(given.effect.cog_id.clone(), given.attempt)) {
            if let Some(next) = offer.first_of.after(offer.member).filter(|_| given.declined).cloned() {
                offer.member += 1;
                offer.declined.push(recorded.unwrap_or(Datum::Null));
                let (tag, arg) = (offer.tag.clone(), offer.arg.clone());
                return self.perform_on(cog, given.effect, given.attempt, next, tag, arg);
            }
            if !offer.declined.is_empty() {
                recorded = Some(first_of::handed_on(&offer.declined, recorded));
            }
        }
        let binding = given.binding.unwrap_or_else(|| binding.clone());
        let admission = self.world.admitted.clone().unwrap_or(binding.admission);
        let binding = Binding { admission, ..binding };
        self.events.push_back(Event::Answered {
            cog, attempt: given.attempt, outcome: given.outcome, binding: Some(binding), recorded, typed: None,
        });
    }

    /// Step until idle, or until `carried` commands have been carried out.
    pub fn run(&mut self, until: Option<usize>) {
        while until.is_none_or(|until| self.carried < until) && self.step() {}
    }

    /// Crash: everything but the world is gone.
    pub fn crash(self, crash: Crash) -> World {
        let mut world = self.world;
        if crash == Crash::Machine { world.store.lose_the_uncommitted(); }
        world
    }

    fn carry_out(&mut self, command: Command) {
        match command {
            Command::Read { cog, cog_id, checkpoint } => {
                let kept = self.world.kept.get(&cog_id).filter(|_| checkpoint).cloned();
                let from = kept.as_ref().map_or(0, |kept| kept.at.saturating_sub(1));
                let rows: Vec<_> = self.world.store.read(&cog_id).into_iter().filter(|row| row.position >= from).collect();
                self.folded += rows.len();
                self.events.push_back(Event::Read { cog, rows, checkpoint: kept });
            }
            Command::Snapshot { cog, at } => {
                let bytes = self.instances.get(&cog).and_then(Instance::snapshot);
                self.events.push_back(Event::Snapshotted { cog, at, bytes });
            }
            Command::Keep { cog_id, checkpoint } => {
                self.world.kept.insert(cog_id, checkpoint);
            }
            Command::Close { cog, program, input, installs, .. } => {
                let closure = match self.programs.get(&program) {
                    Some(found) => self.adapter.close(&program, found, &input, &installs),
                    None => Err(Fault(format!("no program {program}"))),
                };
                self.events.push_back(Event::Closed { cog, closure });
            }
            Command::Restore { cog, program, table, snapshot, .. } => match self.programs.get(&program) {
                Some(found) => match self.adapter.restore(found, &table, &snapshot) {
                    Ok(instance) => {
                        self.restored += 1;
                        self.instances.insert(cog, instance);
                    }
                    Err(fault) => self.events.push_back(Event::Failed { cog, why: fault.0 }),
                },
                None => self.events.push_back(Event::Failed { cog, why: format!("no program {program}") }),
            },
            Command::Append { cog_id, position, row, seal } => {
                // A sealed call's row is written sealed, or not at all.
                let failed = match seal.as_deref().map(|call| self.world.keys.seal_row(&cog_id, call, position, &row)) {
                    Some(Err(refused)) => Some(format!("a sealed call's row was not written: {refused}")),
                    Some(Ok(sealed)) => self.world.store.append(&cog_id, position, &sealed).err().map(|stale| format!("{stale:?}")),
                    None => self.world.store.append(&cog_id, position, &row).err().map(|stale| format!("{stale:?}")),
                };
                match failed {
                    None => self.tell_refused(&cog_id, &row),
                    Some(why) => {
                        if let Some(cog) = self.machine.cog_of(&cog_id) {
                            self.events.push_back(Event::Failed { cog, why });
                        }
                    }
                }
            }
            Command::Open { cog, cog_id, rows } => {
                self.opened += rows.len();
                let opened = rows.iter().map(|(at, row)| (*at, self.world.keys.open_row(&cog_id, *at, row))).collect();
                self.events.push_back(Event::Opened { cog, opened });
            }
            Command::Destroy { cog_id, after, calls } => {
                let durable = self.world.store.durable(&cog_id) as u64 > after;
                self.world.keys.destroy(&cog_id, &calls, durable);
            }
            Command::WaitDurable { cog_id, position } if self.defer_commits => self.deferred.push((cog_id, position)),
            Command::WaitDurable { cog_id, position } => self.durable_to(cog_id, position),
            Command::Start { cog, program, input, table, next, .. } => match self.programs.get(&program) {
                Some(found) => match self.adapter.start(found, &input, &table, next) {
                    Ok(instance) => {
                        self.instances.insert(cog, instance);
                    }
                    Err(fault) => self.events.push_back(Event::Failed { cog, why: fault.0 }),
                },
                None => self.events.push_back(Event::Failed { cog, why: format!("no program {program}") }),
            },
            Command::Run { cog, resume, slice, armed } => {
                if let Some(instance) = self.instances.get_mut(&cog) {
                    if let Some((reduce, why)) = armed {
                        instance.arm(reduce, why);
                    }
                    let step = instance.run(resume, &slice);
                    self.events.push_back(Event::Stepped { cog, step });
                }
            }
            Command::Perform { cog, effect, attempt, handler: HandlerRef::Edge(binding), tag, arg, again } => {
                match (again, self.world.combinators.get(&binding.artifact).cloned()) {
                    (Some(reference), _) => self.reread_on(cog, effect, attempt, binding, tag, reference),
                    (None, Some(first_of)) => self.offer(cog, effect, attempt, first_of, tag, arg),
                    (None, None) => self.perform_on(cog, effect, attempt, binding, tag, arg),
                }
            }
            Command::Probe { cog, effect, attempt, handler: HandlerRef::Edge(binding), tag, arg } => {
                let members = match self.world.combinators.get(&binding.artifact) {
                    Some(first_of) => first_of.members.clone(),
                    None => vec![binding],
                };
                self.probe_members(cog, effect, attempt, members, tag, arg);
            }
            Command::Perform { cog, effect, attempt, handler: HandlerRef::Machine(handler), arg, .. } =>
                self.machine_perform(cog, effect, attempt, handler, arg),
            Command::Probe { cog, effect, attempt, handler: HandlerRef::Machine(handler), .. } => {
                let sent = self.world.outbox.iter().find(|emitted| emitted.effect == effect);
                let probed = match (handler, sent) {
                    (MachineHandler::Egress { .. }, Some(_)) => Probed::Happened(EffectResult::of(Datum::Null)),
                    (MachineHandler::Egress { .. }, None) => Probed::NotHappened("nothing was sent".into()),
                    _ => Probed::Unknowable,
                };
                self.events.push_back(Event::Probed { cog, attempt, probed });
            }
            Command::Acknowledge { channel, id, .. } => {
                if let Some(waiting) = self.world.inbox.get_mut(&channel) {
                    waiting.retain(|(held, _)| *held != id);
                }
            }
            Command::Cancel { attempt, .. } => self.world.cancelled.push(attempt),
            Command::Report { id, outcome, .. } => { self.world.outcomes.insert(id, outcome); }
            Command::ReadReply { cog, cog_id, at } => {
                self.replies_read += 1;
                let row = self.world.store.read(&cog_id).into_iter().find(|recorded| recorded.position == at)
                    .filter(|_| !self.world.reply_rows_lost)
                    .map(|recorded| recorded.row).ok_or(crate::machine::RowUnread::Missing)
                    .and_then(|row| match row.sealed {
                        Some(_) => self.world.keys.open_row(&cog_id, at, &row)
                            .and_then(|content| row.opened_with(&content).map_err(|_| crate::machine::Unopened::Forged))
                            .map_err(crate::machine::RowUnread::Sealed),
                        None => Ok(row),
                    });
                self.events.push_back(Event::ReplyRead { cog, at, row });
            }
            Command::Unreadable { id, why, .. } => { self.world.unreadable.insert(id, why); }
            Command::Withdrawn { id, .. } => { self.world.withdrawn.insert(id); }
            Command::Misdirected { cog_id, id, heard_by } => { self.world.misdirected.insert(id, (cog_id, heard_by)); }
            Command::Notice { notice, .. } => self.world.notices.push(notice),
            Command::Release { cog, .. } => { self.instances.remove(&cog); }
        }
    }
}
```

<a name="chunk-sim-terminal"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-terminal`</sub>

```rust {#sim-terminal}
impl<A: Adapter> Sim<A> {
    /// A refusal the machine wrote before any handler, of an effect on an
    /// edge: told to that edge's handler, or to each member of a first-of,
    /// so a tape counts the step it matches as refused rather than waiting
    /// for it.
    fn tell_refused(&mut self, cog_id: &CogId, row: &Row) {
        let Body::EffResult(result) = &row.body else { return };
        let (AttemptResult::Refused(refused), None) = (&result.outcome, &result.binding) else { return };
        let Some(cog) = self.machine.cog_of(cog_id) else { return };
        let issued = self.world.store.read_from(cog_id, result.answers as usize).into_iter().next();
        let Some(Body::Eff(eff)) = issued.map(|recorded| recorded.row.body) else { return };
        let handler = eff.handle.and_then(|handle| self.machine.installed(cog, handle)).map(|install| install.handler.clone());
        let Some(HandlerRef::Edge(binding)) = handler else { return };
        let members = match self.world.combinators.get(&binding.artifact) {
            Some(first_of) => first_of.members.clone(),
            None => vec![binding],
        };
        let effect = EffectName { cog_id: cog_id.clone(), first: result.answers };
        for member in members {
            let Some(handler) = self.world.handlers.get_mut(&member.artifact) else { continue };
            for given in handler.refused(&effect, &eff.tag, &eff.arg, refused) {
                self.post(given, &member);
            }
        }
    }
}

/// The terminal `cog_id`'s journal ends with, if it has one.
pub fn terminal(store: &Store, cog_id: &CogId) -> Option<Ended> {
    match store.read(cog_id).pop().map(|recorded| recorded.row.body) {
        Some(Body::Terminal(ended)) => Some(ended),
        _ => None,
    }
}
```

## A first-of in the simulated world

The world resolves a first-of's binding to its members
(`x0k:implementation/platform/runtime-first-of`). An attempt under one is
offered to the first member, and the world remembers what it carries; a
member that declines it hands it to the next, which performs it as it would
any attempt on its own binding, a hand holding it where the world has no
handler for that member. A world-changing member is held to the same gate
as on its own: an attempt reaching it before its row is durable is noted.
A probe asks the members in order and stops at the first that saw the
effect happen; a member with no handler holds the probe for a hand.

<a name="chunk-sim-first-of"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-first-of`</sub>

```rust {#sim-first-of}
/// An attempt performed under a first-of: the combinator, the member it
/// has reached, what it carries, and what each member that declined it
/// recorded.
#[derive(Clone, Debug)]
struct Offer {
    first_of: FirstOf,
    member: usize,
    tag: Tag,
    arg: Datum,
    declined: Vec<Datum>,
}

impl<A: Adapter> Sim<A> {
    /// Offer the attempt to `first_of`'s first member.
    fn offer(&mut self, cog: CogSlot, effect: EffectName, attempt: Position, first_of: FirstOf, tag: Tag, arg: Datum) {
        let first = first_of.members.first().cloned().unwrap_or_else(|| first_of.binding());
        let offer = Offer { first_of, member: 0, tag: tag.clone(), arg: arg.clone(), declined: Vec::new() };
        self.offered.insert((effect.cog_id.clone(), attempt), offer);
        self.perform_on(cog, effect, attempt, first, tag, arg);
    }

    /// Perform the attempt under `binding`: its handler gives back what is
    /// now ready, or a hand holds it.
    /// Read `reference` again through the handler bound as `binding`: what it
    /// reads is the attempt's outcome, and nothing is performed.
    fn reread_on(&mut self, cog: CogSlot, effect: EffectName, attempt: Position, binding: Binding, tag: Tag, reference: Datum) {
        self.read_again += 1;
        let outcome = match self.world.handlers.get_mut(&binding.artifact) {
            Some(handler) => handler.reread(&effect, &tag, &reference),
            None => AttemptResult::Failed(EdgeFailure::NotPerformed(format!("no handler is bound for {}", binding.artifact))),
        };
        self.events.push_back(Event::Answered { cog, attempt, outcome, binding: Some(binding), recorded: None, typed: None });
    }

    fn perform_on(&mut self, cog: CogSlot, effect: EffectName, attempt: Position, binding: Binding, tag: Tag, arg: Datum) {
        if self.world.world_changing.contains(&binding.artifact)
            && self.world.store.durable(&effect.cog_id) as u64 <= attempt {
            self.world.below_watermark.push(effect.clone());
        }
        let Some(handler) = self.world.handlers.get_mut(&binding.artifact) else {
            return self.held.push(Held { cog, effect, attempt, binding, tag, arg, probe: false });
        };
        for given in handler.give(&effect, attempt, &tag, &arg) {
            self.post(given, &binding);
        }
    }

    /// Probe the attempt with each member in turn, stopping at the first
    /// that saw it happen; a member with no handler holds the probe for a
    /// hand.
    fn probe_members(&mut self, cog: CogSlot, effect: EffectName, attempt: Position, members: Vec<Binding>, tag: Tag,
        arg: Datum) {
        let mut findings = Vec::new();
        for member in members {
            let Some(handler) = self.world.handlers.get_mut(&member.artifact) else {
                return self.held.push(Held { cog, effect, attempt, binding: member, tag, arg, probe: true });
            };
            let found = handler.probe(&effect);
            let happened = matches!(found, Probed::Happened(_) | Probed::Continued { .. });
            findings.push(found);
            if happened {
                break;
            }
        }
        let probed = first_of::probed(findings);
        self.events.push_back(Event::Probed { cog, attempt, probed });
    }
}
```

## Driving by hand

A figure, or a test standing in for a person, plays parts of the world
itself. An attempt on an edge the world holds no handler for is held, not
dropped: it waits until a hand gives its outcome, which reaches the
machine as any handler's would. A probe of such an attempt is held the
same way, until a hand says what the world shows: it happened, with its
result, or it did not. A receive with nothing to deliver listens,
and a message sent later goes to it. Both are the process's: a crash drops
what was held and what listened, and recovery performs them again, as it
would for any handler that was mid-attempt when the process died.

<a name="chunk-sim-hand"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-hand`</sub>

```rust {#sim-hand}
/// An attempt on an edge the world holds no handler for, waiting for a
/// hand to give its outcome; or, with `probe`, to say whether it happened.
#[derive(Clone, Debug, PartialEq)]
pub struct Held {
    pub cog: CogSlot,
    pub effect: EffectName,
    pub attempt: Position,
    pub binding: Binding,
    pub tag: Tag,
    pub arg: Datum,
    pub probe: bool,
}

impl<A: Adapter> Sim<A> {
    /// The attempts waiting for a hand, in the order they were performed.
    pub fn held(&self) -> &[Held] {
        &self.held
    }

    /// Give the held attempt at `attempt` of `cog` its outcome, as its
    /// handler would have; `false` when nothing holds it.
    pub fn by_hand(&mut self, cog: CogSlot, attempt: Position, outcome: AttemptResult) -> bool {
        self.by_hand_typed(cog, attempt, outcome, None)
    }

    /// `by_hand`, for an answer written from the type `typed` spells.
    pub fn by_hand_typed(&mut self, cog: CogSlot, attempt: Position, outcome: AttemptResult, typed: Option<Datum>) -> bool {
        let Some(at) = self.held.iter().position(|held| held.cog == cog && held.attempt == attempt && !held.probe) else {
            return false;
        };
        let held = self.held.remove(at);
        let recorded = self.offered.get(&(held.effect.cog_id.clone(), attempt))
            .filter(|offer| !offer.declined.is_empty()).map(|offer| first_of::handed_on(&offer.declined, None));
        let admission = self.world.admitted.clone().unwrap_or(held.binding.admission.clone());
        let binding = Binding { admission, ..held.binding };
        self.events.push_back(Event::Answered { cog, attempt, outcome, binding: Some(binding), recorded, typed });
        true
    }

    /// Say what the world shows of the attempt at `attempt` of `cog`, whose
    /// probe a hand holds, as its handler's probe would have; `false` when
    /// no probe of it is held.
    pub fn probed_by_hand(&mut self, cog: CogSlot, attempt: Position, probed: Probed) -> bool {
        let Some(at) = self.held.iter().position(|held| held.cog == cog && held.attempt == attempt && held.probe) else {
            return false;
        };
        self.held.remove(at);
        self.events.push_back(Event::Probed { cog, attempt, probed });
        true
    }

    /// Send `value` on `channel` under the sender's `id`. The sender keeps
    /// it until it is acknowledged; a receive listening on the channel
    /// gets it now, else the next receive does.
    pub fn send(&mut self, channel: &str, id: &str, value: Datum) {
        self.world.inbox.entry(channel.to_string()).or_default().push((id.to_string(), value.clone()));
        if let Some(at) = self.listening.iter().position(|(_, _, listening)| listening == channel) {
            let (cog, attempt, _) = self.listening.remove(at);
            self.deliver_to(cog, attempt, id.to_string(), value);
        }
    }

    fn deliver_to(&mut self, cog: CogSlot, attempt: Position, id: String, value: Datum) {
        self.delivered.insert(id.clone());
        *self.world.deliveries.entry(id.clone()).or_default() += 1;
        self.events.push_back(Event::Arrived { cog, attempt, id, value });
    }
}
```

## Script programs

The machine's own suite needs a program but no evaluator. A script program
is a Rust function from what it has heard, in order, to what it does next,
which is exactly what a deterministic program is: run again over the same
answers, it performs the same effects. It calls, issues without waiting,
waits on several, withdraws, checks and computes; every step adds one
entry to what it heard, so the number of entries is where it stands. Each
step is one `script.steps` unit, so slices and totals cut a script where
they would cut an evaluator. A script hears its input first, when it has
one. A script's snapshot is what it has heard,
its next ticket and whether it stopped at a call: everything it is.

<a name="chunk-sim-script"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-script`</sub>

```rust {#sim-script}
/// A program as a Rust function of what it has heard, in order: what it
/// does next. Every step adds one entry to what it heard, so the count of
/// entries is where the program stands. The machine's own suite runs on it,
/// with no evaluator.
pub type ScriptFn = fn(&[Datum]) -> ScriptStep;

pub enum ScriptStep {
    /// Issue `op` of the interface installed under `interface`, and wait on
    /// it alone: hears its value.
    Call { interface: &'static str, op: &'static str, arg: Datum },
    /// Issue without stopping: hears the ticket.
    Issue { interface: &'static str, op: &'static str, arg: Datum },
    /// Issue on a handle by number, whatever the table holds: hears the
    /// ticket.
    IssueOn { handle: u32, op: &'static str, arg: Datum },
    /// Issue on a handle by number and wait on it alone: hears its value.
    CallOn { handle: u32, op: &'static str, arg: Datum },
    /// Wait on these tickets: hears `[ticket, value]`.
    Wait(Vec<u32>),
    /// Withdraw a ticket without stopping: hears null.
    Withdraw(u32),
    /// Check these tickets without waiting: hears the ready ones.
    Check(Vec<u32>),
    /// Compute for one step and go on: hears null.
    Work,
    Finish(Datum),
}

/// The unit a script cog's slices count: one per step of its program.
pub const SCRIPT_STEPS: &str = "script.steps";

/// The adapter for script programs.
pub struct Script;

pub struct ScriptInstance {
    program: ScriptFn,
    heard: Vec<Datum>,
    handles: BTreeMap<String, Handle>,
    next: Ticket,
    /// Whether the stop it is resumed from was a call, which hears the
    /// value alone.
    calling: bool,
}

impl Adapter for Script {
    type Program = ScriptFn;
    type Instance = ScriptInstance;

    fn caps(&self) -> AdapterCaps {
        AdapterCaps { name: "script", units: &[SCRIPT_STEPS], contains_crashes: true, snapshots: true }
    }

    /// A script is a native function with no identity of its own, so it is
    /// described by the name it was admitted under, its input and its
    /// bindings, and the BLAKE3 of that description's canonical bytes
    /// stands for its pin. Only the simulator's test programs are pinned
    /// this way.
    fn close(&mut self, named: &str, _: &ScriptFn, input: &Datum, installs: &[Install]) -> Result<ClosurePin, Fault> {
        let description = Datum::Map(BTreeMap::from([
            ("script".to_string(), Datum::Text(named.to_string())),
            ("input".to_string(), input.clone()),
            ("bindings".to_string(), Datum::List(installs.iter().map(Install::binding).collect())),
        ]));
        Ok(ClosurePin(format!("b3:{}", blake3::hash(&description.to_cbor()).to_hex())))
    }

    /// A script hears its input first, when it has one.
    fn start(&mut self, program: &ScriptFn, input: &Datum, table: &Table, next: Ticket) -> Result<ScriptInstance, Fault> {
        let handles = table.view().map(|(handle, install)| (install.name.clone(), handle)).collect();
        let heard = if *input == Datum::Null { Vec::new() } else { vec![input.clone()] };
        Ok(ScriptInstance { program: *program, heard, handles, next, calling: false })
    }

    /// A script's snapshot is what it has heard, its next ticket, and
    /// whether it stopped at a call.
    fn restore(&mut self, program: &ScriptFn, table: &Table, snapshot: &[u8]) -> Result<ScriptInstance, Fault> {
        let unreadable = |why: &str| Fault(format!("a script snapshot {why}"));
        let datum = Datum::from_cbor(snapshot).map_err(|malformed| unreadable(&format!("{malformed:?}")))?;
        let Datum::List(fields) = datum else { return Err(unreadable("is not a list")) };
        let [Datum::List(heard), Datum::Integer(next), Datum::Bool(calling)] = fields.as_slice() else {
            return Err(unreadable("is not [heard, next, calling]"));
        };
        let next = next.to_u64().and_then(|next| u32::try_from(next).ok()).ok_or_else(|| unreadable("has no ticket"))?;
        let mut instance = self.start(program, &Datum::Null, table, Ticket(next))?;
        instance.heard = heard.clone();
        instance.calling = *calling;
        Ok(instance)
    }
}

fn ticket_datum(ticket: Ticket) -> Datum {
    Datum::Integer(u64::from(ticket.0).into())
}

impl ScriptInstance {
    fn issue(&mut self, interface: &str, op: &str, arg: Datum) -> Result<Op, Fault> {
        let handle = self.handles.get(interface).copied()
            .ok_or_else(|| Fault(format!("nothing is installed for {interface}")))?;
        let ticket = self.next;
        self.next = Ticket(ticket.0 + 1);
        Ok(Op::Issue { ticket, handle, op: OpName(op.to_string()), arg })
    }
}

impl Instance for ScriptInstance {
    /// Each time the program is asked what it does next is one step; a run
    /// stops `Exhausted` when its slice has none left.
    fn run(&mut self, resume: Resume, slice: &Units) -> Step {
        let allowance = slice.0.get(SCRIPT_STEPS).copied().unwrap_or(u64::MAX);
        let mut steps = 0;
        let mut ops = Vec::new();
        let then = match resume {
            Resume::Heard { result: Err(failure), .. } if self.calling => Some(Then::Faulted(Fault(format!("{failure:?}")))),
            Resume::Heard { ticket, result: Err(failure) } => {
                self.heard.push(Datum::List(vec![ticket_datum(ticket), Datum::Text(format!("{failure:?}"))]));
                None
            }
            Resume::Refused(why) => Some(Then::Faulted(Fault(format!("{why:?}")))),
            Resume::Heard { ticket, result: Ok(result) } => {
                self.heard.push(if self.calling { result.value } else { Datum::List(vec![ticket_datum(ticket), result.value]) });
                None
            }
            Resume::Ready { tickets } => {
                self.heard.push(Datum::List(tickets.into_iter().map(ticket_datum).collect()));
                None
            }
            // A script hears an interrupt as a program hears the answer of
            // a reduction it held apart: one more value, and it goes on.
            Resume::Interrupted { why } => {
                self.heard.push(Datum::List(vec![Datum::Text("interrupted".into()), Datum::Text(why)]));
                None
            }
            Resume::Begin | Resume::Continue => None,
        };
        let then = then.unwrap_or_else(|| loop {
            if steps >= allowance {
                break Then::Exhausted;
            }
            steps += 1;
            self.calling = false;
            match (self.program)(&self.heard) {
                ScriptStep::Finish(value) => break Then::Finished(value),
                ScriptStep::Call { interface, op, arg } => match self.issue(interface, op, arg) {
                    Ok(issue @ Op::Issue { ticket, .. }) => {
                        ops.push(issue);
                        self.calling = true;
                        break Then::Wait { on: vec![ticket] };
                    }
                    Ok(_) => unreachable!("an issue"),
                    Err(fault) => break Then::Faulted(fault),
                },
                ScriptStep::Issue { interface, op, arg } => match self.issue(interface, op, arg) {
                    Ok(issue @ Op::Issue { ticket, .. }) => {
                        ops.push(issue);
                        self.heard.push(ticket_datum(ticket));
                    }
                    Ok(_) => unreachable!("an issue"),
                    Err(fault) => break Then::Faulted(fault),
                },
                ScriptStep::CallOn { handle, op, arg } => {
                    let ticket = self.next;
                    self.next = Ticket(ticket.0 + 1);
                    ops.push(Op::Issue { ticket, handle: Handle(handle), op: OpName(op.to_string()), arg });
                    self.calling = true;
                    break Then::Wait { on: vec![ticket] };
                }
                ScriptStep::IssueOn { handle, op, arg } => {
                    let ticket = self.next;
                    self.next = Ticket(ticket.0 + 1);
                    ops.push(Op::Issue { ticket, handle: Handle(handle), op: OpName(op.to_string()), arg });
                    self.heard.push(ticket_datum(ticket));
                }
                ScriptStep::Withdraw(ticket) => {
                    ops.push(Op::Withdraw { ticket: Ticket(ticket) });
                    self.heard.push(Datum::Null);
                }
                ScriptStep::Wait(on) => break Then::Wait { on: on.into_iter().map(Ticket).collect() },
                ScriptStep::Check(on) => break Then::Check { on: on.into_iter().map(Ticket).collect() },
                ScriptStep::Work => self.heard.push(Datum::Null),
            }
        });
        Step { ops, then, spent: Units([(SCRIPT_STEPS.to_string(), steps)].into_iter().collect()), reduce: None }
    }

    fn snapshot(&self) -> Option<Vec<u8>> {
        let next = Datum::Integer(u64::from(self.next.0).into());
        Some(Datum::List(vec![Datum::List(self.heard.clone()), next, Datum::Bool(self.calling)]).to_cbor())
    }
}
```

<a name="chunk-sim-status"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-status`</sub>

```rust {#sim-status}
/// Where a cog stands, for a suite's assertions.
pub fn status_of<A: Adapter>(sim: &Sim<A>, cog: CogSlot) -> Option<Status> {
    sim.machine.status(cog).cloned()
}
```

## The fixture and the sweep

The suite's cog counts through a counter, consequential and world-changing,
with a probe or without, and reads a clock, an observation. The sweep runs
it once uncrashed for its terminal, then, for every command boundary of
that run and both kinds of crash, runs it to the boundary, crashes,
and resumes it on a fresh machine. A crash that fell before the `admit` row
reached the store admits the execution again, as its launcher would, and
names the same execution, because a root's id is its admission's hash.

The simulated world carries out the machine-installed handlers: a receive
delivers the first message this process has not delivered, so a new
process delivers every unacknowledged message again, as a sender resends,
and with none it listens until one is sent;
a wake arrives at once at the time it names; a journal read reads the
store; a load answers with the seed the world holds under the pin; egress
sends, noting how much of its journal was durable.

<a name="chunk-sim-machine-handlers"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-machine-handlers`</sub>

```rust {#sim-machine-handlers}
impl<A: Adapter> Sim<A> {
    /// The machine-installed handlers the simulated world carries out: a
    /// receive delivers the first message this process has not delivered,
    /// or listens until one is sent, a wake arrives at once at the time it names, a journal read reads
    /// the store, and egress sends.
    fn machine_perform(&mut self, cog: CogSlot, effect: EffectName, attempt: Position, handler: MachineHandler, arg: Datum) {
        match handler {
            MachineHandler::Ingress { channel } => {
                let next = self.world.inbox.get(&channel).into_iter().flatten()
                    .find(|(id, _)| !self.delivered.contains(id)).cloned();
                match next {
                    Some((id, value)) => self.deliver_to(cog, attempt, id, value),
                    None => self.listening.push((cog, attempt, channel)),
                }
            }
            MachineHandler::Wake => {
                let at = match &arg {
                    Datum::Integer(at) => at.to_u64().unwrap_or(0),
                    _ => 0,
                };
                let id = format!("wake:{}:{attempt}", effect.cog_id);
                let value = Datum::Integer(at.max(self.now).into());
                self.events.push_back(Event::Arrived { cog, attempt, id, value });
            }
            MachineHandler::JournalRead => {
                let Datum::Text(cog_id) = &arg else { return };
                self.world.journal_reads += 1;
                let rows = self.world.store.read(&CogId::new(cog_id.clone())).into_iter()
                    .map(|recorded| recorded.row.to_datum()).collect();
                let outcome = AttemptResult::Returned(Datum::List(rows));
                self.events.push_back(Event::Answered { cog, attempt, outcome, binding: None, recorded: None, typed: None });
            }
            MachineHandler::Egress { channel } => {
                let durable = self.world.store.durable(&effect.cog_id);
                if durable as u64 <= attempt {
                    self.world.below_watermark.push(effect.clone());
                }
                self.world.outbox.push(Emitted { channel, effect, attempt, value: arg, durable });
                let outcome = AttemptResult::Returned(Datum::Null);
                self.events.push_back(Event::Answered { cog, attempt, outcome, binding: None, recorded: None, typed: None });
            }
            MachineHandler::Load => {
                let held = match &arg {
                    Datum::Reference(Reference::Value { identity, .. }) => self.world.pins.get(identity).cloned(),
                    _ => None,
                };
                let outcome = match held {
                    Some(seed) => AttemptResult::Returned(Datum::Bytes(seed)),
                    None => AttemptResult::Failed(EdgeFailure::NotPerformed(format!("no seed is held for {arg:?}"))),
                };
                self.events.push_back(Event::Answered { cog, attempt, outcome, binding: None, recorded: None, typed: None });
            }
            MachineHandler::Clock | MachineHandler::Spawn | MachineHandler::Cog { .. } | MachineHandler::Serve => {}
        }
    }
}
```

<a name="chunk-sim-world-checks"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-world-checks`</sub>

```rust {#sim-world-checks}
impl World {
    /// The effects `artifact`'s handler performed more than once.
    pub fn performed_twice(&self, artifact: &str) -> Vec<EffectName> {
        self.handlers.get(artifact).map_or(Vec::new(), |handler| {
            handler.performs().into_iter().filter(|(_, times)| *times > 1).map(|(effect, _)| effect).collect()
        })
    }

    /// Every perform `artifact`'s handler has carried out.
    pub fn performs(&self, artifact: &str) -> u32 {
        self.handlers.get(artifact).map_or(0, |handler| handler.performs().values().sum())
    }
}
```

<a name="chunk-sim-fixtures"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-fixtures`</sub>

```rust {#sim-fixtures}
/// The counter's install: `Counter.next`, consequential and world-changing,
/// withdrawn best effort, with a probe or without.
pub fn counter_install(probe: bool) -> Install {
    let declared = Declaration::consequential(EffectCeiling::NonIdempotent, probe).expect("a consequential act")
        .withdrawn_as(Withdrawal::BestEffort);
    edge_install("Counter", "pin:counter", "next", declared, "counter")
}

/// The clock's install: `Clock.now`, a read.
pub fn clock_install() -> Install {
    edge_install("Clock", "pin:clock", "now", Declaration::read(), "clock")
}

fn edge_install(name: &str, pin: &str, op: &str, declared: Declaration, artifact: &str) -> Install {
    Install {
        interface: InterfacePin(pin.to_string()),
        name: name.to_string(),
        ops: [(OpName(op.to_string()), declared)].into_iter().collect(),
        handler: HandlerRef::Edge(Binding { artifact: artifact.into(), interface: pin.into(), admission: "sim".into() }),
        scopes: Default::default(),
        shapes: Default::default(),
    }
}

/// A world holding a counter and a clock.
pub fn counter_and_clock() -> World {
    World::default().handler("counter", Counter::default(), true).handler("clock", Clock::default(), false)
}
```

<a name="chunk-sim-recovered"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-recovered`</sub>

```rust {#sim-recovered}
/// One crash and the run that resumed from it.
pub struct Recovered {
    /// The command boundary the crash fell on.
    pub at: usize,
    pub crash: Crash,
    pub cog: CogSlot,
    pub ended: Option<Ended>,
    pub status: Option<Status>,
    pub world: World,
    /// Instances the resumed run made from snapshots.
    pub restored: usize,
}
```

<a name="chunk-sim-crash-everywhere"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-crash-everywhere`</sub>

```rust {#sim-crash-everywhere}
/// Run `spec` uncrashed for its terminal, then crash a run of it at every
/// command boundary, both ways, and resume each on a fresh machine: the
/// reference terminal and what every resumed run came to. A crash before
/// the `admit` row reached the store admits the execution again, as its
/// launcher would.
pub fn crash_everywhere<A: Adapter>(make: &dyn Fn(World) -> Sim<A>, world: &dyn Fn() -> World, spec: &CogSpec)
    -> (Ended, Vec<Recovered>) {
    let mut reference = make(world());
    let cog = reference.admit(spec.clone());
    reference.run(None);
    let cog_id = reference.machine.cog_id(cog).expect("the reference cog").clone();
    let ended = terminal(&reference.world.store, &cog_id).expect("the reference run ends");
    let mut recovered = Vec::new();
    for at in 0..reference.carried {
        for crash in [Crash::Process, Crash::Machine] {
            let mut first = make(world());
            first.admit(spec.clone());
            first.run(Some(at));
            let mut again = make(first.crash(crash));
            let cog = if again.world.store.read(&cog_id).is_empty() {
                again.admit(spec.clone())
            } else {
                again.open(cog_id.clone(), spec.budget.clone())
            };
            again.run(None);
            recovered.push(Recovered {
                at, crash, cog, ended: terminal(&again.world.store, &cog_id), status: status_of(&again, cog),
                restored: again.restored, world: again.world,
            });
        }
    }
    (ended, recovered)
}
```

<a name="chunk-sim-module"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#sim-module` · assembles [sim-imports](#chunk-sim-imports) · [sim-store](#chunk-sim-store) · [sim-handler](#chunk-sim-handler) · [sim-counter](#chunk-sim-counter) · [sim-clock](#chunk-sim-clock) · [sim-ledger](#chunk-sim-ledger) · [sim-world](#chunk-sim-world) · [sim-deliver](#chunk-sim-deliver) · [sim-crash](#chunk-sim-crash) · [sim-sim](#chunk-sim-sim) · [sim-first-of](#chunk-sim-first-of) · [sim-terminal](#chunk-sim-terminal) · [sim-hand](#chunk-sim-hand) · [sim-script](#chunk-sim-script) · [sim-status](#chunk-sim-status) · [sim-world-checks](#chunk-sim-world-checks) · [sim-fixtures](#chunk-sim-fixtures) · [sim-recovered](#chunk-sim-recovered) · [sim-crash-everywhere](#chunk-sim-crash-everywhere) · [sim-machine-handlers](#chunk-sim-machine-handlers)</sub>

```rust {#sim-module file="src/sim.rs"}
<<sim-imports>>

<<sim-store>>

<<sim-handler>>

<<sim-counter>>

<<sim-clock>>

<<sim-ledger>>

<<sim-world>>

<<sim-deliver>>

<<sim-crash>>

<<sim-sim>>

<<sim-first-of>>

<<sim-terminal>>

<<sim-hand>>

<<sim-script>>

<<sim-status>>

<<sim-world-checks>>

<<sim-fixtures>>

<<sim-recovered>>

<<sim-crash-everywhere>>

<<sim-machine-handlers>>
```

## The suite

The program counts by one, reads the clock, counts by what the first count
answered, and ends with the two counts' sum: 1, then 2, so 3.

<a name="chunk-conf-imports"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-imports`</sub>

```rust {#conf-imports}
//! The machine's conformance suite, on script programs: a cog that counts
//! twice through a counter and reads a clock once recovers from a crash at
//! every command boundary to the same end, performing nothing twice.
use x0k_journal::{ByteRow, Recorded};
use x0k_runtime_contract::{Datum, Probed};

// Under wasm32 the suite's tests run through wasm-bindgen-test.
#[cfg(target_arch = "wasm32")]
use wasm_bindgen_test::wasm_bindgen_test as test;

use crate::budget::{Budget, Units};
use crate::install::MachineHandler;
use crate::machine::{CogSpec, InputClass, Machine, OpenRefused, Status};
use crate::row::{Body, Ended, InputBody, AttemptResult};
use crate::sim::{
    clock_install, counter_and_clock, counter_install, crash_everywhere, terminal, Crash, Deliver, NotTaken, Script,
    ScriptStep, Sim, StaleHead, Store, World, SCRIPT_STEPS,
};
```

<a name="chunk-conf-int"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-int`</sub>

```rust {#conf-int}
fn int(n: u64) -> Datum {
    Datum::Integer(n.into())
}
```

<a name="chunk-conf-counts"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-counts`</sub>

```rust {#conf-counts}
/// Count by one, read the clock, count by what the first count answered,
/// and end with the two counts' sum.
fn counts_twice(heard: &[Datum]) -> ScriptStep {
    let count = |at: usize| match heard.get(at) {
        Some(Datum::Integer(n)) => n.to_u64().unwrap_or(0),
        _ => 0,
    };
    match heard.len() {
        0 => ScriptStep::Call { interface: "Counter", op: "next", arg: int(1) },
        1 => ScriptStep::Call { interface: "Clock", op: "now", arg: Datum::Null },
        2 => ScriptStep::Call { interface: "Counter", op: "next", arg: int(count(0)) },
        _ => ScriptStep::Finish(int(count(0) + count(2))),
    }
}
```

<a name="chunk-conf-otherwise"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-otherwise`</sub>

```rust {#conf-otherwise}
/// The same first step with another argument: a program that is not the
/// one its journal recorded.
fn counts_otherwise(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Call { interface: "Counter", op: "next", arg: int(5) },
        _ => ScriptStep::Finish(Datum::Null),
    }
}
```

<a name="chunk-conf-fixtures"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-fixtures`</sub>

```rust {#conf-fixtures}
fn spec(counter_probe: bool) -> CogSpec {
    CogSpec {
        adapter: "script", program: "counts-twice".into(), interpreter: Datum::Null, input: Datum::Null,
        installs: vec![counter_install(counter_probe), clock_install()], budget: Budget::default(),
        nonce: "alice-1".into(), contained: false, rests_on_input: false,
    }
}

fn sim(world: World) -> Sim<Script> {
    Sim::new(Script, [("counts-twice".to_string(), counts_twice as crate::sim::ScriptFn)].into_iter().collect(), world)
}

/// The rows of every resumed run, read back.
fn bodies(world: &World) -> Vec<Body> {
    let store = &world.store;
    let cog_id = world.store.cog_ids().into_iter().next().expect("one execution");
    store.read(&cog_id).into_iter().map(|recorded| recorded.row.body).collect()
}
```

Straight through, the journal is the admission, three effects with their
answers, and the terminal.

<a name="chunk-conf-finishes"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-finishes`</sub>

```rust {#conf-finishes}
#[test]
fn a_cog_that_asks_finishes_with_its_answers() {
    let mut sim = sim(counter_and_clock());
    let cog = sim.admit(spec(true));
    sim.run(None);
    let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
    assert_eq!(terminal(&sim.world.store, &cog_id), Some(Ended::Value(int(3))));
    assert_eq!(sim.machine.status(cog), Some(&Status::Ended(Ended::Value(int(3)))));
    let kinds: Vec<&str> = sim.world.store.read(&cog_id).iter().map(|recorded| recorded.row.body.kind()).collect();
    assert_eq!(kinds, ["admit", "eff", "eff_result", "eff", "eff_result", "eff", "eff_result", "terminal"]);
    assert!(sim.world.below_watermark.is_empty());
}
```

The admission records the pin of the closed procedure the adapter
computed, and every result row names it. The pin names what runs, not the
admission: the same procedure under another nonce is another cog with the
same pin, while another input or another binding is another procedure. It
is the one the `admit` row recorded after any crash, and it is the same
value on every platform, so the suite pins its bytes.

<a name="chunk-conf-closure"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-closure`</sub>

```rust {#conf-closure}
/// The closed procedure's pin a finished run of `spec` recorded, checking
/// that its `admit` row and every result row name the same one.
fn closure_of(spec: CogSpec) -> crate::ids::ClosurePin {
    let mut sim = sim(counter_and_clock());
    let cog = sim.admit(spec);
    sim.run(None);
    let pin = sim.machine.closure(cog).expect("admitted").clone();
    let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
    for recorded in sim.world.store.read(&cog_id) {
        match recorded.row.body {
            Body::Admit(admit) => assert_eq!(admit.closure.as_ref(), Some(&pin)),
            Body::EffResult(result) => assert_eq!(result.closure, pin, "at {}", recorded.position),
            _ => {}
        }
    }
    pin
}

#[test]
fn a_closed_procedures_pin_names_what_runs_not_the_admission() {
    let pin = closure_of(spec(true));
    assert_eq!(pin.0, "b3:57d7bb444d257415bf4dac88ee9dccdb9a3cbdec3b106a17c7ea70e21ffecc42", "the same on every platform");
    assert_eq!(closure_of(spec(true)), pin, "admitted twice");
    assert_eq!(closure_of(CogSpec { nonce: "bob-1".into(), ..spec(true) }), pin, "another nonce, the same procedure");
    assert_ne!(closure_of(CogSpec { input: int(1), ..spec(true) }), pin, "another input");
    let mut installs = spec(true).installs;
    installs.swap(0, 1);
    assert_ne!(closure_of(CogSpec { installs, ..spec(true) }), pin, "its bindings in another order");
    let bound = |artifact: &str, admission: &str| {
        let mut clock = clock_install();
        clock.handler = crate::install::HandlerRef::Edge(x0k_runtime_contract::Binding {
            artifact: artifact.into(), interface: "pin:clock".into(), admission: admission.into(),
        });
        CogSpec { installs: vec![counter_install(true), clock], ..spec(true) }
    };
    assert_ne!(closure_of(bound("another-clock", "sim")), pin, "another edge bound");
    assert_eq!(closure_of(bound("clock", "another-grant")), pin, "a grant is not an input");
}

#[test]
fn a_crash_at_any_boundary_keeps_the_admitted_pin() {
    let pin = closure_of(spec(true));
    let make = |world: World| sim(world);
    let (_, recovered) = crash_everywhere(&make, &counter_and_clock, &spec(true));
    for run in &recovered {
        let cog_id = run.world.store.cog_ids().into_iter().next().expect("one execution");
        for recorded in run.world.store.read(&cog_id) {
            match recorded.row.body {
                Body::Admit(admit) => assert_eq!(admit.closure.as_ref(), Some(&pin), "{:?}", (run.at, run.crash)),
                Body::EffResult(result) => assert_eq!(result.closure, pin, "{:?}", (run.at, run.crash)),
                _ => {}
            }
        }
    }
}
```

Crashed everywhere, every resumed run ends with 3, the counter performs
each of its two effects exactly once, and nothing world-changing is
performed below its row's watermark. Among the runs, some are settled by
the probe finding the count happened, and some by its finding it did not.

<a name="chunk-conf-everywhere"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-everywhere`</sub>

```rust {#conf-everywhere}
#[test]
fn a_crash_at_every_command_boundary_recovers_to_the_same_terminal() {
    let (reference, recovered) = crash_everywhere(&sim, &counter_and_clock, &spec(true));
    assert_eq!(reference, Ended::Value(int(3)));
    assert!(recovered.len() > 20, "{} crash points", recovered.len());
    for run in &recovered {
        let at = (run.at, run.crash);
        assert_eq!(run.ended.as_ref(), Some(&reference), "{at:?}");
        assert!(run.world.performed_twice("counter").is_empty(), "{at:?}: a counter effect ran twice");
        assert!(run.world.below_watermark.is_empty(), "{at:?}: performed below its eff row's watermark");
        assert_eq!(run.world.performs("counter"), 2, "{at:?}");
    }
    let resumed_by = |wanted: fn(&AttemptResult) -> bool| recovered.iter().any(|run| bodies(&run.world).iter()
        .any(|body| matches!(body, Body::EffResult(result) if result.by_probe && wanted(&result.outcome))));
    assert!(resumed_by(|outcome| matches!(outcome, AttemptResult::Returned(_))), "some crash is settled by a probe's Happened");
    assert!(resumed_by(|outcome| matches!(outcome, AttemptResult::NotSent(_))), "some crash is settled by NotHappened");
}
```

An observation interrupted mid-perform is asked once more, and the journal
keeps both attempts.

<a name="chunk-conf-asked-again"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-asked-again`</sub>

```rust {#conf-asked-again}
#[test]
fn an_interrupted_observation_is_asked_once_more_and_both_attempts_stay() {
    let (_, recovered) = crash_everywhere(&sim, &counter_and_clock, &spec(true));
    let asked_again: Vec<_> = recovered.iter().filter(|run| bodies(&run.world).iter().any(|body|
        matches!(body, Body::EffResult(result) if matches!(result.outcome, AttemptResult::Unknown { ask_again: true, .. }))))
        .collect();
    assert!(!asked_again.is_empty(), "some crash interrupts the clock");
    for run in &asked_again {
        let clock_attempts = bodies(&run.world).iter().filter(|body| matches!(body,
            Body::Eff(eff) if eff.tag.op.0 == "now")).count();
        assert_eq!(clock_attempts, 2, "the first attempt and the one asked again");
    }
    // An interrupted attempt may or may not have reached the clock; the
    // record keeps both attempts either way, and some crash fell after it did.
    assert!(asked_again.iter().any(|run| run.world.performs("clock") == 2));
}
```

Interrupted twice, it parks: only the program's path through it waits, and
nothing performs it a third time.

<a name="chunk-conf-interrupted"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-interrupted`</sub>

```rust {#conf-interrupted}
/// Run a fresh cog until `artifact`'s handler has performed `times` times,
/// then crash its process before the answer is heard.
fn interrupted(world: World, spec: &CogSpec, artifact: &str, times: u32, resume: bool) -> (World, crate::ids::CogId) {
    let mut sim = sim(world);
    let cog = if resume {
        let cog_id = sim.world.store.cog_ids().into_iter().next().expect("a journal to resume");
        sim.open(cog_id, spec.budget.clone())
    } else {
        sim.admit(spec.clone())
    };
    while sim.world.performs(artifact) < times && sim.step() {}
    let cog_id = sim.machine.cog_id(cog).expect("held").clone();
    (sim.crash(Crash::Process), cog_id)
}
```

<a name="chunk-conf-second"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-second`</sub>

```rust {#conf-second}
#[test]
fn a_second_interruption_of_an_observation_parks_it() {
    let (world, _) = interrupted(counter_and_clock(), &spec(true), "clock", 1, false);
    let (world, cog_id) = interrupted(world, &spec(true), "clock", 2, true);
    let mut sim = sim(world);
    let cog = sim.open(cog_id, Budget::default());
    sim.run(None);
    assert_eq!(sim.machine.parked(cog).len(), 1, "the clock's effect is parked");
    assert!(matches!(sim.machine.status(cog), Some(Status::Waiting(_))), "{:?}", sim.machine.status(cog));
    assert_eq!(sim.world.performs("clock"), 2, "nothing performs it a third time");
}
```

A consequential effect without a probe cannot be settled at all, so it
parks at the first interruption.

<a name="chunk-conf-no-probe"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-no-probe`</sub>

```rust {#conf-no-probe}
#[test]
fn a_consequential_effect_without_a_probe_parks_alone() {
    let (world, cog_id) = interrupted(counter_and_clock(), &spec(false), "counter", 1, false);
    let mut sim = sim(world);
    let cog = sim.open(cog_id, Budget::default());
    sim.run(None);
    assert_eq!(sim.machine.parked(cog).len(), 1);
    assert!(matches!(sim.machine.status(cog), Some(Status::Waiting(_))));
    assert_eq!(sim.world.performs("counter"), 1, "an act nothing can probe is never performed again");
}
```

The same effect declaring that a park is answered unknown is not left
waiting: on resume its attempt is answered failed, unknown, a row the
program hears, and this program ends on it. It is never performed again,
since it may have acted. A declaration that says nothing waits as above,
and only the declaration says it: an install spelled without the field
reads back as waiting.

<a name="chunk-conf-no-probe-unknown"></a><sub>[`src/conformance/parks.rs`](../../crates/x0k-runtime/src/conformance/parks.rs) · `#conf-no-probe-unknown`</sub>

```rust {#conf-no-probe-unknown file="src/conformance/parks.rs"}
//! What a park means, as the parked effect declares it.
use super::*;
use x0k_runtime_contract::{EdgeFailure, OnPark};

// Under wasm32 the suite's tests run through wasm-bindgen-test, named
// here so the glob above does not make `test` ambiguous.
#[cfg(target_arch = "wasm32")]
use wasm_bindgen_test::wasm_bindgen_test as test;

#[test]
fn a_park_its_effect_declares_unknown_is_answered_failed_unknown_and_heard() {
    let counter = counter_install(false);
    let parks_unknown = crate::install::Install {
        ops: counter.ops.iter().map(|(op, declared)| (op.clone(), declared.parks_as(OnPark::Unknown))).collect(),
        ..counter
    };
    let spelled = crate::row_datum::spell_install(&parks_unknown);
    assert_eq!(crate::row_datum::read_install(&spelled).expect("reads back"), parks_unknown);
    assert!(format!("{spelled:?}").contains("on_park"));
    assert!(!format!("{:?}", crate::row_datum::spell_install(&counter_install(false))).contains("on_park"),
        "an install that says nothing of parks spells, and so pins, as before");
    let spec = CogSpec { installs: vec![parks_unknown, clock_install()], ..spec(false) };
    let (world, cog_id) = interrupted(counter_and_clock(), &spec, "counter", 1, false);
    let mut sim = sim(world);
    let cog = sim.open(cog_id, Budget::default());
    sim.run(None);
    assert!(sim.machine.parked(cog).is_empty(), "nothing is left parked");
    assert!(bodies(&sim.world).iter().any(|body| matches!(body, Body::EffResult(result)
        if matches!(&result.outcome, AttemptResult::Failed(EdgeFailure::Unknown(why)) if why.starts_with("parked:")))),
        "the cut attempt is answered failed, unknown");
    assert!(matches!(sim.machine.status(cog), Some(Status::Ended(_))), "the program heard it and ended on it: {:?}",
        sim.machine.status(cog));
    assert_eq!(sim.world.performs("counter"), 1, "the cut count is never performed again");
}
```

A journal opened on another adapter than the one it was admitted on is
refused by name, as is a program that, replayed, performs an effect its
journal does not hold.

<a name="chunk-conf-pins"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-pins`</sub>

```rust {#conf-pins}
#[test]
fn a_journal_another_adapter_admitted_is_refused_by_name() {
    let mut first = sim(counter_and_clock());
    let cog = first.admit(spec(true));
    first.run(None);
    let cog_id = first.machine.cog_id(cog).expect("admitted").clone();
    let rows = first.world.store.read(&cog_id);
    let other = crate::adapter::AdapterCaps { name: "other", units: &[], contains_crashes: true, snapshots: false };
    let mut machine = Machine::new(vec![other]);
    let (cog, _) = machine.open(cog_id, "other", Budget::default()).expect("opens");
    machine.on(crate::ids::Now(1), crate::machine::Event::Read { cog, rows, checkpoint: None });
    assert_eq!(machine.status(cog), Some(&Status::Refused(OpenRefused::Pins {
        admitted: "script".into(), running: "other".into(),
    })));
}
```

<a name="chunk-conf-diverged"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-diverged`</sub>

```rust {#conf-diverged}
#[test]
fn a_replay_that_issues_differently_is_refused_as_diverged() {
    let (world, cog_id) = interrupted(counter_and_clock(), &spec(true), "clock", 1, false);
    let programs = [("counts-twice".to_string(), counts_otherwise as crate::sim::ScriptFn)].into_iter().collect();
    let mut sim = Sim::new(Script, programs, world);
    let cog = sim.open(cog_id, Budget::default());
    sim.run(None);
    assert_eq!(sim.machine.status(cog), Some(&Status::Refused(OpenRefused::Diverged { at: 1 })));
}
```

A later process opens a cog on the rows another store kept of it. The
cog is interrupted after its clock read was performed and its process
crashed; its rows, kept as the native shell's file journal keeps them,
are taken into an empty store, and the machine opens the cog on them and
runs it to the same end, counting nothing twice. A row cut short mid-row,
a row that is canonical CBOR but no machine row, a row filed under
another kind, and a row missing from the middle are each refused by their
position.

<a name="chunk-conf-taken-in"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-taken-in`</sub>

```rust {#conf-taken-in}
/// `cog_id`'s rows in `world`'s store as another store keeps them: each as
/// its kind and its canonical CBOR.
fn kept_elsewhere(world: &World, cog_id: &crate::ids::CogId) -> Vec<Recorded<ByteRow>> {
    world.store.read(cog_id).into_iter().map(|recorded| Recorded {
        execution: recorded.execution, position: recorded.position, seq: recorded.seq,
        row: ByteRow::new(recorded.row.body.kind(), recorded.row.to_datum().to_cbor()),
    }).collect()
}

#[test]
fn a_cog_opens_on_rows_another_store_kept_and_a_row_cut_or_misfiled_is_not_taken_in() {
    let (mut world, cog_id) = interrupted(counter_and_clock(), &spec(true), "clock", 1, false);
    let rows = kept_elsewhere(&world, &cog_id);
    assert_eq!(rows.len(), 4, "the admission, a count and its answer, and the clock's eff");
    world.store = Store::default();
    world.store.take_in(&cog_id, rows.clone()).expect("the rows are taken in");
    assert_eq!(world.store.durable(&cog_id), rows.len(), "durable, as a later process finds them");
    let mut later = sim(world);
    let cog = later.open(cog_id.clone(), Budget::default());
    later.run(None);
    assert_eq!(later.machine.status(cog), Some(&Status::Ended(Ended::Value(int(3)))));
    assert!(later.world.performed_twice("counter").is_empty(), "nothing is counted twice");

    let taking = |at: usize, change: &dyn Fn(&mut ByteRow)| {
        let mut changed = rows.clone();
        change(&mut changed[at].row);
        Store::default().take_in(&cog_id, changed)
    };
    let half = rows[1].row.body.len() / 2;
    assert!(matches!(taking(1, &|row| row.body.truncate(half)), Err(NotTaken::NotCbor { position: 1, .. })));
    assert!(matches!(taking(1, &|row| row.body = Datum::Null.to_cbor()), Err(NotTaken::NotARow { position: 1, .. })));
    assert_eq!(taking(1, &|row| row.kind = "input".into()), Err(NotTaken::Misfiled { position: 1 }));
    let mut skipped = rows.clone();
    skipped.remove(1);
    assert_eq!(Store::default().take_in(&cog_id, skipped), Err(NotTaken::Stale(StaleHead { position: 2, head: 1 })));
}
```

And the machine itself moves between threads, which is what lets a native
embedder keep it on one task while instances stay on their workers.

<a name="chunk-conf-send"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-send`</sub>

```rust {#conf-send}
#[test]
// A browser has no threads to move between.
#[cfg(not(target_arch = "wasm32"))]
fn the_machine_moves_between_threads_and_its_instances_need_not() {
    fn send<T: Send>() {}
    send::<Machine>();
    send::<crate::machine::Event>();
    send::<crate::machine::Command>();
}
```

## Many effects outstanding

The rest of the suite issues several effects at once. Its fixtures read
the order a program must have heard off its journal, by the visibility
rule: the order its effects' final answers were written.

<a name="chunk-conf-many-fixtures"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-many-fixtures`</sub>

```rust {#conf-many-fixtures}
/// A spec for `program`, installed with a counter and a clock.
fn spec_for(program: &str, outstanding: Option<u32>) -> CogSpec {
    CogSpec { program: program.into(), budget: Budget { outstanding, ..Budget::default() }, ..spec(true) }
}

fn sim_of(program: &str, run: crate::sim::ScriptFn, world: World, deliver: Deliver) -> Sim<Script> {
    let mut sim = Sim::new(Script, [(program.to_string(), run)].into_iter().collect(), world);
    sim.deliver = deliver;
    sim
}

/// The tickets the effects issued in `bodies` would be heard in, by the
/// visibility rule: the order their final answers were written.
fn heard_order(bodies: &[Body]) -> Vec<u64> {
    let mut first_of = std::collections::BTreeMap::new();
    let mut tickets = std::collections::BTreeMap::new();
    for (at, body) in bodies.iter().enumerate() {
        if let Body::Eff(eff) = body {
            match eff.attempt_of {
                None if eff.handle.is_some() => {
                    tickets.insert(at as u64, tickets.len() as u64);
                    first_of.insert(at as u64, at as u64);
                }
                Some(first) => {
                    first_of.insert(at as u64, first);
                }
                None => {}
            }
        }
    }
    bodies.iter().filter_map(|body| match body {
        Body::EffResult(result) if result.outcome.is_final() =>
            first_of.get(&result.answers).and_then(|first| tickets.get(first)).copied(),
        _ => None,
    }).collect()
}

fn tickets_of(datum: &Datum) -> Vec<u64> {
    match datum {
        Datum::List(items) => items.iter().filter_map(|item| match item {
            Datum::Integer(n) => n.to_u64(),
            Datum::List(pair) => match pair.first() {
                Some(Datum::Integer(n)) => n.to_u64(),
                _ => None,
            },
            _ => None,
        }).collect(),
        _ => Vec::new(),
    }
}
```

Three counts are issued without waiting and heard one by one. Under twelve
shuffled deliveries, crashed at every boundary both ways, every run hears
exactly the order its journal wrote, performs no count twice and nothing
below its watermark; and the shuffles land the answers in more than one
order.

<a name="chunk-conf-many"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-many`</sub>

```rust {#conf-many}
/// Issue three counts without waiting, then wait on what has not been
/// heard, three times; end with what was heard, in order.
fn three_at_once(heard: &[Datum]) -> ScriptStep {
    let issued = |count: usize| (0..count).map(|ticket| ticket as u32);
    match heard.len() {
        0..=2 => ScriptStep::Issue { interface: "Counter", op: "next", arg: int(1) },
        3..=5 => {
            let done = tickets_of(&Datum::List(heard[3..].to_vec()));
            ScriptStep::Wait(issued(3).filter(|ticket| !done.contains(&u64::from(*ticket))).collect())
        }
        _ => ScriptStep::Finish(Datum::List(heard[3..].to_vec())),
    }
}

#[test]
fn many_outstanding_one_order_heard_across_crashes() {
    let mut orders = std::collections::BTreeSet::new();
    for seed in 1..=12u64 {
        let make = |world: World| sim_of("three-at-once", three_at_once, world, Deliver::Shuffled(seed));
        let (_, recovered) = crash_everywhere(&make, &counter_and_clock, &spec_for("three-at-once", None));
        for run in &recovered {
            let at = (seed, run.at, run.crash);
            let Some(Ended::Value(heard)) = &run.ended else { panic!("{at:?}: {:?}", run.status) };
            assert_eq!(tickets_of(heard), heard_order(&bodies(&run.world)), "{at:?}: heard is a fold of the journal");
            assert!(run.world.performed_twice("counter").is_empty(), "{at:?}");
            assert!(run.world.below_watermark.is_empty(), "{at:?}");
            orders.insert(tickets_of(heard));
        }
    }
    assert!(orders.len() > 1, "shuffled delivery lands the answers in more than one order: {orders:?}");
}
```

A check is answered from its row on replay: whatever was ready when the
check happened live is what the replaying program is told, though by then
every answer has arrived.

<a name="chunk-conf-check"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-check`</sub>

```rust {#conf-check}
/// Issue a count and a clock read, check both, then wait on both; end with
/// what the check found.
fn checks_then_waits(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Issue { interface: "Counter", op: "next", arg: int(1) },
        1 => ScriptStep::Issue { interface: "Clock", op: "now", arg: Datum::Null },
        2 => ScriptStep::Check(vec![0, 1]),
        3 => ScriptStep::Wait(vec![0, 1]),
        4 => {
            let done = tickets_of(&Datum::List(vec![heard[3].clone()]));
            ScriptStep::Wait(if done == [0] { vec![1] } else { vec![0] })
        }
        _ => ScriptStep::Finish(heard[2].clone()),
    }
}

#[test]
fn a_check_replays_from_its_input_row() {
    for seed in 1..=6u64 {
        let make = |world: World| sim_of("checks", checks_then_waits, world, Deliver::Shuffled(seed));
        let (_, recovered) = crash_everywhere(&make, &counter_and_clock, &spec_for("checks", None));
        for run in &recovered {
            let at = (seed, run.at, run.crash);
            let rows = bodies(&run.world);
            let recorded = rows.iter().find_map(|body| match body {
                Body::Input(InputBody::Check { ready, .. }) => Some(ready.clone()),
                _ => None,
            }).expect("the check is a row");
            let tickets: Vec<u64> = recorded.iter().map(|first| if *first == 1 { 0 } else { 1 }).collect();
            assert_eq!(run.ended.as_ref().map(|ended| match ended {
                Ended::Value(found) => tickets_of(found),
                other => panic!("{at:?}: {other:?}"),
            }), Some(tickets), "{at:?}: the program heard what the check's row recorded");
        }
    }
}
```

A count and a clock read are issued and both withdrawn before anything is
heard, then a count by ten. The withdrawn count, still waiting on
durability, is never performed, before or after any crash, because
recovery settles nothing until the program has made its withdrawals
again. The clock read was already handed to its handler; its answer lands
after the withdrawal and is recorded, never heard.

<a name="chunk-conf-withdraw"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-withdraw`</sub>

```rust {#conf-withdraw}
/// Issue a count and a clock read, withdraw both, then count by ten and
/// end with that count.
fn withdraws_two(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Issue { interface: "Counter", op: "next", arg: int(1) },
        1 => ScriptStep::Issue { interface: "Clock", op: "now", arg: Datum::Null },
        2 => ScriptStep::Withdraw(0),
        3 => ScriptStep::Withdraw(1),
        4 => ScriptStep::Call { interface: "Counter", op: "next", arg: int(10) },
        _ => ScriptStep::Finish(heard[4].clone()),
    }
}

#[test]
fn a_withdrawn_effect_is_never_performed_after_a_crash_and_its_late_answer_never_heard() {
    let make = |world: World| sim_of("withdraws", withdraws_two, world, Deliver::InOrder);
    let (reference, recovered) = crash_everywhere(&make, &counter_and_clock, &spec_for("withdraws", None));
    assert_eq!(reference, Ended::Value(int(10)), "the withdrawn count was never performed");
    for run in &recovered {
        let at = (run.at, run.crash);
        assert_eq!(run.ended.as_ref(), Some(&reference), "{at:?}");
        assert_eq!(run.world.performs("counter"), 1, "{at:?}: only the count by ten reached the counter");
    }
    let mut sim = make(counter_and_clock());
    let cog = sim.admit(spec_for("withdraws", None));
    sim.run(None);
    let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
    let rows: Vec<Body> = sim.world.store.read(&cog_id).into_iter().map(|recorded| recorded.row.body).collect();
    let withdrawn_clock = rows.iter().position(|body| matches!(body, Body::Eff(eff)
        if eff.tag.op.0 == "withdraw" && eff.arg == int(2))).expect("the clock read is withdrawn");
    let clock_answer = rows.iter().position(|body| matches!(body, Body::EffResult(result) if result.answers == 2));
    assert!(clock_answer.is_some_and(|answer| answer > withdrawn_clock),
        "the clock's answer landed after its withdrawal: recorded, never heard");
}

#[test]
fn a_withdrawal_recorded_under_the_machines_older_spelling_is_read_as_the_machines() {
    let make = |world: World| sim_of("withdraws", withdraws_two, world, Deliver::InOrder);
    let mut first = make(counter_and_clock());
    let cog = first.admit(spec_for("withdraws", None));
    first.run(None);
    let cog_id = first.machine.cog_id(cog).expect("admitted").clone();
    let reference = terminal(&first.world.store, &cog_id).expect("the cog ended");
    let mut older = 0;
    let rows: Vec<Recorded<ByteRow>> = first.world.store.read(&cog_id).into_iter().map(|mut recorded| {
        if let Body::Eff(eff) = &mut recorded.row.body {
            if eff.tag.interface.0 == crate::ids::MACHINE_INTERFACE {
                eff.tag.interface.0 = crate::ids::MACHINE_INTERFACE_V1.into();
                older += 1;
            }
        }
        Recorded { execution: recorded.execution, position: recorded.position, seq: recorded.seq,
            row: ByteRow::new(recorded.row.body.kind(), recorded.row.to_datum().to_cbor()) }
    }).collect();
    assert_eq!(older, 2, "both withdrawals are spelled as an older build spelled them");
    let mut world = counter_and_clock();
    world.store.take_in(&cog_id, rows).expect("the rows are taken in");
    let mut later = make(world);
    let reopened = later.open(cog_id.clone(), Budget::default());
    later.run(None);
    assert_eq!(later.machine.status(reopened), Some(&Status::Ended(reference)), "the withdrawals read as the machine's");
}
```

### What a withdrawal means

Each operation says what withdrawing one of its requests means: cancelled
(the handler stops it and nothing happened), best effort (it may still
complete, and its late answer is recorded, never heard), or unknown
(surfaced to its owner, never asked again). A read changes nothing, so
withdrawing one is cancelling it without saying so. The machine's own
handlers say it themselves: a call to another cog, a spawn and an egress
are best effort, and the rest are cancelled. An act that says nothing
cannot be withdrawn. Its withdrawal is recorded as refused, and the effect
stays outstanding, the same on a replay, which decides from the same
declaration. Every withdrawal's row records which meaning applied.

The checks race a slow turn against a clock read. The turn is a
long-running act declared best effort, and the read answers first. The
program hears the read and withdraws the turn, then runs a second turn.
The handler is told to cancel and the row records `best_effort`. The
withdrawn turn's answer lands while the program waits on the second,
recorded and never heard, and the same holds from a crash at every
boundary. A turn
that declares nothing is withdrawn and refused: the program then waits on
it and hears its answer.

An install that declares no withdrawal spells exactly as it did before
withdrawals were declared. So every admission a journal already holds
names the same cog, which a fixed admission's id pins. A declared
withdrawal is spelled and read back whole.

<a name="chunk-conf-withdrawals"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-withdrawals`</sub>

```rust {#conf-withdrawals}
use x0k_runtime_contract::{Binding, Declaration, EffectCeiling, Withdrawal};

/// An edge that holds every attempt until the world has nothing else to
/// do, then answers each `done`, as a slow turn would.
#[derive(Default)]
struct Slow {
    held: Vec<(crate::ids::EffectName, crate::ids::Position)>,
    performs: std::collections::BTreeMap<crate::ids::EffectName, u32>,
}

impl crate::sim::Handler for Slow {
    fn perform(&mut self, effect: &crate::ids::EffectName, _: &crate::ids::Tag, _: &Datum) -> AttemptResult {
        *self.performs.entry(effect.clone()).or_default() += 1;
        AttemptResult::Returned(Datum::Text("done".into()))
    }

    fn give(&mut self, effect: &crate::ids::EffectName, attempt: crate::ids::Position, _: &crate::ids::Tag, _: &Datum)
        -> Vec<crate::sim::Given> {
        *self.performs.entry(effect.clone()).or_default() += 1;
        self.held.push((effect.clone(), attempt));
        Vec::new()
    }

    fn idle(&mut self) -> Vec<crate::sim::Given> {
        self.held.drain(..).map(|(effect, attempt)| crate::sim::Given {
            effect, attempt, outcome: AttemptResult::Returned(Datum::Text("done".into())), recorded: None,
            binding: Some(Binding { artifact: "turn".into(), interface: "pin:turn".into(), admission: "sim".into() }), declined: false,
        }).collect()
    }

    fn probe(&mut self, _: &crate::ids::EffectName) -> Probed {
        Probed::Unknowable
    }

    fn performs(&self) -> std::collections::BTreeMap<crate::ids::EffectName, u32> {
        self.performs.clone()
    }
}

/// A long-running turn, saying what withdrawing it means or not.
fn turn_install(withdrawal: Option<Withdrawal>) -> crate::install::Install {
    let declared = Declaration::new(EffectCeiling::LongRunning, x0k_runtime_contract::Recovery::Observation,
        x0k_runtime_contract::DurabilityClass::ReadLocal).expect("a long-running observation");
    crate::install::Install {
        interface: crate::ids::InterfacePin("pin:turn".into()), name: "Turn".into(),
        ops: [(crate::ids::OpName("run".into()), withdrawal.map_or(declared, |withdrawal| declared.withdrawn_as(withdrawal)))].into(),
        handler: crate::install::HandlerRef::Edge(Binding { artifact: "turn".into(), interface: "pin:turn".into(), admission: "sim".into() }),
        scopes: Default::default(), shapes: Default::default(),
    }
}

fn turn_and_clock() -> World {
    counter_and_clock().handler("turn", Slow::default(), false)
}

/// Start a turn and read the clock, hear whichever answers first, withdraw
/// the turn, then run a second turn to its end, and end with what the race
/// heard.
fn races_a_turn_and_the_clock(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Issue { interface: "Turn", op: "run", arg: Datum::Null },
        1 => ScriptStep::Issue { interface: "Clock", op: "now", arg: Datum::Null },
        2 => ScriptStep::Wait(vec![0, 1]),
        3 => ScriptStep::Withdraw(0),
        4 => ScriptStep::Call { interface: "Turn", op: "run", arg: Datum::Text("again".into()) },
        _ => ScriptStep::Finish(heard[2].clone()),
    }
}

/// Start a turn, withdraw it, then wait on it and end with its answer.
fn withdraws_then_waits(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Issue { interface: "Turn", op: "run", arg: Datum::Null },
        1 => ScriptStep::Withdraw(0),
        2 => ScriptStep::Wait(vec![0]),
        _ => ScriptStep::Finish(heard[2].clone()),
    }
}

/// What each withdrawal in a cog's journal came to, and the meaning
/// recorded beside it, in one pass: a withdrawal's answer follows its row.
fn withdrawals(rows: &[Recorded<crate::row::Row>]) -> Vec<(AttemptResult, Option<Datum>)> {
    let (mut withdraws, mut came) = (Vec::new(), Vec::new());
    for recorded in rows {
        match &recorded.row.body {
            Body::Eff(eff) if eff.tag.op.0 == "withdraw" && eff.handle.is_none() => withdraws.push(recorded.position),
            Body::EffResult(result) if withdraws.contains(&result.answers) => came.push((result.outcome.clone(), result.recorded.clone())),
            _ => {}
        }
    }
    came
}

fn came(withdrawn: &str, withdrawal: Option<&str>) -> (AttemptResult, Option<Datum>) {
    let answer = Datum::Map([("withdrawn".to_string(), Datum::Text(withdrawn.into()))].into());
    let meaning = withdrawal.map(|withdrawal| Datum::Map([("withdrawal".to_string(), Datum::Text(withdrawal.into()))].into()));
    (AttemptResult::Returned(answer), meaning)
}

#[test]
fn a_turn_raced_against_a_clock_is_withdrawn_as_it_declares_and_its_late_answer_recorded_unheard() {
    let spec = CogSpec { program: "races".into(), installs: vec![turn_install(Some(Withdrawal::BestEffort)), clock_install()],
        ..spec(true) };
    let make = |world: World| sim_of("races", races_a_turn_and_the_clock, world, Deliver::InOrder);
    let (reference, recovered) = crash_everywhere(&make, &turn_and_clock, &spec);
    assert!(matches!(&reference, Ended::Value(Datum::List(heard)) if heard.first() == Some(&int(1))), "the clock won: {reference:?}");
    for run in &recovered {
        assert_eq!(run.ended.as_ref(), Some(&reference), "{:?}", (run.at, run.crash));
    }
    let mut sim = make(turn_and_clock());
    let cog = sim.admit(spec);
    sim.run(None);
    let rows = sim.world.store.read(&sim.machine.cog_id(cog).expect("admitted").clone());
    assert_eq!(withdrawals(&rows), [came("cancel-sent", Some("best_effort"))], "the row says which meaning applied");
    assert_eq!(sim.world.cancelled.len(), 1, "the handler was told to cancel");
    let late = rows.iter().any(|recorded| matches!(&recorded.row.body,
        Body::EffResult(result) if result.answers == 1 && result.outcome == AttemptResult::Returned(Datum::Text("done".into()))));
    assert!(late, "the turn's late answer is recorded");
}

#[test]
fn an_act_that_says_nothing_of_withdrawing_it_cannot_be_withdrawn_and_says_so() {
    let spec = CogSpec { program: "withdraws".into(), installs: vec![turn_install(None)], ..spec(true) };
    let make = |world: World| sim_of("withdraws", withdraws_then_waits, world, Deliver::InOrder);
    let (reference, recovered) = crash_everywhere(&make, &turn_and_clock, &spec);
    assert!(matches!(&reference, Ended::Value(Datum::List(heard)) if heard.get(1) == Some(&Datum::Text("done".into()))),
        "still outstanding, its answer heard: {reference:?}");
    for run in &recovered {
        assert_eq!(run.ended.as_ref(), Some(&reference), "{:?}", (run.at, run.crash));
    }
    let mut sim = make(turn_and_clock());
    let cog = sim.admit(spec);
    sim.run(None);
    let rows = sim.world.store.read(&sim.machine.cog_id(cog).expect("admitted").clone());
    assert_eq!(withdrawals(&rows), [came("not-withdrawable", None)]);
    assert!(sim.world.cancelled.is_empty(), "nothing was told to cancel");
}

#[test]
fn an_install_that_declares_no_withdrawal_spells_and_names_its_cog_as_before() {
    let act = Declaration::consequential(EffectCeiling::NonIdempotent, true).expect("an act");
    let counter = crate::install::Install {
        interface: crate::ids::InterfacePin("pin:counter".into()), name: "Counter".into(),
        ops: [(crate::ids::OpName("next".into()), act)].into(),
        handler: crate::install::HandlerRef::Edge(Binding { artifact: "counter".into(), interface: "pin:counter".into(), admission: "sim".into() }),
        scopes: Default::default(), shapes: Default::default(),
    };
    let admit = crate::row::AdmitBody {
        program: "pinned".into(), adapter: "script".into(), interpreter: Datum::Null, input: Datum::Null,
        installs: vec![counter.clone(), clock_install(), MachineHandler::Serve.install("Serve"), MachineHandler::Spawn.install("Children"),
            MachineHandler::Egress { channel: "out".into() }.install("Out"), MachineHandler::Cog { cog_id: "b3:peer".into() }.install("Peer")],
        nonce: "identity".into(), parent: None, closure: None, rests_on_input: false,
    };
    assert_eq!(crate::machine::root_id(&admit).to_string(), "b3:4f9e2317699c1dae3b0db3af95f8c5e8132ff3ea152d07c1dc0f168c8f845a36",
        "the id this admission named before withdrawals were declared");
    let declared = crate::install::Install {
        ops: [(crate::ids::OpName("next".into()), act.withdrawn_as(Withdrawal::Unknown))].into(), ..counter
    };
    assert_eq!(crate::row_datum::read_install(&crate::row_datum::spell_install(&declared)).ok(), Some(declared));
}
```


With a bound of one outstanding effect, the second issue is refused, and
the refusal is what the program hears, before and after any crash. A wait
naming an effect already heard is refused by name.

<a name="chunk-conf-bound"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-bound`</sub>

```rust {#conf-bound}
fn over_the_bound(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 | 1 => ScriptStep::Issue { interface: "Counter", op: "next", arg: int(1) },
        2 => ScriptStep::Wait(vec![1]),
        3 => ScriptStep::Wait(vec![0]),
        _ => ScriptStep::Finish(Datum::List(heard[2..].to_vec())),
    }
}

#[test]
fn an_issue_past_the_outstanding_bound_is_refused_and_replays_so() {
    let make = |world: World| sim_of("bounded", over_the_bound, world, Deliver::InOrder);
    let (reference, recovered) = crash_everywhere(&make, &counter_and_clock, &spec_for("bounded", Some(1)));
    let Ended::Value(Datum::List(heard)) = &reference else { panic!("{reference:?}") };
    assert!(matches!(&heard[0], Datum::List(pair) if matches!(&pair[1], Datum::Text(why) if why.contains("OverOutstanding"))),
        "{heard:?}");
    for run in &recovered {
        assert_eq!(run.ended.as_ref(), Some(&reference), "{:?}", (run.at, run.crash));
        assert_eq!(run.world.performs("counter"), 1, "the refused count never reached the counter");
    }
}

fn waits_twice(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Call { interface: "Counter", op: "next", arg: int(1) },
        _ => ScriptStep::Wait(vec![0]),
    }
}

#[test]
fn a_wait_naming_a_heard_effect_is_refused_by_name() {
    let mut sim = sim_of("waits-twice", waits_twice, counter_and_clock(), Deliver::InOrder);
    let cog = sim.admit(spec_for("waits-twice", None));
    sim.run(None);
    assert!(matches!(sim.machine.status(cog), Some(Status::Ended(Ended::Faulted(why))) if why.contains("NotOutstanding")),
        "{:?}", sim.machine.status(cog));
}
```

## Budgets

A cog that computes forever, sliced at ten steps, does not keep another
from finishing: its slices and the other cog's runs take turns. A total of
twenty steps ends a cog that counts every sixth step, after four counts,
`Exhausted` naming the unit, from a crash at every boundary too. And the
slice never shows in the journal: slices of ten, a thousand and unbounded
steps write the same rows, though the cut run takes more turns to write
them.

<a name="chunk-conf-budgets"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-budgets`</sub>

```rust {#conf-budgets}
/// Compute forever.
fn spins(_: &[Datum]) -> ScriptStep {
    ScriptStep::Work
}

/// Count, then compute five steps, and again, forever.
fn counts_between_work(heard: &[Datum]) -> ScriptStep {
    match heard.len() % 6 {
        0 => ScriptStep::Call { interface: "Counter", op: "next", arg: int(1) },
        _ => ScriptStep::Work,
    }
}

/// Compute 25 steps between each of two counts, and end with both.
fn works_then_counts(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        25 | 51 => ScriptStep::Call { interface: "Counter", op: "next", arg: int(1) },
        52 => ScriptStep::Finish(Datum::List(vec![heard[25].clone(), heard[51].clone()])),
        _ => ScriptStep::Work,
    }
}

fn steps(n: Option<u64>) -> Units {
    Units(n.map(|n| (SCRIPT_STEPS.to_string(), n)).into_iter().collect())
}

#[test]
fn a_spinning_cog_does_not_starve_another() {
    let programs = [
        ("spins".to_string(), spins as crate::sim::ScriptFn),
        ("counts-twice".to_string(), counts_twice as crate::sim::ScriptFn),
    ];
    let mut sim = Sim::new(Script, programs.into_iter().collect(), counter_and_clock());
    let sliced = Budget { slice: steps(Some(10)), ..Budget::default() };
    let spinner = sim.admit(CogSpec { program: "spins".into(), budget: sliced.clone(), nonce: "spin".into(), ..spec(true) });
    let counter = sim.admit(CogSpec { budget: sliced, ..spec(true) });
    sim.run(Some(2_000));
    let cog_id = sim.machine.cog_id(counter).expect("the counting cog").clone();
    assert_eq!(terminal(&sim.world.store, &cog_id), Some(Ended::Value(int(3))));
    assert_eq!(sim.machine.status(spinner), Some(&Status::Running), "the spinner is still spinning");
}

#[test]
fn exhausting_the_total_ends_the_cog_naming_the_unit() {
    let budget = Budget { slice: steps(Some(4)), total: Some(steps(Some(20))), ..Budget::default() };
    let spec = CogSpec { program: "counts-between-work".into(), budget, ..spec(true) };
    let make = |world: World| sim_of("counts-between-work", counts_between_work, world, Deliver::InOrder);
    let (reference, recovered) = crash_everywhere(&make, &counter_and_clock, &spec);
    assert_eq!(reference, Ended::Exhausted(SCRIPT_STEPS.into()));
    for run in &recovered {
        assert_eq!(run.ended.as_ref(), Some(&reference), "{:?}", (run.at, run.crash));
        assert!(run.world.performed_twice("counter").is_empty(), "{:?}", (run.at, run.crash));
        assert_eq!(run.world.performs("counter"), 4, "steps 1, 7, 13 and 19 count; 20 is the last");
    }
}

#[test]
fn the_slice_size_never_shows_in_the_journal() {
    let mut journals = Vec::new();
    let mut runs = Vec::new();
    for slice in [Some(10), Some(1_000), None] {
        let mut sim = sim_of("works-then-counts", works_then_counts, counter_and_clock(), Deliver::InOrder);
        let budget = Budget { slice: steps(slice), ..Budget::default() };
        sim.admit(CogSpec { program: "works-then-counts".into(), budget, ..spec(true) });
        sim.run(None);
        assert_eq!(terminal(&sim.world.store, &sim.world.store.cog_ids()[0]), Some(Ended::Value(Datum::List(vec![int(1), int(2)]))));
        journals.push(bodies(&sim.world));
        runs.push(sim.carried);
    }
    assert!(journals.iter().all(|journal| journal == &journals[0]), "{journals:#?}");
    assert!(runs[0] > runs[2], "slices of 10 steps cut the run: {runs:?}");
}
```

### Costs

An edge may say what an answer cost, beside it, under `cost`: a map from
a dimension to a whole amount, such as micro-dollars. The machine charges
the cog when it records the answer, and a cog whose total that answer
reaches ends `Exhausted`, naming the dimension, without hearing it. The
checks' edge prices every answer at thirty cents. A cog capped at a dollar
asks it again and again. It hears three answers and ends at the fourth,
which reaches $1.20, the same from a crash at every boundary and with a
checkpoint at every wait. All four answers and their costs stand in the
journal.

A spawn may name a budget for its child. The child's total is the lesser
of that and what the parent has left, recorded beside the spawn's answer
so a crash adopts the child under the same total. A parent capped at a
dollar spends thirty cents, then asks two dollars for a child. The child
is handed seventy cents and ends at its third answer, at ninety cents,
from a crash at every boundary too. What a child is handed is not yet
taken out of what the parent has left, so a parent and its children
spending at once can together pass the parent's total.

<a name="chunk-conf-costs"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-costs`</sub>

```rust {#conf-costs}
/// An edge that answers every `ask` with the count so far and prices each
/// answer at thirty cents, beside it.
#[derive(Default)]
struct Priced {
    performs: std::collections::BTreeMap<crate::ids::EffectName, u32>,
}

impl crate::sim::Handler for Priced {
    fn perform(&mut self, effect: &crate::ids::EffectName, _: &crate::ids::Tag, _: &Datum) -> AttemptResult {
        *self.performs.entry(effect.clone()).or_default() += 1;
        AttemptResult::Returned(int(self.performs.len() as u64))
    }

    fn give(&mut self, effect: &crate::ids::EffectName, attempt: crate::ids::Position, tag: &crate::ids::Tag, arg: &Datum)
        -> Vec<crate::sim::Given> {
        let outcome = self.perform(effect, tag, arg);
        let cost = Datum::Map([("usd_micros".to_string(), int(300_000))].into());
        vec![crate::sim::Given { effect: effect.clone(), attempt, outcome,
            recorded: Some(Datum::Map([("cost".to_string(), cost)].into())), binding: None, declined: false }]
    }

    fn probe(&mut self, _: &crate::ids::EffectName) -> Probed {
        Probed::Unknowable
    }

    fn performs(&self) -> std::collections::BTreeMap<crate::ids::EffectName, u32> {
        self.performs.clone()
    }
}

fn priced_install() -> crate::install::Install {
    crate::install::Install {
        interface: crate::ids::InterfacePin("pin:priced".into()), name: "Priced".into(),
        ops: [(crate::ids::OpName("ask".into()), x0k_runtime_contract::Declaration::read())].into(),
        handler: crate::install::HandlerRef::Edge(x0k_runtime_contract::Binding {
            artifact: "priced".into(), interface: "pin:priced".into(), admission: "sim".into() }),
        scopes: Default::default(), shapes: Default::default(),
    }
}

fn priced_world() -> World {
    World::default().handler("priced", Priced::default(), false)
}

fn a_dollar() -> Budget {
    Budget { total: Some(Units([("usd_micros".to_string(), 1_000_000)].into())), ..Budget::default() }
}

/// Ask the priced edge ten times, and end with how many it answered.
fn spends(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        asked if asked < 10 => ScriptStep::Call { interface: "Priced", op: "ask", arg: int(asked as u64) },
        asked => ScriptStep::Finish(int(asked as u64)),
    }
}

/// Ask once, then spawn `spends` with the priced edge and a budget of two
/// dollars, join it, and end with how it ended.
fn spends_then_hands_on(heard: &[Datum]) -> ScriptStep {
    let budget = Datum::Map([("usd_micros".to_string(), int(2_000_000))].into());
    match heard.len() {
        0 => ScriptStep::Call { interface: "Priced", op: "ask", arg: int(0) },
        1 => ScriptStep::Call { interface: "Children", op: "spawn", arg: Datum::Map([
            ("program".to_string(), Datum::Text("spends".into())), ("handles".to_string(), Datum::List(vec![capability(0)])),
            ("budget".to_string(), budget),
        ].into()) },
        2 => ScriptStep::CallOn { handle: handle_in(&heard[1]), op: "join", arg: Datum::Null },
        _ => ScriptStep::Finish(heard[2].clone()),
    }
}

/// The costs a cog's journal records beside its answers, in order. An
/// attempt a crash left unanswered, recorded as asked again, cost nothing.
fn costs(world: &World, cog_id: &crate::ids::CogId) -> Vec<Units> {
    world.store.read(cog_id).into_iter().filter_map(|recorded| match recorded.row.body {
        Body::EffResult(result) => Some(crate::budget::recorded_units(result.recorded.as_ref(), "cost")),
        _ => None,
    }).filter(|cost| !cost.0.is_empty()).collect()
}

#[test]
fn a_cog_capped_at_a_dollar_ends_at_the_answer_that_reaches_it_naming_the_dimension() {
    let spec = CogSpec { program: "spends".into(), installs: vec![priced_install()], budget: a_dollar(), ..spec(true) };
    for every in [None, Some(1)] {
        let make = |world: World| checkpointing("spends", spends, world, every);
        let (reference, recovered) = crash_everywhere(&make, &priced_world, &spec);
        assert_eq!(reference, Ended::Exhausted("usd_micros".into()), "every {every:?}");
        for run in &recovered {
            assert_eq!(run.ended.as_ref(), Some(&reference), "{:?}", (every, run.at, run.crash));
            let cog_id = &run.world.store.cog_ids()[0];
            assert_eq!(costs(&run.world, cog_id).len(), 4, "it ends at the fourth answer: {:?}", (every, run.at, run.crash));
        }
    }
    let mut sim = sim_of("spends", spends, priced_world(), Deliver::InOrder);
    let cog = sim.admit(spec);
    sim.run(None);
    let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
    let thirty = Units([("usd_micros".to_string(), 300_000)].into());
    assert_eq!(costs(&sim.world, &cog_id), vec![thirty; 4], "each answer's cost stands beside it");
    let rows = sim.world.store.read(&cog_id);
    assert!(matches!(rows[rows.len() - 2].row.body, Body::EffResult(_)), "it ends at the fourth answer");
}

#[test]
fn a_child_is_handed_no_more_than_its_parent_has_left() {
    let installs = vec![priced_install(), MachineHandler::Spawn.install("Children")];
    let spec = CogSpec { program: "spends-then-hands-on".into(), installs, budget: a_dollar(), ..spec(true) };
    let programs: [(&str, crate::sim::ScriptFn); 2] = [("spends-then-hands-on", spends_then_hands_on), ("spends", spends)];
    for every in [None, Some(1)] {
        let make = |world: World| {
            let mut sim = Sim::new(Script, programs.into_iter().map(|(name, run)| (name.to_string(), run)).collect(), world);
            if let Some(every) = every {
                sim.machine.checkpoint_every(every);
            }
            sim
        };
        let (reference, recovered) = crash_everywhere(&make, &priced_world, &spec);
        for run in &recovered {
            assert_eq!(run.ended.as_ref(), Some(&reference), "{:?}", (every, run.at, run.crash));
            let parent_id = &run.world.store.cog_ids().into_iter().find(|cog_id| run.world.store.read(cog_id).first()
                .is_some_and(|recorded| matches!(&recorded.row.body, Body::Admit(admit) if admit.parent.is_none()))).expect("the parent");
            let child = run.world.store.cog_ids().into_iter().find(|cog_id| cog_id != parent_id).expect("a child");
            assert_eq!(costs(&run.world, &child).len(), 3, "the child ends at its third answer: {:?}", (every, run.at, run.crash));
        }
    }
    let mut sim = Sim::new(Script, programs.into_iter().map(|(name, run)| (name.to_string(), run)).collect(), priced_world());
    let parent = sim.admit(spec);
    sim.run(None);
    let parent_id = sim.machine.cog_id(parent).expect("admitted").clone();
    let handed = sim.world.store.read(&parent_id).into_iter().find_map(|recorded| match recorded.row.body {
        Body::EffResult(result) => Some(crate::budget::recorded_units(result.recorded.as_ref(), "budget")).filter(|units| !units.0.is_empty()),
        _ => None,
    });
    assert_eq!(handed, Some(Units([("usd_micros".to_string(), 700_000)].into())), "two dollars asked, seventy cents left");
    let child_id = sim.world.store.cog_ids().into_iter().find(|cog_id| *cog_id != parent_id).expect("a child");
    assert_eq!(terminal(&sim.world.store, &child_id), Some(Ended::Exhausted("usd_micros".into())));
    assert_eq!(costs(&sim.world, &child_id).len(), 3, "it ends at its third answer, at ninety cents");
}
```

## Interrupts

A cog counts, computes until it is interrupted, counts again and ends
with both counts and why it was interrupted. Sliced at ten steps, the
interrupt is taken at the end of a slice: one `input` row, at what the
cog had spent. Crashed at every boundary after that, both ways, and
opened again with slices of seven steps, so a replay's slices end
elsewhere than the first run's did, every run ends the same, with each
count performed once, and a run whose interrupt row the crash kept meets
it at the same spend; one whose row was lost is interrupted again, as its
asker would.

A cog that receives a message, computes, receives a second and computes
until interrupted shows what an interrupt is aimed at. One asked for while
the cog computes after the first message, with a thousand steps a slice,
is still waiting when the cog receives the second, and is dropped: no row is
written and the cog computes on. One aimed past the first message's row
after the cog has heard the second is dropped at once. One aimed at the
second is taken.

<a name="chunk-conf-interrupts"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-interrupts`</sub>

```rust {#conf-interrupts}
fn is_interrupt(value: &Datum) -> bool {
    matches!(value, Datum::List(pair) if pair.first() == Some(&Datum::Text("interrupted".into())))
}

/// Why `value`, an interrupt as a script hears it, was interrupted.
fn interrupt_why(value: &Datum) -> Datum {
    match value {
        Datum::List(pair) => pair.get(1).cloned().unwrap_or(Datum::Null),
        _ => Datum::Null,
    }
}

/// Count, compute until interrupted, count again; end with both counts
/// and why it was interrupted. Each step reads only what it heard last,
/// so a long computation costs a step a step.
fn counts_around_an_interrupt(heard: &[Datum]) -> ScriptStep {
    let count = ScriptStep::Call { interface: "Counter", op: "next", arg: int(1) };
    match heard {
        [] => count,
        [.., last] if is_interrupt(last) => count,
        [first, .., interrupted, second] if is_interrupt(interrupted) =>
            ScriptStep::Finish(Datum::List(vec![first.clone(), interrupt_why(interrupted), second.clone()])),
        _ => ScriptStep::Work,
    }
}

/// The interrupts a journal holds: each one's spend and why.
fn interrupts(world: &World) -> Vec<(crate::budget::Units, String)> {
    bodies(world).into_iter().filter_map(|body| match body {
        Body::Input(crate::row::InputBody::Interrupted { spent, why, .. }) => Some((spent, why)),
        _ => None,
    }).collect()
}

/// How many commands an interrupted counting cog runs before it is
/// interrupted: well into its computing.
const BEFORE_THE_INTERRUPT: usize = 40;

fn interrupted_spec() -> CogSpec {
    CogSpec { budget: Budget { slice: steps(Some(10)), ..Budget::default() }, ..spec_for("interrupted", None) }
}

#[test]
fn an_interrupt_is_taken_at_a_slice_end_written_at_its_spend_and_met_there_again_after_any_crash() {
    let make = |world: World| sim_of("interrupted", counts_around_an_interrupt, world, Deliver::InOrder);
    let mut reference = make(counter_and_clock());
    let cog = reference.admit(interrupted_spec());
    reference.run(Some(BEFORE_THE_INTERRUPT));
    reference.interrupt(cog, "stop", None);
    reference.run(Some(reference.carried + 10_000));
    let cog_id = reference.machine.cog_id(cog).expect("the interrupted cog").clone();
    let ended = Ended::Value(Datum::List(vec![int(1), Datum::Text("stop".into()), int(2)]));
    assert_eq!(terminal(&reference.world.store, &cog_id), Some(ended.clone()));
    let taken = interrupts(&reference.world);
    assert_eq!(taken.len(), 1, "one interrupt row: {taken:?}");
    let at = taken[0].0.0.get(SCRIPT_STEPS).copied().expect("its spend in the script's unit");
    assert!(at > 1, "taken while it computed, past its first count: {at}");

    for crash_at in BEFORE_THE_INTERRUPT..reference.carried {
        for crash in [Crash::Process, Crash::Machine] {
            let mut first = make(counter_and_clock());
            let cog = first.admit(interrupted_spec());
            first.run(Some(BEFORE_THE_INTERRUPT));
            first.interrupt(cog, "stop", None);
            first.run(Some(crash_at));
            let mut again = make(first.crash(crash));
            let cog = again.open(cog_id.clone(), Budget { slice: steps(Some(7)), ..Budget::default() });
            let kept = interrupts(&again.world);
            if kept.is_empty() {
                again.run(Some(again.carried + BEFORE_THE_INTERRUPT));
                again.interrupt(cog, "stop", None);
            }
            again.run(Some(again.carried + 10_000));
            let at = (crash_at, crash);
            assert_eq!(terminal(&again.world.store, &cog_id), Some(ended.clone()), "{at:?}: {:?}", again.machine.status(cog));
            assert!(again.world.performed_twice("counter").is_empty(), "{at:?}");
            if !kept.is_empty() {
                assert_eq!(interrupts(&again.world), kept, "{at:?}: the kept interrupt is met at its spend, once");
            }
        }
    }
}

/// Receive, compute 30 steps, receive again, compute until interrupted;
/// end with both messages and why it was interrupted.
fn receives_around_work(heard: &[Datum]) -> ScriptStep {
    match heard {
        [.., last] if is_interrupt(last) => ScriptStep::Finish(Datum::List(vec![
            heard[0].clone(), heard.get(31).cloned().unwrap_or(Datum::Null), interrupt_why(last)])),
        _ if heard.is_empty() || heard.len() == 31 => ScriptStep::Call { interface: "Mail", op: "receive", arg: Datum::Null },
        _ => ScriptStep::Work,
    }
}

/// The position of the arrival row of the message `id`.
fn arrival_of(world: &World, id: &str) -> Option<crate::ids::Position> {
    let cog_id = world.store.cog_ids().into_iter().next()?;
    world.store.read(&cog_id).into_iter().find(|recorded| {
        matches!(&recorded.row.body, Body::Input(crate::row::InputBody::Arrival { id: heard, .. }) if heard == id)
    }).map(|recorded| recorded.position)
}

#[test]
fn an_interrupt_is_dropped_once_the_cog_hears_past_what_its_asker_saw() {
    let mail = MachineHandler::Ingress { channel: "mail".into() }.install("Mail");
    let spec = CogSpec { installs: vec![mail], budget: Budget { slice: steps(Some(1_000)), ..Budget::default() },
        ..spec_for("receives-around-work", None) };
    let mut sim = sim_of("receives-around-work", receives_around_work, mail_waiting(), Deliver::InOrder);
    let cog = sim.admit(spec);
    while arrival_of(&sim.world, "m1").is_none() {
        assert!(sim.step(), "the first message arrives");
    }
    sim.interrupt(cog, "while it computed after the first", None);
    while arrival_of(&sim.world, "m2").is_none() {
        assert!(sim.step(), "the second message arrives");
    }
    sim.run(Some(sim.carried + 20));
    assert!(interrupts(&sim.world).is_empty(), "the interrupt waiting when the second message arrived is dropped");
    assert_eq!(sim.machine.status(cog), Some(&Status::Running), "the cog computes on");

    let (first, second) = (arrival_of(&sim.world, "m1"), arrival_of(&sim.world, "m2"));
    sim.interrupt(cog, "aimed at the first", first);
    sim.run(Some(sim.carried + 20));
    assert!(interrupts(&sim.world).is_empty(), "an interrupt aimed past a row the cog has heard past is dropped");

    sim.interrupt(cog, "aimed at the second", second);
    sim.run(Some(sim.carried + 20));
    let cog_id = sim.machine.cog_id(cog).expect("the receiving cog").clone();
    assert_eq!(terminal(&sim.world.store, &cog_id), Some(Ended::Value(Datum::List(vec![
        Datum::Text("first".into()), Datum::Text("second".into()), Datum::Text("aimed at the second".into())]))));
}
```

## Checkpoints

A crash a fixed distance before a run's end, in histories of eight and of
twenty-four counts, checkpointed every four rows, tells what a resume
costs: the rows it is handed. A tampered checkpoint, and one cleared,
compare a drop and a replay; the last test sweeps every boundary with
checkpoints taken every two rows. What each shows is in
`x0k:implementation/platform/runtime-recovery`, "Checkpoints".

<a name="chunk-conf-checkpoints"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-checkpoints`</sub>

```rust {#conf-checkpoints}
/// Count by one `n` times, and end with the last count.
fn counts_up_to(heard: &[Datum], n: usize) -> ScriptStep {
    match heard.len() {
        len if len < n => ScriptStep::Call { interface: "Counter", op: "next", arg: int(1) },
        _ => ScriptStep::Finish(heard.last().cloned().unwrap_or(Datum::Null)),
    }
}

fn counts_eight(heard: &[Datum]) -> ScriptStep {
    counts_up_to(heard, 8)
}

fn counts_twenty_four(heard: &[Datum]) -> ScriptStep {
    counts_up_to(heard, 24)
}

/// A sim of `program` that checkpoints a waiting cog every `every` rows.
fn checkpointing(program: &str, run: crate::sim::ScriptFn, world: World, every: Option<u64>) -> Sim<Script> {
    let mut sim = sim_of(program, run, world, Deliver::InOrder);
    if let Some(every) = every {
        sim.machine.checkpoint_every(every);
    }
    sim
}

/// Run `program` uncrashed, then again until `back` commands before its
/// end, crash the process there: the world, the execution, and the rows
/// it held.
fn crashed_before_the_end(program: &str, run: crate::sim::ScriptFn, every: Option<u64>, back: usize)
    -> (World, crate::ids::CogId, usize) {
    let mut reference = checkpointing(program, run, counter_and_clock(), every);
    reference.admit(spec_for(program, None));
    reference.run(None);
    let mut first = checkpointing(program, run, counter_and_clock(), every);
    let cog = first.admit(spec_for(program, None));
    first.run(Some(reference.carried - back));
    let cog_id = first.machine.cog_id(cog).expect("admitted").clone();
    let rows = first.world.store.read(&cog_id).len();
    (first.crash(Crash::Process), cog_id, rows)
}

fn resumed(program: &str, run: crate::sim::ScriptFn, world: World, cog_id: crate::ids::CogId, every: Option<u64>)
    -> Sim<Script> {
    let mut again = checkpointing(program, run, world, every);
    again.open(cog_id, Budget::default());
    again.run(None);
    again
}

#[test]
fn a_resume_folds_only_the_rows_since_its_checkpoint_however_long_the_history() {
    let (world, cog_id, _) = crashed_before_the_end("counts-8", counts_eight, Some(4), 10);
    let short = resumed("counts-8", counts_eight, world, cog_id, Some(4));
    let (world, cog_id, rows) = crashed_before_the_end("counts-24", counts_twenty_four, Some(4), 10);
    let long = resumed("counts-24", counts_twenty_four, world, cog_id.clone(), Some(4));
    assert_eq!(terminal(&short.world.store, &short.world.store.cog_ids()[0]), Some(Ended::Value(int(8))));
    assert_eq!(terminal(&long.world.store, &cog_id), Some(Ended::Value(int(24))));
    assert_eq!((short.restored, long.restored), (1, 1));
    assert_eq!(short.folded, long.folded, "the same suffix folds the same rows, however long the history");
    assert!(long.folded * 4 < rows, "{} of {rows} rows folded", long.folded);
    let (world, cog_id, rows) = crashed_before_the_end("counts-24", counts_twenty_four, None, 10);
    let cold = resumed("counts-24", counts_twenty_four, world, cog_id, None);
    assert_eq!(cold.folded, rows, "without a checkpoint every row is folded");
}

#[test]
fn a_checkpoint_whose_head_does_not_match_is_dropped_and_replay_agrees() {
    let (mut world, cog_id, rows) = crashed_before_the_end("counts-24", counts_twenty_four, Some(4), 40);
    let kept = world.kept.get_mut(&cog_id).expect("a checkpoint was kept");
    kept.head = "b3:not-the-row-that-stands".into();
    let after = rows - (kept.at as usize - 1);
    let dropped = resumed("counts-24", counts_twenty_four, world, cog_id.clone(), Some(4));
    let (mut world, cog_id, _) = crashed_before_the_end("counts-24", counts_twenty_four, Some(4), 40);
    world.kept.clear();
    let replayed = resumed("counts-24", counts_twenty_four, world, cog_id.clone(), Some(4));
    assert_eq!(dropped.restored, 0);
    assert_eq!(dropped.folded, after + rows, "the checkpoint's rows, then every row");
    assert_eq!(terminal(&dropped.world.store, &cog_id), Some(Ended::Value(int(24))));
    assert_eq!(bodies(&dropped.world), bodies(&replayed.world));
    assert!(dropped.world.performed_twice("counter").is_empty());
}

#[test]
fn restored_and_replayed_resumes_request_the_same_next_effect() {
    let (world, cog_id, _) = crashed_before_the_end("counts-24", counts_twenty_four, Some(4), 40);
    let restored = resumed("counts-24", counts_twenty_four, world, cog_id.clone(), Some(4));
    let (mut world, cog_id, _) = crashed_before_the_end("counts-24", counts_twenty_four, Some(4), 40);
    world.kept.clear();
    let replayed = resumed("counts-24", counts_twenty_four, world, cog_id.clone(), Some(4));
    assert_eq!((restored.restored, replayed.restored), (1, 0));
    assert_eq!(bodies(&restored.world), bodies(&replayed.world));
    assert_eq!(restored.world.handlers["counter"].performs(), replayed.world.handlers["counter"].performs());
    assert_eq!(terminal(&restored.world.store, &cog_id), Some(Ended::Value(int(24))));
}

#[test]
fn a_crash_at_every_boundary_recovers_the_same_through_checkpoints() {
    let make = |world: World| checkpointing("counts-8", counts_eight, world, Some(2));
    let (reference, recovered) = crash_everywhere(&make, &counter_and_clock, &spec_for("counts-8", None));
    assert_eq!(reference, Ended::Value(int(8)));
    for run in &recovered {
        assert_eq!(run.ended.as_ref(), Some(&reference), "{:?}", (run.at, run.crash));
        assert!(run.world.performed_twice("counter").is_empty(), "{:?}", (run.at, run.crash));
    }
    assert!(recovered.iter().any(|run| run.restored > 0 && run.crash == Crash::Machine));
    assert!(recovered.iter().any(|run| run.restored > 0 && run.crash == Crash::Process));
}
```

## Capabilities

A cog reaches a handler only through a handle its table holds: a handle
nothing minted, or an operation its interface does not declare, is
refused, and no handler hears of it. A capability revoked after one count
refuses the next, and a crash at every boundary after the revocation's row
replays the same refusal, with the counter counting once. A newer handler
answering after a crash does not answer again what the journal recorded:
the first count is heard from its row, and the bindings on the answer
rows say which handler gave each. And values cross only in shape: a count
by a word is refused as an argument, a count answered with a number where
a string is stated is refused as an answer, both the same from every
crash; a shape the machine cannot check whole is refused at admission,
and a handle minted for one without admission, as a forged record could
carry it, lets no value past. Each schema is read once, when its handle
is minted, so a check costs the value's walk alone.
Arguments cross only within the grant's scopes: a clock read in a zone
its install's scopes do not hold is refused before the clock hears of it,
the same from every crash, while a read in scope is answered.

<a name="chunk-conf-capabilities"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-capabilities`</sub>

```rust {#conf-capabilities}
/// Issue on a handle nothing minted, and on the clock's handle an operation
/// the clock does not declare; end with what both came to.
fn reaches_past_its_table(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::IssueOn { handle: 7, op: "next", arg: int(1) },
        1 => ScriptStep::IssueOn { handle: 0, op: "next", arg: int(1) },
        2 => ScriptStep::Wait(vec![0]),
        3 => ScriptStep::Wait(vec![1]),
        _ => ScriptStep::Finish(Datum::List(heard[2..].to_vec())),
    }
}

/// What a pair a script heard says, as text.
fn said(heard: &Datum) -> String {
    format!("{heard:?}")
}

#[test]
fn a_cog_holding_no_handle_cannot_reach_a_handler() {
    let mut sim = sim_of("reaches", reaches_past_its_table, counter_and_clock(), Deliver::InOrder);
    let cog = sim.admit(CogSpec { installs: vec![clock_install()], ..spec_for("reaches", None) });
    sim.run(None);
    let Some(Status::Ended(Ended::Value(Datum::List(heard)))) = sim.machine.status(cog).cloned() else {
        panic!("{:?}", sim.machine.status(cog))
    };
    assert!(said(&heard[0]).contains("NoSuchHandle"), "{heard:?}");
    assert!(said(&heard[1]).contains("NotAnOperation"), "{heard:?}");
    assert_eq!((sim.world.performs("counter"), sim.world.performs("clock")), (0, 0));
}

/// Count, then count again; end with both answers.
fn counts_until_revoked(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 | 2 => ScriptStep::Issue { interface: "Counter", op: "next", arg: int(1) },
        1 => ScriptStep::Wait(vec![0]),
        3 => ScriptStep::Wait(vec![1]),
        _ => ScriptStep::Finish(Datum::List(vec![heard[1].clone(), heard[3].clone()])),
    }
}

/// A run of `counts_until_revoked` whose counter capability is revoked
/// once the counter has counted once, carried to `until` commands; and the
/// boundary its revocation's row was written at.
fn revoked_after_one_count(until: Option<usize>) -> (Sim<Script>, crate::ids::CogId, usize) {
    let mut sim = sim_of("revoked", counts_until_revoked, counter_and_clock(), Deliver::InOrder);
    let cog = sim.admit(spec_for("revoked", None));
    while sim.world.performs("counter") < 1 && sim.step() {}
    sim.revoke(cog, crate::ids::Handle(0));
    let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
    let written = |sim: &Sim<Script>| sim.world.store.read(&cog_id).iter()
        .any(|recorded| matches!(recorded.row.body, Body::Input(InputBody::Revoked { .. })));
    while !written(&sim) && sim.step() {}
    let revoked_at = sim.carried;
    sim.run(until);
    (sim, cog_id, revoked_at)
}

#[test]
fn a_revoked_capability_fails_at_the_next_request_and_replays_so() {
    let (reference, cog_id, revoked_at) = revoked_after_one_count(None);
    let ended = terminal(&reference.world.store, &cog_id).expect("it ends");
    let Ended::Value(Datum::List(heard)) = &ended else { panic!("{ended:?}") };
    assert_eq!(heard[0], Datum::List(vec![int(0), int(1)]), "the count issued before the revocation stands");
    assert!(said(&heard[1]).contains("Revoked"), "{heard:?}");
    assert_eq!(reference.world.performs("counter"), 1);
    for at in revoked_at..reference.carried {
        let (first, cog_id, _) = revoked_after_one_count(Some(at));
        let mut again = sim_of("revoked", counts_until_revoked, first.crash(Crash::Process), Deliver::InOrder);
        again.open(cog_id.clone(), Budget::default());
        again.run(None);
        assert_eq!(terminal(&again.world.store, &cog_id).as_ref(), Some(&ended), "{at}");
        assert_eq!(again.world.performs("counter"), 1, "{at}");
    }
}

#[test]
fn a_newer_handler_installed_after_a_crash_replays_the_recorded_answer() {
    let mut first = sim(counter_and_clock());
    let cog = first.admit(spec(true));
    let cog_id = first.machine.cog_id(cog).expect("admitted").clone();
    while first.world.store.read(&cog_id).len() < 3 && first.step() {}
    let mut world = first.crash(Crash::Process);
    world.handlers.insert("counter".into(), Box::new(crate::sim::Counter::default()));
    world.admitted = Some("sim-after-upgrade".into());
    let mut again = sim(world);
    again.open(cog_id.clone(), Budget::default());
    again.run(None);
    assert_eq!(terminal(&again.world.store, &cog_id), Some(Ended::Value(int(2))),
        "the first count is heard from its row; the newer counter counts once, from zero");
    assert_eq!(again.world.performs("counter"), 1);
    let admissions: Vec<String> = again.world.store.read(&cog_id).into_iter().filter_map(|recorded| match recorded.row.body {
        Body::EffResult(result) => result.binding.map(|binding| binding.admission),
        _ => None,
    }).collect();
    assert_eq!(admissions, ["sim", "sim-after-upgrade", "sim-after-upgrade"], "the binding is provenance");
}

/// Count by a word, then by one; end with what both came to.
fn counts_out_of_shape(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Issue { interface: "Counter", op: "next", arg: Datum::Text("one".into()) },
        1 => ScriptStep::Issue { interface: "Counter", op: "next", arg: int(1) },
        2 => ScriptStep::Wait(vec![0]),
        3 => ScriptStep::Wait(vec![1]),
        _ => ScriptStep::Finish(Datum::List(heard[2..].to_vec())),
    }
}

/// A shape's spelling: a map of text fields.
fn shape_of_texts(fields: &[(&str, &str)]) -> Datum {
    Datum::Map(fields.iter().map(|(key, value)| (key.to_string(), Datum::Text(value.to_string()))).collect())
}

#[test]
fn a_value_failing_the_interface_shape_is_refused() {
    let mut counter = counter_install(true);
    counter.shapes.insert(crate::ids::OpName("next".into()), crate::install::OpShape {
        arg: Some(shape_of_texts(&[("kind", "int")])), answer: Some(shape_of_texts(&[("kind", "text")])), ..Default::default()
    });
    let spec = CogSpec { installs: vec![counter.clone(), clock_install()], ..spec_for("unshaped", None) };
    let make = |world: World| sim_of("unshaped", counts_out_of_shape, world, Deliver::InOrder);
    let (reference, recovered) = crash_everywhere(&make, &counter_and_clock, &spec);
    let Ended::Value(Datum::List(heard)) = &reference else { panic!("{reference:?}") };
    assert!(said(&heard[0]).contains("Unshaped") && said(&heard[0]).contains("argument"), "{heard:?}");
    assert!(said(&heard[1]).contains("Unshaped") && said(&heard[1]).contains("answer"), "{heard:?}");
    for run in &recovered {
        assert_eq!(run.ended.as_ref(), Some(&reference), "{:?}", (run.at, run.crash));
        assert!(run.world.performed_twice("counter").is_empty());
    }
    let mut unchecked = counter;
    unchecked.shapes.insert(crate::ids::OpName("next".into()), crate::install::OpShape {
        arg: Some(shape_of_texts(&[("kind", "int"), ("multiple_of", "2")])), answer: None, ..Default::default()
    });
    let refused = Machine::new(vec![crate::adapter::Adapter::caps(&Script)]).admit(
        CogSpec { installs: vec![unchecked.clone()], ..spec_for("unshaped", None) });
    assert!(matches!(refused, Err(crate::machine::AdmitRefused::Install { .. })), "{refused:?}");
    let mut table = crate::install::Table::default();
    let handle = table.mint(unchecked, crate::ids::CapabilityId(1));
    let fails = table.resolve(handle)
        .and_then(|installed| installed.misfit_argument(&crate::ids::OpName("next".into()), &int(1)));
    assert!(fails.as_deref().is_some_and(|fails| fails.contains("cannot be checked whole")), "{fails:?}");
}

#[test]
fn a_shape_is_held_for_its_use_and_a_misfit_names_its_place() {
    let field = |kind: &str| Datum::Map([("shape".to_string(), shape_of_texts(&[("kind", kind)]))].into());
    let counted = Datum::Map([
        ("kind".to_string(), Datum::Text("struct".into())),
        ("fields".to_string(), Datum::Map([("by".to_string(), field("int"))].into())),
    ].into());
    let next = crate::ids::OpName("next".into());
    let mut counter = counter_install(true);
    counter.shapes.insert(next.clone(), crate::install::OpShape {
        arg: Some(counted.clone()), answer: Some(counted), ..Default::default()
    });
    assert_eq!(counter.unfit(), None);
    let mut table = crate::install::Table::default();
    let handle = table.mint(counter, crate::ids::CapabilityId(1));
    let installed = table.resolve(handle).expect("minted");
    let value = |fields: &[(&str, Datum)]| Datum::Map(fields.iter().map(|(key, value)| (key.to_string(), value.clone())).collect());
    assert_eq!(installed.misfit_argument(&next, &value(&[("by", int(1))])), None);
    assert_eq!(installed.misfit_argument(&next, &value(&[("by", Datum::Text("one".into()))])).as_deref(),
        Some("the argument: $.by is not an integer"));
    let more = value(&[("by", int(1)), ("seen", int(2))]);
    assert_eq!(installed.misfit_argument(&next, &more).as_deref(),
        Some("the argument: $.seen is not a field this shape names"), "an argument's struct is closed");
    assert_eq!(installed.misfit_answer(&next, &more), None, "an answer's struct is open");
    assert_eq!(installed.misfit_answer(&next, &value(&[("seen", int(2))])).as_deref(), Some("the answer: $.by is required"));
}

#[test]
fn a_value_failing_the_shape_its_handler_declares_is_refused_and_the_declaration_moves_no_id() {
    let next = crate::ids::OpName("next".into());
    let mut counter = counter_install(true);
    counter.shapes.insert(next.clone(), crate::install::OpShape {
        declared: crate::install::DeclaredShapes {
            arg: Some(shape_of_texts(&[("kind", "int")])), answer: Some(shape_of_texts(&[("kind", "text")])), derived_answer: None,
        },
        ..Default::default()
    });
    let spec = CogSpec { installs: vec![counter.clone(), clock_install()], ..spec_for("unshaped", None) };
    let make = |world: World| sim_of("unshaped", counts_out_of_shape, world, Deliver::InOrder);
    let (reference, recovered) = crash_everywhere(&make, &counter_and_clock, &spec);
    let Ended::Value(Datum::List(heard)) = &reference else { panic!("{reference:?}") };
    assert!(said(&heard[0]).contains("Unshaped") && said(&heard[0]).contains("argument"), "{heard:?}");
    assert!(said(&heard[1]).contains("Unshaped") && said(&heard[1]).contains("answer"), "{heard:?}");
    for run in &recovered {
        assert_eq!(run.ended.as_ref(), Some(&reference), "{:?}", (run.at, run.crash));
        assert!(run.world.performed_twice("counter").is_empty());
    }

    let id_of = |installs: Vec<crate::install::Install>| {
        let mut sim = make(counter_and_clock());
        let cog = sim.admit(CogSpec { installs, ..spec_for("unshaped", None) });
        sim.machine.cog_id(cog).expect("admitted").clone()
    };
    assert_eq!(id_of(vec![counter.clone(), clock_install()]), id_of(vec![counter_install(true), clock_install()]),
        "a handler that declares a shape moves no cog's id");

    let mut unchecked = counter;
    unchecked.shapes.get_mut(&next).expect("a shape").declared.arg = Some(shape_of_texts(&[("kind", "int"), ("multiple_of", "2")]));
    assert!(unchecked.unfit().is_some_and(|why| why.contains("declared argument")), "{:?}", unchecked.unfit());
}

/// What pins a shape in these tests: the BLAKE3 of its canonical bytes.
struct Blake3Pinner;

impl x0k_runtime_contract::shape::Pinner for Blake3Pinner {
    fn pin(&self, value: &Datum) -> Result<String, x0k_runtime_contract::shape::Unpinnable> {
        Ok(format!("b3:{}", blake3::hash(&value.to_cbor()).to_hex()))
    }
}

/// An integer that is never negative, as a Rust unsigned type spells it.
fn count_shape() -> Datum {
    Datum::Map([("kind".to_string(), Datum::Text("int".into())), ("min".to_string(), int(0))].into())
}

/// A counter whose edge writes its answers from the type spelled
/// `derived`, which it also declares, and whose program reads `reads`.
fn typed_counter(derived: Datum, reads: Datum) -> crate::install::Install {
    let mut counter = counter_install(true);
    counter.shapes.insert(crate::ids::OpName("next".into()), crate::install::OpShape {
        answer: Some(reads),
        declared: crate::install::DeclaredShapes { arg: None, answer: Some(derived.clone()), derived_answer: Some(derived) },
        ..Default::default()
    });
    counter
}

/// What the program heard of `answer`, given by hand as written from the
/// type `typed` spells, to a cog admitted with `install` on a machine that
/// pins shapes; and what the machine noticed.
fn heard_by_hand(install: crate::install::Install, answer: Datum, typed: Option<Datum>) -> (Datum, Vec<crate::machine::Notice>) {
    let spec = CogSpec { installs: vec![install], ..spec_for("vouched", None) };
    let mut sim = sim_of("vouched", counts_by_default, World::default(), Deliver::InOrder);
    sim.machine.pin_shapes_with(std::sync::Arc::new(Blake3Pinner));
    let cog = sim.admit(spec);
    sim.run(None);
    let held = sim.held().to_vec();
    assert_eq!(held.len(), 1, "the count waits for a hand");
    assert!(sim.by_hand_typed(cog, held[0].attempt, AttemptResult::Returned(answer), typed));
    sim.run(None);
    let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
    let Some(Ended::Value(Datum::List(heard))) = terminal(&sim.world.store, &cog_id) else { panic!("the cog ends with what it heard") };
    let Datum::List(waited) = &heard[0] else { panic!("a wait answers what it waited on, by its place") };
    (waited[1].clone(), sim.world.notices.clone())
}

/// Whether `notices` holds the machine's notice of a vouched answer that
/// misfit.
fn noticed_vouched(notices: &[crate::machine::Notice]) -> bool {
    notices.iter().any(|notice| matches!(notice,
        crate::machine::Notice::RefusedWhereTotal { side, .. } if *side == "answer (vouched)"))
}

#[test]
fn an_answer_written_from_a_type_total_against_its_readers_is_not_walked() {
    let reads = shape_of_texts(&[("kind", "int")]);
    let (heard, notices) = heard_by_hand(typed_counter(count_shape(), reads.clone()), int(3), Some(count_shape()));
    assert_eq!((heard, noticed_vouched(&notices)), (int(3), false));

    let lie = Datum::Text("seven".into());
    let (heard, notices) = heard_by_hand(typed_counter(count_shape(), reads), lie.clone(), Some(count_shape()));
    assert_eq!(heard, lie, "an answer the install vouches for is not walked, so nothing refuses it");
    assert_eq!(noticed_vouched(&notices), cfg!(debug_assertions),
        "a debug build walks it anyway and notices the misfit, refusing nothing");
}

#[test]
fn an_answer_a_typed_edge_writes_raw_or_from_another_type_is_walked() {
    let reads = || shape_of_texts(&[("kind", "int")]);
    let lie = Datum::Text("seven".into());
    for typed in [None, Some(shape_of_texts(&[("kind", "any")]))] {
        let (heard, notices) = heard_by_hand(typed_counter(count_shape(), reads()), int(3), typed.clone());
        assert_eq!((heard, noticed_vouched(&notices)), (int(3), false), "a fitting answer is walked and heard: {typed:?}");
        let (heard, notices) = heard_by_hand(typed_counter(count_shape(), reads()), lie.clone(), typed.clone());
        assert!(said(&heard).contains("Unshaped") && said(&heard).contains("answer"), "{typed:?}: {heard:?}");
        assert!(!noticed_vouched(&notices), "a walked answer is refused, never vouched for: {typed:?}");
    }
}

#[test]
fn an_answer_type_not_total_against_a_reader_is_walked() {
    let any = shape_of_texts(&[("kind", "any")]);
    let lie = Datum::Text("seven".into());
    let (heard, notices) = heard_by_hand(typed_counter(any.clone(), shape_of_texts(&[("kind", "int")])), lie, Some(any));
    assert!(said(&heard).contains("Unshaped") && said(&heard).contains("answer"), "{heard:?}");
    assert!(!noticed_vouched(&notices));
}

#[test]
fn the_derivation_binds_the_skip_to_its_artifact_its_type_and_its_rules() {
    use crate::install::{Derivation, Table};
    use x0k_runtime_contract::shape::{Shaped, Use, Verdict, RULES_VERSION};
    let next = crate::ids::OpName("next".into());
    let reads = shape_of_texts(&[("kind", "int")]);
    let mut counter = typed_counter(count_shape(), reads.clone());
    assert_eq!(counter.resolve(Some(&Blake3Pinner)), None);
    let resolved = counter.shapes[&next].resolved.clone().expect("resolved");
    let fingerprint = Shaped::read(&count_shape()).and_then(|shaped| shaped.compile(Use::Answer)).expect("a shape")
        .fingerprint(&Blake3Pinner).expect("pinned");
    assert_eq!(resolved.derived, Some(Derivation { artifact: "counter".into(), fingerprint, against: vec![Verdict::Total, Verdict::Total] }),
        "the evidence names the artifact and the type's fingerprint, against the declared answer and then the program's");

    let mut again = typed_counter(count_shape(), reads.clone());
    assert_eq!(again.resolve(Some(&Blake3Pinner)), None);
    assert!(again.verdicts_changed(&counter).is_empty(), "the same spellings and rules derive the same verdict");

    let vouched = |install: crate::install::Install, typed: Option<&Datum>, by: &str| {
        let mut table = Table::default();
        let handle = table.mint(install, crate::ids::CapabilityId(1));
        let binding = Binding { artifact: by.into(), interface: "pin:counter".into(), admission: "sim".into() };
        table.resolve(handle).expect("minted").answer_vouched(&next, typed, Some(&binding))
    };
    assert!(vouched(counter.clone(), Some(&count_shape()), "counter"));
    assert!(!vouched(counter.clone(), Some(&count_shape()), "counter-2"), "an answer from another artifact is walked");
    assert!(!vouched(counter.clone(), None, "counter"), "a raw answer is walked");
    let mut later = counter.clone();
    later.shapes.get_mut(&next).and_then(|shape| shape.resolved.as_mut()).expect("resolved").rules = RULES_VERSION + 1;
    assert!(!vouched(later, Some(&count_shape()), "counter"), "a derivation reached under other rules vouches for nothing");

    let mut unpinned = typed_counter(count_shape(), reads);
    assert_eq!(unpinned.resolve(None), None);
    assert_eq!(unpinned.shapes[&next].resolved.as_ref().and_then(|resolved| resolved.derived.clone()), None,
        "with nothing to pin it, no derivation is recorded");
    assert!(!vouched(unpinned, Some(&count_shape()), "counter"));
}

/// Count with nothing stated, then end with what came back.
fn counts_by_default(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Issue { interface: "Counter", op: "next", arg: Datum::Map(Default::default()) },
        1 => ScriptStep::Wait(vec![0]),
        _ => ScriptStep::Finish(Datum::List(heard[1..].to_vec())),
    }
}

#[test]
fn a_default_is_the_readers_and_no_recorded_byte_holds_it() {
    let next = crate::ids::OpName("next".into());
    let by = Datum::Map([
        ("shape".to_string(), shape_of_texts(&[("kind", "int")])),
        ("presence".to_string(), Datum::Text("default".into())),
        ("default".to_string(), int(1)),
    ].into());
    let counted = Datum::Map([
        ("kind".to_string(), Datum::Text("struct".into())),
        ("fields".to_string(), Datum::Map([("by".to_string(), by)].into())),
    ].into());
    let mut counter = counter_install(true);
    counter.shapes.insert(next, crate::install::OpShape { arg: Some(counted), ..Default::default() });
    assert_eq!(counter.unfit(), None);
    let mut sim = sim_of("defaulted", counts_by_default, counter_and_clock(), Deliver::InOrder);
    let cog = sim.admit(CogSpec { installs: vec![counter, clock_install()], ..spec_for("defaulted", None) });
    sim.run(None);
    let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
    let sent: Vec<Vec<u8>> = sim.world.store.read(&cog_id).iter().filter_map(|recorded| match &recorded.row.body {
        Body::Eff(eff) if eff.tag.op.0 == "next" => Some(eff.arg.to_cbor()),
        _ => None,
    }).collect();
    assert_eq!(sent, [Datum::Map(Default::default()).to_cbor()],
        "the argument is recorded as it was sent: the field its shape defaults is in no byte of the journal");
}

/// Count by twelve, then by one; end with what both came to.
fn counts_past_the_handlers_bound(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Issue { interface: "Counter", op: "next", arg: int(12) },
        1 => ScriptStep::Issue { interface: "Counter", op: "next", arg: int(1) },
        2 => ScriptStep::Wait(vec![0]),
        3 => ScriptStep::Wait(vec![1]),
        _ => ScriptStep::Finish(Datum::List(heard[2..].to_vec())),
    }
}

#[test]
fn an_install_resolves_its_two_sides_at_admission_and_records_what_they_came_to() {
    use crate::install::{DeclaredShapes, OpShape, Resolved};
    use x0k_runtime_contract::shape::{Verdict, RULES_VERSION};
    let next = crate::ids::OpName("next".into());
    let bounded = Datum::Map([("kind".to_string(), Datum::Text("int".into())), ("min".to_string(), int(1)), ("max".to_string(), int(8))].into());
    let shaped = |declared: Option<Datum>| {
        let mut counter = counter_install(true);
        counter.shapes.insert(next.clone(), OpShape {
            arg: Some(shape_of_texts(&[("kind", "int")])), declared: DeclaredShapes { arg: declared, answer: None, derived_answer: None }, ..Default::default()
        });
        counter
    };
    let spec = CogSpec { installs: vec![shaped(Some(bounded.clone())), clock_install()], ..spec_for("resolved", None) };
    let make = |world: World| sim_of("resolved", counts_past_the_handlers_bound, world, Deliver::InOrder);
    let (reference, recovered) = crash_everywhere(&make, &counter_and_clock, &spec);
    let Ended::Value(Datum::List(heard)) = &reference else { panic!("{reference:?}") };
    assert!(said(&heard[0]).contains("Unshaped") && said(&heard[0]).contains("$ is above its maximum"),
        "a value at the place the verdict names is refused there: {heard:?}");
    assert!(!said(&heard[1]).contains("Unshaped"), "a value outside it passes: {heard:?}");
    for run in &recovered {
        assert_eq!(run.ended.as_ref(), Some(&reference), "{:?}", (run.at, run.crash));
    }

    let admitted = |installs: Vec<crate::install::Install>| {
        let mut sim = make(counter_and_clock());
        let cog = sim.admit(CogSpec { installs, ..spec_for("resolved", None) });
        sim.run(None);
        let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
        let resolved = sim.world.store.read(&cog_id).iter().find_map(|recorded| match &recorded.row.body {
            Body::Admit(admit) => admit.installs[0].shapes.get(&next).map(|shape| shape.resolved.clone()),
            _ => None,
        }).expect("the admit row shapes the operation");
        (cog_id, resolved)
    };
    let (id, resolved) = admitted(vec![shaped(Some(bounded.clone())), clock_install()]);
    assert_eq!(resolved, Some(Resolved { rules: RULES_VERSION, arg: Some(Verdict::Partial(vec!["$".into()])), answer: None, derived: None }),
        "the admit row records the verdict and the rules it was reached under");
    assert_eq!(admitted(vec![shaped(Some(bounded)), clock_install()]), (id.clone(), resolved), "admitted again, the same verdict");
    let (plain, unresolved) = admitted(vec![shaped(None), clock_install()]);
    assert_eq!((plain, unresolved), (id, None), "a verdict moves no cog's id, and with one side unstated there is none");

    let disjoint = CogSpec { installs: vec![shaped(Some(shape_of_texts(&[("kind", "text")])))], ..spec_for("resolved", None) };
    let refused = Machine::new(vec![crate::adapter::Adapter::caps(&Script)]).admit(disjoint);
    let Err(crate::machine::AdmitRefused::Install { name, why }) = &refused else { panic!("{refused:?}") };
    assert!(name == "Counter" && why.contains("next's argument cannot cross") && why.ends_with("disjoint at $"), "{why}");
}

#[test]
fn a_refusal_where_the_recorded_verdict_says_every_value_fits_is_noticed_and_no_other_is() {
    use crate::install::{DeclaredShapes, OpShape, Resolved};
    use x0k_runtime_contract::shape::{Verdict, RULES_VERSION};
    let next = crate::ids::OpName("next".into());
    let bounded = Datum::Map([("kind".to_string(), Datum::Text("int".into())), ("min".to_string(), int(1)), ("max".to_string(), int(8))].into());
    let recorded = |verdict: Verdict| {
        let mut counter = counter_install(true);
        counter.shapes.insert(next.clone(), OpShape {
            arg: Some(shape_of_texts(&[("kind", "int")])), declared: DeclaredShapes { arg: Some(bounded.clone()), answer: None, derived_answer: None },
            resolved: Some(Resolved { rules: RULES_VERSION, arg: Some(verdict), answer: None, derived: None }), ..Default::default()
        });
        let mut table = crate::install::Table::default();
        let handle = table.mint(counter, crate::ids::CapabilityId(1));
        table.resolve(handle).expect("minted").clone()
    };
    let wrong = recorded(Verdict::Total);
    assert!(wrong.refused_where_total(&next, &int(12), true), "the handler refuses what the program may send, against a Total verdict");
    assert!(!wrong.refused_where_total(&next, &int(1), true), "a value both take");
    assert!(!wrong.refused_where_total(&next, &Datum::Text("one".into()), true), "a value the program's own shape refuses");
    assert!(!wrong.refused_where_total(&next, &int(12), false), "no verdict for the answer");
    assert!(!recorded(Verdict::Partial(vec!["$".into()])).refused_where_total(&next, &int(12), true), "a Partial verdict expects it");

    let mut sim = sim_of("resolved", counts_past_the_handlers_bound, counter_and_clock(), Deliver::InOrder);
    sim.admit(CogSpec { installs: vec![{
        let mut counter = counter_install(true);
        counter.shapes.insert(next.clone(), OpShape {
            arg: Some(shape_of_texts(&[("kind", "int")])), declared: DeclaredShapes { arg: Some(bounded), answer: None, derived_answer: None }, ..Default::default()
        });
        counter
    }, clock_install()], ..spec_for("resolved", None) });
    sim.run(None);
    assert!(sim.world.notices.is_empty(), "a refusal at a place the admission found Partial notices nothing: {:?}", sim.world.notices);
}

#[test]
fn a_re_seat_resolving_the_same_spellings_otherwise_than_recorded_is_found_and_no_other_is() {
    use crate::install::{DeclaredShapes, OpShape};
    use x0k_runtime_contract::shape::Verdict;
    let next = crate::ids::OpName("next".into());
    let bounded = Datum::Map([("kind".to_string(), Datum::Text("int".into())), ("min".to_string(), int(1)), ("max".to_string(), int(8))].into());
    let spelled = |declared: Datum| {
        let mut counter = counter_install(true);
        counter.shapes.insert(next.clone(), OpShape {
            arg: Some(shape_of_texts(&[("kind", "int")])), declared: DeclaredShapes { arg: Some(declared), answer: None, derived_answer: None }, ..Default::default()
        });
        assert_eq!(counter.resolve(None), None, "the two sides cross");
        counter
    };
    let admitted = spelled(bounded.clone());
    let came_to = admitted.shapes[&next].resolved.clone().expect("both sides are stated");
    assert!(spelled(bounded.clone()).verdicts_changed(&admitted).is_empty(), "the same spellings resolve the same");

    let mut tampered = admitted.clone();
    let recorded = tampered.shapes.get_mut(&next).and_then(|shape| shape.resolved.as_mut()).expect("resolved");
    recorded.arg = Some(match recorded.arg { Some(Verdict::Total) => Verdict::Partial(vec!["$".into()]), _ => Verdict::Total });
    let changed = tampered.verdicts_changed(&admitted);
    assert_eq!(changed.len(), 1, "a recorded verdict the admission does not reach: {changed:?}");
    assert_eq!((&changed[0].0, changed[0].2.as_ref()), (&next, Some(&came_to)), "named with what the admission came to");

    let mut older = admitted.clone();
    older.shapes.get_mut(&next).and_then(|shape| shape.resolved.as_mut()).expect("resolved").rules = came_to.rules + 1;
    assert_eq!(older.verdicts_changed(&admitted).len(), 1, "a verdict reached under other rules");

    let mut respelled = tampered.clone();
    respelled.shapes.get_mut(&next).expect("held").declared.arg = Some(shape_of_texts(&[("kind", "int")]));
    assert!(respelled.verdicts_changed(&admitted).is_empty(), "other spellings may resolve otherwise");
    let mut unshaped = tampered.clone();
    unshaped.shapes.clear();
    assert!(unshaped.verdicts_changed(&admitted).is_empty(), "an operation the recorded install states no shape for");
}

#[test]
fn a_recorded_verdict_tampered_with_is_what_recovery_holds_and_nothing_resolves_it_again() {
    use crate::install::{DeclaredShapes, OpShape};
    use x0k_runtime_contract::shape::Verdict;
    let next = crate::ids::OpName("next".into());
    let bounded = Datum::Map([("kind".to_string(), Datum::Text("int".into())), ("min".to_string(), int(1)), ("max".to_string(), int(8))].into());
    let mut counter = counter_install(true);
    counter.shapes.insert(next.clone(), OpShape {
        arg: Some(shape_of_texts(&[("kind", "int")])), declared: DeclaredShapes { arg: Some(bounded), answer: None, derived_answer: None }, ..Default::default()
    });
    let make = |world: World| sim_of("resolved", counts_past_the_handlers_bound, world, Deliver::InOrder);
    let mut first = make(counter_and_clock());
    let cog = first.admit(CogSpec { installs: vec![counter, clock_install()], ..spec_for("resolved", None) });
    first.run(None);
    let cog_id = first.machine.cog_id(cog).expect("admitted").clone();
    let reference = terminal(&first.world.store, &cog_id).expect("the cog ended");

    let mut rows = kept_elsewhere(&first.world, &cog_id);
    let mut admit = first.world.store.read(&cog_id).remove(0).row;
    let Body::Admit(body) = &mut admit.body else { panic!("the first row is the admission") };
    let recorded = body.installs[0].shapes.get_mut(&next).and_then(|shape| shape.resolved.as_mut()).expect("resolved at admission");
    assert_eq!(recorded.arg, Some(Verdict::Partial(vec!["$".into()])), "admission found the handler's bound");
    recorded.arg = Some(Verdict::Total);
    let tampered = recorded.clone();
    rows[0].row = ByteRow::new(admit.body.kind(), admit.to_datum().to_cbor());
    let mut world = counter_and_clock();
    world.store.take_in(&cog_id, rows).expect("the tampered admission is a well-formed row");

    let mut later = make(world);
    let reopened = later.open(cog_id.clone(), Budget::default());
    later.run(None);
    let held = later.machine.installs(reopened).first().and_then(|install| install.shapes.get(&next)).and_then(|shape| shape.resolved.clone());
    assert_eq!(held, Some(tampered), "recovery holds the verdict its row records and never resolves the two sides again");
    assert_eq!(terminal(&later.world.store, &cog_id), Some(reference), "and the cog stands where its rows left it");
    assert_eq!(later.world.performs("counter"), 0, "asking nothing again");
}

/// Read the clock in a zone the grant does not hold, then in one it does;
/// end with what both came to.
fn reads_outside_its_scope(heard: &[Datum]) -> ScriptStep {
    let zone = |zone: &str| Datum::Map([("zone".to_string(), Datum::Text(zone.into()))].into());
    match heard.len() {
        0 => ScriptStep::Issue { interface: "Clock", op: "now", arg: zone("home/berlin") },
        1 => ScriptStep::Issue { interface: "Clock", op: "now", arg: zone("utc") },
        2 => ScriptStep::Wait(vec![0]),
        3 => ScriptStep::Wait(vec![1]),
        _ => ScriptStep::Finish(Datum::List(heard[2..].to_vec())),
    }
}

#[test]
fn an_argument_outside_the_grants_scope_is_refused_before_a_live_edge() {
    let mut clock = clock_install();
    clock.scopes = x0k_runtime_contract::ArgumentScopes([("/service/pin:clock".to_string(),
        [("zone".to_string(), vec!["utc".to_string()])].into())].into());
    let spec = CogSpec { installs: vec![counter_install(true), clock], ..spec_for("scoped", None) };
    let make = |world: World| sim_of("scoped", reads_outside_its_scope, world, Deliver::InOrder);
    let mut sim = make(counter_and_clock());
    let cog = sim.admit(spec.clone());
    sim.run(None);
    let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
    let first = sim.world.store.read(&cog_id).iter().find(|recorded| matches!(&recorded.row.body,
        Body::Eff(eff) if said(&eff.arg).contains("home/berlin"))).expect("the read outside the scope").position;
    let outside = crate::ids::EffectName { cog_id, first };
    let reached = |world: &World| world.handlers["clock"].performs().contains_key(&outside);
    assert!(!reached(&sim.world), "the read outside the scope never reached the clock");
    assert_eq!(sim.world.performs("clock"), 1, "the read in scope did");
    let (reference, recovered) = crash_everywhere(&make, &counter_and_clock, &spec);
    let Ended::Value(Datum::List(heard)) = &reference else { panic!("{reference:?}") };
    assert!(said(&heard[0]).contains("OutsideArgumentScope") && said(&heard[0]).contains("home/berlin"), "{heard:?}");
    assert_eq!(heard[1], Datum::List(vec![int(1), int(7)]), "the read in scope heard the clock");
    for run in &recovered {
        assert_eq!(run.ended.as_ref(), Some(&reference), "{:?}", (run.at, run.crash));
        assert!(!reached(&run.world), "{:?}", (run.at, run.crash));
    }
}
```

## Machine-installed handlers

Two messages wait on a mail channel and a cog receives both. Crashed at
every boundary both ways, every run hears each once, in order, and leaves
both acknowledged; in some, a crash lost an arrival before its
acknowledgement and the sender sent it again. A cog that reads another's
journal and then counts records a reference to eight rows, and ends the
same from every crash, some of them reading the journal again. With every
commit held back, nothing leaves through egress until its row is durable.
And the machine answers its own clock, and a wake arrives as an `input`
row.

A cog that loads a seed by its pin, counts, and ends with the seed, on a
machine whose embedder keeps the seeds it loads, records the pin in the
load's row, never the seed; on one that keeps none it records the seed.
Crashed at every
boundary both ways, every resumed run reads the seed again from the
world's store and ends with the same seed. A world whose store no longer
holds the seed, or holds other bytes under its pin, stops the cog when it
resumes, naming the pin.

<a name="chunk-conf-loads"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-loads`</sub>

```rust {#conf-loads}
/// The seed a load fixture reads, and its pin.
fn fixture_seed() -> (Vec<u8>, String) {
    let seed = b"a seed held under its pin".to_vec();
    let pin = blake3::hash(&seed).to_hex().to_string();
    (seed, pin)
}

fn seed_reference(pin: &str) -> Datum {
    Datum::Reference(x0k_runtime_contract::Reference::Value { identity: pin.to_string(), format: "plan-seed".into() })
}

/// Load the fixture's seed by its pin, count, and end with the seed.
fn loads_then_counts(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Call { interface: "Load", op: "load", arg: seed_reference(&fixture_seed().1) },
        1 => ScriptStep::Call { interface: "Counter", op: "next", arg: int(1) },
        _ => ScriptStep::Finish(heard[0].clone()),
    }
}

fn seed_held() -> World {
    let mut world = counter_and_clock();
    let (seed, pin) = fixture_seed();
    world.pins.insert(pin, seed);
    world
}

/// A sim of the load fixture whose world keeps every seed it loads, by pin.
fn keeping_seeds(world: World) -> Sim<Script> {
    let mut sim = sim_of("loads", loads_then_counts, world, Deliver::InOrder);
    sim.machine.seeds_kept_by_pin();
    sim
}

fn load_spec() -> CogSpec {
    CogSpec { installs: vec![MachineHandler::Load.install("Load"), counter_install(true)], ..spec_for("loads", None) }
}

/// The outcome each load's row records, none before the cog is admitted.
fn load_rows(world: &World) -> Vec<AttemptResult> {
    let Some(cog_id) = world.store.cog_ids().into_iter().next() else { return Vec::new() };
    let rows = world.store.read(&cog_id);
    let loads: Vec<u64> = rows.iter()
        .filter(|recorded| matches!(&recorded.row.body, Body::Eff(eff) if eff.tag.op.0 == "load"))
        .map(|recorded| recorded.position).collect();
    rows.into_iter().filter_map(|recorded| match recorded.row.body {
        Body::EffResult(result) if loads.contains(&result.answers) => Some(result.outcome),
        _ => None,
    }).collect()
}

#[test]
fn a_load_is_recorded_by_its_pin_and_read_again_from_the_store_after_any_crash() {
    let (seed, pin) = fixture_seed();
    let (reference, recovered) = crash_everywhere(&keeping_seeds, &seed_held, &load_spec());
    assert_eq!(reference, Ended::Value(Datum::Bytes(seed.clone())), "the program heard the seed");
    let mut straight = keeping_seeds(seed_held());
    straight.admit(load_spec());
    straight.run(None);
    assert_eq!(load_rows(&straight.world), [AttemptResult::Returned(seed_reference(&pin))], "the row holds the pin");
    let mut keeping_none = sim_of("loads", loads_then_counts, seed_held(), Deliver::InOrder);
    keeping_none.admit(load_spec());
    keeping_none.run(None);
    assert_eq!(load_rows(&keeping_none.world), [AttemptResult::Returned(Datum::Bytes(seed.clone()))],
        "an embedder that keeps no seeds records the seed");
    for run in &recovered {
        assert_eq!(run.ended.as_ref(), Some(&reference), "{:?}", (run.at, run.crash));
        assert!(run.world.performed_twice("counter").is_empty(), "{:?}", (run.at, run.crash));
    }
}

#[test]
fn a_load_whose_seed_the_store_no_longer_holds_stops_the_cog_naming_the_pin() {
    let (_, pin) = fixture_seed();
    let lost = |pins: &mut std::collections::BTreeMap<String, Vec<u8>>| pins.clear();
    let altered = |pins: &mut std::collections::BTreeMap<String, Vec<u8>>| pins.values_mut().for_each(|seed| seed.push(0));
    for (how, change) in [("lost", &lost as &dyn Fn(&mut std::collections::BTreeMap<String, Vec<u8>>)), ("altered", &altered)] {
        let mut first = keeping_seeds(seed_held());
        let cog = first.admit(load_spec());
        while load_rows(&first.world).is_empty() {
            assert!(first.step(), "the load is answered");
        }
        let cog_id = first.machine.cog_id(cog).expect("admitted").clone();
        let mut world = first.crash(Crash::Process);
        change(&mut world.pins);
        let mut again = keeping_seeds(world);
        let cog = again.open(cog_id, Budget::default());
        again.run(None);
        assert!(matches!(again.machine.status(cog), Some(Status::Stopped(why)) if why.contains(&pin) && why.contains("no longer held")),
            "{how}: {:?}", again.machine.status(cog));
        assert_eq!(again.world.performs("counter"), 0, "{how}: the cog went no further than its record");
    }
}
```

<a name="chunk-conf-machine-handlers"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-machine-handlers`</sub>

```rust {#conf-machine-handlers}
/// Receive twice from the mail channel; end with both messages.
fn receives_twice(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 | 1 => ScriptStep::Call { interface: "Mail", op: "receive", arg: Datum::Null },
        _ => ScriptStep::Finish(Datum::List(heard.to_vec())),
    }
}

fn mail_waiting() -> World {
    let mut world = counter_and_clock();
    world.inbox.insert("mail".into(), vec![
        ("m1".into(), Datum::Text("first".into())), ("m2".into(), Datum::Text("second".into())),
    ]);
    world
}

#[test]
fn an_arrival_lost_before_its_acknowledgement_is_resent_and_heard_once() {
    let mail = MachineHandler::Ingress { channel: "mail".into() }.install("Mail");
    let spec = CogSpec { installs: vec![mail], ..spec_for("receives", None) };
    let make = |world: World| sim_of("receives", receives_twice, world, Deliver::InOrder);
    let (reference, recovered) = crash_everywhere(&make, &mail_waiting, &spec);
    assert_eq!(reference, Ended::Value(Datum::List(vec![Datum::Text("first".into()), Datum::Text("second".into())])));
    for run in &recovered {
        let at = (run.at, run.crash);
        assert_eq!(run.ended.as_ref(), Some(&reference), "{at:?}: each message heard once, in order");
        assert!(run.world.inbox["mail"].is_empty(), "{at:?}: every message acknowledged");
    }
    assert!(recovered.iter().any(|run| run.world.deliveries.values().any(|times| *times > 1)),
        "some crash lost an arrival before its acknowledgement, and the sender sent it again");
}

/// The execution `counts_twice` admitted under `spec(true)` runs as.
fn counted_cog_id() -> crate::ids::CogId {
    let admitted = spec(true);
    crate::machine::root_id(&crate::row::AdmitBody {
        program: admitted.program, adapter: admitted.adapter.into(), interpreter: admitted.interpreter,
        input: admitted.input, installs: admitted.installs, nonce: admitted.nonce, parent: None, closure: None,
        rests_on_input: admitted.rests_on_input,
    })
}

/// Read the counting cog's journal, count once; end with how many rows
/// were read and the count.
fn reads_a_journal(heard: &[Datum]) -> ScriptStep {
    match heard {
        [] => ScriptStep::Call { interface: "Journal", op: "read", arg: Datum::Text(counted_cog_id().to_string()) },
        [_] => ScriptStep::Call { interface: "Counter", op: "next", arg: int(1) },
        [Datum::List(rows), count, ..] => ScriptStep::Finish(Datum::List(vec![int(rows.len() as u64), count.clone()])),
        _ => ScriptStep::Finish(Datum::Null),
    }
}

/// A world in which the counting cog has run to its end.
fn a_journal_to_read() -> World {
    let mut counted = sim(counter_and_clock());
    counted.admit(spec(true));
    counted.run(None);
    counted.crash(Crash::Process)
}

#[test]
fn a_journal_read_records_a_reference_and_rereads_it_on_replay() {
    let installs = vec![MachineHandler::JournalRead.install("Journal"), counter_install(true)];
    let spec = CogSpec { installs, nonce: "reader".into(), ..spec_for("reads", None) };
    let make = |world: World| sim_of("reads", reads_a_journal, world, Deliver::InOrder);
    let (reference, recovered) = crash_everywhere(&make, &a_journal_to_read, &spec);
    assert_eq!(reference, Ended::Value(Datum::List(vec![int(8), int(3)])), "eight rows read; the count after two");
    for run in &recovered {
        assert_eq!(run.ended.as_ref(), Some(&reference), "{:?}", (run.at, run.crash));
    }
    let run = recovered.last().expect("crashed runs");
    let reader = run.world.store.cog_ids().into_iter().find(|cog_id| *cog_id != counted_cog_id()).expect("the reader");
    let recorded = run.world.store.read(&reader).into_iter().find_map(|recorded| match recorded.row.body {
        Body::EffResult(result) if result.answers == 1 => Some(result.outcome),
        _ => None,
    });
    let Some(AttemptResult::Returned(Datum::Map(reference_row))) = recorded else { panic!("{recorded:?}") };
    assert_eq!(reference_row.get("rows"), Some(&int(8)), "the row records a reference, not the rows");
    assert!(reference_row.contains_key("digest"));
    assert!(recovered.iter().any(|run| run.world.journal_reads > 1), "a resume read the journal again");
}

/// Send twice; end with nothing.
fn sends_twice(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Call { interface: "Out", op: "send", arg: Datum::Text("hello".into()) },
        1 => ScriptStep::Call { interface: "Out", op: "send", arg: Datum::Text("world".into()) },
        _ => ScriptStep::Finish(Datum::Null),
    }
}

#[test]
fn egress_waits_on_the_watermark() {
    let mut sim = sim_of("sends", sends_twice, counter_and_clock(), Deliver::InOrder);
    sim.defer_commits = true;
    let out = MachineHandler::Egress { channel: "out".into() }.install("Out");
    let cog = sim.admit(CogSpec { installs: vec![out], ..spec_for("sends", None) });
    let mut flushes = 0;
    loop {
        sim.run(None);
        if matches!(sim.machine.status(cog), Some(Status::Ended(_))) {
            break;
        }
        assert_eq!(sim.world.outbox.len(), flushes, "nothing leaves before its row is durable");
        sim.commit();
        flushes += 1;
        assert!(flushes < 10, "{:?}", sim.machine.status(cog));
    }
    let sent: Vec<&Datum> = sim.world.outbox.iter().map(|emitted| &emitted.value).collect();
    assert_eq!(sent, [&Datum::Text("hello".into()), &Datum::Text("world".into())]);
    assert!(sim.world.outbox.iter().all(|emitted| emitted.durable as u64 > emitted.attempt));
    assert!(sim.world.below_watermark.is_empty());
}

/// Read the machine's clock, and wake five later; end with both times.
fn wakes_later(heard: &[Datum]) -> ScriptStep {
    match heard {
        [] => ScriptStep::Call { interface: "Clock", op: "now", arg: Datum::Null },
        [Datum::Integer(now)] => ScriptStep::Call { interface: "Wake", op: "at", arg: int(now.to_u64().unwrap_or(0) + 5) },
        _ => ScriptStep::Finish(Datum::List(heard.to_vec())),
    }
}

#[test]
fn the_machine_answers_its_clock_and_a_wake_arrives_when_due() {
    let installs = vec![MachineHandler::Clock.install("Clock"), MachineHandler::Wake.install("Wake")];
    let mut sim = sim_of("wakes", wakes_later, counter_and_clock(), Deliver::InOrder);
    let cog = sim.admit(CogSpec { installs, ..spec_for("wakes", None) });
    sim.run(None);
    let Some(Status::Ended(Ended::Value(Datum::List(times)))) = sim.machine.status(cog).cloned() else {
        panic!("{:?}", sim.machine.status(cog))
    };
    let [Datum::Integer(read), Datum::Integer(woke)] = times.as_slice() else { panic!("{times:?}") };
    assert!(woke.to_u64() >= read.to_u64().map(|read| read + 5), "{times:?}");
    let kinds: Vec<&str> = sim.world.store.read(&sim.machine.cog_id(cog).expect("admitted").clone()).iter()
        .map(|recorded| recorded.row.body.kind()).collect::<Vec<_>>().into_iter().collect();
    assert_eq!(kinds, ["admit", "eff", "eff_result", "eff", "input", "terminal"], "the wake is an arrival");
}
```

A world with no clock in it holds a cog's clock read for a hand, and the
cog goes on once a hand gives the read its outcome; a hand naming an
attempt nothing holds is refused. A receive on a quiet channel listens,
and the message sent to it later is the next thing the machine hears.

A world with no counter holds the count for a hand. Crash the process
while the hand holds it, and the reopened cog does not perform it again:
recovery puts the attempt to its probe, which the hand holds in turn. A
hand that says it happened settles the effect with the result it names,
and nothing is performed again; a hand that says it did not gets one new
attempt to perform.

<a name="chunk-conf-by-hand"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-by-hand`</sub>

```rust {#conf-by-hand}
/// Count once; end with the count.
fn counts_once(heard: &[Datum]) -> ScriptStep {
    match heard {
        [] => ScriptStep::Call { interface: "Counter", op: "next", arg: int(1) },
        [count, ..] => ScriptStep::Finish(count.clone()),
    }
}

#[test]
fn after_a_crash_a_hand_holds_the_probe_and_says_whether_the_count_happened() {
    for happened in [true, false] {
        let spec = CogSpec { installs: vec![counter_install(true)], ..spec_for("once", None) };
        let mut first = sim_of("once", counts_once, World::default(), Deliver::InOrder);
        let cog = first.admit(spec.clone());
        first.run(None);
        let held = first.held().to_vec();
        assert!(held.len() == 1 && !held[0].probe, "the count waits for a hand, its row durable first");
        let cog_id = first.machine.cog_id(cog).expect("admitted").clone();
        let mut again = sim_of("once", counts_once, first.crash(Crash::Process), Deliver::InOrder);
        let cog = again.open(cog_id.clone(), spec.budget.clone());
        again.run(None);
        let probe = again.held().to_vec();
        assert!(probe.len() == 1 && probe[0].probe && probe[0].attempt == held[0].attempt,
            "recovery puts the undecided attempt to its probe: {probe:?}");
        assert!(!again.by_hand(cog, probe[0].attempt, AttemptResult::Returned(int(5))), "a probe is not performed");
        let found = if happened {
            Probed::Happened(x0k_runtime_contract::EffectResult::of(int(5)))
        } else {
            Probed::NotHappened("the hand did not count".into())
        };
        assert!(again.probed_by_hand(cog, probe[0].attempt, found));
        again.run(None);
        if !happened {
            let retry = again.held().to_vec();
            assert!(retry.len() == 1 && !retry[0].probe && retry[0].attempt > probe[0].attempt, "one more attempt");
            assert!(again.by_hand(cog, retry[0].attempt, AttemptResult::Returned(int(5))));
            again.run(None);
        }
        assert!(again.held().is_empty(), "happened: {happened}");
        assert_eq!(terminal(&again.world.store, &cog_id), Some(Ended::Value(int(5))), "happened: {happened}");
    }
}

/// Read the clock, then receive once; end with both.
fn reads_then_receives(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Call { interface: "Clock", op: "now", arg: Datum::Null },
        1 => ScriptStep::Call { interface: "Mail", op: "receive", arg: Datum::Null },
        _ => ScriptStep::Finish(Datum::List(heard.to_vec())),
    }
}

#[test]
fn a_held_attempt_waits_for_a_hand_and_a_quiet_receive_listens_for_a_send() {
    let mail = MachineHandler::Ingress { channel: "mail".into() }.install("Mail");
    let spec = CogSpec { installs: vec![clock_install(), mail], ..spec_for("hand", None) };
    let mut sim = sim_of("hand", reads_then_receives, World::default(), Deliver::InOrder);
    let cog = sim.admit(spec);
    sim.run(None);
    let held = sim.held().to_vec();
    assert_eq!(held.len(), 1, "the clock read waits for a hand: no clock is in the world");
    assert!(!sim.by_hand(cog, held[0].attempt + 1, AttemptResult::Returned(int(9))), "nothing is held there");
    assert!(sim.by_hand(cog, held[0].attempt, AttemptResult::Returned(int(9))));
    sim.run(None);
    assert!(sim.held().is_empty());
    assert!(matches!(sim.machine.status(cog), Some(Status::Waiting(_))), "the receive listens");
    sim.send("mail", "m1", Datum::Text("hello".into()));
    let first = sim.carry();
    assert!(matches!(first, Some(crate::sim::Carried::Event { event: crate::machine::Event::Arrived { .. }, .. })),
        "the message reaches the listening receive: {first:?}");
    sim.run(None);
    let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
    let both = Datum::List(vec![int(9), Datum::Text("hello".into())]);
    assert_eq!(terminal(&sim.world.store, &cog_id), Some(Ended::Value(both)));
}
```

## Children

A parent spawns `counts_twice` with its counter and clock, and joins it
through the handle the spawn answered. Crashed at every boundary both
ways, every run ends the same, with one child, started once, counting
twice; a crash after the spawn's row and before the child's starts exactly
one child on resume. A child handed the clock alone faults calling the
counter it was not handed. A parent that ends leaves its detached child
running and closes the one it kept. A child handed a handle to its parent
calls it, the parent answers and joins it, and from every crash both ways
the request is heard once and the child started once. And across a crash
the parent's and child's journals interleave in one order in which the
spawn precedes the child's admission, which precedes its end, which
precedes the join's answer.

<a name="chunk-conf-children"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-children`</sub>

```rust {#conf-children}
fn capability(handle: u32) -> Datum {
    Datum::Reference(x0k_runtime_contract::Reference::Capability(handle))
}

/// The handle a value is, when it is one.
fn handle_in(heard: &Datum) -> u32 {
    match heard {
        Datum::Reference(x0k_runtime_contract::Reference::Capability(handle)) => *handle,
        _ => u32::MAX,
    }
}

fn spawn_arg(program: &str, handles: &[u32], parent: bool, detach: bool) -> Datum {
    Datum::Map(std::collections::BTreeMap::from([
        ("program".to_string(), Datum::Text(program.into())),
        ("handles".to_string(), Datum::List(handles.iter().map(|handle| capability(*handle)).collect())),
        ("parent".to_string(), Datum::Bool(parent)),
        ("detach".to_string(), Datum::Bool(detach)),
    ]))
}

/// Spawn `counts_twice` with the counter and the clock, join it, and end
/// with how it ended.
fn spawns_a_counter(heard: &[Datum]) -> ScriptStep {
    match heard {
        [] => ScriptStep::Call { interface: "Children", op: "spawn", arg: spawn_arg("counts-twice", &[0, 1], false, false) },
        [child] => ScriptStep::CallOn { handle: handle_in(child), op: "join", arg: Datum::Null },
        [_, settled, ..] => ScriptStep::Finish(settled.clone()),
    }
}

/// Spawn `counts_twice` with the clock alone, and join it.
fn spawns_without_the_counter(heard: &[Datum]) -> ScriptStep {
    match heard {
        [] => ScriptStep::Call { interface: "Children", op: "spawn", arg: spawn_arg("counts-twice", &[1], false, false) },
        [child] => ScriptStep::CallOn { handle: handle_in(child), op: "join", arg: Datum::Null },
        [_, settled, ..] => ScriptStep::Finish(settled.clone()),
    }
}

/// Spawn a spinner detached and another attached, read the clock while
/// both start, and end without waiting for either.
fn spawns_and_leaves(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Call { interface: "Children", op: "spawn", arg: spawn_arg("spins", &[], false, true) },
        1 => ScriptStep::Call { interface: "Children", op: "spawn", arg: spawn_arg("spins", &[], false, false) },
        2 => ScriptStep::Call { interface: "Clock", op: "now", arg: Datum::Null },
        _ => ScriptStep::Finish(Datum::Null),
    }
}

/// Spawn a child handed a handle to its parent; serve the one request it
/// sends, doubling it; then join it and end with how it ended.
fn serves_its_child(heard: &[Datum]) -> ScriptStep {
    match heard {
        [] => ScriptStep::Call { interface: "Children", op: "spawn", arg: spawn_arg("asks-its-parent", &[], true, false) },
        [_] => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        [_, request] => ScriptStep::Call { interface: "Serve", op: "reply",
            arg: datum_map(&[("to", request_field(request, "from")), ("value", doubled(&request_field(request, "arg")))]) },
        [child, _, _] => ScriptStep::CallOn { handle: handle_in(child), op: "join", arg: Datum::Null },
        [_, _, _, settled, ..] => ScriptStep::Finish(settled.clone()),
    }
}

/// Ask the parent, through the handle it was handed, to double 21; end
/// with the answer.
fn asks_its_parent(heard: &[Datum]) -> ScriptStep {
    match heard {
        [] => ScriptStep::Call { interface: "Parent", op: "call", arg: int(21) },
        [answer, ..] => ScriptStep::Finish(answer.clone()),
    }
}

fn doubled(asked: &Datum) -> Datum {
    match asked {
        Datum::Integer(asked) => int(asked.to_u64().unwrap_or(0) * 2),
        _ => Datum::Null,
    }
}

fn family(world: World) -> Sim<Script> {
    let programs: [(&str, crate::sim::ScriptFn); 7] = [
        ("parent", spawns_a_counter), ("counts-twice", counts_twice), ("lacking", spawns_without_the_counter),
        ("leaves", spawns_and_leaves), ("spins", spins), ("serves-its-child", serves_its_child),
        ("asks-its-parent", asks_its_parent),
    ];
    Sim::new(Script, programs.into_iter().map(|(name, run)| (name.to_string(), run)).collect(), world)
}

fn parent_spec(program: &str) -> CogSpec {
    let installs = vec![counter_install(true), clock_install(), MachineHandler::Spawn.install("Children"),
        MachineHandler::Serve.install("Serve")];
    let budget = Budget { slice: steps(Some(10)), ..Budget::default() };
    CogSpec { program: program.into(), installs, budget, ..spec(true) }
}

fn settled_with(value: Datum) -> Ended {
    Ended::Value(Datum::Map(std::collections::BTreeMap::from([
        ("ended".to_string(), Datum::Text("value".into())), ("value".to_string(), value),
    ])))
}

/// The child's journal in `world`, beside the parent's.
fn child_rows(world: &World) -> Vec<Body> {
    let cog_id = world.store.cog_ids().into_iter().find(|cog_id| cog_id.as_str().contains('@')).expect("a child");
    world.store.read(&cog_id).into_iter().map(|recorded| recorded.row.body).collect()
}

#[test]
fn a_crash_while_a_child_works_adopts_it_instead_of_starting_another() {
    let (reference, recovered) = crash_everywhere(&family, &counter_and_clock, &parent_spec("parent"));
    assert_eq!(reference, settled_with(int(3)), "the child counted to three, and its parent joined it");
    for run in &recovered {
        let at = (run.at, run.crash);
        assert_eq!(run.ended.as_ref(), Some(&reference), "{at:?}");
        assert_eq!(run.world.store.cog_ids().len(), 2, "{at:?}: one child");
        let admits = child_rows(&run.world).iter().filter(|body| matches!(body, Body::Admit(_))).count();
        assert_eq!(admits, 1, "{at:?}: the child was started once");
        assert!(run.world.performed_twice("counter").is_empty(), "{at:?}");
        assert_eq!(run.world.performs("counter"), 2, "{at:?}");
    }
}

#[test]
fn a_crash_before_the_spawn_starts_one_child_after_resume() {
    for crash in [Crash::Process, Crash::Machine] {
        let mut first = family(counter_and_clock());
        let cog = first.admit(parent_spec("parent"));
        let cog_id = first.machine.cog_id(cog).expect("admitted").clone();
        while first.world.store.read(&cog_id).len() < 2 && first.step() {}
        assert_eq!(first.world.store.cog_ids().len(), 1, "the spawn is written; the child is not");
        let mut again = family(first.crash(crash));
        let cog = if again.world.store.read(&cog_id).is_empty() {
            again.admit(parent_spec("parent"))
        } else {
            again.open(cog_id.clone(), Budget::default())
        };
        again.run(None);
        assert_eq!(again.machine.status(cog), Some(&Status::Ended(settled_with(int(3)))), "{crash:?}");
        assert_eq!(again.world.store.cog_ids().len(), 2, "{crash:?}");
        assert_eq!(again.world.performs("counter"), 2, "{crash:?}");
    }
}

#[test]
fn a_child_reaches_only_the_handles_it_was_handed() {
    let mut sim = family(counter_and_clock());
    let cog = sim.admit(parent_spec("lacking"));
    sim.run(None);
    let Some(Status::Ended(Ended::Value(settled))) = sim.machine.status(cog).cloned() else { panic!() };
    assert!(said(&settled).contains("faulted") && said(&settled).contains("Counter"), "{settled:?}");
    assert_eq!(sim.world.performs("counter"), 0);
}

#[test]
fn a_detached_child_outlives_its_parent_and_an_attached_one_closes_with_it() {
    let mut sim = family(counter_and_clock());
    let cog = sim.admit(parent_spec("leaves"));
    sim.run(Some(400));
    assert_eq!(sim.machine.status(cog), Some(&Status::Ended(Ended::Value(Datum::Null))));
    let children: Vec<_> = sim.world.store.cog_ids().into_iter().filter(|cog_id| cog_id.as_str().contains('@')).collect();
    assert_eq!(children.len(), 2);
    let ends: Vec<Option<Ended>> = children.iter().map(|cog_id| terminal(&sim.world.store, cog_id)).collect();
    assert!(ends.contains(&None), "the detached spinner still runs: {ends:?}");
    assert!(ends.contains(&Some(Ended::Faulted("the scope that spawned it closed".into()))), "{ends:?}");
}

#[test]
fn a_parent_and_its_child_reach_each_other_through_their_handles_across_crashes() {
    let (reference, recovered) = crash_everywhere(&family, &counter_and_clock, &parent_spec("serves-its-child"));
    assert_eq!(reference, settled_with(int(42)), "the child asked its parent, and its parent joined it");
    for run in &recovered {
        let at = (run.at, run.crash);
        assert_eq!(run.ended.as_ref(), Some(&reference), "{at:?}");
        let admits = child_rows(&run.world).iter().filter(|body| matches!(body, Body::Admit(_))).count();
        assert_eq!(admits, 1, "{at:?}: the child was started once");
        let parent = run.world.store.cog_ids().into_iter().find(|cog_id| !cog_id.as_str().contains('@')).expect("parent");
        let requests = run.world.store.read(&parent).into_iter()
            .filter(|recorded| matches!(&recorded.row.body, Body::Input(InputBody::Arrival { id, .. }) if id.starts_with("invoke:")))
            .count();
        assert_eq!(requests, 1, "{at:?}: the parent heard the request once");
    }
}

#[test]
fn the_union_of_a_machines_cog_journals_has_one_order() {
    let mut first = family(counter_and_clock());
    let cog = first.admit(parent_spec("parent"));
    first.run(Some(30));
    let cog_id = first.machine.cog_id(cog).expect("admitted").clone();
    let mut again = family(first.crash(Crash::Process));
    again.open(cog_id.clone(), Budget::default());
    again.run(None);
    let store = &again.world.store;
    let mut union = Vec::new();
    for journal in store.cog_ids() {
        let rows = store.read(&journal);
        assert!(rows.windows(2).all(|pair| pair[0].row.mclock < pair[1].row.mclock), "{journal}: in order");
        union.extend(rows.into_iter().map(|recorded| (recorded.row.mclock, recorded.execution, recorded.row.body)));
    }
    union.sort_by_key(|(mclock, _, _)| *mclock);
    assert!(union.windows(2).all(|pair| pair[0].0 < pair[1].0), "no two rows of the machine share a time");
    let when = |found: &dyn Fn(&crate::ids::CogId, &Body) -> bool| union.iter()
        .find(|(_, journal, body)| found(journal, body)).map(|(mclock, _, _)| *mclock).expect("found");
    let spawned = when(&|journal, body| *journal == cog_id && matches!(body, Body::Eff(eff) if eff.tag.op.0 == "spawn"));
    let admitted = when(&|journal, body| *journal != cog_id && matches!(body, Body::Admit(_)));
    let ended = when(&|journal, body| *journal != cog_id && matches!(body, Body::Terminal(_)));
    let joined = when(&|journal, body| *journal == cog_id && matches!(body, Body::Input(InputBody::Arrival { .. })));
    assert!(spawned < admitted && admitted < ended && ended < joined, "{spawned} {admitted} {ended} {joined}");
}
```

## Calls

A client the launcher handed a handle to a server calls it with 21 and
hears 42; the server hears the call as an arrival under the client's
effect identity. Both are crashed at every boundary, both ways, and
resumed together: every run ends the same, and the server hears the
request once. A cog that knows a server's execution id but holds a handle
only to another reaches only the other; one holding nothing is refused
`NoSuchHandle`. A parent introduces two children by handing one a handle
to the other in a call, and from every crash the second reaches the
first. A child that calls its parent back, waiting on that call alone,
closes a cycle, and its wait is refused naming the parent; one that waits
on the call and its next request together is left waiting. A request asked
from outside under an id one server heard, asked again of another, is
answered by the first: with the reply it made, or, when it ended without
replying, with how it ended, which an asker still waiting when it ends is
told too. The other never hears it, in the same process and after a
restart that opens the ended servers.

<a name="chunk-conf-invocation"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-invocation`</sub>

```rust {#conf-invocation}
fn request_field(request: &Datum, name: &str) -> Datum {
    match request {
        Datum::Map(fields) => fields.get(name).cloned().unwrap_or(Datum::Null),
        _ => Datum::Null,
    }
}

fn datum_map(pairs: &[(&str, Datum)]) -> Datum {
    Datum::map(pairs.iter().map(|(name, value)| (*name, value.clone())))
}

/// Serve one request, answering it with its argument doubled; end with
/// what was asked.
fn serves_once(heard: &[Datum]) -> ScriptStep {
    match heard {
        [] => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        [request] => ScriptStep::Call { interface: "Serve", op: "reply",
            arg: datum_map(&[("to", request_field(request, "from")), ("value", doubled(&request_field(request, "arg")))]) },
        [request, ..] => ScriptStep::Finish(request_field(request, "arg")),
    }
}

/// Call the server through the handle it was installed with, with 21;
/// end with the answer.
fn calls_the_server(heard: &[Datum]) -> ScriptStep {
    match heard {
        [] => ScriptStep::Call { interface: "Server", op: "call", arg: int(21) },
        [answer, ..] => ScriptStep::Finish(answer.clone()),
    }
}

/// Knowing the server's execution and the other server's handle, call the
/// other one naming the first: an execution's id is only data.
fn names_a_server_it_holds_no_handle_to(heard: &[Datum]) -> ScriptStep {
    match heard {
        [server] => ScriptStep::Call { interface: "Other", op: "call", arg: datum_map(&[("exec", server.clone())]) },
        [_, answer, ..] => ScriptStep::Finish(answer.clone()),
        [] => ScriptStep::Finish(Datum::Null),
    }
}

/// Serve one request by calling, with 21, the handle the request carries;
/// reply with the answer.
fn calls_what_it_is_handed(heard: &[Datum]) -> ScriptStep {
    match heard {
        [] => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        [request] => ScriptStep::CallOn { handle: handle_in(&request_field(request, "arg")), op: "call", arg: int(21) },
        [request, answer] => ScriptStep::Call { interface: "Serve", op: "reply",
            arg: datum_map(&[("to", request_field(request, "from")), ("value", answer.clone())]) },
        _ => ScriptStep::Finish(Datum::Null),
    }
}

/// Spawn a doubling server and a cog that calls what it is handed; hand
/// the second a handle to the first in a call; end with the answer.
fn introduces_two_children(heard: &[Datum]) -> ScriptStep {
    match heard {
        [] => ScriptStep::Call { interface: "Children", op: "spawn", arg: spawn_arg("serves", &[], false, false) },
        [_] => ScriptStep::Call { interface: "Children", op: "spawn", arg: spawn_arg("calls-what-it-is-handed", &[], false, false) },
        [server, caller] => ScriptStep::CallOn { handle: handle_in(caller), op: "call", arg: server.clone() },
        [_, _, answer, ..] => ScriptStep::Finish(answer.clone()),
    }
}

/// Spawn a child handed a handle to its parent, and call it, waiting on
/// that call alone.
fn calls_its_child(heard: &[Datum]) -> ScriptStep {
    match heard {
        [] => ScriptStep::Call { interface: "Children", op: "spawn", arg: spawn_arg("calls-back", &[], true, false) },
        [child] => ScriptStep::CallOn { handle: handle_in(child), op: "call", arg: int(1) },
        [_, answer, ..] => ScriptStep::Finish(answer.clone()),
    }
}

/// Serve a request by calling the parent back, waiting on that call alone.
fn calls_back(heard: &[Datum]) -> ScriptStep {
    match heard {
        [] => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        [_] => ScriptStep::Call { interface: "Parent", op: "call", arg: int(2) },
        [_, answer, ..] => ScriptStep::Finish(answer.clone()),
    }
}

/// Serve a request by calling the parent back, waiting on that call and
/// on the next request together.
fn calls_back_and_listens(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        1 => ScriptStep::Issue { interface: "Parent", op: "call", arg: int(2) },
        2 => ScriptStep::Issue { interface: "Serve", op: "next", arg: Datum::Null },
        3 => ScriptStep::Wait(vec![1, 2]),
        _ => ScriptStep::Finish(Datum::Null),
    }
}

/// Like `calls_its_child`, with a child that also listens.
fn calls_its_listening_child(heard: &[Datum]) -> ScriptStep {
    match heard {
        [] => ScriptStep::Call { interface: "Children", op: "spawn", arg: spawn_arg("calls-back-and-listens", &[], true, false) },
        [child] => ScriptStep::CallOn { handle: handle_in(child), op: "call", arg: int(1) },
        [_, answer, ..] => ScriptStep::Finish(answer.clone()),
    }
}

/// Hear every request and reply to none.
fn hears_and_holds(_: &[Datum]) -> ScriptStep {
    ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null }
}

fn cog_id_of(spec: &CogSpec) -> crate::ids::CogId {
    crate::machine::root_id(&crate::row::AdmitBody {
        program: spec.program.clone(), adapter: spec.adapter.into(), interpreter: spec.interpreter.clone(),
        input: spec.input.clone(), installs: spec.installs.clone(), nonce: spec.nonce.clone(), parent: None,
        closure: None, rests_on_input: spec.rests_on_input,
    })
}

/// A server, and a client the launcher hands a handle to it.
fn server_and_client() -> (CogSpec, CogSpec) {
    let server = CogSpec { program: "serves".into(), installs: vec![MachineHandler::Serve.install("Serve")],
        nonce: "server".into(), ..spec(true) };
    let reach = MachineHandler::Cog { cog_id: cog_id_of(&server).to_string() }.install("Server");
    let client = CogSpec { program: "calls".into(), installs: vec![reach], nonce: "client".into(), ..spec(true) };
    (server, client)
}

fn cogs_calling(world: World) -> Sim<Script> {
    let programs: [(&str, crate::sim::ScriptFn); 11] = [
        ("serves", serves_once), ("calls", calls_the_server), ("names", names_a_server_it_holds_no_handle_to),
        ("calls-what-it-is-handed", calls_what_it_is_handed), ("introduces", introduces_two_children),
        ("calls-its-child", calls_its_child), ("calls-back", calls_back),
        ("calls-its-listening-child", calls_its_listening_child), ("calls-back-and-listens", calls_back_and_listens),
        ("spins", spins), ("holds", hears_and_holds),
    ];
    Sim::new(Script, programs.into_iter().map(|(name, run)| (name.to_string(), run)).collect(), world)
}

#[test]
fn an_invocation_is_one_effect_from_the_callers_eff_to_the_servers_input() {
    let (server, client) = server_and_client();
    let (server_cog_id, client_cog_id) = (cog_id_of(&server), cog_id_of(&client));
    let mut reference = cogs_calling(counter_and_clock());
    reference.admit(server.clone());
    reference.admit(client.clone());
    reference.run(None);
    assert_eq!(terminal(&reference.world.store, &client_cog_id), Some(Ended::Value(int(42))));
    let arrivals = |world: &World| world.store.read(&server_cog_id).into_iter().filter_map(|recorded| match recorded.row.body {
        Body::Input(InputBody::Arrival { id, .. }) => Some(id),
        _ => None,
    }).collect::<Vec<_>>();
    assert_eq!(arrivals(&reference.world), [format!("invoke:{client_cog_id}:1")], "the server hears the caller's effect");
    for at in 0..reference.carried {
        for crash in [Crash::Process, Crash::Machine] {
            let mut first = cogs_calling(counter_and_clock());
            first.admit(server.clone());
            first.admit(client.clone());
            first.run(Some(at));
            let mut again = cogs_calling(first.crash(crash));
            for spec in [&server, &client] {
                let cog_id = cog_id_of(spec);
                if again.world.store.read(&cog_id).is_empty() {
                    again.admit(spec.clone());
                } else {
                    again.open(cog_id, Budget::default());
                }
            }
            again.run(None);
            assert_eq!(terminal(&again.world.store, &client_cog_id), Some(Ended::Value(int(42))), "{at} {crash:?}");
            assert_eq!(terminal(&again.world.store, &server_cog_id), Some(Ended::Value(int(21))), "{at} {crash:?}");
            assert_eq!(arrivals(&again.world).len(), 1, "{at} {crash:?}: the request is heard once");
        }
    }
}

#[test]
fn a_cog_with_no_handle_to_a_target_cannot_reach_it_even_knowing_its_id() {
    let (server, _) = server_and_client();
    let other = CogSpec { nonce: "other".into(), ..server.clone() };
    let reach_other = MachineHandler::Cog { cog_id: cog_id_of(&other).to_string() }.install("Other");
    let input = Datum::Text(cog_id_of(&server).to_string());
    let knowing = CogSpec { program: "names".into(), installs: vec![reach_other], input, nonce: "knowing".into(), ..spec(true) };
    let mut sim = cogs_calling(counter_and_clock());
    let target = sim.admit(server.clone());
    sim.admit(other);
    let cog = sim.admit(knowing);
    sim.run(None);
    assert!(matches!(sim.machine.status(target), Some(Status::Waiting(_))), "the named server heard nothing");
    let Some(Status::Ended(Ended::Value(answer))) = sim.machine.status(cog).cloned() else { panic!() };
    assert_eq!(answer, Datum::Null, "the call reached the server its handle names, which doubled no number");
    let mut forging = cogs_calling(counter_and_clock());
    forging.admit(server.clone());
    let forger = forging.admit(CogSpec { program: "reaches".into(), installs: Vec::new(), nonce: "forger".into(),
        ..spec(true) });
    forging.programs.insert("reaches".into(), reaches_past_its_table);
    forging.run(None);
    let Some(Status::Ended(Ended::Value(Datum::List(heard)))) = forging.machine.status(forger).cloned() else { panic!() };
    assert!(said(&heard[0]).contains("NoSuchHandle"), "{heard:?}");
}

#[test]
fn introduction_by_a_passed_handle_lets_two_cogs_reach_each_other() {
    let installs = vec![MachineHandler::Spawn.install("Children")];
    let spec = CogSpec { program: "introduces".into(), installs, nonce: "introducer".into(), ..spec(true) };
    let (reference, recovered) = crash_everywhere(&cogs_calling, &counter_and_clock, &spec);
    assert_eq!(reference, Ended::Value(int(42)), "the second child called the first through the handle it was handed");
    for run in &recovered {
        assert_eq!(run.ended.as_ref(), Some(&reference), "{:?}", (run.at, run.crash));
    }
}

#[test]
fn a_wait_that_closes_a_cycle_is_refused_by_name() {
    let installs = vec![MachineHandler::Spawn.install("Children")];
    let mut sim = cogs_calling(counter_and_clock());
    let parent = sim.admit(CogSpec { program: "calls-its-child".into(), installs, nonce: "cycle".into(), ..spec(true) });
    sim.run(None);
    let parent_cog_id = sim.machine.cog_id(parent).expect("admitted").to_string();
    let child = sim.machine.cog_of(&crate::ids::CogId::new(format!("{parent_cog_id}@1"))).expect("the child");
    let Some(Status::Ended(Ended::Faulted(why))) = sim.machine.status(child).cloned() else {
        panic!("{:?}", sim.machine.status(child))
    };
    assert!(why.contains("Cycle") && why.contains(&parent_cog_id), "{why}");
}

#[test]
fn a_wait_on_a_cycle_member_that_also_waits_on_its_ingress_is_allowed() {
    let installs = vec![MachineHandler::Spawn.install("Children")];
    let mut sim = cogs_calling(counter_and_clock());
    let parent = sim.admit(CogSpec { program: "calls-its-listening-child".into(), installs, nonce: "listens".into(),
        ..spec(true) });
    sim.run(None);
    let parent_cog_id = sim.machine.cog_id(parent).expect("admitted").to_string();
    let child = sim.machine.cog_of(&crate::ids::CogId::new(format!("{parent_cog_id}@1"))).expect("the child");
    assert!(matches!(sim.machine.status(child), Some(Status::Waiting(on)) if on.len() == 2),
        "{:?}", sim.machine.status(child));
    assert!(matches!(sim.machine.status(parent), Some(Status::Waiting(_))));
}

#[test]
fn an_id_a_cog_heard_is_answered_by_that_cog_though_asked_of_one_standing_for_it() {
    let serving = |program: &str, nonce: &str| CogSpec { program: program.into(),
        installs: vec![MachineHandler::Serve.install("Serve")], nonce: nonce.into(), ..spec(true) };
    let (replies, holds, after) = (serving("serves", "replies"), serving("holds", "holds"), serving("serves", "after"));
    let heard = || {
        let mut sim = cogs_calling(counter_and_clock());
        sim.admit(replies.clone());
        let holding = sim.admit(holds.clone());
        sim.input(&cog_id_of(&replies), "r1", int(21), InputClass::Write);
        sim.input(&cog_id_of(&holds), "h1", int(21), InputClass::Write);
        sim.run(None);
        sim.end(holding, "superseded");
        sim.run(None);
        assert_eq!(sim.world.outcomes.get("r1"), Some(&Ok(int(42))));
        assert_eq!(sim.world.outcomes.get("h1"), Some(&Err(crate::machine::Unanswered::Ended(Ended::Closed("superseded".into())))),
            "an asker still waiting is told how the cog that heard it ended");
        sim
    };
    let restarted = || {
        let mut sim = cogs_calling(heard().crash(Crash::Process));
        for spec in [&replies, &holds] {
            sim.open(cog_id_of(spec), Budget::default());
        }
        sim.run(None);
        sim
    };
    let family = [cog_id_of(&replies), cog_id_of(&holds)];
    for (mut sim, when) in [(heard(), "in the same process"), (restarted(), "after a restart")] {
        sim.world.outcomes.clear();
        let fresh = sim.admit(after.clone());
        sim.input_of_family(&cog_id_of(&after), "r1", int(21), InputClass::Write, &family);
        sim.input_of_family(&cog_id_of(&after), "h1", int(21), InputClass::Write, &family);
        sim.run(None);
        assert_eq!(sim.world.outcomes.get("r1"), Some(&Ok(int(42))), "{when}: answered by the reply that was made");
        assert_eq!(sim.world.outcomes.get("h1"), Some(&Err(crate::machine::Unanswered::Ended(Ended::Closed("superseded".into())))),
            "{when}: answered by how the cog that heard it ended");
        assert!(matches!(sim.machine.status(fresh), Some(Status::Waiting(_))), "{when}: the new server heard neither");
        assert_eq!(terminal(&sim.world.store, &cog_id_of(&after)), None, "{when}");
    }

    // A cog that does not stand for the one that heard an id is refused it,
    // by name, and hears nothing: a caller that reused its id on another
    // cog is told so, never answered with that cog's reply.
    let other = serving("serves", "other");
    for (mut sim, when) in [(heard(), "in the same process"), (restarted(), "after a restart")] {
        sim.world.outcomes.clear();
        let fresh = sim.admit(other.clone());
        sim.input(&cog_id_of(&other), "r1", int(21), InputClass::Write);
        sim.input_of_family(&cog_id_of(&other), "h1", int(21), InputClass::Write, &[cog_id_of(&replies)]);
        sim.run(None);
        assert_eq!(sim.world.misdirected.get("r1"), Some(&(cog_id_of(&other), cog_id_of(&replies))), "{when}");
        assert_eq!(sim.world.misdirected.get("h1"), Some(&(cog_id_of(&other), cog_id_of(&holds))),
            "{when}: a family that leaves out the cog that heard it does not stand for it");
        assert!(sim.world.outcomes.is_empty(), "{when}: neither is answered another cog's outcome");
        assert!(matches!(sim.machine.status(fresh), Some(Status::Waiting(_))), "{when}: the other server heard neither");
        assert_eq!(terminal(&sim.world.store, &cog_id_of(&other)), None, "{when}");

        sim.input(&cog_id_of(&replies), "r1", int(21), InputClass::Write);
        sim.run(None);
        assert_eq!(sim.world.outcomes.get("r1"), Some(&Ok(int(42))), "{when}: given again to the cog that heard it, its reply");
    }
}

#[test]
fn an_id_given_to_one_cog_and_waiting_is_refused_to_another() {
    let serving = |nonce: &str| CogSpec { program: "holds".into(),
        installs: vec![MachineHandler::Serve.install("Serve")], nonce: nonce.into(), ..spec(true) };
    let (first, second) = (serving("first"), serving("second"));
    let mut sim = cogs_calling(counter_and_clock());
    sim.admit(first.clone());
    let later = sim.admit(second.clone());
    sim.input(&cog_id_of(&first), "w1", int(21), InputClass::Write);
    sim.input(&cog_id_of(&second), "w1", int(21), InputClass::Write);
    sim.run(None);
    assert_eq!(sim.world.misdirected.get("w1"), Some(&(cog_id_of(&second), cog_id_of(&first))));
    assert!(matches!(sim.machine.status(later), Some(Status::Waiting(_))), "the second never hears it");
}
```

## An outcome is reported once it will survive a crash

What must hold: an outcome the machine reports to a caller outside it is
never contradicted by a later process over the same journal. The caller may
act on what it was told, and giving the same input again under its id after
a crash it must be told the same, without the cog performing that turn's
effects a second time. So an outcome is reported only once the cog stands at
its next receive and the row that says so is durable, and with it every row
of the turn that settled the input.

The first check's cog reads the machine's clock for each input and replies
with the time it read, so a turn lost to a crash and made again replies
differently. It is given `a1`, and the run is stopped at every step of that
turn. Wherever the caller had already been told its outcome, the machine
loses power, keeping only durable rows. A later process opens the cog,
other callers' inputs go first so the clock has moved on, and `a1` is given
again: it is settled wherever the crash fell, and a caller told its outcome
before the crash is told the time it was told before.

The second check holds every flush back until the run commits, as a store's
flush comes after the commands that asked for it. A cog holds an input
without replying and is ended from outside. Once with the end flushed and
once without, the machine then loses power, a later process opens the cog,
and the input is given again: a caller told the cog ended is told so again,
and never finds it running.

<a name="chunk-conf-answered-durable"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-answered-durable`</sub>

```rust {#conf-answered-durable}
/// Serve inputs forever: read the clock for each, and reply with the time
/// read.
fn stamps(heard: &[Datum]) -> ScriptStep {
    match heard.len() % 3 {
        0 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        1 => ScriptStep::Call { interface: "Clock", op: "now", arg: Datum::Null },
        _ => ScriptStep::Call { interface: "Serve", op: "reply",
            arg: datum_map(&[("to", request_field(&heard[heard.len() - 2], "from")), ("value", heard[heard.len() - 1].clone())]) },
    }
}

fn stamping(world: World) -> Sim<Script> {
    let programs: [(&str, crate::sim::ScriptFn); 1] = [("stamps", stamps)];
    Sim::new(Script, programs.into_iter().map(|(name, run)| (name.to_string(), run)).collect(), world)
}

#[test]
fn an_outcome_a_caller_was_told_holds_after_the_machine_loses_power() {
    let server = CogSpec { program: "stamps".into(),
        installs: vec![MachineHandler::Serve.install("Serve"), MachineHandler::Clock.install("Clock")],
        nonce: "stamps".into(), ..spec(true) };
    let cog_id = cog_id_of(&server);
    let turn = {
        let mut reference = stamping(counter_and_clock());
        reference.admit(server.clone());
        reference.run(None);
        let start = reference.carried;
        reference.input(&cog_id, "a1", Datum::Null, InputClass::Write);
        reference.run(None);
        assert!(reference.world.outcomes.contains_key("a1"), "the reference run answers a1");
        reference.carried - start
    };
    let mut told_before_the_crash = 0;
    for at in 0..=turn {
        let mut first = stamping(counter_and_clock());
        first.admit(server.clone());
        first.run(None);
        let start = first.carried;
        first.input(&cog_id, "a1", Datum::Null, InputClass::Write);
        first.run(Some(start + at));
        let told = first.world.outcomes.get("a1").cloned();
        told_before_the_crash += usize::from(told.is_some());
        let mut again = stamping(first.crash(Crash::Machine));
        again.world.outcomes.clear();
        // A crash before the admission was flushed leaves no cog; it is admitted again.
        if again.world.store.read(&cog_id).is_empty() {
            again.admit(server.clone());
        } else {
            again.open(cog_id.clone(), Budget::default());
        }
        again.run(None);
        // Other callers go first, so a turn made again reads a later clock.
        for other in 0..8 {
            again.input(&cog_id, &format!("b{other}"), Datum::Null, InputClass::Write);
            again.run(None);
        }
        again.input(&cog_id, "a1", Datum::Null, InputClass::Write);
        again.run(None);
        let settled = again.world.outcomes.get("a1");
        assert!(settled.is_some(), "at {at}: an input given again after a crash is settled");
        if let Some(told) = told {
            assert_eq!(settled, Some(&told), "at {at}: what the caller was told holds after the crash");
        }
    }
    assert!(told_before_the_crash > 0, "the sweep reached the answer");
}

#[test]
fn a_caller_told_its_cog_ended_is_told_the_same_after_the_machine_loses_power() {
    let holds = CogSpec { program: "holds".into(), installs: vec![MachineHandler::Serve.install("Serve")],
        nonce: "holds".into(), ..spec(true) };
    let cog_id = cog_id_of(&holds);
    let mut reported_before_a_crash = 0;
    for flushed in [false, true] {
        // Flushes wait for `commit`, as the store's next flush would come later.
        let mut first = cogs_calling(counter_and_clock());
        first.defer_commits = true;
        let holding = first.admit(holds.clone());
        first.input(&cog_id, "h1", int(21), InputClass::Write);
        first.run(None);
        first.commit();
        first.run(None);
        first.end(holding, "superseded");
        first.run(None);
        if flushed {
            first.commit();
            first.run(None);
        }
        let reported = first.world.outcomes.get("h1").cloned();
        if flushed {
            assert_eq!(reported, Some(Err(crate::machine::Unanswered::Ended(Ended::Closed("superseded".into())))), "once flushed, the outcome is reported");
        }
        let Some(reported) = reported else { continue };
        reported_before_a_crash += 1;
        let mut again = cogs_calling(first.crash(Crash::Machine));
        again.world.outcomes.clear();
        again.open(cog_id.clone(), Budget::default());
        again.run(None);
        again.input(&cog_id, "h1", int(21), InputClass::Write);
        again.run(None);
        assert_eq!(again.world.outcomes.get("h1"), Some(&reported),
            "flushed {flushed}: the cog the caller was told ended has ended");
    }
    assert!(reported_before_a_crash > 0, "an outcome was reported before a crash");
}
```

### A read and a pure write wait for no more than they must

An outcome waits only for the last row of its turn a replay could not make
again. The checks' cog keeps a running total: an input of `n` adds `n` and is
replied the total after it, and an input of 0 adds nothing, a read. Flushes
are held back until the run commits, so what an outcome waited for shows.

A write whose turn performed nothing but its receive and reply is reported
once its input is flushed, and never otherwise: with no flush, a crash can
lose it, but it was never reported; flushed, it is reported, and after a
crash, other callers going first, the same input given again is told the
same total.

A read after a flushed write is reported with no flush of its own, and so is
a read after it. A read given while a write it reads is not yet flushed is
not reported; when the machine then loses power, the read given again never
shows the lost write.

<a name="chunk-conf-reads-and-pure-writes"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-reads-and-pure-writes`</sub>

```rust {#conf-reads-and-pure-writes}
/// Serve inputs forever: each adds its number to a running total, and is
/// replied the total after it; an input of 0 only reads it.
fn adds(heard: &[Datum]) -> ScriptStep {
    let Some(request) = heard.last().filter(|_| heard.len() % 2 == 1) else {
        return ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null };
    };
    let total: u64 = heard.iter().step_by(2).map(|request| match request_field(request, "arg") {
        Datum::Integer(n) => n.to_u64().unwrap_or(0),
        _ => 0,
    }).sum();
    ScriptStep::Call { interface: "Serve", op: "reply",
        arg: datum_map(&[("to", request_field(request, "from")), ("value", int(total))]) }
}

fn adding(world: World) -> Sim<Script> {
    let programs: [(&str, crate::sim::ScriptFn); 1] = [("adds", adds)];
    let mut sim = Sim::new(Script, programs.into_iter().map(|(name, run)| (name.to_string(), run)).collect(), world);
    sim.defer_commits = true;
    sim
}

fn adder() -> CogSpec {
    CogSpec { program: "adds".into(), installs: vec![MachineHandler::Serve.install("Serve")], nonce: "adds".into(),
        ..spec(true) }
}

/// A cog that adds, admitted and standing at its receive, everything so far
/// flushed: a commit flushes only what something asked to be durable, so a
/// first write, adding nothing, is settled.
fn standing_adder() -> Sim<Script> {
    let mut sim = adding(counter_and_clock());
    sim.admit(adder());
    sim.run(None);
    assert_eq!(given_and_flushed(&mut sim, "w0", 0, InputClass::Write), Some(Ok(int(0))));
    sim
}

/// The adder after `crash`, opened again (admitted, if its admission was
/// lost), with what it was told forgotten.
fn adder_after(crash: Sim<Script>) -> Sim<Script> {
    let cog_id = cog_id_of(&adder());
    let mut again = adding(crash.crash(Crash::Machine));
    again.world.outcomes.clear();
    if again.world.store.read(&cog_id).is_empty() {
        again.admit(adder());
    } else {
        again.open(cog_id, Budget::default());
    }
    again.run(None);
    again
}

/// Give `id` with `n`, of `class`, and run until the machine is idle,
/// flushing all the while: what it was told.
fn given_and_flushed(sim: &mut Sim<Script>, id: &str, n: u64, class: InputClass) -> Option<Result<Datum, crate::machine::Unanswered>> {
    sim.input(&cog_id_of(&adder()), id, int(n), class);
    sim.run(None);
    sim.commit();
    sim.run(None);
    sim.world.outcomes.get(id).cloned()
}

#[test]
fn a_pure_write_is_reported_once_its_input_is_flushed_and_holds_after_a_crash() {
    let cog_id = cog_id_of(&adder());
    let mut reported_before_a_crash = 0;
    for flushed in [false, true] {
        let mut first = standing_adder();
        first.input(&cog_id, "a1", int(5), InputClass::Write);
        first.run(None);
        if flushed {
            first.commit();
            first.run(None);
            assert_eq!(first.world.outcomes.get("a1"), Some(&Ok(int(5))), "once its input is flushed, it is reported");
        }
        let reported = first.world.outcomes.get("a1").cloned();
        let mut again = adder_after(first);
        for other in 0..8 {
            given_and_flushed(&mut again, &format!("b{other}"), 1, InputClass::Write);
        }
        let settled = given_and_flushed(&mut again, "a1", 5, InputClass::Write);
        assert!(settled.is_some(), "flushed {flushed}: the input given again is settled");
        if let Some(reported) = reported {
            reported_before_a_crash += 1;
            assert_eq!(settled, Some(reported), "flushed {flushed}: the write the caller was told of was not lost");
        }
    }
    assert_eq!(reported_before_a_crash, 1, "reported only once flushed");
}

#[test]
fn a_read_waits_for_nothing_but_a_write_it_read_that_is_not_yet_flushed() {
    let cog_id = cog_id_of(&adder());
    let mut sim = standing_adder();
    assert_eq!(given_and_flushed(&mut sim, "w1", 5, InputClass::Write), Some(Ok(int(5))));
    for read in ["r1", "r2"] {
        sim.input(&cog_id, read, int(0), InputClass::Read);
        sim.run(None);
        assert_eq!(sim.world.outcomes.get(read), Some(&Ok(int(5))), "{read} is reported with no flush of its own");
    }

    let mut first = standing_adder();
    first.input(&cog_id, "w1", int(5), InputClass::Write);
    first.run(None);
    first.input(&cog_id, "r1", int(0), InputClass::Read);
    first.run(None);
    assert_eq!(first.world.outcomes.get("r1"), None, "a read of a write not yet flushed waits for its flush");
    let mut again = adder_after(first);
    assert_eq!(given_and_flushed(&mut again, "r1", 0, InputClass::Read), Some(Ok(int(0))),
        "after the crash the read never shows the lost write");
}
```

## A read's turn does only what a query can

An input its caller declares a read holds the cog's turn to a query. The
count the cog asks while answering it is refused before the counter hears
of it; a clock read in the same turn is answered, and the cog's own receive
and reply are not held to it. The same count asked while answering a write
is counted. After a crash at every boundary from the read's giving, both
ways, with a checkpoint at every row or none, and the read given again,
the journal answers its turn's count with the same refusal, and the
counter has still counted once. The process that resumes never heard the
read: the arrival's row says its caller declared it one, and so does the
checkpoint the turn was taken in while it waited on the clock.

<a name="chunk-conf-read-turns"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-read-turns`</sub>

```rust {#conf-read-turns}
/// Serve inputs forever: each turn reads the clock and counts once, and
/// replies what the count and the clock answered. A turn is five things
/// heard: the request, the clock, the count's ticket, its answer or
/// refusal, the reply.
fn counts_in_each_turn(heard: &[Datum]) -> ScriptStep {
    let turn = heard.len() - heard.len() % 5;
    match heard.len() % 5 {
        0 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        1 => ScriptStep::Call { interface: "Clock", op: "now", arg: Datum::Null },
        2 => ScriptStep::Issue { interface: "Counter", op: "next", arg: int(1) },
        3 => match &heard[turn + 2] {
            Datum::Integer(ticket) => ScriptStep::Wait(vec![ticket.to_u64().and_then(|ticket| u32::try_from(ticket).ok()).expect("a ticket")]),
            other => ScriptStep::Finish(other.clone()),
        },
        _ => ScriptStep::Call { interface: "Serve", op: "reply", arg: datum_map(&[
            ("to", request_field(&heard[turn], "from")),
            ("value", Datum::List(vec![heard[turn + 3].clone(), heard[turn + 1].clone()])),
        ]) },
    }
}

fn counting_server() -> CogSpec {
    CogSpec { installs: vec![MachineHandler::Serve.install("Serve"), counter_install(false), clock_install()],
        nonce: "counts-in-turns".into(), ..spec_for("counts-in-turns", None) }
}

/// A sim of the counting server, checkpointing a waiting cog every
/// `every` rows.
fn counting_in_turns(world: World, every: Option<u64>) -> Sim<Script> {
    let mut sim = checkpointing("counts-in-turns", counts_in_each_turn, world, every);
    sim.defer_commits = true;
    sim
}

/// Give `id`, of `class`, to the counting server and run until the machine
/// is idle, flushing all the while: what it was told. A count waits for
/// its row's flush before it is performed, and the turn's outcome for the
/// flush of the receive after it.
fn told(sim: &mut Sim<Script>, id: &str, class: InputClass) -> Option<Result<Datum, crate::machine::Unanswered>> {
    sim.input(&cog_id_of(&counting_server()), id, int(0), class);
    sim.run(None);
    for _ in 0..4 {
        sim.commit();
        sim.run(None);
    }
    sim.world.outcomes.get(id).cloned()
}

/// The counting server, admitted, a write's count counted and flushed,
/// then the read `r1` given and the run carried to `until`; and the
/// boundary the read was given at.
fn read_given(until: Option<usize>, every: Option<u64>) -> (Sim<Script>, usize) {
    let mut sim = counting_in_turns(counter_and_clock(), every);
    sim.admit(counting_server());
    sim.run(None);
    let written = told(&mut sim, "w1", InputClass::Write).expect("the write is told");
    assert!(!said(&written.expect("a value")).contains("PastCeiling"), "a write's turn counts");
    assert_eq!(sim.world.performs("counter"), 1);
    let given = sim.carried;
    sim.input(&cog_id_of(&counting_server()), "r1", int(0), InputClass::Read);
    sim.run(until);
    (sim, given)
}

/// Whether `cog_id`'s journal records `r1` as a read and answers a count
/// issued after it with the read's ceiling.
fn refused_in_the_read_s_turn(world: &World, cog_id: &crate::ids::CogId) -> bool {
    let rows = world.store.read(cog_id);
    let Some(arrived) = rows.iter().position(|recorded| matches!(&recorded.row.body,
        Body::Input(InputBody::Arrival { id, read: true, .. }) if id == "r1")) else { return false };
    rows.iter().any(|recorded| matches!(&recorded.row.body, Body::EffResult(result)
        if result.answers > arrived as u64 && matches!(result.outcome, AttemptResult::Refused(crate::row::Refused::PastCeiling { .. }))))
}

#[test]
fn a_read_s_turn_is_refused_what_a_query_cannot_do_and_replays_so() {
    let cog_id = cog_id_of(&counting_server());
    let mut restored = 0;
    for every in [None, Some(1)] {
        let (mut reference, given) = read_given(None, every);
        reference.commit();
        reference.run(None);
        let Some(Ok(read)) = reference.world.outcomes.get("r1").cloned() else { panic!("{every:?}: the read is told") };
        let Datum::List(answers) = &read else { panic!("{read:?}") };
        assert!(said(&answers[0]).contains("PastCeiling"), "the count is refused in a read's turn: {read:?}");
        assert!(!said(&answers[1]).contains("PastCeiling"), "the clock is read in it: {read:?}");
        assert_eq!(reference.world.performs("counter"), 1, "the counter never heard the refused count");
        assert_eq!(reference.world.performs("clock"), 2, "the clock was read in both turns");
        for at in given..reference.carried {
            for crash in [Crash::Process, Crash::Machine] {
                let (first, _) = read_given(Some(at), every);
                let mut again = counting_in_turns(first.crash(crash), every);
                again.world.outcomes.clear();
                again.open(cog_id.clone(), Budget::default());
                again.run(None);
                restored += again.restored;
                told(&mut again, "r1", InputClass::Read);
                assert!(refused_in_the_read_s_turn(&again.world, &cog_id), "{every:?} {at} {crash:?}: the count is refused");
                assert_eq!(again.world.performs("counter"), 1, "{every:?} {at} {crash:?}: the count was never performed");
            }
        }
    }
    assert!(restored > 0, "some resume began from a checkpoint");
}
```

## The call whose turn issued an effect

The machine answers which call's turn issued an effect by journal position
(`x0k:implementation/platform/runtime`, "The call whose turn performed an
effect"). Three checks hold it to what it claims:

- two calls given at once to the counting server, each served in its own
  turn: every count and clock read answers the arrival of the call whose
  turn issued it, and a machine that resumed from the rows alone or from a
  checkpoint answers each the same; a count durable and not yet performed
  when the process died, on a counter the machine can ask whether it
  counted, is performed after the resume and still answers its call;
- a cog that reads the clock before its first receive, in a call's turn,
  after replying to the call, and after asking for its next call: only the
  read in the turn answers the call;
- a cog that hears call B while call A's count is still unheard: A's count
  answers A or none, and what the cog does after B arrived answers none,
  never B;
- a cog that hears B while it holds A unreplied: what it does next answers
  none, never B;
- a cog whose call faults is rolled back and starts again: what it does
  before its next receive answers none, never the call that faulted.

<a name="chunk-conf-call-turns"></a><sub>[`src/conformance/call_turns.rs`](../../crates/x0k-runtime/src/conformance/call_turns.rs) · `#conf-call-turns`</sub>

```rust {#conf-call-turns file="src/conformance/call_turns.rs"}
//! The call whose turn issued an effect, answered by journal position.
use super::*;

// Under wasm32 the suite's tests run through wasm-bindgen-test, named
// here so the glob above does not make `test` ambiguous.
#[cfg(target_arch = "wasm32")]
use wasm_bindgen_test::wasm_bindgen_test as test;

/// Each `eff` row of `cog_id`'s journal that is no receive or reply, by its
/// position, and each arrival's row by the id it heard.
fn effects_and_arrivals(sim: &Sim<Script>, cog_id: &crate::ids::CogId)
    -> (Vec<crate::ids::Position>, std::collections::BTreeMap<String, crate::ids::Position>) {
    let serve = MachineHandler::Serve.install("Serve").interface;
    let (mut effects, mut arrivals) = (Vec::new(), std::collections::BTreeMap::new());
    for recorded in sim.world.store.read(cog_id) {
        match recorded.row.body {
            Body::Eff(eff) if eff.tag.interface != serve && eff.attempt_of.is_none() => effects.push(recorded.position),
            Body::Input(InputBody::Arrival { id, .. }) => {
                arrivals.insert(id, recorded.position);
            }
            _ => {}
        }
    }
    (effects, arrivals)
}

fn ticket_of(heard: &Datum) -> u32 {
    match heard {
        Datum::Integer(ticket) => ticket.to_u64().and_then(|ticket| u32::try_from(ticket).ok()).expect("a ticket"),
        other => panic!("not a ticket: {other:?}"),
    }
}

/// Run and flush until the machine is idle and every row is durable.
fn flushed_until_idle(sim: &mut Sim<Script>) {
    for _ in 0..8 {
        sim.run(None);
        sim.commit();
    }
    sim.run(None);
}

#[test]
fn each_calls_effects_answer_its_own_call_and_a_resume_answers_the_same() {
    let cog_id = cog_id_of(&counting_server());
    for every in [None, Some(1)] {
        let mut sim = counting_in_turns(counter_and_clock(), every);
        sim.admit(counting_server());
        sim.run(None);
        sim.input(&cog_id, "w1", int(0), InputClass::Write);
        sim.input(&cog_id, "w2", int(0), InputClass::Write);
        flushed_until_idle(&mut sim);
        assert!(sim.world.outcomes.contains_key("w1") && sim.world.outcomes.contains_key("w2"), "{every:?}: both are told");
        let (effects, arrivals) = effects_and_arrivals(&sim, &cog_id);
        assert_eq!(effects.len(), 4, "{every:?}: a clock read and a count in each turn");
        let answers: Vec<_> = effects.iter().map(|first| (*first, sim.machine.call_of(&cog_id, *first))).collect();
        for (first, call) in &answers {
            let turn = arrivals.values().filter(|arrived| *arrived < first).max().copied();
            assert!(turn.is_some() && *call == turn, "{every:?}: the effect at {first} answers its turn's call {turn:?}: {call:?}");
        }
        assert_eq!(answers.iter().filter_map(|(_, call)| *call).collect::<std::collections::BTreeSet<_>>(),
            arrivals.values().copied().collect(), "{every:?}: each call's turn issued some of them");
        let mut again = counting_in_turns(sim.crash(Crash::Machine), every);
        again.open(cog_id.clone(), Budget::default());
        again.run(None);
        for (first, call) in &answers {
            assert_eq!(again.machine.call_of(&cog_id, *first), *call, "{every:?}: after a resume, the effect at {first}");
        }
    }

    // A count durable and not yet performed, on a counter that can be
    // asked whether it counted, is performed after the crash for the call
    // whose turn issued it.
    let probed = serving("counts-in-turns-probed", true);
    let cog_id = cog_id_of(&probed);
    let mut sim = checkpointing("counts-in-turns-probed", counts_in_each_turn, counter_and_clock(), None);
    sim.defer_commits = true;
    sim.admit(probed);
    sim.run(None);
    sim.input(&cog_id, "w1", int(0), InputClass::Write);
    sim.run(None);
    sim.commit();
    assert_eq!(sim.world.performs("counter"), 0, "the count is not performed before its row's flush is heard");
    let (effects, arrivals) = effects_and_arrivals(&sim, &cog_id);
    let count = *effects.last().expect("the count is issued");
    assert_eq!(sim.machine.call_of(&cog_id, count), Some(arrivals["w1"]), "the count answers w1 before the crash");
    let mut again = checkpointing("counts-in-turns-probed", counts_in_each_turn, sim.crash(Crash::Process), None);
    again.defer_commits = true;
    again.open(cog_id.clone(), Budget::default());
    flushed_until_idle(&mut again);
    assert_eq!(again.world.performs("counter"), 1, "the count is performed after the crash");
    assert_eq!(again.machine.call_of(&cog_id, count), Some(arrivals["w1"]), "and still answers w1");
}

/// Read the clock, serve one call reading the clock in its turn, reply,
/// read the clock, ask for the next call without waiting, read the clock.
fn reads_around_a_call(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 | 2 | 4 | 6 => ScriptStep::Call { interface: "Clock", op: "now", arg: Datum::Null },
        1 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        3 => ScriptStep::Call { interface: "Serve", op: "reply", arg: datum_map(&[
            ("to", request_field(&heard[1], "from")), ("value", Datum::Null)]) },
        5 => ScriptStep::Issue { interface: "Serve", op: "next", arg: Datum::Null },
        _ => ScriptStep::Finish(Datum::Null),
    }
}

/// Serve call A, count for it without waiting, ask for call B, and once B
/// arrived read the clock, hear A's count and read the clock again.
fn hears_b_while_a_counts(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        1 => ScriptStep::Issue { interface: "Counter", op: "next", arg: int(1) },
        2 => ScriptStep::Issue { interface: "Serve", op: "next", arg: Datum::Null },
        3 => ScriptStep::Wait(vec![ticket_of(&heard[2])]),
        4 | 6 => ScriptStep::Call { interface: "Clock", op: "now", arg: Datum::Null },
        5 => ScriptStep::Wait(vec![ticket_of(&heard[1])]),
        _ => ScriptStep::Finish(Datum::Null),
    }
}

/// Hear call A, then call B with A unreplied, read the clock, and reply to
/// both.
fn holds_a_and_hears_b(heard: &[Datum]) -> ScriptStep {
    let reply = |to: usize| ScriptStep::Call { interface: "Serve", op: "reply", arg: datum_map(&[
        ("to", request_field(&heard[to], "from")), ("value", Datum::Null)]) };
    match heard.len() {
        0 | 1 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        2 => ScriptStep::Call { interface: "Clock", op: "now", arg: Datum::Null },
        3 => reply(0),
        4 => reply(1),
        _ => ScriptStep::Finish(Datum::Null),
    }
}

/// Read the clock, hear a call at a receive carrying state, and fault on
/// an operation the counter does not declare. Rolled back, the program
/// starts again holding the state it carried, reads the clock, and waits
/// at its receive.
fn faults_in_a_call(heard: &[Datum]) -> ScriptStep {
    let clock = ScriptStep::Call { interface: "Clock", op: "now", arg: Datum::Null };
    let receive = ScriptStep::Call { interface: "Serve", op: "next", arg: int(0) };
    match (heard.first() == Some(&int(0)), heard.len()) {
        (true, 1) | (false, 0) => clock,
        (true, _) | (false, 1) => receive,
        (false, _) => ScriptStep::Call { interface: "Counter", op: "undeclared", arg: Datum::Null },
    }
}

fn serving(program: &str, probe: bool) -> CogSpec {
    CogSpec { installs: vec![MachineHandler::Serve.install("Serve"), counter_install(probe), clock_install()],
        nonce: program.into(), ..spec_for(program, None) }
}

#[test]
fn an_effect_outside_a_calls_turn_answers_no_call() {
    let spec = serving("reads-around-a-call", false);
    let cog_id = cog_id_of(&spec);
    let mut sim = checkpointing("reads-around-a-call", reads_around_a_call, counter_and_clock(), None);
    sim.admit(spec);
    sim.run(None);
    sim.input(&cog_id, "c1", int(0), InputClass::Write);
    flushed_until_idle(&mut sim);
    let (effects, arrivals) = effects_and_arrivals(&sim, &cog_id);
    let answers: Vec<_> = effects.iter().map(|first| sim.machine.call_of(&cog_id, *first)).collect();
    assert_eq!(answers, [None, Some(arrivals["c1"]), None, None],
        "before the first receive, in c1's turn, after the reply to c1, after the next receive");
}

#[test]
fn a_call_heard_while_an_earlier_calls_effect_is_unheard_is_answered_for_nothing() {
    let spec = serving("hears-b-while-a-counts", false);
    let cog_id = cog_id_of(&spec);
    let mut sim = checkpointing("hears-b-while-a-counts", hears_b_while_a_counts, counter_and_clock(), None);
    sim.admit(spec);
    sim.run(None);
    sim.input(&cog_id, "a", int(0), InputClass::Write);
    sim.input(&cog_id, "b", int(0), InputClass::Write);
    flushed_until_idle(&mut sim);
    let (effects, arrivals) = effects_and_arrivals(&sim, &cog_id);
    let [count, after_b, after_count] = effects[..] else { panic!("a count and two clock reads: {effects:?}") };
    assert!(arrivals["a"] < count && count < arrivals["b"] && arrivals["b"] < after_b, "{arrivals:?} {effects:?}");
    let a_count = sim.machine.call_of(&cog_id, count);
    assert!(a_count.is_none() || a_count == Some(arrivals["a"]), "A's count answers A or none: {a_count:?}");
    assert_eq!(sim.machine.call_of(&cog_id, after_b), None, "what the cog did once B arrived is not B's");
    assert_eq!(sim.machine.call_of(&cog_id, after_count), None, "nor what it did on hearing A's count");
}

#[test]
fn a_call_heard_while_an_earlier_call_is_unreplied_is_answered_for_nothing() {
    let spec = serving("holds-a-and-hears-b", false);
    let cog_id = cog_id_of(&spec);
    let mut sim = checkpointing("holds-a-and-hears-b", holds_a_and_hears_b, counter_and_clock(), None);
    sim.admit(spec);
    sim.run(None);
    sim.input(&cog_id, "a", int(0), InputClass::Write);
    sim.input(&cog_id, "b", int(0), InputClass::Write);
    flushed_until_idle(&mut sim);
    assert!(sim.world.outcomes.contains_key("a") && sim.world.outcomes.contains_key("b"), "both are told");
    let (effects, arrivals) = effects_and_arrivals(&sim, &cog_id);
    let [clock] = effects[..] else { panic!("one clock read: {effects:?}") };
    assert!(arrivals["b"] < clock, "{arrivals:?} {clock}");
    assert_eq!(sim.machine.call_of(&cog_id, clock), None, "what the cog did holding A is not B's");
}

#[test]
fn what_a_rolled_back_cog_does_before_its_next_receive_answers_no_call() {
    let spec = serving("faults-in-a-call", false);
    let cog_id = cog_id_of(&spec);
    let mut sim = checkpointing("faults-in-a-call", faults_in_a_call, counter_and_clock(), None);
    sim.admit(spec);
    sim.run(None);
    sim.input(&cog_id, "c1", int(0), InputClass::Write);
    flushed_until_idle(&mut sim);
    let rows = sim.world.store.read(&cog_id);
    let rolled = rows.iter().find(|recorded| matches!(recorded.row.body, Body::Evolve(_))).expect("the fault is rolled back").position;
    let (effects, arrivals) = effects_and_arrivals(&sim, &cog_id);
    let after: Vec<_> = effects.iter().copied().filter(|at| *at > rolled && *at > arrivals["c1"]).collect();
    let [restarted, ..] = after[..] else { panic!("the program starts again with a clock read: {effects:?}") };
    assert_eq!(sim.machine.call_of(&cog_id, restarted), None, "the restart is not c1's turn");
}
```

A write given again after a crash is told what it would have been told
however the cog resumed: from its rows, or from a checkpoint taken while
it waited at a receive. The check crashes a run at every boundary from the
write's giving, both ways, with a checkpoint at every row and with none,
and gives the write again on the machine that resumed: it is told the
total, 5, every time.

<a name="chunk-conf-told-after-resume"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-told-after-resume`</sub>

```rust {#conf-told-after-resume}
#[test]
fn a_write_given_again_after_a_resume_is_told_its_outcome_however_the_cog_resumed() {
    let cog_id = cog_id_of(&adder());
    let mut restored = 0;
    for every in [None, Some(1)] {
        let make = |world: World| {
            let mut sim = adding(world);
            if let Some(every) = every {
                sim.machine.checkpoint_every(every);
            }
            sim
        };
        let standing = || {
            let mut sim = make(counter_and_clock());
            sim.admit(adder());
            sim.run(None);
            assert_eq!(given_and_flushed(&mut sim, "w0", 0, InputClass::Write), Some(Ok(int(0))), "the admission is flushed");
            sim
        };
        let mut reference = standing();
        let given = reference.carried;
        assert_eq!(given_and_flushed(&mut reference, "w1", 5, InputClass::Write), Some(Ok(int(5))), "{every:?}");
        for at in given..reference.carried {
            for crash in [Crash::Process, Crash::Machine] {
                let mut first = standing();
                first.input(&cog_id, "w1", int(5), InputClass::Write);
                first.run(Some(at));
                let mut again = make(first.crash(crash));
                again.world.outcomes.clear();
                again.open(cog_id.clone(), Budget::default());
                again.run(None);
                restored += again.restored;
                assert_eq!(given_and_flushed(&mut again, "w1", 5, InputClass::Write), Some(Ok(int(5))),
                    "{every:?} {at} {crash:?}: the write given again is told its total");
            }
        }
    }
    assert!(restored > 0, "some resume began from a checkpoint");
}
```


A checkpoint is a fold of the rows before it, so a cog resumed from one
holds what a cog resumed from its first row holds. The check sweeps that
over every field of the cog. It crashes a run at every boundary, both ways,
under checkpoints every one to four rows. It opens the crashed world twice,
once from the kept checkpoint and once with the checkpoint dropped, and runs
each until the machine is idle. Where the first resumed from its checkpoint,
the two cogs agree field by field.

Four programs are swept, which between them write arrivals, replies,
checks and interrupts:
- the adder, given three writes, which it hears and replies to;
- the counter, which counts to eight with no input;
- the checker, which checks two effects before it waits on them;
- the counter interrupted while it computes, from its first count to its
  second, swept wherever its interrupt's row was kept.

Some fields are left out:
- Where the newest checkpoint stands, and the one being made, belong to the
  cache, not the cog.
- The clock and the capability counter are shared by every cog on the
  machine.
- The stamp on the cog's last row, and the cog's own clock, say when rows
  written after the resume were written. A replay takes more steps than a
  restore, so it stamps them later. The last row's body is compared.

<a name="chunk-conf-restore-is-fold"></a><sub>[`src/conformance/restore.rs`](../../crates/x0k-runtime/src/conformance/restore.rs) · `#conf-restore-is-fold`</sub>

```rust {#conf-restore-is-fold file="src/conformance/restore.rs"}
//! A resume from a checkpoint against one from the first row: the two
//! cogs hold the same, field by field.
use super::*;

// Under wasm32 the suite's tests run through wasm-bindgen-test, named
// here so the glob above does not make `test` ambiguous.
#[cfg(target_arch = "wasm32")]
use wasm_bindgen_test::wasm_bindgen_test as test;

/// Each field of `cog`, spelled to compare: every field but where its
/// newest checkpoint stands and the one being made, which are the cache's,
/// the clock and capability counter its machine shares, and the stamps on
/// rows written since it resumed, of which its last row's body is kept.
fn fields_of_cog(cog: &crate::machine::Cog) -> Vec<(&'static str, String)> {
    // Every field is named, so a field added to a cog is compared here, or
    // said not to be, before the sweep compiles.
    let crate::machine::Cog {
        cog_id, adapter, program, input, table, budget, set, issued, attempts, tickets, withdrawals, checks, interrupts,
        reduce_at, replay, unsettled, head, mclock: _, clock: _, spawned, closing, closure, parent, capabilities: _,
        replied, replies, reading, unreadable, unmade, observed, heard_at, interrupting, reads, served, durable, gated,
        spent, handed, status,
        snapshots, checkpoint_every, seeds_kept, checkpointed: _, last, snapshotting: _, arrivals, unacked, rereading,
        opening, evolving, start_ticket, withdrawn_answers, rests_on_input, sealing, sealed_rows, unopened, sealed_for,
    } = cog;
    vec![
        ("cog_id", format!("{:?}", cog_id)),
        ("adapter", format!("{:?}", adapter)),
        ("program", format!("{:?}", program)),
        ("input", format!("{:?}", input)),
        ("table", format!("{:?}", table)),
        ("budget", format!("{:?}", budget)),
        ("set", format!("{:?}", set)),
        ("issued", format!("{:?}", issued)),
        ("attempts", format!("{:?}", attempts)),
        ("tickets", format!("{:?}", tickets)),
        ("withdrawals", format!("{:?}", withdrawals)),
        ("checks", format!("{:?}", checks)),
        ("interrupts", format!("{:?}", interrupts)),
        ("reduce_at", format!("{:?}", reduce_at)),
        ("replay", format!("{:?}", replay)),
        ("unsettled", format!("{:?}", unsettled)),
        ("head", format!("{:?}", head)),
        ("spawned", format!("{:?}", spawned)),
        ("closing", format!("{:?}", closing)),
        ("closure", format!("{:?}", closure)),
        ("parent", format!("{:?}", parent)),
        ("replied", format!("{:?}", replied)),
        ("replies", format!("{:?}", replies)),
        ("reading", format!("{:?}", reading)),
        ("unreadable", format!("{:?}", unreadable)),
        ("unmade", format!("{:?}", unmade)),
        ("observed", format!("{:?}", observed)),
        ("heard_at", format!("{:?}", heard_at)),
        ("interrupting", format!("{:?}", interrupting)),
        ("reads", format!("{:?}", reads)),
        ("served", format!("{:?}", served)),
        ("durable", format!("{:?}", durable)),
        ("gated", format!("{:?}", gated)),
        ("spent", format!("{:?}", spent)),
        ("handed", format!("{:?}", handed)),
        ("status", format!("{:?}", status)),
        ("snapshots", format!("{:?}", snapshots)),
        ("checkpoint_every", format!("{:?}", checkpoint_every)),
        ("seeds_kept", format!("{:?}", seeds_kept)),
        ("last", format!("{:?}", last.as_ref().map(|row| &row.body))),
        ("arrivals", format!("{:?}", arrivals)),
        ("unacked", format!("{:?}", unacked)),
        ("rereading", format!("{:?}", rereading)),
        ("opening", format!("{:?}", opening)),
        ("evolving", format!("{:?}", evolving)),
        ("start_ticket", format!("{:?}", start_ticket)), ("withdrawn_answers", format!("{:?}", withdrawn_answers)),
        ("rests_on_input", format!("{:?}", rests_on_input)),
        ("sealing", format!("{:?}", sealing)),
        ("sealed_rows", format!("{:?}", sealed_rows)),
        ("unopened", format!("{:?}", unopened)),
        ("sealed_for", format!("{:?}", sealed_for)),
    ]
}

/// A program the sweep crashes: how a run of it is driven up to a crash
/// at `at` (to its end at `None`), the budget it is opened under, and
/// whether a crashed world holds a journal a resume runs to the same
/// wait.
struct Swept<'a> {
    make: &'a dyn Fn(World, u64) -> Sim<Script>,
    driven: &'a dyn Fn(&mut Sim<Script>, Option<usize>) -> crate::ids::CogSlot,
    budget: Budget,
    comparable: &'a dyn Fn(&World) -> bool,
}

/// Crash `swept` at every boundary, both ways, under checkpoints every one
/// to four rows, and open each crashed world from its checkpoint and from
/// its first row: how many resumes each cadence restored, and every field
/// on which the two cogs disagree once the machine is idle, by where the
/// run was crashed.
fn restored_against_replayed(swept: &Swept) -> (std::collections::BTreeMap<u64, usize>, Vec<String>) {
    let (mut restored, mut differ) = (std::collections::BTreeMap::new(), Vec::new());
    for every in 1..=4 {
        let mut reference = (swept.make)(counter_and_clock(), every);
        (swept.driven)(&mut reference, None);
        for at in 0..reference.carried {
            for crash in [Crash::Process, Crash::Machine] {
                let crashed = || {
                    let mut first = (swept.make)(counter_and_clock(), every);
                    let cog = (swept.driven)(&mut first, Some(at));
                    let cog_id = first.machine.cog_id(cog).expect("admitted").clone();
                    (first.crash(crash), cog_id)
                };
                let (world, cog_id) = crashed();
                if world.store.read(&cog_id).is_empty() || !world.kept.contains_key(&cog_id) || !(swept.comparable)(&world) {
                    continue;
                }
                let resumed = |world: World| {
                    let mut again = (swept.make)(world, every);
                    let cog = again.open(cog_id.clone(), swept.budget.clone());
                    again.run(Some(again.carried + 10_000));
                    again.commit();
                    again.run(Some(again.carried + 10_000));
                    (fields_of_cog(&again.machine.cogs[&cog]), again.restored)
                };
                let (from_checkpoint, used) = resumed(world);
                let (mut world, _) = crashed();
                world.kept.clear();
                let (from_first_row, _) = resumed(world);
                if used == 0 {
                    continue;
                }
                *restored.entry(every).or_insert(0) += 1;
                for ((field, held), (_, folded)) in from_checkpoint.iter().zip(&from_first_row) {
                    if held != folded {
                        differ.push(format!("every {every}, at {at}, {crash:?}: {field}: restored {held}, folded {folded}"));
                    }
                }
            }
        }
    }
    (restored, differ)
}

#[test]
fn a_cog_resumed_from_a_checkpoint_holds_what_one_resumed_from_its_first_row_holds() {
    let any = |_: &World| true;
    let adders = |world: World, every: u64| {
        let mut sim = adding(world);
        sim.defer_commits = false;
        sim.machine.checkpoint_every(every);
        sim
    };
    let adder_given = |sim: &mut Sim<Script>, at: Option<usize>| {
        let cog = sim.admit(adder());
        for (n, id) in ["w1", "w2", "w3"].into_iter().enumerate() {
            sim.input(&cog_id_of(&adder()), id, int(n as u64 + 1), InputClass::Write);
        }
        sim.run(at);
        cog
    };
    let counters = |world: World, every: u64| checkpointing("counts-8", counts_eight, world, Some(every));
    let counting = |sim: &mut Sim<Script>, at: Option<usize>| {
        let cog = sim.admit(spec_for("counts-8", None));
        sim.run(at);
        cog
    };
    let checkers = |world: World, every: u64| {
        let mut sim = sim_of("checks", checks_then_waits, world, Deliver::Shuffled(3));
        sim.machine.checkpoint_every(every);
        sim
    };
    let checking = |sim: &mut Sim<Script>, at: Option<usize>| {
        let cog = sim.admit(spec_for("checks", None));
        sim.run(at);
        cog
    };
    let interrupted = |world: World, every: u64| {
        let mut sim = sim_of("interrupted", counts_around_an_interrupt, world, Deliver::InOrder);
        sim.machine.checkpoint_every(every);
        sim
    };
    let interrupting = |sim: &mut Sim<Script>, at: Option<usize>| {
        let cog = sim.admit(interrupted_spec());
        sim.run(Some(at.map_or(BEFORE_THE_INTERRUPT, |at| at.min(BEFORE_THE_INTERRUPT))));
        if at.is_none_or(|at| at > BEFORE_THE_INTERRUPT) {
            sim.interrupt(cog, "stop", None);
            sim.run(Some(at.unwrap_or(sim.carried + 10_000)));
        }
        cog
    };
    let interrupt_kept = |world: &World| !interrupts(world).is_empty();
    let swept = [
        ("adder", Swept { make: &adders, driven: &adder_given, budget: Budget::default(), comparable: &any }),
        ("counter", Swept { make: &counters, driven: &counting, budget: Budget::default(), comparable: &any }),
        ("checker", Swept { make: &checkers, driven: &checking, budget: Budget::default(), comparable: &any }),
        ("interrupted", Swept { make: &interrupted, driven: &interrupting, budget: interrupted_spec().budget,
            comparable: &interrupt_kept }),
    ];
    let mut differ = Vec::new();
    for (program, swept) in &swept {
        let (restored, disagree) = restored_against_replayed(swept);
        assert_eq!(restored.keys().copied().collect::<Vec<_>>(), (1..=4).collect::<Vec<u64>>(),
            "the {program} restored under each cadence: {restored:?}");
        differ.extend(disagree.into_iter().map(|disagreed| format!("{program}: {disagreed}")));
    }
    assert!(differ.is_empty(), "{} disagreements:\n{}", differ.len(), differ.join("\n"));
}
```


## Answers recorded as references

A read answered by reference is recorded as its reference, and heard the
same on every resume. The checks run a program over the sim's ledger. It
adds an entry, reads, adds another, reads again, and ends with both
reads. Between them its reads see one entry, then two.
- Crashed at every boundary, both ways, with checkpoints every row, every
  two rows, and none, every run ends with the same two reads. Nothing is
  added twice. No row but the terminal, which holds the program's own
  value, and no checkpoint's fold holds a ledger entry's bytes. A resume
  can hear an answer recorded before its crash only by reading its
  reference again, so a run that ends at all has read it again.
- A second program issues a read and waits on two adds before it hears
  the read, so a checkpoint taken at the second holds the read's answer
  arrived and unheard, as its reference. Crashed at every boundary with a
  checkpoint at every row, every run whose journal kept the read ends with
  what the read answered, and some begin from such a checkpoint. A read
  whose row a crash lost is asked again, and may see a later add.
- A ledger that reads again otherwise than it first read stops the cog,
  naming the row and why. So does one that cannot read the reference
  again.
- A handler that names no reference beside an answer by reference fails
  the read, naming the operation.
- Only a read can say it is answered by reference, and an install that
  says so spells it and reads it back. An install that does not spells as
  before.
- A serving cog whose receive carries no state answers each call with a
  ledger read. With checkpoints due only every 64 rows, it is checkpointed
  at its receive after each of four calls, well short of 64 rows, and
  never mid-call. A resume after the fourth begins from that checkpoint
  and reads nothing again, and the cog serves on.

<a name="chunk-conf-by-reference"></a><sub>[`src/conformance/by_reference.rs`](../../crates/x0k-runtime/src/conformance/by_reference.rs) · `#conf-by-reference` · assembles [conformance-by-reference-no-checkpoint](#chunk-conformance-by-reference-no-checkpoint) · [conformance-by-reference-row-less](#chunk-conformance-by-reference-row-less)</sub>

```rust {#conf-by-reference file="src/conformance/by_reference.rs"}
//! Answers recorded as references: a read answered by reference is
//! journaled as its reference and heard the same on every resume.
use super::*;

// Under wasm32 the suite's tests run through wasm-bindgen-test, named
// here so the glob above does not make `test` ambiguous.
#[cfg(target_arch = "wasm32")]
use wasm_bindgen_test::wasm_bindgen_test as test;

/// Add, read, add, read: end with both reads.
fn reads_a_ledger(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 | 2 => ScriptStep::Call { interface: "Ledger", op: "add", arg: Datum::Null },
        1 | 3 => ScriptStep::Call { interface: "Ledger", op: "read", arg: Datum::Null },
        _ => ScriptStep::Finish(Datum::List(vec![heard[1].clone(), heard[3].clone()])),
    }
}

/// Add; issue a read; add twice, waiting on each; then wait on the read and
/// end with what it answered. The read's answer arrives while the cog
/// waits on the first of those adds, so the wait on the second, and a
/// checkpoint taken there, find it arrived and unheard.
fn issues_a_ledger_read(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 | 2 | 3 => ScriptStep::Call { interface: "Ledger", op: "add", arg: Datum::Null },
        1 => ScriptStep::Issue { interface: "Ledger", op: "read", arg: Datum::Null },
        4 => ScriptStep::Wait(vec![1]),
        _ => ScriptStep::Finish(heard[4].clone()),
    }
}

fn ledger_spec_of(program: &str) -> CogSpec {
    CogSpec { program: program.into(), ..ledger_spec() }
}

fn ledger_spec() -> CogSpec {
    CogSpec { program: "reads-ledger".into(), installs: vec![crate::sim::ledger_install()], nonce: "ledger".into(),
        ..spec(true) }
}

fn ledger_world() -> World {
    World::default().handler("ledger", crate::sim::Ledger::default(), true)
}

fn ledger_entry(n: usize) -> Datum {
    Datum::Text(format!("{}{n}", crate::sim::LEDGER_ENTRY))
}

/// What the ledger program ends with: one entry read, then two.
fn both_reads() -> Ended {
    Ended::Value(Datum::List(vec![Datum::List(vec![ledger_entry(0)]), Datum::List(vec![ledger_entry(0), ledger_entry(1)])]))
}

fn reading_ledgers(every: Option<u64>) -> impl Fn(World) -> Sim<Script> {
    move |world: World| {
        let programs: [(&str, crate::sim::ScriptFn); 11] = [("reads-ledger", reads_a_ledger),
            ("issues-a-ledger-read", issues_a_ledger_read), ("serves-ledger-reads", serves_ledger_reads),
            ("counts-its-calls", counts_its_calls), ("tells-the-time-first", tells_the_time_first),
            ("serves-from-its-receive", serves_from_its_receive), ("wakes-before-its-receive", wakes_before_its_receive),
            ("replies-late", replies_to_its_first_call_late), ("withdraws-after-its-receive", withdraws_after_its_receive),
            ("serves-two-reads", serves_two_ledger_reads), ("nests-a-turn", nests_a_turn)];
        let mut sim = Sim::new(Script, programs.into_iter().map(|(name, run)| (name.to_string(), run)).collect(), world);
        if let Some(every) = every {
            sim.machine.checkpoint_every(every);
        }
        sim
    }
}

/// Whether anything `world` keeps of the cog, but its terminal, holds a
/// ledger entry's bytes.
fn keeps_an_entry(world: &World) -> bool {
    let held = |spelled: String| spelled.contains(crate::sim::LEDGER_ENTRY);
    bodies(world).iter().filter(|body| !matches!(body, Body::Terminal(_))).any(|body| held(format!("{body:?}")))
        || world.kept.values().any(|kept| held(format!("{:?}", kept.fold)))
}

#[test]
fn an_answer_by_reference_is_recorded_as_its_reference_and_heard_the_same_after_any_crash() {
    let mut restored = 0;
    for every in [None, Some(1), Some(2)] {
        let make = reading_ledgers(every);
        let (reference, recovered) = crash_everywhere(&make, &ledger_world, &ledger_spec());
        assert_eq!(reference, both_reads(), "{every:?}");
        for run in &recovered {
            let at = (every, run.at, run.crash);
            assert_eq!(run.ended.as_ref(), Some(&both_reads()), "{at:?}: {:?}", run.status);
            assert!(run.world.performed_twice("ledger").is_empty(), "{at:?}: an add performed twice");
            assert!(!keeps_an_entry(&run.world), "{at:?}: an entry's bytes are kept: {:?}", bodies(&run.world));
            restored += run.restored;
        }
    }
    assert!(restored > 0, "some resume began from a checkpoint");
}

/// Whether `checkpoint`'s set holds an answer by reference arrived and not
/// yet heard, held as its row records it.
fn holds_an_unheard_reference(checkpoint: &crate::checkpoint::Checkpoint) -> bool {
    let Datum::Map(fold) = &checkpoint.fold else { return false };
    let Some(Datum::List(set)) = fold.get("set") else { return false };
    set.iter().any(|entry| matches!(entry, Datum::Map(entry)
        if entry.get("stands") == Some(&Datum::Text("arrived".into())) && format!("{:?}", entry.get("outcome")).contains("digest")))
}

#[test]
fn an_answer_by_reference_a_checkpoint_holds_unheard_is_read_again_before_the_cog_hears_it() {
    let make = reading_ledgers(Some(1));
    let spec = ledger_spec_of("issues-a-ledger-read");
    let cog_id = cog_id_of(&spec);
    let mut reference = make(ledger_world());
    reference.admit(spec.clone());
    reference.run(None);
    let ended = terminal(&reference.world.store, &cog_id).expect("the reference run ends");
    assert!(format!("{ended:?}").contains(crate::sim::LEDGER_ENTRY), "the read answered an entry: {ended:?}");
    let mut from_unheard = 0;
    for at in 0..reference.carried {
        for crash in [Crash::Process, Crash::Machine] {
            let mut first = make(ledger_world());
            first.admit(spec.clone());
            first.run(Some(at));
            let world = first.crash(crash);
            if world.store.read(&cog_id).is_empty() {
                continue;
            }
            let unheard = world.kept.get(&cog_id).is_some_and(holds_an_unheard_reference);
            // A read whose row the crash lost is asked again, and may see a later add.
            let recorded = bodies(&world).iter().any(|body| matches!(body, Body::EffResult(result)
                if format!("{:?}", result.outcome).contains("digest")));
            let mut again = make(world);
            let cog = again.open(cog_id.clone(), Budget::default());
            again.run(None);
            let resumed = terminal(&again.world.store, &cog_id);
            assert!(resumed.is_some(), "{at} {crash:?}: {:?}", again.machine.status(cog));
            if recorded {
                assert_eq!(resumed, Some(ended.clone()), "{at} {crash:?}: the recorded read is heard as it was");
            }
            assert!(!keeps_an_entry(&again.world), "{at} {crash:?}: an entry's bytes are kept");
            from_unheard += usize::from(unheard && again.restored > 0);
        }
    }
    assert!(from_unheard > 0, "some resume began from a checkpoint that held the read unheard");
}


/// A ledger run crashed at the last boundary before its terminal row is
/// written, and opened again over `ledger` in place of the one that
/// answered.
fn reopened_over(ledger: crate::sim::Ledger) -> (Sim<Script>, crate::ids::CogSlot) {
    let make = reading_ledgers(None);
    let mut reference = make(ledger_world());
    reference.admit(ledger_spec());
    reference.run(None);
    let mut world = (0..reference.carried).rev().find_map(|at| {
        let mut first = make(ledger_world());
        first.admit(ledger_spec());
        first.run(Some(at));
        let world = first.crash(Crash::Process);
        (!bodies(&world).iter().any(|body| matches!(body, Body::Terminal(_)))).then_some(world)
    }).expect("a boundary before the terminal");
    let cog_id = cog_id_of(&ledger_spec());
    world.handlers.insert("ledger".into(), Box::new(ledger));
    let mut again = make(world);
    let cog = again.open(cog_id, Budget::default());
    again.run(None);
    (again, cog)
}

#[test]
fn an_answer_that_reads_again_otherwise_or_not_at_all_stops_the_cog_naming_its_row() {
    let held = crate::sim::Ledger { entries: vec![ledger_entry(0), ledger_entry(1)], ..Default::default() };
    let (again, cog) = reopened_over(crate::sim::Ledger { misreads: true, ..held.clone() });
    assert!(matches!(crate::sim::status_of(&again, cog), Some(Status::Stopped(why)) if why.contains("is not the answer it was")),
        "{:?}", crate::sim::status_of(&again, cog));
    let (again, cog) = reopened_over(crate::sim::Ledger::default());
    assert!(matches!(crate::sim::status_of(&again, cog), Some(Status::Stopped(why)) if why.contains("could not be read again")),
        "{:?}", crate::sim::status_of(&again, cog));
    let (again, cog) = reopened_over(held);
    assert_eq!(crate::sim::status_of(&again, cog), Some(Status::Ended(both_reads())), "the ledger as it was reads the same");
}

#[test]
fn an_answer_by_reference_whose_handler_names_no_reference_fails_naming_its_operation() {
    let world = World::default().handler("ledger", crate::sim::Clock::default(), true);
    let mut sim = reading_ledgers(None)(world);
    sim.admit(ledger_spec());
    sim.run(None);
    let failed = bodies(&sim.world).into_iter().find_map(|body| match body {
        Body::EffResult(result) => match result.outcome {
            AttemptResult::Failed(failure) => Some(format!("{failure:?}")),
            _ => None,
        },
        _ => None,
    });
    assert!(failed.as_ref().is_some_and(|why| why.contains("read is declared answered by reference")), "{failed:?}");
}

#[test]
fn only_a_read_is_answered_by_reference_and_an_install_spells_it_only_where_it_says_so() {
    use x0k_runtime_contract::{Declaration, EffectCeiling, Inconsistent};
    assert_eq!(Declaration::consequential(EffectCeiling::NonIdempotent, true).and_then(Declaration::answered_by_reference),
        Err(Inconsistent::ByReferenceNotARead));
    let install = crate::sim::ledger_install();
    let spelled = crate::row_datum::spell_install(&install);
    assert_eq!(crate::row_datum::read_install(&spelled).expect("reads back"), install);
    assert!(format!("{spelled:?}").contains("by_reference"));
    assert!(!format!("{:?}", crate::row_datum::spell_install(&crate::sim::counter_install(true))).contains("answered"),
        "an install that says nothing of references spells as before");
}

/// Serve inputs forever: answer each with a ledger read. Its receive
/// carries no state, as a carried cell's does.
fn serves_ledger_reads(heard: &[Datum]) -> ScriptStep {
    match heard.len() % 3 {
        0 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        1 => ScriptStep::Call { interface: "Ledger", op: "read", arg: Datum::Null },
        _ => ScriptStep::Call { interface: "Serve", op: "reply",
            arg: datum_map(&[("to", request_field(&heard[heard.len() - 2], "from")), ("value", heard[heard.len() - 1].clone())]) },
    }
}

#[test]
fn a_serving_cog_that_reads_by_reference_is_checkpointed_at_each_receive_and_resumes_reading_nothing_again() {
    let make = reading_ledgers(Some(64));
    let server = CogSpec { program: "serves-ledger-reads".into(),
        installs: vec![MachineHandler::Serve.install("Serve"), crate::sim::ledger_install()], ..ledger_spec() };
    let cog_id = cog_id_of(&server);
    let mut sim = make(ledger_world());
    sim.admit(server);
    sim.run(None);
    for call in 0..4 {
        let id = format!("q{call}");
        sim.input(&cog_id, &id, Datum::Null, InputClass::Read);
        sim.run(None);
        assert!(sim.world.outcomes.contains_key(&id), "{id} is answered");
        let rows = bodies(&sim.world);
        let kept = sim.world.kept.get(&cog_id).expect("checkpointed, with far fewer than 64 rows written");
        assert!(rows.len() < 64, "{} rows", rows.len());
        assert_eq!(kept.at as usize, rows.len(), "{id}: checkpointed where it stands now");
        assert!(matches!(rows.last(), Some(Body::Eff(eff)) if eff.tag.op.0 == "next"), "{id}: at its receive: {:?}", rows.last());
        assert!(!keeps_an_entry(&sim.world), "{id}: no entry's bytes are kept");
    }
    let mut again = make(sim.crash(Crash::Process));
    again.open(cog_id.clone(), Budget::default());
    again.run(None);
    assert_eq!((again.restored, again.read_again), (1, 0), "resumed from its receive, reading nothing again");
    again.input(&cog_id, "q4", Datum::Null, InputClass::Read);
    again.run(None);
    assert!(again.world.outcomes.contains_key("q4"), "and it serves on");
}

<<conformance-by-reference-no-checkpoint>>

<<conformance-by-reference-row-less>>
```

With no checkpoint at all, a cog is started again where it rested
(`x0k:implementation/platform/runtime-recovery`, "Opening") only when it
said what it holds there (`x0k:implementation/platform/runtime-evolve`,
"The boundary"). The server above rests on its input, as a carried cell
does, so declared so it resumes at its latest receive reading no finished
turn again; cut past a reply, with the receive after it lost and the
ledger holding nothing it read, it starts fresh and serves on. A
server that carries its count in its receive broke the declaration though
it made it: at its receive and cut past a reply alike, it is replayed from
its first row and answers the count a full replay holds. One that
declared nothing and holds its count where its receive does not say, or
whose first effect is not its receive, is replayed from its first row,
its answers the same as before the crash. One that declares it rests on
its input and asks the time before its receive is stopped before the time
is asked, so no fresh start could ask it twice.
And one that rests on its input but whose wake, issued before its
receive, was answered after it, had something under way at that receive,
and is replayed whole too. So is one that took a call at an earlier
receive and had not replied to it by its latest: that caller, asking
again as a caller does after a crash, is answered as a full replay
answers it. And so is one whose receive, issued before
its latest receive, was withdrawn only after it: the withdrawal's row
comes after that receive, so something was under way there. A call
replied before the latest receive whose answers were withdrawn after it
was not under way there: its reply's row is before the receive, and the
cog resumes at that receive reading no finished turn again.

<a name="chunk-conformance-by-reference-no-checkpoint"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conformance-by-reference-no-checkpoint`</sub>

```rust {#conformance-by-reference-no-checkpoint}
/// The server above, admitted declaring it rests on its input.
fn resting_server() -> CogSpec {
    CogSpec { program: "serves-ledger-reads".into(), rests_on_input: true,
        installs: vec![MachineHandler::Serve.install("Serve"), crate::sim::ledger_install()], ..ledger_spec() }
}

/// Serve `calls` calls, `q0` on, in `world`, with no checkpoint kept: the
/// world after a crash then.
fn crashed_after(spec: CogSpec, world: World, calls: usize) -> World {
    let cog_id = cog_id_of(&spec);
    let mut sim = reading_ledgers(None)(world);
    sim.admit(spec);
    sim.run(None);
    for call in 0..calls {
        let id = format!("q{call}");
        sim.input(&cog_id, &id, Datum::Null, InputClass::Read);
        sim.run(None);
        assert!(sim.world.outcomes.contains_key(&id), "{id} is answered");
    }
    assert!(sim.world.kept.is_empty(), "no checkpoint is kept");
    sim.crash(Crash::Process)
}

/// Open the cog `spec` admits over `world` and ask it `q{call}`: the
/// resumed sim, and what the call was answered.
fn resumed_and_asked(spec: &CogSpec, world: World, call: usize) -> (Sim<Script>, Option<Result<Datum, crate::machine::Unanswered>>) {
    let cog_id = cog_id_of(spec);
    let mut again = reading_ledgers(None)(world);
    again.open(cog_id.clone(), Budget::default());
    again.run(None);
    let id = format!("q{call}");
    again.input(&cog_id, &id, Datum::Null, InputClass::Read);
    again.run(None);
    let answered = again.world.outcomes.get(&id).cloned();
    (again, answered)
}

#[test]
fn a_serving_cog_with_no_checkpoint_resumes_reading_no_finished_turn_again() {
    let (again, answered) = resumed_and_asked(&resting_server(), crashed_after(resting_server(), ledger_world(), 3), 3);
    assert_eq!((again.restored, again.read_again), (0, 0), "resumed at its latest receive, reading no finished turn again");
    assert!(answered.is_some(), "and it serves on");
}

#[test]
fn a_cog_resting_on_its_input_cut_past_a_reply_starts_fresh_reading_nothing_again() {
    let cog_id = cog_id_of(&resting_server());
    let holding = crate::sim::Ledger { entries: vec![ledger_entry(0)], ..crate::sim::Ledger::default() };
    let mut world = crashed_after(resting_server(), World::default().handler("ledger", holding, true), 2);
    let rows = world.store.read(&cog_id);
    let receive = rows.iter().rposition(|recorded| matches!(&recorded.row.body, Body::Eff(eff) if eff.tag.op.0 == "next"))
        .expect("it stands at a receive");
    assert!(matches!(rows[receive - 1].row.body, Body::EffResult(_)), "the reply's answer is the row before it");
    let kept = kept_elsewhere(&world, &cog_id)[..receive].to_vec();
    world.store = Store::default();
    world.store.take_in(&cog_id, kept).expect("the rows up to the reply are taken in");
    world.handlers.insert("ledger".into(), Box::new(crate::sim::Ledger::default()));
    let (again, answered) = resumed_and_asked(&resting_server(), world, 2);
    assert_eq!(again.read_again, 0, "nothing the ledger no longer reads is read again");
    assert!(answered.is_some_and(|answered| answered.is_ok()), "it starts fresh and serves on");
}

/// Serve inputs forever, reading the ledger by reference for the first
/// only, and answer each with how many calls it has served: a count its
/// receive does not carry.
fn counts_its_calls(heard: &[Datum]) -> ScriptStep {
    let reply = |to: usize| ScriptStep::Call { interface: "Serve", op: "reply",
        arg: datum_map(&[("to", request_field(&heard[to], "from")), ("value", Datum::Integer((1 + (heard.len() as u64 - 2) / 2).into()))]) };
    match heard.len() {
        0 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        1 => ScriptStep::Call { interface: "Ledger", op: "read", arg: Datum::Null },
        2 => reply(0),
        n if (n - 3) % 2 == 0 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        n => reply(n - 1),
    }
}

#[test]
fn a_cog_that_holds_what_its_receive_does_not_say_is_replayed_from_its_first_row() {
    let counting = CogSpec { program: "counts-its-calls".into(), ..resting_server() };
    let counting = CogSpec { rests_on_input: false, nonce: "counting".into(), ..counting };
    let (again, answered) = resumed_and_asked(&counting, crashed_after(counting.clone(), ledger_world(), 3), 3);
    assert_eq!(answered, Some(Ok(Datum::Integer(4u64.into()))), "the count a full replay holds");
    assert_eq!(again.read_again, 1, "its one read is read again, never asked of the ledger as new");
}

/// Ask the time, then serve as `serves_ledger_reads` does: its first
/// effect is not its receive.
fn tells_the_time_first(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Call { interface: "Clock", op: "now", arg: Datum::Null },
        n => serves_ledger_reads(&heard[1..n]),
    }
}

#[test]
fn a_cog_whose_first_effect_is_not_its_receive_resumes_without_diverging() {
    let timing = CogSpec { program: "tells-the-time-first".into(), rests_on_input: false, nonce: "timing".into(),
        installs: vec![MachineHandler::Serve.install("Serve"), crate::sim::ledger_install(), MachineHandler::Clock.install("Clock")], ..ledger_spec() };
    let (again, answered) = resumed_and_asked(&timing, crashed_after(timing.clone(), ledger_world(), 3), 3);
    assert!(answered.is_some_and(|answered| answered.is_ok()), "it serves on");
    assert_eq!(again.read_again, 3, "replayed from its first row");
}

#[test]
fn a_program_that_declares_it_rests_on_its_input_and_issues_anything_but_its_receive_first_is_refused_before_it_is_made() {
    let timing = CogSpec { program: "tells-the-time-first".into(), rests_on_input: true, nonce: "timing-declared".into(),
        installs: vec![MachineHandler::Serve.install("Serve"), crate::sim::ledger_install(), MachineHandler::Clock.install("Clock")], ..ledger_spec() };
    let cog_id = cog_id_of(&timing);
    let mut sim = reading_ledgers(None)(ledger_world());
    sim.admit(timing);
    sim.run(None);
    let status = sim.machine.status(sim.machine.cog_of(&cog_id).expect("admitted")).cloned();
    assert!(matches!(status, Some(Status::Refused(OpenRefused::Diverged { .. }))), "{status:?}");
    assert!(!bodies(&sim.world).iter().any(|body| matches!(body, Body::Eff(eff) if eff.tag.op.0 == "now")),
        "the time is never asked, so a fresh start never asks it twice");
}

/// Serve inputs forever from a count its receive carries: admitted on
/// one, it answers each call with the count and goes on with one more.
fn serves_from_its_receive(heard: &[Datum]) -> ScriptStep {
    let count = |heard: &[Datum]| match &heard[0] {
        Datum::Integer(count) => count.to_u64().unwrap_or(0) + (heard.len() as u64 - 1) / 3,
        _ => 0,
    };
    match (heard.len() - 1) % 3 {
        0 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Integer(count(heard).into()) },
        1 => ScriptStep::Call { interface: "Ledger", op: "read", arg: Datum::Null },
        _ => ScriptStep::Call { interface: "Serve", op: "reply",
            arg: datum_map(&[("to", request_field(&heard[heard.len() - 2], "from")), ("value", Datum::Integer(count(heard).into()))]) },
    }
}

/// The server above, admitted on one and declaring it rests on its input.
fn carrying() -> CogSpec {
    CogSpec { program: "serves-from-its-receive".into(), nonce: "carrying".into(), input: Datum::Integer(1u64.into()),
        ..resting_server() }
}

#[test]
fn a_cog_whose_receive_carries_a_state_is_replayed_from_its_first_row_though_it_declared_it_rests_on_its_input() {
    let carrying = carrying();
    let (again, answered) = resumed_and_asked(&carrying, crashed_after(carrying.clone(), ledger_world(), 3), 3);
    assert_eq!(answered, Some(Ok(Datum::Integer(4u64.into()))), "the count a full replay holds");
    assert_eq!(again.read_again, 3, "replayed from its first row");
}

#[test]
fn a_cog_whose_receive_carries_a_state_cut_past_a_reply_is_replayed_from_its_first_row_not_started_fresh() {
    let carrying = carrying();
    let cog_id = cog_id_of(&carrying);
    let mut world = crashed_after(carrying.clone(), ledger_world(), 3);
    let rows = world.store.read(&cog_id);
    let receive = rows.iter().rposition(|recorded| matches!(&recorded.row.body, Body::Eff(eff) if eff.tag.op.0 == "next"))
        .expect("it stands at a receive");
    let kept = kept_elsewhere(&world, &cog_id)[..receive].to_vec();
    world.store = Store::default();
    world.store.take_in(&cog_id, kept).expect("the rows up to the reply are taken in");
    let (again, answered) = resumed_and_asked(&carrying, world, 3);
    assert_eq!(answered, Some(Ok(Datum::Integer(4u64.into()))), "the count a full replay holds, not the input a fresh start has");
    assert_eq!(again.read_again, 3, "replayed from its first row");
}

/// Serve one call as `serves_ledger_reads` does; then issue a wake and
/// its receive, hear the wake, ask the time, and serve on from that
/// receive. Tickets: the wake is 3, the receive 4.
fn wakes_before_its_receive(heard: &[Datum]) -> ScriptStep {
    let request = |at: usize| match &heard[at] {
        Datum::List(heard) => heard[1].clone(),
        heard => heard.clone(),
    };
    match heard.len() {
        n @ 0..=2 => serves_ledger_reads(&heard[..n]),
        3 => ScriptStep::Issue { interface: "Wake", op: "at", arg: Datum::Integer(0u64.into()) },
        4 => ScriptStep::Issue { interface: "Serve", op: "next", arg: Datum::Null },
        5 => ScriptStep::Wait(vec![3, 4]),
        6 => ScriptStep::Call { interface: "Clock", op: "now", arg: Datum::Null },
        7 => ScriptStep::Wait(vec![4]),
        n => match (n - 8) % 3 {
            0 => ScriptStep::Call { interface: "Ledger", op: "read", arg: Datum::Null },
            1 => ScriptStep::Call { interface: "Serve", op: "reply",
                arg: datum_map(&[("to", request_field(&request(n - 2), "from")), ("value", heard[n - 1].clone())]) },
            _ => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        },
    }
}

#[test]
fn a_cog_whose_wake_was_answered_after_its_receive_did_not_rest_there_and_is_replayed_whole() {
    let waking = CogSpec { program: "wakes-before-its-receive".into(), nonce: "waking".into(),
        installs: vec![MachineHandler::Serve.install("Serve"), crate::sim::ledger_install(), MachineHandler::Clock.install("Clock"),
            MachineHandler::Wake.install("Wake")], ..resting_server() };
    let (again, answered) = resumed_and_asked(&waking, crashed_after(waking.clone(), ledger_world(), 1), 1);
    assert!(answered.is_some_and(|answered| answered.is_ok()), "it serves on from the receive it waited on beside the wake");
    assert_eq!(again.read_again, 1, "replayed from its first row");
}

/// Take a call, and a second before replying to the first; answer the
/// second with a ledger read; take a third, and only then answer the
/// first with that read; then serve as `serves_ledger_reads` does. Its
/// first call is still under way at its third receive.
fn replies_to_its_first_call_late(heard: &[Datum]) -> ScriptStep {
    let reply = |to: usize, value: usize| ScriptStep::Call { interface: "Serve", op: "reply",
        arg: datum_map(&[("to", request_field(&heard[to], "from")), ("value", heard[value].clone())]) };
    match heard.len() {
        0 | 1 | 4 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        2 | 6 => ScriptStep::Call { interface: "Ledger", op: "read", arg: Datum::Null },
        3 => reply(1, 2),
        5 => reply(0, 2),
        7 => reply(4, 6),
        n => serves_ledger_reads(&heard[8..n]),
    }
}

#[test]
fn a_call_taken_at_an_earlier_receive_and_unreplied_at_the_latest_is_answered_as_a_full_replay_answers_it() {
    let late = CogSpec { program: "replies-late".into(), nonce: "late".into(), ..resting_server() };
    let cog_id = cog_id_of(&late);
    let mut sim = reading_ledgers(None)(ledger_world());
    sim.admit(late.clone());
    sim.run(None);
    for id in ["q0", "q1"] {
        sim.input(&cog_id, id, Datum::Null, InputClass::Read);
        sim.run(None);
    }
    assert!(sim.world.outcomes.contains_key("q1") && !sim.world.outcomes.contains_key("q0"), "q1 is answered while q0 waits");
    assert!(sim.world.kept.is_empty(), "no checkpoint is kept");
    let (mut again, answered) = resumed_and_asked(&late, sim.crash(Crash::Process), 2);
    assert!(answered.is_some_and(|answered| answered.is_ok()), "it serves on");
    again.input(&cog_id, "q0", Datum::Null, InputClass::Read);
    again.run(None);
    let read = again.world.outcomes.get("q1").cloned();
    assert!(read.is_some(), "q1's answer stands");
    assert_eq!(again.world.outcomes.get("q0").cloned(), read, "q0's caller, asking again, is answered the read q1 was");
    assert_eq!(again.read_again, 1, "replayed from its first row");
}

/// Serve one call as `serves_ledger_reads` does; then issue a receive on
/// a channel no one sends on (ticket 3), take the next call, and only then
/// withdraw that receive; answer the call with a ledger read and serve on.
fn withdraws_after_its_receive(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        n @ 0..=2 => serves_ledger_reads(&heard[..n]),
        3 => ScriptStep::Issue { interface: "Quiet", op: "receive", arg: Datum::Null },
        4 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        5 => ScriptStep::Withdraw(3),
        6 => ScriptStep::Call { interface: "Ledger", op: "read", arg: Datum::Null },
        7 => ScriptStep::Call { interface: "Serve", op: "reply",
            arg: datum_map(&[("to", request_field(&heard[4], "from")), ("value", heard[6].clone())]) },
        n => serves_ledger_reads(&heard[8..n]),
    }
}

#[test]
fn a_cog_whose_earlier_effect_was_withdrawn_after_its_latest_receive_did_not_rest_there_and_is_replayed_whole() {
    let withdrawing = CogSpec { program: "withdraws-after-its-receive".into(), nonce: "withdrawing".into(),
        installs: vec![MachineHandler::Serve.install("Serve"), crate::sim::ledger_install(),
            MachineHandler::Ingress { channel: "quiet".into() }.install("Quiet")], ..resting_server() };
    let cog_id = cog_id_of(&withdrawing);
    let mut world = crashed_after(withdrawing.clone(), ledger_world(), 2);
    let rows = world.store.read(&cog_id);
    let withdrawal = rows.iter().position(|recorded| matches!(&recorded.row.body, Body::Eff(eff) if eff.tag.op.0 == "withdraw"))
        .expect("it withdrew its quiet receive");
    let receive = rows[..withdrawal].iter().rposition(|recorded| matches!(&recorded.row.body, Body::Eff(eff) if eff.tag.op.0 == "next"))
        .expect("after its latest receive");
    assert!(rows[..receive].iter().any(|recorded| matches!(&recorded.row.body, Body::Eff(eff) if eff.tag.op.0 == "receive")),
        "the receive it withdrew was issued before that one");
    let cut = withdrawal + 1 + rows[withdrawal + 1..].iter().position(|recorded| matches!(recorded.row.body, Body::Eff(_)))
        .expect("the turn goes on past the withdrawal");
    let kept = kept_elsewhere(&world, &cog_id)[..cut].to_vec();
    world.store = Store::default();
    world.store.take_in(&cog_id, kept).expect("the rows up to the withdrawal are taken in");
    let (again, answered) = resumed_and_asked(&withdrawing, world, 2);
    assert!(answered.is_some_and(|answered| answered.is_ok()), "it serves on");
    assert_eq!(again.read_again, 1, "replayed from its first row");
}

#[test]
fn a_call_replied_before_the_latest_receive_and_withdrawn_after_it_leaves_the_cog_resting_there() {
    let cog_id = cog_id_of(&resting_server());
    let mut sim = reading_ledgers(None)(ledger_world());
    sim.admit(resting_server());
    sim.run(None);
    for id in ["q0", "q1", "q2"] {
        sim.input(&cog_id, id, Datum::Null, InputClass::Read);
        sim.run(None);
        assert!(sim.world.outcomes.contains_key(id), "{id} is answered");
    }
    sim.withdraw_answers(&[cog_id.clone()], &["q1".into()]).expect("withdrawn");
    sim.run(None);
    let rows = bodies(&sim.world);
    let receive = rows.iter().rposition(|body| matches!(body, Body::Eff(eff) if eff.tag.op.0 == "next")).expect("a receive");
    assert!(rows[receive..].iter().any(|body| matches!(body, Body::Input(InputBody::Withdrawn { .. }))),
        "the withdrawal's row comes after the latest receive");
    assert!(sim.world.kept.is_empty(), "no checkpoint is kept");
    let (again, answered) = resumed_and_asked(&resting_server(), sim.crash(Crash::Process), 3);
    assert!(answered.is_some_and(|answered| answered.is_ok()), "it serves on");
    assert_eq!(again.read_again, 0, "resumed at its latest receive, reading no finished turn again");
}
```

An effect withdrawn with no withdrawal row of its own is judged by the
turn it hit. A server that reads the ledger twice for each call is cut
between a turn's second read and its answer, and resumed over a ledger
that forgets what it read: that turn ends as abandoned, its second read
withdrawn by the `evolve` row. The cog serves the next call, and that
call's answers are withdrawn after the latest receive. Resumed again
with no checkpoint, the cog rested at that receive, since the withdrawal
hit a turn that issued nothing left unanswered, and nothing is read
again. A server whose first call's turn holds its second call's turn,
the inner turn leaving a quiet receive unanswered, has the inner call's
answers withdrawn before its latest receive and the outer call's after
it: the quiet receive was withdrawn before the receive, and the cog
resumes there reading nothing again.

A reply cut off before its refusal's row is under way. The resting
server's reply is refused once its serve capability is revoked
mid-turn, and the journal is cut between the reply's `eff` row and the
refusal: the resume replays the turn and writes the refusal, where a
fresh start would have made the reply. Under a bound on outstanding
effects, a reply cut off before its answer counts as under way too: the
server cut past a reply and opened under such a bound reads its last turn
again rather than starting fresh.

<a name="chunk-conformance-by-reference-row-less"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conformance-by-reference-row-less`</sub>

```rust {#conformance-by-reference-row-less}
/// Serve inputs forever, reading the ledger twice for each and answering
/// with the second read.
fn serves_two_ledger_reads(heard: &[Datum]) -> ScriptStep {
    match heard.len() % 4 {
        0 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        1 | 2 => ScriptStep::Call { interface: "Ledger", op: "read", arg: Datum::Null },
        _ => ScriptStep::Call { interface: "Serve", op: "reply",
            arg: datum_map(&[("to", request_field(&heard[heard.len() - 3], "from")), ("value", heard[heard.len() - 1].clone())]) },
    }
}

#[test]
fn a_turn_that_replied_after_an_abandoned_one_is_not_read_again_once_its_answers_are_withdrawn_after_the_latest_receive() {
    let twice = CogSpec { program: "serves-two-reads".into(), nonce: "twice".into(), ..resting_server() };
    let cog_id = cog_id_of(&twice);
    let mut world = crashed_after(twice.clone(), ledger_world(), 2);
    let rows = world.store.read(&cog_id);
    let second = rows.iter().rposition(|recorded| matches!(&recorded.row.body, Body::Eff(eff) if eff.tag.op.0 == "read"))
        .expect("q1's second read");
    let kept = kept_elsewhere(&world, &cog_id)[..=second].to_vec();
    world.store = Store::default();
    world.store.take_in(&cog_id, kept).expect("the rows up to q1's second read, unanswered, are taken in");
    world.handlers.insert("ledger".into(), Box::new(crate::sim::Ledger { forgets: true, ..crate::sim::Ledger::default() }));
    let mut sim = reading_ledgers(None)(world);
    sim.open(cog_id.clone(), Budget::default());
    sim.run(None);
    assert!(bodies(&sim.world)[second..].iter().any(|body| matches!(body, Body::Evolve(Datum::Map(fields)) if fields.contains_key("failed"))),
        "q1's turn, its read gone, ends as abandoned");
    sim.input(&cog_id, "q2", Datum::Null, InputClass::Read);
    sim.run(None);
    assert!(sim.world.outcomes.get("q2").is_some_and(|answered| answered.is_ok()), "q2 is answered");
    sim.withdraw_answers(&[cog_id.clone()], &["q2".into()]).expect("withdrawn");
    sim.run(None);
    assert!(sim.world.kept.is_empty(), "no checkpoint is kept");
    let (again, answered) = resumed_and_asked(&twice, sim.crash(Crash::Process), 3);
    assert!(answered.is_some_and(|answered| answered.is_ok()), "it serves on");
    assert_eq!(again.read_again, 0, "resumed at its latest receive: q2's turn is not read again");
}

/// Given a call that asks to nest, take a second before replying to it;
/// issue a receive on a channel no one sends on (ticket 2) without
/// waiting, answer the second with a ledger read, take a third, answer the
/// first and the third with one more read, and serve as
/// `serves_ledger_reads` does. The quiet receive lies in the first call's
/// turn and in the second's. Given any other call first, it serves as
/// `serves_ledger_reads` does, so started again at a receive it goes on as
/// it would have.
fn nests_a_turn(heard: &[Datum]) -> ScriptStep {
    let reply = |to: usize, value: usize| ScriptStep::Call { interface: "Serve", op: "reply",
        arg: datum_map(&[("to", request_field(&heard[to], "from")), ("value", heard[value].clone())]) };
    if heard.first().is_none_or(|request| request_field(request, "arg") != Datum::Text("nest".into())) {
        return serves_ledger_reads(heard);
    }
    match heard.len() {
        0 | 1 | 5 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        2 => ScriptStep::Issue { interface: "Quiet", op: "receive", arg: Datum::Null },
        3 | 6 => ScriptStep::Call { interface: "Ledger", op: "read", arg: Datum::Null },
        4 => reply(1, 3),
        7 => reply(0, 6),
        8 => reply(5, 6),
        n => serves_ledger_reads(&heard[9..n]),
    }
}

#[test]
fn an_effect_withdrawn_with_an_inner_turn_before_the_latest_receive_leaves_the_cog_resting_there() {
    let nesting = CogSpec { program: "nests-a-turn".into(), nonce: "nesting".into(),
        installs: vec![MachineHandler::Serve.install("Serve"), crate::sim::ledger_install(),
            MachineHandler::Ingress { channel: "quiet".into() }.install("Quiet")], ..resting_server() };
    let cog_id = cog_id_of(&nesting);
    let mut sim = reading_ledgers(None)(ledger_world());
    sim.admit(nesting.clone());
    sim.run(None);
    for (id, arg) in [("q0", Datum::Text("nest".into())), ("q1", Datum::Null)] {
        sim.input(&cog_id, id, arg, InputClass::Read);
        sim.run(None);
    }
    assert!(sim.world.outcomes.contains_key("q1") && !sim.world.outcomes.contains_key("q0"), "q1 is answered while q0 waits");
    sim.withdraw_answers(&[cog_id.clone()], &["q1".into()]).expect("the inner call's answers are withdrawn");
    sim.run(None);
    sim.input(&cog_id, "q2", Datum::Null, InputClass::Read);
    sim.run(None);
    assert!(sim.world.outcomes.contains_key("q0") && sim.world.outcomes.contains_key("q2"), "q0 and q2 are answered");
    sim.withdraw_answers(&[cog_id.clone()], &["q0".into()]).expect("the outer call's answers are withdrawn");
    sim.run(None);
    let rows = bodies(&sim.world);
    let receive = rows.iter().rposition(|body| matches!(body, Body::Eff(eff) if eff.tag.op.0 == "next")).expect("a receive");
    let withdrawals: Vec<usize> = rows.iter().enumerate()
        .filter_map(|(at, body)| matches!(body, Body::Input(InputBody::Withdrawn { .. })).then_some(at)).collect();
    assert!(withdrawals.len() == 2 && withdrawals[0] < receive && withdrawals[1] > receive,
        "the inner withdrawal comes before the latest receive and the outer after it");
    assert!(sim.world.kept.is_empty(), "no checkpoint is kept");
    let (again, answered) = resumed_and_asked(&nesting, sim.crash(Crash::Process), 3);
    assert!(answered.is_some_and(|answered| answered.is_ok()), "it serves on");
    assert_eq!(again.read_again, 0, "resumed at its latest receive, reading no finished turn again");
}

#[test]
fn a_reply_cut_off_before_its_refusal_is_refused_on_resume_and_never_made() {
    let cog_id = cog_id_of(&resting_server());
    let mut sim = reading_ledgers(None)(ledger_world());
    let cog = sim.admit(resting_server());
    sim.run(None);
    sim.input(&cog_id, "q0", Datum::Null, InputClass::Read);
    let read = |sim: &Sim<Script>| bodies(&sim.world).iter().any(|body| matches!(body, Body::Eff(eff) if eff.tag.op.0 == "read"));
    while !read(&sim) && sim.step() {}
    let serve = bodies(&sim.world).iter().find_map(|body| match body {
        Body::Eff(eff) if eff.tag.op.0 == "next" => eff.handle,
        _ => None,
    }).expect("the receive names the serve capability");
    sim.revoke(cog, serve);
    sim.run(None);
    let rows = bodies(&sim.world);
    let reply = rows.iter().position(|body| matches!(body, Body::Eff(eff) if eff.tag.op.0 == "reply")).expect("q0's reply");
    assert!(matches!(&rows[reply + 1], Body::EffResult(result) if matches!(result.outcome, AttemptResult::Refused(_))),
        "the reply is refused: its capability was revoked mid-turn");
    let mut world = sim.crash(Crash::Process);
    let kept = kept_elsewhere(&world, &cog_id)[..=reply].to_vec();
    world.store = Store::default();
    world.store.take_in(&cog_id, kept).expect("the rows up to the reply, its refusal cut off, are taken in");
    let mut again = reading_ledgers(None)(world);
    again.open(cog_id.clone(), Budget::default());
    again.run(None);
    let answered = bodies(&again.world).into_iter().find_map(|body| match body {
        Body::EffResult(result) if result.answers == reply as u64 => Some(result.outcome),
        _ => None,
    });
    assert!(matches!(answered, Some(AttemptResult::Refused(crate::row::Refused::Revoked(_)))),
        "the resume refuses the reply rather than make it: {answered:?}");
}

#[test]
fn under_a_bound_on_outstanding_effects_a_reply_cut_off_before_its_answer_is_under_way() {
    let cog_id = cog_id_of(&resting_server());
    let holding = crate::sim::Ledger { entries: vec![ledger_entry(0)], ..crate::sim::Ledger::default() };
    let mut world = crashed_after(resting_server(), World::default().handler("ledger", holding, true), 2);
    let rows = world.store.read(&cog_id);
    let receive = rows.iter().rposition(|recorded| matches!(&recorded.row.body, Body::Eff(eff) if eff.tag.op.0 == "next"))
        .expect("it stands at a receive");
    let kept = kept_elsewhere(&world, &cog_id)[..receive - 1].to_vec();
    world.store = Store::default();
    world.store.take_in(&cog_id, kept).expect("the rows up to the reply's eff row are taken in");
    let mut again = reading_ledgers(None)(world);
    again.open(cog_id.clone(), Budget { outstanding: Some(16), ..Budget::default() });
    again.run(None);
    again.input(&cog_id, "q2", Datum::Null, InputClass::Read);
    again.run(None);
    assert!(again.world.outcomes.get("q2").is_some_and(|answered| answered.is_ok()), "it serves on");
    assert_eq!(again.read_again, 1, "its last turn is read again: the reply cut off before its answer was under way");
}
```


## What a cog keeps of what it heard

A cog lets go of an answer's value once its program has heard it, so a
checkpoint grows by a small constant per effect, never by what its answers
held. The check reads an edge whose every answer is 64 KB, as a views read
of a whole plan is, eight times in one run and sixty-four in another. Each
run is checkpointed at every wait. The longer run's last checkpoint holds
less than a kilobyte more per extra read than the shorter's. Once a run
has ended, its cog holds none of the answers. The checkpoint's instance
holds whatever the program holds, and these programs hold nothing of what
they read.

<a name="chunk-conf-heard"></a><sub>[`src/conformance/heard.rs`](../../crates/x0k-runtime/src/conformance/heard.rs) · `#conf-heard`</sub>

```rust {#conf-heard file="src/conformance/heard.rs"}
//! What a cog keeps of what its program has heard: what each answer came
//! to, never its value.
use std::collections::BTreeMap;

use super::*;
use crate::ids::{EffectName, InterfacePin, OpName, Tag};
use crate::install::{HandlerRef, Install};
use crate::sim::{Handler, ScriptFn};
use x0k_runtime_contract::{Binding, Declaration};

// Under wasm32 the suite's tests run through wasm-bindgen-test, named
// here so the glob above does not make `test` ambiguous.
#[cfg(target_arch = "wasm32")]
use wasm_bindgen_test::wasm_bindgen_test as test;

/// How many bytes each answer of the large edge holds.
const ANSWER_BYTES: usize = 64 * 1024;

/// An edge whose every answer is `ANSWER_BYTES` long.
#[derive(Default)]
struct Large {
    performs: BTreeMap<EffectName, u32>,
}

impl Handler for Large {
    fn perform(&mut self, effect: &EffectName, _: &Tag, _: &Datum) -> AttemptResult {
        *self.performs.entry(effect.clone()).or_default() += 1;
        AttemptResult::Returned(Datum::Bytes(vec![7; ANSWER_BYTES]))
    }

    fn probe(&mut self, _: &EffectName) -> Probed {
        Probed::Unknowable
    }

    fn performs(&self) -> BTreeMap<EffectName, u32> {
        self.performs.clone()
    }
}

fn large_install() -> Install {
    Install {
        interface: InterfacePin("pin:large".into()), name: "Large".into(),
        ops: [(OpName("read".into()), Declaration::read())].into(),
        handler: HandlerRef::Edge(Binding { artifact: "large".into(), interface: "pin:large".into(), admission: "sim".into() }),
        scopes: Default::default(), shapes: Default::default(),
    }
}

/// Read the large edge `times` times, then end with how many reads it heard.
fn reads(heard: &[Datum], times: usize) -> ScriptStep {
    match heard.len() {
        n if n < times => ScriptStep::Call { interface: "Large", op: "read", arg: Datum::Integer((n as u64).into()) },
        n => ScriptStep::Finish(Datum::Integer((n as u64).into())),
    }
}

fn reads_eight(heard: &[Datum]) -> ScriptStep {
    reads(heard, 8)
}

fn reads_sixty_four(heard: &[Datum]) -> ScriptStep {
    reads(heard, 64)
}

/// Run `program`, checkpointed at every wait: the size of its last
/// checkpoint's fold, and whether its cog, ended, holds any answer's value.
fn checkpointed(program: &str, run: ScriptFn) -> (usize, bool) {
    let world = World::default().handler("large", Large::default(), false);
    let mut sim = sim_of(program, run, world, Deliver::InOrder);
    sim.machine.checkpoint_every(1);
    let cog = sim.admit(CogSpec { program: program.into(), installs: vec![large_install()], nonce: program.into(), ..spec(true) });
    sim.run(None);
    let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
    assert!(matches!(terminal(&sim.world.store, &cog_id), Some(Ended::Value(_))), "{program} ends");
    let held = sim.machine.cogs[&cog].issued.values().flat_map(|issued| &issued.attempts)
        .any(|attempt| matches!(attempt.outcome, Some(AttemptResult::Returned(Datum::Bytes(_)))));
    (sim.world.kept.get(&cog_id).expect("a checkpoint was kept").fold.to_cbor().len(), held)
}

#[test]
fn a_checkpoint_grows_by_a_small_constant_per_effect_never_by_what_its_answers_held() {
    let (short, short_held) = checkpointed("reads-8", reads_eight);
    let (long, long_held) = checkpointed("reads-64", reads_sixty_four);
    let per_read = long.saturating_sub(short) / 56;
    assert!(per_read < 1024, "{short} bytes after 8 reads, {long} after 64: {per_read} per read of a {ANSWER_BYTES}-byte answer");
    assert!(!short_held && !long_held, "an ended cog holds an answer it heard");
}
```

## What a server keeps of what it replied

A server keeps each reply by the position of its row, never its value, so
its checkpoints grow by a position per caller however large the replies.
A server that replies sixteen callers 64 KB each holds the same fold, to
within a few bytes, as one that replies them 64 B each. A caller who asks
again twenty calls later, after it was told, is answered its reply byte for
byte, read back from the row once, and so is one who asks again after the
server resumes from a checkpoint. When the journal can no longer give the
row back, the caller asking again is told by name that it was answered and
the reply is lost, and is never told an outcome.

<a name="chunk-conf-replies"></a><sub>[`src/conformance/replies.rs`](../../crates/x0k-runtime/src/conformance/replies.rs) · `#conf-replies`</sub>

```rust {#conf-replies file="src/conformance/replies.rs"}
//! What a server keeps of what it replied: where each reply is, never its
//! value.
use super::*;
use crate::sim::ScriptFn;

// Under wasm32 the suite's tests run through wasm-bindgen-test, named
// here so the glob above does not make `test` ambiguous.
#[cfg(target_arch = "wasm32")]
use wasm_bindgen_test::wasm_bindgen_test as test;

/// Serve inputs forever: reply each with a text as many bytes long as its
/// argument asks.
fn replies_sized(heard: &[Datum]) -> ScriptStep {
    let at = heard.len();
    if at % 2 == 0 {
        return ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null };
    }
    let request = &heard[at - 1];
    let size = match request_field(request, "arg") {
        Datum::Integer(size) => size.to_u64().unwrap_or(0) as usize,
        _ => 0,
    };
    ScriptStep::Call { interface: "Serve", op: "reply",
        arg: datum_map(&[("to", request_field(request, "from")), ("value", Datum::Text("r".repeat(size)))]) }
}

fn serving(world: World) -> Sim<Script> {
    let programs: [(&str, ScriptFn); 1] = [("replies-sized", replies_sized)];
    let mut sim = Sim::new(Script, programs.into_iter().map(|(name, run)| (name.to_string(), run)).collect(), world);
    sim.machine.checkpoint_every(1);
    sim
}

fn server() -> CogSpec {
    CogSpec { program: "replies-sized".into(), installs: vec![MachineHandler::Serve.install("Serve")],
        nonce: "replies".into(), ..spec(true) }
}

/// A server admitted and given one input under `id`, replied `size` bytes.
fn served(sim: &mut Sim<Script>, id: &str, size: u64) {
    sim.input(&cog_id_of(&server()), id, Datum::Integer(size.into()), InputClass::Write);
    sim.run(None);
}

/// The server's newest checkpoint's fold, in bytes, after `calls` calls
/// each replied `size` bytes.
fn fold_after(calls: usize, size: u64) -> usize {
    let mut sim = serving(World::default());
    sim.admit(server());
    sim.run(None);
    for call in 0..calls {
        served(&mut sim, &format!("q{call}"), size);
    }
    sim.world.kept.get(&cog_id_of(&server())).map(|kept| kept.fold.to_cbor().len()).expect("checkpointed")
}

#[test]
fn a_servers_checkpoint_holds_where_each_reply_is_and_never_its_value() {
    let (small, large) = (fold_after(16, 64), fold_after(16, 64 * 1024));
    assert!(large.abs_diff(small) < 64, "sixteen 64 KB replies grow the fold as sixteen of 64 B do: {small} B and {large} B");
}

/// A server that told the caller `first` a 300-byte reply, then served
/// twenty more: the server and what `first` was told.
fn told_long_ago() -> (Sim<Script>, Result<Datum, crate::machine::Unanswered>) {
    let mut sim = serving(World::default());
    sim.admit(server());
    sim.run(None);
    served(&mut sim, "first", 300);
    let told = sim.world.outcomes.get("first").cloned().expect("the first caller is told");
    for call in 0..20 {
        served(&mut sim, &format!("q{call}"), 8);
    }
    (sim, told)
}

/// A failed reply reads, to a reader that knows only `to` and `value`, as
/// the `{error}` it always read, never an empty success; a reader of this
/// build reads the failure beside it, and a kind it does not spell as
/// unknown.
#[test]
fn a_failed_reply_reads_as_its_error_to_a_reader_of_its_value_alone() {
    use crate::invocation::{reply_of, reply_with, Failed, FailedKind};
    let failed = Failed { kind: FailedKind::Refused, why: "the mailbox is closed".into() };
    let arg = failed.reply("c1");
    let error = Datum::Map(std::collections::BTreeMap::from([("error".to_string(), Datum::Text("the mailbox is closed".into()))]));
    assert_eq!(reply_of(&arg), Some(("c1".to_string(), error.clone())), "today's reader reads the error");
    assert_eq!(reply_with(&arg).map(|(_, reply)| (reply.value, reply.failed)), Some((error, Some(failed))));
    let Datum::Map(mut fields) = arg else { panic!("a reply is a map") };
    fields.insert("failed".into(), Datum::Map(std::collections::BTreeMap::from([("kind".to_string(), Datum::Text("maybe".into()))])));
    let unspelled = reply_with(&Datum::Map(fields)).and_then(|(_, reply)| reply.failed).map(|failed| failed.kind);
    assert_eq!(unspelled, Some(FailedKind::Unknown), "a kind it does not spell says nothing happened is not known");
}

#[test]
fn a_caller_asking_again_long_after_is_answered_its_reply_read_back_once_from_its_row() {
    let (mut sim, told) = told_long_ago();
    sim.world.outcomes.remove("first");
    served(&mut sim, "first", 300);
    assert_eq!(sim.world.outcomes.get("first"), Some(&told), "asked again, it is told the reply it was told");
    assert_eq!(sim.replies_read, 1, "its row is read back once");

    let mut again = serving(sim.crash(Crash::Process));
    again.world.outcomes.remove("first");
    again.open(cog_id_of(&server()), Budget::default());
    again.run(None);
    served(&mut again, "first", 300);
    assert_eq!(again.world.outcomes.get("first"), Some(&told), "and the same once the server resumed");
    assert_eq!((again.restored, again.replies_read), (1, 1), "from its checkpoint, the row read back once");
}

#[test]
fn a_reply_whose_row_cannot_be_read_back_is_told_by_name_and_never_as_an_outcome() {
    let (mut sim, _) = told_long_ago();
    sim.world.reply_rows_lost = true;
    sim.world.outcomes.remove("first");
    served(&mut sim, "first", 300);
    assert!(!sim.world.outcomes.contains_key("first"), "no outcome is told: {:?}", sim.world.outcomes.get("first"));
    let why = sim.world.unreadable.get("first").expect("the caller is told the reply is lost");
    assert!(why.contains("could not be read back") && why.contains("row"), "by name: {why}");
}
```

## A cog hears its requests in the order they arrived

A serving cog takes one request at a time, and the rest wait for it. They
are handed to its receives in the order they arrived at the machine, calls
from other cogs and inputs from outside alike, whatever their ids. A
caller's ids are its own to choose, so an order by id would let a caller
whose ids sort first keep every other caller waiting for as long as it
kept giving.

The checks keep the adder busy with one request while the rest arrive. In
the first, the inputs given after the first are heard in the order they were
given, although a caller whose ids sort first gives more after `z0`. In the
second, a cog's call that arrives while inputs wait is heard after those
inputs, and before an input given after it whose id sorts first. In the
third, a cog withdraws a receive and takes another, and an input given then
is heard on the receive it still holds.

<a name="chunk-conf-arrival-order"></a><sub>[`src/sim.rs`](../../crates/x0k-runtime/src/sim.rs) · `#conf-arrival-order`</sub>

```rust {#conf-arrival-order}
/// The ids `cog_id`'s journal records it heard, in the order it heard them.
fn heard_ids(world: &World, cog_id: &crate::ids::CogId) -> Vec<String> {
    world.store.read(cog_id).into_iter().filter_map(|recorded| match recorded.row.body {
        Body::Input(InputBody::Arrival { id, .. }) => Some(id),
        _ => None,
    }).collect()
}

/// Call the cog installed as `Server` with 1; end with its answer.
fn calls_with_one(heard: &[Datum]) -> ScriptStep {
    match heard {
        [] => ScriptStep::Call { interface: "Server", op: "call", arg: int(1) },
        [answer, ..] => ScriptStep::Finish(answer.clone()),
    }
}

#[test]
fn inputs_waiting_for_a_cog_are_heard_in_the_order_they_arrived_whatever_their_ids() {
    let cog_id = cog_id_of(&adder());
    let mut sim = standing_adder();
    let given = ["y0", "z0", "a0", "a1", "m0", "a2"];
    for id in given {
        sim.input(&cog_id, id, int(1), InputClass::Write);
    }
    sim.run(None);
    sim.commit();
    sim.run(None);
    assert_eq!(heard_ids(&sim.world, &cog_id), ["w0"].into_iter().chain(given).collect::<Vec<_>>(),
        "heard in the order given, not in the order of the ids");
    for id in given {
        assert!(sim.world.outcomes.get(id).is_some_and(Result::is_ok), "{id} is reported");
    }
}

#[test]
fn a_call_and_an_input_waiting_for_a_cog_are_heard_in_the_order_they_arrived() {
    let cog_id = cog_id_of(&adder());
    let client = CogSpec { program: "calls-with-one".into(), nonce: "client".into(),
        installs: vec![MachineHandler::Cog { cog_id: cog_id.to_string() }.install("Server")], ..spec(true) };
    let client_id = cog_id_of(&client);
    let programs: [(&str, crate::sim::ScriptFn); 2] = [("adds", adds), ("calls-with-one", calls_with_one)];
    let mut sim = Sim::new(Script, programs.into_iter().map(|(name, run)| (name.to_string(), run)).collect(),
        counter_and_clock());
    sim.defer_commits = true;
    sim.admit(adder());
    sim.run(None);
    let early: Vec<String> = (0..8).map(|n| format!("b{n}")).collect();
    for id in &early {
        sim.input(&cog_id, id, int(1), InputClass::Write);
    }
    sim.admit(client);
    let called = |sim: &Sim<Script>| sim.world.store.read(&client_id).iter()
        .any(|recorded| matches!(&recorded.row.body, Body::Eff(eff) if eff.tag.op.0 == "call"));
    while !called(&sim) {
        assert!(sim.step(), "the client calls");
    }
    let call = format!("invoke:{client_id}:1");
    assert!(!heard_ids(&sim.world, &cog_id).contains(&call), "the call waits behind the inputs given before it");
    sim.input(&cog_id, "0", int(1), InputClass::Write);
    sim.run(None);
    sim.commit();
    sim.run(None);
    let expected: Vec<String> = early.into_iter().chain([call, "0".to_string()]).collect();
    assert_eq!(heard_ids(&sim.world, &cog_id), expected, "the call is heard where it arrived");
    assert_eq!(terminal(&sim.world.store, &client_id), Some(Ended::Value(int(9))), "the client is answered");
}

/// Take a receive and withdraw it, then serve one request on a second
/// receive, replying with its argument; end with that argument.
fn withdraws_a_receive(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Issue { interface: "Serve", op: "next", arg: Datum::Null },
        1 => ScriptStep::Withdraw(0),
        2 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        3 => ScriptStep::Call { interface: "Serve", op: "reply",
            arg: datum_map(&[("to", request_field(&heard[2], "from")), ("value", request_field(&heard[2], "arg"))]) },
        _ => ScriptStep::Finish(request_field(&heard[2], "arg")),
    }
}

#[test]
fn an_input_handed_to_a_receive_the_cog_withdrew_is_heard_on_its_next_receive() {
    let server = CogSpec { program: "withdraws-a-receive".into(), nonce: "withdraws".into(),
        installs: vec![MachineHandler::Serve.install("Serve")], ..spec(true) };
    let cog_id = cog_id_of(&server);
    let programs: [(&str, crate::sim::ScriptFn); 1] = [("withdraws-a-receive", withdraws_a_receive)];
    let mut sim = Sim::new(Script, programs.into_iter().map(|(name, run)| (name.to_string(), run)).collect(),
        counter_and_clock());
    sim.admit(server);
    sim.run(None);
    sim.input(&cog_id, "x", int(7), InputClass::Write);
    sim.run(None);
    assert_eq!(heard_ids(&sim.world, &cog_id), ["x"], "heard once, on the receive the cog holds");
    assert_eq!(sim.world.outcomes.get("x"), Some(&Ok(int(7))), "and reported");
    assert_eq!(terminal(&sim.world.store, &cog_id), Some(Ended::Value(int(7))));
}
```

<a name="chunk-conformance-module"></a><sub>[`src/conformance.rs`](../../crates/x0k-runtime/src/conformance.rs) · `#conformance-module` · assembles [conf-imports](#chunk-conf-imports) · [conf-int](#chunk-conf-int) · [conf-counts](#chunk-conf-counts) · [conf-otherwise](#chunk-conf-otherwise) · [conf-fixtures](#chunk-conf-fixtures) · [conf-finishes](#chunk-conf-finishes) · [conf-closure](#chunk-conf-closure) · [conf-everywhere](#chunk-conf-everywhere) · [conf-asked-again](#chunk-conf-asked-again) · [conf-interrupted](#chunk-conf-interrupted) · [conf-second](#chunk-conf-second) · [conf-no-probe](#chunk-conf-no-probe) · [conf-pins](#chunk-conf-pins) · [conf-diverged](#chunk-conf-diverged) · [conf-taken-in](#chunk-conf-taken-in) · [conf-send](#chunk-conf-send) · [conf-many-fixtures](#chunk-conf-many-fixtures) · [conf-many](#chunk-conf-many) · [conf-check](#chunk-conf-check) · [conf-withdraw](#chunk-conf-withdraw) · [conf-withdrawals](#chunk-conf-withdrawals) · [conf-bound](#chunk-conf-bound) · [conf-budgets](#chunk-conf-budgets) · [conf-costs](#chunk-conf-costs) · [conf-interrupts](#chunk-conf-interrupts) · [conf-checkpoints](#chunk-conf-checkpoints) · [conf-capabilities](#chunk-conf-capabilities) · [conf-machine-handlers](#chunk-conf-machine-handlers) · [conf-loads](#chunk-conf-loads) · [conf-by-hand](#chunk-conf-by-hand) · [conf-children](#chunk-conf-children) · [conf-invocation](#chunk-conf-invocation) · [conf-answered-durable](#chunk-conf-answered-durable) · [conf-reads-and-pure-writes](#chunk-conf-reads-and-pure-writes) · [conf-read-turns](#chunk-conf-read-turns) · [conf-told-after-resume](#chunk-conf-told-after-resume) · [conf-arrival-order](#chunk-conf-arrival-order)</sub>

```rust {#conformance-module file="src/conformance.rs"}
<<conf-imports>>

<<conf-int>>

<<conf-counts>>

<<conf-otherwise>>

<<conf-fixtures>>

<<conf-finishes>>

<<conf-closure>>

<<conf-everywhere>>

<<conf-asked-again>>

<<conf-interrupted>>

<<conf-second>>

<<conf-no-probe>>

<<conf-pins>>

<<conf-diverged>>

<<conf-taken-in>>

<<conf-send>>

<<conf-many-fixtures>>

<<conf-many>>

<<conf-check>>

<<conf-withdraw>>

<<conf-withdrawals>>

<<conf-bound>>

<<conf-budgets>>

<<conf-costs>>

<<conf-interrupts>>

<<conf-checkpoints>>

<<conf-capabilities>>

<<conf-machine-handlers>>

<<conf-loads>>

<<conf-by-hand>>

<<conf-children>>

<<conf-invocation>>

<<conf-answered-durable>>

<<conf-reads-and-pure-writes>>

<<conf-read-turns>>

<<conf-told-after-resume>>

mod restore;

mod by_reference;

mod parks;

mod heard;

mod replies;

mod call_turns;

<<conf-arrival-order>>
```

The suite runs under wasm32 too, in node through
`wasm-bindgen-test-runner`, which is how the claim that the machine runs in
a browser is held to more than a build: `tools/wasm32-check` runs it
wherever the dev shell has the runner. Only the test that moves the
machine between threads is left out there, a browser having none.

The sweep is the strongest claim the suite makes, and it is only as strong
as its boundaries are fine. Each boundary falls between two of the
machine's commands; a crash inside a command — halfway through a store's
append, say — is the store's to survive, and the store's own suite
(`x0k:implementation/plan-vm/journal`) is where a torn tail is tested.
