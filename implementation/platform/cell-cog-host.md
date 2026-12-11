# The cell host: cells' cogs on one native shell

```turtle folio:document
implementation:platform\/cell-cog-host a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "CellHost: the cogs of a node's cells on one native shell over one file journal. A cell is seated from its program's source and the installs its declaration grants: admitted once under the program's name, which carries the source's hash; found again by a later host from its journal; and evolved at its receive when the source it is seated from has changed. A call is an input under the caller's id, awaited: answered the cog's reply, or TimedOut past the caller's deadline, an unknown outcome: the input stands, and given again under the id it is answered the reply the cog gives, if it replies." ;
    x0k:concerns "cells", "cogs", "native", "admission", "evolve" ;
    x0k:cites implementation:platform\/cell-cog,
        implementation:platform\/runtime-native,
        implementation:platform\/runtime-evolve ;
    x0k:implements architecture:machine-of-cogs ;
    x0k:motivatedBy intent:08569513-e037-708a-9089-c06f4543baa8 ;
    folio:tangleCrate "crates/x0k-cell-cog" ;
    folio:tangleRoot "src/host.rs" .
```

A cell has no host of its own (`machine-of-cogs` §2): its instance is a
cog, and whatever embeds the machine admits the cog and asks it. This
chapter is that embedder's part, written once for every cell: a native
shell over a journal in a directory, and three things done with it.

## What holds

- **A cell is seated from its program and its installs.** `seat` is given
  the cell's name, the source of its program and the installs its
  declaration grants. The first time, the cog is admitted. The cell's name
  is the cog's nonce, so the same cell is the same cog on every start.
- **A program's name carries its source.** The cog's program is named
  `cell:<name>@<hash>`, the hash of the source, and the source is kept
  beside the journal under that hash. A worker finds a program by reading
  the source its name carries and compiling it, so a later host can open a
  cog under whatever source it was last running, whatever the cell ships
  now.
- **A changed program is an evolve.** Seated from a source other than the
  one its cog runs, the cell is evolved to it at its receive
  (`x0k:implementation/platform/runtime-evolve`). The new program is
  handed the cell's state and gives it its own shape. Nothing is replayed
  under the new source, and no call is lost: a request that arrives while
  the evolve is made waits for it.
- **Changed installs are a new cog.** An evolve keeps the installs the cog
  was admitted with, so a program that needs others (an interface with
  another operation has another pin) would run without what it calls.
  Seated with installs other than its cog's, the cell's cog is closed
  (`superseded`) and the cell admitted again under the program and the
  installs it is given. Its state is not carried: this is right for a cell
  whose state lives outside its cog, as the REPL cell's sessions are cogs
  of their own, and wrong for one that keeps state, which must keep its
  installs to change its program. The closed cog stays in the machine, so
  an input it heard is still answered by it (below). Where an operation
  both cogs spell alike resolves otherwise than the closed cog's admission
  recorded, the host warns (`cell.host.verdict.changed`): the verdict, or
  the rules it was reached under, moved. Nothing else changes. A cell
  admitted on another input is a new cog the same way: a carried cell's
  input is the record it left behind sealed (`cell-substrate` §6), so
  sealing it again admits the cell again, and a later start that finds the
  same seal finds the same cog.
- **A call is an input under an id.** `input` hands the cell's cog a verb
  and a body under the caller's id and answers its reply. Given again under
  that id, in this process or a later one, it is answered the same.
  An input given as a read, `InputClass::Read`, carries `query: true`
  beside its verb and body, so a carried cell's carrier asks each request
  of its turn as a query, the one request the machine answers in a read's
  turn (`x0k:implementation/platform/cell-carrier`).
- **An input waits only as long as its caller says.** `input` is given a
  deadline. Past it the caller is answered `TimedOut`, naming the cell and
  the deadline: the input's outcome is unknown. It is not withdrawn: the
  cog still hears it once and may still act on it, and once the cog replies
  the same input under the same id is answered that reply. A cog that never
  replies never answers it. `clocked_input` answers as `input` does, and
  says where the turn's time went in the shell
  (`runtime-native`, "Where a turn's time goes") whenever the turn settled
  its outcome. A cog superseded after hearing it still
  answers it: given again under the same id, the input is answered that
  cog's reply if it made one, or `EndedBeforeReplying`, an unknown outcome,
  if it ended first. The cell's new cog never hears it.
- **A cell's ended cogs are opened again.** A later host opens every cog
  of a cell that has ended, beside the cells it seats, and waits until each
  stands ended before it answers anything, so the machine holds what each
  heard and replied. Opening one reads its newest checkpoint and the rows
  after it, not its whole history, and makes no instance. A cell gains one
  each time it is admitted again, when its installs change or its cog
  ended, and each keeps in memory the ids it heard and the replies it made.
- **A waiting input holds no thread.** Every call that waits on the shell
  (`start`, `over`, `seat`, `seat_carried`, `input`, `stop`) is a future
  the caller awaits on its own runtime, so an embedder's asynchronous
  dispatch awaits a cell's reply rather than blocking one of its workers on
  it.
- **A cell written for the old dispatch is seated from its seed.**
  `seat_carried` is given the seed a cell ships and seats the carrier over
  it (`x0k:implementation/platform/cell-carrier`). The seed is kept and
  named as a source is, by its hash, and found again the same way.
- **A cell's handlers are its own.** What answers a cell's install is
  mounted for that cell before it is seated (`mount`), so the embedder can
  hand each cell a handler that admits only what the cell was granted.
- **One cell's waits hold no other cell.** Seating a cell can wait: an
  evolve for its cog to come back to its receive, a superseded cog for its
  close, an admit for its row. Each cell has a lock of its own, and those
  waits hold only that cell's. A call to another cell is answered
  meanwhile; a call to the same cell waits for its seating.
- **A journaled cog is opened when its cell is seated.** No host opens a
  cog the journal holds that has not ended, `over` and `start` alike: it keeps where each was, and a
  seating of the cell opens its cog first, after the embedder has mounted
  what answers the cell's installs, and goes on as for a cog open all
  along. So a cog cut off mid-call resumes whenever its cell is seated,
  however long after the start, and never waits on an edge its cell has
  not mounted yet. A call to a cell not seated since the host started is
  refused `NotSeated`, whatever the journal holds of it.
- **Seating is the only way to a cell's cog.** Every seating is given what
  the cell's checked manifest declares never journaled
  (`x0k:implementation/platform/cell-manifest`). A host that holds no
  never-journaled key (`with_never_journaled_key`) refuses a cell that
  declares any, `NotIncarnated`, by name, before it keeps the cell's
  program, opens the cog the journal holds or admits one, so the refusal
  writes no row; `may_seat` answers the same for an embedder that moves
  anything before it seats (`x0k:implementation/malleable-runtime/never-journaled`).
  The seated cog stays private to the host, and no crate but this one
  opens or admits a cell's cog: `tools/ci`'s guard ratchet holds it.
- **The host keeps no record of its own.** Which cells are seated, and
  under which program, is read from the journal's admit and evolve rows.

A host that stands alone owns a small runtime for its shell, as the cog
edge's host does: the machine's task, its durability waits and its edges
run there. The host's own calls run on whatever runtime awaits them.

A node has one machine for each installation (`machine-of-cogs` §1), so on a
node the cells' cogs share their shell and journal with every other cog of
the installation. `over` makes the host on such a shell, and `finder` is this
host's part of how the shell's workers find a program by name. `start` is
the two together, for a host that stands alone.

<a name="chunk-host"></a><sub>[`src/host.rs`](../../crates/x0k-cell-cog/src/host.rs) · `#host`</sub>

