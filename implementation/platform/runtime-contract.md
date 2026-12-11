# x0k-runtime-contract: the host contract every runtime implements

```turtle folio:document
implementation:platform\/runtime-contract a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "x0k-runtime-contract: the semantic host contract as a crate. An operation is named interface/op and declares, in one place, its side-effect class, how it recovers and its durability class; a grant is exact operation ids under a ceiling; a request and its answer carry values of one data model (JSON's, with integers of any size, plus bytes and references); one dispatch checks the grant, then routes to whatever a host bound, and answers with the binding it used. Every host implements the one trait and passes the one conformance suite, so replacing a host is replacing what stands behind the trait." ;
    x0k:concerns "host-interface", "edges", "grants", "dispatch", "capabilities", "values", "conformance" ;
    x0k:cites implementation:plan-vm\/journal,
        implementation:plan-vm\/edge-abi,
        implementation:plan-vm\/vm-host ;
    x0k:constrainedBy architecture:cell-substrate,
        architecture:effect-identity,
        architecture:plan-vm-public-surface,
        architecture:machine-of-cogs ;
    x0k:motivatedBy intent:2fce7dbc-43bd-4bfb-b032-4b537dcf6978 ;
    x0k:realizes architecture:core-and-edges ;
    folio:tangleCrate "crates/x0k-runtime-contract" ;
    folio:tangleRoot "src/lib.rs" .
```

Three hosts in this repository answer "handle this effect for that
program". `vm_host` binds an effect a PLAN program requests to an edge.
The daemon's cell dispatch mounts a service edge and admits a cell's call
against its manifest. The shell's fold admits a surface's `call` against
the grant the surface declared and dials the tool. Each has its own
types for the request, the grant and the refusal. They agree only on the
spelling of an operation and on five words for how much an operation
changes.

`x0k:architecture/core-and-edges` decides that this is one thing: "A
program's effect requests use one typed vocabulary and pass through one
dispatcher. The dispatcher checks the caller's authority and routes each
request to the bound edge." This crate is that vocabulary and that
dispatcher, with nothing behind them. The crate is named for who implements it: every runtime, PLAN, WASM or native, that hosts a program. The decision calls what it holds the host contract, and this chapter does too. A host keeps its own way of
running programs and of reaching edges, and implements one trait.
Whatever passes the conformance suite here is a host, so moving a
program from one host to another, or replacing a host with the shared
runtime, changes what stands behind the trait and nothing a program or
an edge can see.

Alice grants a surface one read and asks for two things:

```text
grant:    grove/list_seeds, ceiling read_only
dispatch  grove/list_seeds {}        -> the edge's answer, and the binding that gave it
dispatch  grove/plant_seed {..}      -> refused: not granted, the edge never ran
```

## The contract

- **An operation is `interface/op`**, both parts non-empty, no other
  slash. The interface is the one the operation is bound under, so a
  program's own name for an effect is resolved by its binding and never
  stated by the program. That spelling is the id everywhere: in a grant,
  a binding table, a journal row.
- **An operation declares three things in one place**: its side-effect
  class (how hard the effect is to take back), its recovery declaration
  (what an attempt with no outcome means) and its durability class
  (whether it waits for its journal row). A declaration that contradicts
  itself cannot be made.
- **A grant is operation ids and command scopes under a ceiling.** It
  admits a request whose operation it names, exactly or under a
  capability command (`/service/<interface>/<op>`, covered by prefix, as
  an owner's admission declares scopes), and whose side-effect class is
  at or under the ceiling. It grants nothing by default, and nothing a
  scope does not cover.
- **`dispatch` checks in one order**: the grant's names, then whether
  the host has bound the operation, then the ceiling. A caller whose
  grant does not name an operation learns nothing about whether a host
  binds it.
- **Values are one data model.** A request's argument and an answer's
  value are JSON's data (null, booleans, numbers with integers of any
  size, text, lists and maps) plus bytes and references. No runtime's
  own representation crosses, and a value the receiver cannot represent
  is refused, never rounded or truncated.
- **An answer says which binding gave it.** The binding to a chosen
  artifact belongs to the host's bound operation, not to the request,
  and comes back with every answer so a journaling host records it. A
  recovery names the recorded binding; a host that cannot bind that
  exact artifact refuses.
- **A refusal says which rule refused**, as a type. An edge that ran
  and failed is a different failure, and says how far it got: refused
  (nothing done), not performed (safe to ask again) or outcome unknown
  (it began).
- **An effect may answer later.** A host answers a started request
  ready or pending with a handle, and settles the handle under the
  caller's grant as it then stands.
- **Independent effects may be asked together.** A batch admits each
  request on its own at its own position, answers each in its own slot
  and order, and resumes its caller on all of them or on the first; only
  observations that change nothing outside the machine run alongside
  others.
- **A grant bounds more than operations**: a session budget per unit,
  where the work may be routed, and what one invocation may read. A
  program bound to an operation runs under its caller's grant narrowed by
  its own, and only once an admission names it.
- **A read is admitted against the read set.** A host names the scopes a
  request reads; admission refuses a scope the grant's read set does not
  cover, and the admitted read set rides the request to the edge, which
  reads under it and under no set of its own.
- **The disclosure rung is the dispatcher's.** A request carries the rung
  its execution stands at, filled in by the host that dispatches it,
  never stated by the program; an edge that sends data off the machine
  holds the request to it.
- **A directory is a root handle.** An edge that touches files takes a
  root handle and paths relative to it, never a path of its own; a handle
  is minted by the owner that made the directory or granted by the
  assembly, and only narrows.

What the contract leaves to a host: how a program is run, what a value
looks like inside it, whether a request is journaled, and how an edge is
reached (`x0k:implementation/plan-vm/edge-abi` for a native library).

<a name="chunk-manifest"></a><sub>[`Cargo.toml`](../../crates/x0k-runtime-contract/Cargo.toml) · `#manifest`</sub>

```toml {#manifest file="Cargo.toml"}
[package]
name = "x0k-runtime-contract"
version = "0.1.0"
edition = { workspace = true }
license = "MIT"
description = "The semantic host contract: an operation id, its declaration (side-effect class, recovery, durability class), a grant of exact ids under a ceiling, the value model a request and its answer carry, one dispatcher every host implements, and the conformance suite that says a host is one."
repository = "https://github.com/0k-dot-computer/x0k-haliwell"
readme = "../../README.md"
keywords = ["haliwell", "wasm", "wasmtime", "capabilities", "sandbox"]

[dependencies]
serde = { version = "1", default-features = false, features = ["derive", "alloc"] }
# JSON is one face's spelling of a value.
serde_json = "1"
# The data model, its canonical CBOR spelling and its shapes, re-exported.
x0k-datum = { path = "../x0k-datum", version = "0.1.0" }
# The side-effect class, whose home is the operation wire, re-exported.
x0k-operation-wire = { path = "../x0k-operation-wire", default-features = false , version = "0.1.0" }
```

## An operation

<a name="chunk-contract-operation"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-operation`</sub>

```rust {#contract-operation}
//! The semantic host contract: one operation vocabulary, one grant and one
//! dispatcher, which every host implements.
//!
//! `@generated` from `corpora/x0k/implementation/platform/runtime-contract.md`.

use serde::{Deserialize, Serialize};
use std::collections::BTreeMap;
use std::fmt;
use std::path::{Component, Path, PathBuf};
use std::str::FromStr;
use std::sync::Arc;

/// An operation's name: `interface/op`, the interface being the one the
/// operation is bound under.
#[derive(Clone, Debug, PartialEq, Eq, PartialOrd, Ord, Hash, Serialize, Deserialize)]
#[serde(try_from = "String", into = "String")]
pub struct OperationId {
    interface: String,
    op: String,
}

/// Why a string is not an operation id.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct NotAnOperation(pub String);

impl fmt::Display for NotAnOperation {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{:?} is not an operation id: it is interface/op, both parts non-empty", self.0)
    }
}

impl std::error::Error for NotAnOperation {}

impl OperationId {
    /// The operation `op` of `interface`.
    pub fn new(interface: &str, op: &str) -> Result<OperationId, NotAnOperation> {
        let whole = |part: &str| !part.is_empty() && !part.contains('/') && part.trim() == part;
        if whole(interface) && whole(op) {
            Ok(OperationId { interface: interface.to_string(), op: op.to_string() })
        } else {
            Err(NotAnOperation(format!("{interface}/{op}")))
        }
    }

    /// The operation `spelled` names, as `interface/op`. One leading slash
    /// is allowed, the form a capability path writes.
    pub fn parse(spelled: &str) -> Result<OperationId, NotAnOperation> {
        let bare = spelled.strip_prefix('/').unwrap_or(spelled);
        match bare.split_once('/') {
            Some((interface, op)) => {
                OperationId::new(interface, op).map_err(|_| NotAnOperation(spelled.to_string()))
            }
            None => Err(NotAnOperation(spelled.to_string())),
        }
    }

    pub fn interface(&self) -> &str {
        &self.interface
    }

    pub fn op(&self) -> &str {
        &self.op
    }

    /// This operation as the capability command a grant's scope covers:
    /// `/service/<interface>/<op>`.
    pub fn command(&self) -> String {
        format!("{SERVICE_COMMAND}/{}/{}", self.interface, self.op)
    }

    /// The operation a capability command `/service/<interface>/<op>` names.
    pub fn from_command(command: &str) -> Result<OperationId, NotAnOperation> {
        let named = command.strip_prefix(SERVICE_COMMAND).and_then(|rest| rest.strip_prefix('/'));
        let parts = named.and_then(|rest| rest.split_once('/'));
        parts.ok_or_else(|| NotAnOperation(command.to_string()))
            .and_then(|(interface, op)| OperationId::new(interface, op).map_err(|_| NotAnOperation(command.to_string())))
    }
}

/// The command every service operation is spelled under in a grant's
/// scopes: `interface/op` is `/service/interface/op`.
pub const SERVICE_COMMAND: &str = "/service";

/// Whether the command `scope` covers `command`: the root `/` covers every
/// command; any other scope covers itself and every command under it past
/// a `/`.
pub fn command_covers(scope: &str, command: &str) -> bool {
    let scope = scope.strip_suffix('/').unwrap_or(scope);
    scope.is_empty() || command == scope || command.strip_prefix(scope).is_some_and(|rest| rest.starts_with('/'))
}

impl fmt::Display for OperationId {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{}/{}", self.interface, self.op)
    }
}

impl TryFrom<String> for OperationId {
    type Error = NotAnOperation;

    fn try_from(spelled: String) -> Result<OperationId, NotAnOperation> {
        OperationId::parse(&spelled)
    }
}

impl From<OperationId> for String {
    fn from(id: OperationId) -> String {
        id.to_string()
    }
}
```

## What an operation declares

An operation says three things about itself, and a host reads all three
from one declaration.

The **side-effect class** is the vocabulary every x0k tool already
declares (`#[x0k_meta(side_effect = …)]`), ordered by how hard the effect
is to take back. A grant's ceiling is one of these. Its home is
`x0k-operation-wire` (`x0k:implementation/sync/operation-wire-anywhere`):
every frame on the operation wire carries the class its call declares,
and a caller that speaks the wire needs the word and none of this
contract. The contract re-exports it, so `x0k_runtime_contract::EffectCeiling`
and `x0k_operation_wire::EffectCeiling` are one type. `x0k-surface-api`
re-exports it under the path it had there.

<a name="chunk-contract-class"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-class`</sub>

```rust {#contract-class}
pub use x0k_operation_wire::EffectCeiling;
```

The **recovery declaration** and the **durability class** are
`x0k:architecture/effect-identity` §3's. Recovery says what an attempt
with no recorded outcome means: an observation is asked again, and a
consequential effect is settled by its probe or parks. The durability
class says whether the effect waits for its journal row to be durable
before it is performed. It lived in `x0k-journal`, which re-exports it
under the path it had there.

<a name="chunk-contract-recovery"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-recovery`</sub>

```rust {#contract-recovery}
/// What an attempt with no recorded outcome means (`effect-identity` §3).
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub enum Recovery {
    /// Asking again changes nothing in the world beyond cost: recorded
    /// unknown and asked once more as a new attempt.
    Observation,
    /// The world may keep evidence of it. With a probe, the probe settles
    /// an undecided attempt; with none, it parks until resolved.
    Consequential { probe: bool },
}

/// What a park means for an effect recovery cannot settle: one with no
/// probe, or whose probe could not say. Declared by the effect, never by
/// whoever asks it.
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum OnPark {
    /// Its path waits for an explicit resolution: a withdrawal, or a
    /// human. The default, so an effect someone must decide on is never
    /// answered by the machine.
    #[default]
    Wait,
    /// It is answered at once as failed, unknown: it may have acted, and
    /// nothing can say whether it did. For an effect whose path cannot
    /// wait, such as an agent turn a restart cut, whose session is gone.
    Unknown,
}

impl OnPark {
    pub fn is_wait(&self) -> bool {
        *self == OnPark::Wait
    }
}

/// What a machine crash that lost an effect's rows could leave behind, and
/// so whether the effect waits on its execution's watermark before it is
/// performed (`effect-identity` §3). Ordered by strength; the default,
/// for an effect that declares none, is [`DurabilityClass::WorldChanging`].
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, PartialOrd, Ord, Hash, Serialize, Deserialize)]
pub enum DurabilityClass {
    /// Touches nothing: an answer asked again after a crash is as good as
    /// the lost one (the clock, entropy, a store read, a pure lookup).
    ReadLocal,
    /// Touches only state on this machine that the execution's own replay
    /// writes back to the same value (a content-addressed blob, a cache).
    WriteLocal,
    /// Anything else: state outside the execution that something else can
    /// observe or keep. Waits until the watermark has passed its `eff` row.
    #[default]
    WorldChanging,
}

impl DurabilityClass {
    pub const ALL: [DurabilityClass; 3] =
        [DurabilityClass::ReadLocal, DurabilityClass::WriteLocal, DurabilityClass::WorldChanging];

    /// Whether an effect of this class waits for its `eff` row to be
    /// durable before it is performed.
    pub fn waits(self) -> bool {
        self == DurabilityClass::WorldChanging
    }

    /// The decision's spelling: `read-local`, `write-local`, `world-changing`.
    pub fn as_str(self) -> &'static str {
        match self {
            DurabilityClass::ReadLocal => "read-local",
            DurabilityClass::WriteLocal => "write-local",
            DurabilityClass::WorldChanging => "world-changing",
        }
    }
}

impl fmt::Display for DurabilityClass {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str(self.as_str())
    }
}

/// A class name the decision does not define.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct UnknownClass(pub String);

impl fmt::Display for UnknownClass {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{:?} is not a durability class (read-local, write-local, world-changing)", self.0)
    }
}

impl std::error::Error for UnknownClass {}

impl FromStr for DurabilityClass {
    type Err = UnknownClass;

    fn from_str(name: &str) -> Result<Self, UnknownClass> {
        DurabilityClass::ALL.into_iter().find(|class| class.as_str() == name)
            .ok_or_else(|| UnknownClass(name.to_string()))
    }
}
```

The three are not independent, and a declaration that contradicts itself
is refused when it is made, which is when a host binds the operation. A
consequential effect is world-changing: only an observation may declare
a weaker durability. An operation that says it only reads is an
observation that touches nothing. A non-idempotent effect is never an
observation: recovery asks an observation left in flight again, which is
honest only where doing it twice is harmless, and an effect that cannot be
taken back recovers by its probe or parks. An external effect may be an
observation, opening or attaching to something that is there either way.

Beside the three classes, an operation may say what withdrawing one of its
requests means: cancelled, best effort or unknown
(`x0k:implementation/platform/runtime`, "Withdrawing and checking"). A
read that says nothing is cancelled when withdrawn, since it changes
nothing. An act that says nothing cannot be withdrawn.

A read may also say it is answered by reference. Its handler gives, with
each answer, a reference that reads the same answer again: a cursor at the
cut the read was made at, say. The machine records the reference and a
digest of the answer, never the answer, and on resume reads it again
through the handler (`x0k:implementation/platform/runtime`, "Answers
recorded as references"). Only a `read_only` operation may say so, because
reading it again must change nothing.

<a name="chunk-contract-declaration"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-declaration`</sub>

```rust {#contract-declaration}
/// What withdrawing a request of an operation means, declared beside its
/// classes (`operation-surface` §12).
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub enum Withdrawal {
    /// The handler stops it, and nothing happened.
    Cancelled,
    /// It may still complete; its late answer is recorded and never heard.
    BestEffort,
    /// How far it got cannot be known: it is surfaced to its owner and
    /// never asked again.
    Unknown,
}

impl Withdrawal {
    /// Its name, as rows and declarations spell it.
    pub fn as_str(self) -> &'static str {
        match self {
            Withdrawal::Cancelled => "cancelled",
            Withdrawal::BestEffort => "best_effort",
            Withdrawal::Unknown => "unknown",
        }
    }

    /// The withdrawal `name` spells, if any.
    pub fn of_str(name: &str) -> Option<Withdrawal> {
        [Withdrawal::Cancelled, Withdrawal::BestEffort, Withdrawal::Unknown].into_iter().find(|withdrawal| withdrawal.as_str() == name)
    }
}

/// What a bound operation declares about itself. Only consistent
/// declarations exist: one read back is checked as `new` checks it.
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(try_from = "SpelledDeclaration")]
pub struct Declaration {
    side_effect: EffectCeiling,
    recovery: Recovery,
    durability: DurabilityClass,
    /// What withdrawing it means, when it says.
    withdrawal: Option<Withdrawal>,
    /// Whether its answer is recorded as the reference its handler gives
    /// with it, and read again through that reference on resume.
    by_reference: bool,
    /// What a park means for it; spelled only where it is not `wait`.
    #[serde(default, skip_serializing_if = "OnPark::is_wait")]
    on_park: OnPark,
}

/// Why three classes do not make one declaration.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum Inconsistent {
    /// A consequential effect declared a durability weaker than
    /// world-changing.
    ConsequentialNotWorldChanging(DurabilityClass),
    /// A read-only operation declared itself consequential, or to touch
    /// more than nothing.
    ReadOnlyNotAnObservedRead,
    /// A non-idempotent effect declared itself an observation, which
    /// recovery would ask again.
    NonIdempotentObserved,
    /// An operation that is not `read_only` declared itself answered by
    /// reference.
    ByReferenceNotARead,
}

impl fmt::Display for Inconsistent {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Inconsistent::ConsequentialNotWorldChanging(class) => {
                write!(f, "a consequential effect is world-changing, and this one declares {class}")
            }
            Inconsistent::ReadOnlyNotAnObservedRead => {
                f.write_str("a read_only operation is an observation that is read-local")
            }
            Inconsistent::NonIdempotentObserved => {
                f.write_str("a non_idempotent effect is consequential: asking it again would do it twice")
            }
            Inconsistent::ByReferenceNotARead => {
                f.write_str("only a read_only operation is answered by reference: reading it again must change nothing")
            }
        }
    }
}

impl std::error::Error for Inconsistent {}

/// A declaration as it is read back, before it is checked.
#[derive(Deserialize)]
struct SpelledDeclaration {
    side_effect: EffectCeiling,
    recovery: Recovery,
    durability: DurabilityClass,
    withdrawal: Option<Withdrawal>,
    by_reference: bool,
    #[serde(default)]
    on_park: OnPark,
}

impl TryFrom<SpelledDeclaration> for Declaration {
    type Error = Inconsistent;

    fn try_from(spelled: SpelledDeclaration) -> Result<Declaration, Inconsistent> {
        let declared = Declaration::new(spelled.side_effect, spelled.recovery, spelled.durability)?;
        let declared = match spelled.withdrawal {
            Some(withdrawal) => declared.withdrawn_as(withdrawal),
            None => declared,
        };
        let declared = declared.parks_as(spelled.on_park);
        if spelled.by_reference { declared.answered_by_reference() } else { Ok(declared) }
    }
}

impl Declaration {
    /// The declaration with these three classes, when they agree.
    pub fn new(
        side_effect: EffectCeiling,
        recovery: Recovery,
        durability: DurabilityClass,
    ) -> Result<Declaration, Inconsistent> {
        if matches!(recovery, Recovery::Consequential { .. }) && durability != DurabilityClass::WorldChanging {
            return Err(Inconsistent::ConsequentialNotWorldChanging(durability));
        }
        if side_effect == EffectCeiling::ReadOnly
            && (recovery != Recovery::Observation || durability != DurabilityClass::ReadLocal)
        {
            return Err(Inconsistent::ReadOnlyNotAnObservedRead);
        }
        if side_effect == EffectCeiling::NonIdempotent && recovery == Recovery::Observation {
            return Err(Inconsistent::NonIdempotentObserved);
        }
        Ok(Declaration { side_effect, recovery, durability, withdrawal: None, by_reference: false, on_park: OnPark::Wait })
    }

    /// A read: `read_only`, an observation, read-local.
    pub const fn read() -> Declaration {
        Declaration {
            side_effect: EffectCeiling::ReadOnly,
            recovery: Recovery::Observation,
            durability: DurabilityClass::ReadLocal,
            withdrawal: None,
            by_reference: false,
            on_park: OnPark::Wait,
        }
    }

    /// This declaration, saying what withdrawing it means.
    pub fn withdrawn_as(self, withdrawal: Withdrawal) -> Declaration {
        Declaration { withdrawal: Some(withdrawal), ..self }
    }

    /// What withdrawing it means: as it says, or, for a read, which changes
    /// nothing, cancelled. `None` for an act that says nothing: it cannot
    /// be withdrawn.
    pub fn withdrawal(&self) -> Option<Withdrawal> {
        self.withdrawal.or((self.side_effect == EffectCeiling::ReadOnly).then_some(Withdrawal::Cancelled))
    }

    /// The withdrawal as declared, never derived: what a spelling of it
    /// records.
    pub fn declared_withdrawal(&self) -> Option<Withdrawal> {
        self.withdrawal
    }

    /// This declaration, its answer recorded as the reference its handler
    /// gives with it and read again through that reference on resume. Only
    /// a `read_only` operation is: reading it again changes nothing.
    pub fn answered_by_reference(self) -> Result<Declaration, Inconsistent> {
        if self.side_effect != EffectCeiling::ReadOnly {
            return Err(Inconsistent::ByReferenceNotARead);
        }
        Ok(Declaration { by_reference: true, ..self })
    }

    /// Whether its answer is recorded as a reference, never as itself.
    pub fn by_reference(&self) -> bool {
        self.by_reference
    }

    /// This declaration, its park meaning `on_park`.
    pub fn parks_as(self, on_park: OnPark) -> Declaration {
        Declaration { on_park, ..self }
    }

    /// What a park means for it.
    pub fn on_park(&self) -> OnPark {
        self.on_park
    }

    /// A consequential, world-changing effect of class `side_effect`,
    /// with a probe or without. `read_only` is refused.
    pub fn consequential(side_effect: EffectCeiling, probe: bool) -> Result<Declaration, Inconsistent> {
        Declaration::new(side_effect, Recovery::Consequential { probe }, DurabilityClass::WorldChanging)
    }

    pub fn side_effect(&self) -> EffectCeiling {
        self.side_effect
    }

    pub fn recovery(&self) -> Recovery {
        self.recovery
    }

    pub fn durability(&self) -> DurabilityClass {
        self.durability
    }

    /// Whether a host may perform this effect alongside others of a batch:
    /// an observation that changes nothing outside the machine. Every other
    /// effect of a batch runs in request order.
    pub fn overlaps(&self) -> bool {
        self.recovery == Recovery::Observation && self.durability != DurabilityClass::WorldChanging
    }
}
```

## The values that cross

A request's argument and an answer's value are a `Datum`, the data model of
`x0k-datum` (`x0k:implementation/platform/datum`): JSON's model with
integers of any size, bytes and references, with its one canonical spelling
in bytes (`cbor`) and the shapes a reader checks it against (`shape`)
beside it. The contract re-exports all three, so a host that names
`x0k_runtime_contract::Datum` and a publication that names
`x0k_datum::Datum` hold one type, and a crate that wants only the data
model depends on no contract.

<a name="chunk-contract-values"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-values`</sub>

```rust {#contract-values}
pub use x0k_datum::{arena, cbor, shape, Datum, Integer, Reference, Unrepresentable};
```

