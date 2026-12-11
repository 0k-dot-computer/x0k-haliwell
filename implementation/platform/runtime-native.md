# The native shell

```turtle folio:document
implementation:platform\/runtime-native a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "x0k-runtime-native: the machine's native shell. A tokio task drives the machine and carries out its commands: rows to a file journal as their canonical CBOR bytes, checkpoints in a view cache beside it, durability waits and edges on the blocking pool, cancellation through edges that can, edges installed in-process or as linked edge-ABI libraries, the machine's own handlers (wake, ingress, journal reads, egress, and loads answered from a seed store beside the journal), and each instance on the worker thread that made it, where a panic ends the cog Faulted. A host contract Dispatcher runs as an edge, in-process or as its linked library, and in both forms a withdrawn attempt is cancelled through the host's canceller and an undecided one probed by its position; a host that can do neither leaves the attempt to run and recovery to park it. It is the machine's first real consumer." ;
    x0k:concerns "shared-runtime", "embedding", "journal", "native" ;
    x0k:cites implementation:platform\/runtime,
        implementation:platform\/runtime-adapters,
        implementation:platform\/runtime-recovery,
        implementation:platform\/runtime-plan,
        implementation:plan-vm\/journal ;
    x0k:implements architecture:machine-of-cogs,
        architecture:execution-journal ;
    x0k:motivatedBy intent:ee2d8c8f-9786-df30-2d9c-7eeb77758a77 ;
    folio:tangleCrate "crates/x0k-runtime-native" ;
    folio:tangleRoot "src/lib.rs" .
```

The machine does no I/O. It answers each event with commands, and some
process around it carries them out (`x0k:implementation/platform/runtime`).
This chapter is that process for a native node: a tokio embedder over a
file journal. It adds no rule of its own. Whatever recovery, ordering or
refusal a cog meets here, the machine decided, and the simulated embedder
the machine's suite runs on would have met it the same way
(`x0k:implementation/platform/runtime-conformance`).

```x0k:transclude {ref="x0k:architecture/machine-of-cogs#7-how-a-cog-runs"}
```

## The crate

It depends on tokio, the journal and the machine. It is native only: its
committer thread and its blocking pool have no place in a browser, where
another embedder drives the same machine.

<a name="chunk-manifest"></a><sub>[`Cargo.toml`](../../crates/x0k-runtime-native/Cargo.toml) · `#manifest`</sub>

```toml {#manifest file="Cargo.toml"}
[package]
name = "x0k-runtime-native"
version = "0.1.0"
edition = { workspace = true }
license = "MIT"
description = "The machine's native shell: a tokio embedder that carries out the machine's commands against a file journal, runs edges on a blocking pool, and keeps each instance on the worker thread that made it."
repository = "https://github.com/0k-dot-computer/x0k-haliwell"
readme = "../../README.md"
keywords = ["haliwell", "wasm", "wasmtime", "capabilities", "sandbox"]

[dependencies]
# A cog's checkpoint file is named by the BLAKE3 of its id.
blake3 = "1"
thiserror = { workspace = true }
tokio = { workspace = true }
tracing = { workspace = true }
x0k-journal = { path = "../x0k-journal", version = "0.1.0" }
x0k-runtime = { path = "../x0k-runtime", version = "0.1.0" }
x0k-runtime-contract = { path = "../x0k-runtime-contract", version = "0.1.0" }
# An edge installed as its linked edge-ABI library; the crate links a
# dynamic loader, so it stays out of the browser's crates, as this one does.
x0k-edge-abi = { path = "../x0k-edge-abi", version = "0.1.0" }
# Optional PLAN/Gallowglass seed catalog and test adapter; default on in the
# monorepo and severed by publications that embed only native/WASM runtimes.
num-bigint = { version = "0.4", optional = true }

[features]
default = []
plan = [] # severed in this publication: its dependency is not published; enabling it does not build
x0k-checkout = [] # severed in this publication: its dependency is not published; enabling it does not build

[dev-dependencies]
serde_json = "1"
# The catalog's proof reads the repository's own modules, and keeps seeds in a
# scratch directory.
tempfile = "3"
x0k-runtime = { path = "../x0k-runtime", features = ["sim"] , version = "0.1.0" }
```

## Rows in a file

The plain-file journal keeps a row's body as its bytes, counted in the
record's header (`x0k:implementation/plan-vm/journal`, "A record"). A
machine row is kept as its kind and its canonical CBOR, as a
[`ByteRow`]: the bytes its identity and digest are taken over are the
bytes on the disk, and the record's hash chain is taken over them too. The
shell's store is `FileJournal<ByteRow>`, named [`MachineJournal`] here.

<a name="chunk-store-imports"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#store-imports`</sub>

```rust {#store-imports}
//! The machine's rows in either the plain-file journal or a pure in-memory
//! journal: each kept as its kind and its canonical CBOR, the bytes a row's
//! identity and digest are taken over, as a byte row.
use std::collections::BTreeMap;
use std::path::Path;
use std::time::Duration;

use x0k_journal::{
    Admission, Appended, ByteRow, CogId, CompactionStats, Durability, FileJournal, Head,
    JournalHold, JournalStore, MemoryJournal, Recorded, Result as JournalResult,
};
use x0k_runtime::row::Row;
use x0k_runtime_contract::Datum;

/// The journal the shell records machine rows in: either durable on disk
/// (`FileJournal`) or pure RAM (`MemoryJournal`, zero filesystem I/O).
#[derive(Clone)]
pub enum MachineJournal {
    File(FileJournal<ByteRow>),
    Memory(MemoryJournal<ByteRow>),
}

impl MachineJournal {
    /// Open a durable plain-file journal at `path`.
    pub fn open_as(path: impl AsRef<Path>) -> JournalResult<Self> {
        Ok(Self::File(FileJournal::open_as(path)?))
    }

    /// Create a pure in-memory journal with zero filesystem I/O.
    pub fn in_memory() -> Self {
        Self::Memory(MemoryJournal::new())
    }

    /// Whether this journal is backed purely by RAM (no filesystem I/O).
    pub fn is_in_memory(&self) -> bool {
        matches!(self, Self::Memory(_))
    }

    /// Path of the underlying journal file, or `None` for an in-memory journal.
    pub fn file_path(&self) -> Option<&Path> {
        match self {
            Self::File(f) => Some(f.path()),
            Self::Memory(_) => None,
        }
    }

    /// Path of the underlying journal file (empty path for an in-memory journal).
    pub fn path(&self) -> &Path {
        self.file_path().unwrap_or_else(|| Path::new(""))
    }

    /// Read an existing plain-file journal without opening a writer lock.
    pub fn read_existing_as(path: impl AsRef<Path>) -> JournalResult<Vec<Recorded<ByteRow>>> {
        FileJournal::read_existing_as(path)
    }

    /// Read rows of selected kinds from an existing plain-file journal.
    pub fn read_existing_kinds_as(path: impl AsRef<Path>, kinds: &[&str]) -> JournalResult<Vec<Recorded<ByteRow>>> {
        FileJournal::read_existing_kinds_as(path, kinds)
    }

    /// Wait up to `bound` for any writer holding the plain-file journal at `path` to release it.
    pub fn let_go_within(path: impl AsRef<Path>, bound: Duration) -> JournalResult<bool> {
        FileJournal::<ByteRow>::let_go_within(path, bound)
    }

    /// Try to acquire an exclusive writer hold on the plain-file journal at `path`.
    pub fn try_hold(path: impl AsRef<Path>) -> JournalResult<Option<JournalHold>> {
        FileJournal::<ByteRow>::try_hold(path)
    }

    /// Commit every row written so far (no-op for in-memory journals).
    pub fn commit(&self) -> JournalResult<()> {
        match self {
            Self::File(f) => f.commit(),
            Self::Memory(_) => Ok(()),
        }
    }

    /// Number of commits made (0 for in-memory journals).
    pub fn commits(&self) -> u64 {
        match self {
            Self::File(f) => f.commits(),
            Self::Memory(_) => 0,
        }
    }

    /// Bytes committed on disk (0 for in-memory journals).
    pub fn committed_bytes(&self) -> u64 {
        match self {
            Self::File(f) => f.committed_bytes(),
            Self::Memory(_) => 0,
        }
    }

    /// Current journal bytes (on-disk file size, or 0 for pure RAM journals).
    pub fn disk_bytes(&self) -> u64 {
        match self {
            Self::File(f) => f.bytes(),
            Self::Memory(_) => 0,
        }
    }

    /// Number of retained rows currently held in memory (or in the file journal).
    pub fn row_count(&self) -> usize {
        match self {
            Self::File(f) => f.row_count(),
            Self::Memory(m) => m.row_count(),
        }
    }

    /// Prune rows strictly before `keep_from_position` for `cog_id` in RAM.
    /// No-op returning 0 for durable file journals (use `compact_keeping` instead).
    pub fn prune_before(&self, cog_id: &CogId, keep_from_position: u64) -> usize {
        match self {
            Self::File(_) => 0,
            Self::Memory(m) => m.prune_before(cog_id, keep_from_position),
        }
    }

    /// Atomically compact a durable file journal keeping row 0 and rows at or past
    /// each cog's `keep_from` position; for an in-memory journal, prunes each cog in place.
    pub fn compact_keeping(
        &self,
        keep: &BTreeMap<CogId, u64>,
        retain_unlisted: bool,
    ) -> JournalResult<CompactionStats> {
        match self {
            Self::File(f) => f.compact_keeping(keep, retain_unlisted),
            Self::Memory(m) => {
                let before_bytes = m.estimated_bytes();
                let mut dropped_rows: u64 = 0;
                for (cog_id, &keep_from) in keep {
                    dropped_rows += m.prune_before(cog_id, keep_from) as u64;
                }
                Ok(CompactionStats {
                    before_bytes,
                    after_bytes: m.estimated_bytes(),
                    dropped_rows,
                    kept_rows: m.row_count() as u64,
                })
            }
        }
    }
}

impl Durability for MachineJournal {
    fn durable(&self, cog_id: &CogId) -> Option<u64> {
        match self {
            Self::File(f) => f.durable(cog_id),
            Self::Memory(m) => m.durable(cog_id),
        }
    }

    fn wait_durable(&self, cog_id: &CogId, position: u64) -> JournalResult<()> {
        match self {
            Self::File(f) => f.wait_durable(cog_id, position),
            Self::Memory(m) => m.wait_durable(cog_id, position),
        }
    }

    fn pipelined(&self) -> bool {
        match self {
            Self::File(f) => f.pipelined(),
            Self::Memory(m) => m.pipelined(),
        }
    }
}

impl JournalStore for MachineJournal {
    type Row = ByteRow;

    fn append(&self, cog_id: &CogId, row: ByteRow, admit: &dyn Fn(&Head<'_>) -> Admission) -> JournalResult<Appended> {
        match self {
            Self::File(f) => f.append(cog_id, row, admit),
            Self::Memory(m) => m.append(cog_id, row, admit),
        }
    }

    fn read(&self, cog_id: &CogId, from: u64, upto: u64) -> JournalResult<Vec<Recorded<ByteRow>>> {
        match self {
            Self::File(f) => f.read(cog_id, from, upto),
            Self::Memory(m) => m.read(cog_id, from, upto),
        }
    }

    fn read_cursors(&self, cog_id: &CogId, from: u64, upto: u64) -> JournalResult<Vec<Recorded<ByteRow>>> {
        match self {
            Self::File(f) => f.read_cursors(cog_id, from, upto),
            Self::Memory(m) => m.read_cursors(cog_id, from, upto),
        }
    }

    fn next_position(&self, cog_id: &CogId) -> JournalResult<u64> {
        match self {
            Self::File(f) => f.next_position(cog_id),
            Self::Memory(m) => m.next_position(cog_id),
        }
    }

    fn executions(&self) -> JournalResult<Vec<CogId>> {
        match self {
            Self::File(f) => f.executions(),
            Self::Memory(m) => m.executions(),
        }
    }

    fn verify(&self, cog_id: &CogId) -> JournalResult<()> {
        match self {
            Self::File(f) => f.verify(cog_id),
            Self::Memory(m) => m.verify(cog_id),
        }
    }
}
```

<a name="chunk-store-fault"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#store-fault`</sub>

```rust {#store-fault}
/// Why a stored row is not a machine row, by position.
#[derive(Debug, thiserror::Error, PartialEq, Eq)]
pub enum StoredRowFault {
    #[error("the row at {position} is not canonical CBOR: {why}")]
    NotCanonical { position: u64, why: String },
    #[error("the row at {position} is not a machine row: {why}")]
    NotARow { position: u64, why: String },
}
```

<a name="chunk-store-rows"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#store-rows`</sub>

```rust {#store-rows}
/// A machine row as the file journal keeps it.
pub fn stored_row(row: &Row) -> ByteRow {
    ByteRow::new(row.body.kind(), row.to_datum().to_cbor())
}

/// The machine row a stored row holds.
pub fn machine_row(recorded: Recorded<ByteRow>) -> Result<Recorded<Row>, StoredRowFault> {
    let position = recorded.position;
    let datum = Datum::from_cbor(&recorded.row.body)
        .map_err(|malformed| StoredRowFault::NotCanonical { position, why: format!("{malformed:?}") })?;
    let row = Row::from_datum(&datum).map_err(|not| StoredRowFault::NotARow { position, why: not.0 })?;
    Ok(Recorded { execution: recorded.execution, position, seq: recorded.seq, row })
}
```