```rust {#host}
//! The cell host: cells' cogs on one native shell over one file journal
//! (`corpora/x0k/implementation/platform/cell-cog-host.md`).

use std::collections::BTreeMap;
use std::path::{Path, PathBuf};
use std::sync::Arc;
use std::time::Duration;

use tokio::sync::Mutex;

use x0k_runtime::adapter::{Adapter, AdapterCaps, Instance};
use x0k_runtime::budget::{Budget, Units};
use x0k_runtime::ids::{ClosurePin, CogId, CogSlot, Ticket};
use x0k_runtime::install::{HandlerRef, Install, Table};
use x0k_runtime::machine::{AdmitRefused, CogSpec};
use x0k_runtime::{Fault, NativeAdapter, NativeInstance, NativeProgram, Resume, Step};
use x0k_cell_manifest::NeverJournaled;
use x0k_runtime::row::{Body, Ended};
use x0k_runtime_contract::Datum;
use x0k_runtime_native::store::machine_row;
use x0k_runtime_native::{CallKeys, EdgeHandler, Find, Finder, InputClass, MachineJournal, Make, Shell, ShellJournalStats, NoOutcome, TurnSpent};
#[cfg(feature = "plan")]
use x0k_runtime_plan::{PlanAdapter, PlanInstance, PlanProgram};
#[cfg(feature = "wasm")]
use x0k_runtime_wasm::{Metering, WasmAdapter, WasmEngineMode, WasmInstance, WasmLimits, WasmProgram};

#[cfg(feature = "plan")]
use crate::carrier::{carried, CarrierRefused};
use crate::journal_name::{names_a_cell, CauseNames, JournalName, JournalNameRefused, VerifiedFact};
#[cfg(feature = "plan")]
use crate::compile_cell;
use crate::{cell_spec_admitted, object, text_datum, CELL_ADAPTER_NAME};

/// What every cell's program is named under.
const CELL_PROGRAM: &str = "cell:";

/// Stateful, multi-turn compiled-in native cog factory (e.g. a first-party
/// extension serving `Serve::next` / host effects / `Serve::reply` natively).
#[derive(Clone)]
pub struct NativeCogProgram {
    name: String,
    make: Arc<dyn Fn(&Datum, &Table, Ticket) -> Box<dyn Instance + Send> + Send + Sync>,
}

impl NativeCogProgram {
    pub fn new(
        name: impl Into<String>,
        make: impl Fn(&Datum, &Table, Ticket) -> Box<dyn Instance + Send> + Send + Sync + 'static,
    ) -> Self {
        Self { name: name.into(), make: Arc::new(make) }
    }

    pub fn name(&self) -> &str {
        &self.name
    }
}

/// Program variants a [`CellHost`] executes across PLAN, compiled-in native,
/// stateful native cogs, and WebAssembly adapters.
pub enum CellProgram {
    #[cfg(feature = "plan")]
    Plan(PlanProgram),
    Native(NativeProgram),
    NativeCog(NativeCogProgram),
    #[cfg(feature = "wasm")]
    Wasm(WasmProgram),
}

/// Running cog instance produced by [`CellAdapter`].
pub enum CellInstance {
    #[cfg(feature = "plan")]
    Plan(PlanInstance),
    Native(NativeInstance),
    NativeCog(Box<dyn Instance + Send>),
    #[cfg(feature = "wasm")]
    Wasm(WasmInstance),
}

impl Instance for CellInstance {
    fn run(&mut self, resume: Resume, slice: &Units) -> Step {
        match self {
            #[cfg(feature = "plan")]
            CellInstance::Plan(inst) => inst.run(resume, slice),
            CellInstance::Native(inst) => inst.run(resume, slice),
            CellInstance::NativeCog(inst) => inst.run(resume, slice),
            #[cfg(feature = "wasm")]
            CellInstance::Wasm(inst) => inst.run(resume, slice),
        }
    }

    fn snapshot(&self) -> Option<Vec<u8>> {
        match self {
            #[cfg(feature = "plan")]
            CellInstance::Plan(inst) => inst.snapshot(),
            CellInstance::Native(inst) => inst.snapshot(),
            CellInstance::NativeCog(inst) => inst.snapshot(),
            #[cfg(feature = "wasm")]
            CellInstance::Wasm(inst) => inst.snapshot(),
        }
    }

    fn arm(&mut self, reduce: u64, why: String) {
        match self {
            #[cfg(feature = "plan")]
            CellInstance::Plan(inst) => inst.arm(reduce, why),
            CellInstance::Native(inst) => inst.arm(reduce, why),
            CellInstance::NativeCog(inst) => inst.arm(reduce, why),
            #[cfg(feature = "wasm")]
            CellInstance::Wasm(inst) => inst.arm(reduce, why),
        }
    }
}

/// Unified multi-runtime adapter for [`CellHost`]: serves PLAN, native, and
/// (with `feature = "wasm"`) WebAssembly cogs on one shell and one journal.
pub struct CellAdapter {
    #[cfg(feature = "plan")]
    plan: PlanAdapter,
    native: NativeAdapter,
    #[cfg(feature = "wasm")]
    wasm: WasmAdapter,
}

impl Default for CellAdapter {
    fn default() -> Self {
        Self {
            #[cfg(feature = "plan")]
            plan: PlanAdapter,
            native: NativeAdapter,
            #[cfg(feature = "wasm")]
            wasm: WasmAdapter,
        }
    }
}

impl Adapter for CellAdapter {
    type Program = CellProgram;
    type Instance = CellInstance;

    fn caps(&self) -> AdapterCaps {
        #[cfg(all(feature = "plan", feature = "wasm"))]
        let units: &'static [&'static str] = &[
            x0k_runtime_plan::STEPS,
            x0k_runtime_plan::BYTES,
            x0k_runtime_wasm::WASM_FUEL,
            x0k_runtime_wasm::WASM_EPOCH_MS,
        ];
        #[cfg(all(feature = "plan", not(feature = "wasm")))]
        let units: &'static [&'static str] = &[x0k_runtime_plan::STEPS, x0k_runtime_plan::BYTES];
        #[cfg(all(not(feature = "plan"), feature = "wasm"))]
        let units: &'static [&'static str] = &[
            x0k_runtime_wasm::WASM_FUEL,
            x0k_runtime_wasm::WASM_EPOCH_MS,
        ];
        #[cfg(all(not(feature = "plan"), not(feature = "wasm")))]
        let units: &'static [&'static str] = &[];
        AdapterCaps {
            name: CELL_ADAPTER_NAME,
            units,
            contains_crashes: false,
            snapshots: true,
        }
    }

    fn shape_pinner() -> Option<std::sync::Arc<dyn x0k_runtime_contract::shape::Pinner + Send + Sync>> {
        #[cfg(feature = "plan")]
        { PlanAdapter::shape_pinner() }
        #[cfg(not(feature = "plan"))]
        { None }
    }

    fn close(&mut self, named: &str, program: &Self::Program, input: &Datum, installs: &[Install])
        -> Result<ClosurePin, Fault> {
        match program {
            #[cfg(feature = "plan")]
            CellProgram::Plan(p) => self.plan.close(named, p, input, installs),
            CellProgram::Native(p) => self.native.close(named, p, input, installs),
            CellProgram::NativeCog(p) => {
                let mut h = blake3::Hasher::new();
                h.update(b"native-cog-closure-v1\0");
                h.update(named.as_bytes());
                h.update(b"\0");
                h.update(p.name.as_bytes());
                h.update(b"\0");
                h.update(&input.to_cbor());
                for install in installs {
                    h.update(b"\0");
                    h.update(&install.binding().to_cbor());
                }
                Ok(ClosurePin(format!("b3:{}", h.finalize().to_hex())))
            }
            #[cfg(feature = "wasm")]
            CellProgram::Wasm(p) => self.wasm.close(named, p, input, installs),
        }
    }

    fn start(&mut self, program: &Self::Program, input: &Datum, table: &Table, next: Ticket)
        -> Result<Self::Instance, Fault> {
        match program {
            #[cfg(feature = "plan")]
            CellProgram::Plan(p) => self.plan.start(p, input, table, next).map(CellInstance::Plan),
            CellProgram::Native(p) => self.native.start(p, input, table, next).map(CellInstance::Native),
            CellProgram::NativeCog(p) => Ok(CellInstance::NativeCog((p.make)(input, table, next))),
            #[cfg(feature = "wasm")]
            CellProgram::Wasm(p) => self.wasm.start(p, input, table, next).map(CellInstance::Wasm),
        }
    }

    fn restore(&mut self, program: &Self::Program, table: &Table, snapshot: &[u8])
        -> Result<Self::Instance, Fault> {
        match program {
            #[cfg(feature = "plan")]
            CellProgram::Plan(p) => self.plan.restore(p, table, snapshot).map(CellInstance::Plan),
            CellProgram::Native(p) => self.native.restore(p, table, snapshot).map(CellInstance::Native),
            CellProgram::NativeCog(_) => Err(Fault("native cog adapter does not restore from snapshots".into())),
            #[cfg(feature = "wasm")]
            CellProgram::Wasm(p) => self.wasm.restore(p, table, snapshot).map(CellInstance::Wasm),
        }
    }
}

/// Why the host did not do what it was asked.
#[derive(Debug, thiserror::Error)]
pub enum CellHostRefused {
    /// The host's directory or a program's source could not be read or written.
    #[error("the cell host's files: {0}")]
    Io(#[from] std::io::Error),
    /// The journal could not be read or opened as its one writer.
    #[error("the cell host's journal: {0}")]
    Journal(#[from] x0k_journal::Error),
    /// The machine refused the cell's cog.
    #[error("the machine refused the cell's cog: {0:?}")]
    Machine(AdmitRefused),
    /// The cog the cell would be admitted as is one of its own that has
    /// ended: the same program, input and installs as an earlier life, as a
    /// later process's seating that names its facts by the number an
    /// earlier process's did. Seated under other installs, it is admitted.
    #[error("the cell {cell} would be admitted as its own ended cog {cog}")]
    EndedBefore { cell: String, cog: CogId },
    /// The cell's program does not compile.
    #[cfg(feature = "plan")]
    #[error("the cell {cell}'s program does not compile: {why:?}")]
    Program { cell: String, why: x0k_plan::eval::EvalError },
    /// The cell's seed is not carried.
    #[cfg(feature = "plan")]
    #[error("the cell {cell}'s seed is not carried: {why}")]
    Carried { cell: String, why: CarrierRefused },
    /// A WebAssembly module's SHA-256 did not match its manifest pin.
    #[error("the cell {cell}'s wasm sha256 mismatch: expected {expected}, got {actual}")]
    HashMismatch { cell: String, expected: String, actual: String },
    /// A WebAssembly module was refused at admission or compilation.
    #[error("the cell {cell}'s wasm module was refused: {why}")]
    Wasm { cell: String, why: String },
    /// The cog was released as it was admitted: its program has no pin.
    #[error("the cell {0}'s cog was not admitted")]
    NotAdmitted(String),
    /// No cell of this name is seated.
    #[error("no cell named {0} is seated")]
    NotSeated(String),
    /// The cell declares never-journaled inputs and this host holds no key
    /// to digest them under, so it seats and resumes no cog of it. The text
    /// names no key.
    #[error("never_journaled: the cell {cell} declares never_journaled inputs, and this host holds no key to digest them under, so it seats and resumes no cog of it until it does")]
    NotIncarnated { cell: String },
    /// The name holds `@` or `:`, which delimit a cause and a program's
    /// name, so it names no cell.
    #[error("{0} can't name a cell: it holds @ or :")]
    Unnamable(String),
    /// The journal's name could not be held.
    #[error("the cell host's journal name: {0}")]
    JournalName(#[from] JournalNameRefused),
    /// The cell's cog did not come to stand on its new program.
    #[error("the cell {0} was not evolved to its new program")]
    NotEvolved(String),
    /// The cell's cog did not reply within the caller's deadline, so the
    /// input's outcome is unknown. It stands: given again under the same
    /// id, it is answered the reply the cog gives it, if the cog replies.
    #[error("the cell {cell} did not reply within {after:?}; the input's outcome is unknown and it may still take effect")]
    TimedOut { cell: String, after: Duration },
    /// A cog of the cell heard the input under this id and ended without
    /// replying, as a cog superseded by the cell's new installs does, so
    /// the input's outcome is unknown. The cell's cog now never hears it.
    #[error("the cell {cell}'s cog that heard this input ended before replying ({ended:?}); the input's outcome is unknown")]
    EndedBeforeReplying { cell: String, ended: Ended },
    /// The cell's cog stopped without ending, for the reason given, as a
    /// resume that cannot read an answer again does. The input's outcome is
    /// unknown and it stands with the cog, answered if a later process
    /// resumes it and it replies.
    #[error("the cell {cell}'s cog stopped: {why}; the input's outcome is unknown")]
    CogStopped { cell: String, why: String },
    /// The cell's cog replied to the input under this id, and the row
    /// holding that reply cannot be read back: the call was answered, and
    /// its answer is lost.
    #[error("the cell {cell} answered this input and its reply cannot be read back: {why}")]
    ReplyUnreadable { cell: String, why: String },
    /// The journal rows of the turn a cog took for the input under this id
    /// cannot be read back.
    #[error("the turn of the input {id} cannot be read back from the journal: {why}")]
    TurnUnreadable { id: String, why: x0k_runtime::machine::RowUnread },
    /// The arrival of the call whose turn issued a cog's effect cannot be
    /// read back.
    #[error("the arrival of the call whose turn issued {cog}'s effect at {first} cannot be read back from the journal: {why}")]
    ArrivalUnreadable { cog: CogId, first: x0k_runtime::ids::Position, why: x0k_runtime::machine::RowUnread },
    /// A cog that is not one of the cell's holds the input's id, as when a
    /// caller reuses an id it gave another cell: the input is refused, and
    /// the cell's cog never hears it.
    #[error("the input {id} was given to the cell {cell}, and {}, not one of its cogs, holds that id", .heard_by.as_str())]
    HeardElsewhere { cell: String, id: String, heard_by: CogId },
    /// The answers the cell gave under this id were withdrawn
    /// (`x0k:implementation/platform/runtime-answers-withdrawn`): the input
    /// is refused, and no cog of the cell hears it again.
    #[error("the answers the cell {cell} gave under {id} were withdrawn; it is refused")]
    Withdrawn { cell: String, id: String },
    /// The input is a sealed call whose request could not be sealed under
    /// its key, for the reason given: it was not taken, and no cog of the
    /// cell heard it (`x0k:implementation/platform/runtime-sealed-calls`).
    #[error("the cell {cell} took no sealed call {id}: {why}")]
    Unsealed { cell: String, id: String, why: String },
    /// The cell's cog replied that the call failed: `refused`, nothing it
    /// asked happened; `unknown`, something it asked may have.
    #[error("the cell {cell}: {failed}")]
    Failed { cell: String, failed: x0k_runtime::Failed },
    /// A withdrawal of the cell's answers was refused, by name, and nothing
    /// was withdrawn.
    #[error("the cell {cell}'s answers were not withdrawn: {why}")]
    NotWithdrawn { cell: String, why: x0k_runtime::answers_withdrawn::WithdrawRefused },
    /// The host stopped before it answered.
    #[error("the cell host stopped before it answered")]
    Stopped,
}

/// One seated cell: its cog, and the name of the program it runs.
struct Seated {
    slot: CogSlot,
    cog: CogId,
    program: String,
    /// What its cog was admitted with: each install's interface pin,
    /// operations and handler.
    installs: Vec<String>,
    /// The input its cog was admitted on.
    input: Datum,
}

/// What `installs` grant, as a seated cell compares them: each edge
/// install's interface pin, operations and handler, in order. The
/// machine's own installs, which a cell is always given, are left out.
fn granted(installs: &[Install]) -> Vec<String> {
    installs.iter().filter(|install| matches!(install.handler, HandlerRef::Edge(_))).map(|install| {
        let ops: Vec<&str> = install.ops.keys().map(|op| op.0.as_str()).collect();
        format!("{} {} {:?}", install.interface.0, ops.join(","), install.handler)
    }).collect()
}

/// Warn of each operation that a superseded cog's edge installs and its
/// successor's spell alike and that resolved otherwise than recorded: what
/// a re-seat shows and no row records.
fn warn_changed_verdicts(cell: &str, recorded: &[Install], admitted: &[Install]) {
    for before in recorded.iter().filter(|install| matches!(install.handler, HandlerRef::Edge(_))) {
        let Some(after) = admitted.iter().find(|after| after.interface == before.interface && after.handler == before.handler) else {
            continue;
        };
        for (op, recorded, admitted) in before.verdicts_changed(after) {
            tracing::warn!(cell, interface = %before.interface.0, op = %op.0, ?recorded, ?admitted, "cell.host.verdict.changed");
        }
    }
}

/// How long closing a superseded cog may take before the cell is admitted
/// again regardless: a cog that no longer runs never answers.
const SUPERSEDED_WAIT: Duration = Duration::from_secs(2);

/// How long a stopping host waits for its shell's tasks to let the journal
/// go: a commit in flight ends well within it, however loaded the disk.
const LET_GO: Duration = Duration::from_secs(30);

/// The cogs of a node's cells, on one native shell over the journal in one
/// directory.
pub struct CellHost {
    shell: Option<Arc<Shell>>,
    /// The runtime the shell lives on, when this host started it.
    runtime: Option<tokio::runtime::Runtime>,
    dir: PathBuf,
    /// Each seated cell under a lock of its own. The map's lock is held only
    /// to find or make a cell's entry, never across a wait, so one cell's
    /// admit, evolve or close never holds another cell's calls.
    cells: std::sync::Mutex<BTreeMap<String, Cell>>,
    /// Each cell's cogs before its seated one, oldest first: the cogs its
    /// seated cog stands for, so an input one of them heard is answered by
    /// it and an input another cell's cog heard is refused.
    former: std::sync::Mutex<BTreeMap<String, Vec<CogId>>>,
    /// The cogs the journal holds that are not opened yet, by cell: each
    /// opened when its cell is next seated.
    left: std::sync::Mutex<BTreeMap<String, StoredCog>>,
    /// The keys each cell's sealed calls are sealed with, by cell, bound to
    /// every cog of the cell before it is opened or asked anything.
    keys_for: Option<KeysFor>,
    /// Whether the host holds the never-journaled key: what a cell that
    /// declares never-journaled inputs is seated under. None holds no key.
    never_key: Option<NeverJournaledKey>,
    /// The journal's name, which a carried commit's cause names its turn by.
    journal_name: Arc<JournalName>,
    /// In-process compiled native cog programs keyed by program name.
    native_programs: Arc<std::sync::Mutex<BTreeMap<String, NativeProgram>>>,
    /// In-process stateful multi-turn native cog programs keyed by program name.
    native_cogs: Arc<std::sync::Mutex<BTreeMap<String, NativeCogProgram>>>,
    /// In-process admitted WebAssembly programs (used by ephemeral hosts and custom-limit loads).
    #[cfg(feature = "wasm")]
    wasm_programs: Arc<std::sync::Mutex<BTreeMap<String, WasmProgram>>>,
    /// True when backed by a pure in-memory journal with zero filesystem writes.
    in_memory: bool,
}

/// What gives the keys a cell's sealed calls are sealed with, by the
/// cell's name: none for a cell that seals nothing
/// (`x0k:implementation/platform/runtime-sealed-calls`).
pub type KeysFor = Arc<dyn Fn(&str) -> Option<Arc<dyn CallKeys>> + Send + Sync>;

/// Whether the host holds the key a cell's never-journaled inputs are
/// digested under (`x0k:implementation/malleable-runtime/never-journaled`),
/// asked at each seating, since the key is handed after the host starts.
pub type NeverJournaledKey = Arc<dyn Fn() -> bool + Send + Sync>;

/// One cell's place in the host: its seated cog, once it has one, under the
/// lock its seating and its calls take.
type Cell = Arc<Mutex<Option<Seated>>>;

/// What a fact's cause names on a host ([`CellHost::cause_turn`]).
#[derive(Debug)]
pub enum CauseTurn {
    /// The turn that wrote the fact: its journal rows, its input first,
    /// which holds the host-stamped caller.
    Turn(Vec<(x0k_runtime::ids::Position, x0k_runtime::row::Row)>),
    /// This host's turn, which the journal no longer holds a reply for.
    Gone,
    /// This host's turn, its input id too long to be named but by digest.
    Digested,
    /// Written by a journal this host doesn't hold, the id it names.
    NotHeld { journal: String },
    /// Named this host's journal, but the fact's writer is not this host's
    /// node, or the node is not yet known: a claim, not a turn of this
    /// host's.
    Claimed { writer: [u8; 32] },
    /// A carried cell's cause from before causes named their turn.
    BeforeTurns,
    /// Not a carried cell's cause.
    NoCell,
}

/// Who wrote a fact, as a host reads its cause back
/// ([`CellHost::who_wrote`]): the agent its turn's caller names, or why
/// none is named.
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum Wrote {
    /// The agent the host stamped on the turn's caller, and nothing else
    /// of the turn.
    Agent(Datum),
    /// The turn names no agent: its caller states none, or it is another
    /// cog's call, whose request that cog wrote.
    NoAgent,
    /// The record's author signature doesn't verify over the payload.
    Unverified,
    /// This host's turn, which the journal no longer holds a reply for.
    Gone,
    /// This host's turn, its input id too long to be named but by digest.
    Digested,
    /// Written by a journal this host doesn't hold, the id it names.
    NotHeld { journal: String },
    /// A claim on this host's journal by a writer that is not its node.
    Claimed { writer: [u8; 32] },
    /// A carried cell's cause from before causes named their turn.
    BeforeTurns,
    /// Not a carried cell's cause.
    NoCell,
}

impl Wrote {
    /// The answer's wire form: `{state: agent, agent} | {state: no_agent} |
    /// {state: unverified} | {state: gone} | {state: digested} | {state:
    /// not_held, journal} | {state: claimed, writer: <64 hex digits>} |
    /// {state: before_turns} | {state: no_cell}`.
    pub fn answer(&self) -> Datum {
        let state = |state: &str| object([("state", text_datum(state))]);
        match self {
            Wrote::Agent(agent) => object([("state", text_datum("agent")), ("agent", agent.clone())]),
            Wrote::NoAgent => state("no_agent"),
            Wrote::Unverified => state("unverified"),
            Wrote::Gone => state("gone"),
            Wrote::Digested => state("digested"),
            Wrote::NotHeld { journal } => object([("state", text_datum("not_held")), ("journal", text_datum(journal))]),
            Wrote::Claimed { writer } => object([("state", text_datum("claimed")), ("writer", text_datum(&hex::encode(writer)))]),
            Wrote::BeforeTurns => state("before_turns"),
            Wrote::NoCell => state("no_cell"),
        }
    }
}

/// The agent the arrival `row` states as its caller's: `{arg: {body:
/// {caller: {agent}}}}`, written by the host that took the call. An
/// arrival under an id the runtime gives a cog's own call (`invoke:`)
/// carries a request the calling cog wrote, so it names no agent.
#[cfg(feature = "x0k-spine")]
fn agent_in(row: &x0k_runtime::row::Row) -> Option<Datum> {
    use x0k_runtime::row::{Body, InputBody};
    let Body::Input(InputBody::Arrival { id, value, .. }) = &row.body else { return None };
    if id.starts_with("invoke:") {
        return None;
    }
    let field = |datum: &Datum, name: &str| match datum {
        Datum::Map(fields) => fields.get(name).cloned(),
        _ => None,
    };
    let caller = field(&field(&field(value, "arg")?, "body")?, "caller")?;
    field(&caller, "agent")
}

/// What reads a host's turns back by the id each input was given under,
/// while the host runs ([`CellHost::turns`]). It holds the host's shell
/// weakly, so a task that holds it keeps no stopped host's journal.
#[derive(Clone)]
pub struct Turns(std::sync::Weak<Shell>);

impl Turns {
    /// [`CellHost::turn`]: refused `Stopped` once the host stopped.
    pub async fn turn(&self, id: &str)
        -> Result<Option<Vec<(x0k_runtime::ids::Position, x0k_runtime::row::Row)>>, CellHostRefused> {
        let shell = self.0.upgrade().ok_or(CellHostRefused::Stopped)?;
        turn_on(&shell, id).await
    }
}

