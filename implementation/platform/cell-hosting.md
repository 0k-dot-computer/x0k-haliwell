# The hosting half: x0k-cell-hosting

```turtle folio:document
implementation:platform\/cell-hosting a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "x0k-cell-hosting is the execution host's half of what x0k-operations held: the code that hosts cells, which x0k-haliwell runs and x0kd does not, and which an embedded host links. It reaches storage, identity and the world only through edges its embedder hands it: the facts spine and the lease a fence names, and the storage owner whose writer signs every act. An x0k node hands it x0kd-backed edges; another host hands it its own, and a test hands it edges in memory. Nothing in it names x0kd, and nothing in it hosts a REPL session: those are x0k-session-hosting's. Its part here is a carried cell's facts and views: the handlers its Facts and Views installs are answered by, over the spine and the views its host hands it." ;
    x0k:concerns "execution-host", "edges", "embedding", "storage-owner" ;
    x0k:cites implementation:platform\/haliwell-process,
        implementation:malleable-runtime\/facts-edge,
        implementation:malleable-runtime\/owner-edge,
        implementation:platform\/session-hosting,
        implementation:malleable-runtime\/views,
        architecture:core-and-edges,
        architecture:servitor-as-cell ;
    x0k:motivatedBy intent:49bf0a79-da0f-8c62-db84-3dd60402933f ;
    folio:tangleCrate "crates/x0k-cell-hosting" ;
    folio:tangleRoot "src/lib.rs" .
```

The execution host (`x0k:implementation/platform/haliwell-process`) hosts
cells and sessions. Embedded is a supported way to run it: the host reaches
storage, identity and the world only through edges its embedder supplies
(`x0k:architecture/core-and-edges` §2 and §4: an edge is constructed from
explicit handles, and an implementation never imports the containing daemon
to discover its authority). An x0k node supplies edges backed by x0kd;
another host supplies its own; a test supplies them in memory. This crate is
that half. It depends on edge traits and on the runtime, never on x0kd's
crates, and `cargo tree -p x0k-cell-hosting -e normal` names neither
x0k-daemon nor x0k-operations. An embedded host does not host REPL
sessions, so the normal closure names no REPL crate either (no
x0k-repl-host, x0k-repl-session or x0k-cog-edge) and no generator: a
host's sessions, their profiles and the mount a profile names are
x0k-session-hosting's (`x0k:implementation/platform/session-hosting`).

What holds:

1. **The edges are traits the embedder implements.** The facts spine and
   the lease a fence names (`facts`, `lease`), and the storage owner a host
   commits, probes and incarnates through. Each is the narrowest shape a
   caller already used; x0k-operations implements them over x0kd's store and services and re-exports them where
   they stood, so its callers are unchanged.
2. **Key custody stays with the owner.** The host signs nothing: an act is
   signed by the storage owner's writer when the owner makes it
   (`OwnerOps::commit`), and a spine's write by the spine's own writer. No
   operation here answers a key or takes one.
3. **A carried cell's facts and views are answered here.** The handlers
   its `Facts` and `Views` installs are answered by commit and read through
   the spine and the views their host hands them, and build neither.
4. **Embedded, it runs with no x0kd.** The embedded check asks a carried
   cell's handlers over a store in memory.

The rest of x0k-operations' hosting half (cog incarnation with the carried,
roster and services modules, the in-process hosting tests) comes here a
module group at a time; the host's control channel is defined with the
slice whose code calls it.

<a name="chunk-hosting-manifest"></a><sub>[`Cargo.toml`](../../crates/x0k-cell-hosting/Cargo.toml) · `#hosting-manifest`</sub>

```toml {#hosting-manifest file="Cargo.toml"}
[package]
name = "x0k-cell-hosting"
version = "0.1.0"
edition = { workspace = true }
license = "MIT"
description = "x0k-cell-hosting: the execution host's half, over edges its embedder hands it: facts and the storage owner."
repository = "https://github.com/0k-dot-computer/x0k-haliwell"
readme = "../../README.md"
keywords = ["haliwell", "wasm", "wasmtime", "capabilities", "sandbox"]

[dependencies]
anyhow = { workspace = true }
serde = { workspace = true }
serde_json = { workspace = true }
thiserror = { workspace = true }
tokio = { workspace = true, features = ["rt", "sync", "time"] }
toml = "0.8"
tracing = { workspace = true }
zeroize = "1.8"
x0k-runtime-contract = { path = "../x0k-runtime-contract", version = "0.1.0" }
x0k-runtime = { path = "../x0k-runtime", version = "0.1.0" }
# A carried cell's handlers: the carrier's operations, the read sets and
# write modes a manifest declares, the handler trait, and the canonical
# JSON a fact's value is netted by.
blake3 = "1.5"
chrono = { workspace = true }
x0k-cell-cog = { path = "../x0k-cell-cog", default-features = false , version = "0.1.0" }
x0k-cell-manifest = { path = "../x0k-cell-manifest", version = "0.1.0" }
# The value a derived shape spells its type in.
x0k-datum = { path = "../x0k-datum", version = "0.1.0" }
x0k-journal = { path = "../x0k-journal", version = "0.1.0" }
x0k-runtime-native = { path = "../x0k-runtime-native", default-features = false , version = "0.1.0" }
# Embeddable host key custody, SHA-256 verification, ephemeral in-memory dir, and optional WASM sandbox.
ed25519-dalek = "2.1"
hex = "0.4.3"
rand = "0.9"
sha2 = "0.10"
tempfile = "3"
x0k-runtime-wasm = { path = "../x0k-runtime-wasm", optional = true , version = "0.1.0" }

[features]
default = [ "wasm"]
plan = [] # severed in this publication: not supported here; the crate declares it, this publication does not enable it
wasm = ["dep:x0k-runtime-wasm", "x0k-cell-cog/wasm"]
x0k-spine = [] # severed in this publication: its dependency is not published; enabling it does not build
# What a test outside this crate reaches of a carried cell's facts: the
# commit a call asks, and a commit held in flight under a fence.
test-support = []

[dev-dependencies]
tempfile = "3"
tokio = { workspace = true, features = ["macros", "rt-multi-thread", "time"] }
```

<a name="chunk-hosting-lib"></a><sub>[`src/lib.rs`](../../crates/x0k-cell-hosting/src/lib.rs) · `#hosting-lib`</sub>

```rust {#hosting-lib file="src/lib.rs"}
//! `x0k-cell-hosting` (`corpora/x0k/implementation/platform/cell-hosting.md`):
//! the execution host's half, over the edges its embedder hands it.

#[cfg(feature = "x0k-spine")]
pub mod carried;
#[cfg(feature = "x0k-spine")]
pub mod edges;
pub mod embedded;
pub mod handler_table;
pub mod host_supplied;
pub mod never_journaled;
```

## The edges a host is handed

<a name="chunk-hosting-edges"></a><sub>[`src/edges.rs`](../../crates/x0k-cell-hosting/src/edges.rs) · `#hosting-edges`</sub>

```rust {#hosting-edges file="src/edges.rs"}
//! The edges a host is handed by its embedder
//! (`corpora/x0k/implementation/platform/cell-hosting.md`).

pub mod facts;
pub mod owner;
pub mod views;
```

### Facts, and the lease a fence names

The facts edge (`x0k:implementation/malleable-runtime/facts-edge`) asks a
spine three things, after it has checked the request: write an act, read a
selection at a cut, and say whether anything under a prefix moved after a
cut. A spine never widens what the edge admitted. The edge asks a lease one
thing: how it reads now. The lease's owner answers; the edge decides only
whether the fence holds. The spine, the lease, and the words both answer in
are here; the edge that checks a request, and the spine file x0kd's node
opens, stay in x0k-operations.

Every refusal is typed, and each says which of the contract's three
failures it is: a refusal did nothing; a spine that was not reached wrote
nothing; a write that may have reached it is unknown, and its probe
settles it.

<a name="chunk-hosting-facts"></a><sub>[`src/edges/facts.rs`](../../crates/x0k-cell-hosting/src/edges/facts.rs) · `#hosting-facts`</sub>