<a name="chunk-store-module"></a><sub>[`src/store.rs`](../../crates/x0k-runtime-native/src/store.rs) · `#store-module` · assembles [store-imports](#chunk-store-imports) · [store-fault](#chunk-store-fault) · [store-rows](#chunk-store-rows)</sub>

```rust {#store-module file="src/store.rs"}
<<store-imports>>

<<store-fault>>

<<store-rows>>
```

## Edges

An edge may block, so the shell calls it on tokio's blocking pool, and the
machine hears its answer as an event when it comes; nothing about its
waiting reaches the machine. A host contract `Dispatcher` is an edge
through an adapter: each attempt is admitted under the grant the edge was
given and handled, its position given as the request's, and its failure
kept as the edge said it. A withdrawn attempt is cancelled through the
canceller the host hands out, by the attempt's operation and position, and
a probe is the host's own, of the attempt at its position. A host that
hands out no canceller cannot stop an attempt, and it runs to its answer;
a host with no probe cannot say, and recovery parks the effect.

The grant an edge was given also bounds arguments, and the machine holds
an effect to those bounds at its boundary, before any handler
(`x0k:implementation/platform/runtime-adapters`). An edge states the
argument scopes its grant holds and where each bounded argument lies in
a request, and the shell carries both onto every install the edge
answers when a cog is admitted: whatever install a launcher names, its
scopes are narrowed by the grant of the edge that will answer it, so an
effect outside them is refused by the machine and never reaches the
edge. The edge's own admission still holds the grant. A `DispatcherEdge`
states its grant's scopes and its host's places, and a `LibraryEdge`
states what its library states (below); an edge that cannot state its
grant keeps the default and is held by its own admission alone.

A `DispatcherEdge` hands its dispatcher the effect it performs or probes
as every other edge form does: the request's `cog` names the cog, the
effect's first position and the attempt's. A dispatcher that must know
which call an effect was issued for, such as the cell host's cog edge
stamping a session with its asker, asks the shell with them
(`Shell::call_of`): the machine answers by journal position, the same
however late the attempt is performed.

<a name="chunk-edges-imports"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#edges-imports`</sub>

```rust {#edges-imports}
//! Edges as the native shell runs them: on a blocking pool, each answer
//! posted back to the machine as it comes.
use std::collections::{BTreeMap, BTreeSet};
use std::sync::{Arc, Condvar, Mutex, PoisonError};

use x0k_runtime::ids::{EffectName, Position, Tag};
use x0k_runtime::row::AttemptResult;
use x0k_runtime::tape::{Tape, TapeReport};
use x0k_edge_abi::library::LinkedLibrary;
use x0k_runtime_contract::{
    dispatch, ArgumentPlaces, ArgumentScopes, Canceller, Datum, Dispatcher, EdgeFailure, Failure, Grant, OperationId,
    Probed, Effect, ForCog,
};
```

<a name="chunk-edges-trait"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#edges-trait`</sub>

```rust {#edges-trait}
/// A native edge, by the artifact it is bound under. It may block: the
/// shell calls it off the machine's task, and the machine hears its answer
/// as an event.
pub trait EdgeHandler: Send + Sync {
    /// Perform the attempt at `attempt` of `effect`.
    fn perform(&self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> AttemptResult;

    /// Perform the attempt, and say what is recorded beside its outcome in
    /// the result row: where the answer came from, for an edge that answers
    /// from something other than the world. For an operation its interface
    /// declares answered by reference, `reference` names what reads the
    /// answer again (`reread`); the row records it in the answer's place.
    /// An edge with nothing to say keeps this default.
    fn performed(&self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> (AttemptResult, Option<Datum>) {
        (self.perform(effect, attempt, tag, arg), None)
    }

    /// `performed`, and the spelling of the type a returned answer was
    /// written from, when the edge wrote it from one
    /// (`EffectResult::typed`). An edge that writes no answer from a type
    /// keeps this default, and each of its answers is walked.
    fn performed_typed(&self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum)
        -> (AttemptResult, Option<Datum>, Option<Datum>) {
        let (outcome, recorded) = self.performed(effect, attempt, tag, arg);
        (outcome, recorded, None)
    }

    /// What `reference` reads, on resume: the answer this edge gave beside
    /// it to the attempt at `attempt` of `effect`, an operation its
    /// interface declares answered by reference. It performs nothing. An
    /// edge that answers nothing by reference keeps this default, which
    /// fails.
    fn reread(&self, effect: &EffectName, attempt: Position, tag: &Tag, reference: &Datum) -> AttemptResult {
        let _ = (effect, attempt, reference);
        AttemptResult::Failed(EdgeFailure::Refused(format!("{} answers nothing by reference", tag.op.0)))
    }

    /// Whether `effect`, last attempted at `attempt` and left with no
    /// result, happened, as far as the edge can say.
    fn probe(&self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> Probed {
        let _ = (effect, attempt, tag, arg);
        Probed::Unknowable
    }

    /// Cancel the attempt at `attempt` of `effect`, which its program
    /// withdrew. An edge that can stop it does, and its `perform` answers
    /// how far the attempt got, as the effect recovery contract names it:
    /// `NotPerformed` when nothing reached the world, `Unknown` when the
    /// act had begun. The machine records that answer and never hands it to
    /// the program. It may be called before `perform` begins, or after it
    /// ends. An edge that cannot cancel keeps this default, and its attempt
    /// runs to its answer.
    fn cancel(&self, effect: &EffectName, attempt: Position, tag: &Tag) {
        let _ = (effect, attempt, tag);
    }

    /// The argument scopes this edge's grant holds every request to. The
    /// shell narrows each install the edge answers by them, so the machine
    /// refuses an effect outside them before the edge is asked. An edge
    /// that cannot state its grant keeps the default.
    fn scopes(&self) -> ArgumentScopes {
        ArgumentScopes::default()
    }

    /// Where each argument this edge bounds lies in a request of
    /// `operation`, carried onto the install beside its scopes.
    fn places(&self, operation: &OperationId) -> ArgumentPlaces {
        let _ = operation;
        ArgumentPlaces::default()
    }

    /// The shapes this edge declares `operation` takes and gives, recorded
    /// beside the install as evidence and held at the machine's boundary.
    /// An edge that declares none keeps the default.
    fn shapes(&self, operation: &OperationId) -> x0k_runtime_contract::shape::DeclaredShapes {
        let _ = operation;
        Default::default()
    }

    /// What this edge declares `operation` does, where it can say. The
    /// shell refuses an install that claims a less cautious side-effect
    /// class for an operation than its edge declares
    /// (`x0k:architecture/value-shapes` §4). An edge that cannot say keeps
    /// the default, and its installs are taken as they claim.
    fn declared(&self, operation: &OperationId) -> Option<x0k_runtime_contract::Declaration> {
        let _ = operation;
        None
    }

    /// The digest an answer this edge gave by reference is recorded under,
    /// when it keeps the answer from being confirmed by a guess; `None` takes the machine's own.
    fn answer_digest(&self, tag: &Tag, answer: &Datum) -> Option<String> {
        let _ = (tag, answer);
        None
    }
}
```

<a name="chunk-edges-dispatcher"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#edges-dispatcher`</sub>

```rust {#edges-dispatcher}
/// A host contract `Dispatcher` as an edge: each attempt is admitted under
/// `grant` and handled, the attempt's position given as the request's.
pub struct DispatcherEdge<D> {
    host: Mutex<D>,
    grant: Grant,
    /// What stops the host's requests, held apart from the host, which a
    /// perform holds while the host handles it.
    canceller: Option<Arc<dyn Canceller>>,
}

impl<D: Dispatcher + Send> DispatcherEdge<D> {
    pub fn new(host: D, grant: Grant) -> DispatcherEdge<D> {
        let canceller = host.canceller();
        DispatcherEdge { host: Mutex::new(host), grant, canceller }
    }
}

/// The cog an attempt is made for, and the effect it is an attempt of: what
/// a dispatcher asks the machine which call's turn issued it by.
fn for_cog(effect: &EffectName, attempt: Position) -> ForCog<'_> {
    ForCog { cog: effect.cog_id.as_str(), effect: effect.first, attempt }
}

fn operation_of(tag: &Tag) -> Result<OperationId, AttemptResult> {
    OperationId::new(&tag.interface.0, &tag.op.0)
        .map_err(|not| AttemptResult::Failed(EdgeFailure::Refused(format!("{not:?}"))))
}

impl<D: Dispatcher + Send> EdgeHandler for DispatcherEdge<D> {
    fn perform(&self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> AttemptResult {
        self.performed(effect, attempt, tag, arg).0
    }

    /// The host's answer, and what it recorded beside it, an answer's cost
    /// among it, for the machine to journal and charge.
    fn performed(&self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> (AttemptResult, Option<Datum>) {
        let (outcome, recorded, _) = self.performed_typed(effect, attempt, tag, arg);
        (outcome, recorded)
    }

    fn performed_typed(&self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum)
        -> (AttemptResult, Option<Datum>, Option<Datum>) {
        let operation = match operation_of(tag) {
            Ok(operation) => operation,
            Err(refused) => return (refused, None, None),
        };
        let request = Effect { position: Some(attempt), cog: Some(for_cog(effect, attempt)), ..Effect::of(&operation, arg) };
        let mut host = self.host.lock().unwrap_or_else(|poisoned| poisoned.into_inner());
        match dispatch(&mut *host, &self.grant, request) {
            Ok(dispatched) => {
                let answer = dispatched.answer;
                (AttemptResult::Returned(answer.value), answer.recorded.map(Datum::Map), answer.typed)
            }
            Err(Failure::Edge { failure, .. }) => (AttemptResult::Failed(failure), None, None),
            Err(refused) => (AttemptResult::Failed(EdgeFailure::Refused(refused.to_string())), None, None),
        }
    }

    fn probe(&self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> Probed {
        let Ok(operation) = operation_of(tag) else { return Probed::Unknowable };
        let mut host = self.host.lock().unwrap_or_else(|poisoned| poisoned.into_inner());
        let binding = host.binding_of(&operation);
        let request = Effect { position: Some(attempt), cog: Some(for_cog(effect, attempt)), ..Effect::of(&operation, arg) };
        host.probe(request, binding.as_ref()).unwrap_or(Probed::Unknowable)
    }

    fn cancel(&self, _: &EffectName, attempt: Position, tag: &Tag) {
        if let (Some(canceller), Ok(operation)) = (&self.canceller, operation_of(tag)) {
            canceller.cancel(&operation, attempt);
        }
    }

    fn scopes(&self) -> ArgumentScopes {
        self.grant.arguments.clone()
    }

    fn places(&self, operation: &OperationId) -> ArgumentPlaces {
        self.host.lock().unwrap_or_else(|poisoned| poisoned.into_inner()).argument_places(operation)
    }

    fn shapes(&self, operation: &OperationId) -> x0k_runtime_contract::shape::DeclaredShapes {
        self.host.lock().unwrap_or_else(|poisoned| poisoned.into_inner()).shape_of(operation)
    }

    fn declared(&self, operation: &OperationId) -> Option<x0k_runtime_contract::Declaration> {
        self.host.lock().unwrap_or_else(|poisoned| poisoned.into_inner()).declaration_of(operation)
    }
}
```

An edge has two build forms (`core-and-edges` §4): linked in-process,
where its handler is a `Dispatcher`, and a library exporting the edge-ABI
entries, so it can be reloaded. Both are ways of installing the same
handler. The library form is installed here linked into the process: a
`LinkedLibrary` (`x0k:implementation/platform/runtime-library`) opened
over the library's object, each attempt one call to the entry its
operation names, `interface/op`, the argument crossing as its JSON and
the answer as the datum envelope. A host's `Dispatcher` offered as a
library (`DispatchLibrary`) is exactly such an object, so an edge built
as a `Dispatcher` installs both ways, and a conformance suite run against
both shows they answer alike. A library edge names each attempt to its
library by position (`x0k_edge_call_at`), so a withdrawn attempt is
cancelled and an undecided one probed through the library's own entries
(`x0k:implementation/plan-vm/edge-abi`, "A call's position"); a library
that has neither cannot stop the attempt or say whether it happened, and
recovery parks it, as it parks any edge that cannot say.

A library states the argument scopes its grant holds and where each
bounded argument lies in a request of an entry
(`x0k:implementation/plan-vm/edge-abi`, "What a library's grant
bounds"), and a `LibraryEdge` states them as its own: the scopes read
once, when the edge is made, the places per operation. So the shell
narrows a library edge's install exactly as it narrows a
`DispatcherEdge`'s, and the machine refuses an effect outside the
library's grant before the library is called. A library that states
nothing gives no scopes and the default places: the machine bounds none
of its arguments, and the library's own admission still refuses a call
outside its grant. That is the poorer form, and it fails closed. A
statement that does not read is taken the same way, with a warning that
names it.

<a name="chunk-edges-library"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#edges-library`</sub>

```rust {#edges-library}
/// A linked edge-ABI library as an edge: each attempt is one call to the
/// entry its operation names, `interface/op`.
pub struct LibraryEdge {
    library: LinkedLibrary<'static>,
    /// The argument scopes the library's grant holds, read when the edge
    /// is made: they do not change while the library is open.
    scopes: ArgumentScopes,
}

impl LibraryEdge {
    pub fn new(library: LinkedLibrary<'static>) -> LibraryEdge {
        let scopes = library.scopes().unwrap_or_else(|failure| {
            tracing::warn!(%failure, "a library's argument scopes do not read; the machine bounds none of its \
                arguments, and the library's own admission holds its grant");
            ArgumentScopes::default()
        });
        LibraryEdge { library, scopes }
    }
}

impl EdgeHandler for LibraryEdge {
    fn perform(&self, _: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> AttemptResult {
        let operation = match operation_of(tag) {
            Ok(operation) => operation,
            Err(refused) => return refused,
        };
        let request = Effect { position: Some(attempt), ..Effect::of(&operation, arg) };
        match self.library.ask(&operation.to_string(), request) {
            Ok(answer) => AttemptResult::Returned(answer.value),
            Err(failure) => AttemptResult::Failed(EdgeFailure::from(failure)),
        }
    }

    fn probe(&self, _: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> Probed {
        let Ok(operation) = operation_of(tag) else { return Probed::Unknowable };
        let request = Effect { position: Some(attempt), ..Effect::of(&operation, arg) };
        self.library.probe(&operation.to_string(), request).unwrap_or(Probed::Unknowable)
    }

    fn cancel(&self, _: &EffectName, attempt: Position, tag: &Tag) {
        if let Ok(operation) = operation_of(tag) {
            self.library.cancel(&operation.to_string(), attempt);
        }
    }

    fn scopes(&self) -> ArgumentScopes {
        self.scopes.clone()
    }

    fn places(&self, operation: &OperationId) -> ArgumentPlaces {
        self.library.places(&operation.to_string()).unwrap_or_else(|failure| {
            tracing::warn!(%operation, %failure, "a library's argument places do not read; the machine reads each \
                bounded argument from the request's field of its name");
            ArgumentPlaces::default()
        })
    }
}
```

<a name="chunk-edges-module"></a><sub>[`src/edges.rs`](../../crates/x0k-runtime-native/src/edges.rs) · `#edges-module` · assembles [edges-imports](#chunk-edges-imports) · [edges-trait](#chunk-edges-trait) · [edges-dispatcher](#chunk-edges-dispatcher) · [edges-library](#chunk-edges-library) · [edges-tape](#chunk-edges-tape)</sub>

```rust {#edges-module file="src/edges.rs"}
<<edges-imports>>

<<edges-trait>>

<<edges-dispatcher>>

<<edges-library>>

<<edges-tape>>
```

A tape is an edge too (`x0k:implementation/platform/runtime-tape`): one
made from a journal, to re-run a changed procedure against it, or one
written by hand, a scripted stand-in for an agent, a clock or a store. The
shell asks an edge for one attempt and hears that attempt's outcome, while
a tape gives each result in its turn, which may come after a later
attempt reaches it. So a tape's perform plays the attempt and then waits
until the tape gives that attempt's result; the attempt whose arrival
makes an earlier-held result due wakes the perform that waits for it.
Each perform runs on the shell's blocking pool, so a perform that waits
holds nothing else. An attempt its program withdraws while it waits
answers that it was not performed, which the machine records and never
hands to the program. The tape changes nothing in the world, so its probe
is the tape's own exact answer.

What a tape records beside each result, where it came from (the
journal or script and its pin, the step, a divergence), goes into the
result row as on the simulated machine: an edge's `performed` answers it
beside the outcome, and the shell writes both.

<a name="chunk-edges-tape"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#edges-tape`</sub>

```rust {#edges-tape}
/// A tape as a native edge: each attempt is played, and its perform
/// answers once the tape gives that attempt's result.
pub struct TapeEdge {
    state: Mutex<TapeState>,
    given: Condvar,
}

struct TapeState {
    tape: Tape,
    /// Each result the tape gave that its perform has not taken yet, with
    /// what is recorded beside it.
    played: BTreeMap<(EffectName, Position), (AttemptResult, Option<Datum>)>,
    /// The attempts whose performs wait for their result.
    waiting: BTreeSet<(EffectName, Position)>,
}

impl TapeEdge {
    /// `tape` as an edge. Install it for the interfaces it answers
    /// (`Tape::install`) before it is made one, and mount it under its
    /// artifact.
    pub fn new(tape: Tape) -> TapeEdge {
        TapeEdge {
            state: Mutex::new(TapeState { tape, played: BTreeMap::new(), waiting: BTreeSet::new() }),
            given: Condvar::new(),
        }
    }

    /// What the tape says of the run so far: how many of its steps were
    /// made, and where the run left it.
    pub fn report(&self) -> TapeReport {
        self.state.lock().unwrap_or_else(PoisonError::into_inner).tape.report()
    }
}

impl EdgeHandler for TapeEdge {
    fn perform(&self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> AttemptResult {
        self.performed(effect, attempt, tag, arg).0
    }

    fn performed(&self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> (AttemptResult, Option<Datum>) {
        let key = (effect.clone(), attempt);
        let mut state = self.state.lock().unwrap_or_else(PoisonError::into_inner);
        let given = state.tape.perform(effect, attempt, tag, arg);
        state.played.extend(given.into_iter()
            .map(|played| ((played.effect, played.attempt), (played.outcome, Some(played.recorded)))));
        self.given.notify_all();
        state.waiting.insert(key.clone());
        loop {
            if let Some(outcome) = state.played.remove(&key) {
                state.waiting.remove(&key);
                return outcome;
            }
            state = self.given.wait(state).unwrap_or_else(PoisonError::into_inner);
        }
    }

    fn probe(&self, effect: &EffectName, _: Position, _: &Tag, _: &Datum) -> Probed {
        self.state.lock().unwrap_or_else(PoisonError::into_inner).tape.probe(effect)
    }

    fn cancel(&self, effect: &EffectName, attempt: Position, _: &Tag) {
        let key = (effect.clone(), attempt);
        let mut state = self.state.lock().unwrap_or_else(PoisonError::into_inner);
        if state.waiting.contains(&key) {
            let withdrawn = EdgeFailure::NotPerformed("withdrawn before the tape gave its result".into());
            state.played.entry(key).or_insert((AttemptResult::Failed(withdrawn), None));
            self.given.notify_all();
        }
    }
}
```

## Keys for sealed calls

A host binds keys to each cog whose cell declares withdrawable calls
(`Shell::bind_keys`), as it mounts an edge. The shell seals with them what
the machine marks (`x0k:implementation/platform/runtime-sealed-calls`):

- **A sealed call's request** is sealed when the shell accepts the call,
  before the machine hears it (`Shell::sealed_input_of_family`). The call's
  first seal creates its key, and the keys make it durable before they
  answer, so the key is on disk before any row sealed under it. A request
  the keys refuse is refused by name (`NoOutcome::Unsealed`): the call never
  arrived, and the cog serves on. An input under an id the machine already
  heard or withdrew is not sealed again: the machine answers it from what
  it recorded, or refuses it as withdrawn.
- **Every other row of the call** is sealed as the machine appends it. The
  rows one step appends for one call are sealed together, in one seal. A
  row the keys refuse to seal is written in no form: the cog stops by name,
  the shell performs nothing more the same step asked of it, and a later
  resume replays from what was written. Each chunk's label names its row's
  kind, cog and position, so a ciphertext opens only in its own row.
- **A resume's sealed rows** are opened as the machine asks
  (`Command::Open`), and so is a reply read back for a caller that asks
  again, and every row of a turn read back by its caller's id.
- **A destroy** waits until the row it follows is durable, on the blocking
  pool. A withdrawal's caller is answered once its rows are durable and
  its sealed calls' keys destroyed; one whose destroy was refused is told so
  by name (`WithdrawRefused::NotErased`). A refused destroy is logged by
  name, and every open of the cog asks for it again.

The keys are the host's. On an x0k node they are an erasable key edge
(`x0k:implementation/edges/erasable-keys`) bound to the cell's domain; the
shell knows only calls and chunks.

<a name="chunk-keys-module"></a><sub>[`src/keys.rs`](../../crates/x0k-runtime-native/src/keys.rs) · `#keys-module`</sub>

```rust {#keys-module file="src/keys.rs"}
//! The keys a host binds for its cogs' sealed calls, and how the shell
//! seals, opens and destroys with them
//! (`corpora/x0k/implementation/platform/runtime-native.md`).
use std::collections::BTreeMap;

use x0k_journal::{CogId, Durability};
use x0k_runtime::ids::Position;
use x0k_runtime::machine::Unopened;
use x0k_runtime::row::{Row, Sealed};
use x0k_runtime_contract::Datum;

use crate::store::MachineJournal;

/// Why the keys performed nothing, with the supplier's own refusal as its
/// source.
#[derive(Debug, thiserror::Error)]
#[error("the keys refused: {0}")]
pub struct KeysRefused(#[source] pub Box<dyn std::error::Error + Send + Sync>);

/// Why a sealed call's request or row was not sealed, so not written.
#[derive(Debug, Clone, thiserror::Error)]
pub enum NotSealed {
    #[error("no keys are bound for its cog")]
    Unbound,
    #[error("its call's key was destroyed")]
    Destroyed,
    #[error("the keys answered {answered} chunks for {asked}")]
    Miscounted { asked: usize, answered: usize },
    #[error("the row holds nothing to seal")]
    Empty,
    #[error("{0}")]
    Refused(#[source] std::sync::Arc<KeysRefused>),
}

/// What seals, opens and destroys one cog's sealed calls: its host's keys,
/// bound to the cell the cog serves. The runtime relies on one contract:
/// a call's key is named by the cell and the call, never by the cog, and
/// every cog of a cell is bound keys that reach the same calls' keys. A
/// running cog destroys the keys of calls an ended cog of its cell heard
/// (`x0k:implementation/platform/runtime-sealed-calls`, "An ended cog's
/// calls").
pub trait CallKeys: Send + Sync {
    /// Seal each `(label, plaintext)` item under `call`'s key, the call's
    /// first seal creating the key durably before it answers: each item's
    /// ciphertext, in order, or `None` once the call's key was destroyed.
    fn seal(&self, call: &str, items: &[(String, Vec<u8>)]) -> Result<Option<Vec<Vec<u8>>>, KeysRefused>;
    /// Open each `(label, ciphertext)` item under `call`'s key: each
    /// item's plaintext, in order, or why they did not open.
    fn open(&self, call: &str, items: &[(String, &[u8])]) -> Result<Vec<Vec<u8>>, Unopened>;
    /// Destroy the keys of `calls`.
    fn destroy(&self, calls: &[String]) -> Result<(), KeysRefused>;
}

/// The request of the sealed call `id`, given `arg`, sealed with `keys`
/// as the machine's arrival row holds it; or why it was not.
pub(crate) fn sealed_request(keys: Option<&dyn CallKeys>, id: &str, arg: &Datum) -> Result<Sealed, NotSealed> {
    let keys = keys.ok_or(NotSealed::Unbound)?;
    let items = x0k_runtime::sealed::arrival_to_seal(&x0k_runtime::request_of(id, arg.clone()));
    Ok(Sealed { call: id.to_string(), chunks: sealed_chunks(keys.seal(id, &items), items.len())? })
}

/// What one seal of `asked` items answered, as their chunks.
fn sealed_chunks(answered: Result<Option<Vec<Vec<u8>>>, KeysRefused>, asked: usize) -> Result<Vec<Vec<u8>>, NotSealed> {
    match answered {
        Ok(Some(chunks)) if chunks.len() == asked => Ok(chunks),
        Ok(Some(chunks)) => Err(NotSealed::Miscounted { asked, answered: chunks.len() }),
        Ok(None) => Err(NotSealed::Destroyed),
        Err(refused) => Err(NotSealed::Refused(std::sync::Arc::new(refused))),
    }
}

/// Each `(position, row, call)` as its journal holds it, sealed with
/// `keys`, one seal for each call; or why it was not sealed.
pub(crate) fn sealed_rows(keys: Option<&dyn CallKeys>, cog_id: &CogId, rows: Vec<(Position, Row, String)>)
    -> BTreeMap<Position, Result<Row, NotSealed>> {
    let mut out = BTreeMap::new();
    let mut by_call: BTreeMap<String, Vec<(Position, Row, usize)>> = BTreeMap::new();
    let mut items: BTreeMap<String, Vec<(String, Vec<u8>)>> = BTreeMap::new();
    for (at, row, call) in rows {
        let Some(chunks) = row.to_seal(cog_id, at) else {
            out.insert(at, Err(NotSealed::Empty));
            continue;
        };
        by_call.entry(call.clone()).or_default().push((at, row, chunks.len()));
        items.entry(call).or_default().extend(chunks);
    }
    for (call, rows) in by_call {
        let items = items.remove(&call).unwrap_or_default();
        let sealed = match keys {
            None => Err(NotSealed::Unbound),
            Some(keys) => sealed_chunks(keys.seal(&call, &items), items.len()),
        };
        let mut chunks = sealed.map(Vec::into_iter);
        for (at, row, count) in rows {
            let written = match &mut chunks {
                Ok(chunks) => Ok(row.sealed_as(&call, chunks.by_ref().take(count).collect())),
                Err(why) => Err(why.clone()),
            };
            out.insert(at, written);
        }
    }
    out
}

/// What the sealed `row`, the row at `at` of `cog_id`, holds, opened with
/// `keys`.
pub(crate) fn opened_row(keys: Option<&dyn CallKeys>, cog_id: &CogId, at: Position, row: &Row) -> Result<Datum, Unopened> {
    let keys = keys.ok_or_else(|| Unopened::Refused("no keys are bound for its cog".into()))?;
    let (call, items) = row.to_open(cog_id, at).ok_or(Unopened::Forged)?;
    let plain = keys.open(call, &items)?;
    x0k_runtime::sealed::content_of(&plain).map_err(|_| Unopened::Forged)
}

/// `row`, the row at `at` of `cog_id`, read back for a caller, opened first
/// when it is sealed.
pub(crate) fn readable(keys: Option<&dyn CallKeys>, cog_id: &CogId, at: Position, row: Row) -> Result<Row, Unopened> {
    match row.sealed {
        None => Ok(row),
        Some(_) => opened_row(keys, cog_id, at, &row).and_then(|content| row.opened_with(&content).map_err(|_| Unopened::Forged)),
    }
}

/// Once `cog_id`'s row at `after` is durable in `store`, destroy the keys
/// of `calls` with `keys`, and log what that achieved: why they were not
/// destroyed, when they were not.
pub(crate) fn destroy_after(store: &MachineJournal, cog_id: &CogId, after: Position, keys: Option<&dyn CallKeys>, calls: &[String])
    -> Option<String> {
    let durable = store.wait_durable(cog_id, after).is_ok() && store.durable(cog_id).is_some_and(|upto| upto >= after);
    let destroyed = match (durable, keys) {
        (false, _) => Some("the row it follows is not durable".to_string()),
        (true, None) => Some("no keys are bound for its cog".to_string()),
        (true, Some(keys)) => keys.destroy(calls).err().map(|refused| refused.to_string()),
    };
    match &destroyed {
        None => tracing::info!(event_type = "runtime.sealed.destroyed", cog = %cog_id.as_str(), calls = calls.len(),
            "the keys of withdrawn sealed calls were destroyed"),
        Some(why) => tracing::warn!(event_type = "runtime.sealed.destroy_refused", cog = %cog_id.as_str(), calls = calls.len(),
            %why, "the keys of withdrawn sealed calls were not destroyed; the cog's next open asks again"),
    }
    destroyed
}
```

## Checkpoints beside the journal

A checkpoint is a view of a cog's journal (`execution-journal` §3): the
cog's fold and its instance's bytes at one position, naming the digest of
the row before it. It is a cache with no semantics. The machine uses one
only while the row it names stands unchanged, so a resume that finds none,
or one that no longer stands, replays from the first row and reaches the
same state. Deleting every checkpoint changes nothing but the time the
next resume takes.

So the shell keeps the newest checkpoint of each cog on disk beside the
journal, in a directory named after it (`journal.x0kj.checkpoints/`), one
file per cog named by the BLAKE3 of its id. A file holds the checkpoint
as canonical CBOR, with the cog's id inside so a file is never read as
another cog's. It is written beside its final name and renamed over it, so
a reader finds the old checkpoint or the new one whole. It is never
flushed: a crash that loses or tears it costs a replay. A file that does
not read back as the cog's checkpoint is treated as no file.

Only the newest is kept. Each checkpoint replaces its cog's one file, and
a staged file a crash leaves behind is overwritten by the cog's next one.
However often a cog is checkpointed, then, the directory holds at most one
checkpoint and one staged file per cog. A carried cell is checkpointed at
every receive (`x0k:implementation/platform/runtime-evolve`), so what it
costs is written bytes, a checkpoint per call, and never space.

What this buys is the cost law (`execution-journal`, "What a crash
leaves"): a resume reads the rows from the checkpoint's position on, by
position, and folds only those. A process that restarts no longer pays for
the cog's whole history, which it did while checkpoints lived only in the
process that made them.

<a name="chunk-views-module"></a><sub>[`src/views.rs`](../../crates/x0k-runtime-native/src/views.rs) · `#views-module`</sub>

```rust {#views-module file="src/views.rs"}
//! Checkpoints kept beside the journal: one file per cog, holding its
//! newest checkpoint as canonical CBOR. A cache with no semantics:
//! deleting it changes nothing but how many rows a resume folds.

use std::fs;
use std::path::{Path, PathBuf};

use x0k_journal::CogId;
use x0k_runtime::checkpoint::Checkpoint;
use x0k_runtime_contract::Datum;

use std::collections::BTreeMap;
use std::sync::{Arc, Mutex, PoisonError};

#[derive(Clone, Debug)]
enum CheckpointsBacking {
    Disk(PathBuf),
    Memory(Arc<Mutex<BTreeMap<CogId, Checkpoint>>>),
}

/// The newest checkpoint of each cog, kept either in a directory beside a
/// durable journal or purely in memory for an ephemeral host.
#[derive(Clone, Debug)]
pub struct Checkpoints {
    backing: CheckpointsBacking,
}

impl Checkpoints {
    /// The checkpoints beside the journal at `journal`, in
    /// `<journal>.checkpoints/`.
    pub fn beside(journal: &Path) -> Checkpoints {
        let mut name = journal.file_name().map(|name| name.to_os_string()).unwrap_or_default();
        name.push(".checkpoints");
        Checkpoints { backing: CheckpointsBacking::Disk(journal.with_file_name(name)) }
    }

    /// In-memory checkpoint cache with zero filesystem I/O.
    pub fn in_memory() -> Checkpoints {
        Checkpoints { backing: CheckpointsBacking::Memory(Arc::new(Mutex::new(BTreeMap::new()))) }
    }

    /// The directory the checkpoints are kept in (empty path for in-memory).
    pub fn dir(&self) -> &Path {
        match &self.backing {
            CheckpointsBacking::Disk(dir) => dir,
            CheckpointsBacking::Memory(_) => Path::new(""),
        }
    }

    fn file(dir: &Path, cog_id: &CogId) -> PathBuf {
        dir.join(format!("{}.cbor", blake3::hash(cog_id.as_str().as_bytes()).to_hex()))
    }

    /// Keep `checkpoint` as `cog_id`'s newest, in place of any older one.
    pub fn keep(&self, cog_id: &CogId, checkpoint: &Checkpoint) -> std::io::Result<()> {
        match &self.backing {
            CheckpointsBacking::Disk(dir) => {
                fs::create_dir_all(dir)?;
                let file = Self::file(dir, cog_id);
                let staged = file.with_extension("staged");
                fs::write(&staged, spelled(cog_id, checkpoint).to_cbor())?;
                fs::rename(staged, file)
            }
            CheckpointsBacking::Memory(map) => {
                map.lock()
                    .unwrap_or_else(PoisonError::into_inner)
                    .insert(cog_id.clone(), checkpoint.clone());
                Ok(())
            }
        }
    }

    /// `cog_id`'s newest kept checkpoint, or none when none is kept or
    /// what is kept does not read back as one of this cog's.
    pub fn newest(&self, cog_id: &CogId) -> Option<Checkpoint> {
        match &self.backing {
            CheckpointsBacking::Disk(dir) => {
                let bytes = fs::read(Self::file(dir, cog_id)).ok()?;
                checkpoint_of(cog_id, &Datum::from_cbor(&bytes).ok()?)
            }
            CheckpointsBacking::Memory(map) => map
                .lock()
                .unwrap_or_else(PoisonError::into_inner)
                .get(cog_id)
                .cloned(),
        }
    }

    /// Remove any kept checkpoint for an ended/unloaded cog.
    pub fn remove(&self, cog_id: &CogId) {
        match &self.backing {
            CheckpointsBacking::Disk(dir) => {
                let _ = fs::remove_file(Self::file(dir, cog_id));
            }
            CheckpointsBacking::Memory(map) => {
                map.lock().unwrap_or_else(PoisonError::into_inner).remove(cog_id);
            }
        }
    }

    /// Total bytes occupied by stored checkpoints (on disk, or 0 for in-memory).
    pub fn disk_bytes(&self) -> u64 {
        match &self.backing {
            CheckpointsBacking::Disk(dir) => {
                let Ok(entries) = fs::read_dir(dir) else { return 0 };
                entries
                    .flatten()
                    .filter_map(|e| e.metadata().ok())
                    .filter(|m| m.is_file())
                    .map(|m| m.len())
                    .sum()
            }
            CheckpointsBacking::Memory(_) => 0,
        }
    }
}

fn spelled(cog_id: &CogId, checkpoint: &Checkpoint) -> Datum {
    Datum::Map([
        ("cog".to_string(), Datum::Text(cog_id.as_str().to_string())),
        ("at".to_string(), Datum::Integer(checkpoint.at.into())),
        ("head".to_string(), Datum::Text(checkpoint.head.clone())),
        ("instance".to_string(), Datum::Bytes(checkpoint.instance.clone())),
        ("fold".to_string(), checkpoint.fold.clone()),
    ].into_iter().collect())
}

fn checkpoint_of(cog_id: &CogId, datum: &Datum) -> Option<Checkpoint> {
    let Datum::Map(fields) = datum else { return None };
    let (Some(Datum::Text(cog)), Some(Datum::Integer(at)), Some(Datum::Text(head)), Some(Datum::Bytes(instance)),
        Some(fold)) = (fields.get("cog"), fields.get("at"), fields.get("head"), fields.get("instance"), fields.get("fold"))
    else {
        return None;
    };
    if cog != cog_id.as_str() {
        return None;
    }
    Some(Checkpoint { at: at.to_u64()?, head: head.clone(), instance: instance.clone(), fold: fold.clone() })
}
```

## Seeds beside the journal

A cog is handed code and data as references: a message names a value by
its pin, and the cog asks the machine's `load` for the seed that pin names
(`x0k:implementation/platform/runtime-plan`, "Loading a pin"). A pin is
the BLAKE3 of a value's canonical seed, written in hex, so the bytes
answer for themselves: whoever holds them can check they are the ones
asked for.

The shell keeps seeds in a directory beside the journal, named after it
(`journal.x0kj.seeds/`), one file per seed named by its pin. Whoever
sends a cog a reference keeps the seed first. Keeping one computes its
pin and answers it; the same bytes kept twice are one file. A seed is
written beside its final name, flushed, and renamed over it: a row may
come to name it, so unlike a checkpoint it is not a cache.

A load reads the file its pin names and answers the bytes only when they
hash to that pin. Anything else is a seed not held: a name that is not
sixty-four hex digits, a missing file, or a file whose bytes have changed.
The cog hears a failure that says so, and the machine records it like any
other answer.

<a name="chunk-seeds-module"></a><sub>[`src/seeds.rs`](../../crates/x0k-runtime-native/src/seeds.rs) · `#seeds-module`</sub>

```rust {#seeds-module file="src/seeds.rs"}
//! Seeds kept beside the journal: one file per seed, named by its pin,
//! the BLAKE3 of its bytes in hex. What a load answers is checked against
//! the pin that asked for it.

use std::fs;
use std::io::Write;
use std::path::{Path, PathBuf};

use std::collections::BTreeMap;
use std::sync::{Arc, Mutex, PoisonError};

#[derive(Clone, Debug)]
enum SeedsBacking {
    Disk(PathBuf),
    Memory(Arc<Mutex<BTreeMap<String, Vec<u8>>>>),
}

/// The seeds a shell's cogs may load, kept either beside a durable journal
/// or purely in memory for an ephemeral host.
#[derive(Clone, Debug)]
pub struct Seeds {
    backing: SeedsBacking,
}

impl Seeds {
    /// The seeds beside the journal at `journal`, in `<journal>.seeds/`.
    pub fn beside(journal: &Path) -> Seeds {
        let mut name = journal.file_name().map(|name| name.to_os_string()).unwrap_or_default();
        name.push(".seeds");
        Seeds { backing: SeedsBacking::Disk(journal.with_file_name(name)) }
    }

    /// In-memory seed store with zero filesystem I/O.
    pub fn in_memory() -> Seeds {
        Seeds { backing: SeedsBacking::Memory(Arc::new(Mutex::new(BTreeMap::new()))) }
    }

    /// The directory the seeds are kept in (empty path for in-memory).
    pub fn dir(&self) -> &Path {
        match &self.backing {
            SeedsBacking::Disk(dir) => dir,
            SeedsBacking::Memory(_) => Path::new(""),
        }
    }

    /// The pin that names `seed`.
    pub fn pin_of(seed: &[u8]) -> String {
        blake3::hash(seed).to_hex().to_string()
    }

    fn file(dir: &Path, pin: &str) -> Option<PathBuf> {
        let named = pin.len() == 64 && pin.bytes().all(|digit| matches!(digit, b'0'..=b'9' | b'a'..=b'f'));
        named.then(|| dir.join(format!("{pin}.seed")))
    }

    /// Keep `seed`, answering its pin once the bytes are flushed under it.
    pub fn keep(&self, seed: &[u8]) -> std::io::Result<String> {
        let pin = Seeds::pin_of(seed);
        match &self.backing {
            SeedsBacking::Disk(dir) => {
                let file = dir.join(format!("{pin}.seed"));
                if self.held(&pin).is_some() {
                    return Ok(pin);
                }
                fs::create_dir_all(dir)?;
                let staged = file.with_extension("staged");
                let mut writing = fs::File::create(&staged)?;
                writing.write_all(seed)?;
                writing.sync_all()?;
                fs::rename(staged, file)?;
                Ok(pin)
            }
            SeedsBacking::Memory(map) => {
                map.lock()
                    .unwrap_or_else(PoisonError::into_inner)
                    .entry(pin.clone())
                    .or_insert_with(|| seed.to_vec());
                Ok(pin)
            }
        }
    }

    /// The seed `pin` names, or none when none is kept under it or what is
    /// kept does not hash to it.
    pub fn held(&self, pin: &str) -> Option<Vec<u8>> {
        match &self.backing {
            SeedsBacking::Disk(dir) => {
                let seed = fs::read(Self::file(dir, pin)?).ok()?;
                (Seeds::pin_of(&seed) == pin).then_some(seed)
            }
            SeedsBacking::Memory(map) => {
                let seed = map
                    .lock()
                    .unwrap_or_else(PoisonError::into_inner)
                    .get(pin)
                    .cloned()?;
                (Seeds::pin_of(&seed) == pin).then_some(seed)
            }
        }
    }
}

/// The seeds a journal's loads name, read from the store they were kept in.
impl x0k_runtime::install::SeedSource for Seeds {
    fn seed(&self, pin: &str) -> Option<Vec<u8>> {
        self.held(pin)
    }
}
```

## A catalog of shipped modules

The modules the repository ships, by stable name, and the seeds this build
carries by their pins, are `catalog`'s, in their own chapter
(`x0k:implementation/platform/runtime-catalog`).

## Workers

An instance may be bound to the thread that made it: a PLAN instance's
values are `Rc`s and its evaluator swaps thread-locals. So instances live
on worker threads, each worker making its own adapter, and a cog's
instance stays on the worker it was made on, its runs, snapshots and
release sent there. A new instance goes to the worker holding the fewest,
the first of them on a tie, so cogs computing at once compute on workers
of their own while there are workers to spare. A worker makes its adapter
and its finder only when it is handed its first job, so one no cog is
placed on costs a parked thread.

A worker's programs are found by name. What makes a worker hands it a
finder, and the worker asks it for a program the first time a cog names
one: when the cog is closed at admission, started, or restored from its
journal. What the finder answers is kept under that name for the worker's
life, so a name always names the same program, and a changed program has
another name. A name the finder does not know is asked for again the next
time, and the cog that named it is not admitted. So an embedder
need not know every program when it starts: one whose programs are made
while it runs, each under a name that carries its pin, finds them when a
cog is admitted under one. An embedder with a fixed table hands it over
with `held`. A panic in a run is caught where it happens: the cog
ends `Faulted`, naming the panic, its instance is dropped, and the worker
goes on with the next job.

<a name="chunk-native-doc"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#native-doc`</sub>

```rust {#native-doc}
//! The machine's native shell (`corpora/x0k/implementation/platform/runtime-native.md`):
//! a tokio embedder. One task drives the machine and carries out its
//! commands: rows to a file journal, durability waits and edges on the
//! blocking pool, the machine's own handlers, and each instance on the
//! worker thread that made it, where a panic ends the cog `Faulted`.

#[cfg(feature = "plan")]
pub mod catalog;
pub mod edges;
pub mod keys;
pub mod seeds;
pub mod store;
pub mod views;
mod outcome;
mod turn_clock;

use std::collections::{BTreeMap, BTreeSet, HashMap};
use std::panic::{catch_unwind, AssertUnwindSafe};
use std::path::{Path, PathBuf};
use std::sync::{mpsc as std_mpsc, Arc};
use std::thread::JoinHandle;
use std::time::{Duration, SystemTime, UNIX_EPOCH};

use tokio::sync::{mpsc, oneshot, watch};
use x0k_journal::{Admission, Durability, CogId, JournalStore};
use x0k_runtime::adapter::{Adapter, AdapterCaps, Fault, Instance, Resume, Step, Then};
use x0k_runtime::budget::{Budget, Units};
use x0k_runtime::ids::{CogSlot, EffectName, Now, Position, Tag, Ticket};
use x0k_runtime::install::{HandlerRef, Install, MachineHandler, Table};
use x0k_runtime::machine::{AdmitRefused, CogSpec, Command, Event, Machine, RowUnread, Status};
pub use x0k_runtime::machine::InputClass;
use x0k_runtime::row::{Ended, AttemptResult, Row};
use x0k_runtime::EvolveRefused;
use x0k_runtime::answers_withdrawn::WithdrawRefused;
use x0k_runtime_contract::{Datum, EdgeFailure, EffectResult, OperationId, Probed, Reference};

pub use edges::{DispatcherEdge, EdgeHandler, LibraryEdge, TapeEdge};
pub use keys::{CallKeys, KeysRefused, NotSealed};
pub use seeds::Seeds;
pub use store::MachineJournal;
pub use views::Checkpoints;
pub use outcome::NoOutcome;
pub use turn_clock::TurnSpent;
use turn_clock::{TurnClock, TurnClocks};
```

<a name="chunk-native-worker"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#native-worker`</sub>

```rust {#native-worker}
/// What a worker does with one cog's instance.
enum Job {
    Close { cog: CogSlot, program: String, input: Datum, installs: Vec<Install> },
    Start { cog: CogSlot, program: String, input: Datum, table: Table, next: Ticket },
    Restore { cog: CogSlot, program: String, table: Table, snapshot: Vec<u8> },
    Run { cog: CogSlot, resume: Resume, slice: Units, armed: Option<(u64, String)> },
    Snapshot { cog: CogSlot, at: Position },
    Release { cog: CogSlot },
}

/// What finds a worker's programs by name, on the worker's own thread. A
/// worker asks for a name once and keeps what it is answered.
pub type Find<P> = Box<dyn FnMut(&str) -> Option<P>>;

/// What makes a worker's adapter and what finds the programs it runs, on
/// the worker's own thread: an adapter's programs and instances may be
/// bound to the thread that made them.
pub type Make<A> = dyn Fn() -> (A, Find<<A as Adapter>::Program>) + Send + Sync;

/// A finder over a fixed table: each program is found under its name.
pub fn held<P: 'static>(mut programs: BTreeMap<String, P>) -> Find<P> {
    Box::new(move |name| programs.remove(name))
}

/// What makes one host's finder on a worker's own thread: that host's part
/// of how a shell several hosts share finds a program by name.
pub type Finder<P> = Arc<dyn Fn() -> Find<P> + Send + Sync>;

/// What sees a send as the machine sends it (`Shell::witness_sends`): the
/// send's channel, its effect and its argument. It runs on the machine's
/// task, so it only looks at the send; what it returns, if anything, reads
/// the journal the machine writes off that task, and the shell's stop waits
/// for it ([`WitnessRead`]).
pub type SendWitness = Arc<dyn Fn(&str, &EffectName, &Datum) -> Option<WitnessRead> + Send + Sync>;

/// What a witness leaves to read in the journal the machine writes: run on
/// the blocking pool, never on the machine's task.
pub type WitnessRead = Box<dyn FnOnce(&MachineJournal) + Send>;

/// One finder over several: a name is found by the first that finds it.
pub fn first_found<P: 'static>(mut finders: Vec<Find<P>>) -> Find<P> {
    Box::new(move |name| finders.iter_mut().find_map(|find| find(name)))
}

/// The text of a panic's payload.
fn panic_text(panic: &(dyn std::any::Any + Send)) -> String {
    panic.downcast_ref::<&str>().map(|text| text.to_string())
        .or_else(|| panic.downcast_ref::<String>().cloned())
        .unwrap_or_else(|| "a panic with no message".into())
}

/// One worker thread: it holds the instances placed on it and never hands
/// one to another thread. A panic in a run ends that cog `Faulted` and
/// drops its instance; the worker goes on.
fn work<A: Adapter>(make: Arc<Make<A>>, jobs: std_mpsc::Receiver<Job>, inputs: mpsc::UnboundedSender<Input>) {
    // A worker makes its adapter and its finder only once it is handed a
    // job: one no cog is placed on costs a parked thread.
    let Ok(first) = jobs.recv() else { return };
    let (mut adapter, mut find) = make();
    let mut programs: BTreeMap<String, A::Program> = BTreeMap::new();
    let mut instances: HashMap<CogSlot, A::Instance> = HashMap::new();
    let post = |event| {
        let _ = inputs.send(Input::Event(event));
    };
    for job in std::iter::once(first).chain(jobs.iter()) {
        if let Job::Close { program, .. } | Job::Start { program, .. } | Job::Restore { program, .. } = &job {
            if !programs.contains_key(program) {
                if let Some(found) = find(program) {
                    programs.insert(program.clone(), found);
                }
            }
        }
        match job {
            Job::Close { cog, program, input, installs } => {
                let closure = match programs.get(&program) {
                    Some(found) => catch_unwind(AssertUnwindSafe(|| adapter.close(&program, found, &input, &installs)))
                        .unwrap_or_else(|panic| Err(Fault(format!("closing panicked: {}", panic_text(&*panic))))),
                    None => Err(Fault(format!("no program {program}"))),
                };
                post(Event::Closed { cog, closure });
            }
            Job::Start { cog, program, input, table, next } => {
                let made = match programs.get(&program) {
                    Some(found) => catch_unwind(AssertUnwindSafe(|| adapter.start(found, &input, &table, next)))
                        .unwrap_or_else(|panic| Err(Fault(format!("starting panicked: {}", panic_text(&*panic))))),
                    None => Err(Fault(format!("no program {program}"))),
                };
                match made {
                    Ok(instance) => {
                        instances.insert(cog, instance);
                    }
                    Err(fault) => post(Event::Failed { cog, why: fault.0 }),
                }
            }
            Job::Restore { cog, program, table, snapshot } => {
                let made = match programs.get(&program) {
                    Some(found) => catch_unwind(AssertUnwindSafe(|| adapter.restore(found, &table, &snapshot)))
                        .unwrap_or_else(|panic| Err(Fault(format!("restoring panicked: {}", panic_text(&*panic))))),
                    None => Err(Fault(format!("no program {program}"))),
                };
                match made {
                    Ok(instance) => {
                        instances.insert(cog, instance);
                    }
                    Err(fault) => post(Event::Failed { cog, why: fault.0 }),
                }
            }
            Job::Run { cog, resume, slice, armed } => {
                let Some(instance) = instances.get_mut(&cog) else { continue };
                if let Some((reduce, why)) = armed {
                    instance.arm(reduce, why);
                }
                let step = match catch_unwind(AssertUnwindSafe(|| instance.run(resume, &slice))) {
                    Ok(step) => step,
                    Err(panic) => {
                        instances.remove(&cog);
                        let fault = Fault(format!("the program panicked: {}", panic_text(&*panic)));
                        Step { ops: Vec::new(), then: Then::Faulted(fault), spent: Units::default(), reduce: None }
                    }
                };
                post(Event::Stepped { cog, step });
            }
            Job::Snapshot { cog, at } => post(Event::Snapshotted { cog, at, bytes: instances.get(&cog).and_then(Instance::snapshot) }),
            Job::Release { cog } => {
                instances.remove(&cog);
            }
        }
    }
}
```

## The machine's task

One task holds the machine. Everything that reaches it, an admission, an
event a worker or an edge posts, a message delivered from outside, is
handled in turn, and the commands it answers are carried out in order. A
read and an append are done in place, against the store: an append is
admitted only at the position the machine says, since the machine is the
journal's one writer. A durability wait runs on the blocking pool and
answers with the watermark. Each such wait, and a withdrawal's wait for
its rows, holds the store until the commit it waits on ends, so the task
keeps every one it starts and hands them over when it ends; every stop
waits for each before it returns (see the shell's `stop`). A checkpoint is kept beside the journal
("Checkpoints beside the journal") and read back on a resume, and the
shell counts the rows each resume reads, which is what the cost law
bounds.

<a name="chunk-native-input"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#native-input`</sub>

```rust {#native-input}
/// An attempt an edge is performing: the edge, and the effect and tag a
/// cancel names it by.
#[derive(Clone)]
struct Performing {
    edge: Arc<dyn EdgeHandler>,
    effect: EffectName,
    tag: Tag,
}

/// An attempt waiting for its edge to be mounted: a perform, a probe of an
/// attempt in flight when the last process stopped, or a read again by
/// reference. At open a host can resume a cog before it mounts the edges the
/// cog's effects go to.
struct Unbound {
    cog: CogSlot,
    effect: EffectName,
    attempt: Position,
    binding: x0k_runtime_contract::Binding,
    tag: Tag,
    arg: Datum,
    probe: bool,
    again: Option<Datum>,
}

impl Unbound {
    /// What the attempt waits to do, as its failure names it.
    fn waits_to(&self) -> &'static str {
        match (self.probe, &self.again) {
            (true, _) => "be probed",
            (false, Some(_)) => "be read again",
            (false, None) => "be performed",
        }
    }
}

/// What reaches the machine's task.
enum Input {
    Admit(CogSpec, oneshot::Sender<Result<CogSlot, AdmitRefused>>),
    Open(CogId, Budget, oneshot::Sender<Result<CogSlot, AdmitRefused>>),
    Event(Event),
    Ended(CogSlot, oneshot::Sender<Option<Ended>>),
    CogId(CogSlot, oneshot::Sender<Option<CogId>>),
    /// A message from outside, and who waits until the machine
    /// acknowledges it.
    Deliver { channel: String, id: String, value: Datum, acknowledged: Option<oneshot::Sender<()>> },
    Egress(String, mpsc::UnboundedSender<(EffectName, Datum)>),
    /// What sees every send on a channel that begins with this prefix.
    Witness(String, SendWitness),
    RowsRead(CogId, oneshot::Sender<u64>),
    Parked(CogSlot, oneshot::Sender<Vec<Position>>),
    Installs(CogSlot, oneshot::Sender<Vec<Install>>),
    /// The rows of the turn the input given under this id took.
    Turn(String, oneshot::Sender<Option<Result<Vec<(Position, Row)>, RowUnread>>>),
    /// The arrival row of the call whose turn issued this cog's effect.
    CallOf(CogId, Position, oneshot::Sender<Option<Result<(Position, Row), RowUnread>>>),
    /// An input given from outside under its caller's id, where its
    /// outcome goes, and where its turn's time goes when it is clocked.
    Given { cog_id: CogId, id: String, arg: Datum, class: InputClass, family: Vec<CogId>, sealed: bool,
        reply: oneshot::Sender<Result<Datum, NoOutcome>>, clock: Option<TurnClock> },
    /// The keys a cog's sealed calls are sealed with.
    Keys(CogId, Arc<dyn CallKeys>),
    /// A caller under this id stopped waiting.
    Unwaited(String),
    Evolve(CogSlot, String, oneshot::Sender<Result<(), EvolveRefused>>),
    /// Withdraw the answers under these ids from whichever of these cogs heard each.
    Withdraw(Vec<CogId>, Vec<String>, oneshot::Sender<Result<(), WithdrawRefused>>),
    Mount(String, Arc<dyn EdgeHandler>),
    /// How long an attempt waits for its edge to be mounted.
    UnmountedBound(Duration),
    /// An attempt's wait for the edge `artifact` names ran out.
    Unmounted { artifact: String, cog: CogSlot, attempt: Position },
    /// Report current journal and checkpoint storage footprint.
    JournalStats(oneshot::Sender<ShellJournalStats>),
    /// Run a checkpoint-anchored compaction pass now.
    Compact(oneshot::Sender<x0k_journal::Result<x0k_journal::CompactionStats>>),
    /// Configure automatic on-disk compaction threshold in bytes.
    SetAutoCompactBytes(Option<u64>),
    Stop,
}

/// Storage footprint snapshot reported by [`Shell::journal_stats`].
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
pub struct ShellJournalStats {
    pub journal_bytes: u64,
    pub checkpoint_bytes: u64,
    pub in_memory_rows: usize,
    pub is_in_memory: bool,
}

/// How long an attempt waits, by default, for the edge it goes to to be
/// mounted, before it fails naming the artifact.
const UNMOUNTED_BOUND: Duration = Duration::from_secs(60);
```

<a name="chunk-native-driver"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#native-driver`</sub>

```rust {#native-driver}
/// The machine's task: the machine, the store, where each cog's instance
/// lives, and what the machine's own handlers hold.
struct Driver {
    machine: Machine,
    adapter: &'static str,
    store: Arc<MachineJournal>,
    inputs: mpsc::UnboundedSender<Input>,
    workers: Vec<std_mpsc::Sender<Job>>,
    placed: HashMap<CogSlot, usize>,
    /// How many instances are placed on each worker, by its index.
    load: Vec<usize>,
    edges: BTreeMap<String, Arc<dyn EdgeHandler>>,
    checkpoints: Checkpoints,
    /// The seeds a load answers from.
    seeds: Seeds,
    /// The rows read for each cog's resumes: what the cost law bounds.
    rows_read: HashMap<CogId, u64>,
    /// Each attempt an edge is performing, by cog and position: what a
    /// cancel names. Wakes still sleeping, the same way.
    performing: HashMap<(CogSlot, Position), Performing>,
    /// Attempts waiting for the edge their artifact names, by artifact:
    /// each is performed when that edge is mounted.
    unbound: BTreeMap<String, Vec<Unbound>>,
    /// How long an attempt waits for its edge before it fails.
    unmounted_bound: Duration,
    wakes: HashMap<(CogSlot, Position), tokio::task::JoinHandle<()>>,
    /// The waits on the blocking pool that hold the store: each holds it
    /// until the commit it waits on ends, and the stop waits for them.
    holding: Vec<tokio::task::JoinHandle<()>>,
    /// Messages waiting on each ingress channel, those this process has
    /// handed out, and receives still listening.
    inbox: BTreeMap<String, Vec<(String, Datum)>>,
    delivered: BTreeSet<(String, String)>,
    listening: Vec<(CogSlot, Position, String)>,
    /// The messages the machine has acknowledged, by channel and id, and
    /// who waits for each message it has not acknowledged yet.
    acknowledged: BTreeSet<(String, String)>,
    acknowledging: BTreeMap<(String, String), Vec<oneshot::Sender<()>>>,
    egress: BTreeMap<String, mpsc::UnboundedSender<(EffectName, Datum)>>,
    /// What sees the sends on the channels each prefix begins.
    witnesses: BTreeMap<String, SendWitness>,
    sent: BTreeSet<EffectName>,
    released: HashMap<CogSlot, Option<Ended>>,
    waiting: HashMap<CogSlot, Vec<oneshot::Sender<Option<Ended>>>>,
    /// Who waits for the outcome of each input given from outside, by its
    /// caller's id, and the cog each gave it to.
    callers: HashMap<String, Vec<(CogId, oneshot::Sender<Result<Datum, NoOutcome>>)>>,
    /// The keys each cog's sealed calls are sealed with.
    keys: HashMap<CogId, Arc<dyn CallKeys>>,
    /// Where each clocked input's turn spends its time.
    clocks: TurnClocks,
    /// Optional automatic compaction threshold in bytes for durable file journals.
    auto_compact_bytes: Option<u64>,
}

/// The time, in milliseconds: the reading the machine stamps rows with.
fn wall_time() -> Now {
    Now(SystemTime::now().duration_since(UNIX_EPOCH).map_or(0, |since| since.as_millis() as u64))
}

impl Driver {
    /// Drive the machine until it is stopped, then hand back the waits
    /// still holding the store. The driver's own hold on it ends here.
    async fn drive(mut self, mut inputs: mpsc::UnboundedReceiver<Input>) -> Vec<tokio::task::JoinHandle<()>> {
        while let Some(input) = inputs.recv().await {
            match input {
                Input::Admit(spec, reply) => {
                    let admitted = match self.underclaimed(&spec) {
                        Some(refused) => Err(refused),
                        None => self.machine.admit(self.granted(spec)),
                    };
                    let _ = reply.send(admitted.as_ref().map(|(cog, _)| *cog).map_err(Clone::clone));
                    if let Ok((_, commands)) = admitted {
                        self.carry(commands);
                    }
                }
                Input::Open(cog_id, budget, reply) => {
                    let opened = self.machine.open(cog_id, self.adapter, budget);
                    let _ = reply.send(opened.as_ref().map(|(cog, _)| *cog).map_err(Clone::clone));
                    if let Ok((_, commands)) = opened {
                        self.carry(commands);
                    }
                }
                Input::Event(event) => {
                    if let Event::Answered { cog, attempt, .. } | Event::Arrived { cog, attempt, .. } = &event {
                        let performed = self.performing.remove(&(*cog, *attempt)).is_some();
                        if self.wakes.remove(&(*cog, *attempt)).is_some() || performed {
                            self.clocks.performed(*cog);
                        }
                    }
                    if let Event::Stepped { cog, .. } = &event {
                        self.clocks.stepped(*cog);
                    }
                    self.on(event)
                }
                Input::Ended(cog, reply) => match self.released.get(&cog) {
                    Some(ended) => {
                        let _ = reply.send(ended.clone());
                    }
                    None => self.waiting.entry(cog).or_default().push(reply),
                },
                Input::Deliver { channel, id, value, acknowledged } => {
                    if let Some(waiter) = acknowledged {
                        let message = (channel.clone(), id.clone());
                        match self.acknowledged.contains(&message) {
                            true => {
                                let _ = waiter.send(());
                            }
                            false => self.acknowledging.entry(message).or_default().push(waiter),
                        }
                    }
                    self.inbox.entry(channel.clone()).or_default().push((id, value));
                    let listening = std::mem::take(&mut self.listening);
                    for (cog, attempt, on) in listening {
                        self.listen(cog, attempt, on);
                    }
                }
                Input::Egress(channel, sink) => {
                    self.egress.insert(channel, sink);
                }
                Input::Witness(prefix, witness) => {
                    self.witnesses.insert(prefix, witness);
                }
                Input::Mount(artifact, edge) => {
                    self.edges.insert(artifact.clone(), edge);
                    for held in self.unbound.remove(&artifact).unwrap_or_default() {
                        self.perform(held.cog, held.effect, held.attempt, HandlerRef::Edge(held.binding), held.tag, held.arg,
                            held.probe, held.again);
                    }
                }
                Input::UnmountedBound(bound) => self.unmounted_bound = bound,
                Input::Unmounted { artifact, cog, attempt } => {
                    let Some(held) = self.unbound.get_mut(&artifact) else { continue };
                    let Some(at) = held.iter().position(|unbound| (unbound.cog, unbound.attempt) == (cog, attempt)) else {
                        continue;
                    };
                    let waited = held.remove(at);
                    let why = format!("no edge was mounted for {artifact} within {:?} of the attempt waiting to {}",
                        self.unmounted_bound, waited.waits_to());
                    tracing::warn!(event_type = "runtime.edge.unmounted", %artifact, attempt, %why,
                        "an attempt found no edge mounted for its artifact");
                    self.on(Event::Answered { cog, attempt, outcome: AttemptResult::Failed(EdgeFailure::NotPerformed(why)),
                        binding: None, recorded: None, typed: None });
                }
                Input::Parked(cog, reply) => {
                    let _ = reply.send(self.machine.parked(cog));
                }
                Input::Installs(cog, reply) => {
                    let _ = reply.send(self.machine.installs(cog).into_iter().cloned().collect());
                }
                Input::Turn(id, reply) => {
                    let turn = self.machine.turn_of(&id).map(|(cog_id, arrived, replied)| (cog_id.clone(), arrived, replied));
                    let _ = reply.send(turn.map(|(cog_id, arrived, replied)| self.turn_rows(&cog_id, arrived, replied)));
                }
                Input::CallOf(cog_id, first, reply) => {
                    let arrival = self.machine.call_of(&cog_id, first).map(|arrived| {
                        self.turn_rows(&cog_id, arrived, arrived)?.into_iter().next()
                            .ok_or_else(|| RowUnread::Store(format!("no row at {arrived}")))
                    });
                    let _ = reply.send(arrival);
                }
                Input::RowsRead(cog_id, reply) => {
                    let _ = reply.send(self.rows_read.get(&cog_id).copied().unwrap_or(0));
                }
                Input::CogId(cog, reply) => {
                    let _ = reply.send(self.machine.cog_id(cog).cloned());
                }
                Input::Given { cog_id, id, arg, class, family, sealed, reply, clock } => {
                    // A sealed call's request is sealed before the machine hears
                    // it: one the keys refuse never arrives, and is refused by name.
                    // A call the machine already heard or withdrew is answered or
                    // refused from what it recorded, and never sealed again.
                    let request = match sealed && !self.machine.knows_call(&id) {
                        false => None,
                        true => match keys::sealed_request(self.keys.get(&cog_id).map(|keys| keys.as_ref()), &id, &arg) {
                            Ok(request) => Some(request),
                            Err(why) => {
                                tracing::warn!(event_type = "runtime.sealed.unsealed", cog = %cog_id.as_str(), %id, %why,
                                    "a sealed call's request was not sealed; it was not taken");
                                let _ = reply.send(Err(NoOutcome::Unsealed { id, why: why.to_string() }));
                                continue;
                            }
                        },
                    };
                    // A cog that stopped hears nothing in this process: its
                    // caller is told why at once, and the input still stands.
                    match self.stopped(&cog_id) {
                        Some(why) => {
                            let _ = reply.send(Err(NoOutcome::CogStopped(why)));
                        }
                        None => {
                            self.callers.entry(id.clone()).or_default().push((cog_id.clone(), reply));
                            if let Some(clock) = clock {
                                self.clocks.given(&id, clock);
                            }
                        }
                    }
                    let commands = match request {
                        Some(sealed) => self.machine.sealed_input_of_family(wall_time(), &cog_id, &id, arg, sealed, class, &family),
                        None => self.machine.input_of_family(wall_time(), &cog_id, &id, arg, class, &family),
                    };
                    self.carry(commands);
                }
                Input::Keys(cog_id, keys) => {
                    self.keys.insert(cog_id, keys);
                }
                Input::Unwaited(id) => {
                    if let Some(waiting) = self.callers.get_mut(&id) {
                        waiting.retain(|(_, caller)| !caller.is_closed());
                        if waiting.is_empty() {
                            self.callers.remove(&id);
                            self.clocks.dropped(&id);
                        }
                    }
                }
                Input::Evolve(cog, program, reply) => {
                    let evolving = self.machine.evolve(cog, &program);
                    let _ = reply.send(evolving.as_ref().map(|_| ()).map_err(Clone::clone));
                    if let Ok(commands) = evolving {
                        self.carry(commands);
                    }
                }
                Input::Withdraw(cogs, ids, reply) => match self.machine.withdraw_answers(wall_time(), &cogs, &ids) {
                    Err(refused) => {
                        let _ = reply.send(Err(refused));
                    }
                    Ok(commands) => {
                        let waits = outcome::durable_waits(&commands);
                        // Its sealed calls' keys go once its rows are durable,
                        // before its caller is told.
                        let (destroys, commands): (Vec<Command>, Vec<Command>) =
                            commands.into_iter().partition(|command| matches!(command, Command::Destroy { .. }));
                        let destroys: Vec<_> = destroys.into_iter().filter_map(|command| match command {
                            Command::Destroy { cog_id, after, calls } => Some((self.keys.get(&cog_id).cloned(), cog_id, after, calls)),
                            _ => None,
                        }).collect();
                        self.carry(commands);
                        let store = self.store.clone();
                        self.hold(move || {
                            // Answered once its rows are durable and its keys
                            // destroyed, or told every destroy that was refused.
                            let made = outcome::made_durable(&store, waits).and_then(|()| {
                                let refused: Vec<(CogId, String)> = destroys.into_iter().filter_map(|(keys, cog_id, after, calls)|
                                    keys::destroy_after(&store, &cog_id, after, keys.as_deref(), &calls).map(|why| (cog_id, why))).collect();
                                match refused.is_empty() {
                                    true => Ok(()),
                                    false => Err(WithdrawRefused::NotErased { refused }),
                                }
                            });
                            let _ = reply.send(made);
                        });
                    }
                },
                Input::JournalStats(reply) => {
                    let _ = reply.send(ShellJournalStats {
                        journal_bytes: self.store.disk_bytes(),
                        checkpoint_bytes: self.checkpoints.disk_bytes(),
                        in_memory_rows: self.store.row_count(),
                        is_in_memory: self.store.is_in_memory(),
                    });
                }
                Input::Compact(reply) => {
                    let _ = reply.send(self.compact_now());
                }
                Input::SetAutoCompactBytes(limit) => {
                    self.auto_compact_bytes = limit;
                }
                Input::Stop => break,
            }
        }
        std::mem::take(&mut self.holding)
    }

    /// Compact the journal against each active cog's newest kept checkpoint,
    /// dropping rows of ended cogs and superseded history before checkpoints.
    fn compact_now(&mut self) -> x0k_journal::Result<x0k_journal::CompactionStats> {
        let mut keep: BTreeMap<CogId, u64> = BTreeMap::new();
        let all_cogs = self.store.executions()?;
        for cog_id in all_cogs {
            let is_ended = self
                .machine
                .cog_of(&cog_id)
                .and_then(|slot| self.machine.status(slot))
                .is_some_and(|status| matches!(status, Status::Ended(_)));
            if is_ended {
                self.checkpoints.remove(&cog_id);
                continue;
            }
            let keep_from = self
                .checkpoints
                .newest(&cog_id)
                .map_or(0, |cp| cp.at.saturating_sub(1));
            keep.insert(cog_id, keep_from);
        }
        self.store.compact_keeping(&keep, false)
    }

    /// Run `wait`, which holds the store, on the blocking pool, kept until
    /// it ends so a stop can wait for it. Those already ended are let go.
    fn hold(&mut self, wait: impl FnOnce() + Send + 'static) {
        self.holding.retain(|held| !held.is_finished());
        self.holding.push(tokio::task::spawn_blocking(wait));
    }

    /// Show the send of `arg` as `effect` on `channel` to each witness whose
    /// prefix begins the channel, and run what each leaves to read on the
    /// blocking pool, held as a durability wait is. A witness or a read that
    /// panics is logged, and the send goes on without it.
    fn witnessed(&mut self, channel: &str, effect: &EffectName, arg: &Datum) {
        let mut reads = Vec::new();
        for (_, witness) in self.witnesses.iter().filter(|(prefix, _)| channel.starts_with(prefix.as_str())) {
            match std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| witness(channel, effect, arg))) {
                Ok(read) => reads.extend(read),
                Err(_) => tracing::error!(event_type = "runtime.witness.panicked", channel, what = "the witness",
                    "a send's witness panicked: the send goes on without it"),
            }
        }
        for read in reads {
            let (store, channel) = (self.store.clone(), channel.to_string());
            self.hold(move || {
                if std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| read(&*store))).is_err() {
                    tracing::error!(event_type = "runtime.witness.panicked", channel, what = "its read",
                        "a send's witness panicked: the send goes on without it");
                }
            });
        }
    }

    fn on(&mut self, event: Event) {
        let commands = self.machine.on(wall_time(), event);
        self.carry(commands);
    }

    /// `cog_id`'s journal rows from `arrived` through `replied`, each at its
    /// position: one turn. A row the store cannot give back fails the read
    /// whole, so no turn is told short.
    fn turn_rows(&self, cog_id: &CogId, arrived: Position, replied: Position) -> Result<Vec<(Position, Row)>, RowUnread> {
        let rows = self.store.read(cog_id, arrived, replied).map_err(|error| RowUnread::Store(error.to_string()))?;
        let rows = rows.into_iter().map(|recorded| store::machine_row(recorded).map(|read| (read.position, read.row)))
            .collect::<Result<Vec<_>, _>>().map_err(|fault| RowUnread::Store(fault.to_string()))?;
        // A sealed call's rows are read back opened.
        let keys = self.keys.get(cog_id).map(|keys| keys.as_ref());
        rows.into_iter().map(|(at, row)| keys::readable(keys, cog_id, at, row).map(|row| (at, row)).map_err(RowUnread::Sealed)).collect()
    }

    /// The rows `commands` append for sealed calls, sealed with each cog's
    /// keys: those one step appends for one call in one seal.
    fn sealed(&self, commands: &[Command]) -> HashMap<(CogId, Position), Result<Row, NotSealed>> {
        let mut by_cog: BTreeMap<CogId, Vec<(Position, Row, String)>> = BTreeMap::new();
        for command in commands {
            if let Command::Append { cog_id, position, row, seal: Some(call) } = command {
                by_cog.entry(cog_id.clone()).or_default().push((*position, row.clone(), call.clone()));
            }
        }
        by_cog.into_iter().flat_map(|(cog_id, rows)| {
            let keys = self.keys.get(&cog_id).map(|keys| keys.as_ref());
            keys::sealed_rows(keys, &cog_id, rows).into_iter().map(move |(at, row)| ((cog_id.clone(), at), row)).collect::<Vec<_>>()
        }).collect()
    }

    /// Why the cog `cog_id` now runs as stopped without ending, or `None`
    /// while it runs or once it ended.
    fn stopped(&self, cog_id: &CogId) -> Option<String> {
        match self.machine.status(self.machine.cog_of(cog_id)?)? {
            Status::Stopped(why) => Some(why.clone()),
            Status::Refused(refused) => Some(format!("its open was refused: {refused:?}")),
            _ => None,
        }
    }

    /// A released cog that stopped without ending is logged at error, and
    /// every caller waiting on an input given to it is told why: nothing in
    /// this process answers it now.
    fn stopping(&mut self, cog: CogSlot) {
        let Some(cog_id) = self.machine.cog_id(cog).cloned() else { return };
        let Some(why) = self.stopped(&cog_id) else { return };
        tracing::error!(event_type = "runtime.cog.stopped", cog = %cog_id.as_str(), %why, "a cog stopped without ending");
        for waiting in self.callers.values_mut() {
            for (_, caller) in waiting.extract_if(.., |(given, _)| *given == cog_id) {
                let _ = caller.send(Err(NoOutcome::CogStopped(why.clone())));
            }
        }
        self.callers.retain(|_, waiting| !waiting.is_empty());
    }

    /// Why `spec` cannot be admitted for what it claims of an edge here:
    /// an install that says an operation is less cautious than its edge
    /// declares it. The program's class is at least the handler's; the
    /// handler's declaration governs recovery.
    fn underclaimed(&self, spec: &CogSpec) -> Option<x0k_runtime::machine::AdmitRefused> {
        for install in &spec.installs {
            let HandlerRef::Edge(binding) = &install.handler else { continue };
            let Some(edge) = self.edges.get(&binding.artifact) else { continue };
            for (op, claimed) in &install.ops {
                let Ok(operation) = OperationId::new(&install.interface.0, &op.0) else { continue };
                let Some(declares) = edge.declared(&operation) else { continue };
                if claimed.side_effect() < declares.side_effect() {
                    return Some(x0k_runtime::machine::AdmitRefused::Install {
                        name: install.name.clone(),
                        why: format!("it claims {} is {}, and its edge declares it {}", op.0,
                            claimed.side_effect().as_class_str(), declares.side_effect().as_class_str()),
                    });
                }
            }
        }
        None
    }

    /// `spec`, each install an edge here answers narrowed by the argument
    /// scopes that edge's grant holds, each of its operations reading
    /// a bounded argument where the edge says it lies, unless the install
    /// already says, and each carrying the shapes the edge declares for it
    /// as they stand at this admission. An operation no operation id names takes no places;
    /// with scopes, the machine refuses its install as unfit.
    fn granted(&self, mut spec: CogSpec) -> CogSpec {
        for install in &mut spec.installs {
            let HandlerRef::Edge(binding) = &install.handler else { continue };
            let Some(edge) = self.edges.get(&binding.artifact) else { continue };
            install.scopes = install.scopes.narrowed_by(&edge.scopes());
            for op in install.ops.keys() {
                let Ok(operation) = OperationId::new(&install.interface.0, &op.0) else { continue };
                let places = edge.places(&operation);
                if !places.is_empty() && install.shapes.get(op).is_none_or(|shape| shape.places.is_empty()) {
                    install.shapes.entry(op.clone()).or_default().places = places;
                }
                let declared = edge.shapes(&operation);
                if !declared.is_empty() {
                    install.shapes.entry(op.clone()).or_default().declared = declared;
                }
            }
        }
        spec
    }
```

<a name="chunk-native-carry"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#native-carry`</sub>

```rust {#native-carry}
    /// Carry out commands in order. A read and an append are done here,
    /// against the store; everything that can wait is handed off, and
    /// answers as an event.
    fn carry(&mut self, commands: Vec<Command>) {
        let mut sealed = self.sealed(&commands);
        // A cog a sealed row could not be written for performs nothing more
        // this batch asked of it: the row the effect stands on is missing.
        let mut unwritten: BTreeSet<CogSlot> = BTreeSet::new();
        for command in commands {
            if let Command::Perform { cog, .. } | Command::Probe { cog, .. } = &command {
                if unwritten.contains(cog) {
                    continue;
                }
            }
            match command {
                Command::Read { cog, cog_id, checkpoint } => self.read(cog, cog_id, checkpoint),
                Command::Append { cog_id, position, row, seal } => {
                    let noted = self.clocks.noting(&cog_id, &row, |cog_id| self.machine.cog_of(cog_id));
                    let admit = |head: &x0k_journal::Head<'_>| match head.next == position {
                        true => Admission::Admit,
                        false => Admission::Refuse(format!("the machine writes {position}; the head is {}", head.next)),
                    };
                    // A sealed call's row is written sealed, or not at all.
                    let written = match seal {
                        Some(_) => sealed.remove(&(cog_id.clone(), position)).unwrap_or(Err(NotSealed::Empty)),
                        None => Ok(row),
                    };
                    let refused = match written {
                        Ok(row) => self.store.append(&cog_id, store::stored_row(&row), &admit).err().map(|refused| refused.to_string()),
                        Err(why) => Some(format!("a sealed call's row was not written: {why}")),
                    };
                    if let Some(noted) = noted {
                        self.clocks.appended(noted);
                    }
                    if let (Some(why), Some(cog)) = (refused, self.machine.cog_of(&cog_id)) {
                        unwritten.insert(cog);
                        self.on(Event::Failed { cog, why });
                    }
                }
                Command::Open { cog, cog_id, rows } => {
                    let keys = self.keys.get(&cog_id).cloned();
                    let opened = rows.iter().map(|(at, row)| (*at, keys::opened_row(keys.as_deref(), &cog_id, *at, row))).collect();
                    self.on(Event::Opened { cog, opened });
                }
                Command::Destroy { cog_id, after, calls } => {
                    let (store, keys) = (self.store.clone(), self.keys.get(&cog_id).cloned());
                    self.hold(move || {
                        let _ = keys::destroy_after(&store, &cog_id, after, keys.as_deref(), &calls);
                    });
                }
                Command::WaitDurable { cog_id, position } => {
                    let (store, inputs) = (self.store.clone(), self.inputs.clone());
                    self.hold(move || {
                        if store.wait_durable(&cog_id, position).is_ok() {
                            if let Some(upto) = store.durable(&cog_id) {
                                let _ = inputs.send(Input::Event(Event::Durable { cog_id, upto }));
                            }
                        }
                    });
                }
                Command::Close { cog, program, input, installs, .. } =>
                    self.to_worker(cog, true, Job::Close { cog, program, input, installs }),
                Command::Start { cog, program, input, table, next, .. } =>
                    self.to_worker(cog, true, Job::Start { cog, program, input, table, next }),
                Command::Restore { cog, program, table, snapshot, .. } =>
                    self.to_worker(cog, true, Job::Restore { cog, program, table, snapshot }),
                Command::Run { cog, resume, slice, armed } => {
                    self.clocks.ran(cog);
                    self.to_worker(cog, false, Job::Run { cog, resume, slice, armed });
                }
                Command::Snapshot { cog, at } => self.to_worker(cog, false, Job::Snapshot { cog, at }),
                Command::Keep { cog_id, checkpoint } => {
                    if let Err(error) = self.checkpoints.keep(&cog_id, &checkpoint) {
                        tracing::warn!(cog = %cog_id, %error, "a checkpoint was not kept; the next resume folds more rows");
                    } else if self.store.is_in_memory() {
                        let _ = self.store.prune_before(&cog_id, checkpoint.at.saturating_sub(1));
                    } else if let Some(limit) = self.auto_compact_bytes {
                        if self.store.disk_bytes() > limit {
                            if let Err(error) = self.compact_now() {
                                tracing::warn!(%error, "automatic journal compaction failed");
                            }
                        }
                    }
                }
                Command::Perform { cog, effect, attempt, handler, tag, arg, again } =>
                    self.perform(cog, effect, attempt, handler, tag, arg, false, again),
                Command::Probe { cog, effect, attempt, handler, tag, arg } =>
                    self.perform(cog, effect, attempt, handler, tag, arg, true, None),
                Command::Acknowledge { channel, id, .. } => {
                    if let Some(waiting) = self.inbox.get_mut(&channel) {
                        waiting.retain(|(held, _)| *held != id);
                    }
                    let message = (channel, id);
                    for waiter in self.acknowledging.remove(&message).into_iter().flatten() {
                        let _ = waiter.send(());
                    }
                    self.acknowledged.insert(message);
                }
                Command::Cancel { cog, attempt, handler } => self.cancel(cog, attempt, handler),
                Command::Report { id, outcome, .. } => {
                    // The turn's time is told before its outcome, so a caller told the outcome finds it.
                    self.clocks.reported(&id);
                    for (_, caller) in self.callers.remove(&id).into_iter().flatten() {
                        let _ = caller.send(outcome.clone().map_err(|unanswered| match unanswered {
                            x0k_runtime::Unanswered::Ended(ended) => NoOutcome::Ended(ended),
                            x0k_runtime::Unanswered::Failed(failed) => NoOutcome::Failed(failed),
                        }));
                    }
                }
                Command::ReadReply { cog, cog_id, at } => {
                    let keys = self.keys.get(&cog_id).cloned();
                    let row = match self.store.read(&cog_id, at, at).map(|rows| rows.into_iter().next()) {
                        Ok(Some(recorded)) => match store::machine_row(recorded) {
                            Ok(read) => keys::readable(keys.as_deref(), &cog_id, at, read.row).map_err(RowUnread::Sealed),
                            Err(fault) => Err(RowUnread::Store(fault.to_string())),
                        },
                        Ok(None) => Err(RowUnread::Missing),
                        Err(error) => Err(RowUnread::Store(error.to_string())),
                    };
                    self.on(Event::ReplyRead { cog, at, row });
                }
                Command::Misdirected { cog_id, id, heard_by } => {
                    tracing::warn!(event_type = "runtime.input.misdirected", cog = %cog_id.as_str(), %id,
                        heard_by = %heard_by.as_str(), "an input was given under an id another cog holds");
                    if let Some(waiting) = self.callers.get_mut(&id) {
                        let (refused, kept): (Vec<_>, Vec<_>) = std::mem::take(waiting).into_iter()
                            .partition(|(given, _)| *given == cog_id);
                        *waiting = kept;
                        for (_, caller) in refused {
                            let _ = caller.send(Err(NoOutcome::HeardElsewhere {
                                id: id.clone(), given: cog_id.clone(), heard_by: heard_by.clone(),
                            }));
                        }
                        if waiting.is_empty() {
                            self.callers.remove(&id);
                            self.clocks.dropped(&id);
                        }
                    }
                }
                Command::Unreadable { cog_id, id, why } => {
                    tracing::error!(event_type = "runtime.reply.unreadable", cog = %cog_id.as_str(), %id, %why,
                        "a reply asked for again could not be read back from its row");
                    self.clocks.dropped(&id);
                    for (_, caller) in self.callers.remove(&id).into_iter().flatten() {
                        let _ = caller.send(Err(NoOutcome::ReplyUnreadable(why.clone())));
                    }
                }
                Command::Withdrawn { cog_id, id } => {
                    tracing::info!(event_type = "runtime.input.withdrawn", cog = %cog_id.as_str(), %id, "an input asked under a withdrawn id");
                    self.clocks.dropped(&id);
                    for (_, caller) in self.callers.remove(&id).into_iter().flatten() {
                        let _ = caller.send(Err(NoOutcome::Withdrawn(id.clone())));
                    }
                }
                Command::Notice { cog_id, notice } => {
                    tracing::warn!(cog = %cog_id.as_str(), ?notice, "the machine noticed what its rows do not record");
                }
                Command::Release { cog, ended } => {
                    self.clocks.released(cog);
                    self.to_worker(cog, false, Job::Release { cog });
                    if let Some(worker) = self.placed.remove(&cog) {
                        self.load[worker] = self.load[worker].saturating_sub(1);
                    }
                    self.performing.retain(|(held, _), _| *held != cog);
                    self.wakes.retain(|(held, _), wake| *held != cog || {
                        wake.abort();
                        false
                    });
                    self.listening.retain(|(held, _, _)| *held != cog);
                    for waiter in self.waiting.remove(&cog).into_iter().flatten() {
                        let _ = waiter.send(ended.clone());
                    }
                    self.released.insert(cog, ended);
                    self.stopping(cog);
                }
            }
        }
    }

    /// Every row of `cog_id`, or with a kept checkpoint only those from the
    /// row its head names on, read by position: the rows before it are
    /// never decoded. The rows read are counted.
    fn read(&mut self, cog: CogSlot, cog_id: CogId, checkpoint: bool) {
        let kept = if checkpoint { self.checkpoints.newest(&cog_id) } else { None };
        let from = kept.as_ref().map_or(0, |kept| kept.at.saturating_sub(1));
        let event = match self.store.read(&cog_id, from, u64::MAX) {
            Ok(rows) => match rows.into_iter().map(store::machine_row).collect::<Result<Vec<_>, _>>() {
                Ok(rows) => {
                    *self.rows_read.entry(cog_id).or_default() += rows.len() as u64;
                    Event::Read { cog, rows, checkpoint: kept }
                }
                Err(fault) => Event::Failed { cog, why: fault.to_string() },
            },
            Err(error) => Event::Failed { cog, why: error.to_string() },
        };
        self.on(event);
    }

    /// Send `job` to the worker holding `cog`'s instance; a new instance
    /// goes to the worker holding the fewest, the first of them on a tie,
    /// and stays there.
    fn to_worker(&mut self, cog: CogSlot, placing: bool, job: Job) {
        let worker = match (self.placed.get(&cog), placing) {
            (Some(worker), _) => *worker,
            (None, true) => {
                let worker = (0..self.load.len()).min_by_key(|worker| self.load[*worker]).unwrap_or(0);
                self.load[worker] += 1;
                self.placed.insert(cog, worker);
                worker
            }
            (None, false) => return,
        };
        let _ = self.workers[worker].send(job);
    }
```

The machine's own handlers that the embedder carries out are carried out
here: a wake sleeps until the time it names, a receive takes the first
message on its channel this process has not handed out, or listens until
one is delivered, a journal read reads the store, a load answers the seed
its pin names from the seeds beside the journal, and egress sends on the
channel a caller is listening to, remembering what it sent so a probe can
say.

A send is also seen, as it is sent, by the witness an embedder gave the
prefix of its channel (`Shell::witness_sends`). The witness runs on the
machine's task, before the send reaches its listener, and the machine
waits on it, so it only looks at the send: its channel, its effect and
its argument. Anything that reads the journal it leaves as a read the
machine runs on the blocking pool, handed the journal the machine writes
and held as a durability wait is, so the shell's stop waits for it. A
witness reads no channel, so a listener hears every send as it did, and
it holds nothing, so it goes with the machine. A witness or its read that
panics is logged `runtime.witness.panicked` at error, and the send goes on
without it: no witness can stop the machine
(`a_witness_that_panics_leaves_the_send_and_the_machine_going`). An
embedder logs what a send means there, at the one place each send
happens (`x0k:implementation/platform/walk-halts`).

A withdrawn attempt is cancelled where it can be (`execution-journal` §1:
withdrawing ends the waiting, never an action already begun). An edge
that can cancel is asked to, and answers how far the attempt got; the
machine records that answer as the attempt's result and never hands it
to the program, so a resume finds the attempt settled and does not ask
again. A wake stops sleeping, and a receive stops listening: before this,
a withdrawn receive still took the next message on its channel, which the
machine then dropped as the answer to an effect nobody waits for, and the
receive that did wait never heard it.

<a name="chunk-native-perform"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#native-perform`</sub>

```rust {#native-perform}
    /// An attempt for a handler: an edge on the blocking pool, or one of
    /// the machine's own handlers the embedder carries out. With `again`,
    /// an edge reads that reference again rather than performing.
    #[allow(clippy::too_many_arguments)]
    fn perform(&mut self, cog: CogSlot, effect: EffectName, attempt: Position, handler: HandlerRef,
        tag: x0k_runtime::ids::Tag, arg: Datum, probe: bool, again: Option<Datum>) {
        let inputs = self.inputs.clone();
        match handler {
            HandlerRef::Edge(binding) => {
                // An attempt before its edge is mounted waits for the mount,
                // as long as the bound: failing it would stop the cog of a host
                // still starting, whether it reads again, probes a call in
                // flight when the last process stopped, or performs.
                let Some(edge) = self.edges.get(&binding.artifact).cloned() else {
                    tracing::debug!(event_type = "runtime.edge.waits_for_mount", artifact = %binding.artifact, attempt, probe,
                        "an attempt waits for its edge to be mounted");
                    let (artifact, bound) = (binding.artifact.clone(), self.unmounted_bound);
                    tokio::spawn(async move {
                        tokio::time::sleep(bound).await;
                        let _ = inputs.send(Input::Unmounted { artifact, cog, attempt });
                    });
                    self.unbound.entry(binding.artifact.clone()).or_default()
                        .push(Unbound { cog, effect, attempt, binding, tag, arg, probe, again });
                    return;
                };
                if !probe {
                    self.performing.insert((cog, attempt), Performing { edge: edge.clone(), effect: effect.clone(), tag: tag.clone() });
                    self.clocks.performing(cog);
                }
                tokio::task::spawn_blocking(move || {
                    let event = if probe {
                        Event::Probed { cog, attempt, probed: edge.probe(&effect, attempt, &tag, &arg) }
                    } else {
                        let (outcome, recorded, typed) = match &again {
                            Some(reference) => (edge.reread(&effect, attempt, &tag, reference), None, None),
                            None => edge.performed_typed(&effect, attempt, &tag, &arg),
                        };
                        let recorded = outcome::with_answer_digest(edge.as_ref(), &tag, &outcome, recorded);
                        Event::Answered { cog, attempt, outcome, binding: Some(binding), recorded, typed }
                    };
                    let _ = inputs.send(Input::Event(event));
                });
            }
            HandlerRef::Machine(MachineHandler::Wake) => {
                let at = match &arg {
                    Datum::Integer(at) => at.to_u64().unwrap_or(0),
                    _ => 0,
                };
                let wake = tokio::spawn(async move {
                    tokio::time::sleep(Duration::from_millis(at.saturating_sub(wall_time().0))).await;
                    let id = format!("wake:{}:{attempt}", effect.cog_id);
                    let _ = inputs.send(Input::Event(Event::Arrived { cog, attempt, id, value: Datum::Integer(wall_time().0.into()) }));
                });
                self.wakes.insert((cog, attempt), wake);
                self.clocks.performing(cog);
            }
            HandlerRef::Machine(MachineHandler::Ingress { channel }) => self.listen(cog, attempt, channel),
            HandlerRef::Machine(MachineHandler::JournalRead) => {
                let Datum::Text(cog_id) = &arg else { return };
                let rows = self.store.read(&CogId::new(cog_id.clone()), 0, u64::MAX).unwrap_or_default().into_iter()
                    .filter_map(|recorded| store::machine_row(recorded).ok()).map(|recorded| recorded.row.to_datum())
                    .collect();
                self.on(Event::Answered { cog, attempt, outcome: AttemptResult::Returned(Datum::List(rows)), binding: None, recorded: None, typed: None });
            }
            HandlerRef::Machine(MachineHandler::Egress { channel }) => {
                let event = if probe {
                    let probed = match self.sent.contains(&effect) {
                        true => Probed::Happened(EffectResult::of(Datum::Null)),
                        false => Probed::NotHappened("nothing was sent".into()),
                    };
                    Event::Probed { cog, attempt, probed }
                } else {
                    self.witnessed(&channel, &effect, &arg);
                    if let Some(sink) = self.egress.get(&channel) {
                        let _ = sink.send((effect.clone(), arg));
                    }
                    self.sent.insert(effect);
                    Event::Answered { cog, attempt, outcome: AttemptResult::Returned(Datum::Null), binding: None, recorded: None, typed: None }
                };
                self.on(event);
            }
            HandlerRef::Machine(MachineHandler::Load) => {
                let held = match &arg {
                    Datum::Reference(Reference::Value { identity, .. }) => self.seeds.held(identity),
                    _ => None,
                };
                let outcome = match held {
                    Some(seed) => AttemptResult::Returned(Datum::Bytes(seed)),
                    None => AttemptResult::Failed(EdgeFailure::NotPerformed(format!("no seed is held for {arg:?}"))),
                };
                self.on(Event::Answered { cog, attempt, outcome, binding: None, recorded: None, typed: None });
            }
            HandlerRef::Machine(_) => {}
        }
    }

    /// A receive: the first message on `channel` this process has not
    /// handed out, or listening until one is delivered.
    fn listen(&mut self, cog: CogSlot, attempt: Position, channel: String) {
        let next = self.inbox.get(&channel).into_iter().flatten()
            .find(|(id, _)| !self.delivered.contains(&(channel.clone(), id.clone()))).cloned();
        match next {
            Some((id, value)) => {
                self.delivered.insert((channel, id.clone()));
                self.on(Event::Arrived { cog, attempt, id, value });
            }
            None => self.listening.push((cog, attempt, channel)),
        }
    }

    /// Cancel what can still be cancelled of a withdrawn attempt. An edge
    /// performing it is asked to stop, and the answer its perform gives is
    /// recorded and never heard. A wake stops sleeping and a receive stops
    /// listening, so neither answers at all, and no message is spent on a
    /// receive nobody waits for. Anything else has already answered.
    fn cancel(&mut self, cog: CogSlot, attempt: Position, handler: HandlerRef) {
        match handler {
            HandlerRef::Edge(_) => {
                if let Some(Performing { edge, effect, tag }) = self.performing.get(&(cog, attempt)).cloned() {
                    tokio::task::spawn_blocking(move || edge.cancel(&effect, attempt, &tag));
                }
            }
            HandlerRef::Machine(MachineHandler::Wake) => {
                if let Some(wake) = self.wakes.remove(&(cog, attempt)) {
                    wake.abort();
                }
            }
            HandlerRef::Machine(MachineHandler::Ingress { .. }) =>
                self.listening.retain(|(held, at, _)| (*held, *at) != (cog, attempt)),
            HandlerRef::Machine(_) => {}
        }
    }
}
```

An input to a serving cog, a request under the caller's id, waits on the
caller's deadline, never on the cog. Past it the caller is told
`NoOutcome::TimedOut`, and the machine's task lets go of that waiter. A
timeout says the outcome is unknown, not that nothing happened. The input is
not withdrawn: the machine holds it under the caller's id, the cog hears it
once and may still act on it, and once the cog replies, the same input given
again under that id, by this caller or by a later process over the same
journal, is answered that reply. The id is the caller's across the machine:
given under an id a cog heard, the input is answered by that cog even when it
is given now to the cog that replaced it, and no other cog hears it. If that
cog ended without replying, the caller is told `NoOutcome::Ended`:
whether it acted is unknown. If the cog stopped without ending, as a resume
that cannot read an answer again stops it, the caller is told
`NoOutcome::CogStopped` and why, at once rather than at its deadline, and
so is every caller of an input given to it later in this process: nothing
in this process answers it, and the input stands with the cog for a later
process that resumes it. The shell logs every such stop at error
(`runtime.cog.stopped`), naming the cog and why. A cog that never replies,
never ends and never stops never answers it. So a deadline bounds how long
a caller holds anything, and costs no input its reply. The wait is a future
on whatever runtime the caller runs, so a waiting input holds no thread.

A stop is asked of the shell, not done by whoever owns it last. Several
hosts may stand on one shell, and any of them may still hold it when the
shell is stopped. A stop that ran only for the last holder would be skipped
whenever another holder lived, and the journal would stay held past it. So
the shell's stop takes the shell by reference. It sends the machine's task
`Stop` and waits for one fact: the task has ended, its workers have joined,
and no durability wait it started holds the store. A task of the shell's
own waits for those in turn and then states that fact. So any holder may
stop the shell, as often as it likes, and every stop returns once the fact
holds. A caller that stops waiting leaves the stop to go on. A host that
still holds a stopped shell is answered as by a shell that stopped: an
admit is refused and a read answers nothing.

<a name="chunk-native-shell"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#native-shell`</sub>

```rust {#native-shell}
/// The shell: the machine's task and its workers.
pub struct Shell {
    inputs: mpsc::UnboundedSender<Input>,
    /// True once the machine's task has ended, its workers have joined and
    /// no durability wait it started holds the store.
    stopped: watch::Receiver<bool>,
}

impl Shell {
    /// Start the shell on the current tokio runtime: the machine over
    /// `store` on an adapter declaring `caps`, `workers` worker threads each
    /// making its adapter and programs with `make`, and `edges` by artifact.
    /// Checkpoints and seeds are kept beside the store's journal.
    pub fn start<A: Adapter + 'static>(store: Arc<MachineJournal>, caps: AdapterCaps, workers: usize, make: Arc<Make<A>>,
        edges: BTreeMap<String, Arc<dyn EdgeHandler>>) -> Shell {
        let (inputs, received) = mpsc::unbounded_channel();
        let (senders, threads): (Vec<_>, Vec<_>) = (0..workers.max(1)).map(|index| {
            let (jobs, taken) = std_mpsc::channel();
            let (make, inputs) = (make.clone(), inputs.clone());
            let thread = std::thread::Builder::new().name(format!("x0k-cog-worker-{index}"))
                .spawn(move || work(make, taken, inputs)).expect("a worker thread starts");
            (jobs, thread)
        }).unzip();
        let mut machine = Machine::new(vec![caps.clone()]);
        machine.checkpoint_every(64);
        machine.seeds_kept_by_pin();
        if let Some(pinner) = A::shape_pinner() {
            machine.pin_shapes_with(pinner);
        }
        let (checkpoints, seeds) = match store.file_path() {
            Some(path) => (Checkpoints::beside(path), Seeds::beside(path)),
            None => (Checkpoints::in_memory(), Seeds::in_memory()),
        };
        let driver = Driver {
            machine, adapter: caps.name, store, inputs: inputs.clone(), load: vec![0; senders.len()], workers: senders,
            placed: HashMap::new(), edges, checkpoints, seeds, rows_read: HashMap::new(), performing: HashMap::new(),
            unbound: BTreeMap::new(), unmounted_bound: UNMOUNTED_BOUND,
            wakes: HashMap::new(), holding: Vec::new(), inbox: BTreeMap::new(), delivered: BTreeSet::new(),
            listening: Vec::new(), acknowledged: BTreeSet::new(), acknowledging: BTreeMap::new(),
            egress: BTreeMap::new(), witnesses: BTreeMap::new(), sent: BTreeSet::new(), released: HashMap::new(),
            waiting: HashMap::new(), callers: HashMap::new(), keys: HashMap::new(), clocks: TurnClocks::default(),
            auto_compact_bytes: None,
        };
        let (ended, stopped) = watch::channel(false);
        tokio::spawn(stopped_when_let_go(tokio::spawn(driver.drive(received)), threads, ended));
        Shell { inputs, stopped }
    }

    /// Admit a new execution.
    pub async fn admit(&self, spec: CogSpec) -> Result<CogSlot, AdmitRefused> {
        let (reply, answer) = oneshot::channel();
        let _ = self.inputs.send(Input::Admit(spec, reply));
        answer.await.unwrap_or(Err(AdmitRefused::UnknownAdapter("the shell stopped".into())))
    }

    /// Give the serving cog `cog_id` the input `arg` under the caller's
    /// `id`, as a face calls a cell's cog, waiting at most `within`: what it
    /// replied. Given again under the same id, in this process or a later
    /// one over the same journal, it is answered the same and the cog hears
    /// it once, so a caller whose deadline passed gives it again under its id
    /// for the reply the cog still owes it. `class` is what the caller
    /// declares the input does, a read or a write, which decides what its
    /// outcome waits for before it is reported.
    /// An id another cog holds is refused (`NoOutcome::HeardElsewhere`).
    pub async fn input(&self, cog_id: &CogId, id: &str, arg: Datum, class: InputClass, within: Duration)
        -> Result<Datum, NoOutcome> {
        self.input_of_family(cog_id, id, arg, class, within, Vec::new()).await
    }

    /// [`Shell::input`], `cog_id` standing for the cogs of `family`, as a
    /// cell's cog stands for the ones it replaced: an id one of them heard
    /// is answered by it, and `cog_id` never hears it.
    pub async fn input_of_family(&self, cog_id: &CogId, id: &str, arg: Datum, class: InputClass, within: Duration,
        family: Vec<CogId>) -> Result<Datum, NoOutcome> {
        self.given(cog_id, id, arg, class, within, family, false, None).await
    }

    /// [`Shell::input_of_family`], for a sealed call: its request and every
    /// row of its turn are sealed under its key with the keys bound for
    /// `cog_id` (`Shell::bind_keys`), and a request the keys refuse is
    /// refused by name and never arrives
    /// (`x0k:implementation/platform/runtime-sealed-calls`).
    pub async fn sealed_input_of_family(&self, cog_id: &CogId, id: &str, arg: Datum, class: InputClass, within: Duration,
        family: Vec<CogId>) -> Result<Datum, NoOutcome> {
        self.given(cog_id, id, arg, class, within, family, true, None).await
    }

    /// Bind `keys` as what `cog_id`'s sealed calls are sealed with, opened
    /// with and destroyed with, before the cog is admitted or opened.
    pub fn bind_keys(&self, cog_id: &CogId, keys: Arc<dyn CallKeys>) {
        let _ = self.inputs.send(Input::Keys(cog_id.clone(), keys));
    }

    /// [`Shell::input_of_family`], or [`Shell::sealed_input_of_family`] as
    /// `sealed` says, and where its turn spent its time in this shell
    /// ([`TurnSpent`]). The time is told with an outcome the cog's turn
    /// settled, a reply or how the cog ended; an input answered otherwise, or
    /// past `within`, is told none.
    #[allow(clippy::too_many_arguments)]
    pub async fn clocked_input_of_family(&self, cog_id: &CogId, id: &str, arg: Datum, class: InputClass, within: Duration,
        family: Vec<CogId>, sealed: bool) -> (Result<Datum, NoOutcome>, Option<TurnSpent>) {
        let (clock, mut spent) = TurnClock::started();
        let answered = self.given(cog_id, id, arg, class, within, family, sealed, Some(clock)).await;
        (answered, spent.try_recv().ok())
    }

    #[allow(clippy::too_many_arguments)]
    async fn given(&self, cog_id: &CogId, id: &str, arg: Datum, class: InputClass, within: Duration, family: Vec<CogId>,
        sealed: bool, clock: Option<TurnClock>) -> Result<Datum, NoOutcome> {
        let (reply, answer) = oneshot::channel();
        let _ = self.inputs.send(Input::Given { cog_id: cog_id.clone(), id: id.to_string(), arg, class, family, sealed, reply, clock });
        let answered = tokio::time::timeout(within, answer).await;
        match answered {
            Ok(Ok(answered)) => answered,
            Ok(Err(_)) => Err(NoOutcome::Stopped),
            Err(_) => {
                let _ = self.inputs.send(Input::Unwaited(id.to_string()));
                Err(NoOutcome::TimedOut(within))
            }
        }
    }

    /// Ask the machine to evolve `cog` to `program` at its receive. `Ok`
    /// says the cog stood there when asked; the evolve is made once the
    /// program is pinned, unless a call reached the cog first.
    pub async fn evolve(&self, cog: CogSlot, program: &str) -> Result<(), EvolveRefused> {
        let (reply, answer) = oneshot::channel();
        let _ = self.inputs.send(Input::Evolve(cog, program.to_string(), reply));
        answer.await.unwrap_or(Err(EvolveRefused::NotHeld))
    }

    /// Resume an execution from its journal.
    pub async fn open(&self, cog_id: CogId, budget: Budget) -> Result<CogSlot, AdmitRefused> {
        let (reply, answer) = oneshot::channel();
        let _ = self.inputs.send(Input::Open(cog_id, budget, reply));
        answer.await.unwrap_or(Err(AdmitRefused::UnknownAdapter("the shell stopped".into())))
    }

    /// How `cog` ended, once it is released; `None` when it stopped
    /// without ending.
    pub async fn ended(&self, cog: CogSlot) -> Option<Ended> {
        self.when_ended(cog).await
    }

    /// [`Shell::ended`], asked now: the answer holds nothing of the shell, so
    /// a watcher awaiting a cog's end does not keep the shell running, and
    /// reads `None` once it stops.
    pub fn when_ended(&self, cog: CogSlot) -> impl std::future::Future<Output = Option<Ended>> + Send + 'static {
        let (reply, answer) = oneshot::channel();
        let _ = self.inputs.send(Input::Ended(cog, reply));
        async move { answer.await.ok().flatten() }
    }

    /// End `cog` from outside, closed for `why` (`Event::End`), and answer how
    /// it ended once it is released: a cog that had already ended answers
    /// as it ended. The terminal row is written, not yet durable; whoever
    /// promises the end waits for that on the store.
    pub async fn end(&self, cog: CogSlot, why: &str) -> Option<Ended> {
        let _ = self.inputs.send(Input::Event(Event::End { cog, why: why.to_string() }));
        self.ended(cog).await
    }

    /// Interrupt what `cog` is running, for `why` (`Event::Interrupt`): the
    /// reduction its adapter holds apart answers that it has no stop, at
    /// the end of the slice that is running. Aimed past `heard`, the last
    /// row heard from outside that the asker saw, and dropped once the cog
    /// hears past it. Nothing answers here: what the program made of the
    /// interrupt is in what it does next.
    pub fn interrupt(&self, cog: CogSlot, why: &str, heard: Option<Position>) {
        let _ = self.inputs.send(Input::Event(Event::Interrupt { cog, why: why.to_string(), heard }));
    }

    /// The id of the execution `cog` runs: what a later shell opens it
    /// by. `None` once the cog is released.
    pub async fn cog_id(&self, cog: CogSlot) -> Option<CogId> {
        let (reply, answer) = oneshot::channel();
        let _ = self.inputs.send(Input::CogId(cog, reply));
        answer.await.ok().flatten()
    }

    /// Mount `edge` as the artifact `artifact`, in place of whatever stood
    /// under that name. A cog admitted after this whose install names the
    /// artifact is answered by it, and its install is narrowed to the
    /// edge's scopes, as for an edge the shell started with.
    pub fn mount(&self, artifact: &str, edge: Arc<dyn EdgeHandler>) {
        let _ = self.inputs.send(Input::Mount(artifact.into(), edge));
    }

    /// How long an attempt waits for its edge to be mounted before it fails,
    /// naming the artifact: [`UNMOUNTED_BOUND`] unless set here.
    pub fn bound_unmounted_waits(&self, bound: Duration) {
        let _ = self.inputs.send(Input::UnmountedBound(bound));
    }

    /// A message from outside on `channel`, under its sender's id.
    pub fn deliver(&self, channel: &str, id: &str, value: Datum) {
        let _ = self.inputs.send(Input::Deliver { channel: channel.into(), id: id.into(), value, acknowledged: None });
    }

    /// [`Shell::deliver`], with the machine's acknowledgement of the
    /// message: ready once the cog that hears it has recorded it durably,
    /// or once the shell stops first. The wait is held as the message is
    /// delivered, so no acknowledgement passes it.
    pub fn deliver_acknowledged(&self, channel: &str, id: &str, value: Datum) -> Acknowledgement {
        let (acknowledged, answer) = oneshot::channel();
        let _ = self.inputs.send(Input::Deliver { channel: channel.into(), id: id.into(), value, acknowledged: Some(acknowledged) });
        Acknowledgement(answer)
    }

    /// How many rows this shell has read for `cog_id`'s resumes: what the
    /// cost law bounds by the rows since the newest checkpoint.
    pub async fn rows_read(&self, cog_id: &CogId) -> u64 {
        let (reply, answer) = oneshot::channel();
        let _ = self.inputs.send(Input::RowsRead(cog_id.clone(), reply));
        answer.await.unwrap_or(0)
    }

    /// The first positions of `cog`'s effects that recovery parked:
    /// nothing could say whether they happened.
    pub async fn parked(&self, cog: CogSlot) -> Vec<Position> {
        let (reply, answer) = oneshot::channel();
        let _ = self.inputs.send(Input::Parked(cog, reply));
        answer.await.unwrap_or_default()
    }

    /// `cog`'s installs as the machine holds them: as its admit row
    /// recorded them, with what each operation's two sides resolved to.
    pub async fn installs(&self, cog: CogSlot) -> Vec<Install> {
        let (reply, answer) = oneshot::channel();
        let _ = self.inputs.send(Input::Installs(cog, reply));
        answer.await.unwrap_or_default()
    }

    /// The journal rows of the turn the input given under `id` took, each at
    /// its position, from its arrival through the first row of its reply,
    /// once a cog replied
    /// to it; `None` while no cog has. The journal is what the turn did, so
    /// a caller reads its effects here by the id it gave the input under.
    pub async fn turn(&self, id: &str) -> Option<Result<Vec<(Position, Row)>, RowUnread>> {
        let (reply, answer) = oneshot::channel();
        let _ = self.inputs.send(Input::Turn(id.to_string(), reply));
        answer.await.unwrap_or(None)
    }

    /// The arrival of the call whose turn issued the effect `cog_id` first
    /// issued at `first`, at its position, read back opened: the request
    /// as its cog heard it, `from` among it. `None` for an effect no call's
    /// turn issued (`x0k:implementation/platform/runtime`, "The call whose
    /// turn performed an effect"). A dispatcher reads `cog_id` and `first`
    /// from the request's `ForCog`.
    pub async fn call_of(&self, cog_id: &CogId, first: Position) -> Option<Result<(Position, Row), RowUnread>> {
        let (reply, answer) = oneshot::channel();
        let _ = self.inputs.send(Input::CallOf(cog_id.clone(), first, reply));
        answer.await.unwrap_or(None)
    }

    /// Everything cogs send out on `channel` from now on.
    pub fn egress(&self, channel: &str) -> mpsc::UnboundedReceiver<(EffectName, Datum)> {
        let (sink, sent) = mpsc::unbounded_channel();
        let _ = self.inputs.send(Input::Egress(channel.into(), sink));
        sent
    }

    /// Let `witness` see every send on a channel that begins with `prefix`,
    /// from the next input on, in place of any witness that prefix had.
    pub fn witness_sends(&self, prefix: &str, witness: SendWitness) {
        let _ = self.inputs.send(Input::Witness(prefix.into(), witness));
    }

    /// Stop where everything stands, as a process dies: commands not yet
    /// carried out are lost, and the journal resumes every cog. Nothing the
    /// shell started holds the store once this returns, whoever else still
    /// holds the shell. Any holder may stop it, as often as it likes; a
    /// stop on a shell whose runtime has stopped returns at once.
    /// Report current journal and checkpoint storage footprint.
    pub async fn journal_stats(&self) -> ShellJournalStats {
        let (reply, answer) = oneshot::channel();
        let _ = self.inputs.send(Input::JournalStats(reply));
        answer.await.unwrap_or_default()
    }

    /// Run a checkpoint-anchored compaction pass against this shell's journal.
    pub async fn compact(&self) -> x0k_journal::Result<x0k_journal::CompactionStats> {
        let (reply, answer) = oneshot::channel();
        let _ = self.inputs.send(Input::Compact(reply));
        answer.await.unwrap_or_else(|_| Err(x0k_journal::Error::Refused("the shell stopped".into())))
    }

    /// Configure automatic on-disk compaction threshold in bytes (`None` disables).
    pub fn set_auto_compact_bytes(&self, limit: Option<u64>) {
        let _ = self.inputs.send(Input::SetAutoCompactBytes(limit));
    }

    pub async fn stop(&self) {
        let _ = self.inputs.send(Input::Stop);
        let _ = self.stopped.clone().wait_for(|stopped| *stopped).await;
    }
}

/// Once the machine's task `driving` ends, join its `workers` and wait for
/// every durability wait it hands over, then say the shell has stopped on
/// `stopped`. The durability waits end with the commit they wait on, which
/// the journal's close waits for in any case, so this waits for them with
/// no bound of its own.
async fn stopped_when_let_go(driving: tokio::task::JoinHandle<Vec<tokio::task::JoinHandle<()>>>, workers: Vec<JoinHandle<()>>,
    stopped: watch::Sender<bool>) {
    let holding = driving.await.unwrap_or_default();
    let _ = tokio::task::spawn_blocking(move || workers.into_iter().for_each(|worker| {
        let _ = worker.join();
    })).await;
    if !holding.is_empty() {
        tracing::debug!(event_type = "runtime.shell.stop_waits_for_commits", waits = holding.len(),
            "a stopping shell waits for the durability waits still holding its journal");
    }
    for held in holding {
        let _ = held.await;
    }
    stopped.send_replace(true);
}
```

## Where a turn's time goes

A caller that gives a serving cog an input sees one wait, from giving it to
hearing its outcome. When that wait is long, the caller cannot tell from
it what made it long. So the shell can clock a turn, and tell the caller
where its time went with the outcome.

A clocked turn stands in one state at a time, and the shell charges the
time between two moves to the state the turn stood in. The states never
overlap, so together they are the whole turn, from the caller's giving to
the shell's report:

- **queued**: given, and not yet taken by its cog. It waits behind the
  shell's other work, behind the inputs given to the cog before it, or while
  the cog resumes.
- **fold**: a step of the cog's program computes on its worker, or waits
  for that worker.
- **effects**: an effect the cog asked is under way at an edge or a wake,
  and no step computes.
- **journal**: a row of the turn is being appended.
- **durable**: the cog replied, and the outcome waits until the rows it
  stands on are durable.
- **shell**: none of these: the machine's own handling of the turn.

The machine's task makes every move, at the points where it already acts.
An input's arrival row ends its wait in the queue, and the cog that wrote
it serves that input from then on. A step handed to a worker moves the
cog's turn into the fold, and the step's answer moves it out, into effects
while one is under way. An effect handed to an edge or a wake moves the
turn into effects unless a step computes, and the last one answered moves
it back. An append is timed where it is done. The row holding the reply
(`reply_in`) moves the turn to wait for its report, and the cog serves it no
more. The report tells the caller the turn's time, before the outcome, so a
caller told the outcome finds the time beside it.

A turn is clocked only when its caller asks for it
(`Shell::clocked_input_of_family`). Each move is a lookup of the cog's
turn and a reading of the monotonic clock, and none is made while no turn
is clocked. A caller that stops waiting, and every outcome the turn did not
settle, lets the clock go with it.

<a name="chunk-turn-clock-module"></a><sub>[`src/turn_clock.rs`](../../crates/x0k-runtime-native/src/turn_clock.rs) · `#turn-clock-module`</sub>

```rust {#turn-clock-module file="src/turn_clock.rs"}
//! Where each clocked input's turn spends its time in the shell
//! (`corpora/x0k/implementation/platform/runtime-native.md`, "Where a turn's time goes").
use std::collections::HashMap;
use std::time::{Duration, Instant};

use tokio::sync::oneshot;
use x0k_runtime::ids::{CogId, CogSlot};
use x0k_runtime::reply_in;
use x0k_runtime::row::{Body, InputBody, Row};

/// Where one input's turn spent its time in the shell, from its caller's
/// giving to the shell's report of its outcome. Each is the time the turn
/// stood in one state, read from the monotonic clock; the states never
/// overlap, so together they are the whole turn.
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
pub struct TurnSpent {
    /// Given and not yet taken by its cog.
    pub queued: Duration,
    /// A step of the cog's program computing, or waiting for its worker.
    pub fold: Duration,
    /// An effect under way at an edge or a wake, while no step computes.
    pub effects: Duration,
    /// The turn's rows being appended.
    pub journal: Duration,
    /// Replied, and waiting until what its outcome stands on is durable.
    pub durable: Duration,
    /// The machine's own handling of the turn.
    pub shell: Duration,
}

impl TurnSpent {
    /// The whole turn: every state's time.
    pub fn total(&self) -> Duration {
        self.queued + self.fold + self.effects + self.journal + self.durable + self.shell
    }
}

/// The state a clocked turn stands in.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
enum Phase {
    Queued,
    Fold,
    Effects,
    Shell,
    Durable,
}

/// A clock started when its caller gives an input, and where the input's
/// turn's time is told.
pub(crate) struct TurnClock {
    given: Instant,
    told: oneshot::Sender<TurnSpent>,
}

impl TurnClock {
    /// A clock started now, and where its turn's time arrives.
    pub(crate) fn started() -> (TurnClock, oneshot::Receiver<TurnSpent>) {
        let (told, spent) = oneshot::channel();
        (TurnClock { given: Instant::now(), told }, spent)
    }
}
```

A clocked turn holds the state it stands in, since when, what each state
has held so far, and how many of its effects are under way. A move charges
the time since the last one to the standing state.

<a name="chunk-turn-clock-module-2"></a><sub>[`src/turn_clock.rs`](../../crates/x0k-runtime-native/src/turn_clock.rs) · `#turn-clock-module` · continues</sub>

```rust {#turn-clock-module file="src/turn_clock.rs"}

/// One clocked turn.
struct Clocked {
    phase: Phase,
    since: Instant,
    spent: TurnSpent,
    effects: usize,
    told: oneshot::Sender<TurnSpent>,
}

impl Clocked {
    /// The time since the last move charged to the standing state, and the
    /// turn standing in `next` from `now`.
    fn moved(&mut self, now: Instant, next: Phase) {
        let held = now.saturating_duration_since(self.since);
        *match self.phase {
            Phase::Queued => &mut self.spent.queued,
            Phase::Fold => &mut self.spent.fold,
            Phase::Effects => &mut self.spent.effects,
            Phase::Shell => &mut self.spent.shell,
            Phase::Durable => &mut self.spent.durable,
        } += held;
        (self.phase, self.since) = (next, now);
    }
}

/// A row about to be appended for a cog: the cog, when the append began,
/// the input it arrives, and the input it replies to.
pub(crate) struct Noted {
    cog: CogSlot,
    began: Instant,
    arrives: Option<String>,
    replies: Option<String>,
}
```

The turns are kept by their caller's id, and each cog's turn by the input
the cog last took. Every move is a no-op for a cog that serves no clocked
turn.

<a name="chunk-turn-clock-module-3"></a><sub>[`src/turn_clock.rs`](../../crates/x0k-runtime-native/src/turn_clock.rs) · `#turn-clock-module` · continues</sub>

```rust {#turn-clock-module file="src/turn_clock.rs"}

/// The turns clocked, by their caller's id, and the input each cog serves.
#[derive(Default)]
pub(crate) struct TurnClocks {
    turns: HashMap<String, Clocked>,
    serving: HashMap<CogSlot, String>,
}

impl TurnClocks {
    /// The input `id` given under `clock`. Given again while its turn is
    /// clocked, the turn keeps its clock and tells the latest caller.
    pub(crate) fn given(&mut self, id: &str, clock: TurnClock) {
        match self.turns.get_mut(id) {
            Some(turn) => turn.told = clock.told,
            None => {
                let turn = Clocked { phase: Phase::Queued, since: clock.given, spent: TurnSpent::default(), effects: 0, told: clock.told };
                self.turns.insert(id.to_string(), turn);
            }
        }
    }

    /// The clocked turn `cog` serves.
    fn of(&mut self, cog: CogSlot) -> Option<&mut Clocked> {
        let id = self.serving.get(&cog)?;
        self.turns.get_mut(id)
    }

    /// What `row`, about to be appended for `cog_id`, says of the turns;
    /// `None` while no turn is clocked.
    pub(crate) fn noting(&self, cog_id: &CogId, row: &Row, cog_of: impl FnOnce(&CogId) -> Option<CogSlot>) -> Option<Noted> {
        if self.turns.is_empty() {
            return None;
        }
        let arrives = match &row.body {
            Body::Input(InputBody::Arrival { id, .. }) => Some(id.clone()),
            _ => None,
        };
        let replies = reply_in(&row.body).map(|(to, _)| to);
        Some(Noted { cog: cog_of(cog_id)?, began: Instant::now(), arrives, replies })
    }

    /// The row `noted` was taken for, appended now: its time is the
    /// journal's. An arrival ends its turn's wait in the queue, and the cog
    /// serves that input from then on; a reply leaves its turn waiting for
    /// its report, served no more.
    pub(crate) fn appended(&mut self, noted: Noted) {
        let ended = Instant::now();
        let Noted { cog, began, arrives, replies } = noted;
        let charged = match (&replies, &arrives) {
            (Some(to), _) => to.clone(),
            (None, Some(id)) => id.clone(),
            (None, None) => match self.serving.get(&cog) {
                Some(id) => id.clone(),
                None => return,
            },
        };
        if let Some(id) = arrives {
            self.serving.insert(cog, id);
        }
        if replies.is_some() && self.serving.get(&cog) == Some(&charged) {
            self.serving.remove(&cog);
        }
        let Some(turn) = self.turns.get_mut(&charged) else { return };
        let next = match (replies.is_some(), turn.phase) {
            (true, _) => Phase::Durable,
            (false, Phase::Queued) => Phase::Shell,
            (false, phase) => phase,
        };
        turn.moved(began, turn.phase);
        turn.spent.journal += ended.saturating_duration_since(began);
        (turn.phase, turn.since) = (next, ended);
    }
```

The rest of the moves are one line each: a step handed out and answered,
an effect handed out and answered, the report, and the two ways a clock
goes without one.

<a name="chunk-turn-clock-module-4"></a><sub>[`src/turn_clock.rs`](../../crates/x0k-runtime-native/src/turn_clock.rs) · `#turn-clock-module` · continues</sub>

```rust {#turn-clock-module file="src/turn_clock.rs"}

    /// A step of `cog`'s handed to its worker.
    pub(crate) fn ran(&mut self, cog: CogSlot) {
        if let Some(turn) = self.of(cog) {
            turn.moved(Instant::now(), Phase::Fold);
        }
    }

    /// A step of `cog`'s answered: its turn waits on its effects, if any.
    pub(crate) fn stepped(&mut self, cog: CogSlot) {
        if let Some(turn) = self.of(cog).filter(|turn| turn.phase == Phase::Fold) {
            let next = if turn.effects > 0 { Phase::Effects } else { Phase::Shell };
            turn.moved(Instant::now(), next);
        }
    }

    /// An effect of `cog`'s handed to an edge or a wake.
    pub(crate) fn performing(&mut self, cog: CogSlot) {
        if let Some(turn) = self.of(cog) {
            turn.effects += 1;
            if turn.phase != Phase::Fold {
                turn.moved(Instant::now(), Phase::Effects);
            }
        }
    }

    /// An effect of `cog`'s answered.
    pub(crate) fn performed(&mut self, cog: CogSlot) {
        if let Some(turn) = self.of(cog) {
            turn.effects = turn.effects.saturating_sub(1);
            if turn.effects == 0 && turn.phase == Phase::Effects {
                turn.moved(Instant::now(), Phase::Shell);
            }
        }
    }

    /// The outcome of `id` reported: its turn's time told to its caller.
    pub(crate) fn reported(&mut self, id: &str) {
        if let Some(mut turn) = self.turns.remove(id) {
            turn.moved(Instant::now(), turn.phase);
            let _ = turn.told.send(turn.spent);
        }
    }

    /// The caller of `id` told otherwise, or waiting no more: no time is told.
    pub(crate) fn dropped(&mut self, id: &str) {
        self.turns.remove(id);
    }

    /// `cog` released: it serves nothing.
    pub(crate) fn released(&mut self, cog: CogSlot) {
        self.serving.remove(&cog);
    }
}
```

The check gives a serving cog two inputs, each of which waits on an edge
that sleeps a fixed time, counted, before it answers. The second is given
while the first's effect is under way. Three claims follow, in order:

1. The first turn's states together are no longer than the wait its caller
   saw, and within a stated slack of it. What is left is the hop from the
   report back to the caller.
2. Each turn's sleep is told as its effects.
3. The second turn waits in the queue for most of the first's sleep.

The sleep is the fake edge's, so the check is about where time is told,
not about how fast anything runs.

<a name="chunk-nt-turn-clock-edge"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#nt-turn-clock-edge`</sub>

```rust {#nt-turn-clock-edge}
/// How long the sleepy edge takes to answer each perform.
const SLEPT: Duration = Duration::from_millis(300);

/// What a turn's states may leave untold of the wait its caller saw: the
/// hop from the report back to the caller.
const TOLD_WITHIN: Duration = Duration::from_millis(100);

/// An edge that sleeps [`SLEPT`] before it answers, counting each perform
/// and saying when one starts.
#[derive(Default)]
struct Sleepy {
    performed: std::sync::atomic::AtomicUsize,
    started: tokio::sync::Notify,
}

impl EdgeHandler for Sleepy {
    fn perform(&self, _: &EffectName, _: Position, _: &Tag, _: &Datum) -> AttemptResult {
        self.performed.fetch_add(1, std::sync::atomic::Ordering::SeqCst);
        self.started.notify_one();
        std::thread::sleep(SLEPT);
        AttemptResult::Returned(Datum::Null)
    }
}

fn sleepy_install() -> Install {
    Install {
        interface: InterfacePin("pin:sleepy".into()), name: "Sleepy".into(), ops: [(OpName("sleep".into()), Declaration::read())].into(),
        handler: HandlerRef::Edge(Binding { artifact: "sleepy".into(), interface: "pin:sleepy".into(), admission: "sim".into() }),
        scopes: Default::default(), shapes: Default::default(),
    }
}

/// Serves each request: asks the sleepy edge once, then replies.
fn sleeps_then_replies(heard: &[Datum]) -> ScriptStep {
    match heard.len() % 3 {
        0 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        1 => ScriptStep::Call { interface: "Sleepy", op: "sleep", arg: Datum::Null },
        _ => {
            let from = match &heard[heard.len() - 2] {
                Datum::Map(request) => request.get("from").cloned().unwrap_or(Datum::Null),
                _ => Datum::Null,
            };
            ScriptStep::Call { interface: "Serve", op: "reply", arg: Datum::Map([("to".to_string(), from), ("value".to_string(), Datum::Null)].into()) }
        }
    }
}
```

<a name="chunk-nt-turn-clock-run"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#nt-turn-clock-run`</sub>

```rust {#nt-turn-clock-run}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_clocked_turn_tells_where_its_time_went_and_a_queued_input_waits_its_turn() {
    let path = scratch("turn-clock");
    let sleepy = Arc::new(Sleepy::default());
    let make: Arc<Make<Script>> = Arc::new(|| (Script, held(BTreeMap::from([("sleeps-then-replies".to_string(), sleeps_then_replies as ScriptFn)]))));
    let shell = Arc::new(Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), Script.caps(), 1, make,
        BTreeMap::from([("sleepy".to_string(), sleepy.clone() as Arc<dyn EdgeHandler>)])));
    let installs = vec![MachineHandler::Serve.install("Serve"), sleepy_install()];
    let cog = shell.admit(CogSpec { installs, ..spec("sleeps-then-replies") }).await.expect("admitted");
    let cog_id = shell.cog_id(cog).await.expect("held");
    let given = |id: &'static str| {
        let (shell, cog_id) = (shell.clone(), cog_id.clone());
        tokio::spawn(async move {
            let began = std::time::Instant::now();
            let told = shell.clocked_input_of_family(&cog_id, id, Datum::Null, x0k_runtime_native::InputClass::Write, Duration::from_secs(10), Vec::new(), false).await;
            (told, began.elapsed())
        })
    };
    let first = given("t1");
    sleepy.started.notified().await;
    let second = given("t2");
    let ((first, waited), (second, _)) = (first.await.expect("joined"), second.await.expect("joined"));
    shell.stop().await;
    assert_eq!(sleepy.performed.load(std::sync::atomic::Ordering::SeqCst), 2, "each turn slept once");
    let first = match first {
        (Ok(_), Some(spent)) => spent,
        told => panic!("the first turn was answered and clocked: {told:?}"),
    };
    let second = match second {
        (Ok(_), Some(spent)) => spent,
        told => panic!("the second turn was answered and clocked: {told:?}"),
    };
    let untold = waited.checked_sub(first.total());
    assert!(untold.is_some_and(|untold| untold <= TOLD_WITHIN),
        "the states never overlap and account for the wait within {TOLD_WITHIN:?}: {first:?} of {waited:?}");
    assert!(first.effects >= SLEPT && second.effects >= SLEPT, "each turn's sleep is told as its effects: {first:?} {second:?}");
    assert!(second.queued >= SLEPT / 2, "the second waited in the queue while the first slept: {second:?}");
}
```

## A message acknowledged

A message from outside, a form sent to a REPL session among them, waits in
the shell's process until a receive hears it. A stop loses every message
still waiting, and recovery performs a receive again under its attempt,
leaving the message to its sender to send again (`MachineHandler::arrives`,
`x0k:implementation/platform/runtime-recovery`). The machine tells a
sender when to stop: once the arrival row that records a message is
durable, it acknowledges the message (`Command::Acknowledge`), and the
shell drops it from the inbox. `deliver_acknowledged` hands that
acknowledgement to the sender, so a sender that answers its own caller
only once its message is acknowledged never answers for a message a stop
can lose.

The sender's wait travels with the message, in the same input, so the
machine's task holds the wait before any receive can hear the message,
and no acknowledgement can come before its waiter. The task also keeps
every message it has acknowledged, so a message delivered again after its
acknowledgement is acknowledged at once. A shell that stops drops every
wait it holds, and each answers that its message was not acknowledged.

<a name="chunk-native-acknowledgement"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#native-acknowledgement`</sub>

```rust {#native-acknowledgement}
/// The machine's acknowledgement of a message delivered from outside
/// ([`Shell::deliver_acknowledged`]): `true` once the cog that hears it has
/// recorded it durably, `false` once the shell stops first.
pub struct Acknowledgement(oneshot::Receiver<()>);

impl std::future::Future for Acknowledgement {
    type Output = bool;

    fn poll(mut self: std::pin::Pin<&mut Self>, cx: &mut std::task::Context<'_>) -> std::task::Poll<bool> {
        std::future::Future::poll(std::pin::Pin::new(&mut self.0), cx).map(|answered| answered.is_ok())
    }
}
```

The check delivers a message no cog listens for. Once the machine's task
has handled the delivery, the message is not acknowledged. A cog that
receives once is then admitted: it hears the message, and the message is
acknowledged with its arrival row durable. Delivered again, the message is
acknowledged at once. A message delivered after the cog ended is never
heard, and the shell's stop answers that it was not acknowledged.

<a name="chunk-nt-acknowledged"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#nt-acknowledged`</sub>

```rust {#nt-acknowledged}
#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_message_is_acknowledged_once_the_cog_that_hears_it_has_recorded_it_durably() {
    let path = scratch("acknowledged");
    let store = Arc::new(MachineJournal::open_as(&path).expect("a journal"));
    let shell = Shell::start(store.clone(), Script.caps(), 1, scripts(), edges(&counter()));
    let mut acknowledged = shell.deliver_acknowledged("go", "m1", Datum::Text("on".into()));
    // An ask the machine's task answers in turn, so the delivery is handled once it answers.
    assert!(shell.turn("no turn").await.is_none());
    assert!(tokio::time::timeout(Duration::ZERO, &mut acknowledged).await.is_err(),
        "a message no cog has heard is not acknowledged");

    let spec = CogSpec { installs: vec![inbox_install()], nonce: "gus".into(), ..spec("receives") };
    let cog = shell.admit(spec).await.expect("admitted");
    assert!(acknowledged.await, "the message is acknowledged once heard");
    let heard = MachineJournal::read_existing_as(&path).expect("the journal reads").into_iter()
        .filter_map(|recorded| machine_row(recorded).ok())
        .find(|recorded| matches!(&recorded.row.body, Body::Input(x0k_runtime::row::InputBody::Arrival { id, .. }) if id == "m1"))
        .expect("the cog recorded the message it heard");
    assert!(store.durable(&heard.execution).is_some_and(|durable| durable >= heard.position),
        "the arrival row is durable when the message is acknowledged");
    assert_eq!(shell.ended(cog).await, Some(Ended::Value(Datum::Text("on".into()))), "the cog heard the message");

    let again = shell.deliver_acknowledged("go", "m1", Datum::Text("on".into()));
    let unheard = shell.deliver_acknowledged("go", "m2", Datum::Text("on".into()));
    shell.stop().await;
    assert!(again.await, "a message acknowledged before is acknowledged at once");
    assert!(!unheard.await, "a message no cog heard before the stop is not acknowledged");
}
```

## A shell several hosts share

A node has one machine for each installation (`machine-of-cogs` §1), so
every host of cogs on it, the REPL's sessions and the cells' cogs among
them, stands on one shell over one journal. `SharedShell` is that shell
with what its hosts need of it: the journal's store, the admit, evolve
and terminal rows the journal held before the shell started, the
directory, and the runtime the shell lives on. Each host hands in a
finder, its part of how a worker finds a program by name, and a name is
found by the first finder that finds it. A host opens its own cogs from
those rows and keeps no journal of its own: an admit names a cog and its
program, an evolve the program it moved to, a terminal that it ended.
Those three kinds are all a host reads, so they are all the shell keeps;
a row of any other kind is passed over unread, and a cog's inputs and
effects, the bulk of a long journal, are never held in memory for the
life of the process.
The shell runs one worker per core the node offers, with no ceiling of its
own: cogs share nothing, so as many compute at once as there are cores.

`SharedShell` started the shell, so its stop stops it, whatever host
still stands on it. Hosts are not stopped first: the REPL's sessions'
host and the cell host each hold the shell until they are dropped, and
either may outlive the stop. A host left holding the shell finds it
stopped. The stop also drops the shared shell's own handle on the store,
so the journal is let go when the stop returns. The one exception is a host
that keeps the store itself, as the REPL's host does: the journal is let go
when that host is dropped.

<a name="chunk-native-shared"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#native-shared`</sub>

```rust {#native-shared}
/// Why a shared shell did not start.
#[derive(Debug, thiserror::Error)]
pub enum SharedRefused {
    /// The directory or the runtime could not be made.
    #[error("the shared shell's files: {0}")]
    Io(#[from] std::io::Error),
    /// The journal could not be read or opened as its one writer.
    #[error("the shared shell's journal: {0}")]
    Journal(#[from] x0k_journal::Error),
}

/// The kinds of row a host opens its cogs from: an admit names a cog and
/// its program, an evolve the program it moved to, a terminal that it ended.
const HOST_ROW_KINDS: [&str; 3] = ["admit", "evolve", "terminal"];

/// One shell over the journal in one directory, on a runtime of its own,
/// for every host of cogs that stands on it.
pub struct SharedShell {
    shell: Arc<Shell>,
    store: Arc<MachineJournal>,
    /// The journal's admits, evolves and terminals from before the shell
    /// started; no row of any other kind is kept.
    rows: Vec<x0k_journal::Recorded<Row>>,
    dir: PathBuf,
    runtime: tokio::runtime::Runtime,
}

impl SharedShell {
    /// Start a shell over the journal in `dir`. A worker makes its adapter
    /// with `adapter` and finds a program with the first of `finders` that
    /// finds its name; `edges` answer installs by artifact.
    pub fn start<A: Adapter + 'static>(dir: &Path, adapter: fn() -> A, finders: Vec<Finder<A::Program>>,
        edges: BTreeMap<String, Arc<dyn EdgeHandler>>) -> Result<SharedShell, SharedRefused> {
        std::fs::create_dir_all(dir)?;
        let journal = dir.join("journal.x0kj");
        // The writer's lock is taken first, so a journal another writer holds
        // is refused by name before any of it is read.
        let existed = journal.exists();
        let store = Arc::new(MachineJournal::open_as(&journal)?);
        let rows = match existed {
            true => MachineJournal::read_existing_kinds_as(&journal, &HOST_ROW_KINDS)?.into_iter()
                .filter_map(|recorded| store::machine_row(recorded).ok()).collect(),
            false => Vec::new(),
        };
        let caps = adapter().caps();
        let make: Arc<Make<A>> =
            Arc::new(move || (adapter(), first_found(finders.iter().map(|finder| finder()).collect())));
        let runtime = tokio::runtime::Builder::new_multi_thread().worker_threads(2).thread_name("x0k-shared-shell")
            .enable_all().build()?;
        let workers = std::thread::available_parallelism().map_or(1, std::num::NonZeroUsize::get);
        let shell = {
            let _on = runtime.enter();
            Arc::new(Shell::start(store.clone(), caps, workers, make, edges))
        };
        Ok(SharedShell { shell, store, rows, dir: dir.to_path_buf(), runtime })
    }

    /// The shell, for a host to stand on.
    pub fn shell(&self) -> Arc<Shell> {
        self.shell.clone()
    }

    /// The journal's store.
    pub fn store(&self) -> Arc<MachineJournal> {
        self.store.clone()
    }

    /// The admits, evolves and terminals the journal held before the shell
    /// started, each at its own cursor: the rows a host opens its cogs from.
    /// No row of any other kind is kept.
    pub fn rows(&self) -> &[x0k_journal::Recorded<Row>] {
        &self.rows
    }

    /// The directory the journal is in.
    pub fn dir(&self) -> &Path {
        &self.dir
    }

    /// The runtime the shell lives on, for a host to spawn its work on.
    pub fn on(&self) -> tokio::runtime::Handle {
        self.runtime.handle().clone()
    }

    /// `work`, run on the shell's runtime and waited for here; `None` when
    /// the runtime stopped before it answered.
    pub fn wait<T: Send + 'static>(&self, work: impl std::future::Future<Output = T> + Send + 'static) -> Option<T> {
        let (done, answer) = std_mpsc::channel();
        self.runtime.spawn(async move {
            let _ = done.send(work.await);
        });
        answer.recv().ok()
    }

    /// Stop where everything stands, as a process dies, whatever host still
    /// stands on the shell, and wait until nothing the shell started holds
    /// the journal. The journal is let go once this returns, unless a host
    /// still holds its store.
    pub fn stop(self) {
        let SharedShell { shell, runtime, .. } = self;
        let (done, stopped) = std_mpsc::channel();
        runtime.spawn(async move {
            shell.stop().await;
            let _ = done.send(());
        });
        let _ = stopped.recv();
        runtime.shutdown_background();
    }
}
```

<a name="chunk-native-module"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#native-module` · assembles [native-doc](#chunk-native-doc) · [native-worker](#chunk-native-worker) · [native-input](#chunk-native-input) · [native-driver](#chunk-native-driver) · [native-carry](#chunk-native-carry) · [native-perform](#chunk-native-perform) · [native-shell](#chunk-native-shell) · [native-acknowledgement](#chunk-native-acknowledgement) · [native-shared](#chunk-native-shared)</sub>

```rust {#native-module file="src/lib.rs"}
<<native-doc>>

<<native-worker>>

<<native-input>>

<<native-driver>>

<<native-carry>>

<<native-perform>>

<<native-shell>>

<<native-acknowledgement>>

<<native-shared>>
```

Cogs on one shell compute at the same time, each on a worker of its own,
as `machine-of-cogs` §7 has it: cogs share nothing, so running them in
parallel needs no coordination. The first check admits two cogs whose one
step computes until the other is computing too, for at most two seconds.
Each ends with whether it met the other. On one worker the first computes
alone until its two seconds run out, and only then does the second start.

The second check places a cog that computes until a later one runs. While
it computes, one short cog after another comes and goes, as many as the
shell has other workers. Then the later cog is admitted. It goes to a free
worker, not to the one the first holds; a placement taking workers in turn
would have come round to the first's. Both checks need a node with two
cores and stand on fewer.

<a name="chunk-native-workers-test"></a><sub>[`tests/workers.rs`](../../crates/x0k-runtime-native/tests/workers.rs) · `#native-workers-test`</sub>

```rust {#native-workers-test file="tests/workers.rs"}
//! Cogs on a shared shell compute at the same time.
use std::collections::BTreeMap;
use std::sync::atomic::{AtomicBool, AtomicUsize, Ordering};
use std::sync::Arc;
use std::time::{Duration, Instant};

use x0k_runtime::budget::Budget;
use x0k_runtime::machine::CogSpec;
use x0k_runtime::row::Ended;
use x0k_runtime::sim::{Script, ScriptFn, ScriptStep};
use x0k_runtime_contract::Datum;
use x0k_runtime_native::{held, Finder, SharedShell};

/// How many `meets` cogs have started computing.
static COMPUTING: AtomicUsize = AtomicUsize::new(0);

/// Compute until another `meets` cog is computing too, for at most two
/// seconds; end with 1 if it met one, else 0.
fn meets(_: &[Datum]) -> ScriptStep {
    COMPUTING.fetch_add(1, Ordering::SeqCst);
    let started = Instant::now();
    while COMPUTING.load(Ordering::SeqCst) < 2 && started.elapsed() < Duration::from_secs(2) {
        std::thread::sleep(Duration::from_millis(1));
    }
    ScriptStep::Finish(Datum::Integer(u64::from(COMPUTING.load(Ordering::SeqCst) >= 2).into()))
}

fn spec(nonce: &str) -> CogSpec {
    CogSpec {
        adapter: "script", program: "meets".into(), interpreter: Datum::Null, input: Datum::Null, installs: Vec::new(),
        budget: Budget::default(), nonce: nonce.into(), contained: false, rests_on_input: false,
    }
}

#[test]
fn two_cogs_on_a_shared_shell_compute_at_the_same_time() {
    let dir = std::env::temp_dir().join(format!("x0k-runtime-native-workers-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    let finder: Finder<ScriptFn> = Arc::new(|| held(BTreeMap::from([("meets".to_string(), meets as ScriptFn)])));
    let shared = SharedShell::start(&dir, || Script, vec![finder], BTreeMap::new()).expect("the shell starts");
    let shell = shared.shell();
    let ended = shared.wait(async move {
        let mut cogs = Vec::new();
        for nonce in ["a", "b"] {
            cogs.push(shell.admit(spec(nonce)).await.expect("admitted"));
        }
        let mut ended = Vec::new();
        for cog in cogs {
            ended.push(shell.ended(cog).await);
        }
        ended
    }).expect("the shell answers");
    shared.stop();
    let _ = std::fs::remove_dir_all(&dir);
    let met = Some(Ended::Value(Datum::Integer(1u64.into())));
    assert_eq!(ended, [met.clone(), met], "each cog computed while the other did");
}

/// Whether `holds` has started, and whether `joins` has run.
static HOLDING: AtomicBool = AtomicBool::new(false);
static JOINED: AtomicBool = AtomicBool::new(false);

/// Compute until `joins` has run, for at most two seconds; end with 1 if
/// it did, else 0.
fn holds(_: &[Datum]) -> ScriptStep {
    HOLDING.store(true, Ordering::SeqCst);
    let started = Instant::now();
    while !JOINED.load(Ordering::SeqCst) && started.elapsed() < Duration::from_secs(2) {
        std::thread::sleep(Duration::from_millis(1));
    }
    ScriptStep::Finish(Datum::Integer(u64::from(JOINED.load(Ordering::SeqCst)).into()))
}

/// Say it has run, and end.
fn joins(_: &[Datum]) -> ScriptStep {
    JOINED.store(true, Ordering::SeqCst);
    ScriptStep::Finish(Datum::Null)
}

fn ends(_: &[Datum]) -> ScriptStep {
    ScriptStep::Finish(Datum::Null)
}

fn running(program: &str, nonce: String) -> CogSpec {
    CogSpec { program: program.into(), nonce, ..spec("") }
}

#[test]
fn a_new_cog_goes_to_a_free_worker_not_to_one_a_computing_cog_holds() {
    let workers = std::thread::available_parallelism().map_or(1, std::num::NonZeroUsize::get);
    if workers < 2 {
        return;
    }
    let dir = std::env::temp_dir().join(format!("x0k-runtime-native-placed-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    let finder: Finder<ScriptFn> = Arc::new(|| held(BTreeMap::from([
        ("holds".to_string(), holds as ScriptFn), ("joins".to_string(), joins as ScriptFn),
        ("ends".to_string(), ends as ScriptFn),
    ])));
    let shared = SharedShell::start(&dir, || Script, vec![finder], BTreeMap::new()).expect("the shell starts");
    let shell = shared.shell();
    let ended = shared.wait(async move {
        let first = shell.admit(running("holds", "first".into())).await.expect("admitted");
        while !HOLDING.load(Ordering::SeqCst) {
            tokio::time::sleep(Duration::from_millis(1)).await;
        }
        for n in 1..workers {
            let short = shell.admit(running("ends", format!("short-{n}"))).await.expect("admitted");
            shell.ended(short).await;
        }
        let later = shell.admit(running("joins", "later".into())).await.expect("admitted");
        shell.ended(later).await;
        shell.ended(first).await
    }).expect("the shell answers");
    shared.stop();
    let _ = std::fs::remove_dir_all(&dir);
    assert_eq!(ended, Some(Ended::Value(Datum::Integer(1u64.into()))), "the later cog ran while the first computed");
}
```

A shared shell started over a long journal holds, of its rows, only the
admits, evolves and terminals its hosts open their cogs from. The check
writes a journal of ten thousand inputs, each a map of a few short texts
as a message is, over eight cogs, with an admit for each, an evolve for
four and a terminal for two, and starts a shell over it. The shell keeps
those fourteen rows, each at its own cursor, and the bytes it still holds
once started stay under twice the journal's file: the store's own copy
of each record, and the shell's runtime and workers on however many cores
the host has. A
shell that kept every row decoded would hold the inputs a second time,
each map several times the bytes its record takes in the file. The
bytes are counted by allocation, so the file holds this one check alone.

<a name="chunk-native-shared-rows-test"></a><sub>[`tests/shared_rows.rs`](../../crates/x0k-runtime-native/tests/shared_rows.rs) · `#native-shared-rows-test`</sub>

```rust {#native-shared-rows-test file="tests/shared_rows.rs"}
//! A shared shell keeps, of the journal it starts over, only the rows its
//! hosts open their cogs from.
use std::alloc::{GlobalAlloc, Layout, System};
use std::collections::BTreeMap;
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;

use x0k_journal::{Admission, CogId, Head, JournalStore};
use x0k_runtime::ids::ClosurePin;
use x0k_runtime::row::{AdmitBody, Body, Ended, InputBody, Row};
use x0k_runtime::sim::{Script, ScriptFn};
use x0k_runtime_contract::Datum;
use x0k_runtime_native::store::stored_row;
use x0k_runtime_native::{held, Finder, MachineJournal, SharedShell};

/// The system allocator, counting the bytes live now.
struct LiveBytes;

static LIVE: AtomicUsize = AtomicUsize::new(0);

// SAFETY: every call is forwarded to the system allocator under the caller's
// contract; the count is a side table that never touches the memory.
unsafe impl GlobalAlloc for LiveBytes {
    unsafe fn alloc(&self, layout: Layout) -> *mut u8 {
        // SAFETY: forwarded to the system allocator under the caller's contract.
        let pointer = unsafe { System.alloc(layout) };
        if !pointer.is_null() {
            LIVE.fetch_add(layout.size(), Ordering::Relaxed);
        }
        pointer
    }

    unsafe fn dealloc(&self, pointer: *mut u8, layout: Layout) {
        // SAFETY: forwarded to the system allocator under the caller's contract.
        unsafe { System.dealloc(pointer, layout) };
        LIVE.fetch_sub(layout.size(), Ordering::Relaxed);
    }
}

#[global_allocator]
static COUNTED: LiveBytes = LiveBytes;

const COGS: usize = 8;
const INPUTS_PER_COG: usize = 1_250;

fn admitted(_: &Head<'_>) -> Admission {
    Admission::Admit
}

/// An arrival as a message is: a map of a few short texts.
fn arrival(n: usize) -> Body {
    let value = Datum::Map((0..8).map(|field| (format!("field{field}"), Datum::Text(format!("{n:08}-{}", "m".repeat(24)))))
        .collect());
    Body::Input(InputBody::Arrival { answers: 0, id: format!("message-{n}"), value, read: false, opens_turn: false })
}

fn admit(nonce: String) -> Body {
    Body::Admit(AdmitBody {
        program: "ends".into(), adapter: "script".into(), interpreter: Datum::Null, input: Datum::Null,
        installs: Vec::new(), nonce, parent: None, closure: Some(ClosurePin("closure".into())), rests_on_input: false,
    })
}

/// Write the journal in `dir` as its writer does, and answer how many of
/// its rows are admits, evolves and terminals.
fn long_journal(dir: &std::path::Path) -> usize {
    let journal = MachineJournal::open_as(dir.join("journal.x0kj")).expect("the journal opens");
    let mut kept = 0;
    let mut write = |cog_id: &CogId, body: Body| {
        kept += usize::from(matches!(body, Body::Admit(_) | Body::Evolve(_) | Body::Terminal(_)));
        journal.append(cog_id, stored_row(&Row { mclock: 0, body, sealed: None }), &admitted).expect("appended");
    };
    for cog in 0..COGS {
        let cog_id = CogId::new(format!("cog-{cog}"));
        write(&cog_id, admit(format!("cog-{cog}")));
        for input in 0..INPUTS_PER_COG {
            write(&cog_id, arrival(cog * INPUTS_PER_COG + input));
        }
        if cog < 4 {
            write(&cog_id, Body::Evolve(Datum::Map(BTreeMap::from([("program".into(), Datum::Text("ends".into()))]))));
        }
        if cog < 2 {
            write(&cog_id, Body::Terminal(Ended::Value(Datum::Null)));
        }
    }
    kept
}

#[test]
fn a_shared_shell_keeps_only_the_rows_its_hosts_open_cogs_from() {
    let scratch = tempfile::tempdir().expect("a scratch directory");
    let dir = scratch.path();
    let kept = long_journal(dir);
    let file = std::fs::metadata(dir.join("journal.x0kj")).expect("the journal").len() as usize;
    let finder: Finder<ScriptFn> = Arc::new(|| held(BTreeMap::new()));

    let before = LIVE.load(Ordering::Relaxed);
    let shared = SharedShell::start(dir, || Script, vec![finder], BTreeMap::new()).expect("the shell starts");
    let retained = LIVE.load(Ordering::Relaxed).saturating_sub(before);

    let rows = shared.rows();
    let kinds: Vec<&str> = rows.iter().map(|recorded| recorded.row.body.kind()).collect();
    let read_all = MachineJournal::read_existing_as(dir.join("journal.x0kj")).expect("the journal reads");
    let cursors: Vec<u64> = read_all.iter().filter(|recorded| ["admit", "evolve", "terminal"].contains(&recorded.row.kind.as_str()))
        .map(|recorded| recorded.seq).collect();
    let held_rows = rows.len();
    let held_cursors: Vec<u64> = rows.iter().map(|recorded| recorded.seq).collect();
    shared.stop();

    assert!(retained <= file * 2,
        "the shell holds {retained} bytes once started over a journal of {file} bytes, more than twice it");
    assert_eq!(held_rows, kept, "the shell holds the admits, evolves and terminals and nothing else: {kinds:?}");
    assert_eq!(held_cursors, cursors, "each row it holds is at its own cursor");
}
```


## A host stopped mid-wait

A cog may wait minutes on one call: a model's answer or a tool's run. When
its host stops while the call is under way and starts again over the same
journal, the cog is opened at that wait. Its effect has the identity it had,
because a replay reaches it at the same position, and it is not issued
again. The recovery rule (`x0k:implementation/platform/runtime-recovery`,
"The rule") hands an attempt left with no result to its edge's probe when
the operation declares one. An edge that keeps its requests in flight by
identity, as an edge outside the host does, answers that probe when the
answer it was waiting for arrives. That re-attaches the cog to the call,
and the answer is written as the probe's.

The checks stop a shell while its cog waits on such an edge, start another
over the journal, open the cog, and only then let the answer come. A cog
that only waits ends with the answer, and its journal holds one request and
one answer. A cog that serves from a state, stopped mid-call, replies to the
caller who gives the same input again. In both, the edge issued the request
once and was probed once.

A read its interface declares answered by reference is not probed but
read again. A cog reads through such an edge, then waits on the slow call,
and its shell is stopped there. The journal holds the read's reference,
never its answer. A shell started over the journal hands the edge that
reference before the cog runs, and the cog ends with the answer the read
gave. The edge read once and read again once.
A host may open a cog before it mounts the edges its effects go to, as
x0kd opens every journaled cell before it seats them. Any attempt whose
edge is not mounted yet waits for the mount and goes to the edge once it
is: a read again by reference, a probe of a call that was in flight when
the last process stopped, or a perform. A read again through a mounted
edge that fails still stops the cog. The wait is bounded. An attempt whose
edge is still not mounted a minute on fails, naming the artifact and what
it waited to do, so a host whose manifest dropped the edge answers by name
rather than leaving the cog waiting. A shell started over the journal with
no edge, which opens the cog and only then mounts them, ends the cog with
the same answer, whether its resume reads again or probes a call in
flight. One that never mounts the edge, with the bound cut short, has the
cog stopped or its call failed by name rather than waiting.

<a name="chunk-native-restart-test"></a><sub>[`tests/restart.rs`](../../crates/x0k-runtime-native/tests/restart.rs) · `#native-restart-test`</sub>

```rust {#native-restart-test file="tests/restart.rs"}
//! A cog waiting on a call when its host stops is resumed at that wait.
use std::collections::BTreeMap;
use std::path::PathBuf;
use std::sync::{Arc, Condvar, Mutex};
use std::time::Duration;

use x0k_runtime::adapter::Adapter;
use x0k_runtime::budget::Budget;
use x0k_runtime::ids::{EffectName, InterfacePin, OpName, Position, Tag};
use x0k_runtime::install::{HandlerRef, Install, MachineHandler};
use x0k_runtime::machine::{CogSpec, InputClass};
use x0k_runtime::row::{AttemptResult, Body, Ended};
use x0k_runtime::sim::{Script, ScriptFn, ScriptStep};
use x0k_runtime_contract::{Binding, Datum, Declaration, EffectCeiling, EffectResult, Probed};
use x0k_runtime_native::store::machine_row;
use x0k_runtime_native::{held, Checkpoints, EdgeHandler, MachineJournal, Make, NoOutcome, Shell};

/// A call that outlives its host: issued once, answered when released, and
/// probed after a restart by re-attaching to the request in flight.
#[derive(Default)]
struct Slow {
    issued: Mutex<Vec<Position>>,
    probed: Mutex<Vec<Position>>,
    released: Mutex<bool>,
    changed: Condvar,
}

impl Slow {
    fn release(&self) {
        *self.released.lock().expect("held") = true;
        self.changed.notify_all();
    }

    /// The answer, once released.
    fn answer(&self) -> Datum {
        let held = self.released.lock().expect("held");
        let _ = self.changed.wait_timeout_while(held, Duration::from_secs(30), |released| !*released).expect("held");
        Datum::Text("the model's answer".into())
    }
}

impl EdgeHandler for Slow {
    fn perform(&self, _: &EffectName, attempt: Position, _: &Tag, _: &Datum) -> AttemptResult {
        self.issued.lock().expect("held").push(attempt);
        AttemptResult::Returned(self.answer())
    }

    fn probe(&self, _: &EffectName, attempt: Position, _: &Tag, _: &Datum) -> Probed {
        self.probed.lock().expect("held").push(attempt);
        Probed::Happened(EffectResult { value: self.answer(), recorded: None, typed: None })
    }
}

fn slow_install() -> Install {
    let declared = Declaration::consequential(EffectCeiling::NonIdempotent, true).expect("a consequential act");
    Install {
        interface: InterfacePin("pin:slow".into()), name: "Slow".into(), ops: [(OpName("ask".into()), declared)].into(),
        handler: HandlerRef::Edge(Binding { artifact: "slow".into(), interface: "pin:slow".into(), admission: "sim".into() }),
        scopes: Default::default(), shapes: Default::default(),
    }
}

/// Ask once and end with the answer.
fn asks(heard: &[Datum]) -> ScriptStep {
    match heard {
        [] => ScriptStep::Call { interface: "Slow", op: "ask", arg: Datum::Text("a question".into()) },
        [answer, ..] => ScriptStep::Finish(answer.clone()),
    }
}

fn field(request: &Datum, name: &str) -> Datum {
    match request {
        Datum::Map(fields) => fields.get(name).cloned().unwrap_or(Datum::Null),
        _ => Datum::Null,
    }
}

/// Serve from a state, the count of calls served: each call is asked of
/// the slow edge and replied its answer.
fn serves(heard: &[Datum]) -> ScriptStep {
    let at = heard.len();
    match at % 3 {
        0 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Integer(((at / 3) as u64).into()) },
        1 => ScriptStep::Call { interface: "Slow", op: "ask", arg: field(&heard[at - 1], "arg") },
        _ => ScriptStep::Call { interface: "Serve", op: "reply", arg: Datum::Map([
            ("to".to_string(), field(&heard[at - 2], "from")), ("value".to_string(), heard[at - 1].clone()),
        ].into()) },
    }
}

fn make() -> Arc<Make<Script>> {
    Arc::new(|| (Script, held(BTreeMap::from([("asks".to_string(), asks as ScriptFn), ("serves".to_string(), serves as ScriptFn),
        ("reads".to_string(), reads as ScriptFn)]))))
}

/// Serve forever: read the clock for each call, and reply with what it read.
fn reads(heard: &[Datum]) -> ScriptStep {
    let at = heard.len();
    match at % 3 {
        0 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        1 => ScriptStep::Call { interface: "Clock", op: "now", arg: field(&heard[at - 1], "arg") },
        _ => ScriptStep::Call { interface: "Serve", op: "reply", arg: Datum::Map([
            ("to".to_string(), field(&heard[at - 2], "from")), ("value".to_string(), heard[at - 1].clone()),
        ].into()) },
    }
}

/// A clock that counts the reads it answers.
#[derive(Default)]
struct CountedClock(std::sync::atomic::AtomicUsize);

impl EdgeHandler for CountedClock {
    fn perform(&self, _: &EffectName, _: Position, _: &Tag, _: &Datum) -> AttemptResult {
        self.0.fetch_add(1, std::sync::atomic::Ordering::SeqCst);
        AttemptResult::Returned(Datum::Integer(7u64.into()))
    }
}

/// Keys that seal every row but an effect's, and count the effect rows
/// they refused.
#[derive(Default)]
struct RefusesEffects(std::sync::atomic::AtomicUsize);

impl x0k_runtime_native::CallKeys for RefusesEffects {
    fn seal(&self, _: &str, items: &[(String, Vec<u8>)]) -> Result<Option<Vec<Vec<u8>>>, x0k_runtime_native::KeysRefused> {
        if items.iter().any(|(label, _)| label.starts_with("eff/")) {
            self.0.fetch_add(1, std::sync::atomic::Ordering::SeqCst);
            return Err(x0k_runtime_native::KeysRefused("the keyring is locked".into()));
        }
        Ok(Some(items.iter().map(|(label, _)| label.as_bytes().to_vec()).collect()))
    }

    fn open(&self, _: &str, _: &[(String, &[u8])]) -> Result<Vec<Vec<u8>>, x0k_runtime::machine::Unopened> {
        Err(x0k_runtime::machine::Unopened::Missing)
    }

    fn destroy(&self, _: &[String]) -> Result<(), x0k_runtime_native::KeysRefused> {
        Ok(())
    }
}

fn spec(program: &str, installs: Vec<Install>) -> CogSpec {
    CogSpec {
        adapter: "script", program: program.into(), interpreter: Datum::Null, input: Datum::Null, installs,
        budget: Budget::default(), nonce: program.into(), contained: false, rests_on_input: false,
    }
}

/// A fresh journal path under the system's scratch directory.
fn scratch(name: &str) -> PathBuf {
    let dir = std::env::temp_dir().join(format!("x0k-runtime-native-restart-{name}-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    dir.join("journal.x0kj")
}

/// The journal at `path`, opened as its one writer once a stopped shell has
/// let go of it: the wait is on the journal's lock, and a shell that still
/// holds it a minute on is named.
async fn reopened(path: &PathBuf) -> MachineJournal {
    let bound = std::time::Duration::from_secs(60);
    let held = path.clone();
    let let_go = tokio::task::spawn_blocking(move || MachineJournal::let_go_within(&held, bound))
        .await.expect("the wait on the journal's lock ran").expect("the journal's lock is read");
    assert!(let_go, "the stopped shell still holds {path:?} after {bound:?}");
    MachineJournal::open_as(path).expect("the journal opens")
}

/// The journal's rows as kinds, an effect by its operation and a result by
/// whether a probe found it.
fn kinds(path: &PathBuf) -> Vec<String> {
    MachineJournal::read_existing_as(path).expect("the journal reads").into_iter()
        .filter_map(|recorded| machine_row(recorded).ok()).map(|recorded| match &recorded.row.body {
            Body::Eff(eff) => format!("eff {}", eff.tag.op.0),
            Body::EffResult(result) => format!("eff_result{}", if result.by_probe { " by probe" } else { "" }),
            other => other.kind().to_string(),
        }).collect()
}

/// Once the edge has been issued the request.
async fn issued(slow: &Slow) {
    for _ in 0..3000 {
        if !slow.issued.lock().expect("held").is_empty() {
            return;
        }
        tokio::time::sleep(Duration::from_millis(1)).await;
    }
    panic!("the request was never issued");
}

fn edges(slow: &Arc<Slow>) -> BTreeMap<String, Arc<dyn EdgeHandler>> {
    BTreeMap::from([("slow".to_string(), slow.clone() as Arc<dyn EdgeHandler>)])
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_cog_waiting_on_a_call_when_its_host_stops_is_resumed_at_that_wait_and_never_issues_it_again() {
    let path = scratch("waits");
    let slow = Arc::new(Slow::default());
    let shell = Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), Script.caps(), 1, make(), edges(&slow));
    let cog = shell.admit(spec("asks", vec![slow_install()])).await.expect("admitted");
    issued(&slow).await;
    let cog_id = shell.cog_id(cog).await.expect("held");
    shell.stop().await;

    let shell = Shell::start(Arc::new(reopened(&path).await), Script.caps(), 1, make(), edges(&slow));
    let cog = shell.open(cog_id, Budget::default()).await.expect("opened");
    slow.release();
    let ended = tokio::time::timeout(Duration::from_secs(10), shell.ended(cog)).await;
    shell.stop().await;
    assert_eq!(ended, Ok(Some(Ended::Value(Datum::Text("the model's answer".into())))), "the answer reached the cog");
    assert_eq!(kinds(&path), ["admit", "eff ask", "eff_result by probe", "terminal"], "one request, one answer");
    assert_eq!(slow.issued.lock().expect("held").len(), 1, "issued once");
    assert_eq!(slow.probed.lock().expect("held").len(), 1, "re-attached once");
}

/// Stop a shell while its cog waits on the slow edge: the cog's id.
async fn stopped_while_asking(path: &PathBuf, slow: &Arc<Slow>) -> x0k_runtime::ids::CogId {
    let shell = Shell::start(Arc::new(MachineJournal::open_as(path).expect("a journal")), Script.caps(), 1, make(), edges(slow));
    let cog = shell.admit(spec("asks", vec![slow_install()])).await.expect("admitted");
    issued(slow).await;
    let cog_id = shell.cog_id(cog).await.expect("held");
    shell.stop().await;
    cog_id
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_call_in_flight_when_its_host_stops_waits_for_its_edge_when_the_host_mounts_it_after_opening() {
    let path = scratch("waits-unmounted");
    let slow = Arc::new(Slow::default());
    let cog_id = stopped_while_asking(&path, &slow).await;

    // The host opens the cog with no edge mounted, and mounts it after.
    let shell = Shell::start(Arc::new(reopened(&path).await), Script.caps(), 1, make(), BTreeMap::new());
    let cog = shell.open(cog_id, Budget::default()).await.expect("opened");
    // Long after the open has probed the call: the probe waits for the edge.
    tokio::time::sleep(Duration::from_millis(500)).await;
    shell.mount("slow", slow.clone());
    slow.release();
    let ended = tokio::time::timeout(Duration::from_secs(10), shell.ended(cog)).await;
    shell.stop().await;
    assert_eq!(ended, Ok(Some(Ended::Value(Datum::Text("the model's answer".into())))),
        "the call re-attached once its edge was mounted");
    assert_eq!(kinds(&path), ["admit", "eff ask", "eff_result by probe", "terminal"], "one request, one answer");
    assert_eq!(slow.probed.lock().expect("held").len(), 1, "re-attached once");
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_call_in_flight_whose_edge_is_never_mounted_fails_by_name_once_the_wait_runs_out() {
    let path = scratch("waits-never-mounted");
    let slow = Arc::new(Slow::default());
    let cog_id = stopped_while_asking(&path, &slow).await;

    let shell = Shell::start(Arc::new(reopened(&path).await), Script.caps(), 1, make(), BTreeMap::new());
    shell.bound_unmounted_waits(Duration::from_millis(100));
    let cog = shell.open(cog_id, Budget::default()).await.expect("opened");
    let ended = tokio::time::timeout(Duration::from_secs(10), shell.ended(cog)).await;
    shell.stop().await;
    // The first shell's call still waits on the slow edge; let it go.
    slow.release();
    let Ok(Some(Ended::Faulted(why))) = &ended else { panic!("the call failed by name: {ended:?}") };
    assert!(why.contains("no edge was mounted for slow") && why.contains("waiting to be probed"), "{why}");
    assert!(slow.probed.lock().expect("held").is_empty(), "nothing was probed");
}

/// A sealed call whose effect's row the keys refuse to seal stops its cog,
/// and the read that row stood for is never performed, though the machine
/// asked for it in the same step.
#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_read_whose_sealed_row_was_not_written_is_never_performed() {
    let path = scratch("sealed-read");
    let clock = Arc::new(CountedClock::default());
    let keys = Arc::new(RefusesEffects::default());
    let edges = BTreeMap::from([("clock".to_string(), clock.clone() as Arc<dyn EdgeHandler>)]);
    let shell = Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), Script.caps(), 1, make(), edges);
    let installs = vec![MachineHandler::Serve.install("Serve"), x0k_runtime::sim::clock_install()];
    let cog = shell.admit(CogSpec { rests_on_input: true, ..spec("reads", installs) }).await.expect("admitted");
    let cog_id = shell.cog_id(cog).await.expect("held");
    shell.bind_keys(&cog_id, keys.clone());
    let asked = shell.sealed_input_of_family(&cog_id, "s1", Datum::Null, InputClass::Write, Duration::from_secs(10), Vec::new()).await;
    shell.stop().await;
    assert!(matches!(&asked, Err(NoOutcome::CogStopped(_))), "the cog stopped: {asked:?}");
    assert_eq!(keys.0.load(std::sync::atomic::Ordering::SeqCst), 1, "the read's row was refused once");
    assert_eq!(clock.0.load(std::sync::atomic::Ordering::SeqCst), 0, "the clock was never read");
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_serving_cog_stopped_mid_call_replies_once_its_call_reattaches() {
    let path = scratch("serves");
    let slow = Arc::new(Slow::default());
    let installs = vec![MachineHandler::Serve.install("Serve"), slow_install()];
    let given = |shell: &Arc<Shell>, cog_id: &x0k_runtime::ids::CogId| {
        let (shell, cog_id) = (shell.clone(), cog_id.clone());
        tokio::spawn(async move {
            shell.input(&cog_id, "q1", Datum::Text("a question".into()), InputClass::Write, Duration::from_secs(10)).await
        })
    };
    let shell = Arc::new(Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), Script.caps(), 1, make(),
        edges(&slow)));
    let cog = shell.admit(spec("serves", installs)).await.expect("admitted");
    let cog_id = shell.cog_id(cog).await.expect("held");
    let first = given(&shell, &cog_id);
    issued(&slow).await;
    first.abort();
    let _ = first.await;
    Arc::into_inner(shell).expect("the only holder").stop().await;

    let shell = Arc::new(Shell::start(Arc::new(reopened(&path).await), Script.caps(), 1, make(), edges(&slow)));
    shell.open(cog_id.clone(), Budget::default()).await.expect("opened");
    let again = given(&shell, &cog_id);
    slow.release();
    let told = tokio::time::timeout(Duration::from_secs(10), again).await;
    Arc::into_inner(shell).expect("the only holder").stop().await;
    assert!(matches!(told, Ok(Ok(Ok(Datum::Text(ref answer)))) if answer == "the model's answer"), "{told:?}");
    assert_eq!(slow.issued.lock().expect("held").len(), 1, "issued once");
    assert_eq!(slow.probed.lock().expect("held").len(), 1, "re-attached once");
    let rows = kinds(&path);
    assert_eq!(rows.iter().filter(|row| *row == "eff ask").count(), 1, "one request: {rows:?}");
    assert!(rows.contains(&"eff_result by probe".to_string()), "its answer is the probe's: {rows:?}");
}

/// What every answer the cursored edge gives says.
const READ_AT_THE_CUT: &str = "everything as it stood at cut 7";

/// A read answered by reference: each answer names the cut it was read at,
/// and reading that cut again answers the same.
#[derive(Default)]
struct Cursored {
    read: Mutex<u32>,
    read_again: Mutex<Vec<Datum>>,
    /// Read again, the cut answers otherwise.
    moved: Mutex<bool>,
}

impl EdgeHandler for Cursored {
    fn perform(&self, _: &EffectName, _: Position, _: &Tag, _: &Datum) -> AttemptResult {
        AttemptResult::Returned(Datum::Text(READ_AT_THE_CUT.into()))
    }

    fn performed(&self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> (AttemptResult, Option<Datum>) {
        *self.read.lock().expect("held") += 1;
        (self.perform(effect, attempt, tag, arg), Some(Datum::Map([("reference".to_string(), Datum::Integer(7u64.into()))].into())))
    }

    fn reread(&self, effect: &EffectName, attempt: Position, tag: &Tag, reference: &Datum) -> AttemptResult {
        self.read_again.lock().expect("held").push(reference.clone());
        match *self.moved.lock().expect("held") {
            true => AttemptResult::Returned(Datum::Text("everything as it stands now".into())),
            false => self.perform(effect, attempt, tag, &Datum::Null),
        }
    }
}

fn cursored_install() -> Install {
    let declared = Declaration::read().answered_by_reference().expect("a read is answered by reference");
    Install {
        interface: InterfacePin("pin:cursored".into()), name: "Cursored".into(), ops: [(OpName("read".into()), declared)].into(),
        handler: HandlerRef::Edge(Binding { artifact: "cursored".into(), interface: "pin:cursored".into(), admission: "sim".into() }),
        scopes: Default::default(), shapes: Default::default(),
    }
}

/// Read, ask, and end with both answers.
fn reads_then_asks(heard: &[Datum]) -> ScriptStep {
    match heard {
        [] => ScriptStep::Call { interface: "Cursored", op: "read", arg: Datum::Null },
        [_] => ScriptStep::Call { interface: "Slow", op: "ask", arg: Datum::Text("a question".into()) },
        [read, answer, ..] => ScriptStep::Finish(Datum::List(vec![read.clone(), answer.clone()])),
    }
}

/// Delete the checkpoints the stopped shell kept: the cog was checkpointed
/// once its read was answered, and a resume from there reads nothing
/// again. Without them a resume folds the journal from its first row and
/// reads the answer again by its reference.
fn from_the_journal_alone(path: &PathBuf) {
    let _ = std::fs::remove_dir_all(Checkpoints::beside(path).dir());
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_read_answered_by_reference_is_read_again_through_its_edge_when_its_host_starts_again() {
    let path = scratch("rereads");
    let (slow, cursored) = (Arc::new(Slow::default()), Arc::new(Cursored::default()));
    let edges = || BTreeMap::from([
        ("slow".to_string(), slow.clone() as Arc<dyn EdgeHandler>),
        ("cursored".to_string(), cursored.clone() as Arc<dyn EdgeHandler>),
    ]);
    let make = || -> Arc<Make<Script>> {
        Arc::new(|| (Script, held(BTreeMap::from([("reads-then-asks".to_string(), reads_then_asks as ScriptFn)]))))
    };
    let shell = Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), Script.caps(), 1, make(), edges());
    let cog = shell.admit(spec("reads-then-asks", vec![cursored_install(), slow_install()])).await.expect("admitted");
    issued(&slow).await;
    let cog_id = shell.cog_id(cog).await.expect("held");
    shell.stop().await;
    from_the_journal_alone(&path);
    let rows = format!("{:?}", MachineJournal::read_existing_as(&path).expect("the journal reads").into_iter()
        .filter_map(|recorded| machine_row(recorded).ok()).map(|recorded| recorded.row.body).collect::<Vec<_>>());
    assert!(!rows.contains(READ_AT_THE_CUT) && rows.contains("digest"), "the read is held by its reference: {rows}");

    let shell = Shell::start(Arc::new(reopened(&path).await), Script.caps(), 1, make(), edges());
    let cog = shell.open(cog_id, Budget::default()).await.expect("opened");
    slow.release();
    let ended = tokio::time::timeout(Duration::from_secs(10), shell.ended(cog)).await;
    shell.stop().await;
    assert_eq!(ended, Ok(Some(Ended::Value(Datum::List(vec![
        Datum::Text(READ_AT_THE_CUT.into()), Datum::Text("the model's answer".into()),
    ])))), "the read is heard as it was given");
    assert_eq!(*cursored.read.lock().expect("held"), 1, "read once");
    assert_eq!(*cursored.read_again.lock().expect("held"), [Datum::Integer(7u64.into())], "read again once, at its cut");
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_read_by_reference_waits_for_its_edge_when_the_host_mounts_it_after_opening_the_cog() {
    let path = scratch("rereads-unbound");
    let (slow, cursored) = (Arc::new(Slow::default()), Arc::new(Cursored::default()));
    let edges = || BTreeMap::from([
        ("slow".to_string(), slow.clone() as Arc<dyn EdgeHandler>),
        ("cursored".to_string(), cursored.clone() as Arc<dyn EdgeHandler>),
    ]);
    let make = || -> Arc<Make<Script>> {
        Arc::new(|| (Script, held(BTreeMap::from([("reads-then-asks".to_string(), reads_then_asks as ScriptFn)]))))
    };
    let shell = Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), Script.caps(), 1, make(), edges());
    let cog = shell.admit(spec("reads-then-asks", vec![cursored_install(), slow_install()])).await.expect("admitted");
    issued(&slow).await;
    let cog_id = shell.cog_id(cog).await.expect("held");
    shell.stop().await;
    from_the_journal_alone(&path);

    // The host opens the cog with no edge mounted, and mounts them after.
    let shell = Shell::start(Arc::new(reopened(&path).await), Script.caps(), 1, make(), BTreeMap::new());
    let cog = shell.open(cog_id, Budget::default()).await.expect("opened");
    shell.mount("slow", slow.clone());
    shell.mount("cursored", cursored.clone());
    slow.release();
    let ended = tokio::time::timeout(Duration::from_secs(10), shell.ended(cog)).await;
    shell.stop().await;
    assert_eq!(ended, Ok(Some(Ended::Value(Datum::List(vec![
        Datum::Text(READ_AT_THE_CUT.into()), Datum::Text("the model's answer".into()),
    ])))), "the read waited for its edge and is heard as it was given");
    assert_eq!(*cursored.read_again.lock().expect("held"), [Datum::Integer(7u64.into())], "read again once, once mounted");
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_read_by_reference_whose_edge_is_never_mounted_stops_its_cog_once_the_wait_runs_out() {
    let path = scratch("rereads-never-mounted");
    let (slow, cursored) = (Arc::new(Slow::default()), Arc::new(Cursored::default()));
    let edges = BTreeMap::from([
        ("slow".to_string(), slow.clone() as Arc<dyn EdgeHandler>),
        ("cursored".to_string(), cursored.clone() as Arc<dyn EdgeHandler>),
    ]);
    let make = || -> Arc<Make<Script>> {
        Arc::new(|| (Script, held(BTreeMap::from([("reads-then-asks".to_string(), reads_then_asks as ScriptFn)]))))
    };
    let shell = Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), Script.caps(), 1, make(), edges);
    let cog = shell.admit(spec("reads-then-asks", vec![cursored_install(), slow_install()])).await.expect("admitted");
    issued(&slow).await;
    let cog_id = shell.cog_id(cog).await.expect("held");
    shell.stop().await;
    from_the_journal_alone(&path);

    let shell = Shell::start(Arc::new(reopened(&path).await), Script.caps(), 1, make(), BTreeMap::new());
    shell.bound_unmounted_waits(Duration::from_millis(100));
    let cog = shell.open(cog_id, Budget::default()).await.expect("opened");
    let ended = tokio::time::timeout(Duration::from_secs(10), shell.ended(cog)).await;
    shell.stop().await;
    // The first shell's call still waits on the slow edge; let it go.
    slow.release();
    assert_eq!(ended, Ok(None), "the cog stopped once its read again found no edge, rather than waiting");
    assert!(cursored.read_again.lock().expect("held").is_empty(), "nothing was read again");
}

/// Read by reference, then serve every request the read.
fn reads_then_serves(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Call { interface: "Cursored", op: "read", arg: Datum::Null },
        at if at % 2 == 1 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Integer(((at / 2) as u64).into()) },
        at => ScriptStep::Call { interface: "Serve", op: "reply", arg: Datum::Map([
            ("to".to_string(), field(&heard[at - 1], "from")), ("value".to_string(), heard[0].clone()),
        ].into()) },
    }
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_cog_whose_read_reads_otherwise_again_stops_and_every_caller_is_told_why_at_once() {
    let path = scratch("rereads-moved");
    let cursored = Arc::new(Cursored::default());
    let make = || -> Arc<Make<Script>> {
        Arc::new(|| (Script, held(BTreeMap::from([("reads-then-serves".to_string(), reads_then_serves as ScriptFn)]))))
    };
    let installs = vec![cursored_install(), MachineHandler::Serve.install("Serve")];
    let shell = Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), Script.caps(), 1, make(),
        BTreeMap::from([("cursored".to_string(), cursored.clone() as Arc<dyn EdgeHandler>)]));
    let cog = shell.admit(spec("reads-then-serves", installs)).await.expect("admitted");
    let cog_id = shell.cog_id(cog).await.expect("held");
    let served = shell.input(&cog_id, "q0", Datum::Null, InputClass::Read, Duration::from_secs(10)).await;
    assert_eq!(served, Ok(Datum::Text(READ_AT_THE_CUT.into())), "the read is served");
    shell.stop().await;
    from_the_journal_alone(&path);

    // Opened with its edge not yet mounted, the cog's read waits to be read
    // again while a caller gives it an input; the edge then reads otherwise.
    *cursored.moved.lock().expect("held") = true;
    let shell = Shell::start(Arc::new(reopened(&path).await), Script.caps(), 1, make(), BTreeMap::new());
    let cog = shell.open(cog_id.clone(), Budget::default()).await.expect("opened");
    let deadline = Duration::from_secs(60);
    let began = std::time::Instant::now();
    let mut waiting = Box::pin(shell.input(&cog_id, "q1", Datum::Null, InputClass::Read, deadline));
    tokio::select! {
        biased;
        told = &mut waiting => panic!("answered before the edge was mounted: {told:?}"),
        () = tokio::task::yield_now() => {}
    }
    shell.mount("cursored", cursored.clone());
    let waited = waiting.await;
    let later = shell.input(&cog_id, "q2", Datum::Null, InputClass::Read, deadline).await;
    let told_within = began.elapsed();
    let ended = tokio::time::timeout(Duration::from_secs(10), shell.ended(cog)).await;
    shell.stop().await;
    assert_eq!(ended, Ok(None), "the cog stopped without ending");
    assert!(told_within < Duration::from_secs(10), "both callers were told long before their deadline: {told_within:?}");
    for told in [&waited, &later] {
        let Err(NoOutcome::CogStopped(why)) = told else { panic!("told it stopped: {told:?}") };
        for named in ["from cursored", "by its reference Integer", "is not the answer it was: it reads b3:", ", where b3:"] {
            assert!(why.contains(named), "the stop names {named:?}: {why}");
        }
    }
    assert_eq!(*cursored.read_again.lock().expect("held"), [Datum::Integer(7u64.into())], "read again once, at its cut");
}
```


## The gate

The tests run the machine's script programs against a real file journal.
A cog that counts twice and reads a clock ends with its sum, and the file
holds its eight rows, read back through their bytes. The counter notes,
for each count, whether the store had made its `eff` row durable when the
count left: both had. A program that panics ends `Faulted` with the
panic's words, and the same worker runs the next cog to its end. A shell
stopped while a cog works, as a process dies, leaves the file; a new
shell over it resumes the cog to the same end, each count performed once.
A shell stopped with its cogs' durability waits still in flight has let
go of the journal by the time its stop returns: a writer opens it at
once, with no wait for the lock, every one of twenty times. A shared
shell stopped while a host still holds it lets go just the same: a
shared shell starts over the same directory at once, before the host
lets go, every one of twenty times.

<a name="chunk-nt-imports"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#nt-imports`</sub>

```rust {#nt-imports}
//! The machine on the native shell, against a real file journal.
use std::collections::{BTreeMap, BTreeSet};
use std::path::PathBuf;
use std::sync::{Arc, Condvar, Mutex};
use std::time::Duration;

use x0k_journal::Durability;
use x0k_runtime::adapter::Adapter;
use x0k_runtime::budget::Budget;
use x0k_runtime::ids::{EffectName, InterfacePin, OpName, Position, Tag};
use x0k_runtime::install::{HandlerRef, Install, MachineHandler};
use x0k_runtime::machine::CogSpec;
use x0k_runtime::row::{Body, Ended, AttemptResult, ResultBody, Row};
use x0k_runtime::sim::{clock_install, counter_install, Script, ScriptFn, ScriptStep};
use x0k_runtime::tape::{Scripted, Tape, TapeReport};
use x0k_edge_abi::library::{DispatchLibrary, LinkedLibrary};
use x0k_runtime_contract::{
    Binding, Canceller, Datum, Declaration, Dispatcher, EdgeFailure, Effect, EffectCeiling, EffectResult, Failure, Grant,
    OperationId, Probed, Reference,
};
use x0k_runtime_native::store::machine_row;
use x0k_runtime_native::{
    held, Checkpoints, DispatcherEdge, EdgeHandler, Find, Finder, LibraryEdge, MachineJournal, Make, Seeds, SharedShell, Shell,
    TapeEdge,
};
```

<a name="chunk-nt-edges"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#nt-edges`</sub>

```rust {#nt-edges}
/// A counter whose every perform notes whether its `eff` row was durable
/// when it left, as the real store said.
struct Counter {
    store: Mutex<Option<Arc<MachineJournal>>>,
    count: Mutex<u64>,
    performed: Mutex<BTreeMap<EffectName, u64>>,
    durable_when_sent: Mutex<Vec<bool>>,
}

impl EdgeHandler for Counter {
    fn perform(&self, effect: &EffectName, attempt: Position, _: &Tag, arg: &Datum) -> AttemptResult {
        let Datum::Integer(by) = arg else { return AttemptResult::Returned(Datum::Null) };
        let durable = self.store.lock().expect("held").as_ref()
            .is_some_and(|store| store.durable(&effect.cog_id).is_some_and(|durable| durable >= attempt));
        self.durable_when_sent.lock().expect("held").push(durable);
        let mut count = self.count.lock().expect("held");
        *count += by.to_u64().unwrap_or(0);
        self.performed.lock().expect("held").insert(effect.clone(), *count);
        AttemptResult::Returned(Datum::Integer((*count).into()))
    }

    fn probe(&self, effect: &EffectName, _: Position, _: &Tag, _: &Datum) -> Probed {
        match self.performed.lock().expect("held").get(effect) {
            Some(count) => Probed::Happened(EffectResult::of(Datum::Integer((*count).into()))),
            None => Probed::NotHappened("the counter holds no such effect".into()),
        }
    }
}

/// A clock reading seven.
struct Clock;

impl EdgeHandler for Clock {
    fn perform(&self, _: &EffectName, _: Position, _: &Tag, _: &Datum) -> AttemptResult {
        AttemptResult::Returned(Datum::Integer(7u64.into()))
    }
}
```

<a name="chunk-nt-fixtures"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#nt-fixtures`</sub>

```rust {#nt-fixtures}
fn int(n: u64) -> Datum {
    Datum::Integer(n.into())
}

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

/// Receives one message on the inbox and ends with it.
fn receives(heard: &[Datum]) -> ScriptStep {
    match heard.first() {
        None => ScriptStep::Call { interface: "Inbox", op: "receive", arg: Datum::Null },
        Some(message) => ScriptStep::Finish(message.clone()),
    }
}

fn panics(_: &[Datum]) -> ScriptStep {
    panic!("the program fell over")
}

/// Reads the clock `N` times and ends with `N`.
fn reads_then_ends<const N: usize>(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        read if read < N => ScriptStep::Call { interface: "Clock", op: "now", arg: Datum::Null },
        _ => ScriptStep::Finish(int(N as u64)),
    }
}

fn ticket_of(heard: &Datum) -> u32 {
    match heard {
        Datum::Integer(ticket) => ticket.to_u64().and_then(|ticket| u32::try_from(ticket).ok()).unwrap_or(u32::MAX),
        _ => u32::MAX,
    }
}

/// Issues `interface.op`, withdraws it at once, then waits for a message
/// on the inbox and ends with it.
fn withdraws_then_receives(heard: &[Datum], interface: &'static str, op: &'static str) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Issue { interface, op, arg: Datum::Null },
        1 => ScriptStep::Withdraw(ticket_of(&heard[0])),
        2 => ScriptStep::Call { interface: "Inbox", op: "receive", arg: Datum::Null },
        _ => ScriptStep::Finish(heard[2].clone()),
    }
}

fn withdraws_a_slow_ask(heard: &[Datum]) -> ScriptStep {
    withdraws_then_receives(heard, "Slow", "hold")
}

fn withdraws_a_receive(heard: &[Datum]) -> ScriptStep {
    withdraws_then_receives(heard, "Inbox", "receive")
}

fn withdraws_a_held_post(heard: &[Datum]) -> ScriptStep {
    withdraws_then_receives(heard, "Post", "hold")
}

/// Posts once and ends with what the post answered.
fn posts(heard: &[Datum]) -> ScriptStep {
    match heard.first() {
        None => ScriptStep::Call { interface: "Post", op: "send", arg: Datum::Text("hello".into()) },
        Some(answer) => ScriptStep::Finish(answer.clone()),
    }
}

/// Sends `seen` on its egress once and ends naming it sent.
fn sends_out(heard: &[Datum]) -> ScriptStep {
    match heard.first() {
        None => ScriptStep::Call { interface: "Out", op: "send", arg: Datum::Text("seen".into()) },
        Some(_) => ScriptStep::Finish(Datum::Text("sent".into())),
    }
}

fn scripts() -> Arc<Make<Script>> {
    Arc::new(|| {
        let programs: BTreeMap<String, ScriptFn> = [
            ("counts-twice".to_string(), counts_twice as ScriptFn),
            ("panics".to_string(), panics as ScriptFn),
            ("reads-40".to_string(), reads_then_ends::<40> as ScriptFn),
            ("reads-520".to_string(), reads_then_ends::<520> as ScriptFn),
            ("withdraws-a-slow-ask".to_string(), withdraws_a_slow_ask as ScriptFn),
            ("withdraws-a-receive".to_string(), withdraws_a_receive as ScriptFn),
            ("withdraws-a-held-post".to_string(), withdraws_a_held_post as ScriptFn),
            ("posts".to_string(), posts as ScriptFn),
            ("sends-out".to_string(), sends_out as ScriptFn),
            ("loads".to_string(), loads as ScriptFn),
            ("receives".to_string(), receives as ScriptFn),
        ].into();
        (Script, held(programs))
    })
}

fn spec(program: &str) -> CogSpec {
    CogSpec {
        adapter: "script", program: program.into(), interpreter: Datum::Null, input: Datum::Null,
        installs: vec![counter_install(true), clock_install()], budget: Budget::default(), nonce: "alice-1".into(),
        contained: false, rests_on_input: false,
    }
}

/// A fresh journal path under the system's scratch directory.
fn scratch(name: &str) -> PathBuf {
    let dir = std::env::temp_dir().join(format!("x0k-runtime-native-{name}-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    dir.join("journal.x0kj")
}

/// The journal at `path`, opened as its one writer once a stopped shell has
/// let go of it: the wait is on the journal's lock, and a shell that still
/// holds it a minute on is named.
async fn reopened(path: &PathBuf) -> MachineJournal {
    let bound = std::time::Duration::from_secs(60);
    let held = path.clone();
    let let_go = tokio::task::spawn_blocking(move || MachineJournal::let_go_within(&held, bound))
        .await.expect("the wait on the journal's lock ran").expect("the journal's lock is read");
    assert!(let_go, "the stopped shell still holds {path:?} after {bound:?}");
    MachineJournal::open_as(path).expect("the journal opens")
}

fn edges(counter: &Arc<Counter>) -> BTreeMap<String, Arc<dyn EdgeHandler>> {
    BTreeMap::from([
        ("counter".to_string(), counter.clone() as Arc<dyn EdgeHandler>),
        ("clock".to_string(), Arc::new(Clock) as Arc<dyn EdgeHandler>),
    ])
}

fn counter() -> Arc<Counter> {
    Arc::new(Counter {
        store: Mutex::new(None), count: Mutex::new(0), performed: Mutex::new(BTreeMap::new()),
        durable_when_sent: Mutex::new(Vec::new()),
    })
}
```

<a name="chunk-nt-runs"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#nt-runs`</sub>

```rust {#nt-runs}
#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_cog_runs_on_the_native_shell_against_a_file_journal() {
    let path = scratch("runs");
    let store = Arc::new(MachineJournal::open_as(&path).expect("a journal"));
    let counter = counter();
    let shell = Shell::start(store, Script.caps(), 2, scripts(), edges(&counter));
    let cog = shell.admit(spec("counts-twice")).await.expect("admitted");
    assert_eq!(shell.ended(cog).await, Some(Ended::Value(int(3))));
    shell.stop().await;
    let rows: Vec<_> = MachineJournal::read_existing_as(&path).expect("the journal reads").into_iter()
        .map(|recorded| machine_row(recorded).expect("a machine row").row.body.kind()).collect();
    assert_eq!(rows, ["admit", "eff", "eff_result", "eff", "eff_result", "eff", "eff_result", "terminal"]);
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_program_is_found_by_its_name_when_a_cog_names_it_and_kept_for_the_next() {
    let path = scratch("found");
    let asked = Arc::new(Mutex::new(Vec::<String>::new()));
    let make: Arc<Make<Script>> = {
        let asked = asked.clone();
        Arc::new(move || {
            let asked = asked.clone();
            let find: Find<ScriptFn> = Box::new(move |name| {
                asked.lock().expect("held").push(name.to_string());
                match name {
                    "reads-3" => Some(reads_then_ends::<3> as ScriptFn),
                    "reads-5" => Some(reads_then_ends::<5> as ScriptFn),
                    _ => None,
                }
            });
            (Script, find)
        })
    };
    let store = Arc::new(MachineJournal::open_as(&path).expect("a journal"));
    let shell = Shell::start(store, Script.caps(), 1, make, edges(&counter()));
    let named = |program: &str, nonce: &str| CogSpec { nonce: nonce.into(), ..spec(program) };
    for (program, nonce, ends) in [("reads-3", "a", 3), ("reads-3", "b", 3), ("reads-5", "c", 5)] {
        let cog = shell.admit(named(program, nonce)).await.expect("admitted");
        assert_eq!(shell.ended(cog).await, Some(Ended::Value(int(ends))), "{program}");
    }
    assert_eq!(*asked.lock().expect("held"), ["reads-3", "reads-5"], "a name is asked for once");
    for nonce in ["d", "e"] {
        let cog = shell.admit(named("reads-7", nonce)).await.expect("a slot");
        assert_eq!(shell.ended(cog).await, None, "a cog whose program nothing answers is never admitted");
    }
    assert_eq!(asked.lock().expect("held")[2..], ["reads-7", "reads-7"], "a name nothing answered is asked for again");
    shell.stop().await;
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_world_changing_effect_leaves_only_once_its_row_is_durable_in_the_file() {
    let path = scratch("durable");
    let counter = counter();
    let store = Arc::new(MachineJournal::open_as(&path).expect("a journal"));
    *counter.store.lock().expect("held") = Some(store.clone());
    let shell = Shell::start(store, Script.caps(), 1, scripts(), edges(&counter));
    let cog = shell.admit(spec("counts-twice")).await.expect("admitted");
    assert_eq!(shell.ended(cog).await, Some(Ended::Value(int(3))));
    shell.stop().await;
    assert_eq!(*counter.durable_when_sent.lock().expect("held"), [true, true], "each count left after its row was durable");
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_panicking_program_ends_faulted_and_the_worker_goes_on() {
    let path = scratch("panics");
    let counter = counter();
    let shell = Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), Script.caps(), 1, scripts(), edges(&counter));
    let fell = shell.admit(CogSpec { nonce: "bob".into(), ..spec("panics") }).await.expect("admitted");
    let Some(Ended::Faulted(why)) = shell.ended(fell).await else { panic!("not faulted") };
    assert!(why.contains("the program fell over"), "{why}");
    let counts = shell.admit(spec("counts-twice")).await.expect("admitted");
    assert_eq!(shell.ended(counts).await, Some(Ended::Value(int(3))), "the same worker runs the next cog");
    shell.stop().await;
}

/// A witness of a channel's sends that panics: the send still reaches the
/// channel's listener, the cog that sent it ends, and the machine runs the
/// next cog.
#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_witness_that_panics_leaves_the_send_and_the_machine_going() {
    let path = scratch("witness-panics");
    let counter = counter();
    let shell = Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), Script.caps(), 1, scripts(), edges(&counter));
    shell.witness_sends("out", Arc::new(|_: &str, _: &EffectName, _: &Datum| -> Option<x0k_runtime_native::WitnessRead> {
        panic!("a witness that falls over")
    }));
    let mut heard = shell.egress("out");
    let installs = vec![MachineHandler::Egress { channel: "out".into() }.install("Out")];
    let sends = shell.admit(CogSpec { nonce: "carol".into(), installs, ..spec("sends-out") }).await.expect("admitted");
    let ended = tokio::time::timeout(Duration::from_secs(30), shell.ended(sends)).await;
    assert!(matches!(ended, Ok(Some(Ended::Value(Datum::Text(ref sent)))) if sent == "sent"), "the cog that sent ends: {ended:?}");
    assert!(matches!(heard.try_recv(), Ok((_, Datum::Text(seen))) if seen == "seen"), "the listener hears the send");
    let counts = shell.admit(spec("counts-twice")).await.expect("admitted");
    let ended = tokio::time::timeout(Duration::from_secs(30), shell.ended(counts)).await;
    assert_eq!(ended.ok().flatten(), Some(Ended::Value(int(3))), "the machine runs the next cog");
    shell.stop().await;
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_stopped_shell_resumes_from_the_file_and_counts_nothing_twice() {
    let path = scratch("resumes");
    let counter = counter();
    let shell = Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), Script.caps(), 2, scripts(), edges(&counter));
    let cog = shell.admit(spec("counts-twice")).await.expect("admitted");
    while *counter.count.lock().expect("held") == 0 {
        tokio::task::yield_now().await;
    }
    shell.stop().await;
    let cog_id = MachineJournal::read_existing_as(&path).expect("reads").first().expect("the admit row").execution.clone();
    let shell = Shell::start(Arc::new(reopened(&path).await), Script.caps(), 2, scripts(), edges(&counter));
    let again = shell.open(cog_id, Budget::default()).await.expect("opened");
    assert_eq!(shell.ended(again).await, Some(Ended::Value(int(3))), "{cog:?}");
    shell.stop().await;
    assert_eq!(counter.performed.lock().expect("held").len(), 2, "each count performed once");
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_stopped_shell_has_let_go_of_its_journal_when_its_stop_returns() {
    for round in 0..20 {
        let path = scratch(&format!("lets-go-{round}"));
        let shell = Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), Script.caps(), 2, scripts(),
            edges(&counter()));
        for nonce in 0..8 {
            shell.admit(CogSpec { nonce: format!("lets-go-{nonce}"), ..spec("counts-twice") }).await.expect("admitted");
        }
        shell.stop().await;
        let opened = MachineJournal::open_as(&path);
        assert!(opened.is_ok(), "round {round}: the stopped shell still held its journal: {:?}", opened.err());
    }
}

#[test]
fn a_shared_shell_stopped_while_a_host_still_holds_it_has_let_go_of_its_journal_when_its_stop_returns() {
    let finder: Finder<ScriptFn> = Arc::new(|| held(BTreeMap::from([("counts-twice".to_string(), counts_twice as ScriptFn)])));
    for round in 0..20 {
        let path = scratch(&format!("shared-lets-go-{round}"));
        let dir = path.parent().expect("the journal's directory");
        let shared = SharedShell::start(dir, || Script, vec![finder.clone()], edges(&counter())).expect("the shell starts");
        let (standing, admitting) = (shared.shell(), shared.shell());
        shared.wait(async move {
            for nonce in 0..8 {
                admitting.admit(CogSpec { nonce: format!("lets-go-{nonce}"), ..spec("counts-twice") }).await.expect("admitted");
            }
        }).expect("the shell answers");
        shared.stop();
        let again = SharedShell::start(dir, || Script, vec![finder.clone()], edges(&counter()));
        drop(standing);
        match again {
            Ok(again) => again.stop(),
            Err(held) => panic!("round {round}: a shell a host still stood on held its journal past its stop: {held}"),
        }
    }
}
```

PLAN instances, which cannot leave their thread, run on three workers:
four hand-written laws counting by one to four end, and the counter holds
ten.

<a name="chunk-nt-plan"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#nt-plan`</sub>

```rust {#nt-plan}
/// A hand-written PLAN law of one argument that counts by it and ends
/// with the count: `0 0 x k`, where `k` ends with the answer, `1 answer`.
#[cfg(feature = "plan")]
fn counts_once() -> x0k_plan::value::V {
    use num_bigint::BigUint;
    use x0k_plan::value::{app, law, nat_u};
    let quoted = |value| app(nat_u(0), value);
    let applied = |f, x| app(app(nat_u(0), f), x);
    let k = law(BigUint::from(1u32), nat_u(0), applied(quoted(nat_u(1)), nat_u(1)));
    let effect = applied(applied(applied(quoted(nat_u(0)), quoted(nat_u(0))), nat_u(1)), quoted(k));
    law(BigUint::from(1u32), nat_u(0), effect)
}

#[cfg(feature = "plan")]
#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn plan_instances_stay_on_the_worker_threads_that_made_them() {
    use x0k_runtime_plan::{PlanAdapter, PlanProgram};
    let path = scratch("plan");
    let counter = counter();
    let make: Arc<Make<PlanAdapter>> = Arc::new(|| {
        let next = Tag { interface: counter_install(true).interface, op: OpName("next".into()) };
        let programs = BTreeMap::from([("law:counts-once".to_string(),
            PlanProgram::from_value(counts_once(), BTreeMap::from([(0, next)])))]);
        (PlanAdapter, held(programs))
    });
    let shell = Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), PlanAdapter.caps(), 3, make,
        edges(&counter));
    let mut cogs = Vec::new();
    for by in 1..=4u64 {
        let spec = CogSpec { adapter: "plan", program: "law:counts-once".into(), input: int(by), nonce: format!("n{by}"),
            ..spec("law:counts-once") };
        cogs.push(shell.admit(spec).await.expect("admitted"));
    }
    for cog in cogs {
        assert!(matches!(shell.ended(cog).await, Some(Ended::Value(Datum::Integer(_)))));
    }
    shell.stop().await;
    assert_eq!(*counter.count.lock().expect("held"), 10, "four counts, by one to four");
}
```

A checkpoint kept beside the journal bounds what a resume folds (the cost
law). Two cogs read the clock 40 and 520 times, eighty-two and a thousand
and forty-two rows, and end; each is resumed by a new shell over its file.
Both resumes read the same nineteen rows, the ones since the newest
checkpoint, whatever the history behind it. With the checkpoints deleted,
each resume reads every row and ends the same.

<a name="chunk-nt-views"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#nt-views`</sub>

```rust {#nt-views}
/// The journal at `path` reopened under a new shell, the cog resumed by
/// `cog_id` to its end: how it ended, and how many rows the resume read.
async fn resumed(path: &PathBuf, cog_id: &x0k_journal::CogId, counter: &Arc<Counter>) -> (Option<Ended>, u64) {
    let shell = Shell::start(Arc::new(reopened(path).await), Script.caps(), 1, scripts(), edges(counter));
    let cog = shell.open(cog_id.clone(), Budget::default()).await.expect("opened");
    let ended = shell.ended(cog).await;
    let read = shell.rows_read(cog_id).await;
    shell.stop().await;
    (ended, read)
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_resume_folds_only_the_rows_since_the_newest_checkpoint_kept_beside_the_journal() {
    let mut resumes = Vec::new();
    for (program, reads) in [("reads-40", 40u64), ("reads-520", 520)] {
        let path = scratch(program);
        let counter = counter();
        let shell = Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), Script.caps(), 1, scripts(),
            edges(&counter));
        let cog = shell.admit(CogSpec { nonce: program.into(), ..spec(program) }).await.expect("admitted");
        assert_eq!(shell.ended(cog).await, Some(Ended::Value(int(reads))));
        shell.stop().await;
        let history = MachineJournal::read_existing_as(&path).expect("reads");
        let cog_id = history[0].execution.clone();
        let checkpoints = Checkpoints::beside(&path);
        assert!(checkpoints.newest(&cog_id).is_some(), "a checkpoint was kept beside the journal");

        let (ended, from_checkpoint) = resumed(&path, &cog_id, &counter).await;
        assert_eq!(ended, Some(Ended::Value(int(reads))));
        std::fs::remove_dir_all(checkpoints.dir()).expect("the checkpoints are deleted");
        let (ended, replayed) = resumed(&path, &cog_id, &counter).await;
        assert_eq!(ended, Some(Ended::Value(int(reads))), "deleting the checkpoints changes how the cog ends in nothing");
        assert_eq!(replayed, history.len() as u64, "with no checkpoint a resume reads every row");
        resumes.push((history.len() as u64, from_checkpoint));
    }
    let [(short, short_read), (long, long_read)] = resumes[..] else { unreachable!("two histories") };
    assert_eq!((short, long), (82, 1042));
    assert_eq!(short_read, long_read, "a resume reads the rows since the newest checkpoint, whatever lies before it");
    assert!(long_read * 4 < short, "and those are few: {long_read} of {long}");
}

#[test]
fn a_cog_keeps_one_checkpoint_on_disk_however_often_it_is_checkpointed() {
    let path = scratch("one-checkpoint");
    let checkpoints = Checkpoints::beside(&path);
    let (cog, other) = (x0k_journal::CogId::new("b3:one-checkpoint"), x0k_journal::CogId::new("b3:another"));
    let made = |at: u64| x0k_runtime::checkpoint::Checkpoint {
        at, head: format!("b3:{at}"), instance: vec![7; 4096], fold: Datum::Integer(at.into()),
    };
    for at in 1..=200 {
        checkpoints.keep(&cog, &made(at)).expect("kept");
    }
    checkpoints.keep(&other, &made(1)).expect("kept");
    // A crash between the write and the rename leaves a staged file; the next keep replaces it.
    let staged = checkpoints.dir().join(format!("{}.staged", blake3::hash(cog.as_str().as_bytes()).to_hex()));
    std::fs::write(&staged, b"torn").expect("a torn staged file");
    checkpoints.keep(&cog, &made(201)).expect("kept");
    let held: Vec<_> = std::fs::read_dir(checkpoints.dir()).expect("listed").map(|entry| entry.expect("an entry").path()).collect();
    assert_eq!(held.len(), 2, "one checkpoint per cog, the staged file replaced: {held:?}");
    assert_eq!(checkpoints.newest(&cog).map(|kept| kept.at), Some(201), "the newest is the one kept");
    assert_eq!(checkpoints.newest(&other).map(|kept| kept.at), Some(1));
}
```

A withdrawn attempt is cancelled where it can be. An edge that holds each
attempt until it is cancelled answers that nothing reached the world; the
machine records that answer against the withdrawn attempt, and the
program, which never waits on it, goes on to its end. A withdrawn receive
stops listening, so the message delivered next reaches the receive that
does wait: without the cancel, the withdrawn one took it and the cog
waited forever.

<a name="chunk-nt-cancel"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#nt-cancel`</sub>

```rust {#nt-cancel}
/// An edge that holds each attempt until it is cancelled, then answers
/// that nothing reached the world.
#[derive(Default)]
struct Slow {
    cancelled: Mutex<BTreeSet<Position>>,
    changed: Condvar,
    answered: Mutex<Vec<Position>>,
}

impl EdgeHandler for Slow {
    fn perform(&self, _: &EffectName, attempt: Position, _: &Tag, _: &Datum) -> AttemptResult {
        let held = self.cancelled.lock().expect("held");
        let (held, _) = self.changed.wait_timeout_while(held, Duration::from_secs(5), |cancelled| !cancelled.contains(&attempt))
            .expect("held");
        let outcome = match held.contains(&attempt) {
            true => AttemptResult::Failed(EdgeFailure::NotPerformed("cancelled before it reached the world".into())),
            false => AttemptResult::Returned(Datum::Null),
        };
        drop(held);
        self.answered.lock().expect("held").push(attempt);
        outcome
    }

    fn cancel(&self, _: &EffectName, attempt: Position, _: &Tag) {
        self.cancelled.lock().expect("held").insert(attempt);
        self.changed.notify_all();
    }
}

fn slow_install() -> Install {
    let declared = Declaration::read();
    Install {
        interface: InterfacePin("pin:slow".into()),
        name: "Slow".into(),
        ops: [(OpName("hold".into()), declared)].into_iter().collect(),
        handler: HandlerRef::Edge(Binding { artifact: "slow".into(), interface: "pin:slow".into(), admission: "sim".into() }),
        scopes: Default::default(),
        shapes: Default::default(),
    }
}

fn inbox_install() -> Install {
    MachineHandler::Ingress { channel: "go".into() }.install("Inbox")
}

/// The machine rows the journal at `path` holds once one satisfies `holds`,
/// read again as the shell writes them.
async fn once(path: &PathBuf, holds: impl Fn(&Row) -> bool) -> Vec<Row> {
    loop {
        let rows: Vec<Row> = MachineJournal::read_existing_as(path).unwrap_or_default().into_iter()
            .filter_map(|recorded| machine_row(recorded).ok()).map(|recorded| recorded.row).collect();
        if rows.iter().any(&holds) {
            return rows;
        }
        tokio::task::yield_now().await;
    }
}

/// Whether `row` is the answer to the attempt at `attempt`.
fn answers(row: &Row, attempt: Position) -> Option<&ResultBody> {
    match &row.body {
        Body::EffResult(result) if result.answers == attempt => Some(result),
        _ => None,
    }
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_withdrawn_attempt_is_cancelled_through_its_edge_and_its_answer_recorded_unheard() {
    let path = scratch("cancel-edge");
    let slow = Arc::new(Slow::default());
    let mut edges = edges(&counter());
    edges.insert("slow".into(), slow.clone() as Arc<dyn EdgeHandler>);
    let shell = Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), Script.caps(), 1, scripts(), edges);
    let spec = CogSpec { installs: vec![slow_install(), inbox_install()], nonce: "carol".into(), ..spec("withdraws-a-slow-ask") };
    let cog = shell.admit(spec).await.expect("admitted");
    let rows = once(&path, |row| answers(row, 1).is_some()).await;
    let late = rows.iter().find_map(|row| answers(row, 1)).expect("the slow attempt's answer");
    assert!(matches!(late.outcome, AttemptResult::Failed(EdgeFailure::NotPerformed(_))), "{late:?}");
    let withdrew = rows.iter().find_map(|row| answers(row, 2)).expect("the withdrawal's answer");
    assert_eq!(withdrew.outcome, AttemptResult::Returned(Datum::Map([("withdrawn".to_string(), Datum::Text("cancel-sent".into()))].into())));
    shell.deliver("go", "m1", Datum::Text("on".into()));
    assert_eq!(shell.ended(cog).await, Some(Ended::Value(Datum::Text("on".into()))), "the program never heard the slow answer");
    shell.stop().await;
    assert_eq!(*slow.answered.lock().expect("held"), [1], "the edge answered the withdrawn attempt once, cancelled");
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_withdrawn_receive_stops_listening_so_the_next_message_reaches_the_receive_that_waits() {
    let path = scratch("cancel-receive");
    let shell = Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), Script.caps(), 1, scripts(),
        edges(&counter()));
    let spec = CogSpec { installs: vec![inbox_install()], nonce: "dan".into(), ..spec("withdraws-a-receive") };
    let cog = shell.admit(spec).await.expect("admitted");
    once(&path, |row| answers(row, 2).is_some()).await;
    shell.deliver("go", "m1", Datum::Text("hello".into()));
    let ended = tokio::time::timeout(Duration::from_secs(5), shell.ended(cog)).await;
    assert_eq!(ended, Ok(Some(Ended::Value(Datum::Text("hello".into())))), "the waiting receive heard the message");
    shell.stop().await;
}
```

A dispatcher behind a `DispatcherEdge` is told the effect it performs:
the cog it is made for, the effect's first position and the attempt's.
With them the shell names the call whose turn issued it. A cog that
serves a call by posting once is given `c1`: the post host is told the
cog's id and the post's position, and the shell answers the arrival row
of `c1`, read back as the cog heard it.

<a name="chunk-nt-call-of"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#nt-call-of`</sub>

```rust {#nt-call-of}
/// A post host that answers 7 and keeps, for each request, the cog it was
/// made for, the effect and the attempt, as its `ForCog` says.
struct Asker {
    asked: Arc<Mutex<Vec<(String, u64, u64)>>>,
}

impl Dispatcher for Asker {
    fn declaration_of(&self, operation: &OperationId) -> Option<Declaration> {
        (*operation == send()).then(sends)
    }

    fn binding_of(&self, _: &OperationId) -> Option<Binding> {
        None
    }

    fn handle(&mut self, request: Effect<'_>, _: Option<&Binding>) -> Result<EffectResult, Failure> {
        if let Some(for_cog) = request.cog {
            self.asked.lock().expect("held").push((for_cog.cog.to_string(), for_cog.effect, for_cog.attempt));
        }
        Ok(EffectResult::of(int(7)))
    }
}

/// Serve one call by posting once, and reply what the post answered.
fn serves_a_post(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        1 => ScriptStep::Call { interface: "Post", op: "send", arg: int(1) },
        2 => {
            let from = match &heard[0] {
                Datum::Map(request) => request.get("from").cloned().unwrap_or(Datum::Null),
                _ => Datum::Null,
            };
            ScriptStep::Call { interface: "Serve", op: "reply", arg: Datum::Map(
                [("to".to_string(), from), ("value".to_string(), heard[1].clone())].into()) }
        }
        _ => ScriptStep::Finish(Datum::Null),
    }
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_dispatcher_is_told_the_effect_it_performs_and_the_shell_names_the_call_whose_turn_issued_it() {
    let path = scratch("call-of");
    let asked = Arc::new(Mutex::new(Vec::new()));
    let mut edges = edges(&counter());
    let asker = DispatcherEdge::new(Asker { asked: asked.clone() }, Grant::of(vec![send()], EffectCeiling::NonIdempotent));
    edges.insert("post".into(), Arc::new(asker) as Arc<dyn EdgeHandler>);
    let programs: BTreeMap<String, ScriptFn> = [("serves-a-post".to_string(), serves_a_post as ScriptFn)].into();
    let scripts: Arc<Make<Script>> = Arc::new(move || (Script, held(programs.clone())));
    let shell = Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), Script.caps(), 1, scripts, edges);
    let spec = CogSpec { installs: vec![MachineHandler::Serve.install("Serve"), post_install()], nonce: "frank".into(),
        ..spec("serves-a-post") };
    shell.admit(spec).await.expect("admitted");
    once(&path, |row| matches!(row.body, Body::Admit(_))).await;
    let cog_id = MachineJournal::read_existing_as(&path).expect("reads").first().expect("the admit row").execution.clone();
    let told = shell.input(&cog_id, "c1", int(0), x0k_runtime::machine::InputClass::Write, Duration::from_secs(5)).await;
    assert_eq!(told, Ok(int(7)), "c1 is told what the post answered");
    let asked = asked.lock().expect("held").clone();
    let [(cog, effect, attempt)] = asked.as_slice() else { panic!("one post, told its effect: {asked:?}") };
    assert_eq!((cog.as_str(), effect), (cog_id.as_str(), attempt), "the post host is told the cog and its first attempt");
    let (arrived, row) = shell.call_of(&cog_id, *effect).await.expect("the post was issued in c1's turn").expect("its arrival reads");
    assert!(arrived < *effect, "the arrival comes before the post: {arrived} {effect}");
    assert!(matches!(&row.body, Body::Input(x0k_runtime::row::InputBody::Arrival { id, .. }) if id == "c1"), "{row:?}");
    assert_eq!(shell.call_of(&cog_id, 0).await.map(|read| read.is_ok()), None, "the admit row is no call's");
    shell.stop().await;
}
```

### One edge, two forms

The log edge (`x0k:implementation/edges/log`) is checked in both of its
forms by one suite. A cog appends twice to a stream, reads it back, and
appends to a stream its grant does not reach, waiting on that last effect
alone; it ends with the receipts' sequences, the contents it read and the
kind of failure it heard. Installed in-process as a `DispatcherEdge`, and
as its library through `DispatchLibrary` and `LinkedLibrary` as a
`LibraryEdge`, the log edge ends the cog with the same value, and the
journal holds the same kinds of row in the same order. The log edge keeps
its streams in files, so the suite runs over a scratch directory: a rung-2
test.

Granted one stream, the cog's append to another is refused by the machine
and never reaches the edge: whatever install the launcher names, the
shell narrows it by the scopes of the grant the `DispatcherEdge` holds,
and the journal records the machine's `outside-argument-scope` refusal.
The library form is refused the same way: the library states its
grant's scopes and places, the `LibraryEdge` states them as its own, and
the append is refused by the machine before the library is called. A
library that states nothing still loads, the machine bounds none of its
arguments, and the library's own admission refuses the append.

<a name="chunk-forms-test"></a><sub>[`tests/edge_forms.rs`](../../crates/x0k-runtime-native/tests/edge_forms.rs) · `#forms-test`</sub>

```rust {#forms-test file="tests/edge_forms.rs"}
//! One edge, installed in-process and as its linked edge-ABI library,
//! against one conformance suite.
#![cfg(feature = "x0k-checkout")]
use std::collections::BTreeMap;
use std::path::PathBuf;
use std::sync::{Arc, Mutex};

use serde_json::json;
use x0k_edge_abi::library::{DispatchLibrary, LinkedLibrary};
use x0k_edge_abi::RoleLibrary;
use x0k_log_edge::{MessageLog, Operation};
use x0k_runtime::adapter::Adapter;
use x0k_runtime::budget::Budget;
use x0k_runtime::ids::{EffectName, InterfacePin, Position, Tag};
use x0k_runtime::ids::OpName;
use x0k_runtime::install::{HandlerRef, Install};
use x0k_runtime::machine::CogSpec;
use x0k_runtime::row::{Body, Ended, AttemptResult, Refused};
use x0k_runtime::sim::{Script, ScriptFn, ScriptStep};
use x0k_runtime_contract::{ArgumentPlaces, ArgumentScopes, Binding, Datum, EffectCeiling, Grant, OperationId, RootHandle};
use x0k_runtime_native::store::machine_row;
use x0k_runtime_native::{held, DispatcherEdge, EdgeHandler, LibraryEdge, MachineJournal, Make, Shell};

fn append(stream: &str, content: &str) -> Datum {
    Datum::from_json(&json!({"stream": stream, "envelope": {"kind": "egress", "content": content,
        "source": {"channel_id": stream, "channel_kind": "agent_egress", "sender": "mara"}}}))
}

fn field<'d>(datum: &'d Datum, name: &str) -> &'d Datum {
    match datum {
        Datum::Map(fields) => fields.get(name).unwrap_or(&Datum::Null),
        _ => &Datum::Null,
    }
}

/// Appends twice, reads the stream back, and appends where its grant does
/// not reach; ends with the sequences, the contents, and the failure's kind.
fn speaks_on_the_log(heard: &[Datum]) -> ScriptStep {
    match heard.len() {
        0 => ScriptStep::Call { interface: "Log", op: "append", arg: append("drive-7", "one") },
        1 => ScriptStep::Call { interface: "Log", op: "append", arg: append("drive-7", "two") },
        2 => ScriptStep::Call { interface: "Log", op: "read", arg: Datum::from_json(&json!({"stream": "drive-7"})) },
        3 => ScriptStep::Issue { interface: "Log", op: "append", arg: append("mail", "three") },
        4 => ScriptStep::Wait(vec![match &heard[3] {
            Datum::Integer(ticket) => ticket.to_u64().and_then(|ticket| u32::try_from(ticket).ok()).unwrap_or(u32::MAX),
            _ => u32::MAX,
        }]),
        _ => {
            let contents = match field(&heard[2], "entries") {
                Datum::List(entries) => entries.iter().map(|entry| field(field(entry, "envelope"), "content").clone()).collect(),
                _ => Vec::new(),
            };
            let failure = match &heard[4] {
                Datum::List(heard) => match heard.get(1) {
                    Some(Datum::Text(failure)) if failure.starts_with("Refused(OutsideArgumentScope") => "refused by the machine",
                    Some(Datum::Text(failure)) if failure.starts_with("Edge(Refused(") => "refused",
                    Some(Datum::Text(_)) => "another failure",
                    _ => "an answer",
                },
                _ => "nothing",
            };
            ScriptStep::Finish(Datum::List(vec![
                field(&heard[0], "sequence").clone(),
                field(&heard[1], "sequence").clone(),
                Datum::List(contents),
                Datum::Text(failure.into()),
            ]))
        }
    }
}

fn scripts() -> Arc<Make<Script>> {
    Arc::new(|| {
        let programs: BTreeMap<String, ScriptFn> = [("speaks-on-the-log".to_string(), speaks_on_the_log as ScriptFn)].into();
        (Script, held(programs))
    })
}

fn log_install() -> Install {
    Install {
        interface: InterfacePin("log".into()),
        name: "Log".into(),
        ops: [Operation::Append, Operation::Read].into_iter()
            .map(|operation| (OpName(operation.op().into()), operation.declaration())).collect(),
        handler: HandlerRef::Edge(Binding { artifact: "log".into(), interface: "log".into(), admission: "sim".into() }),
        scopes: Default::default(),
        shapes: Default::default(),
    }
}

/// A fresh scratch directory for one form.
fn scratch(form: &str) -> PathBuf {
    let dir = std::env::temp_dir().join(format!("x0k-runtime-native-forms-{form}-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    std::fs::create_dir_all(&dir).expect("a scratch directory");
    dir
}

/// The log edge over streams under `root`, and the grant its cog holds:
/// every log operation, on the stream `drive-7` alone.
fn log_edge(root: &std::path::Path) -> (MessageLog, Grant) {
    let log = ["drive-7", "mail"].into_iter().fold(MessageLog::new("mara"), |log, stream| {
        log.mount(stream, &RootHandle::mint(root.join(stream)).expect("a root"))
    });
    let grant = Grant::of(Vec::new(), EffectCeiling::IdempotentWrite)
        .with_commands(vec!["/service/log".into()])
        .with_argument_scopes("/service/log", "stream", vec!["drive-7".into()]);
    (log, grant)
}

/// The suite: the cog's end, and the kinds of its journal's rows.
async fn conformance(dir: &std::path::Path, edge: Arc<dyn EdgeHandler>) -> (Option<Ended>, Vec<&'static str>) {
    let path = dir.join("journal.x0kj");
    let edges = BTreeMap::from([("log".to_string(), edge)]);
    let shell = Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), Script.caps(), 1, scripts(), edges);
    let spec = CogSpec {
        adapter: "script", program: "speaks-on-the-log".into(), interpreter: Datum::Null, input: Datum::Null,
        installs: vec![log_install()], budget: Budget::default(), nonce: "mara-1".into(), contained: false, rests_on_input: false,
    };
    let cog = shell.admit(spec).await.expect("admitted");
    let ended = shell.ended(cog).await;
    shell.stop().await;
    let kinds = MachineJournal::read_existing_as(&path).expect("the journal reads").into_iter()
        .map(|recorded| machine_row(recorded).expect("a machine row").row.body.kind()).collect();
    (ended, kinds)
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn the_log_edge_conforms_in_process_and_as_its_linked_library() {
    let linked_dir = scratch("in-process");
    let (log, grant) = log_edge(&linked_dir.join("streams"));
    let in_process = conformance(&linked_dir, Arc::new(DispatcherEdge::new(log, grant))).await;

    let library_dir = scratch("library");
    let (log, grant) = log_edge(&library_dir.join("streams"));
    let library = LinkedLibrary::open(DispatchLibrary::new(log, grant), b"").expect("the library opens");
    let as_library = conformance(&library_dir, Arc::new(LibraryEdge::new(library))).await;

    let expected = Datum::List(vec![
        Datum::Integer(1u64.into()),
        Datum::Integer(2u64.into()),
        Datum::List(vec![Datum::Text("one".into()), Datum::Text("two".into())]),
        Datum::Text("refused by the machine".into()),
    ]);
    assert_eq!(in_process.0, Some(Ended::Value(expected)), "in-process");
    assert_eq!(as_library, in_process, "the library form answers as the in-process form does");
    assert_eq!(in_process.1.first(), Some(&"admit"));
    assert_eq!(in_process.1.last(), Some(&"terminal"));
}

/// An edge that keeps the stream of every attempt it is asked to perform,
/// and is otherwise `edge`.
struct Asked<E> {
    edge: E,
    streams: Mutex<Vec<Datum>>,
}

impl<E: EdgeHandler> EdgeHandler for Asked<E> {
    fn perform(&self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> AttemptResult {
        self.streams.lock().unwrap_or_else(|poisoned| poisoned.into_inner()).push(field(arg, "stream").clone());
        self.edge.perform(effect, attempt, tag, arg)
    }

    fn scopes(&self) -> ArgumentScopes {
        self.edge.scopes()
    }

    fn places(&self, operation: &OperationId) -> ArgumentPlaces {
        self.edge.places(operation)
    }

    fn shapes(&self, operation: &OperationId) -> x0k_runtime_contract::shape::DeclaredShapes {
        self.edge.shapes(operation)
    }
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_cog_granted_one_stream_is_refused_another_by_the_machine_before_the_edge() {
    let dir = scratch("granted");
    let (log, grant) = log_edge(&dir.join("streams"));
    let edge = Arc::new(Asked { edge: DispatcherEdge::new(log, grant), streams: Mutex::new(Vec::new()) });
    let (ended, _) = conformance(&dir, edge.clone()).await;
    assert!(matches!(ended, Some(Ended::Value(_))), "{ended:?}");
    let drive = Datum::Text("drive-7".into());
    assert_eq!(*edge.streams.lock().expect("the streams"), vec![drive.clone(), drive.clone(), drive],
        "the append to mail never reached the edge");
    assert_eq!(machine_refusals(&dir), vec![outside_the_grant()], "the machine refused the append outside the grant");
}

/// An edge that declares every append carries a `batch` count, and is
/// otherwise `edge`.
struct Declaring<E> {
    edge: E,
}

impl<E: EdgeHandler> EdgeHandler for Declaring<E> {
    fn perform(&self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> AttemptResult {
        self.edge.perform(effect, attempt, tag, arg)
    }

    fn scopes(&self) -> ArgumentScopes {
        self.edge.scopes()
    }

    fn places(&self, operation: &OperationId) -> ArgumentPlaces {
        self.edge.places(operation)
    }

    fn shapes(&self, operation: &OperationId) -> x0k_runtime_contract::shape::DeclaredShapes {
        let map = |fields: Vec<(&str, Datum)>| Datum::Map(fields.into_iter().map(|(key, value)| (key.to_string(), value)).collect());
        let kind = |kind: &str| map(vec![("kind", Datum::Text(kind.into()))]);
        let batched = map(vec![
            ("kind", Datum::Text("struct".into())),
            ("open", Datum::Bool(true)),
            ("fields", map(vec![("batch", map(vec![("shape", kind("int"))]))])),
        ]);
        x0k_runtime_contract::shape::DeclaredShapes { arg: (operation.op() == "append").then_some(batched), answer: None, derived_answer: None }
    }
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_shape_an_edge_declares_is_recorded_at_admission_and_held_by_the_machine_before_the_edge() {
    let dir = scratch("declared");
    let (log, grant) = log_edge(&dir.join("streams"));
    let edge = Arc::new(Asked { edge: Declaring { edge: DispatcherEdge::new(log, grant) }, streams: Mutex::new(Vec::new()) });
    conformance(&dir, edge.clone()).await;
    let rows: Vec<Body> = MachineJournal::read_existing_as(&dir.join("journal.x0kj")).expect("the journal reads")
        .into_iter().map(|recorded| machine_row(recorded).expect("a machine row").row.body).collect();
    let declared = rows.iter().find_map(|body| match body {
        Body::Admit(admit) => admit.installs.iter().find_map(|install| install.shapes.get(&OpName("append".into()))),
        _ => None,
    }).expect("the admit row shapes the append");
    assert!(declared.declared.arg.is_some() && declared.arg.is_none(),
        "the admit row records what the edge declares, beside the install and not as the program's shape");
    let unshaped: Vec<&str> = machine_refusals(&dir).iter().filter_map(|refused| match refused {
        Refused::Unshaped { op, fails } if op == "append" => Some(fails.as_str()),
        _ => None,
    }).map(|fails| if fails.contains("$.batch is required") { "batch" } else { "other" }).collect();
    assert!(!unshaped.is_empty() && unshaped.iter().all(|fails| *fails == "batch"), "{:?}", machine_refusals(&dir));
    assert!(edge.streams.lock().expect("the streams").is_empty(), "no append that misfits reached the edge");
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn an_install_that_claims_an_operation_is_less_cautious_than_its_edge_declares_is_refused_by_name() {
    let dir = scratch("underclaimed");
    let (log, grant) = log_edge(&dir.join("streams"));
    let edges = BTreeMap::from([("log".to_string(), Arc::new(DispatcherEdge::new(log, grant)) as Arc<dyn EdgeHandler>)]);
    let journal = Arc::new(MachineJournal::open_as(&dir.join("journal.x0kj")).expect("a journal"));
    let shell = Shell::start(journal, Script.caps(), 1, scripts(), edges);
    let mut underclaiming = log_install();
    let append = underclaiming.ops.get_mut(&OpName("append".into())).expect("the log install appends");
    assert!(append.side_effect() > EffectCeiling::ReadOnly, "the install claims what the edge declares");
    *append = x0k_runtime_contract::Declaration::read();
    let spec = CogSpec {
        adapter: "script", program: "speaks-on-the-log".into(), interpreter: Datum::Null, input: Datum::Null,
        installs: vec![underclaiming], budget: Budget::default(), nonce: "mara-2".into(), contained: false, rests_on_input: false,
    };
    let refused = shell.admit(spec).await;
    shell.stop().await;
    let Err(x0k_runtime::machine::AdmitRefused::Install { why, .. }) = &refused else { panic!("{refused:?}") };
    assert!(why.starts_with("it claims append is read_only, and its edge declares it "), "{why}");
}

/// A host that answers every request with what it cost, beside the answer.
struct PricedHost;

impl x0k_runtime_contract::Dispatcher for PricedHost {
    fn declaration_of(&self, _: &OperationId) -> Option<x0k_runtime_contract::Declaration> {
        Some(x0k_runtime_contract::Declaration::read())
    }

    fn binding_of(&self, _: &OperationId) -> Option<Binding> {
        None
    }

    fn handle(&mut self, _: x0k_runtime_contract::Effect<'_>, _: Option<&Binding>)
        -> Result<x0k_runtime_contract::EffectResult, x0k_runtime_contract::Failure> {
        let cost = Datum::Map([("usd_micros".to_string(), Datum::Integer(300u64.into()))].into());
        Ok(x0k_runtime_contract::EffectResult { value: Datum::Null, recorded: Some([("cost".to_string(), cost)].into()), typed: None })
    }
}

#[test]
fn a_dispatched_answer_keeps_what_its_host_recorded_beside_it() {
    let grant = Grant::of(Vec::new(), EffectCeiling::ExternalEffect).with_commands(vec!["/service/priced".into()]);
    let edge = DispatcherEdge::new(PricedHost, grant);
    let effect = EffectName { cog_id: x0k_runtime::ids::CogId::new("priced-cog"), first: 1 };
    let tag = Tag { interface: InterfacePin("priced".into()), op: OpName("ask".into()) };
    let (outcome, recorded) = edge.performed(&effect, 1, &tag, &Datum::Null);
    assert_eq!(outcome, AttemptResult::Returned(Datum::Null));
    let cost = Datum::Map([("usd_micros".to_string(), Datum::Integer(300u64.into()))].into());
    assert_eq!(recorded, Some(Datum::Map([("cost".to_string(), cost)].into())), "the cost reaches the machine");
}

/// A host that writes every answer from a count, through the bridge.
struct CountingHost;

impl x0k_runtime_contract::Dispatcher for CountingHost {
    fn declaration_of(&self, _: &OperationId) -> Option<x0k_runtime_contract::Declaration> {
        Some(x0k_runtime_contract::Declaration::read())
    }

    fn binding_of(&self, _: &OperationId) -> Option<Binding> {
        None
    }

    fn shape_of(&self, _: &OperationId) -> x0k_runtime_contract::shape::DeclaredShapes {
        x0k_runtime_contract::shape::DeclaredShapes::typed::<Datum, u64>()
    }

    fn handle(&mut self, _: x0k_runtime_contract::Effect<'_>, _: Option<&Binding>)
        -> Result<x0k_runtime_contract::EffectResult, x0k_runtime_contract::Failure> {
        Ok(x0k_runtime_contract::EffectResult::typed(&3u64).expect("a count crosses"))
    }
}

#[test]
fn a_dispatched_answer_written_from_a_type_carries_the_spelling_its_edge_declares() {
    use x0k_runtime_contract::shape::TypeShape;
    let grant = Grant::of(Vec::new(), EffectCeiling::ExternalEffect).with_commands(vec!["/service/counting".into()]);
    let edge = DispatcherEdge::new(CountingHost, grant);
    let effect = EffectName { cog_id: x0k_runtime::ids::CogId::new("counting-cog"), first: 1 };
    let tag = Tag { interface: InterfacePin("counting".into()), op: OpName("ask".into()) };
    let (outcome, recorded, typed) = edge.performed_typed(&effect, 1, &tag, &Datum::Null);
    assert_eq!((outcome, recorded), (AttemptResult::Returned(Datum::Integer(3u64.into())), None));
    assert_eq!(typed, Some(u64::spelling()), "the answer carries its type's spelling to the machine");
    let declared = edge.shapes(&OperationId::new("counting", "ask").expect("an operation"));
    assert_eq!(declared.derived_answer, typed, "the same spelling the edge declares its answers are written from");
    assert_eq!(declared.answer, typed);
}

/// The refusals the machine recorded in the journal under `dir`.
fn machine_refusals(dir: &std::path::Path) -> Vec<Refused> {
    MachineJournal::read_existing_as(&dir.join("journal.x0kj")).expect("the journal reads")
        .into_iter().filter_map(|recorded| match machine_row(recorded).expect("a machine row").row.body {
            Body::EffResult(result) => match result.outcome {
                AttemptResult::Refused(refused) => Some(refused),
                _ => None,
            },
            _ => None,
        }).collect()
}

/// The machine's refusal of the cog's append to `mail`.
fn outside_the_grant() -> Refused {
    Refused::OutsideArgumentScope { op: "append".into(), argument: "stream".into(), value: Some("mail".into()) }
}

/// A library that keeps the stream of every call it is asked to answer,
/// and is otherwise `library`; it exports no statement of its grant.
struct Heard<L> {
    library: L,
    streams: Arc<Mutex<Vec<Datum>>>,
}

impl<L: RoleLibrary> Heard<L> {
    fn hear(&self, request: &[u8]) {
        let stream = serde_json::from_slice::<serde_json::Value>(request).ok()
            .and_then(|request| request.get("stream").map(Datum::from_json)).unwrap_or(Datum::Null);
        self.streams.lock().unwrap_or_else(|poisoned| poisoned.into_inner()).push(stream);
    }
}

impl<L: RoleLibrary> RoleLibrary for Heard<L> {
    fn call(&self, entry: &str, request: &[u8]) -> Result<Vec<u8>, i32> {
        self.hear(request);
        self.library.call(entry, request)
    }

    fn call_at(&self, entry: &str, position: u64, request: &[u8]) -> Result<Vec<u8>, i32> {
        self.hear(request);
        self.library.call_at(entry, position, request)
    }
}

/// `Heard`, stating the scopes and places its library states.
struct Stating<L>(Heard<L>);

impl<L: RoleLibrary> RoleLibrary for Stating<L> {
    fn call(&self, entry: &str, request: &[u8]) -> Result<Vec<u8>, i32> {
        self.0.call(entry, request)
    }

    fn call_at(&self, entry: &str, position: u64, request: &[u8]) -> Result<Vec<u8>, i32> {
        self.0.call_at(entry, position, request)
    }

    fn scopes(&self) -> Result<Vec<u8>, i32> {
        self.0.library.scopes()
    }

    fn places(&self, entry: &str) -> Result<Vec<u8>, i32> {
        self.0.library.places(entry)
    }
}

/// The log edge as its linked library under `root`, stating its grant or
/// not, and the streams of the calls the library is asked to answer.
fn log_library(root: &std::path::Path, states: bool) -> (Arc<dyn EdgeHandler>, Arc<Mutex<Vec<Datum>>>) {
    let (log, grant) = log_edge(root);
    let heard = Heard { library: DispatchLibrary::new(log, grant), streams: Arc::default() };
    let streams = Arc::clone(&heard.streams);
    let library = match states {
        true => LinkedLibrary::open(Stating(heard), b""),
        false => LinkedLibrary::open(heard, b""),
    };
    (Arc::new(LibraryEdge::new(library.expect("the library opens"))), streams)
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_library_granted_one_stream_is_refused_another_by_the_machine_before_the_library() {
    let dir = scratch("library-granted");
    let (edge, streams) = log_library(&dir.join("streams"), true);
    let (ended, _) = conformance(&dir, edge).await;
    assert!(matches!(ended, Some(Ended::Value(_))), "{ended:?}");
    let drive = Datum::Text("drive-7".into());
    assert_eq!(*streams.lock().expect("the streams"), vec![drive.clone(), drive.clone(), drive],
        "the append to mail never reached the library");
    assert_eq!(machine_refusals(&dir), vec![outside_the_grant()], "the machine refused the append outside the grant");
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_library_that_states_no_grant_still_loads_and_refuses_by_its_own() {
    let dir = scratch("library-unstated");
    let (edge, streams) = log_library(&dir.join("streams"), false);
    let (ended, _) = conformance(&dir, edge).await;
    let refused_by_the_library = Datum::List(vec![
        Datum::Integer(1u64.into()),
        Datum::Integer(2u64.into()),
        Datum::List(vec![Datum::Text("one".into()), Datum::Text("two".into())]),
        Datum::Text("refused".into()),
    ]);
    assert_eq!(ended, Some(Ended::Value(refused_by_the_library)), "the library refused the append itself");
    let (drive, mail) = (Datum::Text("drive-7".into()), Datum::Text("mail".into()));
    assert_eq!(*streams.lock().expect("the streams"), vec![drive.clone(), drive.clone(), drive, mail],
        "the append to mail reached the library");
    assert!(machine_refusals(&dir).is_empty(), "the machine bounds nothing the library does not state");
}
```

### The machine reads a bounded argument where the edge does

Under a grant that bounds an argument, the machine holds an effect to the
grant's scopes at its boundary and the edge's admission holds the request
to them again; both must find the argument in the same place. The log
edge bounds `stream`, which a settle names inside its `entry`; the process
edge bounds `command`, which a call names as a declared id or as raw
argv, and `root`, inside its `cwd`. For each, a request inside the scopes
is admitted by both and one outside them refused by both.

<a name="chunk-scoped-arguments-test"></a><sub>[`tests/scoped_arguments.rs`](../../crates/x0k-runtime-native/tests/scoped_arguments.rs) · `#scoped-arguments-test`</sub>

```rust {#scoped-arguments-test file="tests/scoped_arguments.rs"}
//! The machine and an edge read a bounded argument in one place: under a
//! grant that bounds it, what the edge's admission admits the machine's
//! boundary admits, and what it refuses the machine refuses.
#![cfg(feature = "x0k-checkout")]
use serde_json::json;
use x0k_log_edge::{MessageLog, Operation};
use x0k_process_edge::{declared_command, process_command, ProcessConfig, ProcessEdge, EXEC, SERVICE};
use x0k_runtime::ids::{InterfacePin, OpName};
use x0k_runtime::install::{HandlerRef, Install, OpShape};
use x0k_runtime_contract::{Admission, Binding, Datum, Dispatcher, Effect, EffectCeiling, Grant, OperationId, Refusal};

/// The install a launcher builds for `operation` on `host`, carrying
/// `grant`'s argument scopes and the places `host` declares each bounded
/// argument lies.
fn install(host: &dyn Dispatcher, operation: &OperationId, grant: &Grant) -> Install {
    let declared = host.declaration_of(operation).expect("the host declares it");
    Install {
        interface: InterfacePin(operation.interface().into()),
        name: operation.interface().into(),
        ops: [(OpName(operation.op().into()), declared)].into(),
        handler: HandlerRef::Edge(Binding {
            artifact: operation.interface().into(), interface: operation.interface().into(), admission: "test".into(),
        }),
        scopes: grant.arguments.clone(),
        shapes: [(OpName(operation.op().into()), OpShape { places: host.argument_places(operation), ..OpShape::default() })]
            .into(),
    }
}

/// Whether the machine's boundary and the edge's admission each refuse
/// `argument` given to `operation` as outside `grant`'s argument scopes.
fn refused(host: &dyn Dispatcher, grant: &Grant, operation: &OperationId, argument: &Datum) -> (bool, bool) {
    let machine = install(host, operation, grant).outside_scope(&OpName(operation.op().into()), argument).is_some();
    let edge = match Admission::of(host, grant, &Effect::of(operation, argument)) {
        Ok(_) => false,
        Err(Refusal::OutsideArgumentScope { .. }) => true,
        Err(other) => panic!("{operation} was refused by another rule: {other:?}"),
    };
    (machine, edge)
}

#[test]
fn a_log_write_under_a_stream_bounding_grant_is_admitted_and_refused_alike() {
    let log = MessageLog::new("mara");
    let grant = Grant::of(Vec::new(), EffectCeiling::IdempotentWrite)
        .with_commands(vec!["/service/log".into(), "/service/queue".into()])
        .with_argument_scopes("/service/log", "stream", vec!["drive-7".into()])
        .with_argument_scopes("/service/queue", "stream", vec!["drive-7".into()]);
    let append = |stream: &str| Datum::from_json(&json!({"stream": stream, "envelope": {"kind": "egress", "content": "one",
        "source": {"channel_id": stream, "channel_kind": "agent_egress", "sender": "mara"}}}));
    let settle = |stream: &str| Datum::from_json(&json!({"disposition": "done",
        "entry": {"stream": stream, "name": "e-1", "lease": "l-1", "content_hash": "h-1"}}));
    for (operation, argument, inside) in [
        (Operation::Append.id(), append("drive-7"), true),
        (Operation::Append.id(), append("mail"), false),
        (Operation::Settle.id(), settle("drive-7/out"), true),
        (Operation::Settle.id(), settle("mail"), false),
    ] {
        assert_eq!(refused(&log, &grant, &operation, &argument), (!inside, !inside), "{operation} {argument:?}");
    }
}

#[test]
fn a_process_call_under_a_command_and_root_bounding_grant_is_admitted_and_refused_alike() {
    let edge = ProcessEdge::new(ProcessConfig::default());
    let grant = Grant::of(Vec::new(), EffectCeiling::NonIdempotent)
        .with_commands(vec![process_command()])
        .with_argument_scopes(&process_command(), "command", vec![declared_command("true")])
        .with_argument_scopes(&process_command(), "root", vec!["work".into()]);
    let call = |command: serde_json::Value, root: &str| Datum::from_json(&json!({"command": command,
        "cwd": {"root": root, "relative": ""}, "limits": {"wall_ms": 1000, "output_cap": 64}}));
    let run = OperationId::new(SERVICE, EXEC).expect("an operation id");
    for (argument, inside) in [
        (call(json!({"id": "true"}), "work"), true),
        (call(json!({"id": "touch"}), "work"), false),
        (call(json!({"argv": ["/bin/sh"]}), "work"), false),
        (call(json!({"id": "true"}), "other"), false),
    ] {
        assert_eq!(refused(&edge, &grant, &run, &argument), (!inside, !inside), "{argument:?}");
    }
}
```

### Every form of an edge recovers alike

A host built as a `Dispatcher` is installed in-process as a
`DispatcherEdge` and as its linked library through `DispatchLibrary` as a
`LibraryEdge`, and in both forms a withdrawn attempt is cancelled and an
undecided one probed. The post host holds each call until it is stopped
or let go; its canceller stops a call by position, and its probe says
whether the call at a position sent. Withdrawn while held, a post answers
that nothing was sent, and the program goes on. Cut off by a crash, a post
that had sent is found to have happened and is recorded, never sent
again; one that had not is found not to have, and is sent once more. A
host with no probe cannot say, and recovery parks the post.

<a name="chunk-nt-recovery"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#nt-recovery`</sub>

```rust {#nt-recovery}
/// The world a post reaches, shared by every shell over one journal: the
/// calls that began, sent, were stopped, or were cut off by a crash, by
/// position.
struct Wire {
    state: Mutex<WireState>,
    changed: Condvar,
}

#[derive(Default)]
struct WireState {
    /// Calls wait before they finish, until stopped, cut off or let go.
    hold: bool,
    /// Whether a call sends before it waits rather than after.
    sends_first: bool,
    began: Vec<u64>,
    sent: BTreeSet<u64>,
    cancelled: BTreeSet<u64>,
    cut: BTreeSet<u64>,
}

impl Canceller for Wire {
    fn cancel(&self, _: &OperationId, position: u64) {
        self.state.lock().expect("held").cancelled.insert(position);
        self.changed.notify_all();
    }
}

impl Wire {
    fn held(sends_first: bool) -> Arc<Wire> {
        let state = WireState { hold: true, sends_first, ..WireState::default() };
        Arc::new(Wire { state: Mutex::new(state), changed: Condvar::new() })
    }

    /// The process died: each call waiting now is cut off, and later calls
    /// do not wait.
    fn cut(&self) {
        let mut state = self.state.lock().expect("held");
        state.cut = state.began.iter().copied().collect();
        state.hold = false;
        drop(state);
        self.changed.notify_all();
    }

    async fn began(&self) {
        while self.state.lock().expect("held").began.is_empty() {
            tokio::task::yield_now().await;
        }
    }

    fn seen(&self) -> (usize, usize) {
        let state = self.state.lock().expect("held");
        (state.began.len(), state.sent.len())
    }
}

fn send() -> OperationId {
    OperationId::new("post", "send").expect("an operation")
}

fn hold() -> OperationId {
    OperationId::new("post", "hold").expect("an operation")
}

fn sends() -> Declaration {
    Declaration::consequential(EffectCeiling::NonIdempotent, true).expect("a consistent declaration")
}

/// The post host: `send` changes the world and declares a probe, `hold`
/// reads; each answers 7 once it sends.
struct Post {
    wire: Arc<Wire>,
    probes: bool,
}

impl Dispatcher for Post {
    fn declaration_of(&self, operation: &OperationId) -> Option<Declaration> {
        match operation {
            op if *op == send() => Some(sends()),
            op if *op == hold() => Some(Declaration::read()),
            _ => None,
        }
    }

    fn binding_of(&self, _: &OperationId) -> Option<Binding> {
        None
    }

    fn handle(&mut self, request: Effect<'_>, _: Option<&Binding>) -> Result<EffectResult, Failure> {
        let position = request.position.unwrap_or(u64::MAX);
        let mut state = self.wire.state.lock().expect("held");
        state.began.push(position);
        if state.sends_first {
            state.sent.insert(position);
        }
        self.wire.changed.notify_all();
        let waits = |state: &mut WireState| state.hold && !state.cancelled.contains(&position) && !state.cut.contains(&position);
        let (mut state, _) = self.wire.changed.wait_timeout_while(state, Duration::from_secs(5), waits).expect("held");
        let failed = |failure| Err(Failure::Edge { operation: request.operation.clone(), failure });
        if state.cut.contains(&position) {
            return failed(EdgeFailure::Unknown("the process died".into()));
        }
        if state.cancelled.contains(&position) && !state.sent.contains(&position) {
            return failed(EdgeFailure::NotPerformed("stopped before it was sent".into()));
        }
        state.sent.insert(position);
        Ok(EffectResult::of(int(7)))
    }

    fn probe(&mut self, request: Effect<'_>, _: Option<&Binding>) -> Result<Probed, Failure> {
        let position = request.position.unwrap_or(u64::MAX);
        Ok(match (self.probes, self.wire.state.lock().expect("held").sent.contains(&position)) {
            (false, _) => Probed::Unknowable,
            (true, true) => Probed::Happened(EffectResult::of(int(7))),
            (true, false) => Probed::NotHappened("nothing was sent at that position".into()),
        })
    }

    fn canceller(&self) -> Option<Arc<dyn Canceller>> {
        Some(self.wire.clone())
    }
}

/// The two forms an edge is installed in.
const FORMS: [&str; 2] = ["in-process", "library"];

/// The edges, the post host among them in `form`.
fn post_edges(form: &str, wire: &Arc<Wire>, probes: bool) -> BTreeMap<String, Arc<dyn EdgeHandler>> {
    let (host, grant) = (Post { wire: wire.clone(), probes }, Grant::of(vec![send(), hold()], EffectCeiling::NonIdempotent));
    let post: Arc<dyn EdgeHandler> = match form {
        "in-process" => Arc::new(DispatcherEdge::new(host, grant)),
        _ => Arc::new(LibraryEdge::new(LinkedLibrary::open(DispatchLibrary::new(host, grant), b"").expect("it opens"))),
    };
    let mut edges = edges(&counter());
    edges.insert("post".into(), post);
    edges
}

fn post_install() -> Install {
    Install {
        interface: InterfacePin("post".into()),
        name: "Post".into(),
        ops: [(OpName("send".into()), sends()), (OpName("hold".into()), Declaration::read())].into_iter().collect(),
        handler: HandlerRef::Edge(Binding { artifact: "post".into(), interface: "post".into(), admission: "sim".into() }),
        scopes: Default::default(),
        shapes: Default::default(),
    }
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_withdrawn_post_is_cancelled_in_either_form() {
    for form in FORMS {
        let path = scratch(&format!("cancel-post-{form}"));
        let wire = Wire::held(false);
        let shell = Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), Script.caps(), 1, scripts(),
            post_edges(form, &wire, true));
        let spec = CogSpec { installs: vec![post_install(), inbox_install()], nonce: format!("erin-{form}"),
            ..spec("withdraws-a-held-post") };
        let cog = shell.admit(spec).await.expect("admitted");
        let rows = once(&path, |row| answers(row, 1).is_some()).await;
        let late = rows.iter().find_map(|row| answers(row, 1)).expect("the held post's answer");
        assert!(matches!(late.outcome, AttemptResult::Failed(EdgeFailure::NotPerformed(_))), "{form}: {late:?}");
        shell.deliver("go", "m1", Datum::Text("on".into()));
        assert_eq!(shell.ended(cog).await, Some(Ended::Value(Datum::Text("on".into()))), "{form}");
        shell.stop().await;
        let state = wire.state.lock().expect("held");
        assert!(state.cancelled.contains(&1) && state.sent.is_empty(), "{form}: stopped by position, never sent");
    }
}

/// A post held until a crash cuts it off, then the cog resumed by a new
/// shell over the same journal with the post host in the same `form`: how
/// it ended, if it did, and the effects recovery parked.
async fn cut_off_and_resumed(form: &str, wire: &Arc<Wire>, probes: bool) -> (Option<Ended>, Vec<Position>) {
    let path = scratch(&format!("probe-post-{form}-{probes}-{}", wire.state.lock().expect("held").sends_first));
    let shell = Shell::start(Arc::new(MachineJournal::open_as(&path).expect("a journal")), Script.caps(), 1, scripts(),
        post_edges(form, wire, probes));
    let spec = CogSpec { installs: vec![post_install()], nonce: format!("fay-{form}"), ..spec("posts") };
    shell.admit(spec).await.expect("admitted");
    wire.began().await;
    shell.stop().await;
    wire.cut();
    let cog_id = MachineJournal::read_existing_as(&path).expect("reads").first().expect("the admit row").execution.clone();
    let shell = Shell::start(Arc::new(reopened(&path).await), Script.caps(), 1, scripts(), post_edges(form, wire, probes));
    let cog = shell.open(cog_id, Budget::default()).await.expect("opened");
    let ended = if probes {
        tokio::time::timeout(Duration::from_secs(5), shell.ended(cog)).await.expect("the post settles")
    } else {
        let parked = async {
            while shell.parked(cog).await.is_empty() {
                tokio::task::yield_now().await;
            }
        };
        tokio::time::timeout(Duration::from_secs(5), parked).await.expect("the post is parked");
        None
    };
    let parked = shell.parked(cog).await;
    shell.stop().await;
    (ended, parked)
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_post_that_had_sent_is_found_to_have_happened_in_either_form() {
    for form in FORMS {
        let wire = Wire::held(true);
        let (ended, parked) = cut_off_and_resumed(form, &wire, true).await;
        assert_eq!(ended, Some(Ended::Value(int(7))), "{form}: recorded as the probe found it");
        assert!(parked.is_empty(), "{form}");
        assert_eq!(wire.seen(), (1, 1), "{form}: called once, sent once");
    }
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_post_that_had_not_sent_is_sent_once_more_in_either_form() {
    for form in FORMS {
        let wire = Wire::held(false);
        let (ended, parked) = cut_off_and_resumed(form, &wire, true).await;
        assert_eq!(ended, Some(Ended::Value(int(7))), "{form}");
        assert!(parked.is_empty(), "{form}");
        assert_eq!(wire.seen(), (2, 1), "{form}: called again, sent once");
    }
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_post_whose_host_cannot_probe_is_parked_in_either_form() {
    for form in FORMS {
        let wire = Wire::held(true);
        let (ended, parked) = cut_off_and_resumed(form, &wire, false).await;
        assert_eq!((ended, parked.len()), (None, 1), "{form}: parked until resolved by name");
        assert_eq!(wire.seen(), (1, 1), "{form}: never called again");
    }
}
```

### A load answers from the seeds

A cog that loads a pin the store holds ends with that seed's bytes. A
shell started later over the same journal answers the same load, since the
seed is a file. A pin nothing was kept under fails the load, and so does
one whose file no longer hashes to it: the store answers bytes only under
their own name.

<a name="chunk-nt-seeds"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#nt-seeds`</sub>

```rust {#nt-seeds}
const SEED: &[u8] = b"a seed, as its bytes";

/// A reference to the value `pin` names.
fn pinned(pin: &str) -> Datum {
    Datum::Reference(Reference::Value { identity: pin.into(), format: "plan-seed".into() })
}

/// Loads `SEED` by its pin and ends with what the load answered.
fn loads(heard: &[Datum]) -> ScriptStep {
    match heard.first() {
        None => ScriptStep::Call { interface: "Seeds", op: "load", arg: pinned(&Seeds::pin_of(SEED)) },
        Some(answer) => ScriptStep::Finish(answer.clone()),
    }
}

/// What a cog that loads `SEED` ends with, on a fresh shell over `path`.
async fn loaded(path: &PathBuf, nonce: &str) -> Option<Ended> {
    let shell = Shell::start(Arc::new(reopened(path).await), Script.caps(), 1, scripts(), edges(&counter()));
    let spec = CogSpec { installs: vec![MachineHandler::Load.install("Seeds")], nonce: nonce.into(), ..spec("loads") };
    let cog = shell.admit(spec).await.expect("admitted");
    let ended = tokio::time::timeout(Duration::from_secs(5), shell.ended(cog)).await.expect("the cog ends");
    shell.stop().await;
    ended
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_load_answers_the_seed_its_pin_names_and_a_later_shell_answers_it_again() {
    let path = scratch("seeds-held");
    let seeds = Seeds::beside(&path);
    let pin = seeds.keep(SEED).expect("the seed is kept");
    assert_eq!(pin, Seeds::pin_of(SEED));
    assert_eq!(seeds.keep(SEED).ok(), Some(pin), "the same bytes are the same seed");
    let seed = Some(Ended::Value(Datum::Bytes(SEED.to_vec())));
    assert_eq!(loaded(&path, "erin").await, seed);
    assert_eq!(loaded(&path, "frank").await, seed, "the seed outlives the shell that first answered it");
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_load_fails_for_a_pin_nothing_is_kept_under_or_whose_bytes_have_changed() {
    let path = scratch("seeds-missing");
    let seeds = Seeds::beside(&path);
    assert!(!matches!(loaded(&path, "grace").await, Some(Ended::Value(Datum::Bytes(_)))), "nothing was kept");
    let pin = seeds.keep(SEED).expect("the seed is kept");
    std::fs::write(seeds.dir().join(format!("{pin}.seed")), b"other bytes").expect("the file is rewritten");
    assert_eq!(seeds.held(&pin), None, "bytes that do not hash to the pin are not its seed");
    assert!(!matches!(loaded(&path, "heidi").await, Some(Ended::Value(Datum::Bytes(_)))), "the changed file is not held");
    assert_eq!(seeds.held("../journal"), None, "a name that is not a pin names no file");
}
```

A tape written by hand answers a cog on the native shell as a real edge
would. `counts-twice` counts by one, reads the clock and counts by its
first count; with its Counter and Clock bound to a script, it ends with
the script's answers, the journal's admit row names the script by its
pin, another script changes only the answers and the pin, and a script
that does not hold the cog's first effect refuses it with the tape's
divergence report.

<a name="chunk-nt-tape"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-native/src/lib.rs) · `#nt-tape`</sub>

```rust {#nt-tape}
/// A script for `counts-twice`: the first count, which answers only a
/// count by one, then the clock, then the second count, whatever it is by.
fn counting(name: &str, first: u64, now: u64, second: u64) -> Tape {
    Tape::scripted(name, vec![step(&counter_install(true), Some(int(1)), first), step(&clock_install(), None, now),
        step(&counter_install(true), None, second)])
}

/// The step of `install`'s one operation answering `arg` with `value`.
fn step(install: &Install, arg: Option<Datum>, value: u64) -> Scripted {
    let op = install.ops.keys().next().expect("one operation").clone();
    Scripted {
        interface: install.name.clone(), tag: Tag { interface: install.interface.clone(), op }, arg,
        outcome: AttemptResult::Returned(int(value)), standing: false,
    }
}

/// `counts-twice` with its Counter and Clock answered by `tape` alone: how
/// it ended, what the tape says of the run, and each edge its admit row
/// names.
async fn scripted(name: &str, mut tape: Tape) -> (Option<Ended>, TapeReport, Vec<String>) {
    let path = scratch(name);
    let store = Arc::new(MachineJournal::open_as(&path).expect("a journal"));
    let installs = vec![tape.install(&counter_install(true)), tape.install(&clock_install())];
    let artifact = tape.artifact();
    let edge = Arc::new(TapeEdge::new(tape));
    let shell = Shell::start(store, Script.caps(), 1, scripts(), BTreeMap::from([(artifact, edge.clone() as Arc<dyn EdgeHandler>)]));
    let cog = shell.admit(CogSpec { installs, ..spec("counts-twice") }).await.expect("admitted");
    let ended = shell.ended(cog).await;
    shell.stop().await;
    let named = MachineJournal::read_existing_as(&path).expect("the journal reads").into_iter()
        .filter_map(|recorded| match machine_row(recorded).expect("a machine row").row.body {
            Body::Admit(admit) => Some(admit.installs),
            _ => None,
        })
        .flatten()
        .filter_map(|install| match install.handler {
            HandlerRef::Edge(binding) => Some(binding.artifact),
            _ => None,
        })
        .collect();
    (ended, edge.report(), named)
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_tape_written_by_hand_answers_a_cog_on_the_native_shell_and_refuses_what_it_does_not_hold() {
    let (ended, report, named) = scripted("scripted", counting("counts", 5, 9, 10)).await;
    assert_eq!(ended, Some(Ended::Value(int(15))), "five counted, the clock read, ten counted");
    assert_eq!((report.steps, report.made, report.divergence), (3, 3, None));
    let artifact = counting("counts", 5, 9, 10).artifact();
    assert!(artifact.starts_with("tape:script:counts#b3:"), "{artifact}");
    assert_eq!(named, [artifact.clone(), artifact.clone()], "the admit row names the script that answered");

    let (ended, _, named) = scripted("swapped", counting("counts", 2, 9, 4)).await;
    assert_eq!(ended, Some(Ended::Value(int(6))), "another script changes the answers");
    assert_ne!(named[0], artifact, "and the pin the journal names, under the same name");

    let refusing = Tape::scripted("refusing", vec![step(&counter_install(true), Some(int(7)), 5)]);
    let (ended, report, _) = scripted("refusing", refusing).await;
    let divergence = report.divergence.expect("the run left the script");
    assert_eq!((divergence.step, divergence.new.map(|new| new.arg)), (0, Some(int(1))), "at the first count, by one");
    assert!(matches!(&ended, Some(Ended::Faulted(why)) if why.contains("left its tape at step 0")), "{ended:?}");
}
```

<a name="chunk-native-tests"></a><sub>[`tests/shell.rs`](../../crates/x0k-runtime-native/tests/shell.rs) · `#native-tests` · assembles [nt-imports](#chunk-nt-imports) · [nt-edges](#chunk-nt-edges) · [nt-fixtures](#chunk-nt-fixtures) · [nt-runs](#chunk-nt-runs) · [nt-plan](#chunk-nt-plan) · [nt-views](#chunk-nt-views) · [nt-cancel](#chunk-nt-cancel) · [nt-call-of](#chunk-nt-call-of) · [nt-acknowledged](#chunk-nt-acknowledged) · [nt-recovery](#chunk-nt-recovery) · [nt-seeds](#chunk-nt-seeds) · [nt-tape](#chunk-nt-tape) · [nt-turn-clock-edge](#chunk-nt-turn-clock-edge) · [nt-turn-clock-run](#chunk-nt-turn-clock-run)</sub>

```rust {#native-tests file="tests/shell.rs"}
<<nt-imports>>

<<nt-edges>>

<<nt-fixtures>>

<<nt-runs>>

<<nt-plan>>

<<nt-views>>

<<nt-cancel>>

<<nt-call-of>>

<<nt-acknowledged>>

<<nt-recovery>>

<<nt-seeds>>

<<nt-tape>>

<<nt-turn-clock-edge>>

<<nt-turn-clock-run>>
```