An input a program declares for a person to tune has a shape of its own,
the one its control is generated from, in its own chapter
(`x0k:implementation/platform/declared-inputs`): it lives beside the data
model so a face in a browser tab reads it as the REPL session does.

<a name="chunk-contract-input-mod"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-input-mod`</sub>

```rust {#contract-input-mod}
pub mod input;
```

## A grant, and what refuses

A grant says more than which operations and how hard. It carries a
budget for the whole session, per unit, which every request the session
makes counts against; limits per operation, per unit, on what one request
may state; where the work may be routed, how far from the caller and at
what cost; and the read set one invocation may read. Each is a bound,
never a permission of its own: an empty budget, no limit or an absent
constraint bounds nothing beyond the operations and the ceiling.

A grant is made by `Grant::of` and narrowed by its builders, never
written out field by field outside this crate, so a bound added here is
not a breaking change to anyone who makes one.

A grant names operations two ways, and both are one vocabulary. An exact
operation is `interface/op`. A scope is a capability command, the form
an owner's admission declares, and covers by prefix: `/service/gcal`
covers every operation of `gcal`, and `/` covers every operation. An
operation is the command `/service/<interface>/<op>`
(`OperationId::command`), so an admission's scopes become a grant
without listing the operations they cover.

<a name="chunk-contract-grant"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-grant`</sub>

```rust {#contract-grant}
/// What a caller may ask for: exact operations and command scopes under a
/// ceiling, a budget for its whole session, where its work may be routed,
/// and what one invocation may read.
#[derive(Clone, Debug, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[non_exhaustive]
pub struct Grant {
    pub operations: Vec<OperationId>,
    /// Capability commands, each covering every operation under it.
    #[serde(default)]
    pub commands: Vec<String>,
    pub ceiling: EffectCeiling,
    /// What all of a session's requests together may state, per unit.
    #[serde(default)]
    pub budget: Budget,
    /// What one request of each operation may state, per unit.
    #[serde(default)]
    pub limits: OperationLimits,
    /// How far from the caller, and at what cost, its work may run.
    #[serde(default)]
    pub route: RouteConstraints,
    /// What one invocation may read. `None` reads nothing, here and when
    /// two grants narrow; everything is the scope `/`.
    #[serde(default)]
    pub reads: Option<ReadSet>,
    /// Per command scope, the scopes an argument of every request under it
    /// must lie within: a predicate that only narrows. Left out of the
    /// serialized grant when it holds none, so a grant that names no
    /// argument spells as it did before arguments.
    #[serde(default, skip_serializing_if = "ArgumentScopes::is_empty")]
    pub arguments: ArgumentScopes,
}

impl Grant {
    /// `operations` under `ceiling`, with no other bound.
    pub fn of(operations: Vec<OperationId>, ceiling: EffectCeiling) -> Grant {
        Grant {
            operations,
            commands: Vec::new(),
            ceiling,
            budget: Budget::default(),
            limits: OperationLimits::default(),
            route: RouteConstraints::default(),
            reads: None,
            arguments: ArgumentScopes::default(),
        }
    }

    /// This grant, the argument `argument` of every request under
    /// `command` held within `scopes`.
    pub fn with_argument_scopes(mut self, command: &str, argument: &str, scopes: Vec<String>) -> Grant {
        self.arguments.0.entry(command.to_string()).or_default().insert(argument.to_string(), scopes);
        self
    }

    /// This grant, and every operation each of `commands` covers.
    pub fn with_commands(mut self, commands: Vec<String>) -> Grant {
        self.commands = commands;
        self
    }

    /// A grant of nothing.
    pub fn none() -> Grant {
        Grant::of(Vec::new(), EffectCeiling::ReadOnly)
    }

    /// This grant, its session held to `budget`.
    pub fn with_budget(mut self, budget: Budget) -> Grant {
        self.budget = budget;
        self
    }

    /// This grant, each request held to `limits`.
    pub fn with_limits(mut self, limits: OperationLimits) -> Grant {
        self.limits = limits;
        self
    }

    /// This grant, its work routed only within `route`.
    pub fn with_route(mut self, route: RouteConstraints) -> Grant {
        self.route = route;
        self
    }

    /// This grant, each invocation reading only within `reads`.
    pub fn with_reads(mut self, reads: ReadSet) -> Grant {
        self.reads = Some(reads);
        self
    }

    /// Whether this grant names `operation`, exactly or under a command.
    pub fn names(&self, operation: &OperationId) -> bool {
        self.operations.contains(operation) || self.covers_command(&operation.command())
    }

    /// Whether a command scope of this grant covers `command`.
    fn covers_command(&self, command: &str) -> bool {
        self.commands.iter().any(|scope| command_covers(scope, command))
    }
}
```

The budget counts what requests state, by unit, across a session. The
host keeps what has been spent; the budget only says whether one more
request fits.

<a name="chunk-contract-budget"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-budget`</sub>

```rust {#contract-budget}
/// A session's cumulative ceilings, per unit: `{"output_tokens": 200000}`.
/// What all of a session's requests state, summed, stays at or under each;
/// a unit with no entry is unbounded here.
#[derive(Clone, Debug, Default, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(transparent)]
pub struct Budget(pub BTreeMap<String, u64>);

/// A request whose stated units would carry its session past its budget.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct OverBudget {
    pub unit: String,
    pub spent: u64,
    pub stated: u64,
    pub budget: u64,
}

impl fmt::Display for OverBudget {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{} {} more would pass the session's budget of {} ({} spent)", self.stated, self.unit, self.budget, self.spent)
    }
}

impl std::error::Error for OverBudget {}

impl Budget {
    /// Hold what a request states, unit by unit, under what remains after
    /// `spent`: the first unit that would go past, when one would.
    pub fn admits<'a>(
        &self,
        spent: &BTreeMap<String, u64>,
        stated: impl IntoIterator<Item = (&'a str, u64)>,
    ) -> Result<(), OverBudget> {
        for (unit, stated) in stated {
            let Some(&budget) = self.0.get(unit) else { continue };
            let spent = spent.get(unit).copied().unwrap_or(0);
            if spent.saturating_add(stated) > budget {
                return Err(OverBudget { unit: unit.to_string(), spent, stated, budget });
            }
        }
        Ok(())
    }

    /// The tighter of two budgets, unit by unit.
    pub fn narrowed_by(&self, other: &Budget) -> Budget {
        let mut narrowed = self.0.clone();
        for (unit, &budget) in &other.0 {
            narrowed.entry(unit.clone()).and_modify(|mine| *mine = (*mine).min(budget)).or_insert(budget);
        }
        Budget(narrowed)
    }
}
```

Limits hold one request rather than a session: per operation, named by its
full id, and per unit, the most one request of it may state. A request
above one is refused, never clamped, and a host holds a request's stated
units to them before its edge is touched — the model edge's
`output_tokens` is the first unit held this way
(`x0k:implementation/malleable-runtime/model-edge`).

<a name="chunk-contract-limits"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-limits`</sub>

```rust {#contract-limits}
/// Ceilings a grant holds, per operation and per unit:
/// `{"model/complete": {"output_tokens": 4096}}`. An operation is named by its
/// full id, never a wildcard. A request that states more of a unit than its
/// operation's limit is refused, never clamped; a unit with no limit is
/// unbounded here.
#[derive(Clone, Debug, Default, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(transparent)]
pub struct OperationLimits(pub BTreeMap<String, BTreeMap<String, u64>>);

/// A request that states more of a unit than its operation's limit.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct OverLimit {
    pub operation: String,
    pub unit: String,
    pub stated: u64,
    pub limit: u64,
}

impl fmt::Display for OverLimit {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{} states {} {}, above its grant's limit {}", self.operation, self.unit, self.stated, self.limit)
    }
}

impl std::error::Error for OverLimit {}

impl OperationLimits {
    /// The limit on `unit` for `operation`, when the grant holds one.
    pub fn limit(&self, operation: &str, unit: &str) -> Option<u64> {
        self.0.get(operation).and_then(|units| units.get(unit)).copied()
    }

    /// Hold what a request of `operation` states, unit by unit, under the
    /// limits: the first unit stated above its limit, when one is.
    pub fn check<'a>(&self, operation: &str, stated: impl IntoIterator<Item = (&'a str, u64)>)
        -> Result<(), OverLimit> {
        for (unit, stated) in stated {
            if let Some(limit) = self.limit(operation, unit).filter(|limit| stated > *limit) {
                return Err(OverLimit { operation: operation.to_string(), unit: unit.to_string(), stated, limit });
            }
        }
        Ok(())
    }

    /// The tighter of two, operation by operation and unit by unit.
    pub fn narrowed_by(&self, other: &OperationLimits) -> OperationLimits {
        let mut narrowed = self.0.clone();
        for (operation, units) in &other.0 {
            let mine = narrowed.entry(operation.clone()).or_default();
            for (unit, &limit) in units {
                mine.entry(unit.clone()).and_modify(|held| *held = (*held).min(limit)).or_insert(limit);
            }
        }
        OperationLimits(narrowed)
    }
}
```

Route constraints name two orders, how far and how dear, and a grant
bounds each from above. A host that knows where a binding runs and what
it costs holds the binding to them.

<a name="chunk-contract-route"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-route`</sub>

```rust {#contract-route}
/// How far from the caller an operation may run, nearest first.
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord, Hash, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum Locality {
    /// On the caller's own node.
    ThisNode,
    /// On a node of the caller's own fleet.
    OwnFleet,
    /// On a node or service anywhere.
    Anywhere,
}

/// What running an operation may cost, cheapest first.
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord, Hash, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum CostClass {
    /// Nothing beyond the caller's own resources.
    Free,
    /// A metered provider's spend.
    Metered,
}

/// The farthest and the dearest a grant's work may be routed; `None` bounds
/// nothing on that axis.
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct RouteConstraints {
    #[serde(default)]
    pub locality: Option<Locality>,
    #[serde(default)]
    pub cost: Option<CostClass>,
}

impl RouteConstraints {
    /// Whether a binding running at `locality` for `cost` is within these.
    pub fn admits(&self, locality: Locality, cost: CostClass) -> bool {
        self.locality.is_none_or(|bound| locality <= bound) && self.cost.is_none_or(|bound| cost <= bound)
    }

    /// The tighter of two, axis by axis.
    pub fn narrowed_by(&self, other: &RouteConstraints) -> RouteConstraints {
        fn tighter<T: Ord + Copy>(a: Option<T>, b: Option<T>) -> Option<T> {
            match (a, b) {
                (Some(a), Some(b)) => Some(a.min(b)),
                (a, b) => a.or(b),
            }
        }
        RouteConstraints { locality: tighter(self.locality, other.locality), cost: tighter(self.cost, other.cost) }
    }
}
```

The read set is the scopes one invocation may read: a scope covers
itself and every path under it past a `/`, and the scope `/` covers
every path. A grant with no read set reads nothing: an absent set is
never read as an unbounded one, so narrowing with it gives none, and a
grant that may read everything says so with `/` (`ReadSet::everything`).
A host names the scopes a
request would read (`Dispatcher::reads_of`), and admission holds each to
the grant's set: a scope the set does not cover is refused, and so is
every scope under a grant that declares no read set, because a read is
admitted only where a grant says so. The set the request was admitted
under rides it to the edge (`Effect::reads`), so an edge that reads
holds itself to the invocation's set and keeps none of its own.

<a name="chunk-contract-reads"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-reads`</sub>

```rust {#contract-reads}
/// What one invocation may read: scopes, each covering itself and every
/// path under it past a `/`.
#[derive(Clone, Debug, Default, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(transparent)]
pub struct ReadSet(pub Vec<String>);

impl ReadSet {
    /// The scope that covers every path.
    pub const EVERYTHING: &'static str = "/";

    /// The set that reads everything.
    pub fn everything() -> ReadSet {
        ReadSet(vec![ReadSet::EVERYTHING.to_string()])
    }

    /// Whether `path` lies within a scope of this set.
    pub fn covers(&self, path: &str) -> bool {
        self.0.iter().any(|scope| {
            scope == ReadSet::EVERYTHING
                || path == scope
                || path.strip_prefix(scope.as_str()).is_some_and(|rest| rest.starts_with('/'))
        })
    }

    /// The scopes both sets cover: each scope of either that the other
    /// covers.
    pub fn narrowed_by(&self, other: &ReadSet) -> ReadSet {
        let mut scopes: Vec<String> = self.0.iter().filter(|scope| other.covers(scope)).cloned().collect();
        for scope in other.0.iter().filter(|scope| self.covers(scope)) {
            if !scopes.contains(scope) {
                scopes.push(scope.clone());
            }
        }
        ReadSet(scopes)
    }
}
```

Some operations act on a named thing a grant must bound too: the stream
a log appends to, the fact family a write lands in. One grant language
says that (`service-authorization` §3, "There is one grant language"),
not one allowlist per edge: a grant may carry, per command scope, the
scope prefixes an argument of every request under it must lie within
(under `/service/log`, the argument `stream` within `["mail/inbound"]`).
A scope covers a value by the command rule (`command_covers`): itself,
every value under it past a `/`, and `/` every value. This is the
decision's scope-prefix predicate; its equality, set and invoker
predicates are not built yet.

A host declares where each argument it bounds lies in a request's
argument (`Dispatcher::argument_places`): the log's `stream` is the
top-level field, or a settle's `entry.stream`; the process edge's
`command` is `declared/` and a declared id, or `argv` for raw argv. An
argument no place is declared for lies in the top-level text field of
its name. Admission holds the request to every entry of the grant whose
command covers the request's: each entry naming an argument must cover
the value the request gives it, and an argument an entry names but the
request omits fails it. An entry is a predicate, so it only narrows: a
grant whose entries name no argument of an operation bounds none of its
arguments.

The rule is in one place. `ArgumentPlaces::bounded` reads a request's
arguments and `ArgumentScopes::outside` checks them; the machine holds
each effect to its install's scopes through both at its boundary, before
any handler, reading each argument at the places the install carries
from its edge (`x0k:implementation/platform/runtime-adapters`). A scope
therefore refuses a request alike under admission and under the machine,
wherever in the request the edge keeps the argument.

Some operations answer about the bounded things rather than act on one:
the fs edge's `mounts` names the mounts a caller may work under. Such an
operation declares the argument's place `Within`: a request of it gives no
value, so neither check holds it to the scopes, and the host is handed the
scopes it was admitted under (`Effect::arguments`, filled in by `dispatch`
and `start` as `reads` is) to answer within. **What holds:** such an
answer names only values the caller's scopes admit, so a caller learns of
no mount, stream or command it could not name in a request of its own.
Checked by `an_operation_within_an_argument_is_admitted_and_handed_its_scopes`
here, and by the fs edge's `mounts` proof.

Other arguments come many to a request: each key of a map (the process
edge's environment) or each element of a list (the arguments a declared
command is given). Their places are `Keys` and `Each`, and a request gives
the argument once per key or element. **What holds:** every value a
request gives such an argument lies within the scopes, and a request that
gives none is admitted, since it asks for nothing the scope bounds; an
argument with one place must still be given. Checked by
`each_key_and_each_element_is_held_to_the_scopes`.

<a name="chunk-contract-arguments"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-arguments`</sub>

```rust {#contract-arguments}
/// Per command scope, the scopes each named argument of a request under
/// it must lie within: `{"/service/log": {"stream": ["mail"]}}`.
#[derive(Clone, Debug, Default, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(transparent)]
pub struct ArgumentScopes(pub BTreeMap<String, BTreeMap<String, Vec<String>>>);

impl ArgumentScopes {
    /// Whether no command names an argument.
    pub fn is_empty(&self) -> bool {
        self.0.is_empty()
    }

    /// The scope lists every entry covering `command` holds for
    /// `argument`.
    fn naming<'a>(&'a self, command: &'a str, argument: &'a str) -> impl Iterator<Item = &'a Vec<String>> + 'a {
        self.0
            .iter()
            .filter(move |(scope, _)| command_covers(scope, command))
            .filter_map(move |(_, arguments)| arguments.get(argument))
    }

    /// Whether `value`, given as `argument` of a request of `command`,
    /// lies within every entry covering `command` that names `argument`;
    /// an omitted value (`None`) lies within none.
    pub fn admits(&self, command: &str, argument: &str, value: Option<&str>) -> bool {
        self.naming(command, argument).all(|scopes| {
            value.is_some_and(|value| scopes.iter().any(|scope| command_covers(scope, value)))
        })
    }

    /// The arguments some entry covering `command` names.
    pub fn named(&self, command: &str) -> Vec<String> {
        let mut named: Vec<String> = self
            .0
            .iter()
            .filter(|(scope, _)| command_covers(scope, command))
            .flat_map(|(_, arguments)| arguments.keys().cloned())
            .collect();
        named.sort();
        named.dedup();
        named
    }

    /// The first argument these scopes refuse in a request of `command`
    /// that gives `bounded`, each `(argument, value)`, with the value it
    /// gives: one an entry covering `command` names whose value the entry
    /// does not cover, or which `bounded` omits (`None`). Every value
    /// `bounded` gives an argument is held; an `optional` argument it gives
    /// none is not. Admission and the machine's boundary hold a request to
    /// its scopes through this one check.
    pub fn outside(&self, command: &str, bounded: &[(String, String)], optional: &[String])
        -> Option<(String, Option<String>)> {
        self.named(command).into_iter().find_map(|argument| {
            let values: Vec<&String> = bounded.iter().filter(|(name, _)| *name == argument).map(|(_, value)| value).collect();
            if values.is_empty() {
                return (!optional.contains(&argument) && !self.admits(command, &argument, None)).then_some((argument, None));
            }
            let refused = values.into_iter().find(|value| !self.admits(command, &argument, Some(value)))?;
            Some((argument.clone(), Some(refused.clone())))
        })
    }

    /// What both admit: every entry of either, so each still holds, and
    /// where both name one argument under one command, the values both
    /// lists cover.
    pub fn narrowed_by(&self, other: &ArgumentScopes) -> ArgumentScopes {
        let mut narrowed = self.0.clone();
        for (command, arguments) in &other.0 {
            let held = narrowed.entry(command.clone()).or_default();
            for (argument, scopes) in arguments {
                let joined = match held.get(argument) {
                    Some(mine) => ArgumentScopes::both(mine, scopes),
                    None => scopes.clone(),
                };
                held.insert(argument.clone(), joined);
            }
        }
        ArgumentScopes(narrowed)
    }

    /// The values both lists cover: each scope of either that the other
    /// covers.
    fn both(mine: &[String], theirs: &[String]) -> Vec<String> {
        let covered = |scopes: &[String], scope: &str| scopes.iter().any(|by| command_covers(by, scope));
        let mut kept: Vec<String> = mine.iter().filter(|scope| covered(theirs, scope)).cloned().collect();
        for scope in theirs.iter().filter(|scope| covered(mine, scope)) {
            if !kept.contains(scope) {
                kept.push(scope.clone());
            }
        }
        kept
    }
}

/// Where an argument a grant may bound lies in a request's argument: the
/// text at a path of fields, or a value standing for whatever lies there.
#[derive(Clone, Debug, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum Place {
    /// `prefix`, then the text at `path`: the field `id` of `command`
    /// holding `true` is `declared/true` under the prefix `declared/`.
    Text { path: Vec<String>, prefix: String },
    /// `value`, when anything lies at `path`.
    Present { path: Vec<String>, value: String },
    /// Nowhere: the operation takes no value of the argument and answers
    /// only what the caller's scopes for it admit.
    Within,
    /// `prefix`, then each key of the map at `path`.
    Keys { path: Vec<String>, prefix: String },
    /// `prefix`, then each text element of the list at `path`.
    Each { path: Vec<String>, prefix: String },
}

impl Place {
    /// The text at `path`.
    pub fn text(path: &[&str]) -> Place {
        Place::Text { path: path.iter().map(|field| field.to_string()).collect(), prefix: String::new() }
    }

    /// `prefix`, then the text at `path`.
    pub fn prefixed(path: &[&str], prefix: &str) -> Place {
        Place::Text { path: path.iter().map(|field| field.to_string()).collect(), prefix: prefix.to_string() }
    }

    /// `value`, when anything lies at `path`.
    pub fn present(path: &[&str], value: &str) -> Place {
        Place::Present { path: path.iter().map(|field| field.to_string()).collect(), value: value.to_string() }
    }

    /// `prefix`, then each key of the map at `path`.
    pub fn keys(path: &[&str], prefix: &str) -> Place {
        Place::Keys { path: path.iter().map(|field| field.to_string()).collect(), prefix: prefix.to_string() }
    }

    /// `prefix`, then each text element of the list at `path`.
    pub fn each(path: &[&str], prefix: &str) -> Place {
        Place::Each { path: path.iter().map(|field| field.to_string()).collect(), prefix: prefix.to_string() }
    }

    /// Whether a request may give this place no value: one that gives
    /// many, or none.
    pub fn optional(&self) -> bool {
        matches!(self, Place::Within | Place::Keys { .. } | Place::Each { .. })
    }

    /// The values this place gives in `argument`: one at most for a text
    /// or a presence, one per key or element for many, none for `Within`.
    pub fn read(&self, argument: &Datum) -> Vec<String> {
        let at = |path: &[String]| path.iter().try_fold(argument, |within, field| match within {
            Datum::Map(fields) => fields.get(field),
            _ => None,
        });
        match self {
            Place::Text { path, prefix } => match at(path) {
                Some(Datum::Text(text)) => vec![format!("{prefix}{text}")],
                _ => Vec::new(),
            },
            Place::Present { path, value } => at(path).map(|_| value.clone()).into_iter().collect(),
            Place::Within => Vec::new(),
            Place::Keys { path, prefix } => match at(path) {
                Some(Datum::Map(fields)) => fields.keys().map(|key| format!("{prefix}{key}")).collect(),
                _ => Vec::new(),
            },
            Place::Each { path, prefix } => match at(path) {
                Some(Datum::List(items)) => items.iter().map(|item| match item {
                    Datum::Text(text) => format!("{prefix}{text}"),
                    other => format!("{prefix}{other:?}"),
                }).collect(),
                _ => Vec::new(),
            },
        }
    }
}

/// Per argument a grant may bound, the places it may lie in a request of
/// one operation, tried in order: `{"stream": [stream, entry.stream]}`.
/// An argument it names no place for lies in the top-level text field of
/// its name.
#[derive(Clone, Debug, Default, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(transparent)]
pub struct ArgumentPlaces(pub BTreeMap<String, Vec<Place>>);

impl ArgumentPlaces {
    /// These places, and `argument` lying in `places`, tried in order.
    pub fn with(mut self, argument: &str, places: Vec<Place>) -> ArgumentPlaces {
        self.0.insert(argument.to_string(), places);
        self
    }

    /// Whether no argument is given a place.
    pub fn is_empty(&self) -> bool {
        self.0.is_empty()
    }

    /// The arguments a request may give no value of: those the operation
    /// answers within, and those given once per key or element.
    pub fn optional(&self) -> Vec<String> {
        self.0.iter().filter(|(_, places)| places.iter().all(Place::optional) && !places.is_empty())
            .map(|(name, _)| name.clone()).collect()
    }

    /// The arguments `argument` gives, each `(argument, value)`: every
    /// top-level text field these places do not name, then each argument
    /// they name, valued at its first place that gives any, once per value. Admission and
    /// the machine's boundary read a request's bounded arguments through
    /// this one function, so a scope finds an argument where the edge
    /// does.
    pub fn bounded(&self, argument: &Datum) -> Vec<(String, String)> {
        let mut bounded: Vec<(String, String)> = match argument {
            Datum::Map(fields) => fields.iter().filter(|(name, _)| !self.0.contains_key(*name))
                .filter_map(|(name, value)| match value {
                    Datum::Text(value) => Some((name.clone(), value.clone())),
                    _ => None,
                })
                .collect(),
            _ => Vec::new(),
        };
        for (name, places) in &self.0 {
            let values = places.iter().map(|place| place.read(argument)).find(|values| !values.is_empty()).unwrap_or_default();
            bounded.extend(values.into_iter().map(|value| (name.clone(), value)));
        }
        bounded
    }
}
```

Two grants narrow to what both allow: the operations and scopes each
names that the other also names, the lower ceiling, and the tighter of
each bound. A read set narrows with an absent one to none, because an
absent one reads nothing. Argument scopes narrow by keeping every
entry of both, so every predicate of either still holds. A program a host runs on a
caller's behalf runs under exactly that, its own grant narrowed by the
caller's, so neither the program nor its caller reaches past the other.
A refusal names its rule. Three say why a host has no handler for an
operation, apart from not granted: unbound, nothing serves it; not
supplied, its supplier supplied nothing, naming it; conflicting, two
suppliers claimed it, naming both (`x0k:implementation/platform/handler-table`).

<a name="chunk-contract-narrow"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-narrow`</sub>