/// The turn the input given under `id` took on `shell`, as
/// [`CellHost::turn`] answers it.
async fn turn_on(shell: &Shell, id: &str)
    -> Result<Option<Vec<(x0k_runtime::ids::Position, x0k_runtime::row::Row)>>, CellHostRefused> {
    match shell.turn(id).await {
        None => Ok(None),
        Some(Ok(rows)) => Ok(Some(rows)),
        Some(Err(why)) => Err(CellHostRefused::TurnUnreadable { id: id.to_string(), why }),
    }
}

/// The name of the program `source` is, for the cell `cell`.
fn program_named(cell: &str, source: &[u8]) -> String {
    format!("{CELL_PROGRAM}{cell}@{}", blake3::hash(source).to_hex())
}

/// Where the source a program's name carries is kept under `dir`.
fn source_path(dir: &Path, program: &str) -> Option<PathBuf> {
    let (_, hash) = program.strip_prefix(CELL_PROGRAM)?.rsplit_once('@')?;
    hash.bytes().all(|byte| byte.is_ascii_hexdigit()).then(|| dir.join("programs").join(format!("{hash}.gls")))
}

/// A cell's cog as the journal holds it: its execution, the program its
/// last admit or evolve row names, what its installs grant, and the input
/// it was admitted on.
type StoredCog = (CogId, String, Vec<String>, Datum);

/// The cog `stored` names, opened on `shell` and seated as the journal holds it.
async fn opened_stored(shell: &Shell, (cog, program, installs, input): StoredCog) -> Result<Seated, CellHostRefused> {
    let slot = shell.open(cog.clone(), Budget::default()).await.map_err(CellHostRefused::Machine)?;
    Ok(Seated { slot, cog, program, installs, input })
}

/// The cells a journal's rows hold that have not ended, each by name; and
/// every cell's execution that has ended.
fn stored(rows: &[x0k_journal::Recorded<x0k_runtime::row::Row>])
    -> (BTreeMap<String, StoredCog>, Vec<(String, CogId)>) {
    let mut names: BTreeMap<CogId, String> = BTreeMap::new();
    let mut cells: BTreeMap<String, StoredCog> = BTreeMap::new();
    let mut ended = Vec::new();
    for recorded in rows {
        let execution = &recorded.execution;
        match &recorded.row.body {
            Body::Admit(admit) if admit.program.starts_with(CELL_PROGRAM) => {
                names.insert(execution.clone(), admit.nonce.clone());
                cells.insert(admit.nonce.clone(),
                    (execution.clone(), admit.program.clone(), granted(&admit.installs), admit.input.clone()));
            }
            Body::Evolve(Datum::Map(evolved)) => {
                let (Some(name), Some(Datum::Text(program))) = (names.get(execution), evolved.get("program")) else {
                    continue;
                };
                if let Some(held) = cells.get_mut(name).filter(|held| held.0 == *execution) {
                    held.1 = program.clone();
                }
            }
            Body::Terminal(_) => {
                if let Some(name) = names.remove(execution) {
                    // A superseded cog may end after its cell was admitted again.
                    if cells.get(&name).is_some_and(|held| held.0 == *execution) {
                        cells.remove(&name);
                    }
                    ended.push((name, execution.clone()));
                }
            }
            _ => {}
        }
    }
    (cells, ended)
}

/// Evolve the seated cell `name`, whose installs are the ones it needs, to
/// `program` when it runs another.
async fn evolve_seated(seated: &mut Seated, name: &str, program: String, shell: &Shell) -> Result<CogId, CellHostRefused> {
    if seated.program != program {
        // The cog may still be on its way back to its receive from a call.
        let mut taken = false;
        for _ in 0..400 {
            if shell.evolve(seated.slot, &program).await.is_ok() {
                taken = true;
                break;
            }
            tokio::time::sleep(Duration::from_millis(5)).await;
        }
        if !taken {
            return Err(CellHostRefused::NotEvolved(name.to_string()));
        }
        seated.program = program;
    }
    Ok(seated.cog.clone())
}

impl CellHost {
    /// What finds a cell's program by its name: the source kept under
    /// `dir`, compiled on the worker that asks.
    #[cfg(feature = "plan")]
    pub fn finder(dir: &Path) -> Finder<PlanProgram> {
        let dir = dir.to_path_buf();
        Arc::new(move || {
            let dir = dir.clone();
            let find: Find<PlanProgram> = Box::new(move |name| {
                let kept = source_path(&dir, name)?;
                let Ok(source) = std::fs::read_to_string(&kept) else {
                    // No source is kept under the name: the cell is carried.
                    let seed = x0k_plan::seed::read_seed_file(&kept.with_extension("seed")).ok()?;
                    return match carried(&seed) {
                        Ok(program) => Some(program),
                        Err(why) => {
                            tracing::warn!(program = name, %why, "cell.host.program.uncarried");
                            None
                        }
                    };
                };
                match compile_cell(&source, "Cell") {
                    Ok(program) => Some(program),
                    Err(why) => {
                        tracing::warn!(program = name, ?why, "cell.host.program.uncompiled");
                        None
                    }
                }
            });
            find
        })
    }

    /// Multi-runtime finder resolving in-process native programs, persisted
    /// WebAssembly modules (`.wasm` + `.metering`), Gallowglass `.gls` sources,
    /// and carried `.seed` programs under `dir`.
    pub fn cell_finder(
        dir: &Path,
        native_programs: Arc<std::sync::Mutex<BTreeMap<String, NativeProgram>>>,
        native_cogs: Arc<std::sync::Mutex<BTreeMap<String, NativeCogProgram>>>,
    ) -> Finder<CellProgram> {
        Self::cell_finder_with_wasm(
            dir,
            native_programs,
            native_cogs,
            #[cfg(feature = "wasm")]
            Arc::default(),
        )
    }

    fn cell_finder_with_wasm(
        dir: &Path,
        native_programs: Arc<std::sync::Mutex<BTreeMap<String, NativeProgram>>>,
        native_cogs: Arc<std::sync::Mutex<BTreeMap<String, NativeCogProgram>>>,
        #[cfg(feature = "wasm")]
        wasm_programs: Arc<std::sync::Mutex<BTreeMap<String, WasmProgram>>>,
    ) -> Finder<CellProgram> {
        let dir = dir.to_path_buf();
        Arc::new(move || {
            let dir = dir.clone();
            let native_programs = Arc::clone(&native_programs);
            let native_cogs = Arc::clone(&native_cogs);
            #[cfg(feature = "wasm")]
            let wasm_programs = Arc::clone(&wasm_programs);
            let find: Find<CellProgram> = Box::new(move |name| {
                if let Some(cog) = native_cogs
                    .lock()
                    .unwrap_or_else(std::sync::PoisonError::into_inner)
                    .get(name)
                    .cloned()
                {
                    return Some(CellProgram::NativeCog(cog));
                }
                #[cfg(feature = "wasm")]
                if let Some(wasm) = wasm_programs
                    .lock()
                    .unwrap_or_else(std::sync::PoisonError::into_inner)
                    .get(name)
                    .cloned()
                {
                    return Some(CellProgram::Wasm(wasm));
                }
                if let Some(native) = native_programs
                    .lock()
                    .unwrap_or_else(std::sync::PoisonError::into_inner)
                    .get(name)
                    .cloned()
                {
                    return Some(CellProgram::Native(native));
                }
                let kept = source_path(&dir, name)?;
                #[cfg(feature = "wasm")]
                {
                    let wasm_path = kept.with_extension("wasm");
                    if let Ok(bytes) = std::fs::read(&wasm_path) {
                        let metering = match std::fs::read_to_string(kept.with_extension("metering"))
                            .ok()
                            .as_deref()
                            .map(str::trim)
                        {
                            Some("epoch") => Metering::Epoch,
                            _ => Metering::Fuel,
                        };
                        return match WasmProgram::from_bytes_with_metering(&bytes, metering) {
                            Ok(program) => Some(CellProgram::Wasm(program)),
                            Err(why) => {
                                tracing::warn!(program = name, why = %why.0, "cell.host.program.uncompiled_wasm");
                                None
                            }
                        };
                    }
                }
                #[cfg(feature = "plan")]
                {
                    let Ok(source) = std::fs::read_to_string(&kept) else {
                        let seed = x0k_plan::seed::read_seed_file(&kept.with_extension("seed")).ok()?;
                        return match carried(&seed) {
                            Ok(program) => Some(CellProgram::Plan(program)),
                            Err(why) => {
                                tracing::warn!(program = name, %why, "cell.host.program.uncarried");
                                None
                            }
                        };
                    };
                    match compile_cell(&source, "Cell") {
                        Ok(program) => Some(CellProgram::Plan(program)),
                        Err(why) => {
                            tracing::warn!(program = name, ?why, "cell.host.program.uncompiled");
                            None
                        }
                    }
                }
                #[cfg(not(feature = "plan"))]
                {
                    let _ = kept;
                    None
                }
            });
            find
        })
    }

    /// Start a host over `dir` on a shell and a runtime of its own, its
    /// cells' installs answered by `edges`, by artifact. As [`CellHost::over`],
    /// the cog of a cell the journal holds is opened when the cell is next
    /// seated, and every cell's ended cog at once.
    pub async fn start(dir: &Path, edges: BTreeMap<String, Arc<dyn EdgeHandler>>) -> Result<CellHost, CellHostRefused> {
        CellHost::start_keyed(dir, edges, None).await
    }

    /// [`CellHost::start`], each cell's sealed calls sealed with the keys
    /// `keys_for` gives for it: bound to each of its cogs before the cog is
    /// opened, so a resume opens the turn it replays.
    pub async fn start_keyed(dir: &Path, edges: BTreeMap<String, Arc<dyn EdgeHandler>>, keys_for: Option<KeysFor>)
        -> Result<CellHost, CellHostRefused> {
        std::fs::create_dir_all(dir)?;
        let journal = dir.join("journal.x0kj");
        let rows: Vec<x0k_journal::Recorded<x0k_runtime::row::Row>> = match journal.exists() {
            true => MachineJournal::read_existing_as(&journal)?.into_iter()
                .filter_map(|recorded| machine_row(recorded).ok()).collect(),
            false => Vec::new(),
        };
        let store = Arc::new(MachineJournal::open_as(&journal)?);
        let native_programs: Arc<std::sync::Mutex<BTreeMap<String, NativeProgram>>> = Arc::default();
        let native_cogs: Arc<std::sync::Mutex<BTreeMap<String, NativeCogProgram>>> = Arc::default();
        #[cfg(feature = "wasm")]
        let wasm_programs: Arc<std::sync::Mutex<BTreeMap<String, WasmProgram>>> = Arc::default();
        let finder = CellHost::cell_finder_with_wasm(
            dir,
            Arc::clone(&native_programs),
            Arc::clone(&native_cogs),
            #[cfg(feature = "wasm")]
            Arc::clone(&wasm_programs),
        );
        let make: Arc<Make<CellAdapter>> = Arc::new(move || (CellAdapter::default(), finder()));
        let runtime = tokio::runtime::Builder::new_multi_thread().worker_threads(2).thread_name("x0k-cell-host")
            .enable_all().build()?;
        let shell = {
            let _on = runtime.enter();
            Arc::new(Shell::start(store, CellAdapter::default().caps(), 1, make, edges))
        };
        let mut host = CellHost::over_keyed(shell, &rows, dir, keys_for).await?;
        host.native_programs = native_programs;
        host.native_cogs = native_cogs;
        #[cfg(feature = "wasm")]
        {
            host.wasm_programs = wasm_programs;
        }
        host.runtime = Some(runtime);
        Ok(host)
    }

    /// Start a pure in-memory host backed by `MachineJournal::in_memory()` with
    /// zero filesystem I/O (suitable for ephemeral or read-only-sandboxed hosts).
    pub async fn start_in_memory(
        edges: BTreeMap<String, Arc<dyn EdgeHandler>>,
        keys_for: Option<KeysFor>,
    ) -> Result<CellHost, CellHostRefused> {
        let store = Arc::new(MachineJournal::in_memory());
        let native_programs: Arc<std::sync::Mutex<BTreeMap<String, NativeProgram>>> = Arc::default();
        let native_cogs: Arc<std::sync::Mutex<BTreeMap<String, NativeCogProgram>>> = Arc::default();
        #[cfg(feature = "wasm")]
        let wasm_programs: Arc<std::sync::Mutex<BTreeMap<String, WasmProgram>>> = Arc::default();
        let finder = CellHost::cell_finder_with_wasm(
            Path::new(""),
            Arc::clone(&native_programs),
            Arc::clone(&native_cogs),
            #[cfg(feature = "wasm")]
            Arc::clone(&wasm_programs),
        );
        let make: Arc<Make<CellAdapter>> = Arc::new(move || (CellAdapter::default(), finder()));
        let runtime = tokio::runtime::Builder::new_multi_thread()
            .worker_threads(2)
            .thread_name("x0k-cell-host-mem")
            .enable_all()
            .build()?;
        let shell = {
            let _on = runtime.enter();
            Arc::new(Shell::start(store, CellAdapter::default().caps(), 1, make, edges))
        };
        Ok(CellHost {
            shell: Some(shell),
            runtime: Some(runtime),
            dir: PathBuf::new(),
            cells: std::sync::Mutex::new(BTreeMap::new()),
            former: std::sync::Mutex::new(BTreeMap::new()),
            left: std::sync::Mutex::new(BTreeMap::new()),
            keys_for,
            never_key: None,
            journal_name: JournalName::in_memory()?,
            native_programs,
            native_cogs,
            #[cfg(feature = "wasm")]
            wasm_programs,
            in_memory: true,
        })
    }

    /// A host of the cells on `shell`, a machine other hosts may share,
    /// whose workers find a cell's program with what [`CellHost::finder`]
    /// made for `dir` and whose edges answer the cells' installs. `rows` are
    /// what the journal held before the shell started; the cog of every cell
    /// in them that has not ended is opened when the cell is next seated,
    /// under the program it last ran. Every cell's cog that has ended is
    /// opened at once, and stands ended before the host answers anything,
    /// so an input one heard is answered by it.
    pub async fn over(shell: Arc<Shell>, rows: &[x0k_journal::Recorded<x0k_runtime::row::Row>], dir: &Path)
        -> Result<CellHost, CellHostRefused> {
        CellHost::over_keyed(shell, rows, dir, None).await
    }

    /// [`CellHost::over`], each cell's sealed calls sealed with the keys
    /// `keys_for` gives for it.
    pub async fn over_keyed(shell: Arc<Shell>, rows: &[x0k_journal::Recorded<x0k_runtime::row::Row>], dir: &Path,
        keys_for: Option<KeysFor>) -> Result<CellHost, CellHostRefused> {
        std::fs::create_dir_all(dir.join("programs"))?;
        let (cells, ended) = stored(rows);
        let bind = |name: &str, cog: &CogId| {
            if let Some(keys) = keys_for.as_ref().and_then(|keys_for| keys_for(name)) {
                shell.bind_keys(cog, keys);
            }
        };
        let mut former: BTreeMap<String, Vec<CogId>> = BTreeMap::new();
        for (name, cog) in ended {
            bind(&name, &cog);
            let slot = shell.open(cog.clone(), Budget::default()).await.map_err(CellHostRefused::Machine)?;
            shell.ended(slot).await;
            former.entry(name).or_default().push(cog);
        }
        Ok(CellHost { shell: Some(shell), runtime: None, dir: dir.to_path_buf(), cells: std::sync::Mutex::new(BTreeMap::new()),
            former: std::sync::Mutex::new(former), left: std::sync::Mutex::new(cells), keys_for, never_key: None,
            journal_name: JournalName::open(dir)?, native_programs: Arc::default(), native_cogs: Arc::default(),
            #[cfg(feature = "wasm")]
            wasm_programs: Arc::default(),
            in_memory: false })
    }

    /// This host, holding the never-journaled key whenever `never_key`
    /// says so. A host made without one holds no key.
    pub fn with_never_journaled_key(mut self, never_key: NeverJournaledKey) -> CellHost {
        self.never_key = Some(never_key);
        self
    }

