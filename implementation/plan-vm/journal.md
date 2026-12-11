# x0k-journal: the journal interface and its durability contract

```turtle folio:document
implementation:plan-vm\/journal a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "The interface a durable execution is recorded through: an append that returns before its row is durable and is admitted per append, positions that are each execution's own, a durable watermark per execution and a wait on it that starts a commit, the effect durability classes, and a plain-file store as the default." ;
    x0k:concerns "journal", "durability", "recovery", "interface", "plan" ;
    x0k:cites implementation:plan-vm\/vm-host,
        implementation:malleable-runtime\/cell-journal ;
    x0k:constrainedBy architecture:execution-journal,
        architecture:effect-identity,
        architecture:plan-vm-public-surface ;
    x0k:motivatedBy intent:7f137828-e119-49c2-8651-d675eebe0258 ;
    folio:tangleCrate "crates/x0k-journal" ;
    folio:tangleRoot "src/lib.rs" .
```

An execution's journal is the one record it resumes from
(`x0k:architecture/execution-journal`). The runtime that drives executions,
`vm_host` in `x0k-vm-host`, relies on what a journal promises, and on
nothing beneath it: when an appended row may be lost, which rows a crash
can take, how long an effect waits before it touches the world. Those
promises are the interface. They are stated here once, as types and doc
comments, in a crate that depends on no part of x0k, so the runtime
ships without x0k (`x0k:architecture/plan-vm-public-surface`, "The
journal"). The plain-file store this chapter also defines is the
interface's default; `x0k-cell-journal`, with its spine mirror, leases
and entry store, is x0k's implementation of the same trait.

The carried example is Alice's program, which asks a remote service to
publish a post and then reads the clock. Her host appends the `eff` row
for the publish and goes on computing. Before the publish leaves the
machine, the host waits until that row is durable; the wait starts a
commit, and the one flush that commit makes also covers the rows Bob's
execution appended meanwhile in the same store. The clock read waits for
nothing. If Alice's process is killed, every row it appended survives in
the operating system. If her machine loses power after the publish, the
journal still holds the publish's `eff` row, so the next host does not
publish blind; it may have lost the clock reading, and reads the clock
again.

## The contract, as decided

Two decisions fix the semantics, and the operator approved them on
2026-10-04. They are quoted where the types below rely on them.

```x0k:transclude {ref="x0k:architecture/execution-journal#8-durability-a-pipelined-journal-and-its-watermark"}
```

```x0k:transclude {ref="x0k:architecture/execution-journal#9-the-journal-interface-and-who-holds-it"}
```

The signature was agreed with Servitor, who builds the x0k
implementation, before either side built: `append` returns at once with
the execution, its position and the store's cursor; `durable` answers a
per-execution watermark; `wait_durable` blocks and starts a commit when
none is in flight; batches span executions; the wait is blocking only,
and a caller waiting on several executions loops over them, since later
waits on a shared store find the work done.

## The crate

<a name="chunk-manifest"></a><sub>[`Cargo.toml`](../../crates/x0k-journal/Cargo.toml) · `#manifest`</sub>

```toml {#manifest file="Cargo.toml"}
[package]
name = "x0k-journal"
version = "0.1.0"
edition = { workspace = true }
license = "MIT"
description = "The journal interface a durable execution is recorded through: per-append admission, per-execution positions, a durable watermark and a wait on it, effect durability classes, a root's admission and its id, and a plain-file default store."
repository = "https://github.com/0k-dot-computer/x0k-haliwell"
readme = "../../README.md"
keywords = ["haliwell", "wasm", "wasmtime", "capabilities", "sandbox"]

[dependencies]
# A root's id is the BLAKE3 of its admission's canonical JSON ("Admitting a root").
blake3 = "1"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
# The durability class an effect declares is the host contract's.
x0k-runtime-contract = { path = "../x0k-runtime-contract", version = "0.1.0" }
```

Its dependencies serve one job: a root's admission is JSON, read back
through a declared shape, and its id is a BLAKE3 digest ("Admitting a
root"). All are already in `x0k-plan`, which publishes this crate beside
it. Everything else the crate needs (the
plain-file store's link digest, a scratch directory for its tests) is small
enough to write here.

<a name="chunk-lib"></a><sub>[`src/lib.rs`](../../crates/x0k-journal/src/lib.rs) · `#lib`</sub>

```rust {#lib file="src/lib.rs"}
//! x0k-journal: the journal interface a durable execution is recorded
//! through, its durability contract, and the plain-file store that is its
//! default (`corpora/x0k/implementation/plan-vm/journal.md`).
//!
//! The semantics are `x0k:architecture/execution-journal` §8–9 and
//! `x0k:architecture/effect-identity` §1 and §3, stated here as types. The
//! crate depends on `blake3` and `serde` alone, so a runtime that records
//! executions through it ships without x0k.

use std::fmt;
```

## Cogs and positions

A cog id is opaque: a journal is opened by one and never parses
one (`execution-journal` §9). It is hierarchical by exactly one
derivation, the one `effect-identity` §1 defines: a spawned child's id is
its parent's id and the position of the spawn. `vm_host` already names a
call's child `<parent>@<position>`, so that is the spelling.

<a name="chunk-exec-id"></a><sub>[`src/lib.rs`](../../crates/x0k-journal/src/lib.rs) · `#exec-id`</sub>

```rust {#exec-id file="src/lib.rs"}

/// A cog's durable identity (`effect-identity` §1). Opaque: the interface
/// opens a journal by it and never parses one. Hierarchical by exactly one
/// derivation, [`CogId::child`].
#[derive(Clone, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct CogId(String);

/// The quarantined `x0k-vm-host`'s name for [`CogId`]. Nothing outside the
/// quarantine names it.
pub type ExecId = CogId;

impl CogId {
    /// A root cog's id, as its launcher minted it.
    pub fn new(id: impl Into<String>) -> Self {
        CogId(id.into())
    }

    /// The child that this cog's spawn at `position` names:
    /// `<parent>@<position>`, the only derivation the interface defines.
    pub fn child(&self, position: u64) -> Self {
        CogId(format!("{}@{position}", self.0))
    }

    pub fn as_str(&self) -> &str {
        &self.0
    }
}

impl fmt::Display for CogId {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str(&self.0)
    }
}

impl From<&str> for CogId {
    fn from(id: &str) -> Self {
        CogId::new(id)
    }
}

impl From<String> for CogId {
    fn from(id: String) -> Self {
        CogId::new(id)
    }
}
```

A position is a row's ordinal in its own execution's journal, counted
from its first row (`execution-journal` §1). A store that keeps several
executions has a cursor of its own over all of them; it is reported as
`seq` so a store can be read in its own order, and it is never a
position: an execution's positions never depend on how many rows another
wrote first.

<a name="chunk-appended"></a><sub>[`src/lib.rs`](../../crates/x0k-journal/src/lib.rs) · `#appended`</sub>

```rust {#appended file="src/lib.rs"}

/// What an append answers, at once and before its row is durable.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct Appended {
    pub execution: CogId,
    /// The row's ordinal among its execution's own rows, from 0.
    pub position: u64,
    /// Where the row sits in the store's own order: a cursor for reading
    /// the store, never a position.
    pub seq: u64,
}

/// A row as read back, with where it sits.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct Recorded<R> {
    pub execution: CogId,
    pub position: u64,
    pub seq: u64,
    pub row: R,
}
```

## The row

The interface does not fix a row format, and that is a choice. The
journal's five kinds of row (`execution-journal` §1) carry values the
runtime encodes, and the stores that hold them already disagree on how:
`x0k-cell-journal` keeps a `kind` and a JSON `data` value and hashes its
link over exactly those (`entry_hash(seq, kind, data, prev)`), and its
existing journals are written that way. Those journals hold the
operator's real data (drive journals, cell turns, servitor sessions). A
row type fixed here could only be bytes, since this crate cannot name a
JSON value, and then that store would encode its data into the
interface's bytes on every append and decode it back on every read, or
change what its chain hashes. Either moves a format Servitor owns for no
gain, and rewrites data nobody may lose.

So the row is the store's own: `JournalStore::Row` is an associated
type, and the one thing the interface asks of it is its kind, which a
read by kind needs (`execution-journal` §9: "read by position, range and
kind"). `x0k-cell-journal` declares its `(kind, data)` pair, and its line
format and digests stay byte for byte as they are. The plain-file default
keeps a kind and a body of bytes, and offers two rows over them:
[`TextRow`], whose body is text, for a runtime that writes JSON, and
[`ByteRow`], whose body is any bytes, for a runtime whose rows are
already bytes, as the machine's canonical CBOR is
(`x0k:implementation/platform/runtime-native`). A host that only waits on
a store holds its durability through [`Durability`], which names no row
at all.

<a name="chunk-row"></a><sub>[`src/lib.rs`](../../crates/x0k-journal/src/lib.rs) · `#row`</sub>

```rust {#row file="src/lib.rs"}

/// What the interface asks of a store's row: its kind (`admit`, `input`,
/// `eff`, `eff_result`, `evolve`, `terminal`, or a store's own), so rows
/// can be read by kind.
pub trait JournalRow {
    fn kind(&self) -> &str;
}
```

A runtime that records through the trait is generic in the row, as
`vm_host` is, and needs one thing more than the kind: to build a row
and to read back what it holds. That is [`BodyRow`]. Its body is again
the store's own (`TextRow`'s text, `x0k-cell-journal`'s JSON value), so
naming it moves no format: the runtime says what bodies it can encode
its rows into, and a store whose body is one of them serves it as it is.
`vm_host` writes JSON, so it serves both stores above, the cell journal
without re-encoding a row and the plain file by parsing its text.

<a name="chunk-body-row"></a><sub>[`src/lib.rs`](../../crates/x0k-journal/src/lib.rs) · `#body-row`</sub>

```rust {#body-row file="src/lib.rs"}

/// A row a runtime builds from a kind and a body and reads back the same
/// way: what a runtime generic in the row asks beyond its kind. The body
/// is the store's own, so neither the row nor its line changes for it.
pub trait BodyRow: JournalRow + Sized {
    /// What the row holds beside its kind.
    type Body;

    /// The row of `kind` holding `body`.
    fn from_body(kind: String, body: Self::Body) -> Self;

    /// What the row holds beside its kind.
    fn body(&self) -> &Self::Body;
}
```

## Admission, per append

The execution's lease holder is its only writer, and admission is checked
on every append, never once at open (`execution-journal` §2). The writer
hands the store a check; the store calls it with the head the row would
follow, under whatever exclusion it appends under, so the comparison and
the write are one step. A refused append writes nothing.

<a name="chunk-admission"></a><sub>[`src/lib.rs`](../../crates/x0k-journal/src/lib.rs) · `#admission`</sub>

```rust {#admission file="src/lib.rs"}

/// The head a row would follow, as the store sees it under its append
/// exclusion.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct Head<'a> {
    pub execution: &'a CogId,
    /// The position the row would take.
    pub next: u64,
    /// The store's chain digest the row would follow: the execution's own
    /// in a store that chains each execution, the store's in one that
    /// chains its whole file. Compared, never parsed.
    pub digest: &'a str,
}

/// A writer's answer to a [`Head`]: write the row, or refuse with a reason.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum Admission {
    Admit,
    Refuse(String),
}
```

## Errors

<a name="chunk-error"></a><sub>[`src/lib.rs`](../../crates/x0k-journal/src/lib.rs) · `#error`</sub>

```rust {#error file="src/lib.rs"}

/// Why a journal refused.
#[derive(Debug)]
pub enum Error {
    /// The file or the device refused.
    Io(std::io::Error),
    /// The append's admission refused it, or another writer holds the
    /// journal; nothing was written.
    Refused(String),
    /// The journal is damaged somewhere a crash cannot leave damage: before
    /// its final line, at the store cursor `at` (`execution-journal` §8, "A
    /// torn tail is the crash boundary").
    Corrupt { at: u64, reason: String },
    /// A wait named a position its execution has not appended, which no
    /// commit will ever cover.
    NotAppended { cog_id: CogId, position: u64 },
    /// The journal, or the row read at the store cursor `at`, is in a
    /// format this store does not read.
    Format { at: u64, fault: FormatFault },
    /// A commit failed. What was written after the last good commit may
    /// never reach the disk (a failed flush can drop the pages it was
    /// asked to write), so the store refuses every later append and wait.
    CommitFailed(String),
    /// Another implementation's own error.
    Store(Box<dyn std::error::Error + Send + Sync>),
}

/// A journal's answer.
pub type Result<T> = std::result::Result<T, Error>;

/// Why a journal, or one of its rows, is in a format a store does not read.
#[derive(Debug)]
pub enum FormatFault {
    /// The journal is in the plain-file store's earlier text lines, which
    /// escaped their bodies and counted nothing.
    TextLines,
    /// A row's body is bytes that are not text, read as text.
    NotText(std::string::FromUtf8Error),
}

impl fmt::Display for FormatFault {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            FormatFault::TextLines => f.write_str("a line of the earlier text format, which escaped its body and \
                counted nothing; this store reads only records"),
            FormatFault::NotText(error) => write!(f, "its body is bytes, not text: {error}"),
        }
    }
}

impl fmt::Display for Error {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Error::Io(error) => write!(f, "journal i/o: {error}"),
            Error::Refused(reason) => write!(f, "journal refused the append: {reason}"),
            Error::Corrupt { at, reason } => write!(f, "journal damaged at row {at}, before its final line: {reason}"),
            Error::NotAppended { cog_id, position } =>
                write!(f, "execution {cog_id} has no row at position {position} to wait for"),
            Error::Format { at, fault } => write!(f, "journal format refused at row {at}: {fault}"),
            Error::CommitFailed(reason) => write!(f, "a journal commit failed, so nothing more is admitted: {reason}"),
            Error::Store(error) => write!(f, "journal store: {error}"),
        }
    }
}

impl std::error::Error for Error {
    fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
        match self {
            Error::Io(error) => Some(error),
            Error::Store(error) => Some(&**error),
            _ => None,
        }
    }
}

impl From<std::io::Error> for Error {
    fn from(error: std::io::Error) -> Self {
        Error::Io(error)
    }
}
```

## Durability: the watermark and the wait

An append does not wait for the disk (`execution-journal` §8). Each
execution has a durable watermark, the highest of its positions up to
which every row is on stable storage, and a host that is about to let a
row's consequence leave the process waits for the watermark to pass that
row. The wait starts a commit when none in flight covers the row; nothing
commits on a timer, so a store nobody waits on never flushes, and a store
somebody waits on flushes at once.

The watermark is after-closed: a row is under it only when every row it
names in another execution's journal is durable too, so a crash never
keeps a parent's settlement while losing the child's `terminal` it names.
And it is not reported before the writer's first commit: rows a crashed
process left in the operating system's cache are not durable until a
commit covers them, so a writer commits once at open.

This half of the interface is a trait of its own, because it names no row:
a host that only gates effects holds a store as `&dyn Durability`, whatever
its rows are. `pipelined` is how a store says whether it needs gating at
all. A store that flushes every row before `append` returns, as
`x0k-cell-journal` does until its pipelined writer lands, answers `false`,
and a host keeps its behaviour unchanged on it; the method has no default,
so no store claims either answer by omission.

<a name="chunk-durability"></a><sub>[`src/lib.rs`](../../crates/x0k-journal/src/lib.rs) · `#durability`</sub>

```rust {#durability file="src/lib.rs"}

/// The durability half of the interface (`execution-journal` §8). On its
/// own so a host can hold a store's watermark without naming its row type.
pub trait Durability {
    /// The execution's durable watermark: the highest of its positions up to
    /// which every one of its rows is on stable storage, or `None` while no
    /// row of it is. After-closed: a row is at or under it only when every
    /// row it names in another execution is durable too. It never moves
    /// back while the store is open, and is not reported before the
    /// writer's commit at open.
    fn durable(&self, cog_id: &CogId) -> Option<u64>;

    /// Block until `durable(execution) >= position`. When no commit in
    /// flight covers the row, start one; never wait on a timer. A position
    /// the execution has not appended is refused, not waited for forever.
    fn wait_durable(&self, cog_id: &CogId, position: u64) -> Result<()>;

    /// Whether `append` returns before its row is durable. A store that
    /// makes each row durable before `append` returns answers `false`, and
    /// a host need gate nothing on it.
    fn pipelined(&self) -> bool;
}
```

## The store

The rest of `execution-journal` §9: append at the head, read by position,
range and kind, list the executions, verify a chain. One read more is by
cursor: the `seq` an append answers is "a cursor for reading the store",
and a resume holds one, the cursor of the row its snapshot was taken at.
Reading on from it by position would need the row's position first, which
a store that numbers rows per execution can only find by reading the
execution from the start; read by cursor, a resume reads the rows after
its snapshot and no others (`execution-journal`, "What a crash leaves": the cost law).
And a store says where an execution's head stands, its next position, so a
reader that wants only the newest rows, as a settle wants the effect its
execution waits on, reads those and no others.

<a name="chunk-store"></a><sub>[`src/lib.rs`](../../crates/x0k-journal/src/lib.rs) · `#store`</sub>

```rust {#store file="src/lib.rs"}

/// A journal store: any number of executions' journals, each with its own
/// positions, chain and watermark (`execution-journal` §9).
pub trait JournalStore: Durability {
    /// The store's own row (see the chapter, "The row").
    type Row: JournalRow;

    /// Write `row` as `cog_id`'s next row and return at once, before it
    /// is durable (`execution-journal` §8). `admit` is handed the head the
    /// row would follow, under the store's append exclusion, and must not
    /// call back into the store; a refusal writes nothing and answers
    /// [`Error::Refused`] (`execution-journal` §2).
    fn append(&self, cog_id: &CogId, row: Self::Row, admit: &dyn Fn(&Head<'_>) -> Admission)
        -> Result<Appended>;

    /// `cog_id`'s rows at positions `from..=upto`, in order; fewer when
    /// it has fewer, none for an execution the store does not hold.
    fn read(&self, cog_id: &CogId, from: u64, upto: u64) -> Result<Vec<Recorded<Self::Row>>>;

    /// `cog_id`'s rows of `kind` at positions `from..=upto`, in order.
    fn read_kind(&self, cog_id: &CogId, kind: &str, from: u64, upto: u64)
        -> Result<Vec<Recorded<Self::Row>>> {
        Ok(self.read(cog_id, from, upto)?.into_iter().filter(|recorded| recorded.row.kind() == kind).collect())
    }

    /// `cog_id`'s rows whose store cursors lie in `from..=upto`, in
    /// order: how a reader holding a row's cursor, as a resume holds the
    /// cursor of the row its snapshot was taken at, reads on from that row
    /// without reading the execution from its first. A store that can seek
    /// by cursor answers it without the read below.
    fn read_cursors(&self, cog_id: &CogId, from: u64, upto: u64) -> Result<Vec<Recorded<Self::Row>>> {
        Ok(self.read(cog_id, 0, u64::MAX)?.into_iter()
            .filter(|recorded| (from..=upto).contains(&recorded.seq)).collect())
    }

    /// The position `cog_id`'s next row takes: one past its last row's,
    /// or 0 for an execution the store holds no row of. It is how a reader
    /// that wants an execution's newest rows reads them alone, as a settle
    /// reads the effect its execution waits on (`vm-host`, "Effects that
    /// answer later"). A store that keeps each execution's head answers it
    /// without the read below.
    fn next_position(&self, cog_id: &CogId) -> Result<u64> {
        Ok(self.read(cog_id, 0, u64::MAX)?.last().map_or(0, |recorded| recorded.position + 1))
    }

    /// Every cog the store holds a row of.
    fn executions(&self) -> Result<Vec<CogId>>;

    /// Walk `cog_id`'s chain as it stands on the store's medium; a
    /// broken link is [`Error::Corrupt`].
    fn verify(&self, cog_id: &CogId) -> Result<()>;
}
```

## Durability classes

What waits is decided per effect, by what a machine crash that lost its
rows could leave behind (`effect-identity` §3):

```x0k:transclude {ref="x0k:architecture/effect-identity#3-one-recovery-rule-and-what-each-effect-declares"}
```

The classes are ordered by strength, so a batch of effects asked as one
takes the strongest of its members' (`Iterator::max`). An effect that
declares none is world-changing: an undeclared effect costs a wait, never
a lost act.

<a name="chunk-class"></a><sub>[`src/lib.rs`](../../crates/x0k-journal/src/lib.rs) · `#class`</sub>

```rust {#class file="src/lib.rs"}

// The durability class is one of the three things a bound operation
// declares, so it lives with the declaration, in the host contract
// (`x0k:implementation/platform/runtime-contract`). The journal, which
// gates an effect on it, names it as it always did.
pub use x0k_runtime_contract::{DurabilityClass, UnknownClass};
```

## What the interface's own tests pin

The derivation is the only thing the interface computes from an id; the
classes default to the strongest, order by strength and spell as the
decision does; and the durability half stays usable without naming a row.

<a name="chunk-interface-tests"></a><sub>[`src/lib.rs`](../../crates/x0k-journal/src/lib.rs) · `#interface-tests`</sub>

```rust {#interface-tests file="src/lib.rs"}

#[cfg(test)]
mod interface_tests {
    use super::*;

    #[test]
    fn a_child_is_named_by_its_parent_and_the_spawn_position() {
        let alice = CogId::new("alice-session");
        assert_eq!(alice.child(4).as_str(), "alice-session@4");
        assert_eq!(alice.child(4).child(0).as_str(), "alice-session@4@0");
        assert_ne!(alice.child(4), alice.child(40));
    }

    #[test]
    fn an_undeclared_effect_is_world_changing_and_a_batch_takes_the_strongest() {
        assert_eq!(DurabilityClass::default(), DurabilityClass::WorldChanging);
        assert!(DurabilityClass::WorldChanging.waits());
        assert!(!DurabilityClass::ReadLocal.waits() && !DurabilityClass::WriteLocal.waits());
        let batch = [DurabilityClass::ReadLocal, DurabilityClass::WorldChanging, DurabilityClass::WriteLocal];
        assert_eq!(batch.into_iter().max(), Some(DurabilityClass::WorldChanging));
        for class in DurabilityClass::ALL {
            assert_eq!(class.as_str().parse::<DurabilityClass>(), Ok(class));
        }
        assert!("observation".parse::<DurabilityClass>().is_err(), "a recovery declaration is not a class");
    }

    /// The durability half is an object, so a host holds it without naming
    /// a store's row.
    #[test]
    fn the_durability_half_names_no_row() {
        struct EveryRowDurable;
        impl Durability for EveryRowDurable {
            fn durable(&self, _: &CogId) -> Option<u64> {
                Some(0)
            }
            fn wait_durable(&self, _: &CogId, _: u64) -> Result<()> {
                Ok(())
            }
            fn pipelined(&self) -> bool {
                false
            }
        }
        let held: &dyn Durability = &EveryRowDurable;
        assert!(!held.pipelined());
        assert_eq!(held.durable(&CogId::new("e")), Some(0));
    }
}
```

## Admitting a root

A child's id is derived from its parent's id; a root's id has nothing to
derive from. `effect-identity` §1 names it by what it is: a root's identity is
the digest of its `admit` row, the row at its position 0
(`execution-journal` §1).

```x0k:transclude {ref="x0k:architecture/effect-identity#1-executions"}
```

This section defines that row and that digest once, here, so the host that
runs a root and the launcher that admits it compute the same id. Writing the
row is not here. That takes a lease, and the lease is the embedder's: in x0k
it is `x0k-cell-journal`'s lease edge (`session-lease.md`, "Admitting a
root").

Alice launches her drive under the name `alice-drive`. The launcher states
five things: the method's compiled program, the interpreter that will run it,
the argument it is bound to, the authority it runs under, and the name. Their
canonical JSON is hashed with BLAKE3, and the root is
`blake3:<hex>`, spelled the way program ids and seeds are. When she relaunches
it after a crash, the same five things give the same id, so the launcher finds
its own `admit` row already there: that is a resume. If the method was rebuilt
in the meantime, the program differs, the digest differs, and the slot her
name holds refuses with `changed pins` instead of starting a second history
under that name.

The fields are these, and each spells exactly one thing:

| field | what it holds |
|---|---|
| `program` | the method's compiled program id (its graph pin) |
| `interpreter` | `{driver, protocol}`: the driver program's id and the protocol version the vm_server hello answers |
| `input` | the bound argument, exactly the value table the run receives |
| `authority` | a canonical reference to what the launch runs under, never grant bytes: `{"kind":"owner","node":…}`; `{"kind":"unidentified"}` for a profile with no device identity, provenance only (accepted 2026-10-05, Servitor's goal-drive switch); or `{"kind":"test"}` in tests |
| `nonce` | the launcher's stable name; a slot is a store and a name, and holds at most one root |

`mclock` is recorded beside them when a stamped writer knows it, and so is
`build`, the vm_server build that answered the hello. Neither is in identity,
and neither is compared. Identity pins meaning, not bytes: every conforming
build gives the same result for the same value and journaled inputs
(`gallowglass-substrate`), and every evaluator change rebuilds vm_server, a
pure speed-up included. With the build in identity, every landing would make
every root in flight refuse to resume. A rebuilt method still refuses: its
program id and the driver's are content addresses, so a changed program is
`changed pins`. The machine configuration (word size, budgets) stays out too;
it decides only resource refusals, which any host may vary. The id is never
stored inside its own preimage: the store keeps it as the row's execution,
beside the fields.

`lease` is recorded beside them the same way: the embedder's account of the
lease the admitting launch held, which this crate does not read. In x0k it is
`"none"` for a launch admitted with no holder, or the holder it claimed
(`session-lease.md`, "Admitting a root"). It is never hashed and never
compared, for the reason `build` is not: a root resumed by its holder's
successor, or admitted with no holder and resumed by one, is the same root.
It is there so that a reader of the journal can tell, after the fact, which
roots were admitted with no one holding the session. Those are admitted
under an interim rule, kept while some launchers cannot mint a lease, and the
record is how they are found when that rule becomes a refusal. Only the admitting launch writes it; an adoption writes
nothing, so the row keeps the first launch's account.

A number in `input` or `authority` must be an integer. A float has more than
one spelling, so it could not have one digest, and an admission that has to be
recomputed on resume cannot carry a value whose bytes depend on the printer.
Refusing it here keeps the digest a function of the value.

`authority` is provenance. A run records it and never checks it against a live
grant; enforcing a grant belongs to the edge that performs the effect
(`core-and-edges` §2). Because the authority is in the identity, a profile
that gains a device identity between launches refuses a relaunch under the
same name as `changed authority`: its `unidentified` root and its `owner` one
are two histories. It becomes the admission declaration's id once
artifact admission is built.

### The canonical bytes

The bytes hashed are the canonical JSON this crate also gives
`x0k-cell-journal`, whose row links hash with it: object keys sorted at every
level, compact separators, strings as `serde_json` writes them (UTF-8 kept
as is, quote and backslash escaped, controls escaped as `\n` or `\u00XX`).
It lives here so there is one encoder for both crates. It is not RFC 8785:
keys sort by their UTF-8 bytes rather than UTF-16 code units, and numbers are
written as `serde_json` writes them. An admission holds integers only, whose
spelling the two agree on.

<a name="chunk-canonical-json"></a><sub>[`src/canonical_json.rs`](../../crates/x0k-journal/src/canonical_json.rs) · `#canonical-json`</sub>

```rust {#canonical-json file="src/canonical_json.rs"}
//! Canonical compact JSON: object keys sorted at every nesting level, no
//! whitespace. The bytes an admission's id and `x0k-cell-journal`'s row
//! links hash, so representation never leaks into identity.

use serde_json::{Map, Value};

/// `value` as canonical compact JSON.
pub fn stable_stringify(value: &Value) -> String {
    sorted(value).to_string()
}

fn sorted(value: &Value) -> Value {
    match value {
        Value::Object(map) => {
            let mut keys: Vec<&String> = map.keys().collect();
            keys.sort();
            let mut ordered = Map::new();
            for key in keys {
                ordered.insert(key.clone(), sorted(&map[key]));
            }
            Value::Object(ordered)
        }
        Value::Array(items) => Value::Array(items.iter().map(sorted).collect()),
        other => other.clone(),
    }
}

#[cfg(test)]
mod tests {
    use super::stable_stringify;
    use serde_json::json;

    #[test]
    fn keys_sort_at_every_level_with_no_whitespace() {
        let value = json!({"zeta": {"b": [1, 2.5, -3], "a": null}, "alpha": true, "mid": "x"});
        assert_eq!(stable_stringify(&value), r#"{"alpha":true,"mid":"x","zeta":{"a":null,"b":[1,2.5,-3]}}"#);
    }

    /// UTF-8 is kept, not escaped: this is not the Python form a drive
    /// journal hashes.
    #[test]
    fn text_keeps_its_utf8_and_escapes_quotes_and_controls() {
        let value = json!({"t": "Grüße \"q\\ 🎉\n\u{1}\u{7f}"});
        assert_eq!(stable_stringify(&value), "{\"t\":\"Grüße \\\"q\\\\ 🎉\\n\\u0001\u{7f}\"}");
    }
}
```

### The row and its id

<a name="chunk-admit"></a><sub>[`src/admit.rs`](../../crates/x0k-journal/src/admit.rs) · `#admit`</sub>

```rust {#admit file="src/admit.rs"}
//! A root execution's admission (`effect-identity` §1, `execution-journal`
//! §1): the `admit` row its journal opens with, and the id that row names it
//! by. Authored in `corpora/x0k/implementation/plan-vm/journal.md`,
//! "Admitting a root".

use std::fmt;

use serde::Deserialize;
use serde_json::{json, Value};

use crate::canonical_json::stable_stringify;
use crate::{CogId, JournalRow, TextRow};

/// The kind of every execution's first row.
pub const ADMIT: &str = "admit";

/// What runs a root's program: the driver program's id, and the protocol
/// version the vm_server hello answered. Not the server's build, which is
/// provenance ([`RootAdmit::with_build`]).
#[derive(Clone, Debug, PartialEq, Eq, Deserialize)]
pub struct Interpreter {
    pub driver: String,
    pub protocol: u64,
}

/// A root's admission: the five fields its id is the digest of, and the
/// `mclock`, vm_server `build` and launch `lease` recorded beside them.
#[derive(Clone, Debug, PartialEq)]
pub struct RootAdmit {
    program: String,
    interpreter: Interpreter,
    input: Value,
    authority: Value,
    nonce: String,
    mclock: Option<u64>,
    build: Option<String>,
    lease: Option<Value>,
}

/// An identity field, in the order two admissions are compared.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum AdmitField {
    Program,
    Interpreter,
    Input,
    Authority,
    Nonce,
}

impl AdmitField {
    /// How a refusal names a difference in this field.
    pub fn changed(self) -> &'static str {
        match self {
            AdmitField::Program => "changed pins",
            AdmitField::Interpreter => "changed interpreter",
            AdmitField::Input => "changed input",
            AdmitField::Authority => "changed authority",
            AdmitField::Nonce => "changed nonce",
        }
    }
}

/// Why an admission cannot be built or read back.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum AdmitError {
    /// A number in `field`, at the JSON pointer `at`, is not an integer.
    Float { field: AdmitField, at: String },
    /// A field is absent or not the shape an admission holds.
    Malformed(String),
    /// The row held under `held` hashes to `recomputed`: it is not the
    /// admission that id names.
    Forged { held: CogId, recomputed: CogId },
}

impl fmt::Display for AdmitError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            AdmitError::Float { field, at } =>
                write!(f, "admission {field:?} holds a non-integer number at {at:?}, which has no one spelling"),
            AdmitError::Malformed(reason) => write!(f, "malformed admission: {reason}"),
            AdmitError::Forged { held, recomputed } =>
                write!(f, "forged identity: the admission held as {held} hashes to {recomputed}"),
        }
    }
}

impl std::error::Error for AdmitError {}

/// The authority of a launch on the owner's own node `node`.
pub fn owner_authority(node: &str) -> Value {
    json!({"kind": "owner", "node": node})
}

/// The authority a test launches under.
pub fn test_authority() -> Value {
    json!({"kind": "test"})
}

/// An `admit` row's data as a store holds it: the fields, what is recorded
/// beside them, and `parent`, which only a child's admission names. Other
/// keys a store adds (the execution, its position) are not read.
#[derive(Deserialize)]
struct AdmitRow {
    program: String,
    interpreter: Interpreter,
    input: Value,
    authority: Value,
    nonce: String,
    mclock: Option<u64>,
    build: Option<String>,
    lease: Option<Value>,
    parent: Option<Value>,
}

impl RootAdmit {
    /// An admission, refusing a float anywhere in `input` or `authority`, an
    /// authority that names no kind, and an empty program or nonce.
    pub fn new(program: impl Into<String>, interpreter: Interpreter, input: Value, authority: Value,
        nonce: impl Into<String>) -> Result<Self, AdmitError> {
        let (program, nonce) = (program.into(), nonce.into());
        if program.is_empty() || nonce.is_empty() {
            return Err(AdmitError::Malformed("an admission names its program and its nonce".into()));
        }
        integral(AdmitField::Input, &input, "")?;
        integral(AdmitField::Authority, &authority, "")?;
        if !matches!(authority.get("kind"), Some(Value::String(_))) {
            return Err(AdmitError::Malformed("an authority is an object naming its kind".into()));
        }
        Ok(RootAdmit { program, interpreter, input, authority, nonce, mclock: None, build: None, lease: None })
    }

    /// The same admission with `mclock` recorded beside it.
    pub fn with_mclock(mut self, mclock: u64) -> Self {
        self.mclock = Some(mclock);
        self
    }

    /// The same admission with the vm_server `build` that answered the hello
    /// recorded beside it: provenance, never hashed, never compared.
    pub fn with_build(mut self, build: impl Into<String>) -> Self {
        self.build = Some(build.into());
        self
    }

    /// The same admission with the embedder's account of the launch's
    /// `lease` recorded beside it: never hashed, never compared.
    pub fn with_lease(mut self, lease: Value) -> Self {
        self.lease = Some(lease);
        self
    }

    pub fn program(&self) -> &str {
        &self.program
    }

    pub fn interpreter(&self) -> &Interpreter {
        &self.interpreter
    }

    pub fn input(&self) -> &Value {
        &self.input
    }

    pub fn authority(&self) -> &Value {
        &self.authority
    }

    /// The launcher's name, which is the slot this root holds.
    pub fn nonce(&self) -> &str {
        &self.nonce
    }

    pub fn mclock(&self) -> Option<u64> {
        self.mclock
    }

    pub fn build(&self) -> Option<&str> {
        self.build.as_deref()
    }

    /// The lease the admitting launch held, as its embedder recorded it.
    pub fn lease(&self) -> Option<&Value> {
        self.lease.as_ref()
    }

    /// The fields the id is the digest of.
    pub fn identity(&self) -> Value {
        json!({
            "program": self.program,
            "interpreter": {"driver": self.interpreter.driver, "protocol": self.interpreter.protocol},
            "input": self.input,
            "authority": self.authority,
            "nonce": self.nonce,
        })
    }

    /// The root's id: [`admit_root_id`].
    pub fn id(&self) -> CogId {
        admit_root_id(self)
    }

    /// The `admit` row's data: the identity, and `mclock`, `build` and
    /// `lease` when known.
    pub fn row(&self) -> Value {
        let mut row = self.identity();
        if let Value::Object(fields) = &mut row {
            if let Some(mclock) = self.mclock {
                fields.insert("mclock".into(), mclock.into());
            }
            if let Some(build) = &self.build {
                fields.insert("build".into(), build.as_str().into());
            }
            if let Some(lease) = &self.lease {
                fields.insert("lease".into(), lease.clone());
            }
        }
        row
    }

    /// The admission an `admit` row's data holds. Keys a store adds beside
    /// the fields (the execution, its position) are not read. A row naming a
    /// `parent` is a child's admission, not a root's.
    pub fn from_row(data: &Value) -> Result<Self, AdmitError> {
        let row: AdmitRow = serde_json::from_value(data.clone())
            .map_err(|error| AdmitError::Malformed(format!("an admit row: {error}")))?;
        if row.parent.is_some() {
            return Err(AdmitError::Malformed("the row admits a child, which names its parent".into()));
        }
        let mut admit = RootAdmit::new(row.program, row.interpreter, row.input, row.authority, row.nonce)?;
        admit.mclock = row.mclock;
        admit.build = row.build;
        admit.lease = row.lease;
        Ok(admit)
    }

    /// The admission held under `id`, refused as forged unless its fields
    /// hash to `id`.
    pub fn read_back(id: &CogId, data: &Value) -> Result<Self, AdmitError> {
        let admit = RootAdmit::from_row(data)?;
        let recomputed = admit.id();
        if &recomputed != id {
            return Err(AdmitError::Forged { held: id.clone(), recomputed });
        }
        Ok(admit)
    }

    /// The first identity field in which `other` differs, or `None` when
    /// both are one admission. `mclock`, `build` and `lease` are not
    /// compared.
    pub fn first_difference(&self, other: &RootAdmit) -> Option<AdmitField> {
        [
            (AdmitField::Program, self.program == other.program),
            (AdmitField::Interpreter, self.interpreter == other.interpreter),
            (AdmitField::Input, self.input == other.input),
            (AdmitField::Authority, self.authority == other.authority),
            (AdmitField::Nonce, self.nonce == other.nonce),
        ].into_iter().find_map(|(field, same)| (!same).then_some(field))
    }
}

/// A root's id: `blake3:` and the hex BLAKE3 of the canonical JSON of its
/// five identity fields, without `mclock`.
pub fn admit_root_id(admit: &RootAdmit) -> CogId {
    let bytes = stable_stringify(&admit.identity());
    CogId::new(format!("blake3:{}", blake3::hash(bytes.as_bytes()).to_hex()))
}

/// Refuse a number in `value` that is not an integer, naming where.
fn integral(field: AdmitField, value: &Value, at: &str) -> Result<(), AdmitError> {
    match value {
        Value::Number(number) if number.is_f64() => Err(AdmitError::Float { field, at: at.to_string() }),
        Value::Array(items) => items.iter().enumerate()
            .try_for_each(|(index, item)| integral(field, item, &format!("{at}/{index}"))),
        Value::Object(map) => map.iter()
            .try_for_each(|(key, item)| integral(field, item, &format!("{at}/{}", pointer_token(key)))),
        _ => Ok(()),
    }
}

/// `key` as one JSON-pointer token (RFC 6901).
fn pointer_token(key: &str) -> String {
    key.replace('~', "~0").replace('/', "~1")
}

/// A store row whose body is a JSON object: how an admitter writes an
/// `admit` row and reads one back through any [`crate::JournalStore`].
pub trait JsonRow: JournalRow + Sized {
    /// A row of `kind` holding `data`.
    fn json(kind: &str, data: Value) -> Self;
    /// The row's data, or `None` when its body is not JSON.
    fn data(&self) -> Option<Value>;
}

/// The plain-file row keeps its body verbatim, so the body is the canonical
/// JSON of the data.
impl JsonRow for TextRow {
    fn json(kind: &str, data: Value) -> Self {
        TextRow::new(kind, stable_stringify(&data))
    }

    fn data(&self) -> Option<Value> {
        serde_json::from_str(&self.body).ok().filter(Value::is_object)
    }
}
```

The vectors pin the bytes and the digest, so a change to either is a test
failure here, not a resume that quietly forks somewhere else. The two ids
were computed with `b3sum` over the canonical strings shown.

<a name="chunk-admit-tests"></a><sub>[`src/admit.rs`](../../crates/x0k-journal/src/admit.rs) · `#admit-tests`</sub>

```rust {#admit-tests file="src/admit.rs"}

#[cfg(test)]
mod tests {
    use super::*;

    fn alice(authority: Value) -> RootAdmit {
        RootAdmit::new("blake3:7a1c",
            Interpreter { driver: "blake3:d71e".into(), protocol: 1 },
            json!({"turns": 3, "task": "Grüße, \"Alice\"\n🎉", "steps": [-1, 0, u64::MAX]}),
            authority, "alice-drive").expect("an integral admission")
    }

    #[test]
    fn a_root_is_the_blake3_of_its_canonical_fields() {
        let admit = alice(test_authority());
        assert_eq!(stable_stringify(&admit.identity()), concat!(
            r#"{"authority":{"kind":"test"},"input":{"steps":[-1,0,18446744073709551615],"#,
            r#""task":"Grüße, \"Alice\"\n🎉","turns":3},"#,
            r#""interpreter":{"driver":"blake3:d71e","protocol":1},"#,
            r#""nonce":"alice-drive","program":"blake3:7a1c"}"#));
        assert_eq!(admit_root_id(&admit).as_str(),
            "blake3:55812312993f9f6b770389b060e12ccc1618ef9037a47465788a86b64c2838a4");
        assert_eq!(alice(owner_authority("node-a")).id().as_str(),
            "blake3:9f0d5a96d345c4cdaf44102482e9f0717c1023905c24d56c1029d292f2460755");
    }

    #[test]
    fn mclock_and_build_are_recorded_and_never_in_identity() {
        let admit = alice(test_authority());
        let stamped = admit.clone().with_mclock(1_700_000_000_000_000_000).with_build("0123456789abcdef");
        assert_eq!(stamped.id(), admit.id());
        assert_eq!(admit.first_difference(&stamped), None, "a rebuilt vm_server resumes its roots");
        assert_eq!(stamped.row()["mclock"], json!(1_700_000_000_000_000_000_u64));
        assert_eq!(stamped.row()["build"], json!("0123456789abcdef"));
        assert!(admit.row().get("mclock").is_none() && admit.row().get("build").is_none());
        assert!(stamped.row().get("execution").is_none(), "the id is not in its own preimage");
    }

    /// A launch admitted with no holder and one admitted by a holder are one
    /// root: the pinned vector holds either way.
    #[test]
    fn the_launch_lease_is_recorded_and_never_in_identity() {
        let admit = alice(test_authority());
        let unheld = admit.clone().with_lease(json!("none"));
        let held = admit.clone().with_lease(json!({"holder": "node-a", "lease": "l-1", "generation": 3}));
        for recorded in [&unheld, &held] {
            assert_eq!(recorded.id().as_str(),
                "blake3:55812312993f9f6b770389b060e12ccc1618ef9037a47465788a86b64c2838a4");
            assert_eq!(admit.first_difference(recorded), None, "a holder's successor resumes the root");
            assert_eq!(stable_stringify(&recorded.identity()), stable_stringify(&admit.identity()));
        }
        assert_eq!(unheld.row()["lease"], json!("none"));
        assert_eq!(held.row()["lease"]["holder"], json!("node-a"));
        assert!(admit.row().get("lease").is_none());
        let id = held.id();
        let mut stored = held.row();
        stored["execution"] = json!(id.as_str());
        let read = RootAdmit::read_back(&id, &stored).expect("the row reads back under its id");
        assert_eq!(read.lease(), held.lease());
    }

    #[test]
    fn a_float_anywhere_in_an_admission_is_refused_by_where() {
        let interpreter = Interpreter { driver: "d".into(), protocol: 1 };
        let refused = RootAdmit::new("p", interpreter.clone(), json!({"steps": [1, 2.5]}), test_authority(), "n");
        assert_eq!(refused, Err(AdmitError::Float { field: AdmitField::Input, at: "/steps/1".into() }));
        let refused = RootAdmit::new("p", interpreter.clone(), json!(0),
            json!({"kind": "owner", "a/b": 1.0}), "n");
        assert_eq!(refused, Err(AdmitError::Float { field: AdmitField::Authority, at: "/a~1b".into() }));
        assert!(matches!(RootAdmit::new("p", interpreter, json!(0), json!({"node": "x"}), "n"),
            Err(AdmitError::Malformed(_))), "an authority names its kind");
    }

    #[test]
    fn a_row_reads_back_only_under_the_id_it_hashes_to() {
        let admit = alice(test_authority()).with_mclock(9).with_build("b");
        let id = admit.id();
        let mut stored = admit.row();
        stored["execution"] = json!(id.as_str());
        stored["position"] = json!(0);
        assert_eq!(RootAdmit::read_back(&id, &stored), Ok(admit.clone()));
        stored["input"]["turns"] = json!(4);
        assert!(matches!(RootAdmit::read_back(&id, &stored), Err(AdmitError::Forged { .. })));
        let mut child = admit.row();
        child["parent"] = json!(id.as_str());
        assert!(matches!(RootAdmit::from_row(&child), Err(AdmitError::Malformed(_))));
    }

    #[test]
    fn two_admissions_differ_first_in_the_field_named() {
        let admit = alice(test_authority());
        let rebuilt = RootAdmit::new("blake3:other", admit.interpreter().clone(), json!(1), test_authority(),
            "alice-drive").expect("integral");
        assert_eq!(admit.first_difference(&rebuilt), Some(AdmitField::Program));
        assert_eq!(AdmitField::Program.changed(), "changed pins");
        assert_eq!(admit.first_difference(&admit.clone().with_mclock(3)), None);
    }

    #[test]
    fn a_plain_file_row_carries_its_data_as_canonical_json() {
        let row = TextRow::json(ADMIT, alice(test_authority()).row());
        assert_eq!(row.kind(), ADMIT);
        assert_eq!(row.body, stable_stringify(&alice(test_authority()).row()));
        assert_eq!(row.data(), Some(alice(test_authority()).row()));
        assert_eq!(TextRow::new(ADMIT, "not json").data(), None);
    }
}
```

The module is the crate's, beside the canonical encoder it hashes with.

<a name="chunk-admit-mod"></a><sub>[`src/lib.rs`](../../crates/x0k-journal/src/lib.rs) · `#admit-mod`</sub>

```rust {#admit-mod file="src/lib.rs"}

pub mod admit;
pub mod canonical_json;
```

## The plain-file default

The default store is what `x0k-plan` uses outside x0k, so it must keep
the whole contract with nothing but `std`. It is **one append-only file
for every execution in the store**, not a file per execution, and that
choice carries most of the contract by itself:

- one flush covers every execution's rows written so far, so a batch
  spans executions without coordinating several files;
- what a commit covers is a prefix of the file, and a row can name only
  rows appended before it, so a committed prefix holds every row its rows
  name: the watermark is after-closed with nothing to check. With a file
  per execution, a flush order across files would have to be kept for the
  same guarantee;
- positions stay each execution's own: the store counts each execution's
  rows, and a row's place in the file is only its cursor, `seq`.

One thread commits. An append writes its record straight to the file (so a
killed process loses nothing it appended: the operating system holds it)
and returns. A wait asks for a commit when none in flight covers its row;
the committer flushes whatever has accumulated, publishes the new
watermark, and if another wait asked meanwhile, commits again at once.
There is no timer anywhere: a store nobody waits on is never flushed by
this one, and the operating system's own writeback is the only bound on
what a machine crash takes.

<a name="chunk-file-mod"></a><sub>[`src/lib.rs`](../../crates/x0k-journal/src/lib.rs) · `#file-mod`</sub>

```rust {#file-mod file="src/lib.rs"}

mod file;
mod memory;
mod sha256;

pub use file::{ByteRow, CompactionStats, FileJournal, FileRow, JournalHold, TextRow};
pub use memory::MemoryJournal;
```

### A record

Each row is one record: a header of text fields, then the body's bytes,
counted, then a newline.

```text
<position> \t <execution> \t <kind> \t <prev> \t <hash> \t <length> \t <body: length bytes> \n
```

The body is kept as its bytes, never escaped or re-spelled: a row of
canonical CBOR is written as those bytes, and a row of JSON text as that
text. The header says how long the body is, so a body may hold any byte,
a newline or a zero included, and a newline ends a record only where the
header says it does. The header's text fields are escaped so none holds
a tab or a line break. A journal of JSON rows therefore still reads as
one line per row.

Each execution's rows form their own hash chain (the decision calls the
journal "one hash-chained record" per execution): `prev` is the hash of
the execution's previous row, `genesis` for its first, and `hash` is
SHA-256 over the header's other fields as written, `prev` first, and then
the body's bytes. A chain per execution, not per file, is what lets one
execution's journal be mirrored or handed on alone with links that
verify.

The store keeps a kind and bytes; a row is how a runtime reads them.
[`FileRow`] is that reading, and the store is generic in it, so one file
format serves both rows. [`TextRow`] reads the bytes as UTF-8 and refuses
bytes that are not; [`ByteRow`] takes them as they are.

An earlier version of this store wrote rows as escaped text lines with no
length, and the machine kept its CBOR in them as hex. That format is
refused by name ([`Error::Format`]), not read. Nothing worth keeping was
written in it: the plain-file store's journals are tests' and scratch
runs', and the journals that hold the operator's data are
`x0k-cell-journal`'s, whose format this does not touch. Its line is
recognised by its shape, five tabs and then a newline, which no record
can have: a record's header holds six tabs before anything that may hold
a newline.

<a name="chunk-file-head"></a><sub>[`src/file.rs`](../../crates/x0k-journal/src/file.rs) · `#file-head`</sub>

```rust {#file-head file="src/file.rs"}
//! The plain-file journal, the interface's default implementation
//! (`corpora/x0k/implementation/plan-vm/journal.md`, "The plain-file
//! default"): one append-only file for every execution in the store, one
//! committer thread, a durable watermark per execution. A row's body is
//! kept as its bytes, counted in its record's header.

use std::collections::BTreeMap;
use std::fmt;
use std::fs::{self, File, OpenOptions, TryLockError};
use std::io::{Read, Seek, SeekFrom, Write};
use std::marker::PhantomData;
use std::path::{Path, PathBuf};
use std::sync::{mpsc, Arc, Condvar, Mutex, MutexGuard, PoisonError};
use std::thread::JoinHandle;
use std::time::Duration;

use crate::sha256::sha256_hex;
use crate::{
    Admission, Appended, BodyRow, Durability, Error, CogId, FormatFault, Head, JournalRow, JournalStore, Recorded, Result,
};

/// A row the plain-file store can hold: its kind, and its body as the
/// bytes the store keeps.
pub trait FileRow: JournalRow + Sized {
    /// The body's bytes, as the store writes them.
    fn bytes(&self) -> &[u8];

    /// The row of `kind` whose body is `bytes`, or why these bytes are not
    /// such a row's body.
    fn from_bytes(kind: String, bytes: Vec<u8>) -> std::result::Result<Self, FormatFault>;
}

/// A row whose body is text: a runtime that writes JSON records in it.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct TextRow {
    pub kind: String,
    pub body: String,
}

impl TextRow {
    pub fn new(kind: impl Into<String>, body: impl Into<String>) -> Self {
        TextRow { kind: kind.into(), body: body.into() }
    }
}

impl JournalRow for TextRow {
    fn kind(&self) -> &str {
        &self.kind
    }
}

impl BodyRow for TextRow {
    type Body = String;

    fn from_body(kind: String, body: String) -> Self {
        TextRow { kind, body }
    }

    fn body(&self) -> &String {
        &self.body
    }
}

impl FileRow for TextRow {
    fn bytes(&self) -> &[u8] {
        self.body.as_bytes()
    }

    fn from_bytes(kind: String, bytes: Vec<u8>) -> std::result::Result<Self, FormatFault> {
        String::from_utf8(bytes).map(|body| TextRow { kind, body }).map_err(FormatFault::NotText)
    }
}

/// A row whose body is any bytes: the machine's canonical CBOR records in
/// it as itself.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct ByteRow {
    pub kind: String,
    pub body: Vec<u8>,
}

impl ByteRow {
    pub fn new(kind: impl Into<String>, body: impl Into<Vec<u8>>) -> Self {
        ByteRow { kind: kind.into(), body: body.into() }
    }
}

impl JournalRow for ByteRow {
    fn kind(&self) -> &str {
        &self.kind
    }
}

impl BodyRow for ByteRow {
    type Body = Vec<u8>;

    fn from_body(kind: String, body: Vec<u8>) -> Self {
        ByteRow { kind, body }
    }

    fn body(&self) -> &Vec<u8> {
        &self.body
    }
}

impl FileRow for ByteRow {
    fn bytes(&self) -> &[u8] {
        &self.body
    }

    fn from_bytes(kind: String, bytes: Vec<u8>) -> std::result::Result<Self, FormatFault> {
        Ok(ByteRow { kind, body: bytes })
    }
}

/// The `prev` of an execution's first row.
pub(crate) const GENESIS: &str = "genesis";
const ANCHOR_TAG: &str = "anchor";

/// The tabs a record's header holds before its body.
const HEADER_TABS: usize = 6;

/// One row as the file holds it: its kind and its body's bytes.
#[derive(Clone, Debug)]
struct Line {
    cog_id: CogId,
    position: u64,
    kind: String,
    body: Vec<u8>,
    prev: String,
    hash: String,
}

pub(crate) fn escape(text: &str) -> String {
    let mut escaped = String::with_capacity(text.len());
    for c in text.chars() {
        match c {
            '\\' => escaped.push_str("\\\\"),
            '\t' => escaped.push_str("\\t"),
            '\n' => escaped.push_str("\\n"),
            '\r' => escaped.push_str("\\r"),
            c => escaped.push(c),
        }
    }
    escaped
}

fn unescape(text: &str) -> Option<String> {
    let mut plain = String::with_capacity(text.len());
    let mut chars = text.chars();
    while let Some(c) = chars.next() {
        plain.push(match c {
            '\\' => match chars.next()? {
                '\\' => '\\',
                't' => '\t',
                'n' => '\n',
                'r' => '\r',
                _ => return None,
            },
            c => c,
        });
    }
    Some(plain)
}

/// A record's link digest as the 32 bytes its hex spells: what a writer
/// keeps of each row to know the record it reads back is the one it wrote.
fn digest_bytes(hex: &str) -> Option<[u8; 32]> {
    let mut digest = [0; 32];
    if hex.len() != 64 {
        return None;
    }
    for (at, pair) in hex.as_bytes().chunks(2).enumerate() {
        digest[at] = u8::from_str_radix(std::str::from_utf8(pair).ok()?, 16).ok()?;
    }
    Some(digest)
}

/// The link digest over a record's header fields as written, `prev` first,
/// and then its body's bytes.
pub(crate) fn link(prev: &str, position: u64, cog_id: &str, kind: &str, body: &[u8]) -> String {
    let mut linked = format!("{prev}\t{position}\t{cog_id}\t{kind}\t{}\t", body.len()).into_bytes();
    linked.extend_from_slice(body);
    sha256_hex(&linked)
}

/// Why one record does not parse; the fold reports it as the damage at
/// that row.
#[derive(Debug)]
enum LineFault {
    /// A header field is not text.
    NotText,
    /// The position or the length field is not a number.
    Number(String),
    /// The byte the header says ends the record is not a newline.
    Unended,
    /// The digest does not match the record.
    Digest,
    /// A text field holds an escape the format does not define.
    Escape(String),
    /// A line of the earlier text format: five tabs, then a newline.
    TextLine,
    /// A line with this many tabs, then a newline: no record.
    Tabs(usize),
}

impl fmt::Display for LineFault {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            LineFault::NotText => f.write_str("a record's header is not text"),
            LineFault::Number(field) => write!(f, "{field:?} is not a number"),
            LineFault::Unended => f.write_str("the record does not end where its length says"),
            LineFault::Digest => f.write_str("the record's digest does not match its fields and body"),
            LineFault::Escape(text) => write!(f, "{text:?} holds an unknown escape"),
            LineFault::TextLine => fmt::Display::fmt(&FormatFault::TextLines, f),
            LineFault::Tabs(count) => write!(f, "a line has {count} of a record's {HEADER_TABS} header tabs"),
        }
    }
}

/// What the bytes at one offset are.
enum Parsed {
    /// A whole record, and the offset just past it.
    Record(Line, usize),
    /// A compaction anchor advancing an execution's chain past pruned rows.
    Anchor { cog_id: CogId, next_position: u64, head: String, next: usize },
    /// An incomplete record running to the end of the data: a torn tail.
    Torn,
    Damaged(LineFault),
}

fn render_anchor(cog_id: &CogId, next_position: u64, head: &str) -> Vec<u8> {
    format!("{ANCHOR_TAG}\t{}\t{next_position}\t{head}\n", escape(cog_id.as_str())).into_bytes()
}

impl Line {
    /// The row `cog_id` appends at `position` after the link `prev`.
    fn sealed<R: FileRow>(cog_id: CogId, position: u64, row: &R, prev: String) -> Line {
        let hash = link(&prev, position, &escape(cog_id.as_str()), &escape(row.kind()), row.bytes());
        Line { cog_id, position, kind: row.kind().to_string(), body: row.bytes().to_vec(), prev, hash }
    }

    fn render(&self) -> Vec<u8> {
        let mut record = format!("{}\t{}\t{}\t{}\t{}\t{}\t", self.position, escape(self.cog_id.as_str()),
            escape(&self.kind), self.prev, self.hash, self.body.len()).into_bytes();
        record.extend_from_slice(&self.body);
        record.push(b'\n');
        record
    }

    /// The record at `at`, its digest checked. `end` is where the data
    /// ends, trailing zeros excluded: a record that does not end before it
    /// is torn.
    fn parse(bytes: &[u8], at: usize, end: usize) -> Parsed {
        if bytes[at..end].starts_with(b"anchor\t") {
            let Some(nl_rel) = bytes[at..end].iter().position(|b| *b == b'\n') else {
                return Parsed::Torn;
            };
            let nl = at + nl_rel;
            let Ok(line) = std::str::from_utf8(&bytes[at..nl]) else {
                return Parsed::Damaged(LineFault::NotText);
            };
            let parts: Vec<&str> = line.split('\t').collect();
            if parts.len() != 4 || parts[0] != ANCHOR_TAG {
                return Parsed::Damaged(LineFault::Tabs(parts.len().saturating_sub(1)));
            }
            let Some(cog_id) = unescape(parts[1]) else {
                return Parsed::Damaged(LineFault::Escape(parts[1].to_string()));
            };
            let Ok(next_position) = parts[2].parse::<u64>() else {
                return Parsed::Damaged(LineFault::Number(parts[2].to_string()));
            };
            let head = parts[3].to_string();
            if head != GENESIS && digest_bytes(&head).is_none() {
                return Parsed::Damaged(LineFault::Digest);
            }
            return Parsed::Anchor { cog_id: CogId::new(cog_id), next_position, head, next: nl + 1 };
        }
        let mut tabs = Vec::with_capacity(HEADER_TABS);
        let mut scan = at;
        while tabs.len() < HEADER_TABS {
            match bytes[scan..end].iter().position(|byte| *byte == b'\t' || *byte == b'\n') {
                None => return Parsed::Torn,
                Some(found) if bytes[scan + found] == b'\n' => return Parsed::Damaged(match tabs.len() {
                    seen if seen == HEADER_TABS - 1 => LineFault::TextLine,
                    seen => LineFault::Tabs(seen),
                }),
                Some(found) => {
                    tabs.push(scan + found);
                    scan += found + 1;
                }
            }
        }
        let field = |n: usize| {
            let from = if n == 0 { at } else { tabs[n - 1] + 1 };
            std::str::from_utf8(&bytes[from..tabs[n]]).map_err(|_| LineFault::NotText)
        };
        let fields = (0..HEADER_TABS).map(field).collect::<std::result::Result<Vec<&str>, LineFault>>();
        let [position, cog_id, kind, prev, hash, length] = match fields {
            Ok(fields) => [fields[0], fields[1], fields[2], fields[3], fields[4], fields[5]],
            Err(fault) => return Parsed::Damaged(fault),
        };
        let number = |text: &str| text.parse::<u64>().map_err(|_| LineFault::Number(text.to_string()));
        let (position, length) = match (number(position), number(length)) {
            (Ok(position), Ok(length)) => (position, length),
            (Err(fault), _) | (_, Err(fault)) => return Parsed::Damaged(fault),
        };
        let body_at = tabs[HEADER_TABS - 1] + 1;
        let Some(ends) = usize::try_from(length).ok().and_then(|length| body_at.checked_add(length)) else {
            return Parsed::Torn;
        };
        if ends >= end {
            return Parsed::Torn;
        }
        if bytes[ends] != b'\n' {
            return Parsed::Damaged(LineFault::Unended);
        }
        let body = &bytes[body_at..ends];
        if link(prev, position, cog_id, kind, body) != hash {
            return Parsed::Damaged(LineFault::Digest);
        }
        let field = |text: &str| unescape(text).ok_or_else(|| LineFault::Escape(text.to_string()));
        match (field(cog_id), field(kind)) {
            (Ok(cog_id), Ok(kind)) => Parsed::Record(Line {
                cog_id: CogId::new(cog_id),
                position,
                kind,
                body: body.to_vec(),
                prev: prev.to_string(),
                hash: hash.to_string(),
            }, ends + 1),
            (Err(fault), _) | (_, Err(fault)) => Parsed::Damaged(fault),
        }
    }

    /// The row as a runtime reads it, at store cursor `seq`.
    fn recorded<R: FileRow>(self, seq: u64) -> Result<Recorded<R>> {
        let row = R::from_bytes(self.kind, self.body).map_err(|fault| Error::Format { at: seq, fault })?;
        Ok(Recorded { execution: self.cog_id, position: self.position, seq, row })
    }
}
```

### Folding the file, and the torn tail

Reading the file folds its complete records into each execution's chain.
Only an incomplete final record is a crash boundary (`execution-journal`
§8): a power loss can leave the last write partly on the disk, or leave
the file longer than what was written, padded with zeros. So the fold
first finds where the data ends, trailing zeros ignored, and reads
records up to there. A record whose header or counted body runs past
that end is the torn tail, and the fold stops before it. A record ends
with a newline, which is not zero, so trailing zeros never cut into a
whole record. Everything before the tail must verify: a record whose
digest does not match, one that does not end where its length says, or a
row that does not follow its execution's chain, refuses the whole journal
by its cursor. A complete final record that fails is damage too, not a
crash boundary, which is the same rule `x0k-cell-journal` keeps
(Servitor's pipelined-journal unit 1). A line of the earlier text format
as the journal's first refuses it as [`Error::Format`].

The fold keeps, of each record, only the offset where it begins: records
lie end to end, so each ends where the next begins, and the last where
the complete records end. It hands each record to its caller as it
verifies it, and the caller keeps what it needs of it: a reader of every
row makes each one's row, a reader of some kinds makes only those, and
the writer keeps nothing of it.

<a name="chunk-file-fold"></a><sub>[`src/file.rs`](../../crates/x0k-journal/src/file.rs) · `#file-fold`</sub>

```rust {#file-fold file="src/file.rs"}

/// Where an execution's chain stands: contiguous runs of `(start_pos, seqs)`
/// keep uncompacted journals to one dense `Vec<u64>` (8 bytes/row) while
/// supporting sparse post-compaction ranges with zero extra per-row overhead.
#[derive(Clone, Debug, PartialEq, Eq)]
struct Chain {
    runs: Vec<(u64, Vec<u64>)>,
    next: u64,
    head: String,
}

impl Default for Chain {
    fn default() -> Self {
        Chain { runs: Vec::new(), next: 0, head: GENESIS.to_string() }
    }
}

impl Chain {
    fn push(&mut self, position: u64, seq: u64) {
        if let Some((start, seqs)) = self.runs.last_mut() {
            if *start + seqs.len() as u64 == position {
                seqs.push(seq);
                return;
            }
        }
        self.runs.push((position, vec![seq]));
    }

    fn retained_len(&self) -> usize {
        self.runs.iter().map(|(_, seqs)| seqs.len()).sum()
    }

    fn get(&self, position: u64) -> Option<u64> {
        for (start, seqs) in &self.runs {
            if position >= *start && position < *start + seqs.len() as u64 {
                return seqs.get((position - *start) as usize).copied();
            }
        }
        None
    }

    fn last_committed(&self, committed: u64) -> Option<u64> {
        for (start, seqs) in self.runs.iter().rev() {
            let count = seqs.partition_point(|seq| *seq < committed);
            if count > 0 {
                return Some(*start + (count as u64 - 1));
            }
        }
        None
    }

    fn range(&self, from: u64, upto: u64) -> Vec<(u64, u64)> {
        let mut out = Vec::new();
        if from > upto {
            return out;
        }
        for (start, seqs) in &self.runs {
            let run_end = *start + seqs.len() as u64;
            if run_end <= from {
                continue;
            }
            if *start > upto {
                break;
            }
            let lo = from.saturating_sub(*start) as usize;
            let hi = (upto.min(run_end - 1) - *start) as usize;
            for idx in lo..=hi {
                out.push((*start + idx as u64, seqs[idx]));
            }
        }
        out
    }

    fn cursor_range(&self, from: u64, upto: u64) -> Vec<(u64, u64)> {
        let mut out = Vec::new();
        if from > upto {
            return out;
        }
        for (start, seqs) in &self.runs {
            let first = seqs.partition_point(|seq| *seq < from);
            for (offset, &seq) in seqs[first..].iter().enumerate() {
                if seq > upto {
                    return out;
                }
                out.push((*start + (first + offset) as u64, seq));
            }
        }
        out
    }
}

/// Where a journal's complete records begin, each execution's chain
/// verified, and the length of the file they fill: what lies past it is a
/// torn tail.
#[derive(Default)]
struct Folded {
    /// The offset each record begins at, by store cursor.
    starts: Vec<u64>,
    /// Exact end offset only for records immediately followed by a compaction anchor.
    anchor_stops: BTreeMap<u64, u64>,
    /// Each record's link digest, by store cursor.
    digests: Vec<[u8; 32]>,
    cog_ids: BTreeMap<CogId, Chain>,
    complete: usize,
}

/// Fold `bytes`, handing `keep` each complete record, verified, with its
/// store cursor.
fn fold(bytes: &[u8], mut keep: impl FnMut(u64, Line)) -> Result<Folded> {
    let end = bytes.iter().rposition(|byte| *byte != 0).map_or(0, |at| at + 1);
    let mut folded = Folded::default();
    let mut last_record_end: Option<(u64, u64)> = None;
    while folded.complete < end {
        let at = folded.starts.len() as u64;
        let start = folded.complete as u64;
        let (line, rec_end) = match Line::parse(bytes, folded.complete, end) {
            Parsed::Record(line, next) => {
                folded.complete = next;
                (line, next as u64)
            }
            Parsed::Anchor { cog_id, next_position, head, next } => {
                if let Some((prev_seq, prev_end)) = last_record_end.take() {
                    folded.anchor_stops.insert(prev_seq, prev_end);
                }
                let chain = folded.cog_ids.entry(cog_id.clone()).or_default();
                if next_position < chain.next {
                    return Err(Error::Corrupt {
                        at,
                        reason: format!("compaction anchor for {cog_id} rewinds position {next_position} behind {}", chain.next),
                    });
                }
                chain.next = next_position;
                chain.head = head;
                folded.complete = next;
                continue;
            }
            Parsed::Torn => break,
            Parsed::Damaged(LineFault::TextLine) if at == 0 => return Err(Error::Format { at, fault: FormatFault::TextLines }),
            Parsed::Damaged(fault) => return Err(Error::Corrupt { at, reason: fault.to_string() }),
        };
        let chain = folded.cog_ids.entry(line.cog_id.clone()).or_default();
        if line.position != chain.next || line.prev != chain.head {
            return Err(Error::Corrupt { at, reason: format!("execution {}'s row at position {} does not follow \
                its chain, which stands at position {}", line.cog_id, line.position, chain.next) });
        }
        let digest = digest_bytes(&line.hash).ok_or_else(|| Error::Corrupt { at, reason: "a link digest is not 32 bytes of hex".into() })?;
        chain.push(line.position, at);
        chain.next = line.position + 1;
        chain.head = line.hash.clone();
        folded.starts.push(start);
        folded.digests.push(digest);
        last_record_end = Some((at, rec_end));
        keep(at, line);
    }
    Ok(folded)
}

/// The file's bytes, or none when there is no file.
fn read_bytes(path: &Path) -> Result<Vec<u8>> {
    match fs::read(path) {
        Ok(bytes) => Ok(bytes),
        Err(error) if error.kind() == std::io::ErrorKind::NotFound => Ok(Vec::new()),
        Err(error) => Err(error.into()),
    }
}
```

### The store

The writer holds an exclusive lock on a sidecar file, `<journal>.lock`,
for as long as it is open: two writers are a fork, so a second open
refuses rather than waits (`execution-journal` §2). The lock is on the
sidecar, not the journal, because a lock on Windows is mandatory, and a
reader of the journal must never be refused by its writer.

Closing the store unlocks the sidecar explicitly instead of leaving that
to the file's close. The lock belongs to the open file, not to one handle
on it. A process that starts a child forks first and runs the child's
program after, and in between the child holds a copy of every handle the
process had open, this lock's included. A close alone would leave the
journal locked for as long as any thread's child sits in that gap, and a
writer reopening it at once would be refused as a second writer. Under
load the gap is long (the central gate saw it at 9b30b218). Unlocking
releases the lock for every copy at once.

The store is generic in its row, and a text row is its default, so
`FileJournal` names the store a JSON runtime records in, as it always
did, and `FileJournal<ByteRow>` the one the machine records in. The
file under them is the same format.

An open writer holds each execution's chain and, of each row, only the
offset its record begins at and its link digest, for the life of the process. A row a reader
asks for is read back from the file at its offset, its record parsed and
its digest checked again, so the writer's memory grows by a cursor and a digest
a row however long the journal and its rows are. The file is read through
the writer's own handle under the store's lock: the handle appends, so a
read that moves its offset never moves where the next record is written.
A record read back that is not the row the chain names at that cursor
means the file changed under its writer, and the read refuses it: a record
whose execution or position differs, one that no longer parses, a file that
ends before it does, and one rewritten with a digest of its own, which no
longer carries the digest the writer kept for it.

<a name="chunk-file-store"></a><sub>[`src/file.rs`](../../crates/x0k-journal/src/file.rs) · `#file-store`</sub>

```rust {#file-store file="src/file.rs"}

/// The plain-file journal: one append-only file for every execution in the
/// store, one committer thread and a durable watermark per execution, its
/// rows read as `R`. Clones share the store; the last one dropped stops the
/// committer without committing, as a killed process would.
pub struct FileJournal<R = TextRow> {
    inner: Arc<Inner>,
    rows: PhantomData<fn() -> R>,
}

impl<R> Clone for FileJournal<R> {
    fn clone(&self) -> Self {
        FileJournal { inner: Arc::clone(&self.inner), rows: PhantomData }
    }
}

struct Inner {
    /// The journal's path: what views kept beside it are named after.
    path: PathBuf,
    shared: Arc<Shared>,
    committer: Option<JoinHandle<()>>,
    /// The writer's exclusive lock on `<journal>.lock`, held while open
    /// and released explicitly at close.
    lock: File,
}

struct Shared {
    state: Mutex<State>,
    /// Signalled when a commit is asked for, when one ends, and at close.
    changed: Condvar,
}

struct State {
    /// The journal, open to append and to read. It appends (`O_APPEND`), so
    /// a read that seeks it never moves where the next record is written;
    /// no reader relies on its offset, and each seeks before it reads.
    file: Arc<File>,
    /// The offset each row's record begins at, by store cursor.
    starts: Vec<u64>,
    /// Exact end offset only for records followed by a compaction anchor.
    anchor_stops: BTreeMap<u64, u64>,
    /// Each row's link digest, by store cursor: the record read back at a
    /// cursor is the chain's row only when it carries this one.
    digests: Vec<[u8; 32]>,
    cog_ids: BTreeMap<CogId, Chain>,
    /// The file's length as written.
    bytes: u64,
    /// The rows the last commit covers: every row with a smaller cursor.
    committed: u64,
    /// The file length the last commit covers.
    committed_bytes: u64,
    /// The rows the commit in flight covers, while one is.
    in_flight: Option<u64>,
    requested: bool,
    closing: bool,
    commits: u64,
    failed: Option<String>,
}

impl Shared {
    fn lock(&self) -> MutexGuard<'_, State> {
        self.state.lock().unwrap_or_else(PoisonError::into_inner)
    }

    fn wait<'a>(&self, state: MutexGuard<'a, State>) -> MutexGuard<'a, State> {
        self.changed.wait(state).unwrap_or_else(PoisonError::into_inner)
    }
}

impl Drop for Inner {
    fn drop(&mut self) {
        self.shared.lock().closing = true;
        self.shared.changed.notify_all();
        if let Some(committer) = self.committer.take() {
            let _ = committer.join();
        }
        // A forked child may still hold a copy of this handle; closing ours
        // alone would leave the lock held by that copy.
        let _ = self.lock.unlock();
    }
}

fn lock_path(path: &Path) -> PathBuf {
    let mut name = path.file_name().map(|name| name.to_os_string()).unwrap_or_default();
    name.push(".lock");
    path.with_file_name(name)
}

/// Make a new file's directory entry durable, so a commit covers its name too.
fn sync_directory(dir: &Path) -> Result<()> {
    #[cfg(unix)]
    File::open(dir)?.sync_all()?;
    #[cfg(not(unix))]
    let _ = dir;
    Ok(())
}
```

Opening is where the crash rules act. The writer drops a torn tail, under
its lock, before its first append, and then commits once before it
reports any watermark: rows a crashed process left in the operating
system's cache are on no disk until a commit covers them. `open` and
`read_existing` name the text store; `open_as` and `read_existing_as` name
a store of any row. `read_existing_kinds_as` reads only the rows of the
kinds it is given, each at the cursor it holds in the whole store; a row
of another kind is passed over before its body is decoded, so a reader
that needs a few kinds of a long journal holds only those. It refuses
what `read_existing_as` refuses: the chain is verified over every record.
`let_go_within` waits on the lock itself until a
stopped writer lets it go, so whoever opens next waits on that event and
not on a count of retries. `try_hold` takes the lock a writer takes,
without waiting and without opening the journal: a reader that must not
read under a live writer, or let one open while it reads, holds it for as
long as it reads, and is told at once when a writer holds it now.

<a name="chunk-file-open"></a><sub>[`src/file.rs`](../../crates/x0k-journal/src/file.rs) · `#file-open`</sub>

```rust {#file-open file="src/file.rs"}

impl FileJournal {
    /// Open the journal at `path` as its one writer, its rows read as text.
    pub fn open(path: impl AsRef<Path>) -> Result<FileJournal> {
        Self::open_as(path)
    }

    /// Read the journal at `path` without writing it, its rows as text.
    pub fn read_existing(path: impl AsRef<Path>) -> Result<Vec<Recorded<TextRow>>> {
        Self::read_existing_as(path)
    }
}

impl<R: FileRow> FileJournal<R> {
    /// Open the journal at `path` as its one writer, creating it and its
    /// directory as needed. Drops a torn final record, refuses damage
    /// before it, and commits once before reporting any watermark.
    pub fn open_as(path: impl AsRef<Path>) -> Result<FileJournal<R>> {
        let path = path.as_ref();
        let dir = match path.parent() {
            Some(dir) if !dir.as_os_str().is_empty() => dir.to_path_buf(),
            _ => PathBuf::from("."),
        };
        fs::create_dir_all(&dir)?;
        let lock = OpenOptions::new().create(true).truncate(false).write(true).open(lock_path(path))?;
        match lock.try_lock() {
            Ok(()) => {}
            Err(TryLockError::WouldBlock) =>
                return Err(Error::Refused(format!("another writer holds {}", path.display()))),
            Err(TryLockError::Error(error)) => return Err(error.into()),
        }
        let created = !path.exists();
        let mut file = OpenOptions::new().create(true).read(true).append(true).open(path)?;
        let mut bytes = Vec::new();
        file.read_to_end(&mut bytes)?;
        let folded = fold(&bytes, |_, _| {})?;
        let complete = folded.complete;
        let torn = complete < bytes.len();
        drop(bytes);
        if torn {
            file.set_len(complete as u64)?;
        }
        file.sync_all()?;
        if created {
            sync_directory(&dir)?;
        }
        let file = Arc::new(file);
        let rows = folded.starts.len() as u64;
        let shared = Arc::new(Shared {
            state: Mutex::new(State {
                file,
                starts: folded.starts,
                anchor_stops: folded.anchor_stops,
                digests: folded.digests,
                cog_ids: folded.cog_ids,
                bytes: complete as u64,
                committed: rows,
                committed_bytes: complete as u64,
                in_flight: None,
                requested: false,
                closing: false,
                commits: 1,
                failed: None,
            }),
            changed: Condvar::new(),
        });
        let committing = Arc::clone(&shared);
        let committer = std::thread::Builder::new().name("x0k-journal-commit".into())
            .spawn(move || commit_loop(&committing))?;
        let inner = Inner { path: path.to_path_buf(), shared, committer: Some(committer), lock };
        Ok(FileJournal { inner: Arc::new(inner), rows: PhantomData })
    }

    /// Read the journal at `path` without writing it, as any reader may
    /// while a writer appends: a torn final record ends the chain here in
    /// memory only, and damage before it refuses.
    pub fn read_existing_as(path: impl AsRef<Path>) -> Result<Vec<Recorded<R>>> {
        let mut rows = Vec::new();
        fold(&read_bytes(path.as_ref())?, |seq, line| rows.push(line.recorded(seq)))?;
        rows.into_iter().collect()
    }

    /// The rows of the journal at `path` whose kind is one of `kinds`, each
    /// at its own store cursor, read as [`FileJournal::read_existing_as`]
    /// reads them. A row of another kind is passed over before its row is
    /// made, so its body is never decoded and none of it is kept.
    pub fn read_existing_kinds_as(path: impl AsRef<Path>, kinds: &[&str]) -> Result<Vec<Recorded<R>>> {
        let mut rows = Vec::new();
        fold(&read_bytes(path.as_ref())?, |seq, line| {
            if kinds.contains(&line.kind.as_str()) {
                rows.push(line.recorded(seq));
            }
        })?;
        rows.into_iter().collect()
    }

    /// Wait at most `bound` until no writer holds the journal at `path`:
    /// `Ok(true)` once the writer that held it lets it go, or when none
    /// does; `Ok(false)` when `bound` passes first. The wait is on the lock
    /// itself: a thread blocks on it and lets it go at once. When `bound`
    /// passes first that thread stays blocked, and takes and lets go of the
    /// lock the moment the writer does.
    pub fn let_go_within(path: impl AsRef<Path>, bound: Duration) -> Result<bool> {
        let lock = match OpenOptions::new().write(true).open(lock_path(path.as_ref())) {
            Ok(lock) => lock,
            Err(error) if error.kind() == std::io::ErrorKind::NotFound => return Ok(true),
            Err(error) => return Err(error.into()),
        };
        let (taken, waited) = mpsc::channel();
        std::thread::Builder::new().name("x0k-journal-let-go".into())
            .spawn(move || { let _ = taken.send(lock.lock().and_then(|()| lock.unlock())); })?;
        match waited.recv_timeout(bound) {
            Ok(let_go) => Ok(let_go.map(|()| true)?),
            Err(mpsc::RecvTimeoutError::Timeout) => Ok(false),
            Err(mpsc::RecvTimeoutError::Disconnected) =>
                Err(std::io::Error::other("the thread waiting on the journal's lock stopped").into()),
        }
    }

    /// Hold the journal at `path` as its writer would, without opening it or
    /// waiting: `Ok(Some(hold))`, no writer opening it while `hold` lives, or
    /// `Ok(None)` while a writer holds it. Its lock file is made beside it
    /// when none is there.
    pub fn try_hold(path: impl AsRef<Path>) -> Result<Option<JournalHold>> {
        let lock = OpenOptions::new().create(true).truncate(false).write(true).open(lock_path(path.as_ref()))?;
        match lock.try_lock() {
            Ok(()) => Ok(Some(JournalHold { lock })),
            Err(TryLockError::WouldBlock) => Ok(None),
            Err(TryLockError::Error(error)) => Err(error.into()),
        }
    }
}

/// A journal held by [`FileJournal::try_hold`]: no writer opens it until this
/// is dropped.
pub struct JournalHold {
    lock: File,
}

impl Drop for JournalHold {
    fn drop(&mut self) {
        let _ = self.lock.unlock();
    }
}
```

### The committer

The committer sleeps until a wait asks for a commit. It then notes how
many rows are written, flushes the file without holding the store (so
appends continue during the flush), and publishes: every execution's
watermark moves at once, because the rows it covers are a prefix of the
file. A flush that fails is final. Linux may drop the dirty pages a failed
flush could not write and report success on the next one, so nothing
after the last good commit can be trusted to reach the disk; the store
refuses every later append and wait instead of reporting a watermark it
cannot keep.

<a name="chunk-file-commit"></a><sub>[`src/file.rs`](../../crates/x0k-journal/src/file.rs) · `#file-commit`</sub>

```rust {#file-commit file="src/file.rs"}

fn commit_loop(shared: &Shared) {
    let mut state = shared.lock();
    loop {
        if state.requested && state.failed.is_none() {
            state.requested = false;
            let (rows, bytes) = (state.starts.len() as u64, state.bytes);
            let file = Arc::clone(&state.file);
            state.in_flight = Some(rows);
            drop(state);
            let flushed = file.sync_data();
            state = shared.lock();
            state.in_flight = None;
            match flushed {
                Ok(()) => {
                    state.committed = state.committed.max(rows.min(state.starts.len() as u64));
                    state.committed_bytes = state.committed_bytes.max(bytes.min(state.bytes));
                    state.commits += 1;
                }
                Err(error) => state.failed = Some(error.to_string()),
            }
            shared.changed.notify_all();
        } else if state.closing {
            return;
        } else {
            state = shared.wait(state);
        }
    }
}

/// Summary of one checkpoint-anchored journal compaction pass.
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
pub struct CompactionStats {
    pub before_bytes: u64,
    pub after_bytes: u64,
    pub dropped_rows: u64,
    pub kept_rows: u64,
}

impl<R> FileJournal<R> {
    /// Block until the first `rows` rows of the store are committed,
    /// asking for a commit when none in flight covers them.
    fn wait_covered(&self, rows: u64) -> Result<()> {
        let shared = &self.inner.shared;
        let mut state = shared.lock();
        loop {
            if let Some(failed) = &state.failed {
                return Err(Error::CommitFailed(failed.clone()));
            }
            if state.committed >= rows {
                return Ok(());
            }
            if !state.requested && state.in_flight.is_none_or(|covers| covers < rows) {
                state.requested = true;
                shared.changed.notify_all();
            }
            state = shared.wait(state);
        }
    }

    /// Commit every row written so far.
    pub fn commit(&self) -> Result<()> {
        let rows = self.inner.shared.lock().starts.len() as u64;
        self.wait_covered(rows)
    }

    /// How many commits this writer has made, its commit at open included.
    pub fn commits(&self) -> u64 {
        self.inner.shared.lock().commits
    }

    /// The journal's path, as it was opened: a view cache is kept beside
    /// it (`execution-journal` §3).
    pub fn path(&self) -> &Path {
        &self.inner.path
    }

    /// The length of the file the last commit covers: what a machine crash
    /// keeps at least. For tests and diagnostics.
    pub fn committed_bytes(&self) -> u64 {
        self.inner.shared.lock().committed_bytes
    }

    /// Current size of the journal file in bytes.
    pub fn bytes(&self) -> u64 {
        self.inner.shared.lock().bytes
    }

    /// Number of retained rows currently stored in the journal file.
    pub fn row_count(&self) -> usize {
        self.inner.shared.lock().starts.len()
    }

    /// Atomically compact the journal file on disk, keeping for each cog in `keep`
    /// its admission row (position 0) and every row at or past `keep_from` (with a
    /// verified compaction anchor bridging any omitted range). Executions absent from
    /// `keep` are kept untouched when `retain_unlisted` is true and dropped when false.
    pub fn compact_keeping(
        &self,
        keep: &BTreeMap<CogId, u64>,
        retain_unlisted: bool,
    ) -> Result<CompactionStats> {
        self.commit()?;
        let shared = &self.inner.shared;
        let mut state = shared.lock();
        while state.in_flight.is_some() {
            state = shared.wait(state);
        }
        if let Some(failed) = &state.failed {
            return Err(Error::CommitFailed(failed.clone()));
        }
        let before_bytes = state.bytes;
        let before_rows = state.starts.len() as u64;

        let mut existing = Vec::new();
        {
            let mut reader = state.file.try_clone()?;
            reader.seek(SeekFrom::Start(0))?;
            reader.read_to_end(&mut existing)?;
        }

        let mut records_by_cog: BTreeMap<CogId, Vec<Line>> = BTreeMap::new();
        let folded_old = fold(&existing, |_, line| {
            records_by_cog.entry(line.cog_id.clone()).or_default().push(line);
        })?;

        let mut out = Vec::new();
        let mut kept_rows: u64 = 0;

        for (cog_id, lines) in records_by_cog {
            let keep_from = match keep.get(&cog_id) {
                Some(&pos) => pos,
                None if retain_unlisted => 0,
                None => continue,
            };
            let mut next_written: u64 = 0;
            let last_evolve_pos = lines
                .iter()
                .filter(|l| l.kind == "evolve" && l.position > 0 && l.position < keep_from)
                .map(|l| l.position)
                .max();
            for line in lines {
                let keep_this = line.position == 0
                    || line.position >= keep_from
                    || last_evolve_pos == Some(line.position);
                if !keep_this {
                    continue;
                }
                if line.position > next_written {
                    out.extend_from_slice(&render_anchor(&cog_id, line.position, &line.prev));
                }
                out.extend_from_slice(&line.render());
                next_written = line.position + 1;
                kept_rows += 1;
            }
            if let Some(old_chain) = folded_old.cog_ids.get(&cog_id) {
                if old_chain.next > next_written {
                    out.extend_from_slice(&render_anchor(&cog_id, old_chain.next, &old_chain.head));
                }
            }
        }

        let tmp_path = {
            let mut name = self.inner.path.file_name().map(|n| n.to_os_string()).unwrap_or_default();
            name.push(".compact.tmp");
            self.inner.path.with_file_name(name)
        };
        {
            let mut tmp = OpenOptions::new().create(true).truncate(true).write(true).open(&tmp_path)?;
            tmp.write_all(&out)?;
            tmp.sync_all()?;
        }
        fs::rename(&tmp_path, &self.inner.path)?;
        if let Some(dir) = self.inner.path.parent().filter(|d| !d.as_os_str().is_empty()) {
            sync_directory(dir)?;
        }

        let new_file = Arc::new(
            OpenOptions::new().read(true).append(true).open(&self.inner.path)?,
        );
        let folded_new = fold(&out, |_, _| {})?;
        let after_bytes = folded_new.complete as u64;
        let new_rows = folded_new.starts.len() as u64;

        state.file = new_file;
        state.starts = folded_new.starts;
        state.anchor_stops = folded_new.anchor_stops;
        state.digests = folded_new.digests;
        state.cog_ids = folded_new.cog_ids;
        state.bytes = after_bytes;
        state.committed = new_rows;
        state.committed_bytes = after_bytes;
        shared.changed.notify_all();

        Ok(CompactionStats {
            before_bytes,
            after_bytes,
            dropped_rows: before_rows.saturating_sub(kept_rows),
            kept_rows,
        })
    }
}
```

### The interface, over the file

An append is admitted, sealed and written under the store's lock, so a
writer's comparison with the head it read and the write are one step, and
records never interleave. A write cut short would leave part of a record
for the next one to follow; it is cut back, and if even that fails the
store stops admitting. A row is read back from where its record begins,
as "The store" says.

<a name="chunk-file-interface"></a><sub>[`src/file.rs`](../../crates/x0k-journal/src/file.rs) · `#file-interface`</sub>

```rust {#file-interface file="src/file.rs"}

impl State {
    /// The row at store cursor `seq`, read back from the file: the row the
    /// chain names `cog_id`'s at `position`, or the refusal of a file
    /// changed under its writer.
    fn recorded<R: FileRow>(&self, cog_id: &CogId, position: u64, seq: u64) -> Result<Recorded<R>> {
        let changed = |reason: String| Error::Corrupt { at: seq, reason };
        let at = usize::try_from(seq).map_err(std::io::Error::other)?;
        let start = *self.starts.get(at).ok_or_else(|| changed(format!("no record begins at cursor {seq}")))?;
        let end = self.anchor_stops.get(&seq).copied().or_else(|| self.starts.get(at + 1).copied()).unwrap_or(self.bytes);
        let mut record = vec![0; usize::try_from(end.saturating_sub(start)).map_err(std::io::Error::other)?];
        let mut file = self.file.as_ref();
        file.seek(SeekFrom::Start(start))?;
        file.read_exact(&mut record).map_err(|error| match error.kind() {
            std::io::ErrorKind::UnexpectedEof => changed(format!("the file ends before the record at cursor {seq} does")),
            _ => error.into(),
        })?;
        match Line::parse(&record, 0, record.len()) {
            Parsed::Record(line, next) if next == record.len() && line.cog_id == *cog_id && line.position == position => {
                if digest_bytes(&line.hash).as_ref() != self.digests.get(at) {
                    return Err(changed(format!("the record at cursor {seq} is not the row its writer wrote there: \
                        its link digest differs")));
                }
                line.recorded(seq)
            }
            Parsed::Damaged(fault) => Err(changed(fault.to_string())),
            Parsed::Record(..) | Parsed::Anchor { .. } | Parsed::Torn => Err(changed(format!(
                "the record at cursor {seq} is not execution {cog_id}'s row at position {position}"))),
        }
    }
}

impl<R> Durability for FileJournal<R> {
    fn durable(&self, cog_id: &CogId) -> Option<u64> {
        let state = self.inner.shared.lock();
        let chain = state.cog_ids.get(cog_id)?;
        chain.last_committed(state.committed)
    }

    fn wait_durable(&self, cog_id: &CogId, position: u64) -> Result<()> {
        let seq = {
            let state = self.inner.shared.lock();
            state.cog_ids.get(cog_id).and_then(|chain| chain.get(position))
        };
        let seq = seq.ok_or_else(|| Error::NotAppended { cog_id: cog_id.clone(), position })?;
        self.wait_covered(seq + 1)
    }

    fn pipelined(&self) -> bool {
        true
    }
}

impl<R: FileRow> JournalStore for FileJournal<R> {
    type Row = R;

    fn append(&self, cog_id: &CogId, row: R, admit: &dyn Fn(&Head<'_>) -> Admission) -> Result<Appended> {
        let mut state = self.inner.shared.lock();
        if let Some(failed) = &state.failed {
            return Err(Error::CommitFailed(failed.clone()));
        }
        let (next, prev) = state.cog_ids.get(cog_id)
            .map_or((0, GENESIS.to_string()), |chain| (chain.next, chain.head.clone()));
        if let Admission::Refuse(reason) = admit(&Head { execution: cog_id, next, digest: &prev }) {
            return Err(Error::Refused(reason));
        }
        let line = Line::sealed(cog_id.clone(), next, &row, prev);
        let record = line.render();
        if let Err(error) = state.file.as_ref().write_all(&record) {
            let written = state.bytes;
            if let Err(cut) = state.file.set_len(written) {
                state.failed = Some(format!("an append failed ({error}) and its partial record could not be \
                    cut back: {cut}"));
            }
            return Err(error.into());
        }
        let seq = state.starts.len() as u64;
        let start = state.bytes;
        state.bytes += record.len() as u64;
        state.digests.push(digest_bytes(&line.hash).expect("a link digest this writer sealed is 32 bytes of hex"));
        let chain = state.cog_ids.entry(cog_id.clone()).or_default();
        chain.push(next, seq);
        chain.next = next + 1;
        chain.head = line.hash;
        state.starts.push(start);
        Ok(Appended { execution: cog_id.clone(), position: next, seq })
    }

    fn read(&self, cog_id: &CogId, from: u64, upto: u64) -> Result<Vec<Recorded<R>>> {
        let state = self.inner.shared.lock();
        let Some(chain) = state.cog_ids.get(cog_id) else { return Ok(Vec::new()) };
        chain
            .range(from, upto)
            .into_iter()
            .map(|(position, seq)| state.recorded(cog_id, position, seq))
            .collect()
    }

    fn read_cursors(&self, cog_id: &CogId, from: u64, upto: u64) -> Result<Vec<Recorded<R>>> {
        let state = self.inner.shared.lock();
        let Some(chain) = state.cog_ids.get(cog_id) else { return Ok(Vec::new()) };
        chain
            .cursor_range(from, upto)
            .into_iter()
            .map(|(position, seq)| state.recorded(cog_id, position, seq))
            .collect()
    }

    fn next_position(&self, cog_id: &CogId) -> Result<u64> {
        Ok(self.inner.shared.lock().cog_ids.get(cog_id).map_or(0, |chain| chain.next))
    }

    fn executions(&self) -> Result<Vec<CogId>> {
        Ok(self.inner.shared.lock().cog_ids.keys().cloned().collect())
    }

    /// Fold the file as it stands on disk, every chain verified, and check
    /// that `cog_id`'s chain there is the one this writer holds.
    fn verify(&self, cog_id: &CogId) -> Result<()> {
        let state = self.inner.shared.lock();
        let path_bytes = {
            let mut file = state.file.try_clone()?;
            let mut bytes = Vec::new();
            std::io::Seek::seek(&mut file, std::io::SeekFrom::Start(0))?;
            file.read_to_end(&mut bytes)?;
            bytes
        };
        let folded = fold(&path_bytes, |_, _| {})?;
        let on_disk = folded.cog_ids.get(cog_id).map(|chain| (chain.next, chain.retained_len(), chain.head.as_str()));
        let held = state.cog_ids.get(cog_id).map(|chain| (chain.next, chain.retained_len(), chain.head.as_str()));
        if on_disk != held {
            return Err(Error::Corrupt { at: folded.starts.len() as u64, reason: format!(
                "execution {cog_id}'s chain on disk is not the one its writer holds") });
        }
        Ok(())
    }
}
```

A copy of the lock's handle that outlives the store, as a forked child's
does, must not keep the next writer out. The test holds such a copy across
the close and reopens. A wait for the lock answers false while the writer
holds it and true once the writer lets it go.

<a name="chunk-file-lock-test"></a><sub>[`src/file.rs`](../../crates/x0k-journal/src/file.rs) · `#file-lock-test`</sub>

```rust {#file-lock-test file="src/file.rs"}

#[cfg(test)]
mod lock_tests {
    use super::*;

    #[test]
    fn a_copy_of_the_lock_outliving_the_store_does_not_refuse_the_next_writer() {
        let dir = std::env::temp_dir().join(format!("x0k-journal-lock-{}", std::process::id()));
        let path = dir.join("journal");
        let journal = FileJournal::open(&path).unwrap();
        let copy = journal.inner.lock.try_clone().unwrap();
        assert!(matches!(FileJournal::open(&path), Err(Error::Refused(_))), "a second writer is refused");
        drop(journal);
        let reopened = FileJournal::open(&path);
        drop(copy);
        let _ = std::fs::remove_dir_all(&dir);
        assert!(reopened.is_ok(), "the closed store's lock outlived it in a copy: {:?}", reopened.err());
    }

    #[test]
    fn a_wait_for_the_lock_ends_when_the_writer_lets_it_go_and_not_before() {
        let dir = std::env::temp_dir().join(format!("x0k-journal-let-go-{}", std::process::id()));
        let path = dir.join("journal");
        let _ = std::fs::remove_dir_all(&dir);
        assert!(FileJournal::<TextRow>::let_go_within(&path, Duration::ZERO).unwrap(), "no journal, no writer");
        let journal = FileJournal::open(&path).unwrap();
        assert!(!FileJournal::<TextRow>::let_go_within(&path, Duration::from_millis(50)).unwrap(), "the writer holds it");
        let closing = std::thread::spawn(move || drop(journal));
        let let_go = FileJournal::<TextRow>::let_go_within(&path, Duration::from_secs(60)).unwrap();
        closing.join().unwrap();
        let reopened = FileJournal::open(&path);
        let _ = std::fs::remove_dir_all(&dir);
        assert!(let_go, "the closed store's lock was never let go");
        assert!(reopened.is_ok(), "{:?}", reopened.err());
    }

    #[test]
    fn a_held_journal_opens_to_no_writer_and_a_writers_journal_is_not_held() {
        let dir = std::env::temp_dir().join(format!("x0k-journal-hold-{}", std::process::id()));
        let path = dir.join("journal");
        let _ = std::fs::remove_dir_all(&dir);
        std::fs::create_dir_all(&dir).unwrap();
        let hold = FileJournal::<TextRow>::try_hold(&path).unwrap().expect("no writer, so held");
        assert!(matches!(FileJournal::open(&path), Err(Error::Refused(_))), "no writer opens a held journal");
        drop(hold);
        let journal = FileJournal::open(&path).unwrap();
        let held = FileJournal::<TextRow>::try_hold(&path).unwrap();
        drop(journal);
        let after = FileJournal::<TextRow>::try_hold(&path).unwrap();
        let _ = std::fs::remove_dir_all(&dir);
        assert!(held.is_none(), "a writer's journal is not held");
        assert!(after.is_some(), "and once it closes, it is");
    }

    /// A record rewritten under its writer, with a body of the same length
    /// and a link digest recomputed to match it, is refused when it is read
    /// back: the writer keeps each row's digest, and the record no longer
    /// carries it.
    #[test]
    fn a_record_rewritten_under_its_writer_is_refused_when_read_back() {
        use std::io::{Seek, SeekFrom, Write};
        let dir = std::env::temp_dir().join(format!("x0k-journal-forged-{}", std::process::id()));
        let path = dir.join("journal");
        let _ = std::fs::remove_dir_all(&dir);
        let journal = FileJournal::open(&path).unwrap();
        let cog = CogId::new("forged");
        for text in ["first", "second", "third"] {
            journal.append(&cog, TextRow::new("input", text), &|_| Admission::Admit).unwrap();
        }
        let start = journal.inner.shared.lock().starts[1];
        let bytes = std::fs::read(&path).unwrap();
        let Parsed::Record(line, next) = Line::parse(&bytes, usize::try_from(start).unwrap(), bytes.len()) else {
            panic!("the middle record parses")
        };
        let hash = link(&line.prev, line.position, &escape(line.cog_id.as_str()), &escape(&line.kind), b"SECOND");
        let forged = Line { body: b"SECOND".to_vec(), hash, ..line }.render();
        assert_eq!(forged.len() as u64, next as u64 - start, "the forged record fills the place of the one it replaces");
        let mut file = std::fs::OpenOptions::new().write(true).open(&path).unwrap();
        file.seek(SeekFrom::Start(start)).unwrap();
        file.write_all(&forged).unwrap();
        let read = journal.read(&cog, 1, 2);
        let refusal = format!("{read:?}");
        let _ = std::fs::remove_dir_all(&dir);
        assert!(matches!(read, Err(Error::Corrupt { .. })) && refusal.contains("link digest differs"),
            "the rewritten record is refused, not read back as the chain's row: {refusal}");
    }
}
```

### The digest

SHA-256 (FIPS 180-4) is written out here rather than taken as a
dependency: the plain-file store needs nothing else, and its link digest
stays SHA-256 while a root's id is BLAKE3. It links rows, so damage and a
rewritten row are caught; it keys no secret.

<a name="chunk-sha256"></a><sub>[`src/sha256.rs`](../../crates/x0k-journal/src/sha256.rs) · `#sha256`</sub>

```rust {#sha256 file="src/sha256.rs"}
//! SHA-256 (FIPS 180-4): the plain-file journal's link digest, written out
//! here so the plain-file store depends on nothing for it.

const K: [u32; 64] = [
    0x428a2f98, 0x71374491, 0xb5c0fbcf, 0xe9b5dba5, 0x3956c25b, 0x59f111f1, 0x923f82a4, 0xab1c5ed5,
    0xd807aa98, 0x12835b01, 0x243185be, 0x550c7dc3, 0x72be5d74, 0x80deb1fe, 0x9bdc06a7, 0xc19bf174,
    0xe49b69c1, 0xefbe4786, 0x0fc19dc6, 0x240ca1cc, 0x2de92c6f, 0x4a7484aa, 0x5cb0a9dc, 0x76f988da,
    0x983e5152, 0xa831c66d, 0xb00327c8, 0xbf597fc7, 0xc6e00bf3, 0xd5a79147, 0x06ca6351, 0x14292967,
    0x27b70a85, 0x2e1b2138, 0x4d2c6dfc, 0x53380d13, 0x650a7354, 0x766a0abb, 0x81c2c92e, 0x92722c85,
    0xa2bfe8a1, 0xa81a664b, 0xc24b8b70, 0xc76c51a3, 0xd192e819, 0xd6990624, 0xf40e3585, 0x106aa070,
    0x19a4c116, 0x1e376c08, 0x2748774c, 0x34b0bcb5, 0x391c0cb3, 0x4ed8aa4a, 0x5b9cca4f, 0x682e6ff3,
    0x748f82ee, 0x78a5636f, 0x84c87814, 0x8cc70208, 0x90befffa, 0xa4506ceb, 0xbef9a3f7, 0xc67178f2,
];

/// The SHA-256 digest of `data`, as 64 lowercase hex digits.
pub(crate) fn sha256_hex(data: &[u8]) -> String {
    let mut state: [u32; 8] =
        [0x6a09e667, 0xbb67ae85, 0x3c6ef372, 0xa54ff53a, 0x510e527f, 0x9b05688c, 0x1f83d9ab, 0x5be0cd19];
    let mut message = data.to_vec();
    message.push(0x80);
    while message.len() % 64 != 56 {
        message.push(0);
    }
    message.extend_from_slice(&(data.len() as u64).wrapping_mul(8).to_be_bytes());
    for block in message.chunks_exact(64) {
        let mut w = [0u32; 64];
        for (word, bytes) in w.iter_mut().zip(block.chunks_exact(4)) {
            *word = u32::from_be_bytes([bytes[0], bytes[1], bytes[2], bytes[3]]);
        }
        for i in 16..64 {
            let s0 = w[i - 15].rotate_right(7) ^ w[i - 15].rotate_right(18) ^ (w[i - 15] >> 3);
            let s1 = w[i - 2].rotate_right(17) ^ w[i - 2].rotate_right(19) ^ (w[i - 2] >> 10);
            w[i] = w[i - 16].wrapping_add(s0).wrapping_add(w[i - 7]).wrapping_add(s1);
        }
        let [mut a, mut b, mut c, mut d, mut e, mut f, mut g, mut h] = state;
        for (k, w) in K.iter().zip(w) {
            let s1 = e.rotate_right(6) ^ e.rotate_right(11) ^ e.rotate_right(25);
            let choose = (e & f) ^ (!e & g);
            let t1 = h.wrapping_add(s1).wrapping_add(choose).wrapping_add(*k).wrapping_add(w);
            let s0 = a.rotate_right(2) ^ a.rotate_right(13) ^ a.rotate_right(22);
            let majority = (a & b) ^ (a & c) ^ (b & c);
            let t2 = s0.wrapping_add(majority);
            (h, g, f, e, d, c, b, a) = (g, f, e, d.wrapping_add(t1), c, b, a, t1.wrapping_add(t2));
        }
        for (word, add) in state.iter_mut().zip([a, b, c, d, e, f, g, h]) {
            *word = word.wrapping_add(add);
        }
    }
    state.iter().map(|word| format!("{word:08x}")).collect()
}

#[cfg(test)]
mod tests {
    use super::sha256_hex;

    #[test]
    fn the_digest_answers_the_standard_vectors() {
        assert_eq!(sha256_hex(b""), "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855");
        assert_eq!(sha256_hex(b"abc"), "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad");
        assert_eq!(sha256_hex(b"abcdbcdecdefdefgefghfghighijhijkijkljklmklmnlmnomnopnopq"),
            "248d6a61d20638b8e5c026930c3e6039a33ce45964ff2167f6ecedd419db06c1");
        assert_eq!(sha256_hex(&[b'a'; 1_000]).len(), 64);
    }
}
```

## The in-memory store

An ephemeral execution host whose domain state lives outside the journal
needs zero filesystem I/O and bounded memory across long-running sessions.
`MemoryJournal` implements `Durability` and `JournalStore` purely in RAM
with the same per-execution hash chain and admission check as `FileJournal`,
and supports pruning pre-checkpoint rows per execution while preserving its
chain head and next position.

<a name="chunk-memory-store"></a><sub>[`src/memory.rs`](../../crates/x0k-journal/src/memory.rs) · `#memory-store`</sub>

```rust {#memory-store file="src/memory.rs"}
//! Pure in-memory journal store (`corpora/x0k/implementation/plan-vm/journal.md`,
//! "The in-memory store"): zero filesystem I/O, immediate durability, and
//! per-execution pruning for O(1) memory across long-lived ephemeral hosts.

use std::collections::BTreeMap;
use std::sync::{Arc, Mutex, PoisonError};

use crate::file::{escape, link, FileRow, TextRow, GENESIS};
use crate::{Admission, Appended, CogId, Durability, Error, Head, JournalStore, Recorded, Result};

struct Entry<R> {
    seq: u64,
    row: R,
    approx_bytes: usize,
}

struct MemChain<R> {
    rows: BTreeMap<u64, Entry<R>>,
    next: u64,
    head: String,
}

impl<R> Default for MemChain<R> {
    fn default() -> Self {
        Self {
            rows: BTreeMap::new(),
            next: 0,
            head: GENESIS.to_string(),
        }
    }
}

struct MemState<R> {
    chains: BTreeMap<CogId, MemChain<R>>,
    next_seq: u64,
    row_count: usize,
    estimated_bytes: u64,
}

impl<R> Default for MemState<R> {
    fn default() -> Self {
        Self {
            chains: BTreeMap::new(),
            next_seq: 0,
            row_count: 0,
            estimated_bytes: 0,
        }
    }
}

/// Pure RAM [`JournalStore`] with zero filesystem access and pre-checkpoint row pruning.
pub struct MemoryJournal<R = TextRow> {
    state: Arc<Mutex<MemState<R>>>,
}

impl<R> Clone for MemoryJournal<R> {
    fn clone(&self) -> Self {
        Self { state: Arc::clone(&self.state) }
    }
}

impl<R> Default for MemoryJournal<R> {
    fn default() -> Self {
        Self::new()
    }
}

impl<R> MemoryJournal<R> {
    /// Create a fresh empty in-memory journal.
    pub fn new() -> Self {
        Self { state: Arc::new(Mutex::new(MemState::default())) }
    }

    /// Drop rows of `cog_id` strictly before `keep_from_position` while preserving
    /// its chain head and next position. Returns the number of rows pruned.
    pub fn prune_before(&self, cog_id: &CogId, keep_from_position: u64) -> usize {
        let mut state = self.state.lock().unwrap_or_else(PoisonError::into_inner);
        let Some(chain) = state.chains.get_mut(cog_id) else {
            return 0;
        };
        let keep = chain.rows.split_off(&keep_from_position);
        let dropped = std::mem::replace(&mut chain.rows, keep);
        let count = dropped.len();
        let bytes: u64 = dropped.values().map(|e| e.approx_bytes as u64).sum();
        state.row_count = state.row_count.saturating_sub(count);
        state.estimated_bytes = state.estimated_bytes.saturating_sub(bytes);
        count
    }

    /// Number of retained rows currently held in memory across all executions.
    pub fn row_count(&self) -> usize {
        self.state.lock().unwrap_or_else(PoisonError::into_inner).row_count
    }

    /// Approximate payload bytes currently held in memory across all retained rows.
    pub fn estimated_bytes(&self) -> u64 {
        self.state.lock().unwrap_or_else(PoisonError::into_inner).estimated_bytes
    }
}

impl<R> Durability for MemoryJournal<R> {
    fn durable(&self, cog_id: &CogId) -> Option<u64> {
        let state = self.state.lock().unwrap_or_else(PoisonError::into_inner);
        let chain = state.chains.get(cog_id)?;
        chain.next.checked_sub(1)
    }

    fn wait_durable(&self, cog_id: &CogId, position: u64) -> Result<()> {
        let state = self.state.lock().unwrap_or_else(PoisonError::into_inner);
        let Some(chain) = state.chains.get(cog_id) else {
            return Err(Error::NotAppended { cog_id: cog_id.clone(), position });
        };
        if position >= chain.next {
            return Err(Error::NotAppended { cog_id: cog_id.clone(), position });
        }
        Ok(())
    }

    fn pipelined(&self) -> bool {
        false
    }
}

impl<R: FileRow + Clone> JournalStore for MemoryJournal<R> {
    type Row = R;

    fn append(&self, cog_id: &CogId, row: R, admit: &dyn Fn(&Head<'_>) -> Admission) -> Result<Appended> {
        let mut state = self.state.lock().unwrap_or_else(PoisonError::into_inner);
        let (next, prev) = state
            .chains
            .get(cog_id)
            .map_or((0, GENESIS.to_string()), |chain| (chain.next, chain.head.clone()));
        if let Admission::Refuse(reason) = admit(&Head { execution: cog_id, next, digest: &prev }) {
            return Err(Error::Refused(reason));
        }
        let hash = link(&prev, next, &escape(cog_id.as_str()), &escape(row.kind()), row.bytes());
        let seq = state.next_seq;
        state.next_seq += 1;
        let approx_bytes = row.bytes().len() + row.kind().len() + 64;
        let chain = state.chains.entry(cog_id.clone()).or_default();
        chain.rows.insert(next, Entry { seq, row, approx_bytes });
        chain.next = next + 1;
        chain.head = hash;
        state.row_count += 1;
        state.estimated_bytes += approx_bytes as u64;
        Ok(Appended { execution: cog_id.clone(), position: next, seq })
    }

    fn read(&self, cog_id: &CogId, from: u64, upto: u64) -> Result<Vec<Recorded<R>>> {
        let state = self.state.lock().unwrap_or_else(PoisonError::into_inner);
        let Some(chain) = state.chains.get(cog_id) else {
            return Ok(Vec::new());
        };
        if from > upto {
            return Ok(Vec::new());
        }
        Ok(chain
            .rows
            .range(from..=upto)
            .map(|(&position, entry)| Recorded {
                execution: cog_id.clone(),
                position,
                seq: entry.seq,
                row: entry.row.clone(),
            })
            .collect())
    }

    fn read_cursors(&self, cog_id: &CogId, from: u64, upto: u64) -> Result<Vec<Recorded<R>>> {
        let state = self.state.lock().unwrap_or_else(PoisonError::into_inner);
        let Some(chain) = state.chains.get(cog_id) else {
            return Ok(Vec::new());
        };
        if from > upto {
            return Ok(Vec::new());
        }
        let mut out = Vec::new();
        for (&position, entry) in &chain.rows {
            if entry.seq < from {
                continue;
            }
            if entry.seq > upto {
                break;
            }
            out.push(Recorded {
                execution: cog_id.clone(),
                position,
                seq: entry.seq,
                row: entry.row.clone(),
            });
        }
        Ok(out)
    }

    fn next_position(&self, cog_id: &CogId) -> Result<u64> {
        Ok(self
            .state
            .lock()
            .unwrap_or_else(PoisonError::into_inner)
            .chains
            .get(cog_id)
            .map_or(0, |chain| chain.next))
    }

    fn executions(&self) -> Result<Vec<CogId>> {
        Ok(self
            .state
            .lock()
            .unwrap_or_else(PoisonError::into_inner)
            .chains
            .keys()
            .cloned()
            .collect())
    }

    fn verify(&self, _cog_id: &CogId) -> Result<()> {
        Ok(())
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use crate::file::{ByteRow, FileJournal};

    #[test]
    fn memory_journal_prunes_and_preserves_chain_continuity() {
        let journal = MemoryJournal::<ByteRow>::new();
        let cog = CogId::new("mem-cog");
        for i in 0..200u64 {
            let app = journal
                .append(&cog, ByteRow::new("input", vec![(i % 251) as u8; 32]), &|h| {
                    if h.next == i { Admission::Admit } else { Admission::Refuse("wrong next".into()) }
                })
                .expect("append");
            assert_eq!(app.position, i);
        }
        assert_eq!(journal.row_count(), 200);
        let pruned = journal.prune_before(&cog, 190);
        assert_eq!(pruned, 190);
        assert_eq!(journal.row_count(), 10);
        assert_eq!(journal.next_position(&cog).unwrap(), 200);
        let next = journal
            .append(&cog, ByteRow::new("input", b"after".to_vec()), &|h| {
                if h.next == 200 { Admission::Admit } else { Admission::Refuse("wrong next".into()) }
            })
            .expect("append after prune");
        assert_eq!(next.position, 200);
        let tail = journal.read(&cog, 190, 200).unwrap();
        assert_eq!(tail.len(), 11);
    }

    #[test]
    fn file_journal_compacts_atomically_and_reopens_cleanly() {
        let dir = std::env::temp_dir().join(format!("x0k-journal-compact-{}", std::process::id()));
        let _ = std::fs::remove_dir_all(&dir);
        let path = dir.join("journal.x0kj");
        let cog = CogId::new("compact-cog");
        let ended = CogId::new("ended-cog");
        {
            let journal = FileJournal::<ByteRow>::open_as(&path).unwrap();
            journal.append(&cog, ByteRow::new("admit", b"admit-payload".to_vec()), &|_| Admission::Admit).unwrap();
            for i in 1..150u64 {
                journal
                    .append(&cog, ByteRow::new("input", vec![(i % 200) as u8; 128]), &|_| Admission::Admit)
                    .unwrap();
            }
            for i in 0..20u64 {
                journal
                    .append(&ended, ByteRow::new("input", vec![i as u8; 128]), &|_| Admission::Admit)
                    .unwrap();
            }
            let keep = BTreeMap::from([(cog.clone(), 140u64)]);
            let stats = journal.compact_keeping(&keep, false).unwrap();
            assert!(stats.after_bytes < stats.before_bytes, "compaction should shrink file: {stats:?}");
            assert_eq!(stats.kept_rows, 11, "row 0 + rows 140..150");
            assert_eq!(journal.next_position(&cog).unwrap(), 150);
            journal.verify(&cog).unwrap();
            // Append after compaction must continue seamlessly.
            let app = journal
                .append(&cog, ByteRow::new("input", b"post-compact".to_vec()), &|h| {
                    if h.next == 150 { Admission::Admit } else { Admission::Refuse("bad next".into()) }
                })
                .unwrap();
            assert_eq!(app.position, 150);
            journal.commit().unwrap();
            journal.verify(&cog).unwrap();
        }
        // Reopen and verify row 0 and tail 140..=150 are intact.
        let reopened = FileJournal::<ByteRow>::open_as(&path).unwrap();
        assert_eq!(reopened.next_position(&cog).unwrap(), 151);
        let admit = reopened.read(&cog, 0, 0).unwrap();
        assert_eq!(admit.len(), 1);
        assert_eq!(admit[0].row.kind, "admit");
        let tail = reopened.read(&cog, 140, 150).unwrap();
        assert_eq!(tail.len(), 11);
        assert_eq!(tail.last().unwrap().row.body, b"post-compact");
        reopened.verify(&cog).unwrap();
        drop(reopened);
        let _ = std::fs::remove_dir_all(&dir);
    }
}
```

## What the plain-file default's tests pin

Each clause of §8 that a store keeps is a test against this store, run on
real files in a scratch directory (`tests/file_journal.rs`), so they are
rung-2 tests (`docs/agent/validation-rungs.md`). A machine crash is
simulated the way it happens: the file is cut back to what the last commit
covered, the final record torn and zeros left past it, and the store
reopened. A process crash is one: the test binary runs itself as a child
that appends and is killed.

<a name="chunk-file-tests-head"></a><sub>[`tests/file_journal.rs`](../../crates/x0k-journal/tests/file_journal.rs) · `#file-tests-head`</sub>

```rust {#file-tests-head file="tests/file_journal.rs"}
//! The plain-file journal keeps the durability contract
//! (`corpora/x0k/implementation/plan-vm/journal.md`, "What the plain-file
//! default's tests pin"; `x0k:architecture/execution-journal` §8).

use std::path::{Path, PathBuf};
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::Mutex;
use std::time::{Duration, Instant};

use x0k_journal::{Admission, ByteRow, Durability, Error, CogId, FileJournal, FormatFault, JournalStore, TextRow};

/// A fresh directory, removed when the test is done with it. It is made in
/// memory where the host has a tmpfs (`/dev/shm`), so a flush waits on no
/// disk: these tests pin what the store does, and a disk under write load
/// stalls an fsync for seconds, which no bound on a wait could tell apart
/// from a store that waits on a timer. Elsewhere it is the temp directory.
struct Scratch(PathBuf);

impl Scratch {
    fn new(name: &str) -> Scratch {
        static NEXT: AtomicU64 = AtomicU64::new(0);
        let memory = Path::new("/dev/shm");
        let base = if memory.is_dir() { memory.to_path_buf() } else { std::env::temp_dir() };
        let dir = base.join(format!("x0k-journal-{name}-{}-{}", std::process::id(),
            NEXT.fetch_add(1, Ordering::SeqCst)));
        let _ = std::fs::remove_dir_all(&dir);
        std::fs::create_dir_all(&dir).expect("scratch directory");
        Scratch(dir)
    }

    fn journal(&self) -> PathBuf {
        self.0.join("journal")
    }
}

impl Drop for Scratch {
    fn drop(&mut self) {
        let _ = std::fs::remove_dir_all(&self.0);
    }
}

fn admit(_: &x0k_journal::Head<'_>) -> Admission {
    Admission::Admit
}

fn append(journal: &FileJournal, cog_id: &CogId, kind: &str, body: &str) -> u64 {
    journal.append(cog_id, TextRow::new(kind, body), &admit).expect("append").position
}

fn bodies(journal: &FileJournal, cog_id: &CogId) -> Vec<String> {
    journal.read(cog_id, 0, u64::MAX).expect("read").into_iter().map(|recorded| recorded.row.body).collect()
}

/// A machine crash: keep only `kept` bytes of the file, tear the next
/// record after `torn` of its bytes, and leave zeros past it.
fn lose_power(path: &Path, kept: u64, torn: usize) {
    let bytes = std::fs::read(path).expect("journal bytes");
    let kept = kept as usize;
    let mut left = bytes[..kept].to_vec();
    left.extend_from_slice(&bytes[kept..(kept + torn).min(bytes.len())]);
    left.extend_from_slice(&[0; 37]);
    std::fs::write(path, left).expect("cut journal");
}
```

A killed process loses nothing it appended, though nothing committed it:
the operating system holds the rows. The writer that reopens the journal
commits them once before it reports a watermark, and so reports them all
durable.

<a name="chunk-file-tests-killed"></a><sub>[`tests/file_journal.rs`](../../crates/x0k-journal/tests/file_journal.rs) · `#file-tests-killed`</sub>

```rust {#file-tests-killed file="tests/file_journal.rs"}

#[test]
fn a_killed_process_loses_no_appended_row() {
    let scratch = Scratch::new("killed");
    let (alice, bob) = (CogId::new("alice"), CogId::new("bob"));
    let journal = FileJournal::open(scratch.journal()).unwrap();
    append(&journal, &alice, "admit", "publish a post");
    append(&journal, &bob, "admit", "tab\tand\nnewline \\ kept");
    append(&journal, &alice, "eff", "publish");
    assert_eq!(journal.commits(), 1, "only the commit at open: nothing waited");
    assert_eq!(journal.durable(&alice), None);
    drop(journal);

    let reopened = FileJournal::open(scratch.journal()).unwrap();
    assert_eq!(reopened.commits(), 1, "a reopened writer commits once before it reports a watermark");
    assert_eq!(bodies(&reopened, &alice), ["publish a post", "publish"]);
    assert_eq!(bodies(&reopened, &bob), ["tab\tand\nnewline \\ kept"]);
    assert_eq!((reopened.durable(&alice), reopened.durable(&bob)), (Some(1), Some(0)));
    reopened.verify(&alice).unwrap();
    assert!(matches!(FileJournal::open(scratch.journal()), Err(Error::Refused(_))), "one writer at a time");
}
```

The watermark moves only when a commit covers a row, and a commit covers
everything written before it started.

<a name="chunk-file-tests-watermark"></a><sub>[`tests/file_journal.rs`](../../crates/x0k-journal/tests/file_journal.rs) · `#file-tests-watermark`</sub>

```rust {#file-tests-watermark file="tests/file_journal.rs"}

#[test]
fn the_watermark_moves_only_when_a_commit_covers_the_row() {
    let scratch = Scratch::new("watermark");
    let alice = CogId::new("alice");
    let journal = FileJournal::open(scratch.journal()).unwrap();
    assert!(journal.pipelined());
    let first = append(&journal, &alice, "eff", "publish");
    let second = append(&journal, &alice, "eff_result", "published");
    assert_eq!((first, second), (0, 1));
    assert_eq!(journal.durable(&alice), None, "appended is not durable");
    journal.wait_durable(&alice, first).unwrap();
    assert_eq!(journal.commits(), 2);
    assert_eq!(journal.durable(&alice), Some(1), "the commit covered every row written before it");
    append(&journal, &alice, "eff", "clock");
    assert_eq!(journal.durable(&alice), Some(1));
    assert_eq!(journal.commits(), 2);
    assert!(matches!(journal.wait_durable(&alice, 9), Err(Error::NotAppended { position: 9, .. })));
    assert_eq!(journal.read_kind(&alice, "eff", 0, u64::MAX).unwrap().len(), 2);
}
```

A reader holding a cursor reads on from it: Alice's rows at or after the
cursor of her second row, whatever Bob wrote between them, and the same
rows the trait's own reading-everything default finds. A row built from
its body reads back as that body.

<a name="chunk-file-tests-cursor"></a><sub>[`tests/file_journal.rs`](../../crates/x0k-journal/tests/file_journal.rs) · `#file-tests-cursor`</sub>

```rust {#file-tests-cursor file="tests/file_journal.rs"}

#[test]
fn a_reader_holding_a_cursor_reads_on_from_it() {
    use x0k_journal::{BodyRow, Recorded};
    let scratch = Scratch::new("cursor");
    let (alice, bob) = (CogId::new("alice"), CogId::new("bob"));
    let journal = FileJournal::open(scratch.journal()).unwrap();
    append(&journal, &alice, "eff", "publish");
    append(&journal, &bob, "eff", "clock");
    let held = journal.append(&alice, TextRow::from_body("eff_result".into(), "published".into()), &admit).unwrap();
    append(&journal, &bob, "eff_result", "noon");
    append(&journal, &alice, "eff", "read");
    let after: Vec<(u64, String)> = journal.read_cursors(&alice, held.seq, u64::MAX).unwrap().into_iter()
        .map(|recorded| (recorded.position, recorded.row.body().clone())).collect();
    assert_eq!(after, [(1, "published".to_string()), (2, "read".to_string())]);
    let everything: Vec<Recorded<TextRow>> = journal.read(&alice, 0, u64::MAX).unwrap().into_iter()
        .filter(|recorded| recorded.seq >= held.seq).collect();
    assert_eq!(journal.read_cursors(&alice, held.seq, u64::MAX).unwrap(), everything);
    assert_eq!(journal.read_cursors(&alice, held.seq, held.seq).unwrap().len(), 1);
    assert!(journal.read_cursors(&CogId::new("carol"), 0, u64::MAX).unwrap().is_empty());
}
```

Nothing commits on a timer: rows nobody waits on stay uncommitted however
long the store idles, and each wait makes exactly the one commit it
started, returning as soon as the flush does.

<a name="chunk-file-tests-timer"></a><sub>[`tests/file_journal.rs`](../../crates/x0k-journal/tests/file_journal.rs) · `#file-tests-timer`</sub>

```rust {#file-tests-timer file="tests/file_journal.rs"}

#[test]
fn a_wait_starts_a_commit_and_never_waits_on_a_timer() {
    let scratch = Scratch::new("timer");
    let alice = CogId::new("alice");
    let journal = FileJournal::open(scratch.journal()).unwrap();
    append(&journal, &alice, "eff", "idle");
    std::thread::sleep(Duration::from_millis(300));
    assert_eq!((journal.commits(), journal.durable(&alice)), (1, None), "no commit while nobody waits");
    let mut slowest = Duration::ZERO;
    for round in 0..20u64 {
        let position = append(&journal, &alice, "eff", &format!("round {round}"));
        let started = Instant::now();
        journal.wait_durable(&alice, position).unwrap();
        slowest = slowest.max(started.elapsed());
        assert_eq!(journal.commits(), 2 + round, "each wait made one commit");
        assert_eq!(journal.durable(&alice), Some(position));
    }
    assert!(slowest < Duration::from_secs(2), "a wait returns when its flush does ({slowest:?})");
}
```

A power loss after the last commit leaves the committed prefix and a torn
record. A reader ends the chain at the torn record in memory and writes
nothing; the writer cuts it off before appending, and resumes from the
durable prefix. Damage anywhere before the final record is not a crash
boundary, and the journal refuses to open.

<a name="chunk-file-tests-torn"></a><sub>[`tests/file_journal.rs`](../../crates/x0k-journal/tests/file_journal.rs) · `#file-tests-torn`</sub>

```rust {#file-tests-torn file="tests/file_journal.rs"}

#[test]
fn a_torn_final_line_is_the_crash_boundary_and_damage_before_it_refuses() {
    let scratch = Scratch::new("torn");
    let alice = CogId::new("alice");
    let journal = FileJournal::open(scratch.journal()).unwrap();
    append(&journal, &alice, "eff", "publish");
    let durable = append(&journal, &alice, "eff_result", "published");
    journal.wait_durable(&alice, durable).unwrap();
    let kept = journal.committed_bytes();
    append(&journal, &alice, "eff", "clock");
    append(&journal, &alice, "eff_result", "12:00");
    drop(journal);
    lose_power(&scratch.journal(), kept, 11);
    let on_disk = std::fs::metadata(scratch.journal()).unwrap().len();

    let read = FileJournal::read_existing(scratch.journal()).unwrap();
    assert_eq!(read.iter().map(|row| row.row.body.as_str()).collect::<Vec<_>>(), ["publish", "published"]);
    assert_eq!(std::fs::metadata(scratch.journal()).unwrap().len(), on_disk, "a reader never writes");

    let reopened = FileJournal::open(scratch.journal()).unwrap();
    assert_eq!(std::fs::metadata(scratch.journal()).unwrap().len(), kept, "the writer cut the torn tail");
    assert_eq!(reopened.durable(&alice), Some(1));
    assert_eq!(append(&reopened, &alice, "eff", "clock again"), 2, "it resumes from the durable prefix");
    reopened.verify(&alice).unwrap();
    drop(reopened);
    assert_eq!(bodies(&FileJournal::open(scratch.journal()).unwrap(), &alice),
        ["publish", "published", "clock again"]);

    let mut damaged = std::fs::read(scratch.journal()).unwrap();
    let at = damaged.iter().position(|byte| *byte == b'p').unwrap();
    damaged[at] = b'q';
    std::fs::write(scratch.journal(), damaged).unwrap();
    assert!(matches!(FileJournal::open(scratch.journal()), Err(Error::Corrupt { at: 0, .. })));
    assert!(matches!(FileJournal::read_existing(scratch.journal()), Err(Error::Corrupt { at: 0, .. })));
}
```

One flush makes rows of two executions durable: Alice's wait commits
Bob's row with hers.

<a name="chunk-file-tests-batch"></a><sub>[`tests/file_journal.rs`](../../crates/x0k-journal/tests/file_journal.rs) · `#file-tests-batch`</sub>

```rust {#file-tests-batch file="tests/file_journal.rs"}

#[test]
fn one_commit_makes_rows_of_two_cogs_durable() {
    let scratch = Scratch::new("batch");
    let (alice, bob) = (CogId::new("alice"), CogId::new("bob"));
    let journal = FileJournal::open(scratch.journal()).unwrap();
    append(&journal, &bob, "eff", "bob's ask");
    append(&journal, &bob, "eff", "bob's second ask");
    let publish = append(&journal, &alice, "eff", "publish");
    journal.wait_durable(&alice, publish).unwrap();
    assert_eq!(journal.commits(), 2);
    assert_eq!(journal.durable(&bob), Some(1), "Bob's rows rode Alice's commit");
    journal.wait_durable(&bob, 1).unwrap();
    assert_eq!(journal.commits(), 2, "a wait the last commit covers starts none");
    let ids = journal.executions().unwrap();
    assert_eq!(ids, [alice.clone(), bob.clone()]);
    let refused = journal.append(&alice, TextRow::new("eff", "stale"), &|head| {
        if head.next == 0 { Admission::Admit } else { Admission::Refuse(format!("my head was 0, not {}", head.next)) }
    });
    assert!(matches!(refused, Err(Error::Refused(_))));
    assert_eq!(bodies(&journal, &alice), ["publish"], "a refused append writes nothing");
}
```

The property: appenders on several threads, each its own execution, some
rows naming a row another execution appended earlier, some waiting on
their own rows. An observer polls every watermark throughout and finds
each one monotone; each wait returns with its row under the watermark.
Then the machine loses power at the last commit, and every row at or
under each execution's last watermark survives, with every row it names
in another execution: the watermark is after-closed. Seeds vary the
interleaving; no dependency, so the generator is a xorshift.

<a name="chunk-file-tests-property"></a><sub>[`tests/file_journal.rs`](../../crates/x0k-journal/tests/file_journal.rs) · `#file-tests-property`</sub>

```rust {#file-tests-property file="tests/file_journal.rs"}

/// A xorshift generator: the seeds pick the interleaving.
struct Seeded(u64);

impl Seeded {
    fn next(&mut self, below: u64) -> u64 {
        self.0 ^= self.0 << 13;
        self.0 ^= self.0 >> 7;
        self.0 ^= self.0 << 17;
        self.0 % below
    }
}

#[test]
fn concurrent_appenders_see_a_monotone_after_closed_watermark() {
    for seed in [0x9e37_79b9_7f4a_7c15_u64, 7, 1_000_003, 0xdead_beef, 42] {
        let scratch = Scratch::new("property");
        let journal = FileJournal::open(scratch.journal()).unwrap();
        let cog_ids: Vec<CogId> = (0..4).map(|n| CogId::new(format!("e{n}"))).collect();
        let appended: Mutex<Vec<(CogId, u64)>> = Mutex::new(Vec::new());
        let running = std::sync::atomic::AtomicBool::new(true);
        std::thread::scope(|threads| {
            let observer = threads.spawn(|| {
                let mut seen = vec![None; cog_ids.len()];
                while running.load(Ordering::SeqCst) {
                    for (cog_id, last) in cog_ids.iter().zip(seen.iter_mut()) {
                        let now = journal.durable(cog_id);
                        assert!(now >= *last, "{cog_id}'s watermark moved back from {last:?} to {now:?}");
                        *last = now;
                    }
                }
            });
            let appenders: Vec<_> = cog_ids.iter().enumerate().map(|(n, cog_id)| {
                let (journal, appended) = (&journal, &appended);
                threads.spawn(move || {
                    let mut random = Seeded(seed ^ ((n as u64 + 1) * 0x2545_f491_4f6c_dd1d));
                    for _ in 0..150 {
                        let named = {
                            let appended = appended.lock().unwrap();
                            (random.next(4) == 0 && !appended.is_empty())
                                .then(|| appended[random.next(appended.len() as u64) as usize].clone())
                        };
                        let body = named.map_or(String::new(), |(other, at)| format!("{other} {at}"));
                        let position = append(journal, cog_id, "input", &body);
                        appended.lock().unwrap().push((cog_id.clone(), position));
                        if random.next(8) == 0 {
                            journal.wait_durable(cog_id, position).unwrap();
                            assert!(journal.durable(cog_id) >= Some(position));
                        }
                    }
                })
            }).collect();
            for appender in appenders {
                appender.join().unwrap();
            }
            running.store(false, Ordering::SeqCst);
            observer.join().unwrap();
        });
        let watermarks: Vec<Option<u64>> = cog_ids.iter().map(|cog_id| journal.durable(cog_id)).collect();
        let kept = journal.committed_bytes();
        drop(journal);
        lose_power(&scratch.journal(), kept, 5);

        let survivors = FileJournal::open(scratch.journal()).unwrap();
        for (cog_id, watermark) in cog_ids.iter().zip(&watermarks) {
            let rows = survivors.read(cog_id, 0, u64::MAX).unwrap();
            assert!(watermark.is_none_or(|at| rows.len() as u64 > at),
                "seed {seed}: {cog_id} kept {} rows under a watermark of {watermark:?}", rows.len());
            for row in rows {
                if let Some((other, at)) = row.row.body.split_once(' ') {
                    let at: u64 = at.parse().unwrap();
                    assert!(survivors.read(&CogId::new(other), at, at).unwrap().len() == 1,
                        "seed {seed}: {cog_id}'s row {} survived without the row {other} {at} it names",
                        row.position);
                }
            }
        }
    }
}
```

### Rows of bytes

The machine's rows are canonical CBOR, bytes no text line could hold
as they are: newlines, tabs, zeros, bytes that are not UTF-8. They cross
the file as themselves, and read back the same after a reopen. Read as
text they are refused by the row, not mangled. A text row's body is kept
verbatim too, so a journal of JSON rows reads as one line per row.

<a name="chunk-file-tests-bytes"></a><sub>[`tests/file_journal.rs`](../../crates/x0k-journal/tests/file_journal.rs) · `#file-tests-bytes`</sub>

```rust {#file-tests-bytes file="tests/file_journal.rs"}

/// A body no text line could hold as it is.
fn awkward(n: u8) -> Vec<u8> {
    vec![0xa1, b'\n', n, 0, b'\t', 0xff, b'\n', 0]
}

fn append_bytes(journal: &FileJournal<ByteRow>, cog_id: &CogId, kind: &str, body: Vec<u8>) -> u64 {
    journal.append(cog_id, ByteRow::new(kind, body), &admit).expect("append").position
}

fn byte_bodies(journal: &FileJournal<ByteRow>, cog_id: &CogId) -> Vec<Vec<u8>> {
    journal.read(cog_id, 0, u64::MAX).expect("read").into_iter().map(|recorded| recorded.row.body).collect()
}

#[test]
fn a_byte_row_crosses_the_file_as_its_bytes() {
    let scratch = Scratch::new("bytes");
    let alice = CogId::new("alice");
    let journal = FileJournal::<ByteRow>::open_as(scratch.journal()).unwrap();
    let written: Vec<Vec<u8>> = (0..3).map(awkward).collect();
    for body in &written {
        append_bytes(&journal, &alice, "eff", body.clone());
    }
    assert_eq!(byte_bodies(&journal, &alice), written);
    journal.verify(&alice).unwrap();
    drop(journal);

    let reopened = FileJournal::<ByteRow>::open_as(scratch.journal()).unwrap();
    assert_eq!(byte_bodies(&reopened, &alice), written, "the bytes read back after a reopen");
    assert_eq!(FileJournal::<ByteRow>::read_existing_as(scratch.journal()).unwrap().len(), 3);
    drop(reopened);
    assert!(matches!(FileJournal::read_existing(scratch.journal()), Err(Error::Format { at: 0, .. })),
        "bytes read as text are refused by the row");

    let text = Scratch::new("text-records");
    let journal = FileJournal::open(text.journal()).unwrap();
    append(&journal, &alice, "eff", r#"{"ask": "publish\tnow"}"#);
    append(&journal, &alice, "eff_result", r#"{"ok": true}"#);
    drop(journal);
    let lines = std::fs::read_to_string(text.journal()).unwrap();
    assert_eq!(lines.lines().count(), 2, "a journal of JSON rows is one line per row");
    assert!(lines.contains(r#"{"ask": "publish\tnow"}"#), "a text body is kept verbatim, unescaped: {lines}");
}
```

A reader of some kinds makes rows of those kinds only. Bytes that are
not text, in rows of other kinds, refuse a reader of every row as text,
but not one that asks only for the text kinds: the rows it passes over
are never decoded. Each row it keeps holds its cursor in the whole
store. A changed byte in a row it passes over still refuses it, since the
chain is verified over every record.

<a name="chunk-file-tests-kinds"></a><sub>[`tests/file_journal.rs`](../../crates/x0k-journal/tests/file_journal.rs) · `#file-tests-kinds`</sub>

```rust {#file-tests-kinds file="tests/file_journal.rs"}

#[test]
fn a_reader_of_some_kinds_decodes_only_those_each_at_its_own_cursor() {
    let scratch = Scratch::new("kinds");
    let alice = CogId::new("alice");
    let journal = FileJournal::<ByteRow>::open_as(scratch.journal()).unwrap();
    let first = append_bytes(&journal, &alice, "eff", awkward(1));
    journal.wait_durable(&alice, first).unwrap();
    let first_end = journal.committed_bytes() as usize;
    append_bytes(&journal, &alice, "note", b"kept".to_vec());
    append_bytes(&journal, &alice, "eff", awkward(2));
    append_bytes(&journal, &alice, "end", b"ended".to_vec());
    drop(journal);

    assert!(matches!(FileJournal::read_existing(scratch.journal()), Err(Error::Format { at: 0, .. })),
        "every row read as text refuses at the first that is not text");
    let kept = FileJournal::<TextRow>::read_existing_kinds_as(scratch.journal(), &["note", "end"]).unwrap();
    assert_eq!(kept.iter().map(|recorded| (recorded.seq, recorded.position, recorded.row.body.as_str()))
        .collect::<Vec<_>>(), [(1, 1, "kept"), (3, 3, "ended")],
        "the rows of the kinds asked for, at their own cursors; the others were never decoded");

    let mut damaged = std::fs::read(scratch.journal()).unwrap();
    damaged[first_end - 2] ^= 1;
    std::fs::write(scratch.journal(), &damaged).unwrap();
    let refused = FileJournal::<TextRow>::read_existing_kinds_as(scratch.journal(), &["note"]).err();
    assert!(matches!(&refused, Some(Error::Corrupt { at: 0, .. })),
        "a changed byte in a row passed over refuses the reader: {refused:?}");
}
```

A machine crash can tear a record inside its body, after a newline the
body holds. A framing that ended a record at a newline would take the
part before it for a whole row; the length says the record runs on, so
it is the torn tail, and the store resumes from the record before it.

<a name="chunk-file-tests-torn-bytes"></a><sub>[`tests/file_journal.rs`](../../crates/x0k-journal/tests/file_journal.rs) · `#file-tests-torn-bytes`</sub>

```rust {#file-tests-torn-bytes file="tests/file_journal.rs"}

#[test]
fn a_record_torn_inside_a_body_that_holds_a_newline_is_the_crash_boundary() {
    let scratch = Scratch::new("torn-bytes");
    let alice = CogId::new("alice");
    let journal = FileJournal::<ByteRow>::open_as(scratch.journal()).unwrap();
    let durable = append_bytes(&journal, &alice, "eff", awkward(1));
    journal.wait_durable(&alice, durable).unwrap();
    let kept = journal.committed_bytes();
    append_bytes(&journal, &alice, "eff_result", awkward(2));
    drop(journal);
    let bytes = std::fs::read(scratch.journal()).unwrap();
    let body = bytes[kept as usize..].iter().enumerate().filter(|(_, byte)| **byte == b'\t').nth(5)
        .map(|(at, _)| at + 1).unwrap();
    assert_eq!(bytes[kept as usize + body + 1], b'\n', "the body's own newline");
    lose_power(&scratch.journal(), kept, body + 2);

    let read = FileJournal::<ByteRow>::read_existing_as(scratch.journal()).unwrap();
    assert_eq!(read.iter().map(|row| row.row.body.clone()).collect::<Vec<_>>(), [awkward(1)]);
    let reopened = FileJournal::<ByteRow>::open_as(scratch.journal()).unwrap();
    assert_eq!(std::fs::metadata(scratch.journal()).unwrap().len(), kept, "the writer cut the torn record");
    assert_eq!(reopened.durable(&alice), Some(0));
    assert_eq!(append_bytes(&reopened, &alice, "eff_result", awkward(3)), 1, "it resumes from the durable prefix");
    reopened.verify(&alice).unwrap();
}
```

A record's hash covers its body's bytes. One byte changed in any whole
record, the final one included, refuses the journal by that record's
cursor; a record the length cannot reach is the only tail a reader
forgives.

<a name="chunk-file-tests-hash"></a><sub>[`tests/file_journal.rs`](../../crates/x0k-journal/tests/file_journal.rs) · `#file-tests-hash`</sub>

```rust {#file-tests-hash file="tests/file_journal.rs"}

#[test]
fn a_changed_byte_in_any_whole_record_refuses_the_journal_by_its_hash() {
    let scratch = Scratch::new("hash");
    let alice = CogId::new("alice");
    let journal = FileJournal::<ByteRow>::open_as(scratch.journal()).unwrap();
    let mut ends = Vec::new();
    for n in 0..3 {
        let position = append_bytes(&journal, &alice, "eff", awkward(n));
        journal.wait_durable(&alice, position).unwrap();
        ends.push(journal.committed_bytes() as usize);
    }
    drop(journal);
    let whole = std::fs::read(scratch.journal()).unwrap();
    for (at, end) in ends.iter().enumerate() {
        let mut damaged = whole.clone();
        damaged[end - 2] ^= 1;
        std::fs::write(scratch.journal(), &damaged).unwrap();
        let refused = FileJournal::<ByteRow>::open_as(scratch.journal()).err();
        assert!(matches!(&refused, Some(Error::Corrupt { at: row, reason }) if *row == at as u64 && reason.contains("digest")),
            "a changed byte in record {at}: {refused:?}");
        assert_eq!(std::fs::read(scratch.journal()).unwrap(), damaged, "a refused open writes nothing");
    }
}
```

A journal of the earlier text lines is refused by name, not read and
not cut back.

<a name="chunk-file-tests-old"></a><sub>[`tests/file_journal.rs`](../../crates/x0k-journal/tests/file_journal.rs) · `#file-tests-old`</sub>

```rust {#file-tests-old file="tests/file_journal.rs"}

#[test]
fn a_journal_of_the_earlier_text_lines_is_refused_by_name() {
    let scratch = Scratch::new("old");
    let digest = "0".repeat(64);
    let old = format!("0\talice\teff\tgenesis\t{digest}\t7573a1\n1\talice\teff_result\t{digest}\t{digest}\t6f6b\n");
    std::fs::write(scratch.journal(), &old).unwrap();
    for refused in [FileJournal::<ByteRow>::open_as(scratch.journal()).err(),
        FileJournal::<ByteRow>::read_existing_as(scratch.journal()).err()] {
        assert!(matches!(&refused, Some(Error::Format { at: 0, fault: FormatFault::TextLines })), "{refused:?}");
    }
    assert_eq!(std::fs::read_to_string(scratch.journal()).unwrap(), old, "the old journal is left as it was");
}
```

A process killed in the middle of a run loses nothing it appended. The
test binary runs itself as the child: it appends rows of bytes, commits
nothing, says so and waits, and the parent kills it. The writer that
reopens the journal holds every row, and commits them before it reports
them durable.

<a name="chunk-file-tests-killed-bytes"></a><sub>[`tests/file_journal.rs`](../../crates/x0k-journal/tests/file_journal.rs) · `#file-tests-killed-bytes`</sub>

```rust {#file-tests-killed-bytes file="tests/file_journal.rs"}

/// Names the journal a child run of this test appends to before it is killed.
const KILLED_CHILD: &str = "X0K_JOURNAL_KILLED_CHILD";

#[test]
fn a_killed_process_loses_no_appended_byte_row() {
    use std::io::BufRead;
    use std::process::{Command, Stdio};
    let alice = CogId::new("alice");
    if let Ok(path) = std::env::var(KILLED_CHILD) {
        let journal = FileJournal::<ByteRow>::open_as(path).unwrap();
        for n in 0..4 {
            append_bytes(&journal, &alice, "eff", awkward(n));
        }
        println!("appended");
        loop {
            std::thread::park();
        }
    }
    let scratch = Scratch::new("killed-bytes");
    let mut child = Command::new(std::env::current_exe().unwrap())
        .args(["--exact", "a_killed_process_loses_no_appended_byte_row", "--nocapture", "--test-threads", "1"])
        .env(KILLED_CHILD, scratch.journal()).stdout(Stdio::piped()).stderr(Stdio::null()).spawn().unwrap();
    let said = std::io::BufReader::new(child.stdout.take().unwrap()).lines().map_while(std::result::Result::ok)
        .find(|line| line.contains("appended"));
    assert!(said.is_some(), "the child appended before it was killed");
    child.kill().unwrap();
    assert!(!child.wait().unwrap().success(), "the child died by the kill");

    let reopened = FileJournal::<ByteRow>::open_as(scratch.journal()).unwrap();
    assert_eq!(byte_bodies(&reopened, &alice), (0..4).map(awkward).collect::<Vec<_>>());
    assert_eq!(reopened.durable(&alice), Some(3), "the reopened writer committed what the killed one left");
    reopened.verify(&alice).unwrap();
}
```

### What an open writer holds

An open writer holds, of each row, only where its record begins in the
file, not the record. A row's kind, body and links are read back from the
file when a reader asks for that row, so what the writer holds grows by a
few cursors and a digest a row, not by the rows' bytes. The test writes a journal of
10,000 rows of a few hundred bytes each, reopens it as its writer, and
counts the bytes allocated while it is open with a counting allocator, in
a test binary of its own so no other test allocates meanwhile. The bound
is 96 bytes a row and 64 KiB besides: a row costs the writer two cursors
of 8 bytes (where its record begins, and its place in its execution's
chain) and its 32-byte link digest, each in a vector that may hold more
than it uses as it grows, and the
allowance covers each execution's own chain and the store's handles. A
writer that held each row's record would hold about the file's size,
more than 3 MB here. The rows the writer reads back, after the reopen and
after appends of its own, are the rows a reader of the whole file reads.

<a name="chunk-file-tests-resident"></a><sub>[`tests/resident_rows.rs`](../../crates/x0k-journal/tests/resident_rows.rs) · `#file-tests-resident`</sub>

```rust {#file-tests-resident file="tests/resident_rows.rs"}
//! An open writer holds where each row's record lies in the file, not the
//! record (`corpora/x0k/implementation/plan-vm/journal.md`, "What an open
//! writer holds").

use std::alloc::{GlobalAlloc, Layout, System};
use std::path::PathBuf;
use std::sync::atomic::{AtomicUsize, Ordering};

use x0k_journal::{Admission, CogId, FileJournal, JournalStore, Recorded, TextRow};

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

const COGS: usize = 10;
const ROWS: usize = 10_000;
/// What the writer may hold a row: its record's offset, its link digest
/// and its chain's cursor, with room for each list's growth.
const PER_ROW: usize = 96;
/// What the writer may hold besides its rows.
const ALLOWANCE: usize = 64 * 1024;

fn admitted(_: &x0k_journal::Head<'_>) -> Admission {
    Admission::Admit
}

fn cog(n: usize) -> CogId {
    CogId::new(format!("cog-{}", n % COGS))
}

/// A row of a few hundred bytes, as a JSON runtime writes one.
fn row(n: usize) -> TextRow {
    TextRow::new("input", format!(r#"{{"n": {n}, "text": "{}"}}"#, "m".repeat(300)))
}

/// A scratch directory, removed when the test is done with it.
struct Scratch(PathBuf);

impl Drop for Scratch {
    fn drop(&mut self) {
        let _ = std::fs::remove_dir_all(&self.0);
    }
}

/// `cog_id`'s rows as a reader of the whole file reads them.
fn on_disk(path: &std::path::Path, cog_id: &CogId) -> Vec<Recorded<TextRow>> {
    FileJournal::<TextRow>::read_existing_as(path).expect("the file reads").into_iter()
        .filter(|recorded| recorded.execution == *cog_id).collect()
}

/// The writer reads each execution's rows, by position and by cursor, as
/// a reader of the whole file reads them.
fn reads_as_the_file(journal: &FileJournal<TextRow>, path: &std::path::Path) {
    for n in 0..COGS {
        let cog_id = cog(n);
        let expected = on_disk(path, &cog_id);
        assert_eq!(journal.read(&cog_id, 0, u64::MAX).expect("read"), expected, "{cog_id} by position");
        let middle = &expected[expected.len() / 2..expected.len() - 1];
        assert_eq!(journal.read(&cog_id, middle[0].position, middle[middle.len() - 1].position).expect("read"),
            middle, "{cog_id}'s middle rows by position");
        assert_eq!(journal.read_cursors(&cog_id, middle[0].seq, middle[middle.len() - 1].seq).expect("read"),
            middle, "{cog_id}'s middle rows by cursor");
    }
}

#[test]
fn an_open_writer_holds_a_few_cursors_a_row_not_its_rows() {
    let scratch = Scratch(std::env::temp_dir().join(format!("x0k-journal-resident-{}", std::process::id())));
    let _ = std::fs::remove_dir_all(&scratch.0);
    let path = scratch.0.join("journal");
    let journal = FileJournal::<TextRow>::open_as(&path).expect("the journal opens");
    for n in 0..ROWS {
        journal.append(&cog(n), row(n), &admitted).expect("appended");
    }
    journal.commit().expect("committed");
    drop(journal);
    let file = std::fs::metadata(&path).expect("the file").len() as usize;

    let before = LIVE.load(Ordering::Relaxed);
    let journal = FileJournal::<TextRow>::open_as(&path).expect("the journal reopens");
    let held = LIVE.load(Ordering::Relaxed).saturating_sub(before);
    assert!(held <= PER_ROW * ROWS + ALLOWANCE,
        "the open writer holds {held} bytes for {ROWS} rows in a file of {file} bytes");

    reads_as_the_file(&journal, &path);
    for n in ROWS..ROWS + 3 * COGS {
        journal.append(&cog(n), row(n), &admitted).expect("appended");
    }
    reads_as_the_file(&journal, &path);
}
```