```rust {#hosting-facts file="src/edges/facts.rs"}
//! The facts spine and the lease a fence names, as a host is handed them
//! (`corpora/x0k/implementation/platform/cell-hosting.md`).

use std::fmt;
use std::path::PathBuf;

use serde::{Deserialize, Serialize};
use x0k_fact_projection::relation_graph::StampedFact;
use x0k_fact_projection::FactEntry;
use x0k_runtime_contract::EdgeFailure;

/// The service id the edge is mounted under.
pub const FACTS_SERVICE: &str = "facts";

/// A point in one spine's arrival order: the store's incarnation and an
/// arrival index of it.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct Cut {
    pub store: String,
    pub arrival: u64,
}


/// Which entities a read reads.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum Selection {
    /// Every entity whose name begins with the prefix; the empty prefix is
    /// the whole region.
    Prefix(String),
    /// Exactly the entities named.
    Entities(Vec<String>),
}

impl Selection {
    /// The read-set scope a read of the entities under `prefix` names:
    /// `facts/<prefix>`.
    pub fn scope(prefix: &str) -> String {
        format!("{FACTS_SERVICE}/{prefix}")
    }

    /// The read-set scopes a read of this selection names.
    pub fn scopes(&self) -> Vec<String> {
        match self {
            Selection::Prefix(prefix) => vec![Selection::scope(prefix)],
            Selection::Entities(entities) => entities.iter().map(|entity| Selection::scope(entity)).collect(),
        }
    }
}

/// What a commit read: the entities it depends on, and the classes and id
/// prefixes whose entities it read, as of a cut of this spine.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct Precondition {
    pub cut: Cut,
    pub entities: Vec<String>,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub classes: Vec<String>,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub prefixes: Vec<String>,
}
/// Why the edge answered no value.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum FactsEdgeError {
    /// The edge has no operation of this name.
    NoOperation(String),
    /// The request is not the operation's shape.
    Effect { operation: &'static str, why: String },
    /// The invocation's read set does not cover the scope, or the
    /// invocation was handed none.
    OutsideReadSet { scope: String },
    /// A write names an entity outside every facts scope the invocation
    /// was granted.
    OutsideDomain { entity: String },
    /// More facts than the operation's bound.
    OverBound { operation: &'static str, facts: u64, bound: u64 },
    /// The fence names a lease held at another generation, or by no one.
    StaleFence { resource: String, fenced: u64, held: Option<u64> },
    /// The fence names a lease that cannot be read as held.
    FenceUnreadable { resource: String, why: String },
    /// An entity a commit read changed after its cut; nothing was written.
    StaleBase { cut: Cut, entities: usize },
    /// A commit named an act the spine holds with other facts.
    ActConflict { act: String },
    /// The spine was opened to read, and holds no writer.
    NoWriter,
    /// The spine was handed no storage owner to commit through.
    NoOwner,
    /// No spine file is at the path the spine was handed.
    NoSpine { path: PathBuf },
    /// A cut of another store, or past this one's head.
    ForeignCut { cut: Cut, head: Cut },
    /// A watch handle this edge did not mint.
    Handle { handle: String, why: String },
    /// The spine was not reached; nothing was written.
    Spine { why: String },
    /// The write may have reached the spine, and whether it did is not known.
    Unknown { why: String },
    /// A leased act reached the owner past its caller's not-after; it was not
    /// performed, and a resend is refused again.
    PastNotAfter,
    /// The act's cog incarnation is superseded: the owner has issued its cell the
    /// newer cog incarnation `current`, and commits nothing for the act.
    Superseded { current: u64 },
    /// A leased cell's commit for `call` has no caller's deadline to be made
    /// before, so it is not performed.
    NoDeadline { call: String },
    /// The owner was not reached, and the act `act` is journaled as a
    /// proposal: it is made once the owner answers again, and nothing is
    /// committed yet.
    Proposed { act: String },
    /// The cell `cell` already has `pending` proposals waiting for the
    /// owner, its cap of `cap`, so this act is not journaled and not
    /// performed.
    ProposalsFull { cell: String, pending: usize, cap: usize },
}

impl FactsEdgeError {
    /// The runtime contract's failure this is.
    pub fn failure(&self) -> EdgeFailure {
        match self {
            FactsEdgeError::Unknown { .. } | FactsEdgeError::Proposed { .. } => EdgeFailure::Unknown(self.to_string()),
            FactsEdgeError::Spine { .. } | FactsEdgeError::NoSpine { .. } | FactsEdgeError::NoOwner
            | FactsEdgeError::NoDeadline { .. } | FactsEdgeError::ProposalsFull { .. } => EdgeFailure::NotPerformed(self.to_string()),
            _ => EdgeFailure::Refused(self.to_string()),
        }
    }
}

impl fmt::Display for FactsEdgeError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            FactsEdgeError::NoOperation(operation) => {
                write!(f, "the facts edge has no operation {operation:?}; it has append, retract, commit, read and watch")
            }
            FactsEdgeError::Effect { operation, why } => write!(f, "a facts/{operation} request: {why}"),
            FactsEdgeError::OutsideReadSet { scope } => write!(f, "{scope} is outside the invocation's read set"),
            FactsEdgeError::OutsideDomain { entity } => {
                write!(f, "{entity} is outside the facts the invocation was granted to write")
            }
            FactsEdgeError::OverBound { operation, facts, bound } => {
                write!(f, "facts/{operation} reaches {facts} facts, past its bound of {bound}")
            }
            FactsEdgeError::StaleFence { resource, fenced, held: Some(held) } => {
                write!(f, "the fence on {resource} names generation {fenced}, and it is held at {held}")
            }
            FactsEdgeError::StaleFence { resource, fenced, held: None } => {
                write!(f, "the fence on {resource} names generation {fenced}, and no one holds it")
            }
            FactsEdgeError::FenceUnreadable { resource, why } => {
                write!(f, "the fence on {resource} cannot be checked ({why}); the write fails closed")
            }
            FactsEdgeError::StaleBase { cut, entities } => write!(
                f, "stale_base: one of the {entities} entities the act read changed after {}@{}; nothing was written",
                cut.store, cut.arrival
            ),
            FactsEdgeError::ActConflict { act } => write!(f, "the act {act} was committed with other facts; an act names one write"),
            FactsEdgeError::NoWriter => f.write_str("this spine was opened to read; it holds no writer"),
            FactsEdgeError::NoOwner => f.write_str(
                "this spine was handed no storage owner; a commit is made through the owner, which keeps its receipts"),
            FactsEdgeError::NoSpine { path } => write!(f, "no spine at {}", path.display()),
            FactsEdgeError::ForeignCut { cut, head } => write!(
                f,
                "the cut {}@{} is not of this spine, whose head is {}@{}",
                cut.store, cut.arrival, head.store, head.arrival
            ),
            FactsEdgeError::Handle { handle, why } => write!(f, "{handle:?} is no watch of this edge: {why}"),
            FactsEdgeError::Spine { why } => write!(f, "the spine was not reached: {why}"),
            FactsEdgeError::Unknown { why } => write!(f, "the write may have reached the spine: {why}"),
            FactsEdgeError::PastNotAfter => f.write_str("the act reached the owner past its not-after; it was not performed"),
            FactsEdgeError::Superseded { current } => {
                write!(f, "a facts/commit request: the act's cog incarnation is superseded by cog incarnation {current}, so it commits nothing")
            }
            FactsEdgeError::NoDeadline { call } => {
                write!(f, "a leased cell's commit for {call} names no caller's deadline, so it is not performed")
            }
            FactsEdgeError::Proposed { act } => write!(f,
                "the storage owner was not reached, so the act {act} is journaled as a proposal, made once the owner answers again; nothing is committed yet"),
            FactsEdgeError::ProposalsFull { cell, pending, cap } => write!(f,
                "the cell {cell} has {pending} proposals waiting for the storage owner, its cap of {cap}, so this write is not performed"),
        }
    }
}

impl std::error::Error for FactsEdgeError {}

/// How the edge reaches one spine.
pub trait FactSpine: Sync {
    /// Write `facts` as one act, signed by the spine's own writer, at
    /// `valid_time` when one is named: the act's stamp.
    fn write(&self, facts: &[FactEntry], valid_time: Option<u64>) -> Result<u64, FactsEdgeError>;

    /// The present facts of `selection` at `at`, or at the head, and the
    /// cut they were read at.
    fn read(&self, selection: &Selection, at: Option<&Cut>) -> Result<(Vec<StampedFact>, Cut), FactsEdgeError>;

    /// Whether any entity under `prefix` moved after `after`.
    fn moved(&self, prefix: &str, after: &Cut) -> Result<bool, FactsEdgeError>;

    /// Make `act` as one act: its retractions, then its assertions, in one
    /// transaction, under its read set: the stamp, and whether the spine
    /// had made this act already and wrote nothing now.
    fn commit(&self, act: &Act<'_>) -> Result<(u64, bool), FactsEdgeError>;

    /// The stamp the act `id` was committed at, when the spine holds it.
    fn committed(&self, id: &[u8; 16]) -> Result<Option<u64>, FactsEdgeError>;
}

/// One commit as the edge hands it to a spine: its name and the digest of
/// what it writes, the facts it withdraws and asserts, and what it read.
pub struct Act<'a> {
    pub id: [u8; 16],
    pub fingerprint: [u8; 32],
    pub retract: &'a [FactEntry],
    pub append: &'a [FactEntry],
    pub valid_time: Option<u64>,
    pub read_set: Option<&'a Precondition>,
    /// The cell's cog incarnation the act is made under, and its generation, when
    /// the act is a carried cell's: made only while it is current.
    pub incarnated: Option<(&'a str, u64)>,
    /// A leased act's deadline, its caller's, in unix microseconds: the
    /// owner makes it only before then.
    pub not_after_unix_micros: Option<u64>,
    /// The proposals the act read before they were made: an owner that
    /// journals it makes it only after them. Not in its fingerprint, and
    /// never sent to the owner that makes it.
    pub depends_on: &'a [[u8; 16]],
}

/// What a lease reads as when a fence names it.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum Lease {
    Held { holder: String, generation: u64 },
    Ambiguous,
    Absent,
    Unreadable(String),
}

/// How the edge reads the lease a fence names.
pub trait LeaseRead: Sync {
    fn read(&self, resource: &str) -> Lease;
}
```

### The storage owner

A host commits, probes and incarnates through the storage owner
(`x0k:implementation/malleable-runtime/owner-edge`). The owner's writer
signs each act it makes, so the key stays inside the owner. x0kd's node
serves the owner as a service and a host asks it over a session; a spine
opened with its owner's handle is the owner in its own process. A cog
incarnation made for an ask carries the ask's deadline (`incarnate_by`), as
a leased act carries its caller's as its not-after. The deadline is the
host's alone, an instant of its own monotonic clock: an owner the host waits
to reach waits no longer than it, and the owner itself is never told it.

<a name="chunk-hosting-owner"></a><sub>[`src/edges/owner.rs`](../../crates/x0k-cell-hosting/src/edges/owner.rs) · `#hosting-owner`</sub>

```rust {#hosting-owner file="src/edges/owner.rs"}
//! The storage owner a host commits, probes and incarnates through
//! (`corpora/x0k/implementation/platform/cell-hosting.md`).

use serde::{Deserialize, Serialize};
use x0k_storage_edge::checkpoints::{Checkpoint, CheckpointError, FoldIdentity};

use super::facts::{Act, FactsEdgeError};

/// What the owner keeps of a committed act: the identity it was committed
/// under, its stamp, and the arrival its read was checked at.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct ActReceipt {
    pub fingerprint: [u8; 32],
    pub stamp: u64,
    pub watermark: u64,
}

/// The store's log and the fact scope its storage owner answers under.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
pub struct OwnerHello {
    pub log: String,
    pub facts: x0k_storage_edge::FactScope,
}

/// What a host asks of the storage owner.
pub trait OwnerOps: Send + Sync {
    /// Make `act` in one transaction under its read set and cog incarnation,
    /// signed by the owner's writer: its stamp, and whether the owner had
    /// made it already and wrote nothing now.
    fn commit(&self, act: &Act<'_>) -> Result<(u64, bool), FactsEdgeError>;

    /// The stamp the act `id` was committed at, when the owner holds it.
    fn committed(&self, id: &[u8; 16]) -> Result<Option<u64>, FactsEdgeError>;

    /// What the owner keeps of the act `id`, when it holds it.
    fn receipt(&self, id: &[u8; 16]) -> Result<Option<ActReceipt>, FactsEdgeError>;

    /// The store's log and the fact scope the storage owner answers under.
    fn hello(&self) -> Result<OwnerHello, FactsEdgeError>;

    /// Incarnate `cell` on `host` as the operation `operation`: the generation
    /// issued, the same one each time it is asked under `operation`.
    fn incarnate(&self, operation: &[u8; 16], cell: &str, host: &str) -> Result<u64, FactsEdgeError>;

    /// [`Self::incarnate`] for a caller that waits no longer than the instant
    /// `deadline`, when it names one. An owner that waits to reach
    /// the storage owner in another process gives up there and asks nothing;
    /// one that never waits asks as [`Self::incarnate`] does.
    fn incarnate_by(&self, operation: &[u8; 16], cell: &str, host: &str, deadline: Option<std::time::Instant>) -> Result<u64, FactsEdgeError> {
        let _ = deadline;
        self.incarnate(operation, cell, host)
    }

    /// Keep `checkpoint` as its fold's one checkpoint, refused `UnknownCut`
    /// when its watermark names an entry the log does not hold there.
    fn checkpoint_put(&self, checkpoint: &Checkpoint) -> Result<(), CheckpointError>;

    /// The fold's checkpoint, and whether it can still resume.
    fn checkpoint_get(&self, identity: &FoldIdentity) -> Result<(Option<Checkpoint>, bool), CheckpointError>;

    /// Drop the fold's checkpoint: whether one was kept.
    fn checkpoint_discard(&self, identity: &FoldIdentity) -> Result<bool, CheckpointError>;

    /// Every identity kept for `fold`.
    fn checkpoint_list(&self, fold: &str) -> Result<Vec<FoldIdentity>, CheckpointError>;
}
```

## A carried cell's facts and views

A cell carried as a cog (`x0k:implementation/platform/cell-carrier`) commits
what its fold wrote through its `Facts` install and reads its verb's set
through its `Views` install. The handlers that answer them are here, and
they reach storage only through what their host hands them: the facts a
commit is made on (`CarriedSpine`) and the views a read is answered from
(`SetReads`). What each handler decides is its own: how a call's writes
are netted and named as one act, what a commit rests on, how a cog incarnation
fences it, what a read's cursor names and how a reference reads it again.
How a commit is made, and how a set is read at a cut, is the storage's.
The facts edge's contract (`x0k:implementation/malleable-runtime/facts-edge`,
"Offered to a carried cell") and the views edge's
(`x0k:implementation/malleable-runtime/views`, "Offered to a carried cell")
say what each answer is; neither changes with who hands the edges.

An x0k node hands a cog incarnation its spine and its views: the node's store,
signed by its fact writer and committed through the storage owner, and
the views it holds over that store. The execution host hands the facts it
commits through x0kd's owner, by write mode (`ModeSpines`). A test hands
both in memory. The node's are built by the node (`NodeCarried`,
`OwnedSpines` in x0k-operations); a cog incarnation is handed them and builds
none.

### The facts a carried cell commits on

A commit crosses as the facts edge reads one, `{act, retract, append,
cause, read_set?, depends_on?, not_after_unix_micros?}`, and is answered
its receipt or the edge's refusal. The cog incarnation it is made under, a cell and
its generation, crosses beside it, so only the owner decides whether it is
current. The spine also probes a commit left with no answer and incarnates a
cell with the owner. A fact is `Stated`, and a request that is not the
operation's shape is refused by `request_as`, as the facts edge refuses one.

<a name="chunk-hosting-facts-carried"></a><sub>[`src/edges/facts.rs`](../../crates/x0k-cell-hosting/src/edges/facts.rs) · `#hosting-facts-carried`</sub>

```rust {#hosting-facts-carried file="src/edges/facts.rs"}

use serde_json::Value;

/// The operation that withdraws and asserts facts as one act.
pub const COMMIT: &str = "commit";

/// One fact as a body states it.
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize, x0k_runtime_contract::shape::Shape)]
#[serde(deny_unknown_fields)]
pub struct Stated {
    pub entity: String,
    pub predicate: String,
    pub value: Value,
}

/// `request` as `operation`'s shape, or why it is not.
pub fn request_as<T: serde::de::DeserializeOwned>(operation: &'static str, request: &Value) -> Result<T, FactsEdgeError> {
    T::deserialize(request).map_err(|error| FactsEdgeError::Effect { operation, why: error.to_string() })
}

/// The facts a carried cell commits on, as its host's storage answers them:
/// a commit as the facts edge reads one, its probe, and a cog incarnation with the
/// storage owner. An x0k node answers them over its spine; a host in
/// memory answers them itself.
pub trait CarriedSpine: Send + Sync {
    /// Commit `request` (`{act, retract, append, cause, read_set?,
    /// depends_on?, not_after_unix_micros?}`, as the facts edge reads a
    /// commit), made only while the cog incarnation `incarnated` names, a cell and its
    /// generation, is the cell's current one: its receipt, `{stamp, facts,
    /// replayed?}`.
    fn commit_incarnated(&self, request: &Value, incarnated: Option<(&str, u64)>) -> Result<Value, FactsEdgeError>;

    /// Whether the commit `request` asks was made: its receipt when it was.
    fn probe_commit(&self, request: &Value) -> x0k_runtime_contract::Probed;

    /// Incarnate the cell `cell` on `host` with the storage owner: its next
    /// generation.
    fn incarnate(&self, cell: &str, host: &str) -> Result<u64, FactsEdgeError>;

    /// [`Self::incarnate`], waiting for the storage owner no longer than
    /// the instant `deadline`, when one is named (`OwnerOps::incarnate_by`).
    fn incarnate_by(&self, cell: &str, host: &str, deadline: Option<std::time::Instant>) -> Result<u64, FactsEdgeError> {
        let _ = deadline;
        self.incarnate(cell, host)
    }
}