    /// Whether this host may seat the cell `name`, which declares
    /// `declared`: refused [`CellHostRefused::NotIncarnated`] when the cell
    /// declares a never-journaled input and the host holds no key, since
    /// every digest its cog journals is taken under the key. Every seating
    /// asks this before it keeps, opens or admits anything, so a refused one
    /// writes no row; an embedder asks it before it moves anything for one.
    pub fn may_seat(&self, name: &str, declared: &NeverJournaled) -> Result<(), CellHostRefused> {
        if declared.any() && !self.never_key.as_ref().is_some_and(|held| held()) {
            tracing::info!(cell = name, "cell.host.unkeyed_refused");
            return Err(CellHostRefused::NotIncarnated { cell: name.to_string() });
        }
        Ok(())
    }

    /// Open the cell `name`'s cog the journal holds, when it is not opened
    /// yet and the cell holds none, its keys bound first.
    async fn opened_left(&self, name: &str, seated: &mut Option<Seated>, shell: &Shell) -> Result<(), CellHostRefused> {
        let left = self.left.lock().unwrap_or_else(std::sync::PoisonError::into_inner).get(name).cloned();
        let Some(stored) = left.filter(|_| seated.is_none()) else { return Ok(()) };
        if let Some(keys) = self.keys_for.as_ref().and_then(|keys_for| keys_for(name)) {
            shell.bind_keys(&stored.0, keys);
        }
        tracing::debug!(cell = name, "cell.host.opened_at_seating");
        *seated = Some(opened_stored(shell, stored).await?);
        self.left.lock().unwrap_or_else(std::sync::PoisonError::into_inner).remove(name);
        Ok(())
    }

    fn held(&self) -> Result<Arc<Shell>, CellHostRefused> {
        self.shell.clone().ok_or(CellHostRefused::Stopped)
    }

    /// The directory this host keeps its journal and its programs under.
    pub fn dir(&self) -> &Path {
        &self.dir
    }

    /// Mount `edge` on the shell as the artifact `artifact`: what answers
    /// an install naming it, for a cell seated after this.
    pub fn mount(&self, artifact: &str, edge: Arc<dyn EdgeHandler>) -> Result<(), CellHostRefused> {
        self.held()?.mount(artifact, edge);
        Ok(())
    }

    /// Seat the cell `name`, which declares `declared`: its cog runs the
    /// program `source` is, with `installs`. A cell the journal holds none
    /// of is admitted; one that runs another source is evolved to this one
    /// at its receive. A cell this host may not seat ([`Self::may_seat`]) is
    /// refused before anything is kept, opened or admitted.
    #[cfg(feature = "plan")]
    pub async fn seat(&self, name: &str, source: &str, declared: &NeverJournaled, installs: Vec<Install>)
        -> Result<CogId, CellHostRefused> {
        if !names_a_cell(name) {
            return Err(CellHostRefused::Unnamable(name.to_string()));
        }
        self.may_seat(name, declared)?;
        let program = program_named(name, source.as_bytes());
        let kept = source_path(&self.dir, &program).ok_or_else(|| CellHostRefused::NotSeated(name.to_string()))?;
        if !kept.exists() {
            compile_cell(source, "Cell").map_err(|why| CellHostRefused::Program { cell: name.to_string(), why })?;
            std::fs::write(&kept, source)?;
        }
        self.seat_as(name, program, installs, false, Datum::Null).await
    }

    /// Seat the cell `name` as a carried cell: its cog runs the carrier
    /// over the fold `seed` loads to
    /// (`x0k:implementation/platform/cell-carrier`), with `installs`, of
    /// which the first answers the carrier's `Fold` interface. The seed is
    /// kept and named as a source is. A carrier's receive carries no state,
    /// since a carried cell keeps its state in the store, so a cell seated
    /// from another seed is not evolved: its cog is superseded, as one
    /// seated with other installs is, and the new seed's cog admitted.
    #[cfg(feature = "plan")]
    pub async fn seat_carried(&self, name: &str, seed: &[u8], declared: &NeverJournaled, installs: Vec<Install>)
        -> Result<CogId, CellHostRefused> {
        self.seat_carried_from(name, seed, Datum::Null, declared, installs).await
    }

    /// Seat the cell `name` as a carried cell admitted on `input`, the
    /// record it left behind sealed (`cell-substrate` §6). A cog admitted
    /// on another input is superseded, as one with other installs is, and
    /// one admitted on this input is found again.
    #[cfg(feature = "plan")]
    pub async fn seat_carried_from(&self, name: &str, seed: &[u8], input: Datum, declared: &NeverJournaled, installs: Vec<Install>)
        -> Result<CogId, CellHostRefused> {
        if !names_a_cell(name) {
            return Err(CellHostRefused::Unnamable(name.to_string()));
        }
        self.may_seat(name, declared)?;
        let program = self.kept_carried(name, seed)?;
        self.seat_as(name, program, installs, true, input).await
    }

    /// Seat a WebAssembly cog module for cell `name` with optional SHA-256 pinning
    /// and explicit [`Metering`] (`Fuel` or `Epoch`). Replaces any previously seated
    /// module for `name` cleanly (hot-swap).
    #[cfg(feature = "wasm")]
    pub async fn seat_wasm(
        &self,
        name: &str,
        wasm_bytes: &[u8],
        expected_sha256: Option<&str>,
        metering: Metering,
        declared: &NeverJournaled,
        installs: Vec<Install>,
    ) -> Result<CogId, CellHostRefused> {
        self.seat_wasm_with_config(
            name,
            wasm_bytes,
            expected_sha256,
            metering,
            WasmEngineMode::default_for_host(),
            WasmLimits::default(),
            declared,
            installs,
        )
        .await
    }

    /// Seat a WebAssembly cog module with explicit [`WasmEngineMode`] and [`WasmLimits`].
    /// In in-memory mode, holds the compiled module purely in RAM with zero disk writes.
    #[cfg(feature = "wasm")]
    #[allow(clippy::too_many_arguments)]
    pub async fn seat_wasm_with_config(
        &self,
        name: &str,
        wasm_bytes: &[u8],
        expected_sha256: Option<&str>,
        metering: Metering,
        engine_mode: WasmEngineMode,
        limits: WasmLimits,
        declared: &NeverJournaled,
        installs: Vec<Install>,
    ) -> Result<CogId, CellHostRefused> {
        use sha2::{Digest, Sha256};
        if !names_a_cell(name) {
            return Err(CellHostRefused::Unnamable(name.to_string()));
        }
        self.may_seat(name, declared)?;
        if let Some(expected) = expected_sha256 {
            let actual = hex::encode(Sha256::digest(wasm_bytes));
            if !actual.eq_ignore_ascii_case(expected) {
                return Err(CellHostRefused::HashMismatch {
                    cell: name.to_string(),
                    expected: expected.to_string(),
                    actual,
                });
            }
        }
        // Admit and validate before storing (import-free, size bounds, exports, custom limits/engine).
        let admitted = WasmProgram::from_bytes_with_config(wasm_bytes, metering, engine_mode, limits)
            .map_err(|why| CellHostRefused::Wasm { cell: name.to_string(), why: why.0 })?;
        let metering_tag: &[u8] = match metering {
            Metering::Fuel => b"wasm:fuel:",
            Metering::Epoch => b"wasm:epoch:",
        };
        let mut tagged = Vec::with_capacity(metering_tag.len() + wasm_bytes.len());
        tagged.extend_from_slice(metering_tag);
        tagged.extend_from_slice(wasm_bytes);
        let program = program_named(name, &tagged);
        self.wasm_programs
            .lock()
            .unwrap_or_else(std::sync::PoisonError::into_inner)
            .insert(program.clone(), admitted);
        if !self.in_memory {
            let kept = source_path(&self.dir, &program).ok_or_else(|| CellHostRefused::NotSeated(name.to_string()))?;
            let wasm_path = kept.with_extension("wasm");
            if !wasm_path.exists() {
                std::fs::write(&wasm_path, wasm_bytes)?;
                let m = match metering {
                    Metering::Fuel => "fuel",
                    Metering::Epoch => "epoch",
                };
                std::fs::write(kept.with_extension("metering"), m)?;
            }
        }
        self.seat_as(name, program, installs, true, Datum::Null).await
    }

    /// Seat a compiled-in native cog for cell `name` under `version_tag`.
    pub async fn seat_native(
        &self,
        name: &str,
        version_tag: &str,
        program_impl: NativeProgram,
        declared: &NeverJournaled,
        installs: Vec<Install>,
    ) -> Result<CogId, CellHostRefused> {
        if !names_a_cell(name) {
            return Err(CellHostRefused::Unnamable(name.to_string()));
        }
        self.may_seat(name, declared)?;
        let program = program_named(name, format!("native:{version_tag}").as_bytes());
        self.native_programs
            .lock()
            .unwrap_or_else(std::sync::PoisonError::into_inner)
            .insert(program.clone(), program_impl);
        self.seat_as(name, program, installs, true, Datum::Null).await
    }

    /// Seat a stateful multi-turn compiled-in native cog for cell `name` under `version_tag`.
    pub async fn seat_native_cog(
        &self,
        name: &str,
        version_tag: &str,
        program_impl: NativeCogProgram,
        declared: &NeverJournaled,
        installs: Vec<Install>,
    ) -> Result<CogId, CellHostRefused> {
        if !names_a_cell(name) {
            return Err(CellHostRefused::Unnamable(name.to_string()));
        }
        self.may_seat(name, declared)?;
        let program = program_named(name, format!("native-cog:{version_tag}").as_bytes());
        self.native_cogs
            .lock()
            .unwrap_or_else(std::sync::PoisonError::into_inner)
            .insert(program.clone(), program_impl);
        self.seat_as(name, program, installs, true, Datum::Null).await
    }

    /// Unseat cell `name`, ending its active cog cleanly if seated.
    pub async fn unseat(&self, name: &str) -> Result<bool, CellHostRefused> {
        let shell = self.held()?;
        let Some(cell) = self.cell(name, false) else {
            return Ok(false);
        };
        let mut seated = cell.lock().await;
        let Some(active) = seated.take() else {
            return Ok(false);
        };
        self.former
            .lock()
            .unwrap_or_else(std::sync::PoisonError::into_inner)
            .entry(name.to_string())
            .or_default()
            .push(active.cog);
        let _ = tokio::time::timeout(SUPERSEDED_WAIT, shell.end(active.slot, "unseated")).await;
        Ok(true)
    }

    /// The program the cell `name` is carried under from `seed`, kept: the
    /// name of what a seating runs, or why the seed is no program. A caller
    /// that moves anything for a seating asks this first, so a seed that does
    /// not load has moved nothing.
    #[cfg(feature = "plan")]
    pub fn kept_carried(&self, name: &str, seed: &[u8]) -> Result<String, CellHostRefused> {
        if !names_a_cell(name) {
            return Err(CellHostRefused::Unnamable(name.to_string()));
        }
        let program = program_named(name, seed);
        let kept = source_path(&self.dir, &program).ok_or_else(|| CellHostRefused::NotSeated(name.to_string()))?
            .with_extension("seed");
        if !kept.exists() {
            carried(seed).map_err(|why| CellHostRefused::Carried { cell: name.to_string(), why })?;
            std::fs::write(&kept, seed)?;
        }
        Ok(program)
    }

    /// End the cell `name`'s cog as moved to `successor`, the journal and cog
    /// its cell goes on in: its terminal row names it, and the ended cog
    /// stays among the cell's former ones, so an input it heard is still
    /// answered by it. `false` when this host holds no cog of the cell.
    pub async fn end_moved(&self, name: &str, successor: &str) -> Result<bool, CellHostRefused> {
        let shell = self.held()?;
        let Some(cell) = self.cell(name, false) else { return Ok(false) };
        let mut seated = cell.lock().await;
        let Some(moved) = seated.take() else { return Ok(false) };
        self.former.lock().unwrap_or_else(std::sync::PoisonError::into_inner)
            .entry(name.to_string()).or_default().push(moved.cog.clone());
        let _ = tokio::time::timeout(SUPERSEDED_WAIT, shell.end(moved.slot, &format!("moved: {successor}"))).await;
        Ok(true)
    }

    /// How many of the cell `name`'s cogs have ended: how many times at
    /// most a seating of it can be [`CellHostRefused::EndedBefore`].
    pub fn ended_cogs(&self, name: &str) -> usize {
        self.former.lock().unwrap_or_else(std::sync::PoisonError::into_inner).get(name).map_or(0, Vec::len)
    }

    /// The cell `name`'s place in the host, made when `make` says so. The
    /// map's lock is let go before anyone waits on the cell's own.
    fn cell(&self, name: &str, make: bool) -> Option<Cell> {
        let mut cells = self.cells.lock().unwrap_or_else(std::sync::PoisonError::into_inner);
        match make {
            true => Some(cells.entry(name.to_string()).or_default().clone()),
            false => cells.get(name).cloned(),
        }
    }

    /// Seat the cell `name` under the program named `program`, which the
    /// host keeps: admitted when the journal holds none of it, admitted
    /// again when its cog holds other installs, and, when it runs another
    /// program, evolved, or admitted again when its receive is `stateless`.
    /// A cog is never admitted twice: when the one it would be admitted as
    /// is one of the cell's ended cogs, the seating is refused
    /// [`CellHostRefused::EndedBefore`] and the cell holds no cog until a
    /// seating under other installs. The waits hold only this cell.
    async fn seat_as(&self, name: &str, program: String, installs: Vec<Install>, stateless: bool, input: Datum)
        -> Result<CogId, CellHostRefused> {
        let shell = self.held()?;
        let Some(cell) = self.cell(name, true) else { return Err(CellHostRefused::NotSeated(name.to_string())) };
        let mut seated = cell.lock().await;
        // The cell's journaled cog is opened now, and seated as one open all along.
        self.opened_left(name, &mut seated, &shell).await?;
        let wanted = granted(&installs);
        let superseded = match seated.as_mut() {
            None => None,
            Some(seated) if seated.installs != wanted || seated.input != input => Some(seated.slot),
            Some(seated) if stateless && seated.program != program => Some(seated.slot),
            Some(seated) => return evolve_seated(seated, name, program, &shell).await,
        };
        if let (Some(_), Some(replaced)) = (superseded, seated.as_ref()) {
            self.former.lock().unwrap_or_else(std::sync::PoisonError::into_inner)
                .entry(name.to_string()).or_default().push(replaced.cog.clone());
        }
        let recorded = match superseded {
            Some(old) => shell.installs(old).await,
            None => Vec::new(),
        };
        if let Some(old) = superseded {
            let _ = tokio::time::timeout(SUPERSEDED_WAIT, shell.end(old, "superseded")).await;
        }
        // A carried cell's carrier holds nothing past its input wherever no
        // call of it is under way, and says so at its admission.
        let spec = CogSpec { rests_on_input: stateless, ..cell_spec_admitted(&program, name, input.clone(), installs) };
        let slot = match shell.admit(spec).await {
            Ok(slot) => slot,
            Err(AdmitRefused::Running(cog)) if self.former.lock().unwrap_or_else(std::sync::PoisonError::into_inner)
                .get(name).is_some_and(|ended| ended.contains(&cog)) => {
                *seated = None;
                return Err(CellHostRefused::EndedBefore { cell: name.to_string(), cog });
            }
            Err(refused) => return Err(CellHostRefused::Machine(refused)),
        };
        if !recorded.is_empty() {
            warn_changed_verdicts(name, &recorded, &shell.installs(slot).await);
        }
        let cog = shell.cog_id(slot).await.ok_or_else(|| CellHostRefused::NotAdmitted(name.to_string()))?;
        if let Some(keys) = self.keys_for.as_ref().and_then(|keys_for| keys_for(name)) {
            shell.bind_keys(&cog, keys);
        }
        *seated = Some(Seated { slot, cog: cog.clone(), program, installs: wanted, input });
        Ok(cog)
    }

    /// Give the seated cell `name` the verb `entry` with `body` as an input
    /// under the caller's `id`, waiting at most `within`: what its cog
    /// replied. Past the deadline it is answered `TimedOut`: the input's
    /// outcome is unknown, and given again under `id` it is answered the
    /// reply the cog gives it, if the cog replies.
    pub async fn input(&self, name: &str, id: &str, entry: &str, body: Datum, class: InputClass, within: Duration)
        -> Result<Datum, CellHostRefused> {
        self.asked(name, id, object([("entry", text_datum(entry)), ("body", body)]), class, within, false).await.0
    }