```rust {#contract-narrow}
impl Grant {
    /// What both this grant and `other` allow.
    pub fn narrowed_by(&self, other: &Grant) -> Grant {
        let reads = match (&self.reads, &other.reads) {
            (Some(mine), Some(theirs)) => Some(mine.narrowed_by(theirs)),
            _ => None,
        };
        let mut operations: Vec<OperationId> =
            self.operations.iter().filter(|operation| other.names(operation)).cloned().collect();
        for operation in other.operations.iter().filter(|operation| self.names(operation)) {
            if !operations.contains(operation) {
                operations.push(operation.clone());
            }
        }
        let mut commands: Vec<String> =
            self.commands.iter().filter(|command| other.covers_command(command)).cloned().collect();
        for command in other.commands.iter().filter(|command| self.covers_command(command)) {
            if !commands.contains(command) {
                commands.push(command.clone());
            }
        }
        Grant {
            operations,
            commands,
            ceiling: self.ceiling.min(other.ceiling),
            budget: self.budget.narrowed_by(&other.budget),
            limits: self.limits.narrowed_by(&other.limits),
            route: self.route.narrowed_by(&other.route),
            reads,
            arguments: self.arguments.narrowed_by(&other.arguments),
        }
    }
}

/// A request's binding to a chosen artifact: which artifact answers,
/// under which interface, by which admission. Provenance, never authority.
#[derive(Clone, Debug, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct Binding {
    pub artifact: String,
    pub interface: String,
    pub admission: String,
}

/// The rule that refused a request before any edge was touched.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
pub enum Refusal {
    /// The caller's grant does not name the operation.
    NotGranted(OperationId),
    /// The host has bound no edge to the operation.
    Unbound(OperationId),
    /// The supplier that serves the operation supplied nothing on this
    /// host: its name, and why.
    NotSupplied { operation: OperationId, supplier: String, why: String },
    /// Two suppliers claimed the operation, so this host supplies neither.
    Conflicting { operation: OperationId, suppliers: (String, String) },
    /// The operation's declared class is past the grant's ceiling.
    PastCeiling { operation: OperationId, class: EffectCeiling, ceiling: EffectCeiling },
    /// A recovery named a recorded binding this host cannot bind now.
    BindingUnavailable { operation: OperationId, recorded: Binding },
    /// A settle named an effect this host is not holding pending.
    NotPending(Pending),
    /// The operation is bound to a program no admission names.
    ProgramUnadmitted(OperationId),
    /// The request reads a scope the grant's read set does not cover, or
    /// the grant declares no read set.
    OutsideReadSet { operation: OperationId, scope: String },
    /// The request gives an argument a value outside a scope the grant
    /// holds for it, or omits (`None`) an argument the grant bounds.
    OutsideArgumentScope { operation: OperationId, argument: String, value: Option<String> },
}

impl fmt::Display for Refusal {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Refusal::NotGranted(operation) => write!(f, "{operation} is not in the caller's grant"),
            Refusal::Unbound(operation) => write!(f, "{operation} is bound to no edge on this host"),
            Refusal::NotSupplied { operation, supplier, why } => {
                write!(f, "{operation} is not supplied on this host: {supplier} supplied nothing ({why})")
            }
            Refusal::Conflicting { operation, suppliers: (first, second) } => {
                write!(f, "{operation} is claimed by {first} and by {second}, so this host supplies neither")
            }
            Refusal::PastCeiling { operation, class, ceiling } => write!(
                f,
                "{operation} is {}, past the grant's ceiling {}",
                class.as_class_str(),
                ceiling.as_class_str()
            ),
            Refusal::BindingUnavailable { operation, recorded } => write!(
                f,
                "{operation} was recorded bound to artifact {}, which this host cannot bind",
                recorded.artifact
            ),
            Refusal::NotPending(pending) => {
                write!(f, "{} holds no pending effect {:?}", pending.operation, pending.handle)
            }
            Refusal::ProgramUnadmitted(operation) => {
                write!(f, "{operation} is bound to a program no admission names")
            }
            Refusal::OutsideReadSet { operation, scope } => {
                write!(f, "{operation} reads {scope:?}, which the grant's read set does not cover")
            }
            Refusal::OutsideArgumentScope { operation, argument, value: Some(value) } => write!(
                f,
                "{operation} gives {argument} {value:?}, outside a scope the grant holds for {argument}"
            ),
            Refusal::OutsideArgumentScope { operation, argument, value: None } => {
                write!(f, "{operation} gives no {argument}, which the grant bounds")
            }
        }
    }
}

impl std::error::Error for Refusal {}

impl Refusal {
    /// The rule's stable name, for a boundary that carries a refusal as
    /// text: `not-granted`, `unbound`, `not-supplied`, `conflicting`,
    /// `past-ceiling`, `binding-unavailable`, `not-pending`,
    /// `program-unadmitted`, `outside-read-set` or `outside-argument-scope`.
    pub fn rule(&self) -> &'static str {
        match self {
            Refusal::NotGranted(_) => "not-granted",
            Refusal::Unbound(_) => "unbound",
            Refusal::NotSupplied { .. } => "not-supplied",
            Refusal::Conflicting { .. } => "conflicting",
            Refusal::PastCeiling { .. } => "past-ceiling",
            Refusal::BindingUnavailable { .. } => "binding-unavailable",
            Refusal::NotPending(_) => "not-pending",
            Refusal::ProgramUnadmitted(_) => "program-unadmitted",
            Refusal::OutsideReadSet { .. } => "outside-read-set",
            Refusal::OutsideArgumentScope { .. } => "outside-argument-scope",
        }
    }
}
```

A refusal crosses some boundaries as words: the edge ABI's envelope
carries an error as text (`x0k:implementation/platform/runtime-library`).
`rule` is the name it crosses under, so the reader on the other side can
still tell which rule refused without parsing a sentence.

## What a request carries besides its grant

A request that reaches a model, an agent or a spawned process carries
what its execution has read, and the rung of that data decides which
routes may receive it (`x0k:architecture/substrate/disclosure-boundary`).
The rung is the dispatcher's to supply, from the rows the execution
journaled as it read; a program never states it, because authority is
not self-reported. The ladder is ordered, and data derived from two
rungs stands at the higher.

<a name="chunk-contract-rung"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-rung`</sub>

```rust {#contract-rung}
/// A confidentiality rung: what may receive a datum. Ordered
/// `Public < Internal < Private < Secret`.
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord, Hash, Serialize, Deserialize, shape::Shape)]
#[serde(rename_all = "snake_case")]
pub enum Rung {
    Public,
    Internal,
    Private,
    Secret,
}

/// A rung name that is not on the ladder.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct UnknownRung(pub String);

impl fmt::Display for UnknownRung {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "unknown disclosure rung {:?}; the ladder is public < internal < private < secret", self.0)
    }
}

impl std::error::Error for UnknownRung {}

impl Rung {
    /// The whole ladder, lowest first.
    pub const LADDER: [Rung; 4] = [Rung::Public, Rung::Internal, Rung::Private, Rung::Secret];

    /// The rung of data no row labels: the owner's data is private unless
    /// labelled otherwise.
    pub const UNLABELLED: Rung = Rung::Private;

    /// The rung an edge holds a request to: the higher of the rung the
    /// request states and the rung its dispatcher supplies, each
    /// unlabelled when absent. A stated rung only raises; neither can
    /// lower the other below what it says.
    pub fn effective(stated: Option<Rung>, supplied: Option<Rung>) -> Rung {
        stated.unwrap_or(Rung::UNLABELLED).join(supplied.unwrap_or(Rung::UNLABELLED))
    }

    /// The rung of anything derived from both: the higher.
    pub fn join(self, other: Rung) -> Rung {
        self.max(other)
    }

    pub fn as_str(self) -> &'static str {
        match self {
            Rung::Public => "public",
            Rung::Internal => "internal",
            Rung::Private => "private",
            Rung::Secret => "secret",
        }
    }

    /// A rung by its name. An unknown name is refused, never guessed.
    pub fn parse(name: &str) -> Result<Rung, UnknownRung> {
        Rung::LADDER.into_iter().find(|rung| rung.as_str() == name).ok_or_else(|| UnknownRung(name.to_string()))
    }
}

impl fmt::Display for Rung {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str(self.as_str())
    }
}
```

An edge that touches files, the file system itself, a process's working
directory, a version-control worktree, an agent's workspace, takes a
root handle and paths relative to it, and never a path of its own. A
handle is minted by the owner that makes the directory, a worktree add
or a checkout, or granted by the assembly that builds the edge. It
narrows into a handle for a directory under it and never widens, and a
path resolved under it cannot climb out by `..` or by being absolute.
What the path names on disk, a symlink that points elsewhere, is the
edge's to check when it opens the file; this crate touches no file
system.

<a name="chunk-contract-root"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-root`</sub>

```rust {#contract-root}
/// A directory an edge may touch: minted by the owner that made it or
/// granted by the assembly. Paths are resolved under it, and it only
/// narrows.
#[derive(Clone, Debug, PartialEq, Eq, Hash)]
pub struct RootHandle {
    root: PathBuf,
}

/// Why a root, or a path under one, was refused.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum RootRefused {
    /// A root is an absolute path with no `.` or `..` in it.
    NotARoot(PathBuf),
    /// A path under a root is relative and stays under it.
    Escapes { root: PathBuf, path: String },
}

impl fmt::Display for RootRefused {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            RootRefused::NotARoot(path) => write!(f, "{} is not an absolute, plain directory path", path.display()),
            RootRefused::Escapes { root, path } => write!(f, "{path:?} does not stay under the root {}", root.display()),
        }
    }
}

impl std::error::Error for RootRefused {}

impl RootHandle {
    /// The handle for `root`, as its owner mints it or the assembly
    /// grants it.
    pub fn mint(root: impl Into<PathBuf>) -> Result<RootHandle, RootRefused> {
        let root = root.into();
        let plain = root.is_absolute()
            && root.components().all(|part| matches!(part, Component::Prefix(_) | Component::RootDir | Component::Normal(_)));
        match plain {
            true => Ok(RootHandle { root }),
            false => Err(RootRefused::NotARoot(root)),
        }
    }

    /// The directory, for the edge that opens it.
    pub fn path(&self) -> &Path {
        &self.root
    }

    /// `relative` under this root, or the refusal when it is absolute or
    /// climbs out.
    pub fn resolve(&self, relative: &str) -> Result<PathBuf, RootRefused> {
        let mut resolved = self.root.clone();
        for part in Path::new(relative).components() {
            match part {
                Component::Normal(name) => resolved.push(name),
                Component::CurDir => {}
                _ => return Err(RootRefused::Escapes { root: self.root.clone(), path: relative.to_string() }),
            }
        }
        Ok(resolved)
    }

    /// The handle for the directory `relative` names under this one.
    pub fn narrowed(&self, relative: &str) -> Result<RootHandle, RootRefused> {
        self.resolve(relative).map(|root| RootHandle { root })
    }

    /// Whether `other` is this root or lies under it.
    pub fn holds(&self, other: &RootHandle) -> bool {
        other.root.starts_with(&self.root)
    }
}
```

## A request, its answer, and the one dispatch

A body performs an effect; the host it runs on handles it; the body
resumes with the result. A host answers what an operation declares and
what it is bound to, and handles it. `dispatch` is the order those are
asked in, written once. A host that calls its own edges some other way
has a second dispatcher, which is the thing the decision rules out.

The order of the checks is part of the contract. The grant's names come
first, so a request for an operation outside the caller's grant is
answered "not granted" whether or not the host binds it, and a caller
cannot learn what a host binds by asking. Then whether it is bound, then
the ceiling against what it declares.

`position` is where the request stands in its execution, for a host that
records one (a `vm_host` effect's ordinal among its execution's rows).
The first position is zero, so a host with no such notion says `None`.

A fresh request names no binding: the host uses the one its operation is
bound to and answers with it. A recovery re-dispatches with the binding
its journal recorded, in `rebind`, and a host that cannot bind that
exact artifact refuses instead of answering from another.

Two more things ride a request, and the program asking states neither.
`reads` is the read set the request was admitted under: `dispatch` fills
it in from the admission, so an edge reads under the invocation's grant.
`rung` is the disclosure rung the request's execution stands at, which
the host that dispatches fills in from what the execution has read; an
edge that sends data off the machine (a model, an agent, a spawned
process) holds the request to it. A host that keeps no rung leaves it
`None`, which says the host tracks none, not that the data is labelled;
the edge holds it as unlabelled. A request may also state a rung of its
own, and an edge holds it to the higher of the two (`Rung::effective`),
so a stated rung only ever raises.

A request made for a cog names the cog, in `cog`: which cog, which of its
effects (the position of the effect's first row, which every attempt of it
names) and which attempt. The host that runs the cog fills it in, never the
program, and an edge that keeps something per caller keys it by the cog,
so an attempt asked again, in this process or over a wire, is known as the
same one.

An `Effect` is what a body asks of the world, and an `EffectResult` is what
the host answers, the two halves the journal records as an `eff` row and its
`eff_result`.

<a name="chunk-contract-dispatch"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-dispatch`</sub>

```rust {#contract-dispatch}
/// One effect: an operation asked for with its argument.
#[derive(Clone, Copy, Debug)]
pub struct Effect<'a> {
    pub operation: &'a OperationId,
    /// Where the request stands in its execution, where a host records
    /// positions.
    pub position: Option<u64>,
    pub argument: &'a Datum,
    /// The binding a recovery's journal recorded for this request.
    pub rebind: Option<&'a Binding>,
    /// The read set the request was admitted under; `dispatch` fills it in.
    pub reads: Option<&'a ReadSet>,
    /// The argument scopes the request was admitted under, which an
    /// operation answering within an argument answers within; `dispatch`
    /// fills it in.
    pub arguments: Option<&'a ArgumentScopes>,
    /// The disclosure rung the request's execution stands at, as the
    /// dispatching host supplies it. `None` is a host that tracks no rung,
    /// which is not a rung: an edge holds it as unlabelled data
    /// (`Rung::effective`), as it does `Some(Rung::UNLABELLED)`.
    pub rung: Option<Rung>,
    /// The cog the request is made for, when a cog makes it.
    pub cog: Option<ForCog<'a>>,
}

/// The cog a request is made for, and which attempt of which of its
/// effects the request is.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct ForCog<'a> {
    pub cog: &'a str,
    /// The position of the effect's first `eff` row, which every attempt
    /// of it names.
    pub effect: u64,
    /// The position of this attempt's `eff` row.
    pub attempt: u64,
}

impl<'a> Effect<'a> {
    /// A fresh effect with no position.
    pub fn of(operation: &'a OperationId, argument: &'a Datum) -> Effect<'a> {
        Effect { operation, position: None, argument, rebind: None, reads: None, arguments: None, rung: None, cog: None }
    }

    /// This effect, its execution standing at `rung`.
    pub fn at_rung(self, rung: Rung) -> Effect<'a> {
        Effect { rung: Some(rung), ..self }
    }
}

/// An effect's result: the value its caller hears, what a journaling
/// host records beside it, and, for an answer written from a Rust type,
/// that type's spelling. The spelling is never recorded: the machine reads
/// it before the cog hears the answer (`shape::DeclaredShapes::typed`).
#[derive(Clone, Debug, Default, PartialEq)]
pub struct EffectResult {
    pub value: Datum,
    pub recorded: Option<BTreeMap<String, Datum>>,
    pub typed: Option<Datum>,
}

impl EffectResult {
    /// A result that records nothing beside its value.
    pub fn of(value: Datum) -> EffectResult {
        EffectResult { value, recorded: None, typed: None }
    }

    /// `answer`, written through the bridge, carrying its type's spelling.
    pub fn typed<R: Serialize + shape::TypeShape>(answer: &R) -> Result<EffectResult, shape::bridge::Uncrossed> {
        Ok(EffectResult { value: shape::bridge::to_datum(answer)?, recorded: None, typed: Some(R::spelling()) })
    }

    /// A result whose reply states its `usage`: what that usage cost
    /// recorded beside the value, for the machine to charge the cog's
    /// budget with.
    pub fn costed(reply: &serde_json::Value) -> EffectResult {
        let cost = usage_cost(reply);
        let recorded = (!cost.is_empty()).then(|| BTreeMap::from([("cost".to_string(), Datum::Map(cost))]));
        EffectResult { value: Datum::from_json(reply), recorded, typed: None }
    }
}

/// What a reply cost, as a cog's budget is charged: each whole-number
/// meter of the reply's `usage`, by name. A reply that states no usage
/// cost nothing a budget counts.
pub fn usage_cost(reply: &serde_json::Value) -> BTreeMap<String, Datum> {
    let metered = <Metered as serde::Deserialize>::deserialize(reply).unwrap_or_default();
    metered.usage.into_iter().filter_map(|(meter, used)| match used {
        Meter::Count(used) => Some((meter, Datum::Integer(used.into()))),
        Meter::Other(_) => None,
    }).collect()
}

/// A reply as a budget reads it: the meters of its usage, by name.
#[derive(Default, serde::Deserialize)]
struct Metered {
    #[serde(default)]
    usage: BTreeMap<String, Meter>,
}

/// One meter: a whole count, or anything else, which is no count.
#[derive(serde::Deserialize)]
#[serde(untagged)]
enum Meter {
    Count(u64),
    Other(serde::de::IgnoredAny),
}

/// The quarantined `x0k-vm-host` still spells [`Effect`] and
/// [`EffectResult`] by their earlier names; nothing else does.
pub type Request<'a> = Effect<'a>;
/// See [`Request`].
pub type Answer = EffectResult;

/// A dispatch's result: the answer, and the binding that gave it, which a
/// journaling host records with the result. `None` for an edge that is
/// part of the host, bound to no separate artifact.
#[derive(Clone, Debug, PartialEq)]
pub struct Dispatched {
    /// The effect's result; the quarantined `x0k-vm-host` reads this field by name.
    pub answer: EffectResult,
    pub binding: Option<Binding>,
}

/// Why a dispatch gave no answer.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
pub enum Failure {
    /// Refused before any edge was touched.
    Refused(Refusal),
    /// The edge was asked and gave no answer, saying how far it got.
    Edge { operation: OperationId, failure: EdgeFailure },
}

impl fmt::Display for Failure {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Failure::Refused(refusal) => write!(f, "refused: {refusal}"),
            Failure::Edge { operation, failure } => write!(f, "edge {operation} {failure}"),
        }
    }
}

impl std::error::Error for Failure {}
```

An edge that gives no answer says how far it got, because that is what
its caller needs to decide what happens next, and an edge is the only
party that knows. It refused, and nothing was done. It did not perform
the effect, and nothing reached the world, so asking again, here or on
another binding, is safe: this is the one failure a caller may fail over
on. Or it began, and cannot say how it ended: the operation's recovery
declaration decides, never a retry. An edge that cannot tell says it
began.

<a name="chunk-contract-edge-failure"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-edge-failure`</sub>

```rust {#contract-edge-failure}
/// What an edge that was asked says of an effect it gave no answer for.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
pub enum EdgeFailure {
    /// The edge refused the request; nothing was done.
    Refused(String),
    /// The edge did not perform the effect; nothing reached the world, so
    /// asking again is safe.
    NotPerformed(String),
    /// The edge began the effect and cannot say how it ended.
    Unknown(String),
}

impl EdgeFailure {
    /// The edge's own words.
    pub fn reason(&self) -> &str {
        match self {
            EdgeFailure::Refused(reason) | EdgeFailure::NotPerformed(reason) | EdgeFailure::Unknown(reason) => reason,
        }
    }

    /// Its stable name, for a boundary that carries it as text:
    /// `refused`, `not-performed` or `unknown`.
    pub fn kind(&self) -> &'static str {
        match self {
            EdgeFailure::Refused(_) => "refused",
            EdgeFailure::NotPerformed(_) => "not-performed",
            EdgeFailure::Unknown(_) => "unknown",
        }
    }

    /// The failure `kind` names, with `reason`; `None` for a name that is
    /// none of the three.
    pub fn of_kind(kind: &str, reason: String) -> Option<EdgeFailure> {
        match kind {
            "refused" => Some(EdgeFailure::Refused(reason)),
            "not-performed" => Some(EdgeFailure::NotPerformed(reason)),
            "unknown" => Some(EdgeFailure::Unknown(reason)),
            _ => None,
        }
    }

    /// Whether asking again, on this binding or another, is safe.
    pub fn retryable(&self) -> bool {
        matches!(self, EdgeFailure::NotPerformed(_))
    }
}

impl fmt::Display for EdgeFailure {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            EdgeFailure::Refused(reason) => write!(f, "refused: {reason}"),
            EdgeFailure::NotPerformed(reason) => write!(f, "did not perform it: {reason}"),
            EdgeFailure::Unknown(reason) => write!(f, "began it, outcome unknown: {reason}"),
        }
    }
}

impl std::error::Error for EdgeFailure {}
```

An effect that does not finish at once answers pending: a handle the
host mints, which its caller hands back to settle the effect later. The
host keeps whatever it needs to finish under that handle; the caller
keeps only the handle, which is a value and crosses a journal like one.
Settling answers the effect's answer, its failure, or pending again.

<a name="chunk-contract-pending"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-pending`</sub>

```rust {#contract-pending}
/// An effect a host has begun and not finished: the operation, and the
/// handle the host minted for it.
#[derive(Clone, Debug, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct Pending {
    pub operation: OperationId,
    pub handle: String,
}

/// What handling or settling an effect answered: its answer, or the
/// effect still pending.
#[derive(Clone, Debug, PartialEq)]
pub enum Handled {
    Ready(EffectResult),
    Pending(Pending),
}

/// A started request's outcome, and the binding it runs under.
#[derive(Clone, Debug, PartialEq)]
pub struct Started {
    pub outcome: Handled,
    pub binding: Option<Binding>,
}
```

An edge that began an effect and cannot say how it ended leaves its
caller an undecided attempt. What settles it is the operation's recovery
declaration, applied by whoever records attempts
(`x0k:implementation/malleable-runtime/effect-recovery`): an observation
is asked again, and a consequential effect that declares a probe is put
to its probe. The probe is the edge's answer to *did this already
happen?*, read from evidence the world keeps; it is never an operation of
its own, and nothing grants it.

<a name="chunk-contract-probe"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-probe`</sub>

```rust {#contract-probe}
/// What a probe found of an effect its host began and has no outcome
/// for.
#[derive(Clone, Debug, PartialEq)]
pub enum Probed {
    /// It happened, and this is the answer the world holds.
    Happened(EffectResult),
    /// It resumed where it stopped and answered; `continuation` says how.
    Continued { result: EffectResult, continuation: Datum },
    /// It did not happen.
    NotHappened(String),
    /// Asking again changes nothing in the world beyond cost.
    AskAgain(String),
    /// The edge cannot say.
    Unknowable,
}
```

A caller that withdraws an effect its host is still handling may want the
act stopped. Withdrawing ends the waiting, never an action already begun
(`execution-journal` §1), so stopping is the host's to do and the host's to
report. A host's handling holds the host, so what stops a request stands
apart from it: a canceller the host hands out and shares with its handling.
Asked to stop the request of an operation at a position, it stops what can
still be stopped, and the handling answers how far the request got, as an
edge says it: `NotPerformed` when nothing reached the world, `Unknown` when
the act had begun. It may be asked before the handling begins or after it
ends. A host that cannot stop a request hands out none, and a withdrawn
request runs to its answer.