impl<S: CarriedSpine + ?Sized> CarriedSpine for std::sync::Arc<S> {
    fn commit_incarnated(&self, request: &Value, incarnated: Option<(&str, u64)>) -> Result<Value, FactsEdgeError> {
        (**self).commit_incarnated(request, incarnated)
    }

    fn probe_commit(&self, request: &Value) -> x0k_runtime_contract::Probed {
        (**self).probe_commit(request)
    }

    fn incarnate(&self, cell: &str, host: &str) -> Result<u64, FactsEdgeError> {
        (**self).incarnate(cell, host)
    }

    fn incarnate_by(&self, cell: &str, host: &str, deadline: Option<std::time::Instant>) -> Result<u64, FactsEdgeError> {
        (**self).incarnate_by(cell, host, deadline)
    }
}

/// The facts a host's carried cells commit on, by the write mode each
/// cell's manifest declares, as its embedder hands them.
pub trait ModeSpines: Send + Sync {
    fn for_mode(&self, mode: x0k_cell_manifest::WriteMode) -> std::sync::Arc<dyn CarriedSpine>;
}
```

### The views a carried cell reads

A carried read asks five things of the views: a set read now, with the
proposals the host holds folded over it; the cut a looked-up read stands
at; one lookup at a cut; the key a set's read instant is answered under;
and a set read again at a cut. Each answer and refusal is the views edge's.
A looked-up set's row shape crosses as its cell's manifest states it, and
the views read it as the rows they look up by. The words a read is asked
and answered in (`ReadRequest`, `Lookup`, `LookedUp`, `Pending`,
`ReadCover`) are here; x0k-operations re-exports each where it stood.

<a name="chunk-hosting-views"></a><sub>[`src/edges/views.rs`](../../crates/x0k-cell-hosting/src/edges/views.rs) · `#hosting-views`</sub>