    /// [`Self::input`], for a sealed call: its request and every row of its
    /// turn are sealed under its key with the keys the host was given for
    /// the cell, and a request they refuse is refused
    /// [`CellHostRefused::Unsealed`], never taken
    /// (`x0k:implementation/platform/runtime-sealed-calls`).
    pub async fn sealed_input(&self, name: &str, id: &str, entry: &str, body: Datum, class: InputClass, within: Duration)
        -> Result<Datum, CellHostRefused> {
        self.asked(name, id, object([("entry", text_datum(entry)), ("body", body)]), class, within, true).await.0
    }

    /// [`Self::input`], with the verb's read declaration `reads`
    /// (`{set, keys}`) beside its body: a carried cell's carrier binds the
    /// declared reads into the body before its fold sees it, and the fold
    /// never sees the declaration itself.
    pub async fn input_reading(&self, name: &str, id: &str, entry: &str, body: Datum, reads: Datum,
        class: InputClass, within: Duration) -> Result<Datum, CellHostRefused> {
        let verb = object([("entry", text_datum(entry)), ("body", body), ("reads", reads)]);
        self.asked(name, id, verb, class, within, false).await.0
    }

    /// [`Self::input`], or [`Self::input_reading`] when `reads` declares the
    /// verb's reads, and where its turn spent its time in the shell, told
    /// whenever the turn settled its outcome.
    #[allow(clippy::too_many_arguments)]
    pub async fn clocked_input(&self, name: &str, id: &str, entry: &str, body: Datum, reads: Option<Datum>,
        class: InputClass, within: Duration) -> (Result<Datum, CellHostRefused>, Option<TurnSpent>) {
        let verb = match reads {
            Some(reads) => object([("entry", text_datum(entry)), ("body", body), ("reads", reads)]),
            None => object([("entry", text_datum(entry)), ("body", body)]),
        };
        self.asked(name, id, verb, class, within, false).await
    }

    async fn asked(&self, name: &str, id: &str, verb: Datum, class: InputClass, within: Duration, sealed: bool)
        -> (Result<Datum, CellHostRefused>, Option<TurnSpent>) {
        // A read's call is marked, so a carried cell's carrier asks each of
        // its requests as a query (`x0k:implementation/platform/cell-carrier`).
        let verb = match (verb, class) {
            (Datum::Map(mut call), InputClass::Read) => {
                call.insert("query".to_string(), Datum::Bool(true));
                Datum::Map(call)
            }
            (verb, _) => verb,
        };
        let serving = async {
            let shell = self.held()?;
            let cell = self.cell(name, false).ok_or_else(|| CellHostRefused::NotSeated(name.to_string()))?;
            // The former cogs under the cell's lock: a seating that holds it has
            // moved its old cog among them before they are read.
            let seated = cell.lock().await;
            let cog = seated.as_ref().map(|seated| seated.cog.clone()).ok_or_else(|| CellHostRefused::NotSeated(name.to_string()))?;
            let family = self.former.lock().unwrap_or_else(std::sync::PoisonError::into_inner).get(name).cloned().unwrap_or_default();
            Ok::<_, CellHostRefused>((shell, cog, family))
        };
        let (shell, cog, family) = match serving.await {
            Ok(serving) => serving,
            Err(refused) => return (Err(refused), None),
        };
        let (asked, spent) = shell.clocked_input_of_family(&cog, id, verb, class, within, family, sealed).await;
        let asked = asked.map_err(|unanswered| match unanswered {
            NoOutcome::TimedOut(after) => CellHostRefused::TimedOut { cell: name.to_string(), after },
            NoOutcome::Stopped => CellHostRefused::Stopped,
            NoOutcome::Ended(ended) => CellHostRefused::EndedBeforeReplying { cell: name.to_string(), ended },
            NoOutcome::CogStopped(why) => CellHostRefused::CogStopped { cell: name.to_string(), why },
            NoOutcome::ReplyUnreadable(why) => CellHostRefused::ReplyUnreadable { cell: name.to_string(), why },
            NoOutcome::HeardElsewhere { id, heard_by, .. } =>
                CellHostRefused::HeardElsewhere { cell: name.to_string(), id, heard_by },
            NoOutcome::Withdrawn(id) => CellHostRefused::Withdrawn { cell: name.to_string(), id },
            NoOutcome::Unsealed { id, why } => CellHostRefused::Unsealed { cell: name.to_string(), id, why },
            NoOutcome::Failed(failed) => CellHostRefused::Failed { cell: name.to_string(), failed },
        });
        (asked, spent)
    }

    /// Withdraw the answers the cell `name` gave under each of `ids`, from
    /// whichever of its cogs, seated or former, heard it: no caller is
    /// answered them again and no effect of their turns is performed again.
    /// The journal is append-only, so what a call that was not sealed held
    /// stays in it (`x0k:implementation/platform/runtime-answers-withdrawn`);
    /// a sealed call's key is destroyed before this answers.
    pub async fn withdraw_answers(&self, name: &str, ids: &[String]) -> Result<(), CellHostRefused> {
        let shell = self.held()?;
        // The cell's lock first: a seating that holds it has moved its old
        // cog among the former ones before they are read.
        let cell = self.cell(name, false);
        let seated = match &cell {
            Some(cell) => Some(cell.lock().await),
            None => None,
        };
        let mut cogs = self.former.lock().unwrap_or_else(std::sync::PoisonError::into_inner).get(name).cloned().unwrap_or_default();
        cogs.extend(seated.as_ref().and_then(|seated| seated.as_ref().map(|seated| seated.cog.clone())));
        drop(seated);
        shell.withdraw_answers(cogs, ids.to_vec()).await
            .map_err(|why| CellHostRefused::NotWithdrawn { cell: name.to_string(), why })
    }

    /// The journal rows of the turn a cell's cog took for the input given
    /// under `id`, each at its position, from its arrival through its reply; `None` while no cog
    /// has replied to it. The journal is the one record of what an input
    /// did, so what a call wrote is read here by the id it was given under.
    pub async fn turn(&self, id: &str)
        -> Result<Option<Vec<(x0k_runtime::ids::Position, x0k_runtime::row::Row)>>, CellHostRefused> {
        let shell = self.held()?;
        turn_on(&shell, id).await
    }

    /// The arrival of the call whose turn issued the effect `cog` first
    /// issued at `first`, at its position: the request the cog heard, the
    /// host-stamped `from` among it. `None` for an effect no call's turn
    /// issued ("Which call an effect was issued for").
    pub async fn call_of(&self, cog: &CogId, first: x0k_runtime::ids::Position)
        -> Result<Option<(x0k_runtime::ids::Position, x0k_runtime::row::Row)>, CellHostRefused> {
        let shell = self.held()?;
        shell.call_of(cog, first).await.transpose()
            .map_err(|why| CellHostRefused::ArrivalUnreadable { cog: cog.clone(), first, why })
    }

    /// The journal's name, which a carried commit's cause names its turn by
    /// (`cell-cog-host.md`, "Which turn wrote a fact").
    pub fn journal_name(&self) -> &Arc<JournalName> {
        &self.journal_name
    }

    /// The turn `fact`'s cause names: read back only when the cause names
    /// this host's journal and the fact's verified writer is this host's
    /// node.
    pub async fn cause_turn(&self, fact: &VerifiedFact) -> Result<CauseTurn, CellHostRefused> {
        let Some(cause) = fact.cause() else { return Ok(CauseTurn::NoCell) };
        let (journal, call) = match CauseNames::of(cause) {
            CauseNames::Other => return Ok(CauseTurn::NoCell),
            CauseNames::Cell { .. } => return Ok(CauseTurn::BeforeTurns),
            CauseNames::Digested { journal, .. } => (journal, None),
            CauseNames::Turn { journal, call, .. } => (journal, Some(call)),
        };
        if journal != self.journal_name.id() {
            return Ok(CauseTurn::NotHeld { journal });
        }
        if self.journal_name.node() != Some(fact.writer()) {
            return Ok(CauseTurn::Claimed { writer: fact.writer() });
        }
        let Some(call) = call else { return Ok(CauseTurn::Digested) };
        Ok(match self.turn(&call).await? {
            Some(rows) => CauseTurn::Turn(rows),
            None => CauseTurn::Gone,
        })
    }

    /// Who wrote the fact `record` holds, its payload `payload`: the agent
    /// its turn's caller names, read from the turn's input alone, or why no
    /// agent is named ("Who wrote a fact").
    #[cfg(feature = "x0k-spine")]
    pub async fn who_wrote(&self, record: &x0k_entry_types::entry::EntryRecord, payload: &[u8])
        -> Result<Wrote, CellHostRefused> {
        let Some(fact) = VerifiedFact::of(record, payload) else { return Ok(Wrote::Unverified) };
        Ok(match self.cause_turn(&fact).await? {
            CauseTurn::Turn(rows) => rows.first().and_then(|(_, input)| agent_in(input)).map_or(Wrote::NoAgent, Wrote::Agent),
            CauseTurn::Gone => Wrote::Gone,
            CauseTurn::Digested => Wrote::Digested,
            CauseTurn::NotHeld { journal } => Wrote::NotHeld { journal },
            CauseTurn::Claimed { writer } => Wrote::Claimed { writer },
            CauseTurn::BeforeTurns => Wrote::BeforeTurns,
            CauseTurn::NoCell => Wrote::NoCell,
        })
    }

    /// What reads this host's turns back while it runs, for a task that
    /// outlives the call that started it.
    pub fn turns(&self) -> Turns {
        Turns(self.shell.as_ref().map_or_else(std::sync::Weak::new, Arc::downgrade))
    }

    /// Stop where everything stands, as a process dies, and wait until the
    /// journal is let go. A host that started its own shell returns once no
    /// task of that shell holds the journal's writer lock (a wait for a
    /// commit to be durable holds the journal past the shell's own stop), so
    /// a host started over the same directory next is not refused; past
    /// [`LET_GO`] it returns anyway and says the journal is still held.
    /// Report current journal and checkpoint storage footprint.
    pub async fn journal_stats(&self) -> Result<ShellJournalStats, CellHostRefused> {
        Ok(self.held()?.journal_stats().await)
    }

    /// Run a checkpoint-anchored compaction pass against this host's journal.
    pub async fn compact(&self) -> Result<x0k_journal::CompactionStats, CellHostRefused> {
        Ok(self.held()?.compact().await?)
    }

    /// Configure automatic on-disk compaction threshold in bytes (`None` disables).
    pub fn set_auto_compact_bytes(&self, limit: Option<u64>) -> Result<(), CellHostRefused> {
        self.held()?.set_auto_compact_bytes(limit);
        Ok(())
    }

    /// Whether this host runs purely in memory without touching the filesystem.
    pub fn is_in_memory(&self) -> bool {
        self.in_memory
    }

    pub async fn stop(mut self) {
        let Some(shell) = self.shell.take() else { return };
        if let Ok(shell) = Arc::try_unwrap(shell) {
            shell.stop().await;
        }
        if let Some(runtime) = self.runtime.take() {
            runtime.shutdown_background();
            if !self.in_memory {
                let journal = self.dir.join("journal.x0kj");
                let let_go = tokio::task::spawn_blocking(move || MachineJournal::let_go_within(&journal, LET_GO)).await;
                if !matches!(let_go, Ok(Ok(true))) {
                    tracing::warn!(dir = %self.dir.display(), ?let_go, bound = ?LET_GO, "cell.host.stop.journal_held");
                }
            }
        }
    }
}

impl Drop for CellHost {
    fn drop(&mut self) {
        self.shell.take();
        if let Some(runtime) = self.runtime.take() {
            runtime.shutdown_background();
        }
    }
}
```

## Which call an effect was issued for

An edge a cell's cog asks may need to know whose call the ask serves: the
cog edge stamps a session the cog opens with the call's asker. The edge is
told the cog and the effect (`ForCog`), and [`CellHost::call_of`] answers
the arrival of the call whose turn issued it, by journal position
(`x0k:implementation/platform/runtime`, "The call whose turn performed an
effect"). The host wrote the caller into that arrival's request before the
cog heard it, so its `from` is who asked. An effect issued in no call's
turn answers none, and an edge that must name an asker refuses it.

## Which turn wrote a fact

A carried cell's commit states a cause on every fact it writes, and the
cause names the turn that wrote it: `cell:<cell>@<journal>:<input id>`.
The journal is named by a random id the host keeps beside it, and the input
id is the one the call was given under, so the turn is read back with
[`CellHost::turn`]. That turn's input is the host-stamped call, so the
caller it holds is who wrote the fact. A fact written before causes named
their turn says only `cell:<cell>`.

The journal's id is 16 hex digits from the OS's random source, made the
first time a host opens its directory: written to a new file of its own,
readable by its owner alone, and renamed into place as `journal-id`. A
`journal-id` that can't be read or doesn't parse is an error naming the
file, never a new id, since a new one would leave every older cause naming
a journal no host holds. A process holds one name per directory, so the
host and whatever binds the name to its node share it.

Facts sync between nodes and journals don't, so a cause resolves only on
the host whose journal it names, and only for a fact its own node wrote.
The name records its node, the subspace the storage owner signs with, once
the host learns it. An embedded host knows it at once; Haliwell learns it
from x0kd's hello, as its owner unlocks. A synced peer can write any cause
string, so a fact whose verified writer is not this node reads as claimed,
never as one of this host's turns. The host reads a cause only from a
`VerifiedFact`, made only from a record whose author signature verifies and
the payload whose digest that signature covers, so whoever asks names
neither the writer nor the cause. A journal recreated, or copied to
another node, gets a new id there: a name whose recorded node differs from
the one the host learns is replaced, and the replacement is logged with the
old id, both nodes and the file. Until a copy's host learns its node, its name
still records the first node: the first node's facts resolve there against
the copied rows, which are those turns, and a commit it makes writes the
old id, which reads "not held here" once the name is replaced, and which
its own node's writer keeps from ever reading as the first node's turn. A re-provisioned node is a new node, so its older
causes read "not held here" even on the same machine.

A cell's name may hold neither `@` nor `:`, since both delimit the cause
and the program's name; such a name is refused when the cell is seated. An
input id is the caller's when it gives one, so the cause escapes it, every
byte outside letters, digits, `.`, `_` and `-` as `%` and two hex digits,
and an id longer than 128 bytes escaped is named by its digest after `~`:
that turn is named but can't be read back by its id.

### Who wrote a fact

`CellHost::who_wrote` answers who wrote a fact from its record and payload:
the agent the host stamped on the caller of the turn its cause names, read
from that turn's input alone. The answer carries the agent and nothing else
of the turn, never the request, its reply or the rows between. A turn whose
caller names no agent answers that, as does another cog's call (`invoke:`),
whose request the calling cog wrote. A record whose signature fails
answers "unverified", and every cause no turn here answers is named as
`cause_turn` names it: gone, digested, not held here, a peer's claim, from
before causes named turns, or no cell's.

<a name="chunk-journal-name"></a><sub>[`src/journal_name.rs`](../../crates/x0k-cell-cog/src/journal_name.rs) · `#journal-name`</sub>