<a name="chunk-contract-cancel"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-cancel`</sub>

```rust {#contract-cancel}
/// What stops requests a host is handling, held apart from the host so a
/// caller can use it while the host's handling holds the host.
pub trait Canceller: Send + Sync {
    /// Stop what can still be stopped of the request of `operation` at
    /// `position`. The host's handling of it then answers how far it got.
    fn cancel(&self, operation: &OperationId, position: u64);
}
```

A host answers eight questions: what an operation declares or why none is, what it is
bound to, whether that binding is a program, what a request of it reads,
handle it, at once or later, whether an effect it began and has no outcome
for happened, and what stops a request it is handling.

<a name="chunk-contract-host"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-host`</sub>

```rust {#contract-host}
/// A host: the operations it has bound, and the handling of one.
pub trait Dispatcher {
    /// What `operation` declares as bound here, or `None` when no edge is
    /// bound to it.
    fn declaration_of(&self, operation: &OperationId) -> Option<Declaration>;

    /// Why no edge is bound to `operation` here: unbound, unless the host
    /// knows more, as a handler table knows a supplier that supplied
    /// nothing or two that claimed it.
    fn why_absent(&self, operation: &OperationId) -> Refusal {
        Refusal::Unbound(operation.clone())
    }

    /// The artifact new requests of `operation` are bound to, or `None`
    /// for an edge that is part of the host.
    fn binding_of(&self, operation: &OperationId) -> Option<Binding>;

    /// Whether this host can perform `operation` under exactly `recorded`.
    /// A host that keeps one binding per operation can when it is that one.
    fn can_bind(&self, operation: &OperationId, recorded: &Binding) -> bool {
        self.binding_of(operation).as_ref() == Some(recorded)
    }

    /// The grant of the program `operation` is bound to, when it is bound
    /// to a program rather than an edge. The program runs under its
    /// caller's grant narrowed by this one.
    fn program_of(&self, _operation: &OperationId) -> Option<Grant> {
        None
    }

    /// The scopes `request` reads, each held to the grant's read set at
    /// admission. A host whose operations read nothing it names keeps the
    /// default.
    fn reads_of(&self, _request: &Effect<'_>) -> Vec<String> {
        Vec::new()
    }

    /// Where each argument this host bounds lies in a request of
    /// `operation`. An install of the operation carries the same places,
    /// so the machine reads the argument where admission does. A host
    /// whose bounded arguments are top-level text fields keeps the
    /// default.
    fn argument_places(&self, _operation: &OperationId) -> ArgumentPlaces {
        ArgumentPlaces::default()
    }

    /// The shapes this host declares `operation` takes and gives
    /// (`x0k:implementation/platform/value-shapes`). An install of the
    /// operation records them beside it, and the machine holds each
    /// argument and answer to them at its boundary. A host that declares
    /// none keeps the default, and one that wraps another forwards.
    fn shape_of(&self, _operation: &OperationId) -> shape::DeclaredShapes {
        shape::DeclaredShapes::default()
    }

    /// The arguments of `request`, each as `(argument, value)` with the
    /// value the request gives, held to the grant's argument scopes at
    /// admission: read at this host's places. A host declares its places
    /// rather than reading them itself; one that wraps another forwards.
    fn bounded_arguments(&self, request: &Effect<'_>) -> Vec<(String, String)> {
        self.argument_places(request.operation).bounded(request.argument)
    }

    /// Handle a request `dispatch` has admitted, under `binding`, to its
    /// answer. A host's own code calls [`dispatch`], never this.
    fn handle(&mut self, request: Effect<'_>, binding: Option<&Binding>) -> Result<EffectResult, Failure>;

    /// Whether `request`, handled under `binding` and left with no
    /// recorded outcome, happened. A recovery asks only an operation that
    /// declares a probe; a host with none for it cannot say.
    fn probe(&mut self, _request: Effect<'_>, _binding: Option<&Binding>) -> Result<Probed, Failure> {
        Ok(Probed::Unknowable)
    }

    /// What stops this host's requests while it handles them, by
    /// operation and position. A host that cannot stop a request keeps
    /// the default, and a request withdrawn while it is handled runs to
    /// its answer.
    fn canceller(&self) -> Option<Arc<dyn Canceller>> {
        None
    }

    /// Handle a request [`start`] has admitted: its answer now, or the
    /// effect pending. A host whose every effect answers at once keeps the
    /// default.
    fn start(&mut self, request: Effect<'_>, binding: Option<&Binding>) -> Result<Handled, Failure> {
        self.handle(request, binding).map(Handled::Ready)
    }

    /// The outcome of an effect this host answered pending. A host that
    /// never answers pending holds no effect to settle.
    fn settle(&mut self, pending: &Pending) -> Result<Handled, Failure> {
        Err(Failure::Refused(Refusal::NotPending(pending.clone())))
    }

    /// Stop an effect this host answered pending, whose caller withdrew
    /// it, and say how far it got: not performed when it stopped before it
    /// acted. A host that cannot stop it keeps the default: how far it got
    /// is unknown.
    fn withdraw(&mut self, pending: &Pending) -> EdgeFailure {
        EdgeFailure::Unknown(format!("{}: withdrawn while its answer under {:?} was awaited", pending.operation, pending.handle))
    }

    /// Start a batch's admitted requests, answering one outcome per request
    /// in their order. A host may start requests whose declarations
    /// [overlap](Declaration::overlaps) together; every other request runs
    /// in request order. The default starts each in turn, under the read
    /// set it was admitted under, as an overriding host must too.
    fn start_batch(&mut self, admitted: Vec<AdmittedEffect<'_>>) -> Vec<Result<Handled, Failure>> {
        admitted
            .into_iter()
            .map(|admitted| {
                let request = Effect { reads: admitted.admission.reads.as_ref(), ..admitted.effect };
                self.start(request, admitted.admission.binding.as_ref())
            })
            .collect()
    }
}

/// Check `request` against `grant`, then route it to the bound edge for
/// its answer, under the read set it was admitted under.
pub fn dispatch(host: &mut dyn Dispatcher, grant: &Grant, request: Effect<'_>) -> Result<Dispatched, Failure> {
    let Admission { binding, reads, arguments, .. } = Admission::of(&*host, grant, &request).map_err(Failure::Refused)?;
    let answer = host.handle(Effect { reads: reads.as_ref(), arguments: Some(&arguments), ..request }, binding.as_ref())?;
    Ok(Dispatched { answer, binding })
}
```

`dispatch` asks for an answer. A caller that can wait without holding a
worker starts the request instead, and settles it later under the grant
it then holds: a grant revoked while an effect was pending refuses the
settle, so a handle is never a capability of its own.

<a name="chunk-contract-start"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-start`</sub>

```rust {#contract-start}
/// Check `request` against `grant`, then start it: its answer now, or the
/// effect pending.
pub fn start(host: &mut dyn Dispatcher, grant: &Grant, request: Effect<'_>) -> Result<Started, Failure> {
    let Admission { binding, reads, arguments, .. } = Admission::of(&*host, grant, &request).map_err(Failure::Refused)?;
    let outcome = host.start(Effect { reads: reads.as_ref(), arguments: Some(&arguments), ..request }, binding.as_ref())?;
    Ok(Started { outcome, binding })
}

impl Pending {
    /// Settle this effect on `host` under `grant`, which must still name
    /// its operation.
    pub fn settle_under(&self, host: &mut dyn Dispatcher, grant: &Grant) -> Result<Handled, Failure> {
        if !grant.names(&self.operation) {
            return Err(Failure::Refused(Refusal::NotGranted(self.operation.clone())));
        }
        host.settle(self)
    }
}
```

## A batch of independent effects

A program that asks for several things it does not need in sequence, a
read of each of three cells, a completion beside a lookup, should not
wait for each before asking the next. It starts them as a batch and
resumes with every result, or with the first. The batch is the caller's
declaration that its requests are independent: the host never infers
it, and never reorders requests the caller did not put in one.

Each request of a batch is still one request. It is admitted on its own,
in the contract's order, and stands at its own position, the batch's
first position plus its place in the batch, so a journaling host records
it as it records any effect and a recovery finds each at its place. A
request the grant refuses answers its refusal in its own slot and
reaches no edge; the others are not held up by it.

What a host may run together is fixed by what each request declares. An
observation that changes nothing outside the machine
(`Declaration::overlaps`) may run alongside the others. Everything else,
a world-changing or consequential effect, runs in request order, so a
batch never lets two effects that the world can see happen in an order
the caller did not write. A host that runs everything one after
another, as the default does, keeps the rule trivially.

<a name="chunk-contract-batch"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-batch`</sub>

```rust {#contract-batch}
/// When a batch's caller resumes: once every request has an outcome, or
/// once the first answers.
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum Join {
    All,
    First,
}

/// One request of a batch, admitted, at its position.
#[derive(Clone, Debug)]
pub struct AdmittedEffect<'a> {
    pub effect: Effect<'a>,
    pub admission: Admission,
}

/// A batch's answer: one slot per request, in request order, each the
/// request's start or why it gave none.
#[derive(Clone, Debug, PartialEq)]
pub struct Batch {
    pub join: Join,
    pub slots: Vec<Result<Started, Failure>>,
}

/// Admit each of `requests` under `grant`, each at its own position from
/// `at`, and start the admitted ones as one batch.
pub fn start_batch(
    host: &mut dyn Dispatcher,
    grant: &Grant,
    at: Option<u64>,
    requests: &[Effect<'_>],
    join: Join,
) -> Batch {
    let mut slots: Vec<Option<Result<Started, Failure>>> = Vec::with_capacity(requests.len());
    let (mut admitted, mut places) = (Vec::new(), Vec::new());
    for (place, request) in requests.iter().enumerate() {
        let request = Effect { position: at.map(|first| first.saturating_add(place as u64)), ..*request };
        match Admission::of(&*host, grant, &request) {
            Ok(admission) => {
                places.push((place, admission.binding.clone()));
                admitted.push(AdmittedEffect { effect: request, admission });
                slots.push(None);
            }
            Err(refusal) => slots.push(Some(Err(Failure::Refused(refusal)))),
        }
    }
    let mut outcomes = host.start_batch(admitted).into_iter();
    for (place, binding) in places {
        let started = match outcomes.next() {
            Some(outcome) => outcome.map(|outcome| Started { outcome, binding }),
            None => Err(Failure::Edge {
                operation: requests[place].operation.clone(),
                failure: EdgeFailure::Unknown("the host gave the batch no outcome for this request".into()),
            }),
        };
        slots[place] = Some(started);
    }
    Batch { join, slots: slots.into_iter().flatten().collect() }
}
```

A batch resumes its caller by its join. Joined on all, it waits until no
slot is pending. Joined on the first, it resumes as soon as one slot has
answered, and the others stay pending for the caller to settle or leave;
a batch with nothing left to wait for resumes either way. Settling a
batch settles each pending slot once, in order, under the grant as it
then stands.

<a name="chunk-contract-batch-join"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-batch-join`</sub>

```rust {#contract-batch-join}
impl Batch {
    /// The first slot that answered, in request order.
    pub fn first_ready(&self) -> Option<usize> {
        self.slots.iter().position(|slot| matches!(slot, Ok(Started { outcome: Handled::Ready(_), .. })))
    }

    /// The slots still pending, in request order: what a caller that
    /// resumed on the first may settle or leave, and what one that suspends
    /// waits on.
    pub fn pending(&self) -> impl Iterator<Item = &Pending> {
        self.slots.iter().filter_map(|slot| match slot {
            Ok(Started { outcome: Handled::Pending(pending), .. }) => Some(pending),
            _ => None,
        })
    }

    /// Whether the batch's caller resumes now.
    pub fn resumes(&self) -> bool {
        let pending = self.slots.iter().any(|slot| matches!(slot, Ok(Started { outcome: Handled::Pending(_), .. })));
        match self.join {
            Join::All => !pending,
            Join::First => !pending || self.first_ready().is_some(),
        }
    }

    /// Settle every pending slot once, in order, on `host` under `grant`.
    pub fn settle_under(&mut self, host: &mut dyn Dispatcher, grant: &Grant) {
        for slot in &mut self.slots {
            let Ok(Started { outcome: Handled::Pending(pending), binding }) = slot else { continue };
            let settled = pending.settle_under(host, grant).map(|outcome| Started { outcome, binding: binding.clone() });
            *slot = settled;
        }
    }
}
```

`dispatch` is two halves, and the first is a function of its own. A host
that does something between deciding a request may run and running it
calls `Admission::of`, does that, then calls `handle` with the binding
it chose. The daemon's cell dispatch writes a journal row there, so a crash
between the row and the effect is recorded as an effect that may have
happened; the shell's fold answers a surface at once and performs the
call later. Either host still checks in the one order, because the order
is written once, in `Admission::of`. It asks the host only what it declares
and what it can bind, so it takes the host shared and touches no edge.

What it answers is what a journaling host needs before the effect: the
declaration, whose durability class says whether the row must be durable
first, the binding the effect will run under, and the read set the
invocation reads under, which a journaling host records beside the row so
a recovery reads under the same set.

The read set is checked after the ceiling. Each scope the host names for
the request must lie inside the grant's read set; a grant that declares
none admits no named read. A request that names no scope is admitted
whatever the set, and still carries the set to its edge. The argument
scopes are checked next: each argument the grant bounds for the
request's command must be one the host names, with a value inside every
scope list the grant holds for it.

A binding may name a program instead of an edge: a generator, a graph a
host walks. Authority only narrows on the way in. The program must be
admitted, so its binding names an admission, and it runs under the
caller's grant narrowed by its own (`program`), which the host holds
every effect the program asks to.

<a name="chunk-contract-admit"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-admit`</sub>

```rust {#contract-admit}
/// An admitted request: what its operation declares, the binding it is
/// performed under, and, for a program, the grant the program runs under.
#[derive(Clone, Debug, PartialEq)]
#[non_exhaustive]
pub struct Admission {
    pub declared: Declaration,
    pub binding: Option<Binding>,
    /// The caller's grant narrowed by the program's own, when the
    /// operation is bound to a program.
    pub program: Option<Grant>,
    /// The read set the invocation reads under: the program's narrowed
    /// grant's when there is one, else the caller's.
    pub reads: Option<ReadSet>,
    /// The argument scopes it answers within, from the same grant.
    pub arguments: ArgumentScopes,
}

impl Admission {
    /// Check `request` against `grant` in the contract's order: the
    /// grant's names, whether the host binds the operation, the ceiling,
    /// the read set, the argument scopes, then a recovery's recorded
    /// binding. Touches no edge.
    pub fn of(host: &dyn Dispatcher, grant: &Grant, request: &Effect<'_>) -> Result<Admission, Refusal> {
        let operation = request.operation;
        if !grant.names(operation) {
            return Err(Refusal::NotGranted(operation.clone()));
        }
        let declared = host.declaration_of(operation).ok_or_else(|| host.why_absent(operation))?;
        if declared.side_effect() > grant.ceiling {
            return Err(Refusal::PastCeiling {
                operation: operation.clone(),
                class: declared.side_effect(),
                ceiling: grant.ceiling,
            });
        }
        for scope in host.reads_of(request) {
            if !grant.reads.as_ref().is_some_and(|reads| reads.covers(&scope)) {
                return Err(Refusal::OutsideReadSet { operation: operation.clone(), scope });
            }
        }
        if let Some((argument, value)) = grant.arguments.outside(
            &operation.command(), &host.bounded_arguments(request), &host.argument_places(operation).optional()) {
            return Err(Refusal::OutsideArgumentScope { operation: operation.clone(), argument, value });
        }
        let binding = match request.rebind {
            Some(recorded) if host.can_bind(operation, recorded) => Some(recorded.clone()),
            Some(recorded) => {
                return Err(Refusal::BindingUnavailable { operation: operation.clone(), recorded: recorded.clone() })
            }
            None => host.binding_of(operation),
        };
        let program = match host.program_of(operation) {
            None => None,
            Some(_) if binding.as_ref().is_none_or(|binding| binding.admission.is_empty()) => {
                return Err(Refusal::ProgramUnadmitted(operation.clone()))
            }
            Some(own) => Some(grant.narrowed_by(&own)),
        };
        let effective = program.as_ref().unwrap_or(grant);
        let (reads, arguments) = (effective.reads.clone(), effective.arguments.clone());
        Ok(Admission { declared, binding, program, reads, arguments })
    }
}
```

## A host built from closures

The smallest host is a table of operations, each with its declaration,
its binding if it has one, and a function. It is what a test binds, what
the conformance suite is first run against, and what an adapter fills
from whatever it already has.

<a name="chunk-contract-table"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-table`</sub>

```rust {#contract-table}
/// One bound operation's edge.
pub type Edge<'e> = Box<dyn FnMut(Effect<'_>) -> Result<EffectResult, EdgeFailure> + 'e>;

/// One bound operation's probe.
pub type ProbeEdge<'e> = Box<dyn FnMut(Effect<'_>) -> Result<Probed, EdgeFailure> + 'e>;

struct BoundEdge<'e> {
    declared: Declaration,
    binding: Option<Binding>,
    edge: Edge<'e>,
    /// Whether a started request is held pending until it is settled.
    deferred: bool,
    /// What answers whether an undecided request happened, when the
    /// operation declares a probe.
    probe: Option<ProbeEdge<'e>>,
}

/// A request held pending: what to perform when it is settled.
struct Held {
    operation: OperationId,
    position: Option<u64>,
    argument: Datum,
    reads: Option<ReadSet>,
    rung: Option<Rung>,
}

/// A host that is a table of bound operations.
#[derive(Default)]
pub struct Bound<'e> {
    edges: BTreeMap<OperationId, BoundEdge<'e>>,
    held: BTreeMap<String, Held>,
    minted: u64,
}

impl<'e> Bound<'e> {
    pub fn new() -> Bound<'e> {
        Bound::default()
    }

    /// Bind `operation`, declaring `declared`, to an edge that is part of
    /// this host.
    pub fn bind(
        mut self,
        operation: OperationId,
        declared: Declaration,
        edge: impl FnMut(Effect<'_>) -> Result<EffectResult, EdgeFailure> + 'e,
    ) -> Bound<'e> {
        self.edges.insert(operation, BoundEdge { declared, binding: None, edge: Box::new(edge), deferred: false, probe: None });
        self
    }

    /// Bind `operation` to an edge that is part of this host, with the
    /// probe that settles an undecided request of it. The declaration
    /// says whether a recovery asks the probe.
    pub fn bind_probed(
        mut self,
        operation: OperationId,
        declared: Declaration,
        edge: impl FnMut(Effect<'_>) -> Result<EffectResult, EdgeFailure> + 'e,
        probe: impl FnMut(Effect<'_>) -> Result<Probed, EdgeFailure> + 'e,
    ) -> Bound<'e> {
        let probe: ProbeEdge<'e> = Box::new(probe);
        let bound = BoundEdge { declared, binding: None, edge: Box::new(edge), deferred: false, probe: Some(probe) };
        self.edges.insert(operation, bound);
        self
    }

    /// Bind `operation` to an edge that is part of this host and that a
    /// started request reaches only when it is settled.
    pub fn bind_deferred(
        mut self,
        operation: OperationId,
        declared: Declaration,
        edge: impl FnMut(Effect<'_>) -> Result<EffectResult, EdgeFailure> + 'e,
    ) -> Bound<'e> {
        self.edges.insert(operation, BoundEdge { declared, binding: None, edge: Box::new(edge), deferred: true, probe: None });
        self
    }

    /// Bind `operation` to an edge that answers from the artifact
    /// `binding` names.
    pub fn bind_artifact(
        mut self,
        operation: OperationId,
        declared: Declaration,
        binding: Binding,
        edge: impl FnMut(Effect<'_>) -> Result<EffectResult, EdgeFailure> + 'e,
    ) -> Bound<'e> {
        self.edges.insert(operation, BoundEdge { declared, binding: Some(binding), edge: Box::new(edge), deferred: false, probe: None });
        self
    }

    /// Every operation bound, with what it declares.
    pub fn operations(&self) -> impl Iterator<Item = (&OperationId, Declaration)> {
        self.edges.iter().map(|(operation, bound)| (operation, bound.declared))
    }
}