```rust {#hosting-views file="src/edges/views.rs"}
//! The views a carried cell reads, as a host is handed them
//! (`corpora/x0k/implementation/platform/cell-hosting.md`).

use std::collections::BTreeSet;

use serde::{Deserialize, Serialize};
use serde_json::{Map, Value};
use x0k_cell_manifest::{ReadNarrow, ReadSetDeclaration};
use x0k_runtime_contract::{EdgeFailure, ReadSet};

use super::facts::Cut;

/// The service id the edge is mounted under.
pub const VIEWS_SERVICE: &str = "views";

/// The operation that reads a set at one cut.
pub const READ: &str = "read";

/// A read of one set, as the views edge reads it.
#[derive(Deserialize, x0k_runtime_contract::shape::Shape)]
#[serde(deny_unknown_fields)]
pub struct ReadRequest {
    pub set: String,
    #[serde(default)]
    pub keys: Vec<String>,
    /// Whether the call asks the set's rows one at a time (`views.row`,
    /// `views.count`) rather than binding them.
    #[serde(default)]
    pub lookup: bool,
    /// The narrowings the read applies ([`ReadNarrow`]).
    #[serde(default)]
    pub narrow: Vec<ReadNarrow>,
    /// The entity prefixes this call reads whole despite them.
    #[serde(default)]
    pub read_whole: Vec<String>,
}

impl ReadRequest {
    /// The read-set scope a read of the set `set` names: `views/<set>`.
    pub fn scope(set: &str) -> String {
        format!("{VIEWS_SERVICE}/{set}")
    }
}

/// The request a fold asks for rows of a read set: `{class, id}` answered
/// the row or null; `{class, ids}`, `{class, predicate, value}` and
/// `{class}` answered `{rows, cut}`, or `{refused}` where the store cannot
/// answer them without the whole set.
pub const VIEWS_ROW: &str = "views.row";

/// The request a fold asks for how many rows of a class a read set holds,
/// `{class}`: answered a count.
pub const VIEWS_COUNT: &str = "views.count";

/// One lookup as a fold asks it.
#[derive(Deserialize, x0k_runtime_contract::shape::Shape)]
#[serde(deny_unknown_fields)]
pub struct Lookup {
    pub class: String,
    #[serde(default)]
    pub id: Option<String>,
    #[serde(default)]
    pub ids: Option<Vec<String>>,
    #[serde(default)]
    pub predicate: Option<String>,
    #[serde(default)]
    pub value: Option<String>,
}

/// What one lookup answered: the fold's value, and what the answer rested
/// on, `{entity}`, `{entities}`, `{prefix}` or `{class}`.
#[derive(Debug, PartialEq)]
pub struct LookedUp {
    pub value: Value,
    pub used: Value,
}

/// Why the views refused a lookup, as they name it.
pub type LookupRefusal = Box<dyn std::error::Error + Send + Sync>;

/// A proposal the execution host has journaled and x0kd's owner has not
/// made yet, as a read carries it: its act, the facts it withdraws and
/// asserts, each as the payload the act writes, in hex, and the act's valid
/// time when it names one.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct Pending {
    pub proposal: String,
    #[serde(default)]
    pub retract: Vec<String>,
    #[serde(default)]
    pub append: Vec<String>,
    #[serde(default)]
    pub valid_time: Option<u64>,
}

/// What a whole read of a set covers: the entities it names (its
/// registration), its member classes and the id prefixes its rows are
/// identified under.
pub struct ReadCover {
    pub entities: BTreeSet<String>,
    pub classes: BTreeSet<String>,
    pub prefixes: BTreeSet<String>,
}

/// How a carried cell's reads are answered by its host's views: one
/// store's sets, each read at one cut. An x0k node answers them over its
/// store and the views it holds; a host in memory answers them itself.
/// Each answer is the views edge's, and each refusal the edge's failure.
pub trait SetReads: Send + Sync {
    /// The set `request` names (`{set, keys, narrow?, read_whole?}`), as
    /// `cell` reads it inside `reads`, read now with the proposals `pending`
    /// folded over its rows: the answer `{reads, cursor: {store, arrival,
    /// pending?}}`, what the read covered, and the read instant it stamped,
    /// if the set's shape names one.
    fn read(&self, cell: &str, request: &Value, reads: &ReadSet, pending: &[Pending])
        -> Result<(Value, ReadCover, Option<String>), EdgeFailure>;

    /// The cut a looked-up read of `set` by `cell` stands at now, the store
    /// and its arrival, with the cover a whole read there would have and
    /// the key of the set's read instant, if its shape names one.
    fn lookup_cut(&self, cell: &str, set: &str) -> Result<(String, u64, ReadCover, Option<String>), EdgeFailure>;

    /// The lookup `request` (`views.row` or `views.count`) asks with `ask`
    /// of `set`, whose rows have the shape `rows` as the cell's manifest
    /// states it, at `cut`; or why it was refused.
    fn looked_up(&self, cell: &str, set: &str, cut: &Cut, rows: &Value, request: &str, ask: &Value) -> Result<LookedUp, LookupRefusal>;

    /// The key the read instant of `set` is answered under, when its shape
    /// names one.
    fn read_instant_key(&self, cell: &str, set: &str) -> Result<Option<String>, EdgeFailure>;

    /// The set `declaration` names, as `cell` read it at `cut` with the
    /// proposals `pending` folded over its rows: the reads its keys name, its
    /// read instant stamped `as_of`.
    fn read_at_cut(&self, cell: &str, cut: &Cut, declaration: &ReadSetDeclaration, as_of: &str, pending: &[Pending])
        -> Result<Map<String, Value>, EdgeFailure>;
}

impl<V: SetReads + ?Sized> SetReads for std::sync::Arc<V> {
    fn read(&self, cell: &str, request: &Value, reads: &ReadSet, pending: &[Pending])
        -> Result<(Value, ReadCover, Option<String>), EdgeFailure> {
        (**self).read(cell, request, reads, pending)
    }

    fn lookup_cut(&self, cell: &str, set: &str) -> Result<(String, u64, ReadCover, Option<String>), EdgeFailure> {
        (**self).lookup_cut(cell, set)
    }

    fn looked_up(&self, cell: &str, set: &str, cut: &Cut, rows: &Value, request: &str, ask: &Value) -> Result<LookedUp, LookupRefusal> {
        (**self).looked_up(cell, set, cut, rows, request, ask)
    }

    fn read_instant_key(&self, cell: &str, set: &str) -> Result<Option<String>, EdgeFailure> {
        (**self).read_instant_key(cell, set)
    }

    fn read_at_cut(&self, cell: &str, cut: &Cut, declaration: &ReadSetDeclaration, as_of: &str, pending: &[Pending])
        -> Result<Map<String, Value>, EdgeFailure> {
        (**self).read_at_cut(cell, cut, declaration, as_of, pending)
    }
}
```

### The handlers

`CarriedFacts` and `CarriedViews` are the handlers, each over the edge its
host hands it. Their prose is the facts edge's and the views edge's
"Offered to a carried cell"; their code is here. A call's events name the
calling thread's CPU time beside their own, so a gap between two events of
one call reads as computing or as waiting.

<a name="chunk-hosting-carried"></a><sub>[`src/carried.rs`](../../crates/x0k-cell-hosting/src/carried.rs) · `#hosting-carried`</sub>

```rust {#hosting-carried file="src/carried.rs"}
//! A carried cell's facts and views: the handlers its `Facts` and `Views`
//! installs are answered by, over the edges its host hands it
//! (`corpora/x0k/implementation/platform/cell-hosting.md`).

pub mod facts;
pub mod views;

/// The CPU time the calling thread has spent, in milliseconds, at the
/// kernel's 10 ms tick: `utime` and `stime` of `/proc/thread-self/stat`.
/// `None` where the kernel offers no such file. A carried call's events name
/// it beside their own time, so the wall-clock gap between two events of one
/// call reads as computing where this rose with it, and as waiting where it
/// did not.
pub fn thread_cpu_ms() -> Option<u64> {
    let stat = std::fs::read_to_string("/proc/thread-self/stat").ok()?;
    let fields: Vec<&str> = stat.rsplit_once(')')?.1.split_whitespace().collect();
    let ticks = fields.get(11)?.parse::<u64>().ok()? + fields.get(12)?.parse::<u64>().ok()?;
    Some(ticks * 10)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn a_threads_cpu_time_rises_with_what_it_computes_and_not_with_what_it_waits_for() {
        let Some(before) = thread_cpu_ms() else { return };
        std::thread::sleep(std::time::Duration::from_millis(300));
        let slept = thread_cpu_ms().unwrap();
        assert!(slept - before < 100, "waiting costs no CPU: {before} -> {slept}");
        let started = std::time::Instant::now();
        let mut spun = 0u64;
        while thread_cpu_ms().unwrap() - slept < 50 && started.elapsed() < std::time::Duration::from_secs(30) {
            for _ in 0..100_000 {
                spun = std::hint::black_box(spun.wrapping_add(1));
            }
        }
        assert!(thread_cpu_ms().unwrap() - slept >= 50, "computing costs CPU, which a loop of {spun} steps did not show");
    }
}
```

<a name="chunk-hosting-carried-facts"></a><sub>[`src/carried/facts.rs`](../../crates/x0k-cell-hosting/src/carried/facts.rs) · `#hosting-carried-facts`</sub>

```rust {#hosting-carried-facts file="src/carried/facts.rs"}
//! A carried cell's facts: the handler its `Facts` install is answered by,
//! one commit on the spine its host hands it
//! (`corpora/x0k/implementation/platform/cell-hosting.md`).

use std::collections::{BTreeMap, BTreeSet};

use serde::Deserialize;
use serde_json::{json, Value};
use x0k_cell_journal::canonical_json::stable_stringify;
use x0k_runtime_contract::{Datum, Declaration, EffectCeiling, Probed};

use super::thread_cpu_ms;
use crate::edges::facts::{request_as, CarriedSpine, FactsEdgeError, Stated, COMMIT};

/// A carried cell's `Facts.commit`, answered by one commit on this edge, its
/// act named by the cell, the call and the attempt.
pub struct CarriedFacts<S> {
    cell: String,
    spine: S,
    /// Whether a commit is conditioned on the read it names, as a leased
    /// cell's is; a converging cell's commit names none.
    conditioned: bool,
    /// The cog incarnation these facts were installed for, when the host fences
    /// them.
    incarnation: Option<CogIncarnation>,
    /// The calls the host answering its asks keeps, by the call each commit
    /// is made for: the deadline a leased cell's commit is made before, and
    /// where an act proposed for it is recorded.
    calls: Option<std::sync::Arc<dyn CallStates>>,
    /// The deadline of the ask these facts' cog incarnation is made for:
    /// its wait for the storage owner ends there.
    incarnating_by: Option<std::time::Instant>,
    /// The host's journal, whose name each commit's cause names its turn
    /// by; without it the cause names only the cell.
    journal: Option<std::sync::Arc<x0k_cell_cog::journal_name::JournalName>>,
}

/// What a host answering a cell's asks keeps of each call, by the call a
/// commit is made for.
pub trait CallStates: Send + Sync {
    /// The deadline the call is to be answered by, in unix microseconds, as
    /// its caller named it.
    fn deadline(&self, call: &str) -> Option<u64>;

    /// The act `act`, committed for the call, was journaled as a proposal.
    fn proposed(&self, call: &str, act: &str);
}

/// The cog incarnation a carried cell's facts were installed for: its announcement
/// on this process's fence, and the generation the storage owner issued
/// it, when this process holds the owner.
struct CogIncarnation {
    fence: std::sync::Arc<CogIncarnationFence>,
    announcement: u64,
    generation: Option<u64>,
}

/// The incarnations of one carried cell in this process: how many have been
/// announced, and the commits in flight. A cog incarnation announces itself, then
/// waits until no commit is in flight before the owner issues its
/// generation; a commit begins only while no newer cog incarnation is announced. No
/// lock is held across a commit: the owner orders a cog incarnation and a commit in
/// its own transactions, and refuses a commit whose cog incarnation it has moved
/// past.
#[derive(Default)]
pub struct CogIncarnationFence {
    state: std::sync::Mutex<Fenced>,
    drained: std::sync::Condvar,
}

#[derive(Default)]
struct Fenced {
    announced: u64,
    in_flight: u64,
}

/// A commit begun under a fence, in flight until it is dropped.
pub(crate) struct InFlight<'a>(&'a CogIncarnationFence);

impl Drop for InFlight<'_> {
    fn drop(&mut self) {
        let mut state = self.0.state.lock().unwrap_or_else(std::sync::PoisonError::into_inner);
        state.in_flight -= 1;
        if state.in_flight == 0 {
            self.0.drained.notify_all();
        }
    }
}

impl CogIncarnationFence {
    /// Announce a new cog incarnation, then wait until no commit of an earlier
    /// cog incarnation is in flight: the announcement, which the new cog incarnation's
    /// facts hold. No commit begins after it was announced.
    pub fn announce(&self) -> u64 {
        let mut state = self.state.lock().unwrap_or_else(std::sync::PoisonError::into_inner);
        state.announced += 1;
        let announcement = state.announced;
        while state.in_flight > 0 {
            state = self.drained.wait(state).unwrap_or_else(std::sync::PoisonError::into_inner);
        }
        announcement
    }

    /// The incarnations announced so far, any still waiting included.
    pub fn announced(&self) -> u64 {
        self.state.lock().unwrap_or_else(std::sync::PoisonError::into_inner).announced
    }

    /// Whether a commit is in flight now: what a check waits on to know a
    /// commit is in flight.
    pub fn held(&self) -> bool {
        self.state.lock().unwrap_or_else(std::sync::PoisonError::into_inner).in_flight > 0
    }

    /// Begin a commit of the cog incarnation announced as `announcement`, or the
    /// newest announcement, when a newer cog incarnation is announced.
    pub(crate) fn begin(&self, announcement: u64) -> Result<InFlight<'_>, u64> {
        let mut state = self.state.lock().unwrap_or_else(std::sync::PoisonError::into_inner);
        if state.announced != announcement {
            return Err(state.announced);
        }
        state.in_flight += 1;
        Ok(InFlight(self))
    }
}

/// A commit held in flight by a test outside this crate, behind the
/// `test-support` feature.
#[cfg(feature = "test-support")]
impl CogIncarnationFence {
    /// [`Self::begin`], for a test that holds a commit in flight while a
    /// newer cog incarnation is announced.
    pub fn begin_held(&self, announcement: u64) -> Result<impl Sized + '_, u64> {
        self.begin(announcement)
    }
}

/// The read a carried call names: the cut, and what the read covered (the
/// entities it names, the classes and the id prefixes of its rows).
#[derive(Deserialize, x0k_runtime_contract::shape::Shape)]
#[serde(deny_unknown_fields)]
struct CarriedRead {
    store: String,
    arrival: u64,
    #[serde(default)]
    entities: Vec<String>,
    #[serde(default)]
    classes: Vec<String>,
    #[serde(default)]
    prefixes: Vec<String>,
    /// The read instant the read stamped, which the read is given again
    /// under; the commit does not read it.
    #[serde(default)]
    #[allow(dead_code)]
    as_of: Option<String>,
    /// Whether the call looked the set's rows up rather than being handed
    /// them, and the set it looked up; the commit reads only the flag.
    #[serde(default)]
    lookup: bool,
    #[serde(default)]
    #[allow(dead_code)]
    set: Option<String>,
    /// What each lookup the call's fold asked rested on, `{entity}`,
    /// `{entities}`, `{prefix}` or `{class}`.
    #[serde(default)]
    used: Vec<Value>,
    /// The proposals the read folded over its rows, by act
    /// (`x0k:implementation/malleable-runtime/views`, `Pending`): what the
    /// commit depends on.
    #[serde(default)]
    pending: Vec<String>,
    /// The narrowings the read applied and the entities it read whole,
    /// which the read is given again under; the commit does not read them.
    /// A commit after a narrowed read rests on the read's whole cover, so
    /// an entity whose facts move into a narrowing after the cut is a
    /// conflict, though the narrowed rows never named it.
    #[serde(default)]
    #[allow(dead_code)]
    narrow: Vec<Value>,
    #[serde(default)]
    #[allow(dead_code)]
    read_whole: Vec<String>,
}

/// The most entities a looked-up read conditions its commit on by name.
/// Past it the commit rests on the read's whole cover, as a bound read's
/// does, since the store takes no larger act.
const LOOKED_UP_ENTITIES: usize = 1024;

impl CarriedRead {
    /// What the commit rests on, `(entities, classes, prefixes)`, with the
    /// entities the call writes beside them. A bound read rests on all it
    /// covered. A looked-up read rests on the rows its fold asked: each row's
    /// entity, each prefix a lookup of several rows or a count read under,
    /// each class named where no prefix is, and the set's registration,
    /// which shapes every row.
    fn rests_on(self, written: BTreeSet<String>) -> (BTreeSet<String>, Vec<String>, Vec<String>) {
        let named: BTreeSet<String> = self.entities.into_iter().chain(written).collect();
        if !self.lookup {
            return (named, self.classes, self.prefixes);
        }
        let (mut entities, mut classes, mut prefixes) = (named.clone(), Vec::new(), Vec::new());
        for used in &self.used {
            match (used["entity"].as_str(), used["prefix"].as_str(), used["class"].as_str()) {
                (Some(entity), _, _) => { entities.insert(entity.to_string()); }
                (None, Some(prefix), _) => prefixes.push(prefix.to_string()),
                (None, None, Some(class)) => classes.push(class.to_string()),
                _ => entities.extend(used["entities"].as_array().into_iter().flatten().filter_map(Value::as_str).map(str::to_string)),
            }
        }
        if entities.len() > LOOKED_UP_ENTITIES {
            return (named, self.classes, self.prefixes);
        }
        (entities, classes, prefixes)
    }
}

/// One write of a carried call, in the order its fold asked it.
#[derive(Deserialize, x0k_runtime_contract::shape::Shape)]
#[serde(rename_all = "lowercase", deny_unknown_fields)]
enum CarriedWrite {
    Append(Stated),
    Retract(Stated),
}

/// What a carried call commits: the call, its attempt, and its writes.
#[derive(Deserialize, x0k_runtime_contract::shape::Shape)]
#[serde(deny_unknown_fields)]
struct CarriedCommit {
    call: String,
    attempt: u64,
    writes: Vec<CarriedWrite>,
    #[serde(default)]
    read: Option<CarriedRead>,
}

impl<S: CarriedSpine> CarriedFacts<S> {
    /// The cell `cell`'s carried facts, committed on `spine`.
    pub fn new(cell: &str, spine: S) -> CarriedFacts<S> {
        CarriedFacts { cell: cell.to_string(), spine, conditioned: true, incarnation: None, calls: None, incarnating_by: None,
            journal: None }
    }

    /// The spine these facts commit on.
    pub fn spine(&self) -> &S {
        &self.spine
    }

    /// The spine these facts commit on, given back.
    pub fn into_spine(self) -> S {
        self.spine
    }

    /// The generation the storage owner issued the cog incarnation these facts
    /// were installed for, when it issued one.
    pub fn generation(&self) -> Option<u64> {
        self.incarnation.as_ref().and_then(|incarnation| incarnation.generation)
    }

    /// These facts, their commits made for the calls `calls` keeps: each
    /// leased commit only before its call's caller's deadline, and not
    /// performed for a call with none; each act journaled as a proposal
    /// recorded against its call.
    pub fn answering(self, calls: std::sync::Arc<dyn CallStates>) -> CarriedFacts<S> {
        CarriedFacts { calls: Some(calls), ..self }
    }

    /// These facts, committed only while no cog incarnation newer than
    /// `announcement` is announced on `fence`, and, with `generation`,
    /// only while the owner holds it as the cell's current cog incarnation.
    pub fn cog_incarnated(self, fence: std::sync::Arc<CogIncarnationFence>, announcement: u64, generation: Option<u64>) -> CarriedFacts<S> {
        CarriedFacts { incarnation: Some(CogIncarnation { fence, announcement, generation }), ..self }
    }

    /// These facts, incarnated for an ask whose caller waits until the
    /// instant `deadline`, when it names one: the cog incarnation waits for
    /// the storage owner no longer than that.
    pub fn incarnating_by(self, deadline: Option<std::time::Instant>) -> CarriedFacts<S> {
        CarriedFacts { incarnating_by: deadline, ..self }
    }

    /// These facts, each commit's cause naming the turn that made it on the
    /// journal `journal` names: `cell:<cell>@<journal>:<input id>`
    /// (`x0k:implementation/platform/cell-cog-host`, "Which turn wrote a
    /// fact"). The host sets it; nothing a cell asks reaches the cause.
    pub fn naming_turns(self, journal: std::sync::Arc<x0k_cell_cog::journal_name::JournalName>) -> CarriedFacts<S> {
        CarriedFacts { journal: Some(journal), ..self }
    }

    /// Incarnate this cell on `host` with the storage owner, waiting for it no
    /// longer than the deadline these facts are incarnated by: its next generation.
    pub fn incarnate(&self, host: &str) -> Result<u64, FactsEdgeError> {
        self.spine.incarnate_by(&self.cell, host, self.incarnating_by)
    }

    /// These facts, committed as a converging cell's are: on nothing the
    /// call read.
    pub fn converging(self) -> CarriedFacts<S> {
        CarriedFacts { conditioned: false, ..self }
    }

    /// The cause a commit made for the call `call` states.
    fn cause(&self, call: &str) -> String {
        match &self.journal {
            Some(journal) => journal.cause(&self.cell, call),
            None => format!("cell:{}", self.cell),
        }
    }

    /// The act the call `call`'s attempt `attempt` commits under: the first
    /// 16 bytes of the digest of the cell, the call and the attempt.
    fn act(&self, call: &str, attempt: u64) -> String {
        let named = format!("{}\u{0}{call}\u{0}{attempt}", self.cell);
        blake3::hash(named.as_bytes()).as_bytes()[..16].iter().map(|byte| format!("{byte:02x}")).collect()
    }

    /// The commit `arg` asks of this edge: its writes netted per fact, the
    /// facts withdrawn and the facts asserted, under its act, made on what
    /// the call read and writes.
    pub(crate) fn asked(&self, arg: &Value) -> Result<Value, FactsEdgeError> {
        self.asked_for(arg).map(|(request, _)| request)
    }

    /// [`Self::asked`], for a test outside this crate, behind the
    /// `test-support` feature.
    #[cfg(feature = "test-support")]
    pub fn commit_asked(&self, arg: &Value) -> Result<Value, FactsEdgeError> {
        self.asked(arg)
    }

    /// [`Self::asked`], with the call the commit is made for.
    fn asked_for(&self, arg: &Value) -> Result<(Value, String), FactsEdgeError> {
        let commit: CarriedCommit = request_as(COMMIT, arg)?;
        let mut last: BTreeMap<(String, String, String), (bool, Stated)> = BTreeMap::new();
        for write in commit.writes {
            let (asserted, fact) = match write {
                CarriedWrite::Append(fact) => (true, fact),
                CarriedWrite::Retract(fact) => (false, fact),
            };
            let key = (fact.entity.clone(), fact.predicate.clone(), stable_stringify(&fact.value));
            last.insert(key, (asserted, fact));
        }
        let written: BTreeSet<String> = last.keys().map(|(entity, _, _)| entity.clone()).collect();
        let (append, retract): (Vec<_>, Vec<_>) = last.into_values().partition(|(asserted, _)| *asserted);
        let facts = |writes: Vec<(bool, Stated)>| writes.into_iter().map(|(_, fact)| fact).collect::<Vec<_>>();
        let mut request = json!({"act": self.act(&commit.call, commit.attempt), "retract": facts(retract), "append": facts(append),
            "cause": self.cause(&commit.call)});
        if let Some(read) = commit.read.as_ref().filter(|read| !read.pending.is_empty()) {
            request["depends_on"] = json!(read.pending);
        }
        if let Some(cursor) = commit.read.filter(|_| self.conditioned) {
            let cut = json!({"store": cursor.store, "arrival": cursor.arrival});
            let (entities, classes, prefixes) = cursor.rests_on(written);
            request["read_set"] = json!({"cut": cut, "entities": entities, "classes": classes, "prefixes": prefixes});
        }
        if let (true, Some(calls)) = (self.conditioned, &self.calls) {
            let Some(not_after) = calls.deadline(&commit.call) else {
                return Err(FactsEdgeError::NoDeadline { call: commit.call });
            };
            request["not_after_unix_micros"] = json!(not_after);
        }
        Ok((request, commit.call))
    }

    /// Commit what `arg` asks: the receipt, `{stale_base}` when what the
    /// call read moved, or `{proposed}`, naming the act, when the owner
    /// journaled it to make once it answers again and these facts keep its
    /// call.
    pub fn commit(&self, arg: &Value) -> Result<Value, FactsEdgeError> {
        let (asked, call) = self.asked_for(arg)?;
        let _in_flight = match &self.incarnation {
            Some(incarnation) => Some(incarnation.fence.begin(incarnation.announcement).map_err(|newest| {
                let mine = incarnation.announcement;
                tracing::warn!(cell = %self.cell, incarnation = mine, announced = newest, "carried_facts.superseded");
                FactsEdgeError::Effect { operation: COMMIT,
                    why: format!("the cell {}'s cog incarnation {mine} is superseded by cog incarnation {newest}, so it commits nothing", self.cell) }
            })?),
            None => None,
        };
        let incarnated = self.incarnation.as_ref().and_then(|incarnation| incarnation.generation).map(|generation| (self.cell.as_str(), generation));
        match self.spine.commit_incarnated(&asked, incarnated) {
            Ok(receipt) => Ok(receipt),
            Err(FactsEdgeError::StaleBase { .. }) => {
                tracing::info!(cell = %self.cell, "carried_facts.stale_base");
                Ok(json!({"stale_base": true}))
            }
            Err(FactsEdgeError::Proposed { act }) => match &self.calls {
                Some(calls) => {
                    calls.proposed(&call, &act);
                    tracing::info!(cell = %self.cell, call, act, "carried_facts.proposed");
                    Ok(json!({"proposed": act}))
                }
                None => Err(FactsEdgeError::Proposed { act }),
            },
            Err(refused) => Err(refused),
        }
    }
}

/// What a carried commit takes, `CarriedCommit` as its derive spells it, and
/// gives: its receipt, `{stale_base}` when what the call read moved, or
/// `{proposed}` naming the act journaled.
pub fn carried_commit_shapes() -> x0k_runtime_contract::shape::DeclaredShapes {
    use x0k_runtime_contract::shape::{spell, spell::Field, TypeShape};
    let optional = |name: &str, shape| Field { name: name.to_string(), shape, optional: true };
    let answer = spell::record(vec![
        optional("stamp", spell::maybe(spell::count())), optional("facts", spell::count()),
        optional("replayed", spell::flag()), optional("stale_base", spell::flag()), optional("proposed", spell::text()),
    ], true);
    x0k_runtime_contract::shape::DeclaredShapes { arg: Some(CarriedCommit::spelling()), answer: Some(answer), derived_answer: None }
}

impl<S: CarriedSpine + 'static> x0k_runtime_native::EdgeHandler for CarriedFacts<S> {
    /// What a commit takes and gives; the machine holds each crossing value
    /// to it before this handler is asked.
    fn shapes(&self, _: &x0k_runtime_contract::OperationId) -> x0k_runtime_contract::shape::DeclaredShapes {
        carried_commit_shapes()
    }

    fn perform(&self, _: &x0k_runtime::ids::EffectName, _: x0k_runtime::ids::Position, _: &x0k_runtime::ids::Tag,
        arg: &Datum) -> x0k_runtime::row::AttemptResult {
        let started = std::time::Instant::now();
        let answered = arg.to_json()
            .map_err(|error| FactsEdgeError::Effect { operation: COMMIT, why: format!("{error:?}") })
            .and_then(|arg| self.commit(&arg));
        let stale = answered.as_ref().is_ok_and(|answer| answer.get("stale_base").is_some());
        let proposed = answered.as_ref().is_ok_and(|answer| answer.get("proposed").is_some());
        tracing::info!(cell = %self.cell, committed = answered.is_ok() && !stale && !proposed, stale, proposed,
            elapsed_us = started.elapsed().as_micros() as u64, thread_cpu_ms = thread_cpu_ms(), "carried_facts.asked");
        match answered {
            Ok(answer) => x0k_runtime::row::AttemptResult::Returned(Datum::from_json(&answer)),
            Err(refused) => x0k_runtime::row::AttemptResult::Failed(refused.failure()),
        }
    }

    fn probe(&self, _: &x0k_runtime::ids::EffectName, _: x0k_runtime::ids::Position, _: &x0k_runtime::ids::Tag,
        arg: &Datum) -> Probed {
        match arg.to_json().ok().and_then(|arg| self.asked(&arg).ok()) {
            Some(asked) => self.spine.probe_commit(&asked),
            None => Probed::NotHappened("the request is no carried commit, so none was made".into()),
        }
    }

    fn declared(&self, operation: &x0k_runtime_contract::OperationId) -> Option<Declaration> {
        (operation.op() == COMMIT).then(|| Declaration::consequential(EffectCeiling::IdempotentWrite, true)).and_then(Result::ok)
    }
}
```

The handlers' shapes are checked where the types are: the argument shapes
derived from the serde types are the ones first spelled by hand, and what
each handler declares admits what its serde reads and refuses, at the
place it fails, what serde refuses.

<a name="chunk-hosting-carried-facts-tests"></a><sub>[`src/carried/facts.rs`](../../crates/x0k-cell-hosting/src/carried/facts.rs) · `#hosting-carried-facts-tests`</sub>

```rust {#hosting-carried-facts-tests file="src/carried/facts.rs"}

#[cfg(test)]
mod tests {
    use super::*;

    /// `shape` compiled for `use_`.
    fn compiled(shape: Option<&Datum>, use_: x0k_runtime_contract::shape::Use) -> x0k_runtime_contract::shape::Compiled {
        x0k_runtime_contract::shape::Shaped::read(shape.expect("declared")).expect("a shape").compile(use_).expect("compiles")
    }

    /// The argument shapes the carried handlers derive are the ones first
    /// spelled here by hand, compiled to one canonical form: the derive
    /// reads the serde types as they were read by hand.
    #[test]
    fn the_carried_argument_shapes_derived_from_their_types_are_the_ones_spelled_by_hand() {
        use x0k_runtime_contract::shape::{Shaped, TypeShape, Use};
        let canonical = |spelling: &Datum| Shaped::read(spelling).expect("a shape").compile(Use::Argument).expect("compiles").canonical();
        let text = || json!({"kind": "text"});
        let count = || json!({"kind": "int", "min": 0});
        let list = |of: Value| json!({"kind": "list", "of": of});
        let maybe = |of: Value| json!({"kind": "maybe", "of": of});
        let required = |shape: Value| json!({"shape": shape});
        let optional = |shape: Value| json!({"shape": shape, "presence": "optional"});
        let stated = json!({"kind": "struct", "open": false, "fields": {
            "entity": required(text()), "predicate": required(text()), "value": required(json!({"kind": "any"}))}});
        let read = json!({"kind": "struct", "open": false, "fields": {
            "store": required(text()), "arrival": required(count()),
            "entities": optional(list(text())), "classes": optional(list(text())), "prefixes": optional(list(text())),
            "as_of": optional(maybe(text())), "lookup": optional(json!({"kind": "bool"})), "set": optional(maybe(text())),
            "used": optional(list(json!({"kind": "any"}))), "pending": optional(list(text())),
            "narrow": optional(list(json!({"kind": "any"}))), "read_whole": optional(list(text()))}});
        let writes = list(json!({"kind": "enum", "spelling": "keyed", "variants": {
            "append": {"payload": stated}, "retract": {"payload": stated}}}));
        let commit = json!({"kind": "struct", "open": false, "fields": {
            "call": required(text()), "attempt": required(count()), "writes": required(writes), "read": optional(maybe(read))}});
        assert_eq!(canonical(&CarriedCommit::spelling()), canonical(&Datum::from_json(&commit)), "a carried commit");
        let field_values = json!({"kind": "struct", "open": true, "fields": {
            "field": required(text()), "values": required(list(text()))}});
        let entity_field = json!({"kind": "struct", "open": true, "fields": {
            "field": required(text()), "prefix": required(text())}});
        let narrowing = json!({"kind": "struct", "open": true, "fields": {
            "class": required(text()), "predicate": required(text()), "values": required(list(text())),
            "reads": required(list(text())), "whole_when": optional(list(text())),
            "whole_when_in": optional(list(field_values)), "whole_for": optional(list(entity_field))}});
        let reading = json!({"kind": "struct", "open": false, "fields": {
            "set": required(text()), "keys": optional(list(text())), "lookup": optional(json!({"kind": "bool"})),
            "narrow": optional(list(narrowing)), "read_whole": optional(list(text())), "call": optional(json!({"kind": "any"}))}});
        let derived = crate::carried::views::carried_views_shapes(x0k_cell_cog::carrier::READ).arg.expect("declared");
        assert_eq!(canonical(&derived), canonical(&Datum::from_json(&reading)), "a carried read, with the call it hands");
        let ask = json!({"kind": "struct", "open": false, "fields": {"class": required(text()), "id": optional(maybe(text())),
            "ids": optional(maybe(list(text()))), "predicate": optional(maybe(text())), "value": optional(maybe(text()))}});
        assert_eq!(canonical(&crate::edges::views::Lookup::spelling()), canonical(&Datum::from_json(&ask)), "a lookup");
    }

    /// What the carried handlers declare is what their serde types read:
    /// each request the carrier sends fits and is read, and each that serde
    /// refuses is refused by the shape too, at the place it fails.
    #[test]
    fn the_carried_handlers_shapes_admit_what_their_serde_reads_and_refuse_by_place_what_it_refuses() {
        use x0k_runtime_contract::shape::Use;
        let declared = carried_commit_shapes();
        let (arg, answer) = (compiled(declared.arg.as_ref(), Use::Argument), compiled(declared.answer.as_ref(), Use::Answer));
        let fact = json!({"entity": "task:1", "predicate": "task:status", "value": "open"});
        let cursor = json!({"store": "s", "arrival": 4, "entities": ["task:1"], "classes": [], "prefixes": ["task:"],
            "as_of": null, "lookup": true, "set": "plan", "used": [{"entity": "task:1"}]});
        for fits in [
            json!({"call": "c", "attempt": 1, "writes": [{"append": fact}, {"retract": fact}]}),
            json!({"call": "c", "attempt": 1, "writes": [], "read": cursor}),
            json!({"call": "c", "attempt": 1, "writes": [], "read": {"store": "s", "arrival": 4, "classes": ["Task"],
                "narrow": [{"class": "Task", "predicate": "task:status", "values": ["open"], "reads": ["task:status"]}],
                "read_whole": ["task:1"]}}),
            json!({"call": "c", "attempt": 1, "writes": [], "read": null}),
        ] {
            arg.check(&Datum::from_json(&fits)).unwrap_or_else(|misfit| panic!("{fits} fits: {misfit:?}"));
            request_as::<CarriedCommit>(COMMIT, &fits).unwrap_or_else(|error| panic!("serde reads {fits}: {error:?}"));
        }
        for (misfits, at) in [
            (json!({"call": "c", "attempt": 1, "writes": [{"apend": fact}]}), "apend"),
            (json!({"call": "c", "attempt": 1, "writes": [{"append": {"predicate": "p", "value": 1}}]}), "entity"),
            (json!({"call": "c", "attempt": 1, "writes": [], "extra": true}), "extra"),
            (json!({"call": "c", "attempt": -1, "writes": []}), "attempt"),
        ] {
            let misfit = arg.check(&Datum::from_json(&misfits)).expect_err("out of shape");
            assert!(format!("{misfit:?}").contains(at), "{misfits} is refused at {at}: {misfit:?}");
            assert!(request_as::<CarriedCommit>(COMMIT, &misfits).is_err(), "serde refuses {misfits} too");
        }
        for receipt in [json!({"stamp": 9, "facts": 2}), json!({"stamp": 9, "facts": 0, "replayed": true}),
            json!({"stale_base": true}), json!({"stamp": null, "facts": 0})] {
            answer.check(&Datum::from_json(&receipt)).unwrap_or_else(|misfit| panic!("{receipt} is an answer: {misfit:?}"));
        }
        assert!(answer.check(&Datum::Text("a receipt".into())).is_err(), "an answer that is no receipt is refused");

        let views = |operation: &str| crate::carried::views::carried_views_shapes(operation);
        let (row, count, read) = (views(x0k_cell_cog::carrier::ROW), views(x0k_cell_cog::carrier::COUNT), views(x0k_cell_cog::carrier::READ));
        let looked = json!({"cursor": cursor, "ask": {"class": "x0k:Intent", "id": "a"}});
        compiled(row.arg.as_ref(), Use::Argument).check(&Datum::from_json(&looked)).expect("a row's ask fits");
        compiled(row.answer.as_ref(), Use::Answer).check(&Datum::from_json(&json!({"value": null, "used": {"entity": "x0k:intent/a"}})))
            .expect("a row's answer fits");
        let counted = compiled(count.answer.as_ref(), Use::Answer);
        counted.check(&Datum::from_json(&json!({"value": 3, "used": {"prefix": "x0k:intent/"}}))).expect("a count fits");
        assert!(counted.check(&Datum::from_json(&json!({"value": "three", "used": {}}))).is_err(), "a count that is text is refused");
        let reading = compiled(read.arg.as_ref(), Use::Argument);
        reading.check(&Datum::from_json(&json!({"set": "plan", "keys": ["intents"], "call": {"verb": "intent.shape"}}))).expect("a read fits");
        assert!(reading.check(&Datum::from_json(&json!({"sets": "plan"}))).is_err(), "a read naming no set is refused");
        compiled(read.answer.as_ref(), Use::Answer).check(&Datum::from_json(&json!({"reads": {"intents": []},
            "cursor": {"store": "s", "arrival": 4, "entities": [], "classes": [], "prefixes": [], "as_of": "now"}})))
            .expect("a read's answer fits");
    }
}
```

<a name="chunk-hosting-carried-views"></a><sub>[`src/carried/views.rs`](../../crates/x0k-cell-hosting/src/carried/views.rs) · `#hosting-carried-views`</sub>

```rust {#hosting-carried-views file="src/carried/views.rs"}
//! A carried cell's views: the handler its `Views` install is answered by,
//! each read through the views its host hands it
//! (`corpora/x0k/implementation/platform/cell-hosting.md`).

use serde::Deserialize;
use serde_json::{json, Map, Value};
use x0k_cell_manifest::{ReadNarrow, ReadSetBindingPolicy, ReadSetDeclaration};
use x0k_runtime_contract::{Declaration, EdgeFailure, ReadSet};

use crate::edges::facts::Cut;
use crate::edges::views::{Lookup, Pending, ReadRequest, SetReads, READ, VIEWS_COUNT, VIEWS_ROW};

/// A carried cell's `Views.read`, answered by the views edge for the sets
/// the cell's routes declare, and the rows its fold asks of a set it looks
/// up (`Views.row`, `Views.count`).
pub struct CarriedViews<V> {
    cell: String,
    edge: V,
    sets: ReadSet,
    /// Each looked-up set's row shape, as the cell's manifest states it, by
    /// set.
    rows: std::collections::BTreeMap<String, Value>,
}

impl<V: SetReads> CarriedViews<V> {
    /// The cell `cell`'s reads of `sets`, through `edge`.
    pub fn new(cell: &str, edge: V, sets: impl IntoIterator<Item = String>) -> CarriedViews<V> {
        CarriedViews { cell: cell.to_string(), edge, sets: ReadSet(sets.into_iter().map(|set| ReadRequest::scope(&set)).collect()),
            rows: Default::default() }
    }

    /// These reads, the sets in `rows` looked up under the row shapes it gives.
    pub fn looking_up(mut self, rows: std::collections::BTreeMap<String, Value>) -> CarriedViews<V> {
        self.rows = rows;
        self
    }

    /// The read `request` asks, `{set, keys, lookup?}` and any call beside
    /// them: the set's rows and the cursor naming the cut and what the read
    /// covered. A looked-up read reads no row: its cursor is the cut and the
    /// cover a whole read there would have, from the set's registration, and
    /// says `lookup` and names the set. Its reads hold only the read instant,
    /// where the set's shape names a key for it, as a whole read's do.
    pub fn read(&self, request: &Value) -> Result<Value, EdgeFailure> {
        self.read_over(request, &[])
    }

    /// [`Self::read`], the proposals `pending` folded over the set's rows
    /// and named in its cursor (`pending`). A looked-up read folds none.
    pub fn read_over(&self, request: &Value, pending: &[Pending]) -> Result<Value, EdgeFailure> {
        if request["lookup"] == json!(true) {
            let set = request["set"].as_str().unwrap_or_default();
            let scope = ReadRequest::scope(set);
            if !self.sets.covers(&scope) {
                return Err(EdgeFailure::Refused(format!("{scope} is outside the invocation's read set")));
            }
            let (store, arrival, cover, as_of_key) = self.edge.lookup_cut(&self.cell, set)?;
            let mut answer = json!({"reads": {}, "cursor": {"store": store, "arrival": arrival, "entities": cover.entities,
                "classes": cover.classes, "prefixes": cover.prefixes, "lookup": true, "set": set}});
            if let Some(key) = as_of_key {
                let now = chrono::Utc::now().to_rfc3339_opts(chrono::SecondsFormat::Secs, true);
                answer["reads"][key] = json!(now);
                answer["cursor"]["as_of"] = json!(now);
            }
            return Ok(answer);
        }
        let applied = applied_narrowings(request);
        let mut declared = views_declaration(request);
        declared["narrow"] = json!(applied.narrow);
        declared["read_whole"] = json!(applied.read_whole);
        let (mut answer, cover, stamped) = self.edge.read(&self.cell, &declared, &self.sets, pending)?;
        if !applied.narrow.is_empty() {
            answer["cursor"]["narrow"] = json!(applied.narrow);
        }
        if !applied.read_whole.is_empty() {
            answer["cursor"]["read_whole"] = json!(applied.read_whole);
        }
        answer["cursor"]["entities"] = json!(cover.entities);
        answer["cursor"]["classes"] = json!(cover.classes);
        answer["cursor"]["prefixes"] = json!(cover.prefixes);
        if let Some(as_of) = stamped {
            answer["cursor"]["as_of"] = json!(as_of);
        }
        Ok(answer)
    }

    /// The lookup `request` (`views.row` or `views.count`) asks with `ask`
    /// of the looked-up read `cursor` names, at its cut.
    pub fn looked_up(&self, request: &str, cursor: &Value, ask: &Value) -> Result<Value, EdgeFailure> {
        let refused = |why: &dyn std::fmt::Display| EdgeFailure::Refused(format!("{}: {why}", self.cell));
        let (Some(store), Some(arrival), Some(set)) = (cursor["store"].as_str(), cursor["arrival"].as_u64(), cursor["set"].as_str()) else {
            return Err(refused(&format!("a lookup names a looked-up read's cursor, not {cursor}")));
        };
        let rows = self.rows.get(set).ok_or_else(|| refused(&format!("{set} is not a set this cell looks up")))?;
        let cut = Cut { store: store.to_string(), arrival };
        let answered = self.edge.looked_up(&self.cell, set, &cut, rows, request, ask).map_err(|why| refused(&why))?;
        Ok(json!({"value": answered.value, "used": answered.used}))
    }

    /// The answer `read` gave for `request` under `cursor`, given again: the
    /// set read at the cursor's cut and its read instant the cursor's, so it
    /// is the same answer however the store moved since.
    pub fn reread(&self, request: &Value, cursor: &Value) -> Result<Value, EdgeFailure> {
        self.reread_over(request, cursor, &[])
    }

    /// [`Self::reread`], the proposals `pending` folded over it as the first
    /// read folded them, so a read the proposals were folded into reads the
    /// same again, whether or not they have been made since.
    pub fn reread_over(&self, request: &Value, cursor: &Value, pending: &[Pending]) -> Result<Value, EdgeFailure> {
        let request: ReadRequest = ReadRequest::deserialize(views_declaration(request))
            .map_err(|error| EdgeFailure::Refused(format!("a views/read request: {error}")))?;
        let scope = ReadRequest::scope(&request.set);
        if !self.sets.covers(&scope) {
            return Err(EdgeFailure::Refused(format!("{scope} is outside the invocation's read set")));
        }
        let (Some(store), Some(arrival)) = (cursor["store"].as_str(), cursor["arrival"].as_u64()) else {
            return Err(EdgeFailure::Refused(format!("a cursor names its store and arrival: {cursor}")));
        };
        let narrow: Vec<ReadNarrow> = serde_json::from_value(cursor["narrow"].clone()).unwrap_or_default();
        let read_whole: Vec<String> = serde_json::from_value(cursor["read_whole"].clone()).unwrap_or_default();
        let declaration = ReadSetDeclaration {
            set: request.set.clone(), keys: request.keys.clone(),
            binding: Some(ReadSetBindingPolicy::ExplicitOrDurable), binding_reason: None, derives: Vec::new(), about: None, host: Vec::new(), lookup: false,
            narrow, read_whole,
        };
        if request.lookup {
            let mut reads = Map::new();
            if let Some(as_of) = cursor["as_of"].as_str() {
                let key = self.edge.read_instant_key(&self.cell, &request.set)?;
                reads.extend(key.map(|key| (key, json!(as_of))));
            }
            return Ok(json!({"reads": reads, "cursor": cursor}));
        }
        let as_of = cursor["as_of"].as_str().unwrap_or_default();
        let reads = self.edge.read_at_cut(&self.cell, &Cut { store: store.to_string(), arrival }, &declaration, as_of, pending)?;
        Ok(json!({"reads": reads, "cursor": cursor}))
    }
}

/// What each carried views operation takes and gives:
/// - **read** takes `ReadRequest` and the call it hands, and answers the
///   reads (or the call they are bound into) beside the cursor;
/// - **row** and **count** take a looked-up read's cursor and the ask
///   `cell_lookups` reads, and answer `{value, used}`. A count's value is a
///   count.
pub fn carried_views_shapes(operation: &str) -> x0k_runtime_contract::shape::DeclaredShapes {
    use x0k_runtime_contract::shape::{spell, spell::Field, TypeShape};
    let required = |name: &str, shape| Field { name: name.to_string(), shape, optional: false };
    let optional = |name: &str, shape| Field { name: name.to_string(), shape, optional: true };
    let cursor = spell::record(vec![required("store", spell::text()), required("arrival", spell::count())], false);
    let (arg, answer) = match operation {
        x0k_cell_cog::carrier::ROW | x0k_cell_cog::carrier::COUNT => {
            let value = match operation {
                x0k_cell_cog::carrier::COUNT => spell::count(),
                _ => spell::any(),
            };
            let ask = Lookup::spelling();
            (spell::record(vec![required("cursor", cursor), required("ask", ask)], true),
                spell::record(vec![required("value", value), required("used", spell::record(Vec::new(), false))], true))
        }
        _ => (spell::with_optional(ReadRequest::spelling(), "call", spell::any()),
            spell::record(vec![required("cursor", cursor), optional("reads", spell::any()), optional("call", spell::any())], true)),
    };
    x0k_runtime_contract::shape::DeclaredShapes { arg: Some(arg), answer: Some(answer), derived_answer: None }
}

impl<V: SetReads + 'static> x0k_runtime_native::EdgeHandler for CarriedViews<V> {
    /// What `operation` takes and gives; the machine holds each crossing
    /// value to it before this handler is asked.
    fn shapes(&self, operation: &x0k_runtime_contract::OperationId) -> x0k_runtime_contract::shape::DeclaredShapes {
        carried_views_shapes(operation.op())
    }

    fn perform(&self, effect: &x0k_runtime::ids::EffectName, attempt: x0k_runtime::ids::Position, tag: &x0k_runtime::ids::Tag,
        arg: &x0k_runtime_contract::Datum) -> x0k_runtime::row::AttemptResult {
        self.performed(effect, attempt, tag, arg).0
    }

    /// The read, and beside it its reference: the request with the cursor
    /// it was answered under, which `reread` reads again from alone. A
    /// lookup, `{cursor, ask}`, is answered `{value, used}` with no
    /// reference: its answer is one row, held as it is.
    fn performed(&self, _: &x0k_runtime::ids::EffectName, _: x0k_runtime::ids::Position, tag: &x0k_runtime::ids::Tag,
        arg: &x0k_runtime_contract::Datum) -> (x0k_runtime::row::AttemptResult, Option<x0k_runtime_contract::Datum>) {
        self.answer(tag.op.0.as_str(), arg)
    }

    /// The answer `reference` names, read again at its cursor's cut.
    fn reread(&self, _: &x0k_runtime::ids::EffectName, _: x0k_runtime::ids::Position, _: &x0k_runtime::ids::Tag,
        reference: &x0k_runtime_contract::Datum) -> x0k_runtime::row::AttemptResult {
        self.answer_again(reference)
    }

    /// A read changes nothing in the world, so one left with no answer is
    /// read again.
    fn probe(&self, _: &x0k_runtime::ids::EffectName, _: x0k_runtime::ids::Position, _: &x0k_runtime::ids::Tag,
        _: &x0k_runtime_contract::Datum) -> x0k_runtime_contract::Probed {
        x0k_runtime_contract::Probed::AskAgain("a read changes nothing in the world".into())
    }

    fn declared(&self, operation: &x0k_runtime_contract::OperationId) -> Option<Declaration> {
        carried_views_declared(operation.op())
    }
}

/// How each carried views operation is declared: a read answered by
/// reference, and the lookups plain reads.
pub fn carried_views_declared(operation: &str) -> Option<Declaration> {
    match operation {
        READ => Some(answered_by_reference()),
        x0k_cell_cog::carrier::ROW | x0k_cell_cog::carrier::COUNT => Some(Declaration::read()),
        _ => None,
    }
}

impl<V: SetReads> CarriedViews<V> {
    /// The answer to the carried views operation `op` asked with `arg`, and
    /// beside a read its reference: the request with the cursor it was
    /// answered under, which [`Self::answer_again`] reads again from alone.
    /// A lookup, `{cursor, ask}`, is answered `{value, used}` with no
    /// reference: its answer is one row, held as it is. It is the same
    /// answer whichever process asks.
    pub fn answer(&self, op: &str, arg: &x0k_runtime_contract::Datum)
        -> (x0k_runtime::row::AttemptResult, Option<x0k_runtime_contract::Datum>) {
        self.answer_over(op, arg, &[])
    }

    /// [`Self::answer`], a read's rows with the proposals `pending` folded
    /// over them ([`Self::read_over`]). Its reference keeps the proposals
    /// beside the request and the cursor, so [`Self::answer_again`] folds the
    /// same ones from it alone.
    pub fn answer_over(&self, op: &str, arg: &x0k_runtime_contract::Datum, pending: &[Pending])
        -> (x0k_runtime::row::AttemptResult, Option<x0k_runtime_contract::Datum>) {
        let lookup = match op {
            x0k_cell_cog::carrier::ROW => Some(VIEWS_ROW),
            x0k_cell_cog::carrier::COUNT => Some(VIEWS_COUNT),
            _ => None,
        };
        let started = std::time::Instant::now();
        if let Some(request) = lookup {
            let answered = arg.to_json()
                .map_err(|unsent| EdgeFailure::Refused(format!("{}: {unsent}", self.cell)))
                .and_then(|asked| self.looked_up(request, &asked["cursor"], &asked["ask"]));
            tracing::info!(cell = %self.cell, op = request, answered = answered.is_ok(),
                elapsed_us = started.elapsed().as_micros() as u64, thread_cpu_ms = super::thread_cpu_ms(), "carried_views.asked");
            return match answered {
                Ok(answer) => (x0k_runtime::row::AttemptResult::Returned(x0k_runtime_contract::Datum::from_json(&answer)), None),
                Err(failure) => (x0k_runtime::row::AttemptResult::Failed(failure), None),
            };
        }
        let answered = arg.to_json()
            .map_err(|unsent| EdgeFailure::Refused(format!("{}: {unsent}", self.cell)))
            .and_then(|request| self.read_over(&request, pending).map(|answer| (request, answer)));
        tracing::info!(cell = %self.cell, op = "views.read", answered = answered.is_ok(), pending = pending.len(),
            elapsed_us = started.elapsed().as_micros() as u64, thread_cpu_ms = super::thread_cpu_ms(), "carried_views.asked");
        match answered {
            Ok((request, answer)) => {
                let mut reference = json!({"reference": {"request": request, "cursor": answer["cursor"]}});
                if !pending.is_empty() {
                    reference["reference"]["pending"] = json!(pending);
                }
                (x0k_runtime::row::AttemptResult::Returned(carried_answer(&request, &answer)),
                    Some(x0k_runtime_contract::Datum::from_json(&reference)))
            }
            Err(failure) => (x0k_runtime::row::AttemptResult::Failed(failure), None),
        }
    }

    /// The answer `reference` names, read again at its cursor's cut, with the
    /// proposals it keeps folded over it.
    pub fn answer_again(&self, reference: &x0k_runtime_contract::Datum) -> x0k_runtime::row::AttemptResult {
        let answered = reference.to_json()
            .map_err(|unsent| EdgeFailure::Refused(format!("{}: {unsent}", self.cell)))
            .and_then(|reference| {
                let pending: Vec<Pending> = match reference.get("pending") {
                    None => Vec::new(),
                    Some(kept) => serde_json::from_value(kept.clone())
                        .map_err(|unread| EdgeFailure::Refused(format!("{}: a read's reference keeps proposals that do not read: {unread}", self.cell)))?,
                };
                Self::reread_over(self, &reference["request"], &reference["cursor"], &pending)
                    .map(|answer| carried_answer(&reference["request"], &answer))
            });
        match answered {
            Ok(answer) => x0k_runtime::row::AttemptResult::Returned(answer),
            Err(failure) => x0k_runtime::row::AttemptResult::Failed(failure),
        }
    }
}

/// A carried read's request as the views edge reads it: its declaration,
/// with the call the carrier hands beside it left out.
fn views_declaration(request: &Value) -> Value {
    let mut declared = request.clone();
    if let Some(fields) = declared.as_object_mut() {
        fields.remove("call");
    }
    declared
}

/// The narrowings a carried read `request` applies, and the entities it
/// reads whole despite them, as the body of the call it hands decides
/// ([`ReadSetDeclaration::narrowed_for`]).
fn applied_narrowings(request: &Value) -> ReadSetDeclaration {
    let declaration = ReadSetDeclaration {
        set: String::new(), keys: Vec::new(), binding: None, binding_reason: None, derives: Vec::new(), about: None,
        host: Vec::new(), lookup: false,
        narrow: serde_json::from_value(request["narrow"].clone()).unwrap_or_default(), read_whole: Vec::new(),
    };
    declaration.narrowed_for(&request["call"]["body"])
}

/// A carried read's answer as the carrier hears it. A request that hands a
/// call is answered `{call, cursor}`: the call with the reads bound into
/// its body by the carrier's rule (`x0k_cell_cog::carrier::reads_bound`), which
/// this applies and does not restate. One that hands none is answered
/// `{reads, cursor}`.
fn carried_answer(request: &Value, answer: &Value) -> x0k_runtime_contract::Datum {
    use x0k_runtime_contract::Datum;
    let heard = Datum::from_json(answer);
    let Some(call) = request.get("call") else { return heard };
    let Datum::Map(mut heard) = heard else { return heard };
    let reads = heard.remove("reads").unwrap_or(Datum::Null);
    heard.insert("call".to_string(), x0k_cell_cog::carrier::reads_bound(Datum::from_json(call), reads));
    Datum::Map(heard)
}

/// A carried read's declaration: a read, answered by reference.
pub fn answered_by_reference() -> Declaration {
    Declaration::read().answered_by_reference().expect("a read may be answered by reference")
}
```

## Embedded

The embedded check runs this crate as an embedder runs it: from outside
it, through what it exports, with no x0kd crate anywhere in the build. A
REPL session's profiles and its mount are checked embedded the same way,
in `x0k:implementation/platform/session-hosting`.

<a name="chunk-hosting-embedded"></a><sub>[`tests/embedded/carried.rs`](../../crates/x0k-cell-hosting/tests/embedded/carried.rs) · `#hosting-embedded`</sub>

```rust {#hosting-embedded file="tests/embedded/carried.rs"}
//! The hosting half embedded with edges in memory and no x0kd: a carried
//! cell's facts and views over a store in memory
//! (`corpora/x0k/implementation/platform/cell-hosting.md`, "Embedded").
#![cfg(feature = "x0k-spine")]
use std::sync::{Arc, Mutex};

use serde_json::{json, Value};
use x0k_runtime::ids::{CogId, EffectName, InterfacePin, OpName, Tag};
use x0k_runtime::row::AttemptResult;
use x0k_runtime_contract::{Datum, EdgeFailure};
use x0k_runtime_native::EdgeHandler;

fn tag(op: &str) -> Tag {
    Tag { interface: InterfacePin(String::new()), op: OpName(op.to_string()) }
}

fn effect() -> EffectName {
    EffectName { cog_id: CogId::new("cog-of-drawn"), first: 7 }
}
```


A carried cell's handlers embed the same way. A store in memory holds a
task at each arrival and every commit it was asked to make; its facts and
its views are handed to `CarriedFacts` and `CarriedViews`, which are asked
as the carrier asks them. A read answers the set's rows and a cursor
naming the cut and what the read covered, by reference, and a set the cell
does not declare is refused. A commit made on that cursor reaches the
spine as one act named by the cell, the call and the attempt, its writes
netted per fact and its read set the cover with the entities it writes;
asked again it is the same act, and made on a cut the store moved past it
is stale. The commit's probe finds it by its act. The read, asked again
by its reference after the store moved, is the same answer. A looked-up
set's row is read at the cut, under the row shape its manifest states. A
incarnated commit names its cog incarnation, and one asked after a newer cog incarnation was
announced never reaches the spine.

<a name="chunk-hosting-embedded-carried"></a><sub>[`tests/embedded/carried.rs`](../../crates/x0k-cell-hosting/tests/embedded/carried.rs) · `#hosting-embedded-carried`</sub>

```rust {#hosting-embedded-carried file="tests/embedded/carried.rs"}

use std::collections::BTreeMap;

use serde_json::Map;

use x0k_cell_hosting::carried::facts::{CarriedFacts, CogIncarnationFence};
use x0k_cell_hosting::carried::views::CarriedViews;
use x0k_cell_hosting::edges::facts::{CarriedSpine, Cut, FactsEdgeError};
use x0k_cell_hosting::edges::views::{LookedUp, LookupRefusal, Pending, ReadCover, ReadRequest, SetReads, VIEWS_ROW};
use x0k_cell_manifest::ReadSetDeclaration;
use x0k_runtime_contract::{EffectResult, Probed, ReadSet};

/// One store in memory, as a host's storage would hold it: each task's
/// status at each arrival, and every commit it was asked to make, with the
/// incarnating it named.
#[derive(Default)]
struct Memory {
    /// The tasks at each arrival; the last is the head.
    arrivals: Mutex<Vec<BTreeMap<String, Value>>>,
    commits: Mutex<Vec<(Value, Option<(String, u64)>)>>,
    incarnations: Mutex<u64>,
}

impl Memory {
    fn holding(tasks: &[(&str, &str)]) -> Arc<Memory> {
        let held = tasks.iter().map(|(task, status)| (format!("task:{task}"), json!({"id": task, "status": status}))).collect();
        Arc::new(Memory { arrivals: Mutex::new(vec![BTreeMap::new(), held]), ..Memory::default() })
    }

    fn head(&self) -> u64 {
        self.arrivals.lock().expect("held").len() as u64 - 1
    }

    fn at(&self, arrival: u64) -> Option<BTreeMap<String, Value>> {
        self.arrivals.lock().expect("held").get(arrival as usize).cloned()
    }

    fn commits(&self) -> Vec<(Value, Option<(String, u64)>)> {
        self.commits.lock().expect("held").clone()
    }

    fn receipt(stamp: usize, request: &Value) -> Value {
        let stated = |side: &str| request[side].as_array().map_or(0, Vec::len);
        json!({"stamp": stamp, "facts": stated("retract") + stated("append")})
    }
}

/// The facts a host hands a carried cell, over [`Memory`]: an act asked
/// again is answered its first receipt, and a commit on a read the head has
/// moved past is stale.
struct MemorySpine(Arc<Memory>);

impl CarriedSpine for MemorySpine {
    fn commit_incarnated(&self, request: &Value, incarnated: Option<(&str, u64)>) -> Result<Value, FactsEdgeError> {
        let mut commits = self.0.commits.lock().expect("held");
        if let Some(stamp) = commits.iter().position(|(made, _)| made["act"] == request["act"]) {
            let mut receipt = Memory::receipt(stamp, request);
            receipt["replayed"] = json!(true);
            return Ok(receipt);
        }
        if let Some(arrival) = request["read_set"]["cut"]["arrival"].as_u64().filter(|arrival| *arrival != self.0.head()) {
            return Err(FactsEdgeError::StaleBase { cut: Cut { store: "memory".into(), arrival }, entities: 0 });
        }
        let mut arrivals = self.0.arrivals.lock().expect("held");
        let mut next = arrivals.last().cloned().unwrap_or_default();
        for fact in request["retract"].as_array().into_iter().flatten() {
            let entity = fact["entity"].as_str().unwrap_or_default();
            if next.get(entity).is_some_and(|held| held["status"] == fact["value"]) {
                next.remove(entity);
            }
        }
        for fact in request["append"].as_array().into_iter().flatten() {
            let entity = fact["entity"].as_str().unwrap_or_default();
            next.insert(entity.to_string(), json!({"id": entity.trim_start_matches("task:"), "status": fact["value"]}));
        }
        arrivals.push(next);
        commits.push((request.clone(), incarnated.map(|(cell, generation)| (cell.to_string(), generation))));
        Ok(Memory::receipt(commits.len() - 1, request))
    }

    fn probe_commit(&self, request: &Value) -> Probed {
        match self.0.commits.lock().expect("held").iter().position(|(made, _)| made["act"] == request["act"]) {
            Some(stamp) => Probed::Happened(EffectResult::of(Datum::from_json(&Memory::receipt(stamp, request)))),
            None => Probed::NotHappened("the act is not in memory".into()),
        }
    }

    fn incarnate(&self, _: &str, _: &str) -> Result<u64, FactsEdgeError> {
        let mut incarnations = self.0.incarnations.lock().expect("held");
        *incarnations += 1;
        Ok(*incarnations)
    }
}

/// The views a host hands a carried cell, over [`Memory`]: the set `tasks`
/// is every task, read under the key `tasks`, its cover the tasks and the
/// prefix `task:`.
struct MemoryViews(Arc<Memory>);

impl MemoryViews {
    fn cover(tasks: &BTreeMap<String, Value>) -> ReadCover {
        ReadCover { entities: tasks.keys().cloned().collect(), classes: Default::default(), prefixes: ["task:".to_string()].into() }
    }
}

impl SetReads for MemoryViews {
    fn read(&self, _: &str, request: &Value, reads: &ReadSet, pending: &[Pending])
        -> Result<(Value, ReadCover, Option<String>), EdgeFailure> {
        let set = request["set"].as_str().unwrap_or_default();
        if !reads.covers(&ReadRequest::scope(set)) {
            return Err(EdgeFailure::Refused(format!("{} is outside the invocation's read set", ReadRequest::scope(set))));
        }
        assert!(pending.is_empty(), "no proposal is folded here");
        let arrival = self.0.head();
        let tasks = self.0.at(arrival).unwrap_or_default();
        let answer = json!({"reads": {"tasks": tasks.values().collect::<Vec<_>>()}, "cursor": {"store": "memory", "arrival": arrival}});
        Ok((answer, MemoryViews::cover(&tasks), None))
    }

    fn lookup_cut(&self, _: &str, _: &str) -> Result<(String, u64, ReadCover, Option<String>), EdgeFailure> {
        let arrival = self.0.head();
        Ok(("memory".into(), arrival, MemoryViews::cover(&self.0.at(arrival).unwrap_or_default()), None))
    }

    fn looked_up(&self, _: &str, _: &str, cut: &Cut, rows: &Value, request: &str, ask: &Value) -> Result<LookedUp, LookupRefusal> {
        assert_eq!(rows["key"], "tasks", "the row shape the manifest states reaches the views");
        let entity = format!("task:{}", ask["id"].as_str().ok_or("a row asks by id")?);
        let tasks = self.0.at(cut.arrival).ok_or("no such cut")?;
        assert_eq!(request, VIEWS_ROW);
        Ok(LookedUp { value: tasks.get(&entity).cloned().unwrap_or(Value::Null), used: json!({"entity": entity}) })
    }

    fn read_instant_key(&self, _: &str, _: &str) -> Result<Option<String>, EdgeFailure> {
        Ok(None)
    }

    fn read_at_cut(&self, _: &str, cut: &Cut, _: &ReadSetDeclaration, _: &str, _: &[Pending])
        -> Result<Map<String, Value>, EdgeFailure> {
        let tasks = self.0.at(cut.arrival).ok_or_else(|| EdgeFailure::Refused(format!("no arrival {}", cut.arrival)))?;
        Ok(Map::from_iter([("tasks".to_string(), json!(tasks.values().collect::<Vec<_>>()))]))
    }
}

fn returned(result: AttemptResult) -> Value {
    match result {
        AttemptResult::Returned(answer) => answer.to_json().expect("json"),
        other => panic!("answered: {other:?}"),
    }
}

#[test]
fn a_carried_cells_reads_and_commits_cross_edges_in_memory_and_a_commit_rests_on_what_its_read_covered() {
    let memory = Memory::holding(&[("1", "open")]);
    let views = CarriedViews::new("tasks", MemoryViews(Arc::clone(&memory)), ["tasks".to_string()]);
    let host = tempfile::tempdir().expect("a scratch host directory");
    let journal = x0k_cell_cog::journal_name::JournalName::open(host.path()).expect("the journal named");
    let facts = CarriedFacts::new("tasks", MemorySpine(Arc::clone(&memory))).naming_turns(Arc::clone(&journal));

    let (heard, beside) = EdgeHandler::performed(&views, &effect(), 1, &tag("read"), &Datum::from_json(&json!({"set": "tasks"})));
    let read = returned(heard);
    assert_eq!(read["reads"]["tasks"], json!([{"id": "1", "status": "open"}]), "the set's rows: {read}");
    assert_eq!(read["cursor"], json!({"store": "memory", "arrival": 1, "entities": ["task:1"], "classes": [], "prefixes": ["task:"]}),
        "the cursor names the cut and what the read covered");
    let reference = beside.expect("a read is answered by reference");
    assert_eq!(reference.to_json().expect("json"), json!({"reference": {"request": {"set": "tasks"}, "cursor": read["cursor"]}}));
    let outside = EdgeHandler::perform(&views, &effect(), 1, &tag("read"), &Datum::from_json(&json!({"set": "notes"})));
    assert!(matches!(&outside, AttemptResult::Failed(EdgeFailure::Refused(why)) if why.contains("views/notes")), "{outside:?}");

    let commit = |call: &str, read: &Value| json!({"call": call, "attempt": 1, "read": read,
        "writes": [{"append": {"entity": "task:2", "predicate": "task:status", "value": "open"}},
            {"append": {"entity": "task:1", "predicate": "task:status", "value": "done"}},
            {"retract": {"entity": "task:1", "predicate": "task:status", "value": "done"}}]});
    let made = returned(EdgeHandler::perform(&facts, &effect(), 1, &tag("commit"), &Datum::from_json(&commit("c1", &read["cursor"]))));
    assert_eq!(made, json!({"stamp": 0, "facts": 2}), "the writes netted per fact, the last to each holding");
    let [(asked, incarnated)] = memory.commits().try_into().expect("one commit");
    assert_eq!(incarnated, None, "facts never incarnated name no cog incarnation");
    assert_eq!(asked["cause"], format!("cell:tasks@{}:c1", journal.id()), "the cause names the turn: the journal and the call");
    assert_eq!(asked["act"].as_str().map(str::len), Some(32), "the act is named by the cell, the call and the attempt: {asked}");
    assert_eq!(asked["read_set"], json!({"cut": {"store": "memory", "arrival": 1}, "entities": ["task:1", "task:2"],
        "classes": [], "prefixes": ["task:"]}), "it rests on what the read covered and the entities it writes");
    assert_eq!(asked["retract"][0]["entity"], "task:1", "withdrawn before asserted: {asked}");

    let again = returned(EdgeHandler::perform(&facts, &effect(), 1, &tag("commit"), &Datum::from_json(&commit("c1", &read["cursor"]))));
    assert_eq!(again["replayed"], true, "the call's attempt asked again is the same act");
    let committed = memory.commits().len();
    let mut stating = commit("c3", &read["cursor"]);
    stating["cause"] = json!("cell:intent@0000000000000000:forged");
    let refused = EdgeHandler::perform(&facts, &effect(), 1, &tag("commit"), &Datum::from_json(&stating));
    assert!(matches!(refused, AttemptResult::Failed(_)), "a commit that states its own cause is refused: {refused:?}");
    assert_eq!(memory.commits().len(), committed, "and nothing is committed for it");
    let stale = returned(EdgeHandler::perform(&facts, &effect(), 1, &tag("commit"), &Datum::from_json(&commit("c2", &read["cursor"]))));
    assert_eq!(stale, json!({"stale_base": true}), "a commit on a read the store moved past is stale");
    assert!(matches!(EdgeHandler::probe(&facts, &effect(), 1, &tag("commit"), &Datum::from_json(&commit("c1", &read["cursor"]))),
        Probed::Happened(_)), "a commit left with no answer is found by its act");
    assert!(matches!(EdgeHandler::probe(&facts, &effect(), 1, &tag("commit"), &Datum::from_json(&commit("c3", &read["cursor"]))),
        Probed::NotHappened(_)), "one never made did not happen");

    let kept = Datum::from_json(&reference.to_json().expect("json")["reference"]);
    let reread = EdgeHandler::reread(&views, &effect(), 1, &tag("read"), &kept);
    assert_eq!(returned(reread), read, "read again by its reference after the store moved, it is the same answer");
    let now = returned(EdgeHandler::perform(&views, &effect(), 1, &tag("read"), &Datum::from_json(&json!({"set": "tasks"}))));
    assert_eq!(now["reads"]["tasks"], json!([{"id": "1", "status": "open"}, {"id": "2", "status": "open"}]), "a read now sees it");

    let looking = CarriedViews::new("tasks", MemoryViews(Arc::clone(&memory)), ["tasks".to_string()])
        .looking_up(BTreeMap::from([("tasks".to_string(), json!({"key": "tasks"}))]));
    let cut = returned(EdgeHandler::perform(&looking, &effect(), 1, &tag("read"), &Datum::from_json(&json!({"set": "tasks", "lookup": true}))));
    assert_eq!((cut["cursor"]["lookup"].clone(), cut["cursor"]["arrival"].clone()), (json!(true), json!(2)), "{cut}");
    let row = returned(EdgeHandler::perform(&looking, &effect(), 1, &tag("row"),
        &Datum::from_json(&json!({"cursor": cut["cursor"], "ask": {"class": "Task", "id": "2"}}))));
    assert_eq!(row, json!({"value": {"id": "2", "status": "open"}, "used": {"entity": "task:2"}}), "a row asked by id, at the cut");
    let unlooked = EdgeHandler::perform(&views, &effect(), 1, &tag("row"),
        &Datum::from_json(&json!({"cursor": cut["cursor"], "ask": {"class": "Task", "id": "2"}})));
    assert!(matches!(&unlooked, AttemptResult::Failed(EdgeFailure::Refused(why)) if why.contains("not a set this cell looks up")),
        "{unlooked:?}");
}

#[test]
fn a_carried_cells_commit_names_its_incarnation_and_one_asked_after_a_newer_incarnation_never_reaches_the_spine() {
    let memory = Memory::holding(&[]);
    let fence = Arc::new(CogIncarnationFence::default());
    let unincarnated = CarriedFacts::new("tasks", MemorySpine(Arc::clone(&memory)));
    let (announcement, generation) = (fence.announce(), unincarnated.incarnate("host").expect("incarnated"));
    let incarnated = unincarnated.cog_incarnated(Arc::clone(&fence), announcement, Some(generation));
    assert_eq!(incarnated.generation(), Some(1));
    let write = |call: &str| Datum::from_json(&json!({"call": call, "attempt": 1,
        "writes": [{"append": {"entity": "task:1", "predicate": "task:status", "value": "open"}}]}));
    returned(EdgeHandler::perform(&incarnated, &effect(), 1, &tag("commit"), &write("c1")));
    assert_eq!(memory.commits()[0].1, Some(("tasks".to_string(), 1)), "the commit names the cell's cog incarnation and its generation");
    fence.announce();
    let superseded = EdgeHandler::perform(&incarnated, &effect(), 1, &tag("commit"), &write("c2"));
    assert!(matches!(&superseded, AttemptResult::Failed(_)), "{superseded:?}");
    assert_eq!(memory.commits().len(), 1, "a superseded cog incarnation's commit is refused before it reaches the spine");
}
```