```rust {#journal-name file="src/journal_name.rs"}
//! Which turn wrote a fact: the host's journal named, and a carried
//! commit's cause naming its turn
//! (`corpora/x0k/implementation/platform/cell-cog-host.md`).

use std::collections::BTreeMap;
use std::io::Write;
use std::path::{Path, PathBuf};
use std::sync::{Arc, Mutex, RwLock, Weak};

/// The file a host's journal is named in, under the host's directory.
pub const JOURNAL_ID: &str = "journal-id";

/// The longest an input id is named in a cause, escaped.
pub const CALL_CAP: usize = 128;

/// Why a journal's name could not be held.
#[derive(Debug, thiserror::Error)]
pub enum JournalNameRefused {
    /// The name's file could not be read or written.
    #[error("the journal name {path}: {source}")]
    Io { path: PathBuf, #[source] source: std::io::Error },
    /// The name's file holds no name.
    #[error("the journal name {path} is malformed: {why}")]
    Malformed { path: PathBuf, why: &'static str },
}

#[derive(Debug, Clone, PartialEq, Eq)]
struct Named {
    id: String,
    node: Option<[u8; 32]>,
}

/// A host's journal, named: its id, and the node it was named on once the
/// host learns it.
#[derive(Debug)]
pub struct JournalName {
    path: PathBuf,
    named: RwLock<Named>,
}

static HELD: Mutex<BTreeMap<PathBuf, Weak<JournalName>>> = Mutex::new(BTreeMap::new());

impl JournalName {
    /// An ephemeral in-memory journal name with zero filesystem I/O.
    pub fn in_memory() -> Result<Arc<JournalName>, JournalNameRefused> {
        let id = fresh_id().map_err(|source| JournalNameRefused::Io {
            path: PathBuf::from("<in-memory>"),
            source,
        })?;
        Ok(Arc::new(JournalName {
            path: PathBuf::new(),
            named: RwLock::new(Named { id, node: None }),
        }))
    }

    /// The name of the journal under `dir`, made if the directory has
    /// none, and the same one for every caller in this process.
    pub fn open(dir: &Path) -> Result<Arc<JournalName>, JournalNameRefused> {
        let path = dir.join(JOURNAL_ID);
        let mut held = HELD.lock().unwrap_or_else(std::sync::PoisonError::into_inner);
        if let Some(name) = held.get(&path).and_then(Weak::upgrade) {
            return Ok(name);
        }
        let named = match std::fs::read_to_string(&path) {
            Ok(text) => named_from(&text).map_err(|why| JournalNameRefused::Malformed { path: path.clone(), why })?,
            Err(missing) if missing.kind() == std::io::ErrorKind::NotFound => {
                let named = Named { id: fresh_id().map_err(|source| JournalNameRefused::Io { path: path.clone(), source })?, node: None };
                kept(&path, &named)?;
                named
            }
            Err(source) => return Err(JournalNameRefused::Io { path, source }),
        };
        let name = Arc::new(JournalName { path: path.clone(), named: RwLock::new(named) });
        held.insert(path, Arc::downgrade(&name));
        Ok(name)
    }

    /// The journal's id, 16 hex digits.
    pub fn id(&self) -> String {
        self.named.read().unwrap_or_else(std::sync::PoisonError::into_inner).id.clone()
    }

    /// The node the journal was named on, once the host learned it.
    pub fn node(&self) -> Option<[u8; 32]> {
        self.named.read().unwrap_or_else(std::sync::PoisonError::into_inner).node
    }

    /// Record that this host's node is `node`, the subspace its storage
    /// owner signs with. A name made on another node is replaced by a new
    /// one, so a copied journal's causes are never read as this node's.
    pub fn on_node(&self, node: [u8; 32]) -> Result<(), JournalNameRefused> {
        let mut named = self.named.write().unwrap_or_else(std::sync::PoisonError::into_inner);
        let next = match named.node {
            Some(recorded) if recorded == node => return Ok(()),
            None => Named { id: named.id.clone(), node: Some(node) },
            Some(recorded) => {
                let next = Named { id: fresh_id().map_err(|source| JournalNameRefused::Io { path: self.path.clone(), source })?, node: Some(node) };
                tracing::info!(event_type = "cell_host.journal_renamed", file = %self.path.display(), old_id = %named.id,
                    new_id = %next.id, old_node = %hex::encode(recorded), node = %hex::encode(node),
                    "the journal was named on another node, so it is named anew on this one");
                next
            }
        };
        kept(&self.path, &next)?;
        *named = next;
        Ok(())
    }

    /// The cause a commit of the cell `cell` made in the turn for the input
    /// `call` states.
    pub fn cause(&self, cell: &str, call: &str) -> String {
        turn_cause(cell, &self.id(), call)
    }
}

/// `cell:<cell>@<journal>:<call>`, the call escaped, or named by its digest
/// past [`CALL_CAP`].
pub fn turn_cause(cell: &str, journal: &str, call: &str) -> String {
    let escaped: String = call.bytes().map(|byte| match byte {
        b'A'..=b'Z' | b'a'..=b'z' | b'0'..=b'9' | b'.' | b'_' | b'-' => char::from(byte).to_string(),
        other => format!("%{other:02x}"),
    }).collect();
    match escaped.len() > CALL_CAP {
        true => format!("cell:{cell}@{journal}:~{}", &blake3::hash(call.as_bytes()).to_hex()[..32]),
        false => format!("cell:{cell}@{journal}:{escaped}"),
    }
}

/// What a fact's cause names.
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum CauseNames {
    /// A carried cell's turn: its journal and the input id it was given.
    Turn { cell: String, journal: String, call: String },
    /// A carried cell's turn whose input id was too long to name.
    Digested { cell: String, journal: String },
    /// A carried cell, written before causes named their turn.
    Cell { cell: String },
    /// Anything else: no carried cell's cause.
    Other,
}

impl CauseNames {
    /// Read `cause`: exactly `cell:<name>@`, 16 hex digits, `:`, then the
    /// call; or exactly `cell:<name>`.
    pub fn of(cause: &str) -> CauseNames {
        let Some(named) = cause.strip_prefix("cell:") else { return CauseNames::Other };
        let Some((cell, turn)) = named.split_once('@') else {
            return match named.is_empty() || named.contains(':') {
                true => CauseNames::Other,
                false => CauseNames::Cell { cell: named.to_string() },
            };
        };
        let (journal, call) = match turn.split_at_checked(16) {
            Some((journal, rest)) if journal.bytes().all(|byte| byte.is_ascii_hexdigit()) => match rest.strip_prefix(':') {
                Some(call) => (journal, call),
                None => return CauseNames::Other,
            },
            _ => return CauseNames::Other,
        };
        if cell.is_empty() || cell.contains(':') {
            return CauseNames::Other;
        }
        let (cell, journal) = (cell.to_string(), journal.to_string());
        if let Some(digest) = call.strip_prefix('~') {
            return match digest.len() == 32 && digest.bytes().all(|byte| byte.is_ascii_hexdigit()) {
                true => CauseNames::Digested { cell, journal },
                false => CauseNames::Other,
            };
        }
        match unescaped(call) {
            Some(call) if !call.is_empty() => CauseNames::Turn { cell, journal, call },
            _ => CauseNames::Other,
        }
    }
}

/// A fact whose author's signature verified, over the payload it was
/// handed with: its writer and the cause it states. Only [`VerifiedFact::of`]
/// makes one, so a turn is never read for a writer a caller only names.
///
/// ```compile_fail,E0451
/// let _ = x0k_cell_cog::journal_name::VerifiedFact { writer: [0; 32], cause: None };
/// ```
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct VerifiedFact {
    writer: [u8; 32],
    cause: Option<String>,
}

impl VerifiedFact {
    /// The fact `record` holds, its payload `payload`: when the record's
    /// author signature verifies, and `payload` is the payload whose digest
    /// the record carries under that signature; none otherwise.
    #[cfg(feature = "x0k-spine")]
    pub fn of(record: &x0k_entry_types::entry::EntryRecord, payload: &[u8]) -> Option<VerifiedFact> {
        x0k_entry_types::entry::verify_author_signature(record).ok()?;
        if x0k_entry_types::entry::payload_digest_in(record.namespace_id(), payload) != *record.payload_digest() {
            return None;
        }
        let fact = x0k_fact_projection::payload::FactPayload::from_bytes(payload).ok()?;
        Some(VerifiedFact { writer: *record.subspace_id().as_bytes(), cause: fact.cause })
    }

    /// The subspace that signed the fact: its writer's node.
    pub fn writer(&self) -> [u8; 32] {
        self.writer
    }

    /// The cause the fact states, if any.
    pub fn cause(&self) -> Option<&str> {
        self.cause.as_deref()
    }
}

fn unescaped(call: &str) -> Option<String> {
    let mut bytes = Vec::with_capacity(call.len());
    let mut rest = call.as_bytes();
    while let Some((&byte, after)) = rest.split_first() {
        rest = match byte {
            b'%' => {
                let (code, after) = after.split_at_checked(2)?;
                bytes.push(u8::from_str_radix(std::str::from_utf8(code).ok()?, 16).ok()?);
                after
            }
            b'A'..=b'Z' | b'a'..=b'z' | b'0'..=b'9' | b'.' | b'_' | b'-' => { bytes.push(byte); after }
            _ => return None,
        };
    }
    String::from_utf8(bytes).ok()
}

/// Whether `cell` can name a cell: neither `@` nor `:` in it, since both
/// delimit a cause and a program's name.
pub fn names_a_cell(cell: &str) -> bool {
    !cell.is_empty() && !cell.contains(['@', ':'])
}

fn fresh_id() -> std::io::Result<String> {
    let mut drawn = [0u8; 8];
    getrandom::fill(&mut drawn).map_err(std::io::Error::other)?;
    Ok(hex::encode(drawn))
}

fn named_from(text: &str) -> Result<Named, &'static str> {
    let mut lines = text.lines();
    let id = lines.next().and_then(|line| line.strip_prefix("id ")).ok_or("no id line")?;
    if id.len() != 16 || !id.bytes().all(|byte| matches!(byte, b'0'..=b'9' | b'a'..=b'f')) {
        return Err("the id is not 16 hex digits");
    }
    let node = match lines.next() {
        None => None,
        Some(line) => {
            let node = line.strip_prefix("node ").ok_or("a second line that is not the node")?;
            let mut held = [0u8; 32];
            hex::decode_to_slice(node, &mut held).map_err(|_| "the node is not 64 hex digits")?;
            Some(held)
        }
    };
    match lines.next() {
        Some(_) => Err("lines past the node"),
        None => Ok(Named { id: id.to_string(), node }),
    }
}

/// Write `named` to a new file of its own, readable by its owner alone,
/// then rename it over `path`.
fn kept(path: &Path, named: &Named) -> Result<(), JournalNameRefused> {
    let failed = |source| JournalNameRefused::Io { path: path.to_path_buf(), source };
    let mut drawn = [0u8; 8];
    getrandom::fill(&mut drawn).map_err(|why| failed(std::io::Error::other(why)))?;
    let fresh = path.with_extension(format!("{}.new", hex::encode(drawn)));
    let mut text = format!("id {}\n", named.id);
    if let Some(node) = named.node {
        text.push_str(&format!("node {}\n", hex::encode(node)));
    }
    let mut options = std::fs::OpenOptions::new();
    options.write(true).create_new(true);
    #[cfg(unix)]
    std::os::unix::fs::OpenOptionsExt::mode(&mut options, 0o600);
    let mut file = options.open(&fresh).map_err(failed)?;
    file.write_all(text.as_bytes()).and_then(|()| file.sync_all()).map_err(failed)?;
    std::fs::rename(&fresh, path).map_err(failed)?;
    if let Some(dir) = path.parent() {
        std::fs::File::open(dir).and_then(|dir| dir.sync_all()).map_err(failed)?;
    }
    Ok(())
}
```

## What the test pins

A host is started over a scratch directory with the match's announcer
(`x0k:implementation/platform/cell-cog-match`). The match is seated from
its rules and two moves are asked under ids. The host is stopped. A second
host over the same directory finds the match in the journal; seated again
from the same rules nothing changes, and the first id asked again is
answered what it was answered. Seated from the rules that count moves, it
is evolved: the state carries the count, the journal's program for the
cell is the new one, and a third move is placed. A third host asked of
the match before seating it refuses it as not seated; seated from the
counted rules it finds the cog the journal holds, evolved, with its count. A cell nobody seated is
refused by name, and so is a program that does not compile.

A second test holds the match's announcer shut, so the cog cannot reply.
On a runtime with one thread, an input with a short deadline is answered
`TimedOut`. The same input is given again under its id with a long
deadline, and while it waits, another task on the same thread runs: the
waiting input holds no thread. The announcer is opened; the waiting input
is answered the cog's reply, and the announcer was called once, so the
input the deadline cut short was heard once and its reply kept for its id.

A third seats the match with one announcer interface and again with
another, so its cog is superseded. A fourth holds the announcer shut while
an input's deadline passes, waits until the cog has asked the announcer,
then seats the match with the other interface
and opens the announcer. Given again under its id, the input is answered
`EndedBeforeReplying`, closed as superseded, by the cog that heard it. The
new cog answers a new input, and the announcer was called once for each.
A later host over the same journal answers the old input the same way,
and nothing acts on it again.

A fifth seats two cells on one host, each with an announcer of its own.
The first cell's announcer is held shut, so its cog is away from its
receive, and the first cell is seated from changed rules: its evolve
waits. While it waits, the second cell answers a move. Then the announcer
opens, and the first cell takes its changed rules.

A sixth seats the match, declared as a cell with a never-journaled input,
on a host holding the never-journaled key, and asks a move. A host over
the same journal that holds no key is seated with the match directly, as
a source and as a carried cell: each seating is refused `NotIncarnated`,
by name, the journal's bytes are what they were, and the match's cog was
not resumed, so a move is refused as to a cell not seated. A keyed host
seats it as the same cog, answers the first move from the journal, and
its cog places the next.

<a name="chunk-host-test"></a><sub>[`tests/host.rs`](../../crates/x0k-cell-cog/tests/host.rs) · `#host-test`</sub>