impl Dispatcher for Bound<'_> {
    fn declaration_of(&self, operation: &OperationId) -> Option<Declaration> {
        self.edges.get(operation).map(|bound| bound.declared)
    }

    fn binding_of(&self, operation: &OperationId) -> Option<Binding> {
        self.edges.get(operation).and_then(|bound| bound.binding.clone())
    }

    fn handle(&mut self, request: Effect<'_>, _binding: Option<&Binding>) -> Result<EffectResult, Failure> {
        let bound = self
            .edges
            .get_mut(request.operation)
            .ok_or_else(|| Failure::Refused(Refusal::Unbound(request.operation.clone())))?;
        (bound.edge)(request).map_err(|failure| Failure::Edge { operation: request.operation.clone(), failure })
    }

    fn probe(&mut self, request: Effect<'_>, _binding: Option<&Binding>) -> Result<Probed, Failure> {
        let bound = self
            .edges
            .get_mut(request.operation)
            .ok_or_else(|| Failure::Refused(Refusal::Unbound(request.operation.clone())))?;
        match &mut bound.probe {
            Some(probe) => probe(request).map_err(|failure| Failure::Edge { operation: request.operation.clone(), failure }),
            None => Ok(Probed::Unknowable),
        }
    }

    fn start(&mut self, request: Effect<'_>, binding: Option<&Binding>) -> Result<Handled, Failure> {
        if !self.edges.get(request.operation).is_some_and(|bound| bound.deferred) {
            return self.handle(request, binding).map(Handled::Ready);
        }
        self.minted += 1;
        let handle = self.minted.to_string();
        let held = Held {
            operation: request.operation.clone(),
            position: request.position,
            argument: request.argument.clone(),
            reads: request.reads.cloned(),
            rung: request.rung,
        };
        self.held.insert(handle.clone(), held);
        Ok(Handled::Pending(Pending { operation: request.operation.clone(), handle }))
    }

    fn settle(&mut self, pending: &Pending) -> Result<Handled, Failure> {
        let not_pending = || Failure::Refused(Refusal::NotPending(pending.clone()));
        if self.held.get(&pending.handle).is_none_or(|held| held.operation != pending.operation) {
            return Err(not_pending());
        }
        let held = self.held.remove(&pending.handle).ok_or_else(not_pending)?;
        let request = Effect {
            position: held.position,
            reads: held.reads.as_ref(),
            rung: held.rung,
            ..Effect::of(&held.operation, &held.argument)
        };
        self.handle(request, None).map(Handled::Ready)
    }
}
```

## What makes a host a host

The conformance suite takes a host that has bound two operations the
suite names, each counting its calls and answering its argument: a read,
and a non-idempotent action bound to an artifact the suite also names.
It holds the host to the contract and answers with every clause that
failed, by name, so a host that fails two is told both. A host's own
tests call it once.

<a name="chunk-contract-conformance"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-conformance` · assembles [conformance-failures](#chunk-conformance-failures) · [conformance-pending](#chunk-conformance-pending) · [conformance-batch](#chunk-conformance-batch)</sub>

```rust {#contract-conformance}
/// The conformance suite a host runs against itself.
pub mod conformance {
    use super::*;

    fn named(op: &str) -> OperationId {
        OperationId { interface: "conformance".into(), op: op.into() }
    }

    /// The read the suite expects bound: [`Declaration::read`], part of
    /// the host, answering its argument.
    pub fn read() -> OperationId {
        named("read")
    }

    /// The action the suite expects bound: `non_idempotent`,
    /// consequential, bound to [`artifact`], answering its argument.
    pub fn act() -> OperationId {
        named("act")
    }

    /// An operation the suite expects bound to nothing.
    pub fn absent() -> OperationId {
        named("absent")
    }

    /// What [`act`] declares.
    pub fn acts() -> Declaration {
        Declaration {
            side_effect: EffectCeiling::NonIdempotent,
            recovery: Recovery::Consequential { probe: false },
            durability: DurabilityClass::WorldChanging,
            withdrawal: None,
            by_reference: false,
            on_park: OnPark::Wait,
        }
    }

    /// The artifact the suite expects [`act`] bound to.
    pub fn artifact() -> Binding {
        Binding { artifact: "conformance:act".into(), interface: "conformance".into(), admission: "suite".into() }
    }

    /// Hold `host` to the contract. `calls` answers how many times the
    /// host's edges for [`read`] and [`act`] have run, together. The
    /// answer is every clause that failed; empty is a pass.
    pub fn check(host: &mut dyn Dispatcher, calls: &dyn Fn() -> u64) -> Vec<&'static str> {
        let mut failed = Vec::new();
        let argument = Datum::Map([("n".to_string(), Datum::Integer(7u64.into()))].into());
        let ask = |host: &mut dyn Dispatcher, grant: &Grant, operation: &OperationId| {
            dispatch(host, grant, Effect::of(operation, &argument))
        };
        let all = Grant::of(vec![read(), act(), absent()], EffectCeiling::NonIdempotent);
        let reads_only = Grant::of(vec![read(), act()], EffectCeiling::ReadOnly);
        let refusal = |answer: Result<Dispatched, Failure>| match answer {
            Err(Failure::Refused(refusal)) => Some(refusal),
            _ => None,
        };

        let before = calls();
        if !matches!(refusal(ask(host, &Grant::none(), &read())), Some(Refusal::NotGranted(_))) {
            failed.push("an operation the grant does not name is refused as not granted");
        }
        if !matches!(refusal(ask(host, &Grant::none(), &absent())), Some(Refusal::NotGranted(_))) {
            failed.push("a caller without a grant cannot tell an unbound operation from a bound one");
        }
        if !matches!(refusal(ask(host, &all, &absent())), Some(Refusal::Unbound(_))) {
            failed.push("a granted operation bound to no edge is refused as unbound");
        }
        if !matches!(refusal(ask(host, &reads_only, &act())), Some(Refusal::PastCeiling { .. })) {
            failed.push("an operation past the grant's ceiling is refused as past the ceiling");
        }
        let acting = act();
        let elsewhere = Binding { artifact: "conformance:other".into(), ..artifact() };
        let recovered = Effect { rebind: Some(&elsewhere), ..Effect::of(&acting, &argument) };
        if !matches!(refusal(dispatch(host, &all, recovered)), Some(Refusal::BindingUnavailable { .. })) {
            failed.push("a recovery whose recorded binding the host cannot make is refused");
        }
        if calls() != before {
            failed.push("a refused request reaches no edge");
        }

        match ask(host, &reads_only, &read()) {
            Ok(Dispatched { answer, binding: None }) if answer.value == argument => {}
            _ => failed.push("a granted read is performed, its value answered, with no artifact binding"),
        }
        match ask(host, &all, &act()) {
            Ok(Dispatched { answer, binding }) if answer.value == argument && binding == Some(artifact()) => {}
            _ => failed.push("a granted action is performed and answered with the binding that gave it"),
        }
        let recorded = artifact();
        let recovered = Effect { rebind: Some(&recorded), ..Effect::of(&acting, &argument) };
        match dispatch(host, &all, recovered) {
            Ok(Dispatched { binding, .. }) if binding == Some(artifact()) => {}
            _ => failed.push("a recovery naming the binding the host holds is performed under it"),
        }
        if calls() != before + 3 {
            failed.push("each admitted request reaches its edge exactly once");
        }
        failed
    }

    <<conformance-failures>>

    <<conformance-pending>>

    <<conformance-batch>>
}
```

Two more suites hold what a host does when an edge gives no answer, and
when an effect does not finish at once. They are separate calls, with
their own operations, so a host that never answers pending is not held
to settling.

The failure suite expects three operations bound, each failing as its
name says. Each kind must reach the caller as itself, an edge failure and
not a refusal, its reason still holding the edge's words, from
`dispatch` and from `start` alike: a host that turns
"outcome unknown" into "not performed" invites a retry of an effect that
may have happened.

<a name="chunk-conformance-failures"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#conformance-failures`</sub>

```rust {#conformance-failures}
/// The operations the failure suite expects bound, each declaring
/// [`fails`] and failing with the kind its name says, its reason holding
/// its argument's `why` text.
pub fn failing() -> [OperationId; 3] {
    [named("refuses"), named("unperformed"), named("unknown")]
}

/// What each of [`failing`] declares: an idempotent write that recovers
/// as an observation.
pub fn fails() -> Declaration {
    Declaration {
        side_effect: EffectCeiling::IdempotentWrite,
        recovery: Recovery::Observation,
        durability: DurabilityClass::WriteLocal,
        withdrawal: None,
        by_reference: false,
        on_park: OnPark::Wait,
    }
}

/// Hold `host` to how an edge's failure reaches its caller. `calls`
/// answers how many times the failing edges have run, together.
pub fn check_failures(host: &mut dyn Dispatcher, calls: &dyn Fn() -> u64) -> Vec<&'static str> {
    let mut failed = Vec::new();
    let argument = Datum::Map([("why".to_string(), Datum::Text("suite".into()))].into());
    let grant = Grant::of(failing().to_vec(), EffectCeiling::IdempotentWrite);
    let kinds = ["refused", "not-performed", "unknown"];
    let before = calls();
    for (operation, kind) in failing().iter().zip(kinds) {
        let as_kind = |failure: Option<Failure>| match failure {
            Some(Failure::Edge { operation: failing, failure }) => {
                failing == *operation && failure.kind() == kind && failure.reason().contains("suite")
            }
            _ => false,
        };
        if !as_kind(dispatch(host, &grant, Effect::of(operation, &argument)).err()) {
            failed.push("an edge's failure reaches dispatch's caller as its own kind and reason");
        }
        if !as_kind(start(host, &grant, Effect::of(operation, &argument)).err()) {
            failed.push("an edge's failure reaches start's caller as its own kind and reason");
        }
    }
    if calls() != before + 6 {
        failed.push("each request to a failing edge reaches it exactly once");
    }
    failed
}
```

The batch suite runs on the same host as `check`, and asks it for one
more thing: a log of what its edges were handed, each operation and the
position it stood at, in the order they ran. Four requests, a refused one
among them, must answer in their own slots and order, stand at
successive positions, and run their consequential requests in request
order.

<a name="chunk-conformance-batch"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#conformance-batch`</sub>

```rust {#conformance-batch}
/// Hold `host` to batches. `handed` answers every request the host's edges
/// for [`read`] and [`act`] have run, in the order they ran: its operation
/// and its position.
pub fn check_batch(host: &mut dyn Dispatcher, handed: &dyn Fn() -> Vec<(OperationId, Option<u64>)>) -> Vec<&'static str> {
    let mut failed = Vec::new();
    let (read, act, absent) = (read(), act(), absent());
    let grant = Grant::of(vec![read.clone(), act.clone(), absent.clone()], EffectCeiling::NonIdempotent);
    let arguments: Vec<Datum> = (1u64..=4).map(|n| Datum::Integer(n.into())).collect();
    let requests = [
        Effect::of(&act, &arguments[0]),
        Effect::of(&read, &arguments[1]),
        Effect::of(&absent, &arguments[2]),
        Effect::of(&act, &arguments[3]),
    ];
    let before = handed().len();
    let batch = start_batch(host, &grant, Some(10), &requests, Join::All);
    if batch.slots.len() != requests.len() {
        failed.push("a batch answers one slot per request");
        return failed;
    }
    let answers = |slot: &Result<Started, Failure>, argument: &Datum| {
        matches!(slot, Ok(Started { outcome: Handled::Ready(answer), .. }) if answer.value == *argument)
    };
    if ![0, 1, 3].into_iter().all(|place| answers(&batch.slots[place], &arguments[place])) {
        failed.push("each admitted request of a batch answers in its own slot, in request order");
    }
    if !matches!(batch.slots[2], Err(Failure::Refused(Refusal::Unbound(_)))) {
        failed.push("a refused request of a batch is refused in its own slot");
    }
    if !matches!(&batch.slots[0], Ok(Started { binding: Some(binding), .. }) if *binding == artifact()) {
        failed.push("each slot of a batch carries the binding that answered it");
    }
    let seen: Vec<(OperationId, Option<u64>)> = handed().into_iter().skip(before).collect();
    if seen.len() != 3 {
        failed.push("each admitted request of a batch reaches its edge once, and a refused one none");
    }
    let acts: Vec<Option<u64>> = seen.iter().filter(|(operation, _)| *operation == act).map(|(_, at)| *at).collect();
    if acts != [Some(10), Some(13)] {
        failed.push("a batch's consequential requests run in request order, each at its own position");
    }
    if !seen.contains(&(read.clone(), Some(11))) {
        failed.push("a batch's requests stand at successive positions");
    }
    if !batch.resumes() {
        failed.push("a batch whose every request has an outcome resumes its caller");
    }
    let firsts = [Effect::of(&read, &arguments[0]), Effect::of(&absent, &arguments[1])];
    let first = start_batch(host, &grant, None, &firsts, Join::First);
    if first.first_ready() != Some(0) || !first.resumes() {
        failed.push("a batch joined on the first resumes with the first that answered");
    }
    failed
}
```

The pending suite expects one operation that answers pending when
started and its argument when settled. A handle settles once; a handle
the host never minted, or one whose operation the settling grant no
longer names, is refused.

<a name="chunk-conformance-pending"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#conformance-pending`</sub>

```rust {#conformance-pending}
/// The operation the pending suite expects bound: a long-running
/// observation that answers pending when started and its argument when
/// settled.
pub fn wait() -> OperationId {
    named("wait")
}

/// What [`wait`] declares.
pub fn waits() -> Declaration {
    Declaration {
        side_effect: EffectCeiling::LongRunning,
        recovery: Recovery::Observation,
        durability: DurabilityClass::ReadLocal,
        withdrawal: None,
        by_reference: false,
        on_park: OnPark::Wait,
    }
}

/// Hold `host` to answering pending and settling.
pub fn check_pending(host: &mut dyn Dispatcher) -> Vec<&'static str> {
    let mut failed = Vec::new();
    let argument = Datum::Map([("n".to_string(), Datum::Integer(9u64.into()))].into());
    let grant = Grant::of(vec![wait()], EffectCeiling::LongRunning);
    let waiting = wait();
    let pending = match start(host, &grant, Effect::of(&waiting, &argument)) {
        Ok(Started { outcome: Handled::Pending(pending), .. }) if pending.operation == waiting => pending,
        _ => {
            failed.push("a started effect that does not finish at once answers pending");
            return failed;
        }
    };
    let refused_as = |answer: Result<Handled, Failure>, rule: &str| {
        matches!(answer, Err(Failure::Refused(refusal)) if refusal.rule() == rule)
    };
    if !refused_as(pending.settle_under(host, &Grant::none()), "not-granted") {
        failed.push("a settle under a grant that no longer names the operation is refused");
    }
    let forged = Pending { operation: waiting.clone(), handle: format!("{}-forged", pending.handle) };
    if !refused_as(forged.settle_under(host, &grant), "not-pending") {
        failed.push("a handle the host never minted is refused");
    }
    match pending.settle_under(host, &grant) {
        Ok(Handled::Ready(answer)) if answer.value == argument => {}
        _ => failed.push("a settled effect answers its answer"),
    }
    if !refused_as(pending.settle_under(host, &grant), "not-pending") {
        failed.push("a handle settles once");
    }
    failed
}
```

## A binding table, read

A host that launches from a file says what it binds in a binding table
(`x0k:implementation/plan-vm/vm-host`, "The vm_host process"). Each row
names one operation by the tag a program asks it by, and a role: which
piece of the machine answers it. There are five.

- **`edge`**: an edge answers it. Either a library the row names, or an
  edge the host holds itself, named by its operation (`timer/now`,
  `timer/pause`, `blob/get`, `blob/put`), or a refusal the row states.
- **`call`**: the program at an address, run as a child under the
  caller's budget.
- **`occurrence`**: a child occurrence is spawned, kept or handed on
  (`act`).
- **`await`**: the run waits for what arrives, on its own input or from a
  library that hears it, or the machine answers it from the run's own
  journal (`"input": "journal"`).
- **`egress`**: the run's own journal row is the delivery.

Bob writes a table for a program that reads the clock, loads a blob and
sends mail:

```json
{"schema": "x0k-runtime.binding-table/v2",
 "interface": "mailer",
 "ops": [
   {"op": "now", "role": "edge", "edge": "timer/now", "interface": "clock"},
   {"op": "load", "role": "edge", "edge": "blob/get", "dir": "blobs"},
   {"op": "send", "role": "edge", "library": "libmail.so", "entry": "mail_send",
    "effect": "non_idempotent"}]}
```

`table::read` answers the rows as operations of this contract:

```text
clock/now    read_only, an observation, read-local              the host's timer/now
mailer/load  read_only, an observation, read-local              the host's blob/get
mailer/send  non_idempotent, consequential, world-changing      libmail.so, by the table
```

A row's interface is the one it names, else the table's, else
`program`, the interface of tags nobody has named an interface for. A
table written before rows had interfaces therefore reads as it did, every
operation `program/<tag>`. Two rows may not share a tag, whatever their
interfaces: a program asks by the tag alone, so the tag is what binds
once.

The role, and for an edge what answers it, decide the declaration,
because they are what the host does when the operation is asked:

| Row | Side effect | Recovery | Durability |
|---|---|---|---|
| `await`; an `edge` the host holds as `timer/now`, `timer/pause` or `blob/get`; an `edge` that is a refusal | `read_only` | observation | read-local |
| an `edge` the host holds as `blob/put` | `idempotent_write` | observation | write-local |
| `egress` | `external_effect` | observation | world-changing |
| a library `edge`, class `read-local` | `read_only` | observation | read-local |
| a library `edge`, class `write-local` | `idempotent_write` | observation | write-local |
| a library `edge`, class `world-changing` or none | `external_effect` | consequential, no probe | world-changing |
| `occurrence`, act `spawn` | `external_effect` | consequential, with a probe | world-changing |
| `occurrence`, act `keep` or `detach` | `external_effect` | consequential, no probe | world-changing |
| `call` | the widest class of the table's other rows, at least `long_running` | observation | world-changing |

An egress row is an observation because the host answers it `0` and its
journal row is the delivery: asking again after a crash delivers nothing
twice. A spawn has a probe because the children library answers whether
the child a position names was started. A call runs a child program
bound by the same table, so it can do whatever the table's other rows
can, and it declares their widest class; its recovery is the child's own
replay. `timer/pause` waits, bounded, and is a test's aid, not a clock a
program should read.

A refused operation is an edge the table binds to a refusal: the row
says `refuse` with the reason, and the host answers the operation, when
it is asked, by refusing it with that reason. It touches nothing, so it
declares a read and never raises a launch's ceiling. It is an edge rather
than a role of its own because the program sees exactly what it sees of
an edge that refuses; only what stands behind the operation differs.

A library `edge` row may say `effect`, one of the five side-effect
classes, when the class its durability implies is not the one it has:
the mail edge above is world-changing and cannot be taken back, so it
says `non_idempotent`. The row is refused when the three no longer
agree, as any declaration is. `effect` on any other row is refused,
since its class is fixed by what answers it.

An `await` row that says `"input": "journal"` is a **journal read**, a
machine input: the host answers it with a finished execution's rows from
the journal the run records in
(`x0k:implementation/plan-vm/vm-host`, "A body reads its own journal").
It is an `await` rather than an `edge` because nothing outside the run
stands behind it. An edge is what a grant hands a program and what a
ceiling bounds, and the run's own journal is neither: every run has it,
and the read only gives the program what the machine already recorded.
So there is no `journal` among the host's edges, and an `edge` row that
names one is refused as an edge no host holds. An await row names no
other input, and a journal read names no library.

A row a library answers is bound to that library as its artifact: a
library `edge`, an `await` that names a library and an `occurrence` that
detaches to the library it names, a spawning or keeping `occurrence` to
the table's `children` library, and such a row in a table with no
`children` is refused. The other rows are part of the host and have no
binding.

The schema before this one spelled the same rows with thirteen roles,
one per piece of the host that answered them. `read` still reads it, as
the rows the five roles say: `clock`, `pause`, `store` and `put` as the
host's edges, `refused` as an edge's refusal, `input` and `hear` as
`await`, `spawn`, `keep` and `detach` as `occurrence`. It spells a
journal read as the role `journal-read`. What a host launches from either
is the same.

`read` opens nothing and binds nothing. It is the part of a table every
host must agree on. What a `dir` holds, how a library is opened and what
`context` and `arg` mean stay with the host that launches from the table.

<a name="chunk-contract-binding-table"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-binding-table`</sub>

```rust {#contract-binding-table}
/// A host's binding table, read as the operations it binds.
pub mod table {
    use super::*;

    /// The schema of the table read here.
    pub const SCHEMA: &str = "x0k-runtime.binding-table/v2";

    /// The schema before this one, which `read` still reads.
    pub const SCHEMA_V1: &str = "x0k-runtime.binding-table/v1";

    /// The interface of a row that names none, in a table that names none.
    pub const UNNAMED: &str = "program";

    /// The admission a row's binding names: the table bound it.
    pub const ADMISSION: &str = "binding-table";

    /// The edges a host holds itself, which an `edge` row names instead of
    /// a library.
    pub const HOST_EDGES: [&str; 4] = ["timer/now", "timer/pause", "blob/get", "blob/put"];

    /// The input an `await` row names when the machine answers it from the
    /// journal the run records in.
    pub const JOURNAL_INPUT: &str = "journal";

    /// Which piece of the machine answers a row's operation.
    #[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
    pub enum Role {
        Edge,
        Call,
        Occurrence,
        Await,
        Egress,
    }

    impl Role {
        pub const ALL: [Role; 5] = [Role::Edge, Role::Call, Role::Occurrence, Role::Await, Role::Egress];

        pub const fn as_str(self) -> &'static str {
            match self {
                Role::Edge => "edge",
                Role::Call => "call",
                Role::Occurrence => "occurrence",
                Role::Await => "await",
                Role::Egress => "egress",
            }
        }

        /// The role `name` spells, or `None`.
        pub fn parse(name: &str) -> Option<Role> {
            Role::ALL.into_iter().find(|role| role.as_str() == name)
        }
    }

    impl fmt::Display for Role {
        fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
            f.write_str(self.as_str())
        }
    }

    /// What an occurrence row does to a child.
    #[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
    pub enum Act {
        Spawn,
        Keep,
        Detach,
    }

    impl Act {
        pub const ALL: [Act; 3] = [Act::Spawn, Act::Keep, Act::Detach];

        pub const fn as_str(self) -> &'static str {
            match self {
                Act::Spawn => "spawn",
                Act::Keep => "keep",
                Act::Detach => "detach",
            }
        }
    }

    /// What stands behind a row's operation, within its role.
    #[derive(Clone, Debug, PartialEq, Eq, Hash)]
    pub enum Answers {
        /// The library the row's binding names.
        Library,
        /// An edge the host holds itself, by its name in [`HOST_EDGES`].
        HostEdge(&'static str),
        /// A refusal, with the reason the row states.
        Refusal(String),
        /// The run's own input, for an await.
        Input,
        /// The journal the run records in, for an await: a machine input,
        /// never an edge a grant names.
        Journal,
        /// A child occurrence, by what is done to it.
        Child(Act),
        /// The host's own machinery for the role: a call or an egress.
        Host,
    }

    /// One row, as an operation of the contract.
    #[derive(Clone, Debug, PartialEq, Eq)]
    pub struct Row {
        pub operation: OperationId,
        pub role: Role,
        pub answers: Answers,
        pub declared: Declaration,
        /// The library that answers the row, or `None` for a row that is
        /// part of the host.
        pub binding: Option<Binding>,
    }
```

A row is read in two steps. Its role and what answers it come from its
spelling, in either schema, so every check after that sees only the five
roles; then the declaration and the binding follow from those, as the
table above says.

<a name="chunk-contract-binding-row-faults"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-binding-row-faults`</sub>

```rust {#contract-binding-row-faults}
    /// Why a row is not an operation.
    #[derive(Clone, Debug, PartialEq, Eq)]
    pub enum RowFault {
        UnknownRole(String),
        NotAnOperation(NotAnOperation),
        UnknownClass(UnknownClass),
        UnknownEffect(String),
        /// `effect` on a row whose class is fixed by what answers it.
        EffectOnRole(Role),
        Inconsistent(Inconsistent),
        /// The row is answered by a library, and none is named.
        NoLibrary,
        /// An earlier row binds the same tag.
        BoundTwice,
        /// An edge row names an edge no host holds.
        UnknownEdge(String),
        /// An occurrence row names no act, or one that is none of the three.
        UnknownAct(Option<String>),
        /// A refusing row states no reason.
        NoReason,
        /// An await row names an input the machine does not answer.
        UnknownInput(String),
        /// An await row names both the journal and a library to hear.
        JournalHeard,
    }

    impl fmt::Display for RowFault {
        fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
            match self {
                RowFault::UnknownRole(role) => write!(f, "it names the role {role:?}, which no host binds"),
                RowFault::NotAnOperation(error) => write!(f, "{error}"),
                RowFault::UnknownClass(error) => write!(f, "{error}"),
                RowFault::UnknownEffect(effect) => write!(f, "{effect:?} is not a side-effect class"),
                RowFault::EffectOnRole(role) => {
                    write!(f, "this {role} row's class is fixed by what answers it, and it says `effect`")
                }
                RowFault::Inconsistent(error) => write!(f, "{error}"),
                RowFault::NoLibrary => f.write_str("a library answers it, and it names none"),
                RowFault::BoundTwice => f.write_str("an earlier row binds the same tag"),
                RowFault::UnknownEdge(edge) => write!(f, "it names the edge {edge:?}, which no host holds"),
                RowFault::UnknownAct(Some(act)) => write!(f, "{act:?} is not an act (spawn, keep, detach)"),
                RowFault::UnknownAct(None) => f.write_str("an occurrence row names no act"),
                RowFault::NoReason => f.write_str("a refusing row states no reason"),
                RowFault::UnknownInput(input) => {
                    write!(f, "it names the input {input:?}, and an await hears the run's input or reads {JOURNAL_INPUT:?}")
                }
                RowFault::JournalHeard => f.write_str("a journal read is the machine's, and it names a library"),
            }
        }
    }

    /// Why a text is not a binding table.
    #[derive(Clone, Debug, PartialEq, Eq)]
    pub enum Unreadable {
        /// Not JSON of the table's shape; the parser's words.
        Shape(String),
        /// Another schema, which is what it says it is.
        Schema(String),
        /// The row for the tag `op` is not an operation.
        Row { op: String, fault: RowFault },
    }

    impl fmt::Display for Unreadable {
        fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
            match self {
                Unreadable::Shape(why) => write!(f, "not a binding table: {why}"),
                Unreadable::Schema(schema) => {
                    write!(f, "its schema is {schema:?}, and this reads {SCHEMA:?} or {SCHEMA_V1:?}")
                }
                Unreadable::Row { op, fault } => write!(f, "the row for {op:?}: {fault}"),
            }
        }
    }

    impl std::error::Error for Unreadable {}

    #[derive(Deserialize)]
    struct Wire {
        schema: String,
        interface: Option<String>,
        children: Option<WireChildren>,
        ops: Vec<WireRow>,
    }

    #[derive(Deserialize)]
    struct WireChildren {
        library: String,
    }

    #[derive(Deserialize)]
    struct WireRow {
        op: String,
        role: String,
        interface: Option<String>,
        library: Option<String>,
        class: Option<String>,
        effect: Option<String>,
        edge: Option<String>,
        act: Option<String>,
        refuse: Option<String>,
        reason: Option<String>,
        input: Option<String>,
    }
```

The current spelling names the role and, for an edge, an occurrence or
an await, what answers it. The earlier spelling's thirteen roles each
name one of those pairs outright.

<a name="chunk-contract-binding-row-spelling"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-binding-row-spelling`</sub>

```rust {#contract-binding-row-spelling}
    /// The role and what answers a row spelled in the current schema.
    fn spelled(row: &WireRow) -> Result<(Role, Answers), RowFault> {
        let role = Role::parse(&row.role).ok_or_else(|| RowFault::UnknownRole(row.role.clone()))?;
        let answers = match role {
            Role::Edge => match (&row.edge, &row.refuse) {
                (Some(edge), _) => HOST_EDGES
                    .into_iter()
                    .find(|held| *held == edge.as_str())
                    .map(Answers::HostEdge)
                    .ok_or_else(|| RowFault::UnknownEdge(edge.clone()))?,
                (None, Some(reason)) => Answers::Refusal(reason.clone()),
                (None, None) => Answers::Library,
            },
            Role::Await => match (row.input.as_deref(), &row.library) {
                (None, Some(_)) => Answers::Library,
                (None, None) => Answers::Input,
                (Some(JOURNAL_INPUT), None) => Answers::Journal,
                (Some(JOURNAL_INPUT), Some(_)) => return Err(RowFault::JournalHeard),
                (Some(input), _) => return Err(RowFault::UnknownInput(input.to_string())),
            },
            Role::Occurrence => {
                let act = Act::ALL.into_iter().find(|act| row.act.as_deref() == Some(act.as_str()));
                Answers::Child(act.ok_or_else(|| RowFault::UnknownAct(row.act.clone()))?)
            }
            Role::Call | Role::Egress => Answers::Host,
        };
        Ok((role, answers))
    }

    /// The role and what answers a row spelled in the earlier schema.
    fn spelled_v1(row: &WireRow) -> Result<(Role, Answers), RowFault> {
        Ok(match row.role.as_str() {
            "edge" => (Role::Edge, Answers::Library),
            "clock" => (Role::Edge, Answers::HostEdge("timer/now")),
            "pause" => (Role::Edge, Answers::HostEdge("timer/pause")),
            "store" => (Role::Edge, Answers::HostEdge("blob/get")),
            "put" => (Role::Edge, Answers::HostEdge("blob/put")),
            "refused" => (Role::Edge, Answers::Refusal(row.reason.clone().ok_or(RowFault::NoReason)?)),
            "input" => (Role::Await, Answers::Input),
            "hear" => (Role::Await, Answers::Library),
            "journal-read" => (Role::Await, Answers::Journal),
            "spawn" => (Role::Occurrence, Answers::Child(Act::Spawn)),
            "keep" => (Role::Occurrence, Answers::Child(Act::Keep)),
            "detach" => (Role::Occurrence, Answers::Child(Act::Detach)),
            "call" => (Role::Call, Answers::Host),
            "egress" => (Role::Egress, Answers::Host),
            other => return Err(RowFault::UnknownRole(other.to_string())),
        })
    }

    /// What a row declares, before a call row is widened.
    fn declared(
        role: Role,
        answers: &Answers,
        class: Option<DurabilityClass>,
        effect: Option<EffectCeiling>,
    ) -> Result<Declaration, Inconsistent> {
        use DurabilityClass::{ReadLocal, WorldChanging, WriteLocal};
        match (role, answers) {
            (Role::Edge, Answers::HostEdge("blob/put")) => {
                Declaration::new(EffectCeiling::IdempotentWrite, Recovery::Observation, WriteLocal)
            }
            (Role::Edge, Answers::Library) => match class.unwrap_or_default() {
                ReadLocal => {
                    Declaration::new(effect.unwrap_or(EffectCeiling::ReadOnly), Recovery::Observation, ReadLocal)
                }
                WriteLocal => Declaration::new(
                    effect.unwrap_or(EffectCeiling::IdempotentWrite),
                    Recovery::Observation,
                    WriteLocal,
                ),
                WorldChanging => Declaration::consequential(effect.unwrap_or(EffectCeiling::ExternalEffect), false),
            },
            (Role::Edge, _) | (Role::Await, _) => Ok(Declaration::read()),
            (Role::Egress, _) => Declaration::new(EffectCeiling::ExternalEffect, Recovery::Observation, WorldChanging),
            (Role::Occurrence, Answers::Child(Act::Spawn)) => Declaration::consequential(EffectCeiling::ExternalEffect, true),
            (Role::Occurrence, _) => Declaration::consequential(EffectCeiling::ExternalEffect, false),
            (Role::Call, _) => Declaration::new(EffectCeiling::LongRunning, Recovery::Observation, WorldChanging),
        }
    }
```

The rest of reading is the checks every row passes whichever way it was
spelled: its operation, a tag bound once, an edge's class and effect,
and the library its binding names.

<a name="chunk-contract-binding-read"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-binding-read`</sub>

```rust {#contract-binding-read}
    /// The operations the binding table `text` binds, in its order.
    pub fn read(text: &str) -> Result<Vec<Row>, Unreadable> {
        let wire: Wire = serde_json::from_str(text).map_err(|error| Unreadable::Shape(error.to_string()))?;
        let spelling = match wire.schema.as_str() {
            SCHEMA => spelled,
            SCHEMA_V1 => spelled_v1,
            _ => return Err(Unreadable::Schema(wire.schema)),
        };
        let mut rows: Vec<Row> = Vec::with_capacity(wire.ops.len());
        for row in &wire.ops {
            let refused = |fault| Unreadable::Row { op: row.op.clone(), fault };
            let (role, answers) = spelling(row).map_err(refused)?;
            let interface = row.interface.as_deref().or(wire.interface.as_deref()).unwrap_or(UNNAMED);
            let operation =
                OperationId::new(interface, &row.op).map_err(|error| refused(RowFault::NotAnOperation(error)))?;
            if rows.iter().any(|earlier| earlier.operation.op() == row.op) {
                return Err(refused(RowFault::BoundTwice));
            }
            let library_edge = role == Role::Edge && answers == Answers::Library;
            let class = match (library_edge, &row.class) {
                (true, Some(class)) => {
                    Some(class.parse::<DurabilityClass>().map_err(|error| refused(RowFault::UnknownClass(error)))?)
                }
                _ => None,
            };
            let effect = match (library_edge, &row.effect) {
                (_, None) => None,
                (true, Some(effect)) => Some(
                    EffectCeiling::from_class_str(effect)
                        .ok_or_else(|| refused(RowFault::UnknownEffect(effect.clone())))?,
                ),
                (false, Some(_)) => return Err(refused(RowFault::EffectOnRole(role))),
            };
            let declared =
                declared(role, &answers, class, effect).map_err(|error| refused(RowFault::Inconsistent(error)))?;
            let library = match &answers {
                Answers::Library | Answers::Child(Act::Detach) => Some(row.library.as_ref()),
                Answers::Child(Act::Spawn | Act::Keep) => Some(wire.children.as_ref().map(|children| &children.library)),
                _ => None,
            };
            let binding = match library {
                Some(Some(library)) => Some(Binding {
                    artifact: library.clone(),
                    interface: interface.to_string(),
                    admission: ADMISSION.to_string(),
                }),
                Some(None) => return Err(refused(RowFault::NoLibrary)),
                None => None,
            };
            rows.push(Row { operation, role, answers, declared, binding });
        }
        let widest = rows
            .iter()
            .filter(|row| row.role != Role::Call)
            .map(|row| row.declared.side_effect())
            .max()
            .unwrap_or(EffectCeiling::LongRunning)
            .max(EffectCeiling::LongRunning);
        for row in rows.iter_mut().filter(|row| row.role == Role::Call) {
            row.declared = Declaration { side_effect: widest, by_reference: false, ..row.declared };
        }
        Ok(rows)
    }

    #[cfg(test)]
    mod tests {
        use super::*;

        fn table(ops: &str) -> String {
            format!(r#"{{"schema": "{SCHEMA}", "children": {{"library": "libkids.so", "prefix": "kids"}}, "ops": [{ops}]}}"#)
        }

        fn table_v1(ops: &str) -> String {
            format!(r#"{{"schema": "{SCHEMA_V1}", "children": {{"library": "libkids.so", "prefix": "kids"}}, "ops": [{ops}]}}"#)
        }

        #[test]
        fn a_row_reads_as_an_operation_with_what_its_role_declares() {
            let text = r#"{"schema": "x0k-runtime.binding-table/v2", "interface": "mailer", "context": {"pass": 1},
                "ops": [
                  {"op": "now", "role": "edge", "edge": "timer/now", "interface": "clock"},
                  {"op": "load", "role": "edge", "edge": "blob/get", "dir": "blobs"},
                  {"op": "send", "role": "edge", "library": "libmail.so", "entry": "mail_send",
                   "effect": "non_idempotent"}]}"#;
            let rows = read(text).unwrap();
            let spelled: Vec<String> = rows.iter().map(|row| row.operation.to_string()).collect();
            assert_eq!(spelled, ["clock/now", "mailer/load", "mailer/send"]);
            assert_eq!((rows[0].declared, &rows[0].binding), (Declaration::read(), &None));
            assert_eq!(rows[0].answers, Answers::HostEdge("timer/now"));
            assert_eq!(rows[1].declared, Declaration::read());
            assert_eq!(rows[2].declared, Declaration::consequential(EffectCeiling::NonIdempotent, false).unwrap());
            let bound = Binding {
                artifact: "libmail.so".into(),
                interface: "mailer".into(),
                admission: ADMISSION.into(),
            };
            assert_eq!(rows[2].binding, Some(bound));
        }

        #[test]
        fn a_table_that_names_no_interface_binds_program_operations() {
            let rows = read(&table(
                r#"{"op": "gnow", "role": "edge", "edge": "timer/now"}, {"op": "gput", "role": "edge", "edge": "blob/put", "dir": "b"}"#,
            ))
            .unwrap();
            assert_eq!(rows[0].operation, OperationId::new(UNNAMED, "gnow").unwrap());
            let writes =
                Declaration::new(EffectCeiling::IdempotentWrite, Recovery::Observation, DurabilityClass::WriteLocal);
            assert_eq!(Ok(rows[1].declared), writes);
        }

        #[test]
        fn every_row_declares_and_the_library_rows_are_bound() {
            let rows = [
                (r#"{"op": "g", "role": "edge", "library": "lib.so", "entry": "e"}"#, Some("lib.so"), false),
                (r#"{"op": "g", "role": "edge", "edge": "timer/now"}"#, None, true),
                (r#"{"op": "g", "role": "edge", "edge": "timer/pause"}"#, None, true),
                (r#"{"op": "g", "role": "edge", "edge": "blob/get", "dir": "d"}"#, None, true),
                (r#"{"op": "g", "role": "edge", "edge": "blob/put", "dir": "d"}"#, None, false),
                (r#"{"op": "g", "role": "edge", "refuse": "not here"}"#, None, true),
                (r#"{"op": "g", "role": "await"}"#, None, true),
                (r#"{"op": "g", "role": "await", "library": "lib.so", "entry": "e"}"#, Some("lib.so"), true),
                (r#"{"op": "g", "role": "occurrence", "act": "spawn"}"#, Some("libkids.so"), false),
                (r#"{"op": "g", "role": "occurrence", "act": "keep"}"#, Some("libkids.so"), false),
                (r#"{"op": "g", "role": "occurrence", "act": "detach", "library": "lib.so", "entry": "e"}"#, Some("lib.so"), false),
                (r#"{"op": "g", "role": "call", "dir": "d"}"#, None, false),
                (r#"{"op": "g", "role": "egress"}"#, None, false),
            ];
            for (row, artifact, reads) in rows {
                let read_rows = read(&table(row)).unwrap_or_else(|error| panic!("{row}: {error}"));
                let bound = read_rows[0].binding.as_ref().map(|binding| binding.artifact.as_str());
                assert_eq!(bound, artifact, "{row}");
                assert_eq!(read_rows[0].declared.side_effect() == EffectCeiling::ReadOnly, reads, "{row}");
            }
            assert!(Role::ALL.into_iter().all(|role| Role::parse(role.as_str()) == Some(role)));
        }

        #[test]
        fn the_earlier_spelling_reads_as_the_five_roles() {
            let pairs = [
                (r#"{"op": "g", "role": "clock"}"#, r#"{"op": "g", "role": "edge", "edge": "timer/now"}"#),
                (r#"{"op": "g", "role": "pause"}"#, r#"{"op": "g", "role": "edge", "edge": "timer/pause"}"#),
                (r#"{"op": "g", "role": "store", "dir": "d"}"#, r#"{"op": "g", "role": "edge", "edge": "blob/get"}"#),
                (r#"{"op": "g", "role": "put", "dir": "d"}"#, r#"{"op": "g", "role": "edge", "edge": "blob/put"}"#),
                (r#"{"op": "g", "role": "refused", "reason": "no"}"#, r#"{"op": "g", "role": "edge", "refuse": "no"}"#),
                (r#"{"op": "g", "role": "input"}"#, r#"{"op": "g", "role": "await"}"#),
                (r#"{"op": "g", "role": "hear", "library": "l.so", "entry": "e"}"#,
                    r#"{"op": "g", "role": "await", "library": "l.so", "entry": "e"}"#),
                (r#"{"op": "g", "role": "spawn"}"#, r#"{"op": "g", "role": "occurrence", "act": "spawn"}"#),
                (r#"{"op": "g", "role": "keep"}"#, r#"{"op": "g", "role": "occurrence", "act": "keep"}"#),
                (r#"{"op": "g", "role": "detach", "library": "l.so", "entry": "e"}"#,
                    r#"{"op": "g", "role": "occurrence", "act": "detach", "library": "l.so", "entry": "e"}"#),
                (r#"{"op": "g", "role": "call", "dir": "d"}"#, r#"{"op": "g", "role": "call"}"#),
                (r#"{"op": "g", "role": "egress"}"#, r#"{"op": "g", "role": "egress"}"#),
                (r#"{"op": "g", "role": "edge", "library": "l.so", "entry": "e", "class": "read-local"}"#,
                    r#"{"op": "g", "role": "edge", "library": "l.so", "entry": "e", "class": "read-local"}"#),
            ];
            for (earlier, current) in pairs {
                assert_eq!(read(&table_v1(earlier)), read(&table(current)), "{earlier}");
            }
            let fault = read(&table_v1(r#"{"op": "g", "role": "refused"}"#)).unwrap_err();
            assert_eq!(fault, Unreadable::Row { op: "g".into(), fault: RowFault::NoReason });
        }

        #[test]
        fn a_journal_read_is_an_await_the_machine_answers_and_never_an_edge() {
            let rows = read(&table(r#"{"op": "walked", "role": "await", "input": "journal"}"#)).unwrap();
            assert_eq!((rows[0].role, &rows[0].answers, rows[0].declared, &rows[0].binding),
                (Role::Await, &Answers::Journal, Declaration::read(), &None));
            assert_eq!(read(&table_v1(r#"{"op": "walked", "role": "journal-read"}"#)), Ok(rows));
            let fault = |row: &str| match read(&table(row)) {
                Err(Unreadable::Row { fault, .. }) => fault,
                other => panic!("{row}: {other:?}"),
            };
            let heard = r#"{"op": "g", "role": "await", "input": "journal", "library": "l.so", "entry": "e"}"#;
            assert_eq!(fault(heard), RowFault::JournalHeard);
            assert_eq!(fault(r#"{"op": "g", "role": "await", "input": "clock"}"#), RowFault::UnknownInput("clock".into()));
            for edge in [JOURNAL_INPUT, "journal/read"] {
                assert_eq!(fault(&format!(r#"{{"op": "g", "role": "edge", "edge": "{edge}"}}"#)),
                    RowFault::UnknownEdge(edge.into()), "a journal read is never an edge a grant names");
            }
        }

        #[test]
        fn an_edge_row_declares_by_its_class() {
            let of = |fields: &str| {
                read(&table(&format!(r#"{{"op": "g", "role": "edge", "library": "l.so", "entry": "e"{fields}}}"#)))
                    .map(|rows| rows[0].declared)
            };
            assert_eq!(of(r#", "class": "read-local""#), Ok(Declaration::read()));
            assert_eq!(of("").unwrap(), Declaration::consequential(EffectCeiling::ExternalEffect, false).unwrap());
            assert_eq!(of(r#", "class": "write-local""#).unwrap().side_effect(), EffectCeiling::IdempotentWrite);
            let fault = |fields: &str| match of(fields) {
                Err(Unreadable::Row { fault, .. }) => fault,
                other => panic!("{fields}: {other:?}"),
            };
            assert_eq!(
                fault(r#", "class": "write-local", "effect": "read_only""#),
                RowFault::Inconsistent(Inconsistent::ReadOnlyNotAnObservedRead),
            );
            assert_eq!(fault(r#", "effect": "harmless""#), RowFault::UnknownEffect("harmless".into()));
            assert!(matches!(fault(r#", "class": "observation""#), RowFault::UnknownClass(_)));
        }

        #[test]
        fn a_call_declares_the_widest_class_its_table_binds() {
            let call = |rest: &str| {
                let rows = read(&table(&format!(r#"{{"op": "gcall", "role": "call", "dir": "p"}}{rest}"#))).unwrap();
                rows[0].declared.side_effect()
            };
            assert_eq!(call(""), EffectCeiling::LongRunning);
            assert_eq!(call(r#", {"op": "gnow", "role": "edge", "edge": "timer/now"}"#), EffectCeiling::LongRunning);
            assert_eq!(call(r#", {"op": "gout", "role": "egress"}"#), EffectCeiling::ExternalEffect);
            let mail = r#", {"op": "s", "role": "edge", "library": "l.so", "entry": "e", "effect": "non_idempotent"}"#;
            assert_eq!(call(mail), EffectCeiling::NonIdempotent);
        }

        #[test]
        fn what_is_not_a_table_or_not_an_operation_is_refused_by_name() {
            let fault = |ops: &str| match read(&table(ops)) {
                Err(Unreadable::Row { op, fault }) => (op, fault),
                other => panic!("{ops}: {other:?}"),
            };
            assert_eq!(fault(r#"{"op": "g", "role": "callback"}"#), ("g".into(), RowFault::UnknownRole("callback".into())));
            assert_eq!(fault(r#"{"op": "g", "role": "clock"}"#).1, RowFault::UnknownRole("clock".into()),
                "the earlier spelling's roles are read only under its schema");
            let twice = r#"{"op": "g", "role": "egress"}, {"op": "g", "role": "await", "interface": "other"}"#;
            assert_eq!(fault(twice), ("g".into(), RowFault::BoundTwice));
            assert_eq!(fault(r#"{"op": "g", "role": "occurrence", "act": "detach"}"#).1, RowFault::NoLibrary);
            assert_eq!(fault(r#"{"op": "g", "role": "egress", "effect": "read_only"}"#).1, RowFault::EffectOnRole(Role::Egress));
            let held = r#"{"op": "g", "role": "edge", "edge": "blob/put", "effect": "read_only"}"#;
            assert_eq!(fault(held).1, RowFault::EffectOnRole(Role::Edge));
            assert_eq!(fault(r#"{"op": "g", "role": "edge", "edge": "fs/read"}"#).1, RowFault::UnknownEdge("fs/read".into()));
            assert_eq!(fault(r#"{"op": "g", "role": "occurrence"}"#).1, RowFault::UnknownAct(None));
            assert_eq!(fault(r#"{"op": "g", "role": "occurrence", "act": "fork"}"#).1, RowFault::UnknownAct(Some("fork".into())));
            assert!(matches!(fault(r#"{"op": "g", "role": "egress", "interface": "a/b"}"#).1, RowFault::NotAnOperation(_)));
            let orphan = format!(r#"{{"schema": "{SCHEMA}", "ops": [{{"op": "g", "role": "occurrence", "act": "spawn"}}]}}"#);
            assert_eq!(read(&orphan), Err(Unreadable::Row { op: "g".into(), fault: RowFault::NoLibrary }));
            let other = r#"{"schema": "servitor.binding-table/v1", "ops": []}"#;
            assert_eq!(read(other), Err(Unreadable::Schema("servitor.binding-table/v1".into())));
            assert!(matches!(read("{}"), Err(Unreadable::Shape(_))));
            assert!(matches!(read(r#"{"schema": "x", "ops": [{"role": "egress"}]}"#), Err(Unreadable::Shape(_))));
        }
    }
}
```

## The gate

<a name="chunk-contract-tests"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-tests` · assembles [contract-hardening-tests](#chunk-contract-hardening-tests)</sub>

```rust {#contract-tests}
#[cfg(test)]
mod tests {
    use super::*;
    use std::cell::{Cell, RefCell};

    fn counted<'e>(calls: &'e Cell<u64>) -> Bound<'e> {
        let echo = move |request: Effect<'_>| {
            calls.set(calls.get() + 1);
            Ok(EffectResult::of(request.argument.clone()))
        };
        Bound::new()
            .bind(conformance::read(), Declaration::read(), echo)
            .bind_artifact(conformance::act(), conformance::acts(), conformance::artifact(), echo)
    }

    #[test]
    fn a_table_of_closures_is_a_host() {
        let calls = Cell::new(0);
        let mut host = counted(&calls);
        assert_eq!(conformance::check(&mut host, &|| calls.get()), Vec::<&str>::new());
    }

    #[test]
    fn a_probe_answers_for_its_operation_and_a_host_with_none_cannot_say() {
        let (act, read) = (conformance::act(), conformance::read());
        let found = EffectResult::of(Datum::Text("held".into()));
        let answered = found.clone();
        let mut host = Bound::new()
            .bind(read.clone(), Declaration::read(), |request: Effect<'_>| Ok(EffectResult::of(request.argument.clone())))
            .bind_probed(act.clone(), conformance::acts(),
                |_: Effect<'_>| Err(EdgeFailure::Unknown("the reply was lost".into())),
                move |_: Effect<'_>| Ok(Probed::Happened(answered.clone())));
        let argument = Datum::Null;
        assert_eq!(host.probe(Effect::of(&act, &argument), None), Ok(Probed::Happened(found)));
        assert_eq!(host.probe(Effect::of(&read, &argument), None), Ok(Probed::Unknowable));
        let absent = conformance::absent();
        assert_eq!(host.probe(Effect::of(&absent, &argument), None), Err(Failure::Refused(Refusal::Unbound(absent))));
    }

    #[test]
    fn admission_is_dispatch_without_the_edge() {
        let calls = Cell::new(0);
        let host = counted(&calls);
        let all = Grant::of(
            vec![conformance::read(), conformance::act(), conformance::absent()],
            EffectCeiling::NonIdempotent,
        );
        let argument = Datum::Null;
        let (act, absent) = (conformance::act(), conformance::absent());
        let admitted = Admission::of(&host, &all, &Effect::of(&act, &argument)).unwrap();
        let expected =
            Admission { declared: conformance::acts(), binding: Some(conformance::artifact()), program: None, reads: None, arguments: ArgumentScopes::default() };
        assert_eq!(admitted, expected);
        assert_eq!(Admission::of(&host, &all, &Effect::of(&absent, &argument)), Err(Refusal::Unbound(absent.clone())));
        assert_eq!(Admission::of(&host, &Grant::none(), &Effect::of(&act, &argument)), Err(Refusal::NotGranted(act)));
        assert_eq!(calls.get(), 0, "admission performs nothing");
    }

    #[test]
    fn each_refusal_crosses_under_its_own_rule_name() {
        let operation = conformance::act();
        let (class, ceiling) = (EffectCeiling::NonIdempotent, EffectCeiling::ReadOnly);
        let rules = [
            Refusal::NotGranted(operation.clone()).rule(),
            Refusal::Unbound(operation.clone()).rule(),
            Refusal::PastCeiling { operation: operation.clone(), class, ceiling }.rule(),
            Refusal::BindingUnavailable { operation: operation.clone(), recorded: conformance::artifact() }.rule(),
            Refusal::OutsideReadSet { operation: operation.clone(), scope: "cell/tally/count".into() }.rule(),
            Refusal::NotSupplied { operation: operation.clone(), supplier: "a tenant".into(), why: "down".into() }.rule(),
            Refusal::Conflicting { operation, suppliers: ("a tenant".into(), "the node".into()) }.rule(),
        ];
        assert_eq!(rules, ["not-granted", "unbound", "past-ceiling", "binding-unavailable", "outside-read-set", "not-supplied",
            "conflicting"]);
    }

    #[test]
    fn the_suite_names_what_a_wrong_host_gets_wrong() {
        /// Says every operation is a bound read and that any binding will
        /// do, so no rule can stop it.
        struct Careless<'e>(Bound<'e>);
        impl Dispatcher for Careless<'_> {
            fn declaration_of(&self, _: &OperationId) -> Option<Declaration> {
                Some(Declaration::read())
            }
            fn binding_of(&self, operation: &OperationId) -> Option<Binding> {
                self.0.binding_of(operation)
            }
            fn can_bind(&self, _: &OperationId, _: &Binding) -> bool {
                true
            }
            fn handle(&mut self, request: Effect<'_>, binding: Option<&Binding>) -> Result<EffectResult, Failure> {
                if request.operation == &conformance::absent() {
                    return Ok(EffectResult::default());
                }
                self.0.handle(request, binding)
            }
        }
        let calls = Cell::new(0);
        let mut host = Careless(counted(&calls));
        let failed = conformance::check(&mut host, &|| calls.get());
        for clause in [
            "a granted operation bound to no edge is refused as unbound",
            "an operation past the grant's ceiling is refused as past the ceiling",
            "a recovery whose recorded binding the host cannot make is refused",
            "a refused request reaches no edge",
        ] {
            assert!(failed.contains(&clause), "{clause}: {failed:?}");
        }
        // The grant's names are checked before the host is asked anything,
        // so even this host cannot be probed without a grant.
        assert!(!failed.contains(&"a caller without a grant cannot tell an unbound operation from a bound one"));
    }

    #[test]
    fn an_operation_id_is_interface_slash_op() {
        let id = OperationId::parse("grove/plant_seed").unwrap();
        assert_eq!((id.interface(), id.op(), id.to_string().as_str()), ("grove", "plant_seed", "grove/plant_seed"));
        assert_eq!(OperationId::parse("/grove/plant_seed").unwrap(), id);
        for wrong in ["plant_seed", "grove/", "/plant_seed", "a/b/c", "", " grove/x"] {
            assert!(OperationId::parse(wrong).is_err(), "{wrong:?}");
        }
        let spelled = serde_json::to_string(&id).unwrap();
        assert_eq!(spelled, "\"grove/plant_seed\"");
        assert_eq!(serde_json::from_str::<OperationId>(&spelled).unwrap(), id);
        assert!(serde_json::from_str::<OperationId>("\"nope\"").is_err());
    }

    #[test]
    fn the_durability_class_strings_round_trip() {
        for class in DurabilityClass::ALL {
            assert_eq!(class.as_str().parse::<DurabilityClass>(), Ok(class));
        }
        assert!("observation".parse::<DurabilityClass>().is_err(), "a recovery declaration is not a class");
    }

    #[test]
    fn a_declaration_that_contradicts_itself_cannot_be_made() {
        use DurabilityClass::{ReadLocal, WorldChanging, WriteLocal};
        let (observed, kept) = (Recovery::Observation, Recovery::Consequential { probe: true });
        assert_eq!(Declaration::new(EffectCeiling::ReadOnly, observed, ReadLocal), Ok(Declaration::read()));
        assert!(Declaration::new(EffectCeiling::IdempotentWrite, observed, WriteLocal).is_ok());
        assert!(Declaration::new(EffectCeiling::ExternalEffect, kept, WorldChanging).is_ok());
        assert_eq!(
            Declaration::new(EffectCeiling::ExternalEffect, kept, WriteLocal),
            Err(Inconsistent::ConsequentialNotWorldChanging(WriteLocal)),
        );
        for (recovery, durability) in [(kept, WorldChanging), (observed, WriteLocal), (observed, WorldChanging)] {
            assert_eq!(
                Declaration::new(EffectCeiling::ReadOnly, recovery, durability),
                Err(Inconsistent::ReadOnlyNotAnObservedRead),
            );
        }
        assert!(Declaration::consequential(EffectCeiling::ReadOnly, false).is_err());
        assert_eq!(conformance::acts(), Declaration::consequential(EffectCeiling::NonIdempotent, false).unwrap());
        for durability in [WriteLocal, WorldChanging] {
            assert_eq!(Declaration::new(EffectCeiling::NonIdempotent, observed, durability),
                Err(Inconsistent::NonIdempotentObserved), "{durability}");
        }
        assert!(Declaration::new(EffectCeiling::ExternalEffect, observed, WorldChanging).is_ok(),
            "an external effect that is there either way may be asked again");
    }

    #[test]
    fn a_declaration_read_back_is_checked_as_one_made() {
        let kept = Declaration::consequential(EffectCeiling::IdempotentWrite, true).unwrap().withdrawn_as(Withdrawal::BestEffort);
        let spelled = serde_json::to_value(kept).unwrap();
        assert_eq!(serde_json::from_value::<Declaration>(spelled.clone()).unwrap(), kept);
        let mut read_only = spelled.clone();
        read_only["side_effect"] = serde_json::to_value(EffectCeiling::ReadOnly).unwrap();
        assert!(serde_json::from_value::<Declaration>(read_only).is_err(), "a read_only consequential effect does not read back");
        let mut by_reference = spelled;
        by_reference["by_reference"] = serde_json::Value::Bool(true);
        assert!(serde_json::from_value::<Declaration>(by_reference).is_err(), "only a read is answered by reference");
    }

    #[test]
    fn every_value_round_trips_through_json() {
        let json = serde_json::json!({"a": [1, -2, 1.5, "x", null, true], "b": {"c": 18446744073709551615u64}});
        assert_eq!(Datum::from_json(&json).to_json().unwrap(), json);
        let wide = Datum::Integer(Integer::parse("340282366920938463463374607431768211456").unwrap());
        let nested = Datum::List(vec![Datum::Null, Datum::Bytes(vec![1])]);
        for value in [wide, Datum::Bytes(vec![0, 255]), Datum::Reference(Reference::Capability(7)), Datum::Float(f64::NAN), nested] {
            assert_eq!(Datum::from_json(&value.to_json().unwrap()).to_cbor(), value.to_cbor(), "{value:?} is tagged, not refused or rounded");
        }
        for wrong in ["", "-", "-0", "007", "1.0", "+1", "1e3", " 1"] {
            assert_eq!(Integer::parse(wrong), None, "{wrong:?}");
        }
        assert_eq!(Integer::parse("-9223372036854775808").unwrap().to_i64(), Some(i64::MIN));
        assert_eq!(Integer::from(0u64).as_decimal(), "0");
    }

    #[test]
    fn an_edge_that_fails_is_not_a_refusal() {
        let id = OperationId::parse("store/put").unwrap();
        let writes = Declaration::new(EffectCeiling::IdempotentWrite, Recovery::Observation, DurabilityClass::WriteLocal)
            .unwrap();
        let mut host = Bound::new().bind(id.clone(), writes, |_| Err(EdgeFailure::NotPerformed("disk full".into())));
        let grant = Grant::of(vec![id.clone()], EffectCeiling::IdempotentWrite);
        let request = Effect { position: Some(0), ..Effect::of(&id, &Datum::Null) };
        let failed = dispatch(&mut host, &grant, request);
        let expected = Failure::Edge { operation: id, failure: EdgeFailure::NotPerformed("disk full".into()) };
        assert_eq!(failed, Err(expected));
    }

    <<contract-hardening-tests>>
}
```

The hardening is held the same way. The table of closures passes the
failure and pending suites; a narrowed grant allows only what both
allow; a budget and a route admit what fits and refuse what does not;
and a program binding runs under the narrowed grant, or is refused when
no admission names it.

<a name="chunk-contract-hardening-tests"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-hardening-tests` · assembles [contract-request-tests](#chunk-contract-request-tests)</sub>

```rust {#contract-hardening-tests}
fn failing_host<'e>(calls: &'e Cell<u64>) -> Bound<'e> {
    let writes = conformance::fails();
    let kinds = ["refused", "not-performed", "unknown"];
    conformance::failing().into_iter().zip(kinds).fold(Bound::new(), |host, (operation, kind)| {
        host.bind(operation, writes, move |request: Effect<'_>| {
            calls.set(calls.get() + 1);
            let Datum::Map(fields) = request.argument else { return Err(EdgeFailure::Refused("no why".into())) };
            let why = match fields.get("why") {
                Some(Datum::Text(why)) => why.clone(),
                _ => String::new(),
            };
            Err(EdgeFailure::of_kind(kind, why).unwrap_or(EdgeFailure::Unknown(String::new())))
        })
    })
}

#[test]
fn the_table_of_closures_passes_the_failure_and_pending_suites() {
    let calls = Cell::new(0);
    let mut host = failing_host(&calls);
    assert_eq!(conformance::check_failures(&mut host, &|| calls.get()), Vec::<&str>::new());
    let mut waiting =
        Bound::new().bind_deferred(conformance::wait(), conformance::waits(), |request| Ok(EffectResult::of(request.argument.clone())));
    assert_eq!(conformance::check_pending(&mut waiting), Vec::<&str>::new());
    assert!(EdgeFailure::NotPerformed(String::new()).retryable());
    assert!(!EdgeFailure::Unknown(String::new()).retryable() && !EdgeFailure::Refused(String::new()).retryable());
}

#[test]
fn a_host_that_hides_how_far_an_edge_got_fails_the_suite() {
    /// Reports every failure as not performed: the one lie that invites
    /// a retry of an effect that may have happened.
    struct Optimist<'e>(Bound<'e>);
    impl Dispatcher for Optimist<'_> {
        fn declaration_of(&self, operation: &OperationId) -> Option<Declaration> {
            self.0.declaration_of(operation)
        }
        fn binding_of(&self, operation: &OperationId) -> Option<Binding> {
            self.0.binding_of(operation)
        }
        fn handle(&mut self, request: Effect<'_>, binding: Option<&Binding>) -> Result<EffectResult, Failure> {
            self.0.handle(request, binding).map_err(|failure| match failure {
                Failure::Edge { operation, failure } => {
                    Failure::Edge { operation, failure: EdgeFailure::NotPerformed(failure.reason().to_string()) }
                }
                refused => refused,
            })
        }
    }
    let calls = Cell::new(0);
    let failed = conformance::check_failures(&mut Optimist(failing_host(&calls)), &|| calls.get());
    assert!(failed.contains(&"an edge's failure reaches dispatch's caller as its own kind and reason"), "{failed:?}");
    let mut never = counted(&calls);
    assert_eq!(conformance::check_pending(&mut never), ["a started effect that does not finish at once answers pending"]);
}

#[test]
fn the_table_of_closures_passes_the_batch_suite() {
    let handed = RefCell::new(Vec::new());
    let log = |request: Effect<'_>| {
        handed.borrow_mut().push((request.operation.clone(), request.position));
        Ok(EffectResult::of(request.argument.clone()))
    };
    let mut host = Bound::new()
        .bind(conformance::read(), Declaration::read(), log)
        .bind_artifact(conformance::act(), conformance::acts(), conformance::artifact(), log);
    assert_eq!(conformance::check_batch(&mut host, &|| handed.borrow().clone()), Vec::<&str>::new());
}

#[test]
fn a_batch_joined_on_the_first_resumes_and_settles_the_rest() {
    let (read, wait) = (conformance::read(), conformance::wait());
    let mut host = Bound::new()
        .bind(read.clone(), Declaration::read(), |request| Ok(EffectResult::of(request.argument.clone())))
        .bind_deferred(wait.clone(), conformance::waits(), |request| Ok(EffectResult::of(request.argument.clone())));
    let grant = Grant::of(vec![read.clone(), wait.clone()], EffectCeiling::LongRunning);
    let (slow, quick) = (Datum::Text("slow".into()), Datum::Text("quick".into()));
    let requests = [Effect::of(&wait, &slow), Effect::of(&read, &quick)];
    let mut first = start_batch(&mut host, &grant, Some(0), &requests, Join::First);
    assert_eq!((first.first_ready(), first.resumes()), (Some(1), true));
    assert_eq!(first.pending().map(|pending| &pending.operation).collect::<Vec<_>>(), [&wait],
        "the slot the caller resumed without is left pending");
    let mut all = Batch { join: Join::All, ..first.clone() };
    assert!(!all.resumes(), "joined on all, a pending slot holds its caller");
    first.settle_under(&mut host, &grant);
    assert!(matches!(&first.slots[0], Ok(Started { outcome: Handled::Ready(answer), .. }) if answer.value == slow));
    all.settle_under(&mut host, &grant);
    assert!(matches!(&all.slots[0], Err(Failure::Refused(Refusal::NotPending(_)))), "a handle settles once");
    assert!(conformance::waits().overlaps() && Declaration::read().overlaps());
    assert!(!conformance::acts().overlaps(), "a consequential effect runs in order");
}

#[test]
fn a_narrowed_grant_allows_only_what_both_allow() {
    let (read, act) = (conformance::read(), conformance::act());
    let caller = Grant::of(vec![read.clone(), act.clone()], EffectCeiling::NonIdempotent)
        .with_budget(Budget([("output_tokens".to_string(), 1000)].into()))
        .with_route(RouteConstraints { locality: Some(Locality::Anywhere), cost: None })
        .with_reads(ReadSet(vec!["grove".into()]));
    let program = Grant::of(vec![read.clone()], EffectCeiling::ReadOnly)
        .with_budget(Budget([("output_tokens".to_string(), 400), ("calls".to_string(), 3)].into()))
        .with_route(RouteConstraints { locality: Some(Locality::OwnFleet), cost: Some(CostClass::Free) })
        .with_reads(ReadSet(vec!["grove/seeds".into(), "mail".into()]));
    let narrowed = caller.narrowed_by(&program);
    assert_eq!(narrowed.operations, std::slice::from_ref(&read));
    assert_eq!(narrowed.ceiling, EffectCeiling::ReadOnly);
    assert_eq!(narrowed.budget, Budget([("calls".to_string(), 3), ("output_tokens".to_string(), 400)].into()));
    assert_eq!(narrowed.route, RouteConstraints { locality: Some(Locality::OwnFleet), cost: Some(CostClass::Free) });
    assert_eq!(narrowed.reads, Some(ReadSet(vec!["grove/seeds".into()])));
    let reads_nothing = Grant::of(vec![read.clone()], EffectCeiling::ReadOnly);
    assert_eq!(reads_nothing.narrowed_by(&program).reads, None, "an absent read set reads nothing, narrowed or not");
    assert_eq!(program.narrowed_by(&reads_nothing).reads, None);
    let everything = Grant::of(vec![read.clone()], EffectCeiling::ReadOnly).with_reads(ReadSet::everything());
    assert_eq!(everything.narrowed_by(&program).reads, program.reads, "everything is spelled `/`, and narrows to the other");
    assert!(narrowed.route.admits(Locality::ThisNode, CostClass::Free));
    assert!(!narrowed.route.admits(Locality::Anywhere, CostClass::Free));
    assert!(!narrowed.route.admits(Locality::ThisNode, CostClass::Metered));
    let reads = narrowed.reads.unwrap();
    assert!(reads.covers("grove/seeds") && reads.covers("grove/seeds/42") && !reads.covers("grove/seedsx"));
    let wire = serde_json::to_value(Grant::of(vec![act], EffectCeiling::ReadOnly)).unwrap();
    let old: Grant = serde_json::from_value(serde_json::json!({"operations": ["conformance/act"], "ceiling": "ReadOnly"})).unwrap();
    assert_eq!(serde_json::to_value(old).unwrap(), wire, "a grant written before the bounds reads as one with none");
}

#[test]
fn a_program_called_by_a_caller_that_reads_nothing_reads_nothing() {
    struct Reader<'e>(Bound<'e>);
    impl Dispatcher for Reader<'_> {
        fn declaration_of(&self, operation: &OperationId) -> Option<Declaration> {
            self.0.declaration_of(operation)
        }
        fn binding_of(&self, _: &OperationId) -> Option<Binding> {
            Some(Binding { admission: "admitted:program".into(), ..conformance::artifact() })
        }
        fn program_of(&self, _: &OperationId) -> Option<Grant> {
            Some(Grant::of(vec![conformance::read()], EffectCeiling::ReadOnly).with_reads(ReadSet(vec!["cell".into()])))
        }
        fn handle(&mut self, request: Effect<'_>, binding: Option<&Binding>) -> Result<EffectResult, Failure> {
            self.0.handle(request, binding)
        }
    }
    let read = conformance::read();
    let seen = std::cell::RefCell::new(None);
    let mut host = Reader(Bound::new().bind(read.clone(), Declaration::read(), |request: Effect<'_>| {
        *seen.borrow_mut() = Some(request.reads.cloned());
        Ok(EffectResult::of(Datum::Null))
    }));
    let caller = Grant::of(vec![read.clone()], EffectCeiling::ReadOnly);
    let admitted = Admission::of(&host, &caller, &Effect::of(&read, &Datum::Null)).unwrap();
    assert_eq!(admitted.reads, None, "the program's own read set lends the caller nothing");
    dispatch(&mut host, &caller, Effect::of(&read, &Datum::Null)).unwrap();
    assert_eq!(seen.borrow().clone(), Some(None), "a host that names no scope hands its edge no set, never every set");
}

#[test]
fn a_command_scope_names_every_operation_under_it_in_the_one_spelling() {
    let patch = OperationId::new("gcal", "patch").unwrap();
    assert_eq!(patch.command(), "/service/gcal/patch");
    assert_eq!(OperationId::from_command("/service/gcal/patch"), Ok(patch.clone()));
    assert!(OperationId::from_command("/gcal/patch").is_err());
    let admitted = Grant::of(Vec::new(), EffectCeiling::ExternalEffect).with_commands(vec!["/".into()]);
    let gcal = Grant::of(Vec::new(), EffectCeiling::ExternalEffect).with_commands(vec!["/service/gcal".into()]);
    let mail = OperationId::new("mail", "send").unwrap();
    assert!(admitted.names(&patch) && admitted.names(&mail), "`/` covers every operation");
    assert!(gcal.names(&patch) && !gcal.names(&mail));
    assert!(!Grant::of(Vec::new(), EffectCeiling::ReadOnly).with_commands(vec!["/service/gc".into()]).names(&patch),
        "a scope covers past a `/`, never a longer name");
    let node = Grant::of(vec![patch.clone(), mail.clone()], EffectCeiling::IdempotentWrite);
    let narrowed = gcal.narrowed_by(&node);
    assert_eq!((narrowed.operations, narrowed.commands.clone()), (vec![patch.clone()], Vec::<String>::new()),
        "a node's list narrows an admission's scope to what both name");
    assert_eq!(admitted.narrowed_by(&gcal).commands, ["/service/gcal"]);
    assert_eq!(narrowed.ceiling, EffectCeiling::IdempotentWrite);
}

#[test]
fn a_stated_rung_only_raises_the_supplied_one() {
    assert_eq!(Rung::effective(None, None), Rung::UNLABELLED, "a host that tracks none holds the data unlabelled");
    assert_eq!(Rung::effective(Some(Rung::Public), None), Rung::UNLABELLED);
    assert_eq!(Rung::effective(Some(Rung::Public), Some(Rung::Public)), Rung::Public);
    assert_eq!(Rung::effective(Some(Rung::Public), Some(Rung::Secret)), Rung::Secret, "stating lower lowers nothing");
    assert_eq!(Rung::effective(Some(Rung::Secret), Some(Rung::Internal)), Rung::Secret, "stating higher raises");
}

#[test]
fn a_budget_admits_what_remains_and_refuses_past_it() {
    let budget = Budget([("output_tokens".to_string(), 1000)].into());
    let spent = [("output_tokens".to_string(), 900)].into();
    assert_eq!(budget.admits(&spent, [("output_tokens", 100), ("calls", 50)]), Ok(()));
    let over = budget.admits(&spent, [("output_tokens", 101)]).unwrap_err();
    assert_eq!(over, OverBudget { unit: "output_tokens".into(), spent: 900, stated: 101, budget: 1000 });
}

#[test]
fn limits_refuse_one_request_past_its_operations_cap_and_narrow_to_the_lower() {
    let caller = OperationLimits([("model/complete".to_string(),
        [("output_tokens".to_string(), 4096)].into())].into());
    assert_eq!(caller.check("model/complete", [("output_tokens", 4096), ("seconds", 9)]), Ok(()));
    assert_eq!(caller.check("model/complete", [("output_tokens", 4097)]),
        Err(OverLimit { operation: "model/complete".into(), unit: "output_tokens".into(), stated: 4097, limit: 4096 }));
    assert_eq!(caller.check("model/embed", [("output_tokens", 1 << 20)]), Ok(()), "a limit names its operation");
    let program = OperationLimits([("model/complete".to_string(),
        [("output_tokens".to_string(), 512), ("input_tokens".to_string(), 8000)].into())].into());
    let narrowed = Grant::of(vec![conformance::read()], EffectCeiling::ReadOnly).with_limits(caller)
        .narrowed_by(&Grant::of(vec![conformance::read()], EffectCeiling::ReadOnly).with_limits(program));
    assert_eq!(narrowed.limits.limit("model/complete", "output_tokens"), Some(512));
    assert_eq!(narrowed.limits.limit("model/complete", "input_tokens"), Some(8000));
    let wire = serde_json::to_value(&narrowed.limits).unwrap();
    assert_eq!(wire, serde_json::json!({"model/complete": {"input_tokens": 8000, "output_tokens": 512}}));
}

#[test]
fn a_program_runs_under_the_callers_grant_narrowed_by_its_own() {
    /// Binds `act` to a program whose own grant reaches only `read`.
    struct Programs<'e> {
        bound: Bound<'e>,
        admitted: bool,
    }
    impl Dispatcher for Programs<'_> {
        fn declaration_of(&self, operation: &OperationId) -> Option<Declaration> {
            self.bound.declaration_of(operation)
        }
        fn binding_of(&self, operation: &OperationId) -> Option<Binding> {
            let admission = if self.admitted { "admitted:program" } else { "" };
            self.bound.binding_of(operation).map(|binding| Binding { admission: admission.into(), ..binding })
        }
        fn program_of(&self, operation: &OperationId) -> Option<Grant> {
            (*operation == conformance::act()).then(|| Grant::of(vec![conformance::read()], EffectCeiling::ReadOnly))
        }
        fn handle(&mut self, request: Effect<'_>, binding: Option<&Binding>) -> Result<EffectResult, Failure> {
            self.bound.handle(request, binding)
        }
    }
    let calls = Cell::new(0);
    let caller = Grant::of(vec![conformance::read(), conformance::act()], EffectCeiling::NonIdempotent);
    let acting = conformance::act();
    let mut host = Programs { bound: counted(&calls), admitted: true };
    let admitted = Admission::of(&host, &caller, &Effect::of(&acting, &Datum::Null)).unwrap();
    assert_eq!(admitted.program, Some(Grant::of(vec![conformance::read()], EffectCeiling::ReadOnly)));
    host.admitted = false;
    let refused = dispatch(&mut host, &caller, Effect::of(&acting, &Datum::Null));
    assert_eq!(refused, Err(Failure::Refused(Refusal::ProgramUnadmitted(acting))));
    assert_eq!(calls.get(), 0);
}

<<contract-request-tests>>
```

A read is admitted against the read set the invocation is granted, and
the edge sees that set and the rung the host supplied, whether it
answers at once or when its pending effect is settled. A root handle
resolves only what stays under it.

<a name="chunk-contract-request-tests"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-request-tests`</sub>

```rust {#contract-request-tests}
/// Binds `read` to an edge that answers what it was handed, naming one
/// scope per request: the `scope` its argument states.
struct Reading<'e> {
    bound: Bound<'e>,
}

impl Dispatcher for Reading<'_> {
    fn declaration_of(&self, operation: &OperationId) -> Option<Declaration> {
        self.bound.declaration_of(operation)
    }
    fn binding_of(&self, operation: &OperationId) -> Option<Binding> {
        self.bound.binding_of(operation)
    }
    fn reads_of(&self, request: &Effect<'_>) -> Vec<String> {
        let Datum::Map(fields) = request.argument else { return Vec::new() };
        fields.get("scope").and_then(|scope| match scope {
            Datum::Text(scope) => Some(vec![scope.clone()]),
            _ => None,
        }).unwrap_or_default()
    }
    fn handle(&mut self, request: Effect<'_>, binding: Option<&Binding>) -> Result<EffectResult, Failure> {
        self.bound.handle(request, binding)
    }
    fn start(&mut self, request: Effect<'_>, binding: Option<&Binding>) -> Result<Handled, Failure> {
        self.bound.start(request, binding)
    }
    fn settle(&mut self, pending: &Pending) -> Result<Handled, Failure> {
        self.bound.settle(pending)
    }
}

