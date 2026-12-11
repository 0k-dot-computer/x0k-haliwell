# Cells as cogs

```turtle folio:document
implementation:platform\/cell-cog a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "x0k-cell-cog: where a cell that runs as a cog on the machine is proved. A cell is a declaration with no host of its own; its instance is one long-lived cog whose program declares the interfaces it uses and serves its verb calls. The crate holds the proofs, each running a cell's own program on the simulated machine, and the table they are run at. Admission of a cell from its manifest joins it here." ;
    x0k:concerns "shared-runtime", "cells", "cogs" ;
    x0k:cites implementation:platform\/runtime,
        implementation:platform\/runtime-plan,
        implementation:malleable-runtime\/repl-cell-cog,
        implementation:platform\/cell-cog-match ;
    x0k:implements architecture:machine-of-cogs ;
    x0k:motivatedBy intent:d65aef79-4638-1a4e-57f2-643f7b677115 ;
    folio:tangleCrate "crates/x0k-cell-cog" ;
    folio:tangleRoot "src/lib.rs" .
```

A cell is a declaration and has no host of its own (`machine-of-cogs` §2).
Its instance is a cog, and the cog's program is an ordinary program of the
machine. Three things a cell's program had under its old host are not
carried over, because the machine already says each of them:

- A fold answered one call and was gone. A cell's cog is long-lived: it
  receives a call through the machine's serve interface, answers it,
  replies and receives again, so one journal holds every call it served.
- A fold named an effect by text, `service/operation`, and stopped with a
  request for it. A cell's program declares each interface it uses as an
  `eff` block and performs an operation by calling it. The declared
  interfaces are the program's signature: the compiler checks every call
  against them, and admission reads from them which handlers the cog needs.
- A fold's step was a type of its own. A machine program's stop is the
  machine's.

Cells are not ported to this by an adapter. Each is rewritten when it
moves, the `repl` cell first
(`x0k:implementation/malleable-runtime/repl-cell-cog`).

A cell's program may `use` any Gallowglass module the repository ships,
the corpus prelude's `Core.Json` among them, and reaches it as every other
host does: under the self-host's one list of roots
(`x0k:implementation/plan-vm/self-host`, `module_closure`), in its module
checkout (`module_checkout`). The closure of the source
is compiled with it, so the program
carries the laws of what it uses. A source that uses nothing needs no
checkout; one that uses a module where no checkout is found, or a
module no root holds, is no program, and says which.

<a name="chunk-manifest"></a><sub>[`Cargo.toml`](../../crates/x0k-cell-cog/Cargo.toml) · `#manifest`</sub>

```toml {#manifest file="Cargo.toml"}
[package]
name = "x0k-cell-cog"
version = "0.1.0"
edition = { workspace = true }
license = "MIT"
description = "Cells as cogs on the machine: the proofs that a cell's own program, declaring its interfaces and serving its verb calls, runs as one long-running cog, and the simulated table they are run at."
repository = "https://github.com/0k-dot-computer/x0k-haliwell"
readme = "../../README.md"
keywords = ["haliwell", "wasm", "wasmtime", "capabilities", "sandbox"]

[dependencies]
# Optional PLAN/Gallowglass cell carrier and compiler; default on in the
# monorepo and severed by publications that embed only native/WASM runtimes.
num-bigint = { version = "0.4", optional = true }
# A journal's rows are copied between simulated stores as their bytes.
x0k-journal = { path = "../x0k-journal", version = "0.1.0" }
x0k-runtime = { path = "../x0k-runtime", features = ["sim"] , version = "0.1.0" }
x0k-runtime-contract = { path = "../x0k-runtime-contract", version = "0.1.0" }
# A seating is given what the cell's checked manifest declares never journaled.
x0k-cell-manifest = { path = "../x0k-cell-manifest", version = "0.1.0" }

blake3 = "1"
# A journal's id is drawn from the OS's random source.
getrandom = "0.3"
hex = "0.4.3"
sha2 = "0.10"
thiserror = { workspace = true }
tracing = { workspace = true }
tokio = { workspace = true, features = ["rt-multi-thread"] }
x0k-runtime-native = { path = "../x0k-runtime-native", default-features = false , version = "0.1.0" }
x0k-runtime-wasm = { path = "../x0k-runtime-wasm", optional = true , version = "0.1.0" }

[features]
default = [ "wasm"]
plan = [] # severed in this publication: its dependency is not published; enabling it does not build
wasm = ["dep:x0k-runtime-wasm"]
x0k-spine = [] # severed in this publication: its dependency is not published; enabling it does not build
x0k-checkout = [] # severed in this publication: its dependency is not published; enabling it does not build

[dev-dependencies]
# The carrier's cost law reads a plan fixture as JSON.
serde_json = { workspace = true }
tokio = { workspace = true, features = ["macros", "rt-multi-thread"] }
# The host's cause test signs the facts it reads causes from.
ed25519-dalek = "2"
```