```rust {#host-test file="tests/host.rs"}
//! The cell host: a cell seated, asked, stopped, found again and evolved,
//! and an input answered by its deadline.
#![cfg(all(feature = "x0k-spine", feature = "plan"))]
use std::collections::BTreeMap;
use std::path::Path;
use std::sync::{Arc, Condvar, Mutex};
use std::time::{Duration, Instant};

use x0k_cell_cog::host::{CellHost, CellHostRefused};
use x0k_cell_cog::{declared_by_source, int, match_rules_v2, object};
use x0k_runtime::ids::{EffectName, InterfacePin, OpName, Position, Tag};
use x0k_runtime::install::{HandlerRef, Install};
use x0k_runtime::row::{Ended, AttemptResult};
use x0k_runtime_contract::{Binding, Datum, Declaration, EffectCeiling};
use x0k_runtime_native::{EdgeHandler, InputClass};

const RULES: &str = include_str!("../gls/tictactoe.gls");

#[derive(Default)]
struct Announced(Mutex<Vec<Datum>>);

impl EdgeHandler for Announced {
    fn perform(&self, _: &EffectName, _: Position, _: &Tag, arg: &Datum) -> AttemptResult {
        self.0.lock().expect("held").push(arg.clone());
        AttemptResult::Returned(Datum::Null)
    }
}

fn moves() -> Install {
    declared_by_source(x0k_plan::signature::SHARED_NAMER, Install {
        interface: InterfacePin(String::new()), name: "Moves".into(),
        ops: [(OpName("announce".into()), Declaration::consequential(EffectCeiling::NonIdempotent, true).expect("consistent"))].into(),
        handler: HandlerRef::Edge(Binding { artifact: "moves".into(), interface: "moves".into(), admission: "test".into() }),
        scopes: Default::default(), shapes: Default::default(),
    })
}

/// An announcer that answers nothing until it is opened, and counts what
/// it was asked. Each ask and the opening wake whoever waits on `changed`.
#[derive(Default)]
struct Held {
    open: Mutex<(bool, usize)>,
    changed: Condvar,
}

impl Held {
    fn open(&self) {
        self.open.lock().expect("held").0 = true;
        self.changed.notify_all();
    }

    fn asked(&self) -> usize {
        self.open.lock().expect("held").1
    }

    /// Waits until the announcer has been asked `n` times; past `bound` it
    /// panics with the count it reached. It parks the calling worker, so a
    /// test calling it runs on the multi-thread runtime.
    fn wait_asked(&self, n: usize, bound: Duration) {
        tokio::task::block_in_place(|| {
            let open = self.open.lock().expect("held");
            let (open, waited) = self.changed.wait_timeout_while(open, bound, |(_, asked)| *asked < n).expect("held");
            assert!(!waited.timed_out(), "the announcer was asked {} times within {bound:?}, not {n}", open.1);
        });
    }
}

impl EdgeHandler for Held {
    fn perform(&self, _: &EffectName, _: Position, _: &Tag, _: &Datum) -> AttemptResult {
        let mut open = self.open.lock().expect("held");
        open.1 += 1;
        self.changed.notify_all();
        drop(self.changed.wait_while(open, |(open, _)| !*open).expect("held"));
        AttemptResult::Returned(Datum::Null)
    }
}

/// A host over `dir` whose announcer is `moves`, started at once: a stopped
/// host has let its journal go by the time its stop returns.
async fn host_with(dir: &Path, moves: Arc<dyn EdgeHandler>) -> CellHost {
    CellHost::start(dir, BTreeMap::from([("moves".to_string(), moves)])).await.expect("the host starts")
}

async fn host(dir: &Path) -> CellHost {
    host_with(dir, Arc::new(Announced::default())).await
}

/// Long enough for any ask a test expects answered.
const ANSWERED: Duration = Duration::from_secs(30);

fn placing(player: u64, cell: u64) -> Datum {
    object([("cell", int(cell)), ("player", int(player))])
}

fn placed(cells: [u64; 9], winner: u64) -> Datum {
    object([("board", Datum::List(cells.into_iter().map(int).collect())), ("winner", int(winner))])
}

async fn counted(host: &CellHost, id: &str) -> Option<Datum> {
    match host.input("match", id, "board", object([]), InputClass::Write, ANSWERED).await.expect("asked") {
        Datum::Map(state) => state.get("moves").cloned(),
        _ => None,
    }
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_cell_is_seated_asked_found_again_and_evolved_when_its_program_changes() {
    let dir = std::env::temp_dir().join(format!("x0k-cell-host-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    let first = placed([1, 0, 0, 0, 0, 0, 0, 0, 0], 0);

    let live = host(&dir).await;
    assert!(matches!(live.input("match", "m0", "board", object([]), InputClass::Write, ANSWERED).await, Err(CellHostRefused::NotSeated(_))));
    assert!(matches!(live.seat("broken", "let main = ", &Default::default(), vec![]).await, Err(CellHostRefused::Program { .. })));
    let cell = live.seat("match", RULES, &Default::default(), vec![moves()]).await.expect("seated");
    assert_eq!(live.input("match", "m1", "move", placing(1, 0), InputClass::Write, ANSWERED).await.expect("asked"), first);
    assert_eq!(live.input("match", "m2", "move", placing(2, 4), InputClass::Write, ANSWERED).await.expect("asked"), placed([1, 0, 0, 0, 2, 0, 0, 0, 0], 0));
    live.stop().await;

    let later = host(&dir).await;
    assert_eq!(later.seat("match", RULES, &Default::default(), vec![moves()]).await.expect("seated again"), cell, "the same cell is the same cog");
    assert_eq!(later.input("match", "m1", "move", placing(1, 0), InputClass::Write, ANSWERED).await.expect("asked"), first, "answered from the journal");
    assert_eq!(counted(&later, "b1").await, None, "the rules it was seated from count nothing");
    later.seat("match", &match_rules_v2(RULES), &Default::default(), vec![moves()]).await.expect("evolved");
    assert_eq!(counted(&later, "b2").await, Some(int(2)), "the changed rules took the cell's state and gave it their shape");
    assert_eq!(later.input("match", "m3", "move", placing(1, 1), InputClass::Write, ANSWERED).await.expect("asked"), placed([1, 1, 0, 0, 2, 0, 0, 0, 0], 0));
    later.stop().await;

    let last = host(&dir).await;
    assert!(matches!(last.input("match", "b3", "board", object([]), InputClass::Write, ANSWERED).await, Err(CellHostRefused::NotSeated(_))),
        "a later host opens no cog before its cell is seated");
    last.seat("match", &match_rules_v2(RULES), &Default::default(), vec![moves()]).await.expect("seated again");
    assert_eq!(counted(&last, "b3").await, Some(int(3)), "the cog the journal holds, under the program it was evolved to");
    last.stop().await;
}

/// A host stopped right after a write, its commit still being made durable,
/// has let the journal go when its stop returns: the next host over the
/// directory starts at once, every time.
#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_host_stopped_after_a_write_has_let_its_journal_go_when_its_stop_returns() {
    let dir = std::env::temp_dir().join(format!("x0k-cell-host-let-go-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    for round in 0..20u64 {
        let live = CellHost::start(&dir, BTreeMap::from([("moves".to_string(), Arc::new(Announced::default()) as Arc<dyn EdgeHandler>)]))
            .await.unwrap_or_else(|refused| panic!("round {round}: the host starts over the journal the last one stopped on: {refused:?}"));
        live.seat("match", RULES, &Default::default(), vec![moves()]).await.expect("seated");
        live.input("match", &format!("m{round}"), "board", object([]), InputClass::Write, ANSWERED).await.expect("asked");
        live.stop().await;
    }
    let _ = std::fs::remove_dir_all(&dir);
}

/// The match's rules with their own `Json` type taken from the corpus
/// prelude's `Core.Json` instead, whose first nine tags are the same.
fn on_core_json(rules: &str) -> String {
    let own = "type Json =\n  | JNull | JBool Nat | JNum Nat | JStr Nat | JArr Json | JObj Json\n  | JSeqNil | JSeqCons Json Json | JPair Nat Json\n";
    assert!(rules.contains(own), "the match declares its own Json");
    format!("use Core.Json {{ Json, JNull, JBool, JNum, JStr, JArr, JObj, JSeqNil, JSeqCons, JPair }}\n{}", rules.replacen(own, "", 1))
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_cell_uses_the_corpus_prelude_through_the_one_catalog() {
    let dir = std::env::temp_dir().join(format!("x0k-cell-host-corpus-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    let host = host(&dir).await;
    host.seat("match", &on_core_json(RULES), &Default::default(), vec![moves()]).await.expect("a cell using Core.Json is seated");
    assert_eq!(host.input("match", "m1", "move", placing(1, 0), InputClass::Write, ANSWERED).await.expect("asked"),
        placed([1, 0, 0, 0, 0, 0, 0, 0, 0], 0));
    assert!(matches!(host.seat("lost", &format!("use Core.NoSuch {{ x }}\n{RULES}"), &Default::default(), vec![moves()]).await,
        Err(CellHostRefused::Program { .. })), "a module no root holds is no program");
    host.stop().await;
}

#[tokio::test(flavor = "current_thread")]
async fn an_input_past_its_deadline_is_answered_timed_out_holds_no_thread_and_its_reply_is_kept_for_its_id() {
    let dir = std::env::temp_dir().join(format!("x0k-cell-host-deadline-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    let held = Arc::new(Held::default());
    let host = Arc::new(host_with(&dir, held.clone()).await);
    host.seat("match", RULES, &Default::default(), vec![moves()]).await.expect("seated");
    let first = placed([1, 0, 0, 0, 0, 0, 0, 0, 0], 0);

    let short = Duration::from_millis(100);
    let asked = Instant::now();
    let refused = host.input("match", "m1", "move", placing(1, 0), InputClass::Write, short).await;
    assert!(matches!(&refused, Err(CellHostRefused::TimedOut { cell, after }) if cell == "match" && *after == short),
        "an input past its deadline is answered a typed timeout: {refused:?}");
    assert!(asked.elapsed() < ANSWERED, "the deadline answered the input, not the cog");

    let asking = host.clone();
    let waiting = tokio::spawn(async move { asking.input("match", "m1", "move", placing(1, 0), InputClass::Write, ANSWERED).await });
    let slept = Instant::now();
    tokio::time::sleep(Duration::from_millis(20)).await;
    assert!(slept.elapsed() < Duration::from_secs(1), "a waiting input holds no thread: a 20 ms sleep took {:?}", slept.elapsed());
    assert!(!waiting.is_finished(), "the cog has not replied yet");

    held.open();
    assert_eq!(waiting.await.expect("the input ran").expect("answered"), first, "given again under its id, answered the cog's reply");
    assert_eq!(host.input("match", "m1", "move", placing(1, 0), InputClass::Write, ANSWERED).await.expect("answered"), first);
    assert_eq!(held.asked(), 1, "the input the deadline cut short was heard once");
    Arc::into_inner(host).expect("the one host").stop().await;
}

/// The rules with a second operation on `Moves`: another interface, by its
/// pin, though nothing calls the new operation.
fn shouting(rules: &str) -> String {
    rules.replacen("  announce : Json -> Json\n", "  announce : Json -> Json\n  shout : Json -> Json\n", 1)
}

fn moves_and_shouts() -> Install {
    let declared = || Declaration::consequential(EffectCeiling::NonIdempotent, true).expect("consistent");
    declared_by_source(x0k_plan::signature::SHARED_NAMER, Install {
        interface: InterfacePin(String::new()), name: "Moves".into(),
        ops: [(OpName("announce".into()), declared()), (OpName("shout".into()), declared())].into(),
        handler: HandlerRef::Edge(Binding { artifact: "moves".into(), interface: "moves".into(), admission: "test".into() }),
        scopes: Default::default(), shapes: Default::default(),
    })
}

/// Whether `host` answers the cell `match` within ten seconds.
async fn answers(host: &CellHost, id: &str) -> bool {
    host.input("match", id, "move", placing(1, 0), InputClass::Write, Duration::from_secs(10)).await.is_ok()
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_cell_whose_installs_change_is_admitted_again_and_answers() {
    let dir = std::env::temp_dir().join(format!("x0k-cell-host-reseat-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    let live = host(&dir).await;
    let cell = live.seat("match", RULES, &Default::default(), vec![moves()]).await.expect("seated");
    assert!(answers(&live, "m1").await);
    let again = live.seat("match", &shouting(RULES), &Default::default(), vec![moves_and_shouts()]).await.expect("seated again");
    assert_ne!(again, cell, "a cell whose installs change is another cog");
    assert!(answers(&live, "m2").await, "and it answers its next call");
    live.stop().await;

    let later = host(&dir).await;
    assert_eq!(later.seat("match", &shouting(RULES), &Default::default(), vec![moves_and_shouts()]).await.expect("seated"), again,
        "a later host finds the cell's new cog");
    assert!(answers(&later, "m3").await);
    later.stop().await;
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn an_input_a_superseded_cog_heard_is_answered_by_it_and_never_heard_again() {
    let dir = std::env::temp_dir().join(format!("x0k-cell-host-heard-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    let held = Arc::new(Held::default());
    let live = host_with(&dir, held.clone()).await;
    live.seat("match", RULES, &Default::default(), vec![moves()]).await.expect("seated");
    let cut = live.input("match", "m1", "move", placing(1, 0), InputClass::Write, Duration::from_millis(200)).await;
    assert!(matches!(cut, Err(CellHostRefused::TimedOut { .. })), "{cut:?}");
    for _ in 0..1000 {
        if held.asked() == 1 {
            break;
        }
        tokio::time::sleep(Duration::from_millis(10)).await;
    }
    assert_eq!(held.asked(), 1, "the cog heard m1 and is acting on it");
    live.seat("match", &shouting(RULES), &Default::default(), vec![moves_and_shouts()]).await.expect("seated again");
    held.open();
    let superseded = |answered: &Result<Datum, CellHostRefused>| matches!(answered,
        Err(CellHostRefused::EndedBeforeReplying { cell, ended: Ended::Closed(why) }) if cell == "match" && why == "superseded");
    let again = live.input("match", "m1", "move", placing(1, 0), InputClass::Write, Duration::from_secs(10)).await;
    assert!(superseded(&again), "given again, m1 is answered by the cog that heard it: {again:?}");
    assert!(answers(&live, "m2").await, "the new cog answers a new input");
    assert_eq!(held.asked(), 2, "m1 was acted on once; m2 once");
    live.stop().await;

    let later = host_with(&dir, held.clone()).await;
    later.seat("match", &shouting(RULES), &Default::default(), vec![moves_and_shouts()]).await.expect("seated");
    let after = later.input("match", "m1", "move", placing(1, 0), InputClass::Write, Duration::from_secs(10)).await;
    assert!(superseded(&after), "after a restart, m1 is answered the same: {after:?}");
    assert_eq!(held.asked(), 2, "and no cog acted on it again");
    later.stop().await;
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn an_id_one_cell_heard_is_refused_to_another_by_name_and_it_never_hears_it() {
    let dir = std::env::temp_dir().join(format!("x0k-cell-host-elsewhere-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    let live = host(&dir).await;
    let first = live.seat("match", RULES, &Default::default(), vec![moves()]).await.expect("seated");
    live.seat("other", RULES, &Default::default(), vec![moves()]).await.expect("seated");
    let made = live.input("match", "c1", "move", placing(1, 0), InputClass::Write, ANSWERED).await.expect("answered");
    let before = board_of(&live, "other", "o1").await;
    let elsewhere = |answered: &Result<Datum, CellHostRefused>| matches!(answered,
        Err(CellHostRefused::HeardElsewhere { cell, id, heard_by }) if cell == "other" && id == "c1" && *heard_by == first);
    let refused = live.input("other", "c1", "move", placing(1, 0), InputClass::Write, ANSWERED).await;
    assert!(elsewhere(&refused), "the id the match heard is refused to the other cell, by name: {refused:?}");
    assert_eq!(board_of(&live, "other", "o2").await, before, "the other cell never heard it");
    assert_eq!(live.input("match", "c1", "move", placing(1, 0), InputClass::Write, ANSWERED).await.expect("answered"), made,
        "given again to the cell that heard it, it is answered its first reply");
    live.stop().await;

    let later = host(&dir).await;
    later.seat("match", RULES, &Default::default(), vec![moves()]).await.expect("seated");
    later.seat("other", RULES, &Default::default(), vec![moves()]).await.expect("seated");
    let after = later.input("other", "c1", "move", placing(1, 0), InputClass::Write, ANSWERED).await;
    assert!(elsewhere(&after), "after a restart the journal still says which cog heard it: {after:?}");
    assert_eq!(board_of(&later, "other", "o3").await, before, "and the other cell still never heard it");
    assert_eq!(later.input("match", "c1", "move", placing(1, 0), InputClass::Write, ANSWERED).await.expect("answered"), made);
    later.stop().await;
}

/// The board the cell `cell` holds, asked under `id`.
async fn board_of(host: &CellHost, cell: &str, id: &str) -> Datum {
    host.input(cell, id, "board", object([]), InputClass::Write, ANSWERED).await.expect("asked")
}

/// The match's announcer install, answered by the edge mounted as `artifact`.
fn moves_at(artifact: &str) -> Install {
    let mut install = moves();
    if let HandlerRef::Edge(binding) = &mut install.handler {
        binding.artifact = artifact.into();
    }
    install
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn one_cells_evolve_holds_no_other_cells_calls() {
    let dir = std::env::temp_dir().join(format!("x0k-cell-host-apart-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    let held = Arc::new(Held::default());
    let edges: BTreeMap<String, Arc<dyn EdgeHandler>> = BTreeMap::from([
        ("moves".to_string(), held.clone() as Arc<dyn EdgeHandler>),
        ("other".to_string(), Arc::new(Announced::default()) as Arc<dyn EdgeHandler>),
    ]);
    let host = Arc::new(CellHost::start(&dir, edges).await.expect("the host starts"));
    host.seat("stuck", RULES, &Default::default(), vec![moves_at("moves")]).await.expect("seated");
    host.seat("free", RULES, &Default::default(), vec![moves_at("other")]).await.expect("seated");
    let cut = host.input("stuck", "s1", "move", placing(1, 0), InputClass::Write, Duration::from_millis(200)).await;
    assert!(matches!(cut, Err(CellHostRefused::TimedOut { .. })), "{cut:?}");
    held.wait_asked(1, ANSWERED);
    assert_eq!(held.asked(), 1, "stuck's cog is held in its announcer, away from its receive");

    let evolving = host.clone();
    let evolve = tokio::spawn(async move { evolving.seat("stuck", &match_rules_v2(RULES), &Default::default(), vec![moves_at("moves")]).await });
    tokio::time::sleep(Duration::from_millis(50)).await;
    assert!(!evolve.is_finished(), "stuck's evolve waits for a receive its held call keeps it from");
    let free = host.input("free", "f1", "move", placing(1, 0), InputClass::Write, ANSWERED).await;
    assert!(!evolve.is_finished(), "free answered while stuck's evolve was still waiting");
    assert_eq!(free.expect("answered"), placed([1, 0, 0, 0, 0, 0, 0, 0, 0], 0));

    held.open();
    let _ = evolve.await.expect("the evolve ran");
    host.seat("stuck", &match_rules_v2(RULES), &Default::default(), vec![moves_at("moves")]).await.expect("evolved once its call returned");
    assert_eq!(host.input("stuck", "s2", "board", object([]), InputClass::Write, ANSWERED).await.map(|board| match board {
        Datum::Map(state) => state.get("moves").cloned(),
        _ => None,
    }).expect("asked"), Some(int(1)), "stuck runs the changed rules");
    Arc::into_inner(host).expect("the one host").stop().await;
}

fn copied(from: &Path, to: &Path) {
    std::fs::create_dir_all(to).expect("the copy's directory");
    for entry in std::fs::read_dir(from).expect("the journal's directory") {
        let entry = entry.expect("an entry");
        match entry.file_type().expect("its type").is_dir() {
            true => copied(&entry.path(), &to.join(entry.file_name())),
            false => { std::fs::copy(entry.path(), to.join(entry.file_name())).expect("copied"); }
        }
    }
}

/// A fact `signer` wrote and signed, stating `cause`: its record and its
/// payload.
fn signed(signer: &ed25519_dalek::SigningKey, cause: &str) -> (x0k_entry_types::entry::EntryRecord, Vec<u8>) {
    use x0k_entry_types::entry::{payload_digest_in, sign_entry, EntryRecord, Path, PayloadDigest, Timestamp};
    use x0k_fact_projection::payload::{FactPayload, FactPayloadValue, FACT_PAYLOAD_VERSION};
    let payload = FactPayload { version: FACT_PAYLOAD_VERSION, entity: "task:1".into(), predicate: "task:status".into(),
        value: FactPayloadValue::Text("open".into()), cause: Some(cause.into()) }.to_bytes();
    let node = x0k_entry_types::NodeId::from_bytes(signer.verifying_key().to_bytes());
    let at = |digest| EntryRecord::new_owned(&node, Path::from_slices(&[b"facts", b"task:1"]).expect("a path"), Timestamp::from(1_000),
        digest, payload.len() as u64, Vec::new(), Vec::new()).expect("a record");
    let mut record = at(PayloadDigest::from([0; 32]));
    record = at(payload_digest_in(record.namespace_id(), &payload));
    record.author_signature = sign_entry(&record, signer);
    (record, payload)
}

/// The fact `signer` wrote stating `cause`, verified.
fn verified(signer: &ed25519_dalek::SigningKey, cause: &str) -> x0k_cell_cog::journal_name::VerifiedFact {
    let (record, payload) = signed(signer, cause);
    x0k_cell_cog::journal_name::VerifiedFact::of(&record, &payload).expect("its signature verifies")
}

/// A fact's cause names its turn, and reads it back only on the journal it
/// names, for a fact this host's own node wrote. A journal copied to
/// another node is named anew there, so the first node's causes never read
/// as its turns.
#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_cause_reads_its_turn_back_only_on_its_journal_for_its_own_nodes_fact() {
    use x0k_cell_cog::host::CauseTurn;
    use x0k_cell_cog::journal_name::{turn_cause, CauseNames, JournalName, VerifiedFact, JOURNAL_ID};
    let dir = std::env::temp_dir().join(format!("x0k-cell-host-cause-{}", std::process::id()));
    let copy = std::env::temp_dir().join(format!("x0k-cell-host-cause-copy-{}", std::process::id()));
    let _ = (std::fs::remove_dir_all(&dir), std::fs::remove_dir_all(&copy));
    let (ours, theirs) = (ed25519_dalek::SigningKey::from_bytes(&[1; 32]), ed25519_dalek::SigningKey::from_bytes(&[2; 32]));
    let (node, peer) = (ours.verifying_key().to_bytes(), theirs.verifying_key().to_bytes());

    let live = host(&dir).await;
    assert!(matches!(live.seat("match@x", RULES, &Default::default(), vec![moves()]).await, Err(CellHostRefused::Unnamable(_))), "a name holding @ names no cell");
    assert!(matches!(live.seat("match:x", RULES, &Default::default(), vec![moves()]).await, Err(CellHostRefused::Unnamable(_))), "nor one holding :");
    live.seat("match", RULES, &Default::default(), vec![moves()]).await.expect("seated");
    live.input("match", "m/1", "move", placing(1, 0), InputClass::Write, ANSWERED).await.expect("asked");
    let name = Arc::clone(live.journal_name());
    let id = name.id();
    assert_eq!(id.len(), 16, "the journal is named by 16 hex digits: {id}");
    #[cfg(unix)]
    assert_eq!(std::os::unix::fs::PermissionsExt::mode(&std::fs::metadata(dir.join(JOURNAL_ID)).expect("named").permissions()) & 0o777, 0o600,
        "readable by its owner alone");
    let cause = name.cause("match", "m/1");
    assert_eq!(cause, format!("cell:match@{id}:m%2f1"), "the input id is escaped");
    assert_eq!(CauseNames::of(&cause), CauseNames::Turn { cell: "match".into(), journal: id.clone(), call: "m/1".into() });
    assert_eq!(CauseNames::of(&format!("cell:matchx@{id}:m1")),
        CauseNames::Turn { cell: "matchx".into(), journal: id.clone(), call: "m1".into() }, "a longer name is another cell");

    let (record, payload) = signed(&ours, &cause);
    let mut forged = record.clone();
    forged.author_signature[0] ^= 1;
    assert_eq!(VerifiedFact::of(&forged, &payload), None, "a record whose signature fails holds no fact");
    let (_, other) = signed(&ours, "cell:match");
    assert_eq!(VerifiedFact::of(&record, &other), None, "nor does a payload its signature doesn't cover");
    assert!(matches!(live.cause_turn(&verified(&ours, &cause)).await, Ok(CauseTurn::Claimed { .. })), "no cause resolves before the node is known");
    name.on_node(node).expect("named on its node");
    assert!(matches!(live.cause_turn(&verified(&ours, &cause)).await, Ok(CauseTurn::Turn(rows)) if !rows.is_empty()),
        "its own node's fact reads its turn");
    assert!(matches!(live.cause_turn(&verified(&theirs, &cause)).await, Ok(CauseTurn::Claimed { writer }) if writer == peer),
        "a peer's fact stating the cause is a claim");
    assert!(matches!(live.cause_turn(&verified(&ours, &name.cause("match", "never-asked"))).await, Ok(CauseTurn::Gone)));
    assert!(matches!(live.cause_turn(&verified(&ours, &turn_cause("match", "00112233aabbccdd", "m/1"))).await,
        Ok(CauseTurn::NotHeld { journal }) if journal == "00112233aabbccdd"), "another journal's turn is not held here");
    assert!(matches!(live.cause_turn(&verified(&ours, "cell:match")).await, Ok(CauseTurn::BeforeTurns)));
    assert!(matches!(live.cause_turn(&verified(&ours, "work_loop:Stopped")).await, Ok(CauseTurn::NoCell)));
    assert!(matches!(live.cause_turn(&verified(&ours, &name.cause("match", &"x".repeat(200)))).await, Ok(CauseTurn::Digested)),
        "an input id too long to name is named by its digest");
    drop(name);
    live.stop().await;

    let held = JournalName::open(&dir).expect("named again");
    assert_eq!((held.id(), held.node()), (id.clone(), Some(node)), "the name and its node are kept");
    drop(held);
    copied(&dir, &copy);
    let elsewhere = host(&copy).await;
    elsewhere.journal_name().on_node(peer).expect("named on the copy's node");
    let renamed = elsewhere.journal_name().id();
    assert_ne!(renamed, id, "a journal copied to another node is named anew there");
    assert!(matches!(elsewhere.cause_turn(&verified(&ours, &cause)).await, Ok(CauseTurn::NotHeld { journal }) if journal == id),
        "the first node's facts never read as the copy's turns");
    assert!(matches!(elsewhere.cause_turn(&verified(&ours, &turn_cause("match", &renamed, "m/1"))).await, Ok(CauseTurn::Claimed { .. })),
        "nor does the first node's fact claiming the copy's name");
    elsewhere.stop().await;

    std::fs::write(dir.join(JOURNAL_ID), "id nothex\n").expect("spoiled");
    assert!(matches!(JournalName::open(&dir), Err(x0k_cell_cog::journal_name::JournalNameRefused::Malformed { .. })),
        "a name that doesn't parse is an error, never a new name");
    let _ = (std::fs::remove_dir_all(&dir), std::fs::remove_dir_all(&copy));
}

/// Who wrote a fact is the agent its turn's caller names, read from the
/// turn's input and answered alone; a turn whose caller names no agent, a
/// fact whose signature fails, and every cause no turn here answers are
/// each answered by name.
#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn who_wrote_a_fact_is_the_agent_its_turns_caller_names_and_nothing_else() {
    use x0k_cell_cog::host::Wrote;
    let dir = std::env::temp_dir().join(format!("x0k-cell-host-wrote-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    let ours = ed25519_dalek::SigningKey::from_bytes(&[1; 32]);
    let live = host(&dir).await;
    live.journal_name().on_node(ours.verifying_key().to_bytes()).expect("named on its node");
    live.seat("match", RULES, &Default::default(), vec![moves()]).await.expect("seated");
    let agent = serde_json::json!({ "kind": "agent", "source": "env", "via": "claude-code", "declared": "claude-code", "conflicting": [] });
    let calling = |cell: u64, caller: serde_json::Value| match placing(1, cell) {
        Datum::Map(mut fields) => {
            fields.insert("caller".into(), Datum::from_json(&caller));
            Datum::Map(fields)
        }
        _ => unreachable!("placing is a map"),
    };
    live.input("match", "m/agent", "move", calling(0, serde_json::json!({ "uid": { "observed": 1000 }, "agent": agent })),
        InputClass::Write, ANSWERED).await.expect("asked");
    live.input("match", "m/none", "move", calling(1, serde_json::json!({ "uid": { "observed": 1000 } })),
        InputClass::Write, ANSWERED).await.expect("asked");
    let name = Arc::clone(live.journal_name());
    let wrote = |cause: String| {
        let (live, ours) = (&live, &ours);
        async move {
            let (record, payload) = signed(&ours, &cause);
            live.who_wrote(&record, &payload).await.expect("answered")
        }
    };

    let by_agent = wrote(name.cause("match", "m/agent")).await;
    assert_eq!(by_agent, Wrote::Agent(Datum::from_json(&agent)), "the agent the turn's caller names");
    assert_eq!(by_agent.answer().to_json().expect("plain data"), serde_json::json!({ "state": "agent", "agent": agent }),
        "and nothing else of the turn");
    assert_eq!(wrote(name.cause("match", "m/none")).await, Wrote::NoAgent, "a caller that names no agent");
    let (record, payload) = signed(&ours, &name.cause("match", "m/agent"));
    let mut forged = record.clone();
    forged.author_signature[0] ^= 1;
    assert_eq!(live.who_wrote(&forged, &payload).await.expect("answered"), Wrote::Unverified, "a signature that fails names nobody");
    assert_eq!(wrote(name.cause("match", "never-asked")).await, Wrote::Gone);
    assert_eq!(wrote(x0k_cell_cog::journal_name::turn_cause("match", "00112233aabbccdd", "m/agent")).await,
        Wrote::NotHeld { journal: "00112233aabbccdd".into() });
    assert_eq!(wrote("cell:match".into()).await, Wrote::BeforeTurns);
    assert_eq!(wrote("work_loop:Stopped".into()).await, Wrote::NoCell);
    assert_eq!(wrote(name.cause("match", &"x".repeat(200))).await.answer().to_json().expect("plain data"),
        serde_json::json!({ "state": "digested" }));
    let theirs = ed25519_dalek::SigningKey::from_bytes(&[2; 32]);
    let (claim, claimed) = signed(&theirs, &name.cause("match", "m/agent"));
    assert_eq!(live.who_wrote(&claim, &claimed).await.expect("answered").answer().to_json().expect("plain data"),
        serde_json::json!({ "state": "claimed", "writer": hex::encode(theirs.verifying_key().to_bytes()) }),
        "a peer's fact naming this host's turn is its claim, never the turn's agent");
    drop(name);
    live.stop().await;
    let _ = std::fs::remove_dir_all(&dir);
}

/// What a cell that declares one never-journaled input field declares.
fn declaring() -> x0k_cell_manifest::NeverJournaled {
    let manifest: x0k_cell_manifest::CellManifest = serde_json::from_value(serde_json::json!({
        "view": "match", "cog": { "source": "cog/match.gls" },
        "binding": { "slot": "match.surface", "surface": { "kind": "seed", "name": "match" }, "source": {},
            "intents": [{ "kind": "match.move", "action": { "action": "fold", "entry": "move" } }] },
        "services": [],
        "operations": [{ "verb": "match.move", "side_effect": "non_idempotent", "description": "fixture",
            "never_journaled": ["player"],
            "input_schema": { "type": "object", "properties": { "player": { "type": "integer" } } } }]
    })).expect("the manifest");
    x0k_cell_manifest::NeverJournaled::of(&manifest)
}

/// A host over `dir` holding the never-journaled key.
async fn keyed(dir: &Path) -> CellHost {
    host(dir).await.with_never_journaled_key(Arc::new(|| true))
}

/// A cell that declares never-journaled inputs is seated only on a host that
/// holds the never-journaled key: an unkeyed host seated directly, past any
/// embedder, refuses it by name, leaves the journal as it was and resumes
/// none of its cog, and a keyed host seats it and its cog replies.
#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn an_unkeyed_host_seats_no_cell_that_declares_never_journaled_inputs_and_writes_no_row() {
    let dir = std::env::temp_dir().join(format!("x0k-cell-host-unkeyed-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    let declared = declaring();
    assert!(declared.any(), "the fixture declares a never-journaled field");
    let live = keyed(&dir).await;
    let cell = live.seat("match", RULES, &declared, vec![moves()]).await.expect("seated on a keyed host");
    let first = live.input("match", "m1", "move", placing(1, 0), InputClass::Write, ANSWERED).await.expect("asked");
    live.stop().await;

    let journal = dir.join("journal.x0kj");
    let unkeyed = host(&dir).await;
    let before = std::fs::read(&journal).expect("the journal");
    let refused = unkeyed.seat("match", RULES, &declared, vec![moves()]).await;
    assert!(matches!(&refused, Err(CellHostRefused::NotIncarnated { cell }) if cell == "match"),
        "an unkeyed host seats no declaring cell, by name: {refused:?}");
    let carried = unkeyed.seat_carried("match", b"not read", &declared, vec![moves()]).await;
    assert!(matches!(&carried, Err(CellHostRefused::NotIncarnated { .. })), "nor as a carried cell: {carried:?}");
    assert!(matches!(unkeyed.may_seat("match", &declared), Err(CellHostRefused::NotIncarnated { .. })));
    assert!(matches!(unkeyed.input("match", "m1", "move", placing(1, 0), InputClass::Write, ANSWERED).await,
        Err(CellHostRefused::NotSeated(_))), "its cog was not resumed");
    assert_eq!(std::fs::read(&journal).expect("the journal"), before, "the refused seatings wrote no row");
    unkeyed.stop().await;

    let later = keyed(&dir).await;
    assert_eq!(later.seat("match", RULES, &declared, vec![moves()]).await.expect("seated keyed"), cell, "the same cog, resumed");
    assert_eq!(later.input("match", "m1", "move", placing(1, 0), InputClass::Write, ANSWERED).await.expect("asked"), first,
        "answered from the journal");
    assert_eq!(later.input("match", "m2", "move", placing(2, 4), InputClass::Write, ANSWERED).await.expect("asked"),
        placed([1, 0, 0, 0, 2, 0, 0, 0, 0], 0), "and its cog replies");
    later.stop().await;
    let _ = std::fs::remove_dir_all(&dir);
}
```