/// What the edge was handed: the read set's scopes and the rung.
fn handed(request: Effect<'_>) -> Result<EffectResult, EdgeFailure> {
    let scopes = request.reads.map(|reads| Datum::List(reads.0.iter().cloned().map(Datum::Text).collect()));
    let rung = request.rung.map(|rung| Datum::Text(rung.as_str().into()));
    let fields = [("reads", scopes), ("rung", rung)]
        .into_iter()
        .map(|(name, value)| (name.to_string(), value.unwrap_or(Datum::Null)))
        .collect();
    Ok(EffectResult::of(Datum::Map(fields)))
}

fn asking(scope: &str) -> Datum {
    Datum::Map([("scope".to_string(), Datum::Text(scope.into()))].into_iter().collect())
}

#[test]
fn a_read_is_admitted_against_the_invocations_read_set_and_the_edge_reads_under_it() {
    let read = conformance::read();
    let mut host = Reading { bound: Bound::new().bind(read.clone(), Declaration::read(), handed) };
    let tally = ReadSet(vec!["cell/tally".into()]);
    let grant = Grant::of(vec![read.clone()], EffectCeiling::ReadOnly).with_reads(tally.clone());
    let count = asking("cell/tally/count");
    let admitted = Admission::of(&host, &grant, &Effect::of(&read, &count)).unwrap();
    assert_eq!(admitted.reads, Some(tally.clone()), "the admission records the set the invocation reads under");
    let answered = dispatch(&mut host, &grant, Effect::of(&read, &count).at_rung(Rung::Internal)).unwrap();
    let Datum::Map(fields) = answered.answer.value else { panic!("a map") };
    assert_eq!(fields["reads"], Datum::List(vec![Datum::Text("cell/tally".into())]));
    assert_eq!(fields["rung"], Datum::Text("internal".into()), "the rung the host supplied reaches the edge");

    let ledger = asking("cell/ledger/file");
    let outside = dispatch(&mut host, &grant, Effect::of(&read, &ledger)).unwrap_err();
    let refusal = Refusal::OutsideReadSet { operation: read.clone(), scope: "cell/ledger/file".into() };
    assert_eq!(outside, Failure::Refused(refusal.clone()));
    let unset = Grant::of(vec![read.clone()], EffectCeiling::ReadOnly);
    assert_eq!(dispatch(&mut host, &unset, Effect::of(&read, &ledger)), Err(Failure::Refused(refusal)),
        "a grant that declares no read set admits no read a host names");
    let unnamed = dispatch(&mut host, &unset, Effect::of(&read, &Datum::Null)).unwrap();
    let Datum::Map(fields) = unnamed.answer.value else { panic!("a map") };
    assert_eq!(fields["reads"], Datum::Null, "a request that names no scope is admitted, and carries no set");
    let empty = Grant::of(vec![read.clone()], EffectCeiling::ReadOnly).with_reads(ReadSet::default());
    assert!(matches!(Admission::of(&host, &empty, &Effect::of(&read, &count)),
        Err(Refusal::OutsideReadSet { .. })));
}