<a name="chunk-compiler-build"></a><sub>[`build.rs`](../../crates/x0k-cell-cog/build.rs) · `#compiler-build`</sub>

```rust {#compiler-build file="build.rs"}
fn main() {
    if std::env::var_os("CARGO_FEATURE_PLAN").is_none() {
        return;
    }
    let cwd = std::env::current_dir().expect("current_dir");
    let mut dir = cwd.as_path();
    let compiler = loop {
        let candidate = dir.join("third-party/gallowglass/compiler/dist/Compiler.plan");
        if candidate.is_file() {
            break candidate;
        }
        dir = dir
            .parent()
            .expect("third-party/gallowglass/compiler/dist/Compiler.plan not found in ancestors");
    };
    println!("cargo:rerun-if-changed={}", compiler.display());
    println!("cargo:rustc-env=X0K_GALLOWGLASS_COMPILER={}", compiler.display());
}
```


## The table

Every proof seats a cell's program the same way, so the seating is the
crate's library. A `Table` is a simulated machine with the cell's cog
admitted on it once, under the machine's serve interface and whatever
interfaces the proof installs. A call is a client cog of its own: a
program written by hand that calls the cell's cog once with a verb and a
body and ends with the answer, which is how any cog reaches another. A
crash stops the machine as the simulator's crashes do, and every cog the
store holds that has not ended, the cell's and any client's whose call
was under way, is opened on a fresh machine over the store and the
handlers the crash left, as a later process opens them. A request can also be asked from outside the machine under an id, as a
face asks. A call can also
be begun and not run, so a proof can stop the machine partway through it.
The cell's cog can be evolved to another program the machine was told of
when the cell was seated. A table can be set over another world, and a cog's journal copied up to a
row into a store of its own, which is how a proof puts the same rows on
a second machine or goes back to an earlier point of a journal.

<a name="chunk-lib"></a><sub>[`src/lib.rs`](../../crates/x0k-cell-cog/src/lib.rs) · `#lib`</sub>