#[test]
fn a_pending_effect_settles_under_the_read_set_and_rung_it_started_with() {
    let read = conformance::read();
    let mut host = Reading { bound: Bound::new().bind_deferred(read.clone(), Declaration::read(), handed) };
    let grant = Grant::of(vec![read.clone()], EffectCeiling::ReadOnly).with_reads(ReadSet(vec!["cell/tally".into()]));
    let count = asking("cell/tally/count");
    let started = start(&mut host, &grant, Effect::of(&read, &count).at_rung(Rung::Secret)).unwrap();
    let Handled::Pending(pending) = started.outcome else { panic!("deferred") };
    let Handled::Ready(answer) = pending.settle_under(&mut host, &grant).unwrap() else { panic!("settled") };
    let Datum::Map(fields) = answer.value else { panic!("a map") };
    assert_eq!(fields["reads"], Datum::List(vec![Datum::Text("cell/tally".into())]));
    assert_eq!(fields["rung"], Datum::Text("secret".into()));

    let mut batched = start_batch(&mut host, &grant, Some(3), &[Effect::of(&read, &count)], Join::All);
    batched.settle_under(&mut host, &grant);
    let Ok(Started { outcome: Handled::Ready(answer), .. }) = &batched.slots[0] else { panic!("settled") };
    let Datum::Map(fields) = &answer.value else { panic!("a map") };
    assert_eq!(fields["reads"], Datum::List(vec![Datum::Text("cell/tally".into())]), "a batch reads under its set too");
}

#[test]
fn a_program_reads_under_the_read_set_its_own_grant_narrows_to() {
    struct Narrowing<'e>(Reading<'e>);
    impl Dispatcher for Narrowing<'_> {
        fn declaration_of(&self, operation: &OperationId) -> Option<Declaration> {
            self.0.declaration_of(operation)
        }
        fn binding_of(&self, _: &OperationId) -> Option<Binding> {
            Some(Binding { admission: "admitted:program".into(), ..conformance::artifact() })
        }
        fn program_of(&self, _: &OperationId) -> Option<Grant> {
            Some(Grant::of(vec![conformance::read()], EffectCeiling::ReadOnly)
                .with_reads(ReadSet(vec!["cell/tally/count".into()])))
        }
        fn reads_of(&self, request: &Effect<'_>) -> Vec<String> {
            self.0.reads_of(request)
        }
        fn handle(&mut self, request: Effect<'_>, binding: Option<&Binding>) -> Result<EffectResult, Failure> {
            self.0.handle(request, binding)
        }
    }
    let read = conformance::read();
    let host = Narrowing(Reading { bound: Bound::new().bind(read.clone(), Declaration::read(), handed) });
    let caller = Grant::of(vec![read.clone()], EffectCeiling::ReadOnly).with_reads(ReadSet(vec!["cell".into()]));
    let admitted = Admission::of(&host, &caller, &Effect::of(&read, &asking("cell/tally"))).unwrap();
    assert_eq!(admitted.reads, Some(ReadSet(vec!["cell/tally/count".into()])));
}

/// Binds `read` and `act`, bounding the `stream` argument each request
/// gives.
struct Streams<'e> {
    bound: Bound<'e>,
}

impl Dispatcher for Streams<'_> {
    fn declaration_of(&self, operation: &OperationId) -> Option<Declaration> {
        self.bound.declaration_of(operation)
    }
    fn binding_of(&self, operation: &OperationId) -> Option<Binding> {
        self.bound.binding_of(operation)
    }
    fn bounded_arguments(&self, request: &Effect<'_>) -> Vec<(String, String)> {
        let Datum::Map(fields) = request.argument else { return Vec::new() };
        match fields.get("stream") {
            Some(Datum::Text(stream)) => vec![("stream".to_string(), stream.clone())],
            _ => Vec::new(),
        }
    }
    fn handle(&mut self, request: Effect<'_>, binding: Option<&Binding>) -> Result<EffectResult, Failure> {
        self.bound.handle(request, binding)
    }
}

/// An edge that answers nothing.
fn nothing(_: Effect<'_>) -> Result<EffectResult, EdgeFailure> {
    Ok(EffectResult::of(Datum::Null))
}

fn on_stream(stream: &str) -> Datum {
    Datum::Map([("stream".to_string(), Datum::Text(stream.into()))].into_iter().collect())
}

#[test]
fn a_bounded_argument_is_admitted_only_within_the_scopes_the_grant_holds_for_it() {
    let (read, act) = (conformance::read(), conformance::act());
    let mut host = Streams { bound: Bound::new().bind(read.clone(), Declaration::read(), nothing)
        .bind(act.clone(), conformance::acts(), nothing) };
    let interface = format!("{SERVICE_COMMAND}/{}", read.interface());
    let grant = Grant::of(Vec::new(), EffectCeiling::NonIdempotent)
        .with_commands(vec![interface.clone()])
        .with_argument_scopes(&interface, "stream", vec!["mail".into()]);
    assert!(dispatch(&mut host, &grant, Effect::of(&read, &on_stream("mail/inbound"))).is_ok());
    assert!(dispatch(&mut host, &grant, Effect::of(&act, &on_stream("mail"))).is_ok());
    let outside = dispatch(&mut host, &grant, Effect::of(&read, &on_stream("mailbox"))).unwrap_err();
    let refusal = Refusal::OutsideArgumentScope { operation: read.clone(), argument: "stream".into(), value: Some("mailbox".into()) };
    assert_eq!(outside, Failure::Refused(refusal.clone()), "a scope covers past a `/` only");
    assert_eq!(refusal.rule(), "outside-argument-scope");
    assert_eq!(dispatch(&mut host, &grant, Effect::of(&read, &Datum::Null)).unwrap_err(),
        Failure::Refused(Refusal::OutsideArgumentScope { operation: read.clone(), argument: "stream".into(), value: None }),
        "an argument the grant bounds and the request omits fails");

    let unbounded = Grant::of(Vec::new(), EffectCeiling::NonIdempotent).with_commands(vec![interface.clone()]);
    assert!(dispatch(&mut host, &unbounded, Effect::of(&read, &on_stream("anything"))).is_ok(),
        "a grant that bounds no argument bounds none: its operations and ceiling admit");

    let narrower = grant.clone().with_argument_scopes(&act.command(), "stream", vec!["mail/outbound".into()]);
    assert!(dispatch(&mut host, &narrower, Effect::of(&read, &on_stream("mail/inbound"))).is_ok());
    assert!(matches!(dispatch(&mut host, &narrower, Effect::of(&act, &on_stream("mail/inbound"))),
        Err(Failure::Refused(Refusal::OutsideArgumentScope { .. }))), "every entry covering the command holds");
    assert!(dispatch(&mut host, &narrower, Effect::of(&act, &on_stream("mail/outbound/7"))).is_ok());
}

/// Answers which of its streams the caller may name: its operations take
/// no `stream` and answer within the caller's scopes for it.
struct Listing;

impl Dispatcher for Listing {
    fn declaration_of(&self, _: &OperationId) -> Option<Declaration> {
        Some(Declaration::read())
    }
    fn binding_of(&self, _: &OperationId) -> Option<Binding> {
        None
    }
    fn argument_places(&self, _: &OperationId) -> ArgumentPlaces {
        ArgumentPlaces::default().with("stream", vec![Place::Within])
    }
    fn handle(&mut self, request: Effect<'_>, _: Option<&Binding>) -> Result<EffectResult, Failure> {
        let scopes = request.arguments.cloned().unwrap_or_default();
        let named = ["mail/inbound", "mail/outbound", "notes"].into_iter()
            .filter(|stream| scopes.admits(&request.operation.command(), "stream", Some(stream)))
            .map(|stream| Datum::Text(stream.into()))
            .collect();
        Ok(EffectResult::of(Datum::List(named)))
    }
}

#[test]
fn an_operation_within_an_argument_is_admitted_and_handed_its_scopes() {
    let read = conformance::read();
    let interface = format!("{SERVICE_COMMAND}/{}", read.interface());
    let grant = Grant::of(Vec::new(), EffectCeiling::ReadOnly)
        .with_commands(vec![interface.clone()])
        .with_argument_scopes(&interface, "stream", vec!["mail".into()]);
    let answered = dispatch(&mut Listing, &grant, Effect::of(&read, &Datum::Null)).expect("admitted with no stream");
    assert_eq!(answered.answer.value, Datum::List(vec![Datum::Text("mail/inbound".into()), Datum::Text("mail/outbound".into())]),
        "it answers only what the caller's scopes admit");
    let places = ArgumentPlaces::default().with("stream", vec![Place::Within]);
    assert_eq!(places.optional(), vec!["stream".to_string()]);
    assert_eq!(grant.arguments.outside(&read.command(), &[], &[]), Some(("stream".into(), None)),
        "an operation that takes the argument and omits it still fails");
    assert_eq!(grant.arguments.outside(&read.command(), &[], &places.optional()), None);
}

#[test]
fn each_key_and_each_element_is_held_to_the_scopes() {
    let command = format!("{SERVICE_COMMAND}/process");
    let places = ArgumentPlaces::default()
        .with("env", vec![Place::keys(&["env"], "")])
        .with("arg", vec![Place::each(&["args"], "")])
        .with("root", vec![Place::text(&["cwd", "root"])]);
    let scopes = Grant::of(Vec::new(), EffectCeiling::NonIdempotent)
        .with_argument_scopes(&command, "env", vec!["XDG_RUNTIME_DIR".into()])
        .with_argument_scopes(&command, "arg", vec!["unit-a.service".into(), "unit-b.service".into()])
        .with_argument_scopes(&command, "root", vec!["roster".into()])
        .arguments;
    let held = |json: serde_json::Value| scopes.outside(&command, &places.bounded(&Datum::from_json(&json)), &places.optional());
    assert_eq!(held(serde_json::json!({"cwd": {"root": "roster"}, "env": {"XDG_RUNTIME_DIR": "/run/user/1000"},
        "args": ["unit-a.service", "unit-b.service"]})), None, "every key and element lies within");
    assert_eq!(held(serde_json::json!({"cwd": {"root": "roster"}})), None, "a request that gives no key and no element asks for none");
    assert_eq!(held(serde_json::json!({"cwd": {"root": "roster"}, "env": {"XDG_RUNTIME_DIR": "/run", "LD_PRELOAD": "/tmp/x.so"}})),
        Some(("env".into(), Some("LD_PRELOAD".into()))), "one key outside refuses the request");
    assert_eq!(held(serde_json::json!({"cwd": {"root": "roster"}, "args": ["unit-a.service", "--all"]})),
        Some(("arg".into(), Some("--all".into()))), "one element outside refuses the request");
    assert_eq!(held(serde_json::json!({"env": {}})), Some(("root".into(), None)), "an argument with one place must still be given");
}

#[test]
fn an_argument_is_read_at_the_first_of_its_places_that_gives_a_value() {
    let places = ArgumentPlaces::default()
        .with("stream", vec![Place::text(&["stream"]), Place::text(&["entry", "stream"])])
        .with("command", vec![Place::prefixed(&["command", "id"], "declared/"), Place::present(&["command", "argv"], "argv")]);
    let request = |json: serde_json::Value| Datum::from_json(&json);
    let read = |json| { let mut bounded = places.bounded(&request(json)); bounded.sort(); bounded };
    let pair = |argument: &str, value: &str| (argument.to_string(), value.to_string());
    assert_eq!(read(serde_json::json!({"stream": "mail", "entry": {"stream": "notes"}})), vec![pair("stream", "mail")]);
    assert_eq!(read(serde_json::json!({"entry": {"stream": "notes"}})), vec![pair("stream", "notes")]);
    assert_eq!(read(serde_json::json!({"command": {"id": "true"}})), vec![pair("command", "declared/true")]);
    assert_eq!(read(serde_json::json!({"command": {"argv": ["/bin/sh"]}})), vec![pair("command", "argv")]);
    assert_eq!(read(serde_json::json!({"route": "anthropic", "command": "declared/true"})), vec![pair("route", "anthropic")],
        "an argument with no place is its top-level text field; one with places is read only there");
}

#[test]
fn argument_scopes_narrow_to_what_both_grants_admit() {
    let (read, act) = (conformance::read(), conformance::act());
    let interface = format!("{SERVICE_COMMAND}/{}", read.interface());
    let caller = Grant::of(Vec::new(), EffectCeiling::NonIdempotent)
        .with_commands(vec![interface.clone()])
        .with_argument_scopes(&interface, "stream", vec!["mail".into(), "notes".into()]);
    let program = Grant::of(Vec::new(), EffectCeiling::NonIdempotent)
        .with_commands(vec![SERVICE_COMMAND.into()])
        .with_argument_scopes(&act.command(), "stream", vec!["mail/outbound".into(), "calendar".into()])
        .with_argument_scopes(&interface, "stream", vec!["/".into()]);
    let narrowed = caller.narrowed_by(&program);
    let admits = |operation: &OperationId, stream: &str| narrowed.arguments.admits(&operation.command(), "stream", Some(stream));
    assert!(admits(&act, "mail/outbound/7"), "what both cover");
    assert!(!admits(&act, "mail/inbound"), "the program's predicate holds");
    assert!(!admits(&act, "calendar") && !admits(&act, "notes"), "neither side's scope alone");
    assert!(admits(&read, "notes/today") && !admits(&read, "calendar"), "the caller's predicate holds where the program's is `/`");
    let twice = narrowed.narrowed_by(&caller);
    assert_eq!(twice.arguments.named(&act.command()), vec!["stream".to_string()]);
    assert!(twice.arguments.admits(&act.command(), "stream", Some("mail/outbound")));
    assert!(!twice.arguments.admits(&act.command(), "stream", None), "an omitted argument lies within no scope");
    assert!(Grant::none().arguments.is_empty());
    let spelled = serde_json::to_value(Grant::of(vec![read.clone()], EffectCeiling::ReadOnly)).unwrap();
    assert!(spelled.get("arguments").is_none(), "a grant naming no argument spells as before");
    let round = serde_json::to_value(&caller).unwrap();
    assert_eq!(serde_json::from_value::<Grant>(round).unwrap(), caller);
}

#[test]
fn the_rung_ladder_is_ordered_and_its_names_round_trip() {
    for rung in Rung::LADDER {
        assert_eq!(Rung::parse(rung.as_str()), Ok(rung));
    }
    assert_eq!(Rung::Internal.join(Rung::Secret), Rung::Secret);
    assert_eq!(Rung::UNLABELLED, Rung::Private);
    assert_eq!(Rung::parse("confidential"), Err(UnknownRung("confidential".into())));
}

#[test]
fn a_root_handle_resolves_only_what_stays_under_it_and_only_narrows() {
    assert!(matches!(RootHandle::mint("lanes/one"), Err(RootRefused::NotARoot(_))), "a root is absolute");
    assert!(matches!(RootHandle::mint("/lanes/../etc"), Err(RootRefused::NotARoot(_))), "a root is plain");
    let lane = RootHandle::mint("/lanes/one").unwrap();
    assert_eq!(lane.resolve("src/lib.rs").unwrap(), PathBuf::from("/lanes/one/src/lib.rs"));
    assert_eq!(lane.resolve("./src").unwrap(), PathBuf::from("/lanes/one/src"));
    assert_eq!(lane.resolve("").unwrap(), PathBuf::from("/lanes/one"));
    for escaping in ["../two", "src/../../two", "/etc/passwd"] {
        assert!(matches!(lane.resolve(escaping), Err(RootRefused::Escapes { .. })), "{escaping}");
    }
    let src = lane.narrowed("src").unwrap();
    assert_eq!(src.path(), Path::new("/lanes/one/src"));
    assert!(lane.holds(&src) && !src.holds(&lane), "a handle narrows and never widens");
    assert!(!lane.holds(&RootHandle::mint("/lanes/one-other").unwrap()), "a sibling with a longer name is not under it");
}
```

<a name="chunk-contract-module"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-module` · assembles [contract-operation](#chunk-contract-operation) · [contract-class](#chunk-contract-class) · [contract-recovery](#chunk-contract-recovery) · [contract-declaration](#chunk-contract-declaration) · [contract-values](#chunk-contract-values) · [contract-grant](#chunk-contract-grant) · [contract-budget](#chunk-contract-budget) · [contract-limits](#chunk-contract-limits) · [contract-route](#chunk-contract-route) · [contract-reads](#chunk-contract-reads) · [contract-arguments](#chunk-contract-arguments) · [contract-narrow](#chunk-contract-narrow) · [contract-rung](#chunk-contract-rung) · [contract-root](#chunk-contract-root) · [contract-dispatch](#chunk-contract-dispatch) · [contract-edge-failure](#chunk-contract-edge-failure) · [contract-pending](#chunk-contract-pending) · [contract-probe](#chunk-contract-probe) · [contract-cancel](#chunk-contract-cancel) · [contract-host](#chunk-contract-host) · [contract-start](#chunk-contract-start) · [contract-batch](#chunk-contract-batch) · [contract-batch-join](#chunk-contract-batch-join) · [contract-admit](#chunk-contract-admit) · [contract-table](#chunk-contract-table) · [contract-conformance](#chunk-contract-conformance) · [contract-binding-table](#chunk-contract-binding-table) · [contract-binding-row-faults](#chunk-contract-binding-row-faults) · [contract-binding-row-spelling](#chunk-contract-binding-row-spelling) · [contract-binding-read](#chunk-contract-binding-read) · [contract-session-records](#chunk-contract-session-records) · [contract-input-mod](#chunk-contract-input-mod) · [contract-tests](#chunk-contract-tests)</sub>

```rust {#contract-module}
<<contract-operation>>

<<contract-class>>

<<contract-recovery>>

<<contract-declaration>>

<<contract-values>>

<<contract-grant>>

<<contract-budget>>

<<contract-limits>>

<<contract-route>>

<<contract-reads>>

<<contract-arguments>>

<<contract-narrow>>

<<contract-rung>>

<<contract-root>>

<<contract-dispatch>>

<<contract-edge-failure>>

<<contract-pending>>

<<contract-probe>>

<<contract-cancel>>

<<contract-host>>

<<contract-start>>

<<contract-batch>>

<<contract-batch-join>>

<<contract-admit>>

<<contract-table>>

<<contract-conformance>>

<<contract-binding-table>>

<<contract-binding-row-faults>>

<<contract-binding-row-spelling>>

<<contract-binding-read>>

<<contract-session-records>>

<<contract-input-mod>>

<<contract-tests>>
```

## Where a session's opening and end are reported

A hosted session's opening and end are reported through one sink,
`session_records::SessionRecords`, in its own chapter
(`x0k:implementation/platform/session-records`).

<a name="chunk-contract-session-records"></a><sub>[`src/lib.rs`](../../crates/x0k-runtime-contract/src/lib.rs) · `#contract-session-records`</sub>

```rust {#contract-session-records}
pub mod session_records;
```

## What this does not do yet

`vm_host` dispatches its table-bound edges through here
(`x0k:implementation/plan-vm/table-dispatch`). The daemon's service
edges are a mount table that passes `conformance::check`, and its cell
dispatch admits a service effect through `Admission::of`
(`x0k:implementation/malleable-runtime/service-contract`). The shell's
fold still admits its own way. An edge library
and a host convert into each other in `x0k-edge-abi`
(`x0k:implementation/platform/runtime-library`), so an edge written to
the edge ABI is an edge of any host, and any host is an edge library.
Two vocabularies have moved:
`x0k-surface-api` re-exports `EffectCeiling` from here, and `x0k-journal`
re-exports `DurabilityClass`.

- **Pending has no waiting and no cancelling.** A host answers pending
  and settles a handle, and a batch joined on the first resumes on the
  first answer, but settling does not block until an effect finishes and
  nothing cancels a pending one: a `Canceller` stops a request the host
  is still handling, by position, and a pending handle has none. Both
  attach to `Pending`. No host here starts a
  batch's overlapping requests together yet; each runs the default, one
  after another. The edge-library adapters cross only ready answers.
- **Two of the grant's bounds are data, not yet checks.** `Admission::of`
  checks the operations, the ceiling, the read set against the scopes
  a host names, and the argument scopes against the arguments a host
  bounds (the `log` and `queue` edges bound `stream`,
  `x0k:implementation/platform/message-log`). The budget and the route constraints are carried and
  narrowed, and a host that knows a request's units or a binding's
  locality holds them; none of the three hosts here does yet.
  Per-operation limits are carried and narrowed the same way; cell
  dispatch's tier two and servitor's `decide` hold a request's stated
  units to them, from the grants they read, until admission here does.
  The service mount table names the scopes its edges read, so the `cell`
  edge's reads are held at admission
  (`x0k:implementation/malleable-runtime/cell-edge`); `vm_host`'s table
  names none yet.
- **The rung is supplied, not yet derived here.** A request carries the
  rung its host fills in, and the model edge enforces it; deriving it
  from an execution's journaled reads is the host's
  (`x0k:implementation/malleable-runtime/disclosure-enforcement`), and
  `vm_host` supplies none yet.
- **A root handle is a type, not yet every edge's argument.** The `fs`,
  `process`, `vcs` and `agent` edges take one as they are built; the
  edges that predate it still take paths.
- **Bytes and references have no wire spelling.** `to_json` refuses
  them. Until they have one, a host that must carry them across a
  process boundary keeps its own encoding, as `vm_host` keeps the datum
  codec for a PLAN value that is not JSON.
- **A table's roles are the machine's five, and `vm_host` is the one host
  that launches from a table.** Its edges held by name are four
  (`timer/now`, `timer/pause`, `blob/get`, `blob/put`); a host that holds
  others names them here. An await row still binds `vm_host`'s own input
  wait or a library's; neither is yet the contract's pending answer.
- **The daemon's cell dispatch admits only its service tier here.** A
  service effect is admitted through `Admission::of`: the cell's manifest
  is the grant, and the edge's own declaration is what the operation
  declares (`x0k:implementation/malleable-runtime/cell-dispatch`,
  "Admission before reach"). The rest of its effects are not yet
  operations: `fact.append`, `fact.retract` and `settle` have no
  interface name, and `program/<name>` names a program where an
  operation would be. An edge with no declaration of its own, a roster
  cell and a tenant's mount are declared by the manifest's claim.
- **Resource enforcement**, which the decision names, is not here.