```rust {#lib file="src/lib.rs"}
//! Cells as cogs on the machine (`corpora/x0k/implementation/platform/cell-cog.md`).
//! The proofs are this crate's tests; what they share is here: a cell's
//! cog seated on the simulated machine, and client cogs that call it.

#[cfg(feature = "plan")]
use std::collections::BTreeMap;

#[cfg(feature = "plan")]
use num_bigint::BigUint;
#[cfg(feature = "plan")]
use x0k_journal::{ByteRow, Recorded};
#[cfg(feature = "plan")]
use x0k_plan::embed::Program;
#[cfg(feature = "plan")]
use x0k_plan::eval::Evaluator;
#[cfg(feature = "plan")]
use x0k_plan::selfhost::{module_checkout, module_closure, scan_use_deps, CogCache, CogCompiler};
#[cfg(feature = "plan")]
use x0k_plan::signature::{interface_pin, SHARED_NAMER};
#[cfg(not(feature = "plan"))]
const SHARED_NAMER: &str = "x0k";
#[cfg(feature = "plan")]
use x0k_plan::value::{app, law, nat_u, V};
use x0k_runtime::budget::Budget;
#[cfg(feature = "plan")]
use x0k_runtime::ids::{CogId, Tag};
use x0k_runtime::ids::{InterfacePin, OpName};
use x0k_runtime::install::{Install, MachineHandler};
use x0k_runtime::machine::CogSpec;
#[cfg(feature = "plan")]
use x0k_runtime::row::Ended;
#[cfg(feature = "plan")]
use x0k_runtime::sim::{terminal, Crash, Sim, Store, World};
#[cfg(feature = "plan")]
use x0k_runtime::EvolveRefused;
use x0k_runtime_contract::Datum;
#[cfg(feature = "plan")]
use x0k_runtime_plan::{PlanAdapter, PlanProgram};

/// The name a machine's programs hold the cell's under.
pub const CELL: &str = "cell";

/// The name they hold a client's under.
#[cfg(feature = "plan")]
const CLIENT: &str = "client";

/// Adapter name shared by [`CogSpec`] admission and [`host::CellAdapter::caps`].
pub(crate) const CELL_ADAPTER_NAME: &str = if cfg!(feature = "plan") { "plan" } else { "haliwell" };

pub fn text_datum(text: &str) -> Datum {
    Datum::Text(text.into())
}

pub fn int(n: u64) -> Datum {
    Datum::Integer(n.into())
}

pub fn object<const N: usize>(fields: [(&str, Datum); N]) -> Datum {
    Datum::map(fields)
}

/// `install`, answering the interface a source declares under its name
/// as `namer` named it: `x0k` for the machine's and a shared edge's, a
/// cell's [`x0k_plan::signature::cell_namer`] for one a cell offers, and
/// the module's name for one a cell's source declares as its own.
pub fn declared_by_source(namer: &str, install: Install) -> Install {
    let ops: Vec<&str> = install.ops.keys().map(|op| op.0.as_str()).collect();
    #[cfg(feature = "plan")]
    let pin = interface_pin(namer, &install.name, &ops).expect("an interface value pins");
    #[cfg(not(feature = "plan"))]
    let pin = {
        let mut h = blake3::Hasher::new();
        h.update(b"haliwell-interface-pin-v1 ");
        h.update(namer.as_bytes());
        h.update(b" ");
        h.update(install.name.as_bytes());
        for op in &ops {
            h.update(b" ");
            h.update(op.as_bytes());
        }
        format!("haliwell:{namer}:{}", hex::encode(&h.finalize().as_bytes()[..16]))
    };
    Install { interface: InterfacePin(pin), ..install }
}

/// The Gallowglass compiler's seed, as this build carries it.
#[cfg(feature = "plan")]
const COMPILER: &[u8] = include_bytes!(env!("X0K_GALLOWGLASS_COMPILER"));

/// `source`, the module `module`, compiled by the compiler this build
/// carries with the modules it uses, found under the self-host's roots: the
/// program a cell's cog runs, or why the source is none.
#[cfg(feature = "plan")]
pub fn compile_cell(source: &str, module: &str) -> Result<PlanProgram, x0k_plan::eval::EvalError> {
    let unresolved = |detail: String| x0k_plan::eval::EvalError::InvalidInput { context: "a cell's modules", detail };
    let closure = if scan_use_deps(source).is_empty() {
        Vec::new()
    } else {
        let checkout = module_checkout().ok_or_else(|| unresolved(format!("{module} uses modules and no checkout is found")))?;
        module_closure(source, module, &checkout)?
    };
    let uses: Vec<(&str, &str)> = closure.iter().map(|used| (used.name.as_str(), used.source.as_str())).collect();
    let mut compiler = CogCompiler::new(COMPILER.to_vec(), CogCache::shared());
    Program::compile_using(&mut Evaluator::new(), &mut compiler, source, module, "main", &uses).map(PlanProgram::new)
}

/// `source` compiled, for a proof whose source is the repository's own.
#[cfg(feature = "plan")]
pub fn compiled(source: &str, module: &str) -> PlanProgram {
    compile_cell(source, module).expect("the cell compiles")
}

/// A client written by hand: it calls the cell, tag 0, with its input, and
/// ends with the answer.
#[cfg(feature = "plan")]
fn calls_once() -> V {
    let quoted = |value: V| app(nat_u(0), value);
    let applied = |f: V, x: V| app(app(nat_u(0), f), x);
    let k = law(BigUint::from(1u32), nat_u(0), applied(quoted(nat_u(1)), nat_u(1)));
    law(BigUint::from(1u32), nat_u(0), applied(applied(applied(quoted(nat_u(0)), quoted(nat_u(0))), nat_u(1)), quoted(k)))
}

fn spec(program: &str, nonce: &str, input: Datum, installs: Vec<Install>) -> CogSpec {
    CogSpec {
        adapter: CELL_ADAPTER_NAME, program: program.into(), interpreter: Datum::Null, input, installs, budget: Budget::default(),
        nonce: nonce.into(), contained: false, rests_on_input: false,
    }
}

/// The cog a cell's program is admitted as: under the machine's serve
/// interface, then `installs`.
pub fn cell_spec(installs: Vec<Install>) -> CogSpec {
    cell_spec_named(CELL, CELL, installs)
}

/// The cog the cell named `nonce` is admitted as, running the program
/// named `program`.
pub fn cell_spec_named(program: &str, nonce: &str, installs: Vec<Install>) -> CogSpec {
    cell_spec_admitted(program, nonce, Datum::Null, installs)
}

/// The cog the cell named `nonce` is admitted as, running the program
/// named `program` on `input`: what its admission records beside its
/// installs, and so part of its id. A carried cell's is the record it left
/// behind sealed (`cell-substrate` §6), which its carrier never reads.
pub fn cell_spec_admitted(program: &str, nonce: &str, input: Datum, installs: Vec<Install>) -> CogSpec {
    let installs = std::iter::once(declared_by_source(SHARED_NAMER, MachineHandler::Serve.install("Serve"))).chain(installs).collect();
    spec(program, nonce, input, installs)
}

/// The install of an interface a cell's program declares as `name`, named
/// by `namer`, with the operations `ops` as its handler declares them,
/// answered by the host's edge `artifact`.
pub fn edge_install(namer: &str, name: &str, ops: &[(&str, x0k_runtime_contract::Declaration)], artifact: &str) -> Install {
    declared_by_source(namer, Install {
        interface: InterfacePin(String::new()), name: name.to_string(),
        ops: ops.iter().map(|(op, declared)| (OpName(op.to_string()), *declared)).collect(),
        handler: x0k_runtime::install::HandlerRef::Edge(x0k_runtime_contract::Binding {
            artifact: artifact.to_string(), interface: artifact.to_string(), admission: "cell".to_string(),
        }),
        scopes: Default::default(), shapes: Default::default(),
    })
}

#[cfg(feature = "plan")]
pub mod carrier;
pub mod host;
pub mod journal_name;

/// The match's rules changed, from the rules `v1`: the state also counts
/// the moves made, and a state handed over without the count is given it
/// from its board.
#[cfg(feature = "plan")]
pub fn match_rules_v2(v1: &str) -> String {
    let state = "  = λ board turn → JObj (put (key \"board\") board (put (key \"turn\") (JNum turn) JSeqNil))";
    let counted = "  = λ board turn → JObj (put (key \"board\") board (put (key \"turn\") (JNum turn)\n      (put (key \"moves\") (JNum (count (cells_of board))) JSeqNil)))";
    let count = "let count : Json → {} Nat\n  = λ cells → match cells {\n      | JSeqCons cell rest →\n          Reaver.BPLAN.add (if (Reaver.BPLAN.eq (num_of cell) 0) then 0 else 1) (count rest)\n      | _ → 0\n    }\n\nlet state_of : Json → Nat → {} Json";
    let (kept, migrated) = ("      | kept → kept", "      | kept → state_of (field (key \"board\") kept) (num_of (field (key \"turn\") kept))");
    for part in [state, "let state_of : Json → Nat → {} Json", kept] {
        assert_eq!(v1.matches(part).count(), 1, "the rules no longer hold {part:?}");
    }
    v1.replace(state, counted).replace("let state_of : Json → Nat → {} Json", count).replace(kept, migrated)
}

/// A cell's cog on the simulated machine, and what calls it.
#[cfg(feature = "plan")]
pub struct Table {
    pub sim: Sim<PlanAdapter>,
    /// The cell's cog.
    pub cell: CogId,
    programs: BTreeMap<String, PlanProgram>,
    /// What a client reaches the cell's cog through.
    reach: Install,
    calls: usize,
}

#[cfg(feature = "plan")]
impl Table {
    /// Seat `program` as a cell's cog in `world`: admitted once, with the
    /// machine's serve interface and then `installs`. With `every`, the
    /// machine keeps a checkpoint of it each that many rows.
    pub fn seat(program: PlanProgram, installs: Vec<Install>, world: World, every: Option<u64>) -> Table {
        Table::seat_knowing(program, Vec::new(), installs, world, every)
    }

    /// Seat `program` as `seat` does, on a machine that also knows each
    /// program of `later` by its name: what the cell may be evolved to.
    pub fn seat_knowing(program: PlanProgram, later: Vec<(&str, PlanProgram)>, installs: Vec<Install>, world: World,
        every: Option<u64>) -> Table {
        let installs: Vec<Install> =
            std::iter::once(declared_by_source(SHARED_NAMER, MachineHandler::Serve.install("Serve"))).chain(installs).collect();
        // A cog's id is its admission's, so a machine that admits the cell
        // once says what a client's handle names.
        let mut probe = Sim::new(PlanAdapter, BTreeMap::from([(CELL.to_string(), program.clone())]), World::default());
        let slot = probe.admit(spec(CELL, CELL, Datum::Null, installs.clone()));
        let cell = probe.machine.cog_id(slot).expect("admitted").clone();
        let reach = MachineHandler::Cog { cog_id: cell.as_str().to_string() }.install("Cell");
        let call = BTreeMap::from([(0, Tag { interface: reach.interface.clone(), op: OpName("call".into()) })]);
        let programs: BTreeMap<String, PlanProgram> =
            [(CELL.to_string(), program), (CLIENT.to_string(), PlanProgram::from_value(calls_once(), call))].into_iter()
                .chain(later.into_iter().map(|(name, program)| (name.to_string(), program))).collect();
        let mut sim = Sim::new(PlanAdapter, programs.clone(), world);
        if let Some(every) = every {
            sim.machine.checkpoint_every(every);
        }
        let seated = sim.admit(spec(CELL, CELL, Datum::Null, installs));
        assert_eq!(sim.machine.cog_id(seated), Some(&cell), "the cell is the cog a client's handle names");
        Table { sim, cell, programs, reach, calls: 0 }
    }

    /// Admit a client cog for one call of the verb `entry` with `body`, and
    /// run nothing: the client's cog.
    pub fn begin(&mut self, entry: &str, body: Datum) -> CogId {
        let verb = object([("entry", text_datum(entry)), ("body", body)]);
        let client = self.sim.admit(spec(CLIENT, &format!("client-{}", self.calls), verb, vec![self.reach.clone()]));
        self.calls += 1;
        self.sim.machine.cog_id(client).expect("admitted").clone()
    }

    /// What the client `client` ended with: what the cell answered it.
    pub fn ended(&self, client: &CogId) -> Option<Ended> {
        terminal(&self.sim.world.store, client)
    }

    /// One call of the verb `entry` with `body`, from a client cog of its
    /// own, run until the machine is idle: what the client ended with.
    pub fn call(&mut self, entry: &str, body: Datum) -> Option<Ended> {
        let client = self.begin(entry, body);
        self.sim.run(None);
        self.ended(&client)
    }

    /// Give the cell the verb `entry` with `body` as an input from outside
    /// the machine, under its caller's `id`, and run nothing.
    pub fn begin_input(&mut self, id: &str, entry: &str, body: Datum) {
        let verb = object([("entry", text_datum(entry)), ("body", body)]);
        self.sim.input(&self.cell, id, verb, x0k_runtime::machine::InputClass::Write);
    }

    /// Give the input as `begin_input` does and run until the machine is
    /// idle: what the cog replied, or `None` while it owes a reply or once
    /// it ended without one.
    pub fn input(&mut self, id: &str, entry: &str, body: Datum) -> Option<Datum> {
        self.begin_input(id, entry, body);
        self.sim.run(None);
        self.sim.world.outcomes.get(id).and_then(|outcome| outcome.clone().ok())
    }

    /// Evolve the cell's cog to the program named `program`, and run until
    /// the machine is idle.
    pub fn evolve(&mut self, program: &str) -> Result<(), EvolveRefused> {
        let cog = self.sim.machine.cog_of(&self.cell).ok_or(EvolveRefused::NotHeld)?;
        self.sim.evolve(cog, program)?;
        self.sim.run(None);
        Ok(())
    }

    /// This table on a fresh machine over `world`: every cog the world's
    /// store holds that has not ended is opened, and the machine run until
    /// it is idle. With `every`, it keeps a checkpoint each that many rows.
    pub fn over(&self, world: World, every: Option<u64>) -> Table {
        let mut sim = Sim::new(PlanAdapter, self.programs.clone(), world);
        if let Some(every) = every {
            sim.machine.checkpoint_every(every);
        }
        for cog_id in sim.world.store.cog_ids() {
            if terminal(&sim.world.store, &cog_id).is_none() {
                sim.open(cog_id, Budget::default());
            }
        }
        sim.run(None);
        Table { sim, cell: self.cell.clone(), programs: self.programs.clone(), reach: self.reach.clone(), calls: self.calls }
    }

    /// Crash the machine as `crash` says, and go on over what the crash
    /// left: the store, the checkpoints and the world's handlers.
    pub fn crash(self, crash: Crash, every: Option<u64>) -> Table {
        let Table { sim, cell, programs, reach, calls } = self;
        let world = sim.crash(crash);
        let mut placeholder = Sim::new(PlanAdapter, programs.clone(), World::default());
        placeholder.run(None);
        Table { sim: placeholder, cell, programs, reach, calls }.over(world, every)
    }
}

/// A store holding the first `rows` rows of `cog`'s journal in `store`, all
/// durable, and nothing else.
#[cfg(feature = "plan")]
pub fn up_to(store: &Store, cog: &CogId, rows: usize) -> Store {
    let mut copy = Store::default();
    let copied = store.read(cog).into_iter().take(rows).map(|recorded| Recorded {
        execution: recorded.execution, position: recorded.position, seq: recorded.seq,
        row: ByteRow::new(recorded.row.body.kind(), recorded.row.to_datum().to_cbor()),
    });
    copy.take_in(cog, copied).expect("a journal's own rows are taken in");
    copy
}
```
