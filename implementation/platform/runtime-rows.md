# A cog's journal rows

```turtle folio:document
implementation:platform\/runtime-rows a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "The rows the machine writes to a cog's journal, of the five kinds execution-journal fixes: admit (the invocation and the handlers installed for it), input, eff (an effect, or a later attempt naming the first), eff_result (what an attempt came to, final or recovery's record), evolve and terminal. Each row is a Datum with every field named, spelled by a store as its canonical CBOR, and refused on reading when a field is missing or of the wrong kind." ;
    x0k:concerns "shared-runtime", "journal", "rows", "canonical-encoding" ;
    x0k:cites implementation:platform\/runtime,
        implementation:platform\/runtime-recovery,
        implementation:platform\/datum-cbor ;
    x0k:implements architecture:execution-journal ;
    x0k:motivatedBy intent:ee2d8c8f-9786-df30-2d9c-7eeb77758a77 ;
    folio:tangleCrate "crates/x0k-runtime" ;
    folio:tangleRoot "src/row.rs" .
```

A cog's journal is the only authority on what the cog did and heard
(`x0k:implementation/platform/runtime`), so its rows are read far more
often than they are written: by recovery
(`x0k:implementation/platform/runtime-recovery`), by a peer rendering the
session, by a person asking why a cog stands where it does. This appendix
fixes their shape. The machine writes rows as typed values and never sees
bytes; a store spells each as the canonical CBOR of its `Datum`
(`x0k:implementation/platform/datum-cbor`).

```x0k:transclude {ref="x0k:architecture/execution-journal#1-an-execution-has-exactly-one-journal"}
```

## The rows

A row is its body and the machine clock its writer stamped on it. The
clock orders the rows of every execution on a machine (`execution-journal`
§7) and enters no identity.

<a name="chunk-row-doc"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#row-doc`</sub>

```rust {#row-doc}
//! The five kinds of row (`execution-journal` §1), as the machine writes
//! and folds them.
use x0k_runtime_contract::{Binding, Datum, DurabilityClass, EdgeFailure, EffectCeiling};

use crate::budget::Units;
use crate::ids::{ClosurePin, CogId, Handle, Position, Tag};
use crate::install::Install;
```

<a name="chunk-row-row"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#row-row`</sub>

```rust {#row-row}
/// One row: its body, and the machine clock its writer stamped on it.
/// `mclock` enters no identity. A row of a sealed call, as its journal
/// holds it, holds its content sealed instead of in its body
/// (`x0k:implementation/platform/runtime-sealed-calls`).
#[derive(Clone, Debug, PartialEq)]
pub struct Row {
    pub mclock: u64,
    pub body: Body,
    pub sealed: Option<Sealed>,
}

/// A row's content sealed under its call's key: the call, and the
/// content's chunks as the keys sealed them, in order. A row whose content
/// was never written, as a late answer to a withdrawn call's effect, holds
/// no chunk.
#[derive(Clone, Debug, PartialEq)]
pub struct Sealed {
    pub call: String,
    pub chunks: Vec<Vec<u8>>,
}
```

<a name="chunk-row-body"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#row-body`</sub>

```rust {#row-body}
#[derive(Clone, Debug, PartialEq)]
pub enum Body {
    Admit(AdmitBody),
    Input(InputBody),
    Eff(EffBody),
    EffResult(ResultBody),
    Evolve(Datum),
    Terminal(Ended),
}

impl Body {
    pub fn kind(&self) -> &'static str {
        match self {
            Body::Admit(_) => "admit",
            Body::Input(_) => "input",
            Body::Eff(_) => "eff",
            Body::EffResult(_) => "eff_result",
            Body::Evolve(_) => "evolve",
            Body::Terminal(_) => "terminal",
        }
    }
}
```

The `admit` row records the invocation and every handler installed for it,
in handle order: the run reaches only these, and recovery installs them
again from this row. It also records the pin of the closed procedure the
invocation comes to, which the adapter computed at admission
(`x0k:implementation/platform/runtime`, "The names"). The pin is not an
identity field: a root cog's id hashes the admission, not what the adapter
made of it. Nor is whether the program rests on its input
(`x0k:implementation/platform/runtime-evolve`, "The boundary"): it says
where a resume may start the program again, not what the program is, and
a row that does not declare it spells as before.

<a name="chunk-row-admit"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#row-admit`</sub>

```rust {#row-admit}
/// The invocation, and the handlers installed for it, in handle order.
#[derive(Clone, Debug, PartialEq)]
pub struct AdmitBody {
    pub program: String,
    pub adapter: String,
    /// The interpreter configuration the program's steps depend on.
    pub interpreter: Datum,
    pub input: Datum,
    pub installs: Vec<Install>,
    pub nonce: String,
    /// For a child: its parent's execution and the spawn's position.
    pub parent: Option<(CogId, Position)>,
    /// The closed procedure's pin. `None` only while the machine waits for
    /// the adapter to compute it; every `admit` row it writes has one.
    pub closure: Option<ClosurePin>,
    /// Whether the program declared it rests on its input: its receives
    /// carry no state, and wherever nothing of it is under way it holds
    /// nothing past the input it was admitted on
    /// (`x0k:implementation/platform/runtime-evolve`, "The boundary").
    pub rests_on_input: bool,
}
```

An `eff` row is an effect the program issued, or a later attempt of one,
which names the first. An effect on the machine's own interface — a
withdrawal — goes through no handle.

<a name="chunk-row-eff"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#row-eff`</sub>

```rust {#row-eff}
/// An effect: what the program performed, through which handle; an effect
/// on the machine's own interface has none. A row with `attempt_of` is a
/// later attempt of the effect first issued there.
#[derive(Clone, Debug, PartialEq)]
pub struct EffBody {
    pub tag: Tag,
    pub handle: Option<Handle>,
    pub arg: Datum,
    pub class: DurabilityClass,
    pub attempt_of: Option<Position>,
}
```

An `eff_result` answers one attempt. Three outcomes are final, and the
program hears them; two are recovery's record of an attempt that will be
followed by another, and nobody hears them. A refusal is final: the
machine answered the effect itself. A sealed call's final outcome is held
by its kind alone, with the call whose key seals its content in the row.

<a name="chunk-row-outcome"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#row-outcome`</sub>

```rust {#row-outcome}
/// What an attempt came to.
#[derive(Clone, Debug, PartialEq)]
pub enum AttemptResult {
    /// Answered with a value. Final: the program hears it.
    Returned(Datum),
    /// The handler failed. Final: the program hears it.
    Failed(EdgeFailure),
    /// The machine refused the request before any handler. Final.
    Refused(Refused),
    /// Recovery found the attempt never reached the world; another follows.
    NotSent(String),
    /// Nothing says how the attempt ended; with `ask_again`, another follows.
    Unknown { detail: String, ask_again: bool },
    /// The final outcome of an effect of a sealed call, held without its
    /// content: what it came to, and the call whose key seals it in its
    /// row. Final: a resume opens the row before the program hears it.
    Sealed { call: String, kind: FinalKind },
}

/// Which final outcome an answer came to, as a sealed answer keeps it.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum FinalKind {
    Returned,
    Failed,
    Refused,
}

impl AttemptResult {
    /// Whether the program hears this outcome as its effect's answer.
    pub fn is_final(&self) -> bool {
        matches!(self, AttemptResult::Returned(_) | AttemptResult::Failed(_) | AttemptResult::Refused(_)
            | AttemptResult::Sealed { .. })
    }
}
```

An `input` row records what arrives. A check is one: it records what the
program found without waiting, and where in arrival order it looked. A
revocation is another: from its row on, the handle reaches nothing. A
grant is another: a handle minted mid-run, for a child or for a
capability handed over in a value. An arrival records whether its caller
declared the input a read, since a read's turn is refused what a query
cannot do and a replay must refuse it the same; a row that says nothing
was a write. A withdrawal is another: the answers under the ids of one or
more requests are withdrawn, and each request stays heard.

<a name="chunk-row-input"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#row-input`</sub>

```rust {#row-input}
/// Everything that arrives.
#[derive(Clone, Debug, PartialEq)]
pub enum InputBody {
    /// A check that did not wait: the effects it named, by their first
    /// positions, and those whose final answers had arrived unheard. Its
    /// position pins where in arrival order the check happened.
    Check { on: Vec<Position>, ready: Vec<Position> },
    /// The capability behind `handle` was revoked: every issue on it after
    /// this row is refused.
    Revoked { handle: Handle },
    /// The final answer to the attempt at `answers`, arriving from outside:
    /// a message, by the id its sender gave it, or a wake. A message is
    /// heard once, however often it is sent. `read` when a caller outside
    /// the machine declared it a read (`InputClass::Read`). `opens_turn`
    /// when it arrived on a receive while the cog waited with nothing else
    /// unheard, so what the cog did next was for it alone
    /// (`x0k:implementation/platform/runtime`, "The call whose turn
    /// performed an effect").
    Arrival { answers: Position, id: String, value: Datum, read: bool, opens_turn: bool },
    /// A handle minted in the cog's table mid-run, for `install`: a child
    /// it spawned, or a capability handed to it in a value.
    Granted { handle: Handle, install: Install },
    /// An interrupt from outside, for `why`, taken when the cog had spent
    /// `spent` in the units its runs are bounded by: the reduction its
    /// adapter held apart, or its next, answered that it had no stop.
    /// `reduce` is which reduction that was, counted from the instance's
    /// last hearing, where its adapter counts them: a replay answers that
    /// reduction interrupted however many steps reach it, so a build that
    /// jets other laws replays it where it was taken. With none, a replay
    /// sets the program going interrupted at the same spend.
    Interrupted { spent: Units, why: String, reduce: Option<u64> },
    /// The answers given under each of the requests `ids` are withdrawn:
    /// each id stays heard, so it is never heard again, and from this row on
    /// no caller is answered its reply and no effect its turn issued is
    /// performed again (`x0k:implementation/platform/runtime-answers-withdrawn`).
    Withdrawn { ids: Vec<String> },
    /// The answers given under `ids` by `cog`, an ended cog of this cog's
    /// family, are withdrawn, as if this cog had heard them: `sealed` are
    /// those that were sealed calls, whose keys this cog destroys, spelled
    /// `sealed_calls`, since a row's `sealed` is its own seal
    /// (`x0k:implementation/platform/runtime-sealed-calls`).
    WithdrawnFor { cog: CogId, ids: Vec<String>, sealed: Vec<String> },
}
```

The machine answers a request itself, before any handler, for a handle it
never minted, a capability revoked, an operation not declared, a value out
of shape, an argument outside the grant's scopes, one effect past the
bound, or an operation above the ceiling of the read its turn answers.

<a name="chunk-row-refused"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#row-refused`</sub>

```rust {#row-refused}
/// Why the machine answered a request itself.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum Refused {
    NoSuchHandle(Handle),
    NotAnOperation { handle: Handle, op: String },
    OverOutstanding { cap: u32 },
    /// The capability behind the handle was revoked before the issue.
    Revoked(Handle),
    /// The argument, or a handler's answer, fails the operation's shape.
    Unshaped { op: String, fails: String },
    /// A spawn or a call to another cog, issued while a sealed call is under
    /// way: what it carries would reach another cog's rows in the clear
    /// (`x0k:implementation/platform/runtime-sealed-calls`).
    SealedTurn { op: String },
    /// The argument gives `argument` a value outside every scope the grant
    /// holds for it, or gives it none (`value: None`): the grant language's
    /// `outside-argument-scope`.
    OutsideArgumentScope { op: String, argument: String, value: Option<String> },
    /// The operation is declared `class`, above the `ceiling` of the turn
    /// that issued it: the turn of an input its caller declared a read.
    PastCeiling { op: String, class: EffectCeiling, ceiling: EffectCeiling },
}

impl std::fmt::Display for Refused {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Refused::NoSuchHandle(handle) => write!(f, "no handle {} is installed", handle.0),
            Refused::NotAnOperation { handle, op } => write!(f, "handle {} has no operation {op}", handle.0),
            Refused::OverOutstanding { cap } => write!(f, "{cap} effects are already outstanding"),
            Refused::Revoked(handle) => write!(f, "the capability behind handle {} was revoked", handle.0),
            Refused::Unshaped { op, fails } => write!(f, "{op} fails its shape: {fails}"),
            Refused::OutsideArgumentScope { op, argument, value: Some(value) } =>
                write!(f, "{op} gives {argument} {value:?}, outside every scope the grant holds for {argument}"),
            Refused::OutsideArgumentScope { op, argument, value: None } =>
                write!(f, "{op} gives no {argument}, which the grant bounds"),
            Refused::PastCeiling { op, class, ceiling } => write!(f,
                "{op} is {}, past the ceiling {} of the read this turn answers", class.as_class_str(), ceiling.as_class_str()),
            Refused::SealedTurn { op } => write!(f, "{op} is refused while a sealed call is under way"),
        }
    }
}
```

<a name="chunk-row-result"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#row-result`</sub>

```rust {#row-result}
/// The answer to the attempt at `answers`, with the binding that gave it
/// and the closed procedure whose run heard it as provenance, never as
/// part of the effect's key.
#[derive(Clone, Debug, PartialEq)]
pub struct ResultBody {
    pub answers: Position,
    pub outcome: AttemptResult,
    pub binding: Option<Binding>,
    pub recorded: Option<Datum>,
    /// Written by recovery from a probe's finding, not by the handler.
    pub by_probe: bool,
    /// The pin of the closed procedure the cog runs, as its `admit` row
    /// records it: a result read on its own names what it came from.
    pub closure: ClosurePin,
}
```

A cog ends with its program's value, with a fault, or having spent its
total of one unit; the terminal names the unit.

<a name="chunk-row-ended"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#row-ended`</sub>

```rust {#row-ended}
/// How an execution ended: its one terminal.
#[derive(Clone, Debug, PartialEq)]
pub enum Ended {
    Value(Datum),
    Faulted(String),
    /// The cog spent its total of this unit.
    Exhausted(String),
    /// The cog was ended from outside, on request, for the reason given:
    /// not a fault.
    Closed(String),
}
```

<a name="chunk-row-module"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#row-module` · assembles [row-doc](#chunk-row-doc) · [row-row](#chunk-row-row) · [row-body](#chunk-row-body) · [row-admit](#chunk-row-admit) · [row-eff](#chunk-row-eff) · [row-outcome](#chunk-row-outcome) · [row-input](#chunk-row-input) · [row-refused](#chunk-row-refused) · [row-result](#chunk-row-result) · [row-ended](#chunk-row-ended)</sub>

```rust {#row-module file="src/row.rs"}
<<row-doc>>

<<row-row>>

<<row-body>>

<<row-admit>>

<<row-eff>>

<<row-outcome>>

<<row-input>>

<<row-refused>>

<<row-result>>

<<row-ended>>
```

## A row as a value

Each row becomes a map with its kind, its clock and its body's fields, every
one named. Reading back refuses, by the field's name, anything missing or
of the wrong kind; nothing is defaulted. The rest is plain shuffling: a
helper to spell each part and one to read it back.

<a name="chunk-rowd-doc"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#rowd-doc`</sub>

```rust {#rowd-doc}
//! A row as a `Datum`, and back: what a store spells as canonical CBOR.
//! Every field is named; a row that does not read back exactly is refused.
use std::collections::BTreeMap;

use x0k_runtime_contract::{
    ArgumentPlaces, ArgumentScopes, Binding, Datum, Declaration, DurabilityClass, EdgeFailure, EffectCeiling, OnPark, Place,
    Recovery, Withdrawal,
};

use crate::ids::{ClosurePin, CogId, Handle, InterfacePin, OpName, Position, Tag};
use crate::install::{DeclaredShapes, Derivation, HandlerRef, Install, MachineHandler, OpShape, Resolved};
use x0k_runtime_contract::shape::{Fingerprint, Verdict};
use crate::budget::Units;
use crate::row::{AdmitBody, Body, EffBody, Ended, FinalKind, InputBody, AttemptResult, Refused, ResultBody, Row};

/// Why a `Datum` is not a row, naming the field.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct NotARow(pub String);

pub(crate) type Fields = BTreeMap<String, Datum>;
```

<a name="chunk-rowd-basics"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#rowd-basics`</sub>

```rust {#rowd-basics}
pub(crate) fn as_text(value: &str) -> Datum {
    Datum::Text(value.to_string())
}

pub(crate) fn as_int(value: u64) -> Datum {
    Datum::Integer(value.into())
}


pub(crate) fn read_field<'a>(fields: &'a Fields, name: &str) -> Result<&'a Datum, NotARow> {
    fields.get(name).ok_or_else(|| NotARow(format!("no field {name:?}")))
}

pub(crate) fn read_text(fields: &Fields, name: &str) -> Result<String, NotARow> {
    match read_field(fields, name)? {
        Datum::Text(value) => Ok(value.clone()),
        _ => Err(NotARow(format!("{name:?} is not text"))),
    }
}

pub(crate) fn read_u64(fields: &Fields, name: &str) -> Result<u64, NotARow> {
    match read_field(fields, name)? {
        Datum::Integer(value) => value.to_u64().ok_or_else(|| NotARow(format!("{name:?} is past 64 bits"))),
        _ => Err(NotARow(format!("{name:?} is not an integer"))),
    }
}

pub(crate) fn read_bool(fields: &Fields, name: &str) -> Result<bool, NotARow> {
    match read_field(fields, name)? {
        Datum::Bool(value) => Ok(*value),
        _ => Err(NotARow(format!("{name:?} is not a bool"))),
    }
}

pub(crate) fn read_map<'a>(datum: &'a Datum, what: &str) -> Result<&'a Fields, NotARow> {
    match datum {
        Datum::Map(fields) => Ok(fields),
        _ => Err(NotARow(format!("{what} is not a map"))),
    }
}

fn non_null(datum: &Datum) -> Option<&Datum> {
    (*datum != Datum::Null).then_some(datum)
}
```

A declaration spells its three classes and, only where it says so, what
withdrawing it means and that it is answered by reference. An install
that says neither spells as it did before operations could say them, so
every admission a journal already holds names the same cog when it is
admitted again.

<a name="chunk-rowd-declaration"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#rowd-declaration`</sub>

```rust {#rowd-declaration}
fn spell_class(class: DurabilityClass) -> Datum {
    as_text(class.as_str())
}

fn read_class(fields: &Fields, name: &str) -> Result<DurabilityClass, NotARow> {
    read_text(fields, name)?.parse().map_err(|_| NotARow(format!("{name:?} is not a durability class")))
}

fn spell_declaration(declared: &Declaration) -> Datum {
    let (recovery, probe) = match declared.recovery() {
        Recovery::Observation => ("observation", false),
        Recovery::Consequential { probe } => ("consequential", probe),
    };
    let mut spelled = Datum::map([
        ("side_effect", as_text(declared.side_effect().as_class_str())),
        ("recovery", as_text(recovery)),
        ("probe", Datum::Bool(probe)),
        ("durability", spell_class(declared.durability())),
    ]);
    // A withdrawal, an answer by reference and a park answered unknown join
    // the spelling only where declared, so an install that declares none of
    // them spells, and so pins, as before.
    if let (Datum::Map(fields), Some(withdrawal)) = (&mut spelled, declared.declared_withdrawal()) {
        fields.insert("withdrawal".to_string(), as_text(withdrawal.as_str()));
    }
    if let (Datum::Map(fields), true) = (&mut spelled, declared.by_reference()) {
        fields.insert("answered".to_string(), as_text("by_reference"));
    }
    if let (Datum::Map(fields), OnPark::Unknown) = (&mut spelled, declared.on_park()) {
        fields.insert("on_park".to_string(), as_text("unknown"));
    }
    spelled
}

fn read_declaration(datum: &Datum) -> Result<Declaration, NotARow> {
    let fields = read_map(datum, "a declaration")?;
    let side_effect = EffectCeiling::from_class_str(&read_text(fields, "side_effect")?)
        .ok_or_else(|| NotARow("an unknown side-effect class".into()))?;
    let recovery = match read_text(fields, "recovery")?.as_str() {
        "observation" => Recovery::Observation,
        "consequential" => Recovery::Consequential { probe: read_bool(fields, "probe")? },
        other => return Err(NotARow(format!("an unknown recovery {other:?}"))),
    };
    let declared = Declaration::new(side_effect, recovery, read_class(fields, "durability")?)
        .map_err(|inconsistent| NotARow(format!("an inconsistent declaration: {inconsistent}")))?;
    let declared = match fields.get("withdrawal") {
        None => declared,
        Some(_) => Withdrawal::of_str(&read_text(fields, "withdrawal")?).map(|withdrawal| declared.withdrawn_as(withdrawal))
            .ok_or_else(|| NotARow("an unknown withdrawal".into()))?,
    };
    let declared = match fields.get("on_park") {
        None => declared,
        Some(_) if read_text(fields, "on_park")? == "unknown" => declared.parks_as(OnPark::Unknown),
        Some(_) => return Err(NotARow("an unknown meaning of a park".into())),
    };
    match fields.get("answered") {
        None => Ok(declared),
        Some(_) if read_text(fields, "answered")? == "by_reference" => declared.answered_by_reference()
            .map_err(|inconsistent| NotARow(format!("an inconsistent declaration: {inconsistent}"))),
        Some(_) => Err(NotARow("an unknown way of answering".into())),
    }
}
```

<a name="chunk-rowd-binding"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#rowd-binding`</sub>

```rust {#rowd-binding}
fn spell_binding(binding: &Binding) -> Datum {
    Datum::map([
        ("artifact", as_text(&binding.artifact)),
        ("interface", as_text(&binding.interface)),
        ("admission", as_text(&binding.admission)),
    ])
}

fn read_binding(datum: &Datum) -> Result<Binding, NotARow> {
    let fields = read_map(datum, "a binding")?;
    Ok(Binding {
        artifact: read_text(fields, "artifact")?,
        interface: read_text(fields, "interface")?,
        admission: read_text(fields, "admission")?,
    })
}

fn spell_scopes(scopes: &ArgumentScopes) -> Datum {
    Datum::Map(scopes.0.iter().map(|(command, arguments)| {
        let arguments = arguments.iter()
            .map(|(argument, allowed)| (argument.clone(), Datum::List(allowed.iter().map(|s| as_text(s)).collect())))
            .collect();
        (command.clone(), Datum::Map(arguments))
    }).collect())
}

fn read_scopes(datum: &Datum) -> Result<ArgumentScopes, NotARow> {
    let mut read = BTreeMap::new();
    for (command, arguments) in read_map(datum, "argument scopes")? {
        let mut held = BTreeMap::new();
        for (argument, allowed) in read_map(arguments, "a command's scopes")? {
            let Datum::List(allowed) = allowed else { return Err(NotARow("a scope that is not a list".into())) };
            let allowed = allowed.iter().map(|scope| match scope {
                Datum::Text(scope) => Ok(scope.clone()),
                _ => Err(NotARow("a scope that is not text".into())),
            }).collect::<Result<_, _>>()?;
            held.insert(argument.clone(), allowed);
        }
        read.insert(command.clone(), held);
    }
    Ok(ArgumentScopes(read))
}

/// An operation's argument places: per argument, its places in order,
/// each `{path, prefix}`, `{path, present}`, `{path, keys}`, `{path, each}`
/// or `{within: true}`.
fn spell_places(places: &ArgumentPlaces) -> Datum {
    let path = |path: &[String]| Datum::List(path.iter().map(|field| as_text(field)).collect());
    Datum::Map(places.0.iter().map(|(argument, places)| (argument.clone(), Datum::List(places.iter().map(|place| match place {
        Place::Text { path: at, prefix } => Datum::map([("path", path(at)), ("prefix", as_text(prefix))]),
        Place::Present { path: at, value } => Datum::map([("path", path(at)), ("present", as_text(value))]),
        Place::Within => Datum::map([("within", Datum::Bool(true))]),
        Place::Keys { path: at, prefix } => Datum::map([("path", path(at)), ("keys", as_text(prefix))]),
        Place::Each { path: at, prefix } => Datum::map([("path", path(at)), ("each", as_text(prefix))]),
    }).collect()))).collect())
}

fn read_places(datum: &Datum) -> Result<ArgumentPlaces, NotARow> {
    let mut read = BTreeMap::new();
    for (argument, places) in read_map(datum, "argument places")? {
        let Datum::List(places) = places else { return Err(NotARow("places that are not a list".into())) };
        let places = places.iter().map(|place| {
            let fields = read_map(place, "a place")?;
            if fields.contains_key("within") {
                return Ok(Place::Within);
            }
            let Datum::List(at) = read_field(fields, "path")? else { return Err(NotARow("a path that is not a list".into())) };
            let path = at.iter().map(|field| match field {
                Datum::Text(field) => Ok(field.clone()),
                _ => Err(NotARow("a path field that is not text".into())),
            }).collect::<Result<_, _>>()?;
            Ok(if fields.contains_key("present") {
                Place::Present { path, value: read_text(fields, "present")? }
            } else if fields.contains_key("keys") {
                Place::Keys { path, prefix: read_text(fields, "keys")? }
            } else if fields.contains_key("each") {
                Place::Each { path, prefix: read_text(fields, "each")? }
            } else {
                Place::Text { path, prefix: read_text(fields, "prefix")? }
            })
        }).collect::<Result<_, NotARow>>()?;
        read.insert(argument.clone(), places);
    }
    Ok(ArgumentPlaces(read))
}
```

<a name="chunk-rowd-install"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#rowd-install`</sub>

```rust {#rowd-install}
pub(crate) fn spell_install(install: &Install) -> Datum {
    let handler = match &install.handler {
        HandlerRef::Edge(edge) => ("edge", spell_binding(edge)),
        HandlerRef::Machine(handler) => ("machine", spell_machine_handler(handler)),
    };
    Datum::map([
        ("interface", as_text(&install.interface.0)),
        ("name", as_text(&install.name)),
        ("ops", Datum::Map(install.ops.iter().map(|(op, declared)| (op.0.clone(), spell_declaration(declared))).collect())),
        handler,
        ("scopes", spell_scopes(&install.scopes)),
        ("shapes", Datum::Map(install.shapes.iter().filter(|(_, shape)| !declares_only(shape)).map(|(op, shape)| {
            let mut spelled = vec![
                ("arg", Datum::List(shape.arg.iter().cloned().collect())),
                ("answer", Datum::List(shape.answer.iter().cloned().collect())),
            ];
            if !shape.places.is_empty() {
                spelled.push(("places", spell_places(&shape.places)));
            }
            (op.0.clone(), Datum::map(spelled))
        }).collect())),
    ])
}

/// Whether `shape` holds a handler's declared shapes and nothing a cog's
/// id hashes: such an operation is spelled among the declared shapes only.
fn declares_only(shape: &OpShape) -> bool {
    !shape.declared.is_empty() && shape.arg.is_none() && shape.answer.is_none() && shape.places.is_empty()
}

/// The shapes `install`'s handler declares, by operation, or null when it
/// declares none. They are recorded beside an install, never in it: what
/// an install spells is what a cog's id hashes.
pub(crate) fn spell_declared(install: &Install) -> Datum {
    let recorded = |shape: &Option<Datum>| Datum::List(shape.iter().cloned().collect());
    let declared: Fields = install.shapes.iter().filter(|(_, shape)| !shape.declared.is_empty()).map(|(op, shape)| {
        let mut spelled = vec![("arg", recorded(&shape.declared.arg)), ("answer", recorded(&shape.declared.answer))];
        if let Some(derived) = &shape.declared.derived_answer {
            spelled.push(("derived_answer", derived.clone()));
        }
        if let Some(resolved) = &shape.resolved {
            let verdict = |verdict: &Option<Verdict>| Datum::List(verdict.iter().map(spell_verdict).collect());
            let mut fields = vec![
                ("rules", as_int(resolved.rules.into())), ("arg", verdict(&resolved.arg)), ("answer", verdict(&resolved.answer)),
            ];
            if let Some(derived) = &resolved.derived {
                fields.push(("derived", Datum::map([
                    ("artifact", as_text(&derived.artifact)), ("fingerprint", as_text(&derived.fingerprint.0)),
                    ("against", Datum::List(derived.against.iter().map(spell_verdict).collect())),
                ])));
            }
            spelled.push(("resolved", Datum::map(fields)));
        }
        (op.0.clone(), Datum::map(spelled))
    }).collect();
    if declared.is_empty() { Datum::Null } else { Datum::Map(declared) }
}

/// A verdict: `total`, or its places under `partial`, or its place under
/// `disjoint`.
fn spell_verdict(verdict: &Verdict) -> Datum {
    match verdict {
        Verdict::Total => as_text("total"),
        Verdict::Partial(places) => Datum::map([("partial", Datum::List(places.iter().map(|place| as_text(place)).collect()))]),
        Verdict::Disjoint(place) => Datum::map([("disjoint", as_text(place))]),
    }
}

fn read_verdict(datum: &Datum) -> Result<Option<Verdict>, NotARow> {
    let Some(verdict) = read_recorded(datum)? else { return Ok(None) };
    Ok(Some(match &verdict {
        Datum::Text(total) if total == "total" => Verdict::Total,
        Datum::Map(fields) => match (fields.get("partial"), fields.get("disjoint")) {
            (Some(Datum::List(places)), None) => Verdict::Partial(places.iter().map(|place| match place {
                Datum::Text(place) => Ok(place.clone()),
                _ => Err(NotARow("a verdict's place is not text".into())),
            }).collect::<Result<_, _>>()?),
            (None, Some(Datum::Text(place))) => Verdict::Disjoint(place.clone()),
            _ => return Err(NotARow("a verdict is neither partial nor disjoint".into())),
        },
        _ => return Err(NotARow("a verdict is not one this reads".into())),
    }))
}

/// A derivation, as `spell_declared` writes it.
fn read_derivation(fields: &Fields) -> Result<Derivation, NotARow> {
    let text = |name: &str| match read_field(fields, name)? {
        Datum::Text(text) => Ok(text.clone()),
        _ => Err(NotARow(format!("a derivation's {name} is not text"))),
    };
    let Datum::List(against) = read_field(fields, "against")? else {
        return Err(NotARow("a derivation's verdicts are not a list".into()));
    };
    let against = against.iter().map(|verdict| read_verdict(&Datum::List(vec![verdict.clone()]))?
        .ok_or_else(|| NotARow("a derivation's verdict is missing".into()))).collect::<Result<_, _>>()?;
    Ok(Derivation { artifact: text("artifact")?, fingerprint: Fingerprint(text("fingerprint")?), against })
}

/// `install` with the declared shapes `datum` records beside it.
pub(crate) fn read_declared(mut install: Install, datum: Option<&Datum>) -> Result<Install, NotARow> {
    let Some(declared) = datum.and_then(non_null) else { return Ok(install) };
    for (op, shapes) in read_map(declared, "an install's declared shapes")? {
        let shapes = read_map(shapes, "an operation's declared shapes")?;
        let shape = install.shapes.entry(OpName(op.clone())).or_default();
        shape.declared = DeclaredShapes {
            arg: read_recorded(read_field(shapes, "arg")?)?,
            answer: read_recorded(read_field(shapes, "answer")?)?,
            derived_answer: shapes.get("derived_answer").cloned(),
        };
        shape.resolved = match shapes.get("resolved") {
            None => None,
            Some(resolved) => {
                let resolved = read_map(resolved, "a resolution")?;
                let rules = u32::try_from(read_u64(resolved, "rules")?).map_err(|_| NotARow("a rules version past 32 bits".into()))?;
                let derived = match resolved.get("derived") {
                    None => None,
                    Some(derived) => Some(read_derivation(read_map(derived, "a derivation")?)?),
                };
                Some(Resolved { rules, arg: read_verdict(read_field(resolved, "arg")?)?, answer: read_verdict(read_field(resolved, "answer")?)?,
                    derived })
            }
        };
    }
    Ok(install)
}

pub(crate) fn read_install(datum: &Datum) -> Result<Install, NotARow> {
    let fields = read_map(datum, "an install")?;
    let ops = read_map(read_field(fields, "ops")?, "an install's ops")?.iter()
        .map(|(op, declared)| Ok((OpName(op.clone()), read_declaration(declared)?)))
        .collect::<Result<_, NotARow>>()?;
    Ok(Install {
        interface: InterfacePin(read_text(fields, "interface")?),
        name: read_text(fields, "name")?,
        ops,
        handler: match fields.get("edge") {
            Some(edge) => HandlerRef::Edge(read_binding(edge)?),
            None => HandlerRef::Machine(read_machine_handler(read_field(fields, "machine")?)?),
        },
        scopes: read_scopes(read_field(fields, "scopes")?)?,
        shapes: read_map(read_field(fields, "shapes")?, "an install's shapes")?.iter().map(|(op, shape)| {
            let shape = read_map(shape, "a shape")?;
            Ok((OpName(op.clone()), OpShape {
                arg: read_recorded(read_field(shape, "arg")?)?,
                answer: read_recorded(read_field(shape, "answer")?)?,
                places: shape.get("places").map(read_places).transpose()?.unwrap_or_default(),
                declared: DeclaredShapes::default(),
                resolved: None,
            }))
        }).collect::<Result<_, NotARow>>()?,
    })
}

fn spell_machine_handler(handler: &MachineHandler) -> Datum {
    let (channel, cog_id) = match handler {
        MachineHandler::Ingress { channel } | MachineHandler::Egress { channel } => (as_text(channel), Datum::Null),
        MachineHandler::Cog { cog_id } => (Datum::Null, as_text(cog_id)),
        _ => (Datum::Null, Datum::Null),
    };
    Datum::map([("kind", as_text(handler.kind().0)), ("channel", channel), ("exec", cog_id)])
}

fn read_machine_handler(datum: &Datum) -> Result<MachineHandler, NotARow> {
    let fields = read_map(datum, "a machine handler")?;
    Ok(match read_text(fields, "kind")?.as_str() {
        "clock" => MachineHandler::Clock,
        "wake" => MachineHandler::Wake,
        "ingress" => MachineHandler::Ingress { channel: read_text(fields, "channel")? },
        "journal" => MachineHandler::JournalRead,
        "load" => MachineHandler::Load,
        "egress" => MachineHandler::Egress { channel: read_text(fields, "channel")? },
        "spawn" => MachineHandler::Spawn,
        "cog" => MachineHandler::Cog { cog_id: read_text(fields, "exec")? },
        "serve" => MachineHandler::Serve,
        other => return Err(NotARow(format!("an unknown machine handler {other:?}"))),
    })
}
```

A root execution's id hashes the `admit` row's identity fields, its clock
left out (`effect-identity` §1).

<a name="chunk-rowd-admit"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#rowd-admit`</sub>

```rust {#rowd-admit}
/// An `admit` row's identity fields: what a root execution's id hashes.
pub fn admit_identity(admit: &AdmitBody) -> Datum {
    Datum::map([
        ("program", as_text(&admit.program)),
        ("adapter", as_text(&admit.adapter)),
        ("interpreter", admit.interpreter.clone()),
        ("input", admit.input.clone()),
        ("installs", Datum::List(admit.installs.iter().map(spell_install).collect())),
        ("nonce", as_text(&admit.nonce)),
        ("parent", match &admit.parent {
            Some((cog_id, at)) => Datum::map([("exec", as_text(cog_id.as_str())), ("at", as_int(*at))]),
            None => Datum::Null,
        }),
    ])
}

fn read_admit(fields: &Fields) -> Result<AdmitBody, NotARow> {
    let Datum::List(installs) = read_field(fields, "installs")? else {
        return Err(NotARow("\"installs\" is not a list".into()));
    };
    let parent = match non_null(read_field(fields, "parent")?) {
        Some(parent) => {
            let parent = read_map(parent, "a parent")?;
            Some((CogId::new(read_text(parent, "exec")?), read_u64(parent, "at")?))
        }
        None => None,
    };
    Ok(AdmitBody {
        program: read_text(fields, "program")?,
        adapter: read_text(fields, "adapter")?,
        interpreter: read_field(fields, "interpreter")?.clone(),
        input: read_field(fields, "input")?.clone(),
        installs: match fields.get("declared").and_then(non_null) {
            None => installs.iter().map(read_install).collect::<Result<_, _>>()?,
            Some(Datum::List(declared)) if declared.len() == installs.len() => installs.iter().zip(declared)
                .map(|(install, declared)| read_declared(read_install(install)?, Some(declared)))
                .collect::<Result<_, _>>()?,
            Some(_) => return Err(NotARow("\"declared\" is not a list as long as \"installs\"".into())),
        },
        nonce: read_text(fields, "nonce")?,
        parent,
        closure: match read_field(fields, "closure")? {
            Datum::Null => None,
            _ => Some(ClosurePin(read_text(fields, "closure")?)),
        },
        rests_on_input: fields.get("rests_on_input") == Some(&Datum::Bool(true)),
    })
}
```

<a name="chunk-rowd-outcome"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#rowd-outcome`</sub>

```rust {#rowd-outcome}
fn spell_failure(failure: &EdgeFailure) -> Datum {
    Datum::map([("kind", as_text(failure.kind())), ("reason", as_text(failure.reason()))])
}

pub(crate) fn spell_refusal(refused: &Refused) -> Datum {
    match refused {
        Refused::NoSuchHandle(handle) => Datum::map([("rule", as_text("no-such-handle")), ("handle", as_int(handle.0.into()))]),
        Refused::NotAnOperation { handle, op } =>
            Datum::map([("rule", as_text("not-an-operation")), ("handle", as_int(handle.0.into())), ("op", as_text(op))]),
        Refused::OverOutstanding { cap } => Datum::map([("rule", as_text("over-outstanding")), ("cap", as_int((*cap).into()))]),
        Refused::Revoked(handle) => Datum::map([("rule", as_text("revoked")), ("handle", as_int(handle.0.into()))]),
        Refused::Unshaped { op, fails } =>
            Datum::map([("rule", as_text("unshaped")), ("op", as_text(op)), ("fails", as_text(fails))]),
        Refused::OutsideArgumentScope { op, argument, value } => Datum::map([
            ("rule", as_text("outside-argument-scope")), ("op", as_text(op)), ("argument", as_text(argument)),
            ("value", value.as_deref().map_or(Datum::Null, as_text)),
        ]),
        Refused::PastCeiling { op, class, ceiling } => Datum::map([
            ("rule", as_text("past-ceiling")), ("op", as_text(op)), ("class", as_text(class.as_class_str())),
            ("ceiling", as_text(ceiling.as_class_str())),
        ]),
        Refused::SealedTurn { op } => Datum::map([("rule", as_text("sealed-turn")), ("op", as_text(op))]),
    }
}

fn read_handle(fields: &Fields) -> Result<Handle, NotARow> {
    u32::try_from(read_u64(fields, "handle")?).map(Handle).map_err(|_| NotARow("a handle past 32 bits".into()))
}

fn read_refusal(datum: &Datum) -> Result<Refused, NotARow> {
    let fields = read_map(datum, "a refusal")?;
    Ok(match read_text(fields, "rule")?.as_str() {
        "no-such-handle" => Refused::NoSuchHandle(read_handle(fields)?),
        "not-an-operation" => Refused::NotAnOperation { handle: read_handle(fields)?, op: read_text(fields, "op")? },
        "over-outstanding" => Refused::OverOutstanding {
            cap: u32::try_from(read_u64(fields, "cap")?).map_err(|_| NotARow("a cap past 32 bits".into()))?,
        },
        "revoked" => Refused::Revoked(read_handle(fields)?),
        "unshaped" => Refused::Unshaped { op: read_text(fields, "op")?, fails: read_text(fields, "fails")? },
        "outside-argument-scope" => Refused::OutsideArgumentScope {
            op: read_text(fields, "op")?, argument: read_text(fields, "argument")?,
            value: match read_field(fields, "value")? {
                Datum::Null => None,
                _ => Some(read_text(fields, "value")?),
            },
        },
        "past-ceiling" => {
            let class = |name: &str| EffectCeiling::from_class_str(&read_text(fields, name)?)
                .ok_or_else(|| NotARow(format!("a refusal's {name} names no effect class")));
            Refused::PastCeiling { op: read_text(fields, "op")?, class: class("class")?, ceiling: class("ceiling")? }
        }
        "sealed-turn" => Refused::SealedTurn { op: read_text(fields, "op")? },
        other => return Err(NotARow(format!("an unknown refusal {other:?}"))),
    })
}

pub(crate) fn spell_outcome(outcome: &AttemptResult) -> Datum {
    match outcome {
        AttemptResult::Returned(value) => Datum::map([("outcome", as_text("returned")), ("value", value.clone())]),
        AttemptResult::Failed(edge) => Datum::map([("outcome", as_text("failed")), ("failure", spell_failure(edge))]),
        AttemptResult::Refused(rule) => Datum::map([("outcome", as_text("refused")), ("refusal", spell_refusal(rule))]),
        AttemptResult::NotSent(detail) => Datum::map([("outcome", as_text("not_sent")), ("detail", as_text(detail))]),
        AttemptResult::Unknown { detail, ask_again } => Datum::map([
            ("outcome", as_text("unknown")), ("detail", as_text(detail)), ("ask_again", Datum::Bool(*ask_again)),
        ]),
        AttemptResult::Sealed { call, kind } => Datum::map([
            ("outcome", as_text("sealed")), ("call", as_text(call)), ("kind", as_text(kind.as_str())),
        ]),
    }
}

pub(crate) fn read_outcome(datum: &Datum) -> Result<AttemptResult, NotARow> {
    let fields = read_map(datum, "an outcome")?;
    Ok(match read_text(fields, "outcome")?.as_str() {
        "returned" => AttemptResult::Returned(read_field(fields, "value")?.clone()),
        "failed" => {
            let failure = read_map(read_field(fields, "failure")?, "a failure")?;
            AttemptResult::Failed(EdgeFailure::of_kind(&read_text(failure, "kind")?, read_text(failure, "reason")?)
                .ok_or_else(|| NotARow("an unknown failure kind".into()))?)
        }
        "refused" => AttemptResult::Refused(read_refusal(read_field(fields, "refusal")?)?),
        "not_sent" => AttemptResult::NotSent(read_text(fields, "detail")?),
        "unknown" => AttemptResult::Unknown { detail: read_text(fields, "detail")?, ask_again: read_bool(fields, "ask_again")? },
        "sealed" => AttemptResult::Sealed {
            call: read_text(fields, "call")?,
            kind: FinalKind::named(&read_text(fields, "kind")?).ok_or_else(|| NotARow("an unknown sealed outcome kind".into()))?,
        },
        other => return Err(NotARow(format!("an unknown outcome {other:?}"))),
    })
}

/// Positions as a list of integers.
fn spell_positions(positions: &[Position]) -> Datum {
    Datum::List(positions.iter().map(|at| as_int(*at)).collect())
}

fn read_positions(datum: &Datum) -> Result<Vec<Position>, NotARow> {
    let Datum::List(held) = datum else { return Err(NotARow("positions that are not a list".into())) };
    held.iter().map(|at| read_position(at)?.ok_or_else(|| NotARow("a null position".into()))).collect()
}

/// What an edge recorded beside its answer: a list of none or one, so a
/// recorded null is told from nothing recorded.
fn read_recorded(datum: &Datum) -> Result<Option<Datum>, NotARow> {
    match datum {
        Datum::List(held) if held.len() <= 1 => Ok(held.first().cloned()),
        _ => Err(NotARow("\"recorded\" is not a list of none or one".into())),
    }
}

fn read_position(datum: &Datum) -> Result<Option<Position>, NotARow> {
    match datum {
        Datum::Null => Ok(None),
        Datum::Integer(at) => at.to_u64().map(Some).ok_or_else(|| NotARow("a position past 64 bits".into())),
        _ => Err(NotARow("a position that is not an integer".into())),
    }
}
```

A row of a sealed call is spelled as its clear form is, with its content
field taken out and `sealed: {call, ct}` in its place: an arrival without
its `value`, an effect without its `arg`, and an answer whose `result` is
the sealed outcome, recorded with its meters alone. A reader that predates
sealing finds no `value` or `arg`, or an outcome kind it does not know, and
refuses the row by name, so it never answers from a sealed journal
(`x0k:implementation/platform/runtime-sealed-calls`).

<a name="chunk-rowd-to"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#rowd-to`</sub>

```rust {#rowd-to}
impl Row {
    /// This row as a `Datum`: its kind, its clock and its body's fields.
    pub fn to_datum(&self) -> Datum {
        let mut fields = match &self.body {
            Body::Admit(admit) => match admit_identity(admit) {
                Datum::Map(mut fields) => {
                    let closure = admit.closure.as_ref().map_or(Datum::Null, |closure| as_text(&closure.0));
                    fields.insert("closure".into(), closure);
                    let declared: Vec<Datum> = admit.installs.iter().map(spell_declared).collect();
                    if declared.iter().any(|declared| *declared != Datum::Null) {
                        fields.insert("declared".into(), Datum::List(declared));
                    }
                    if admit.rests_on_input {
                        fields.insert("rests_on_input".into(), Datum::Bool(true));
                    }
                    fields
                }
                _ => BTreeMap::new(),
            },
            Body::Input(InputBody::Check { on, ready }) => BTreeMap::from([
                ("input".to_string(), as_text("check")),
                ("on".to_string(), spell_positions(on)),
                ("ready".to_string(), spell_positions(ready)),
            ]),
            Body::Input(InputBody::Revoked { handle }) => BTreeMap::from([
                ("input".to_string(), as_text("revoked")),
                ("handle".to_string(), as_int(handle.0.into())),
            ]),
            Body::Input(InputBody::Granted { handle, install }) => {
                let mut fields = BTreeMap::from([
                    ("input".to_string(), as_text("granted")),
                    ("handle".to_string(), as_int(handle.0.into())),
                    ("install".to_string(), spell_install(install)),
                ]);
                let declared = spell_declared(install);
                if declared != Datum::Null {
                    fields.insert("declared".into(), declared);
                }
                fields
            }
            Body::Input(InputBody::Arrival { answers, id, value, read, opens_turn }) => [
                ("input".to_string(), Some(as_text("arrival"))),
                ("answers".to_string(), Some(as_int(*answers))),
                ("id".to_string(), Some(as_text(id))),
                ("value".to_string(), Some(value.clone())),
                ("read".to_string(), read.then_some(Datum::Bool(true))),
                ("opens_turn".to_string(), opens_turn.then_some(Datum::Bool(true))),
            ].into_iter().filter_map(|(key, value)| Some((key, value?))).collect(),
            Body::Input(InputBody::Interrupted { spent, why, reduce }) => [
                ("input".to_string(), Some(as_text("interrupted"))),
                ("spent".to_string(), Some(Datum::Map(spent.0.iter().map(|(unit, amount)| (unit.clone(), as_int(*amount))).collect()))),
                ("why".to_string(), Some(as_text(why))),
                ("reduce".to_string(), reduce.map(as_int)),
            ].into_iter().filter_map(|(key, value)| Some((key, value?))).collect(),
            Body::Input(InputBody::Withdrawn { ids }) => BTreeMap::from([
                ("input".to_string(), as_text("withdrawn")),
                ("ids".to_string(), Datum::List(ids.iter().map(|id| as_text(id)).collect())),
            ]),
            Body::Input(InputBody::WithdrawnFor { cog, ids, sealed }) => BTreeMap::from([
                ("input".to_string(), as_text(crate::sealed::WITHDRAWN_FOR)),
                ("cog".to_string(), as_text(cog.as_str())),
                ("ids".to_string(), Datum::List(ids.iter().map(|id| as_text(id)).collect())),
                ("sealed_calls".to_string(), Datum::List(sealed.iter().map(|id| as_text(id)).collect())),
            ]),
            Body::Evolve(value) => BTreeMap::from([("value".to_string(), value.clone())]),
            Body::Eff(eff) => [
                ("interface", as_text(&eff.tag.interface.0)),
                ("op", as_text(&eff.tag.op.0)),
                ("handle", eff.handle.map_or(Datum::Null, |handle| as_int(handle.0.into()))),
                ("arg", eff.arg.clone()),
                ("class", spell_class(eff.class)),
                ("attempt_of", eff.attempt_of.map_or(Datum::Null, as_int)),
            ].into_iter().map(|(name, value)| (name.to_string(), value)).collect(),
            Body::EffResult(result) => [
                ("answers", as_int(result.answers)),
                ("result", spell_outcome(&result.outcome)),
                ("binding", result.binding.as_ref().map_or(Datum::Null, spell_binding)),
                ("recorded", Datum::List(result.recorded.iter().cloned().collect())),
                ("by_probe", Datum::Bool(result.by_probe)),
                ("closure", as_text(&result.closure.0)),
            ].into_iter().map(|(name, value)| (name.to_string(), value)).collect(),
            Body::Terminal(Ended::Value(value)) => BTreeMap::from([
                ("ended".to_string(), as_text("value")), ("value".to_string(), value.clone()),
            ]),
            Body::Terminal(Ended::Faulted(why)) => BTreeMap::from([
                ("ended".to_string(), as_text("faulted")), ("why".to_string(), as_text(why)),
            ]),
            Body::Terminal(Ended::Exhausted(unit)) => BTreeMap::from([
                ("ended".to_string(), as_text("exhausted")), ("unit".to_string(), as_text(unit)),
            ]),
            Body::Terminal(Ended::Closed(why)) => BTreeMap::from([
                ("ended".to_string(), as_text("closed")), ("why".to_string(), as_text(why)),
            ]),
        };
        if let Some(sealed) = &self.sealed {
            crate::sealed::spell_sealed(&mut fields, &self.body, sealed);
        }
        fields.insert("kind".into(), as_text(self.body.kind()));
        fields.insert("mclock".into(), as_int(self.mclock));
        Datum::Map(fields)
    }
```

<a name="chunk-rowd-from"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#rowd-from`</sub>

```rust {#rowd-from}
    /// The row `datum` is, or the field that is not one.
    pub fn from_datum(datum: &Datum) -> Result<Row, NotARow> {
        let fields = read_map(datum, "a row")?;
        let sealed = crate::sealed::read_sealed(fields)?;
        // A sealed row holds no content field: its content is in `sealed`.
        let content = |name: &str| match sealed {
            Some(_) => Ok(Datum::Null),
            None => read_field(fields, name).cloned(),
        };
        let body = match read_text(fields, "kind")?.as_str() {
            "admit" => Body::Admit(read_admit(fields)?),
            "input" => match read_text(fields, "input")?.as_str() {
                "check" => Body::Input(InputBody::Check {
                    on: read_positions(read_field(fields, "on")?)?,
                    ready: read_positions(read_field(fields, "ready")?)?,
                }),
                "revoked" => Body::Input(InputBody::Revoked { handle: read_handle(fields)? }),
                "granted" => Body::Input(InputBody::Granted {
                    handle: read_handle(fields)?,
                    install: read_declared(read_install(read_field(fields, "install")?)?, fields.get("declared"))?,
                }),
                "arrival" => Body::Input(InputBody::Arrival {
                    answers: read_u64(fields, "answers")?, id: read_text(fields, "id")?,
                    value: content("value")?,
                    read: match fields.get("read") {
                        None => false,
                        Some(Datum::Bool(true)) => true,
                        Some(_) => return Err(NotARow("an arrival's read is spelled only as true".into())),
                    },
                    opens_turn: match fields.get("opens_turn") {
                        None => false,
                        Some(Datum::Bool(true)) => true,
                        Some(_) => return Err(NotARow("an arrival's opens_turn is spelled only as true".into())),
                    },
                }),
                "interrupted" => {
                    let spent = read_map(read_field(fields, "spent")?, "an interrupt's spend")?;
                    let spent = spent.keys().map(|unit| Ok((unit.clone(), read_u64(spent, unit)?))).collect::<Result<_, NotARow>>()?;
                    let reduce = fields.contains_key("reduce").then(|| read_u64(fields, "reduce")).transpose()?;
                    Body::Input(InputBody::Interrupted { spent: Units(spent), why: read_text(fields, "why")?, reduce })
                }
                "withdrawn" => Body::Input(InputBody::Withdrawn { ids: crate::sealed::read_ids(fields, "ids")? }),
                crate::sealed::WITHDRAWN_FOR => Body::Input(InputBody::WithdrawnFor {
                    cog: CogId::new(read_text(fields, "cog")?),
                    ids: crate::sealed::read_ids(fields, "ids")?,
                    sealed: crate::sealed::read_ids(fields, "sealed_calls")?,
                }),
                other => return Err(NotARow(format!("an unknown input {other:?}"))),
            },
            "evolve" => Body::Evolve(read_field(fields, "value")?.clone()),
            "eff" => Body::Eff(EffBody {
                tag: Tag { interface: InterfacePin(read_text(fields, "interface")?), op: OpName(read_text(fields, "op")?) },
                handle: match read_field(fields, "handle")? {
                    Datum::Null => None,
                    _ => Some(read_handle(fields)?),
                },
                arg: content("arg")?,
                class: read_class(fields, "class")?,
                attempt_of: read_position(read_field(fields, "attempt_of")?)?,
            }),
            "eff_result" => Body::EffResult(ResultBody {
                answers: read_u64(fields, "answers")?,
                outcome: read_outcome(read_field(fields, "result")?)?,
                binding: non_null(read_field(fields, "binding")?).map(read_binding).transpose()?,
                recorded: read_recorded(read_field(fields, "recorded")?)?,
                by_probe: read_bool(fields, "by_probe")?,
                closure: ClosurePin(read_text(fields, "closure")?),
            }),
            "terminal" => Body::Terminal(match read_text(fields, "ended")?.as_str() {
                "value" => Ended::Value(read_field(fields, "value")?.clone()),
                "faulted" => Ended::Faulted(read_text(fields, "why")?),
                "exhausted" => Ended::Exhausted(read_text(fields, "unit")?),
                "closed" => Ended::Closed(read_text(fields, "why")?),
                other => return Err(NotARow(format!("an unknown end {other:?}"))),
            }),
            other => return Err(NotARow(format!("an unknown kind {other:?}"))),
        };
        Ok(Row { mclock: read_u64(fields, "mclock")?, body, sealed })
    }
}
```

Every kind of row, and every outcome, reads back through its bytes to
itself; and a row missing a field is refused by that field's name.

<a name="chunk-rowd-tests"></a><sub>[`src/row.rs`](../../crates/x0k-runtime/src/row.rs) · `#rowd-tests`</sub>

```rust {#rowd-tests}
#[cfg(test)]
mod tests {
    use super::*;
    use x0k_runtime_contract::Recovery;
    // Under wasm32 the suite's tests run through wasm-bindgen-test.
    #[cfg(target_arch = "wasm32")]
    use wasm_bindgen_test::wasm_bindgen_test as test;

    fn install() -> Install {
        let declared = Declaration::new(EffectCeiling::NonIdempotent, Recovery::Consequential { probe: true },
            DurabilityClass::WorldChanging).expect("consistent");
        let mut scopes = BTreeMap::new();
        scopes.insert("/service/counter".to_string(), BTreeMap::from([("by".to_string(), vec!["1".to_string()])]));
        Install {
            interface: InterfacePin("pin:counter".into()),
            name: "Counter".into(),
            ops: BTreeMap::from([(OpName("next".into()), declared)]),
            handler: HandlerRef::Edge(Binding { artifact: "counter".into(), interface: "pin:counter".into(), admission: "a".into() }),
            scopes: ArgumentScopes(scopes),
            shapes: BTreeMap::from([(OpName("next".into()), OpShape {
                arg: Some(Datum::Map(BTreeMap::from([("kind".to_string(), Datum::Text("int".into()))]))),
                answer: None,
                places: Default::default(),
                declared: Default::default(),
                resolved: None,
            })]),
        }
    }

    #[test]
    fn an_installs_argument_places_read_back_and_an_install_without_them_spells_as_before() {
        let mut placed = install();
        placed.shapes.get_mut(&OpName("next".into())).expect("a shape").places = ArgumentPlaces::default()
            .with("by", vec![Place::prefixed(&["step", "id"], "declared/"), Place::present(&["step", "argv"], "argv")])
            .with("mount", vec![Place::Within])
            .with("env", vec![Place::keys(&["env"], "")])
            .with("arg", vec![Place::each(&["args"], "-")]);
        assert_eq!(read_install(&spell_install(&placed)), Ok(placed));
        let Datum::Map(fields) = spell_install(&install()) else { panic!("an install spells as a map") };
        let Some(Datum::Map(shapes)) = fields.get("shapes") else { panic!("its shapes spell as a map") };
        let Some(Datum::Map(next)) = shapes.get("next") else { panic!("a shape spells as a map") };
        assert!(!next.contains_key("places"), "a shape with no places spells as it did before places");
    }

    #[test]
    fn every_row_kind_reads_back_through_its_canonical_bytes() {
        let tag = Tag { interface: InterfacePin("pin:counter".into()), op: OpName("next".into()) };
        let bodies = vec![
            Body::Admit(AdmitBody {
                program: "gls:counts".into(), adapter: "plan".into(), interpreter: Datum::Null,
                input: Datum::Integer(1u64.into()), installs: vec![install()], nonce: "n".into(),
                parent: Some((CogId::new("b3:ab"), 4)), closure: Some(ClosurePin("c1".into())), rests_on_input: false,
            }),
            Body::Eff(EffBody { tag: tag.clone(), handle: Some(Handle(0)), arg: Datum::Text("x".into()),
                class: DurabilityClass::WorldChanging, attempt_of: None }),
            Body::Eff(EffBody { tag, handle: Some(Handle(0)), arg: Datum::Null, class: DurabilityClass::ReadLocal,
                attempt_of: Some(1) }),
            Body::Eff(EffBody { tag: Tag { interface: InterfacePin(crate::ids::MACHINE_INTERFACE.into()),
                op: OpName("withdraw".into()) }, handle: None, arg: Datum::Integer(1u64.into()),
                class: DurabilityClass::ReadLocal, attempt_of: None }),
            Body::Input(InputBody::Check { on: vec![1, 3], ready: vec![3] }),
            Body::Input(InputBody::Revoked { handle: Handle(1) }),
            Body::Input(InputBody::Interrupted {
                spent: crate::budget::Units([("plan.steps".to_string(), 40)].into()), why: "stop".into(), reduce: None }),
            Body::Input(InputBody::Interrupted {
                spent: crate::budget::Units([("plan.steps".to_string(), 40)].into()), why: "stop".into(), reduce: Some(3) }),
            Body::Input(InputBody::Arrival { answers: 4, id: "m1".into(), value: Datum::Text("hello".into()), read: false, opens_turn: true }),
            Body::Input(InputBody::Arrival { answers: 5, id: "r1".into(), value: Datum::Null, read: true, opens_turn: false }),
            Body::Input(InputBody::Withdrawn { ids: vec!["m1".into(), "m2".into()] }),
            Body::Input(InputBody::Granted { handle: Handle(3),
                install: MachineHandler::Cog { cog_id: "b3:ab@4".into() }.install("cog:b3:ab@4") }),
            Body::Admit(AdmitBody {
                program: "p".into(), adapter: "script".into(), interpreter: Datum::Null, input: Datum::Null,
                installs: vec![MachineHandler::Ingress { channel: "mail".into() }.install("Mail"),
                    MachineHandler::Clock.install("Clock")],
                nonce: "n".into(), parent: None, closure: None, rests_on_input: true,
            }),
            Body::EffResult(ResultBody { answers: 6, outcome: AttemptResult::Refused(Refused::Revoked(Handle(1))),
                binding: None, recorded: None, by_probe: false, closure: ClosurePin("c1".into()) }),
            Body::EffResult(ResultBody { answers: 7, outcome: AttemptResult::Refused(Refused::Unshaped {
                op: "next".into(), fails: "the argument is not an integer".into() }), binding: None, recorded: None,
                by_probe: false, closure: ClosurePin("c1".into()) }),
            Body::EffResult(ResultBody { answers: 8, outcome: AttemptResult::Refused(Refused::OutsideArgumentScope {
                op: "read".into(), argument: "path".into(), value: Some("mail/inbox".into()) }), binding: None,
                recorded: None, by_probe: false, closure: ClosurePin("c1".into()) }),
            Body::EffResult(ResultBody { answers: 9, outcome: AttemptResult::Refused(Refused::OutsideArgumentScope {
                op: "read".into(), argument: "path".into(), value: None }), binding: None, recorded: None,
                by_probe: false, closure: ClosurePin("c1".into()) }),
            Body::EffResult(ResultBody { answers: 10, outcome: AttemptResult::Refused(Refused::PastCeiling {
                op: "next".into(), class: EffectCeiling::NonIdempotent, ceiling: EffectCeiling::ReadOnly }),
                binding: None, recorded: None, by_probe: false, closure: ClosurePin("c1".into()) }),
            Body::EffResult(ResultBody { answers: 1, outcome: AttemptResult::Returned(Datum::Bool(true)),
                binding: Some(Binding { artifact: "c".into(), interface: "i".into(), admission: "a".into() }),
                recorded: Some(Datum::Null), by_probe: true, closure: ClosurePin("c1".into()) }),
            Body::EffResult(ResultBody { answers: 2, outcome: AttemptResult::Failed(EdgeFailure::Unknown("lost".into())),
                binding: None, recorded: None, by_probe: false, closure: ClosurePin("c1".into()) }),
            Body::EffResult(ResultBody { answers: 3, outcome: AttemptResult::Refused(Refused::NotAnOperation {
                handle: Handle(2), op: "purge".into() }), binding: None, recorded: None, by_probe: false, closure: ClosurePin("c1".into()) }),
            Body::EffResult(ResultBody { answers: 4, outcome: AttemptResult::NotSent("never left".into()),
                binding: None, recorded: None, by_probe: true, closure: ClosurePin("c1".into()) }),
            Body::EffResult(ResultBody { answers: 5, outcome: AttemptResult::Unknown { detail: "cut".into(), ask_again: true },
                binding: None, recorded: None, by_probe: false, closure: ClosurePin("c1".into()) }),
            Body::Terminal(Ended::Value(Datum::Integer(3u64.into()))),
            Body::Terminal(Ended::Faulted("a call failed".into())),
            Body::Terminal(Ended::Exhausted("plan.steps".into())),
            Body::Terminal(Ended::Closed("closed".into())),
        ];
        for body in bodies {
            let row = Row { mclock: 17, body, sealed: None };
            let bytes = row.to_datum().to_cbor();
            let read = Row::from_datum(&Datum::from_cbor(&bytes).expect("canonical")).expect("a row");
            assert_eq!(read, row);
        }
    }

    #[test]
    fn a_handlers_declared_shapes_are_recorded_beside_an_install_and_outside_what_an_id_hashes() {
        let admitting = |installs: Vec<Install>| AdmitBody {
            program: "gls:counts".into(), adapter: "plan".into(), interpreter: Datum::Null,
            input: Datum::Integer(1u64.into()), installs, nonce: "n".into(), parent: None, closure: None,
            rests_on_input: false,
        };
        let int = || Datum::Map(BTreeMap::from([("kind".to_string(), Datum::Text("int".into()))]));
        let mut declaring = install();
        let next = declaring.shapes.get_mut(&OpName("next".into())).expect("a shape");
        next.declared = DeclaredShapes { arg: Some(int()), answer: Some(int()), derived_answer: Some(int()) };
        let derived = Derivation { artifact: "counter".into(), fingerprint: Fingerprint("b3:int".into()),
            against: vec![Verdict::Total, Verdict::Partial(vec!["$".into()])] };
        next.resolved = Some(Resolved { rules: 1, arg: Some(Verdict::Partial(vec!["$".into(), "$.by".into()])), answer: Some(Verdict::Total),
            derived: Some(derived) });
        declaring.shapes.insert(OpName("peek".into()), OpShape {
            declared: DeclaredShapes { arg: None, answer: Some(int()), derived_answer: None }, ..OpShape::default()
        });
        let (plain, declared) = (admitting(vec![install()]), admitting(vec![declaring.clone()]));
        assert_eq!(admit_identity(&declared), admit_identity(&plain), "a declared shape is in no identity field");
        let resting = AdmitBody { rests_on_input: true, ..plain.clone() };
        assert_eq!(admit_identity(&resting), admit_identity(&plain), "resting on its input is in no identity field");
        assert_eq!(spell_install(&declaring), spell_install(&install()));

        let Datum::Map(spelled) = (Row { mclock: 1, body: Body::Admit(plain), sealed: None }).to_datum() else { panic!("a row spells as a map") };
        assert!(!spelled.contains_key("declared"), "a row whose handlers declare nothing spells as it did");
        let granted = Body::Input(InputBody::Granted { handle: Handle(1), install: declaring });
        for body in [Body::Admit(declared), granted] {
            let row = Row { mclock: 17, body, sealed: None };
            let bytes = row.to_datum().to_cbor();
            let read = Row::from_datum(&Datum::from_cbor(&bytes).expect("canonical")).expect("a row");
            assert_eq!(read, row, "the declared shapes read back, an answer type's derivation and an operation that only declares among them");
        }
    }

    #[test]
    fn a_datum_missing_a_field_is_not_a_row() {
        let mut datum = Row { mclock: 1, body: Body::Terminal(Ended::Faulted("x".into())), sealed: None }.to_datum();
        if let Datum::Map(fields) = &mut datum {
            fields.remove("why");
        }
        assert_eq!(Row::from_datum(&datum), Err(NotARow("no field \"why\"".into())));
    }
}
```

<a name="chunk-rowd-module"></a><sub>[`src/row_datum.rs`](../../crates/x0k-runtime/src/row_datum.rs) · `#rowd-module` · assembles [rowd-doc](#chunk-rowd-doc) · [rowd-basics](#chunk-rowd-basics) · [rowd-declaration](#chunk-rowd-declaration) · [rowd-binding](#chunk-rowd-binding) · [rowd-install](#chunk-rowd-install) · [rowd-admit](#chunk-rowd-admit) · [rowd-outcome](#chunk-rowd-outcome) · [rowd-to](#chunk-rowd-to) · [rowd-from](#chunk-rowd-from) · [rowd-tests](#chunk-rowd-tests)</sub>

```rust {#rowd-module file="src/row_datum.rs"}
<<rowd-doc>>

<<rowd-basics>>

<<rowd-declaration>>

<<rowd-binding>>

<<rowd-install>>

<<rowd-admit>>

<<rowd-outcome>>

<<rowd-to>>

<<rowd-from>>

<<rowd-tests>>
```

The `evolve` body is a value the machine does not yet write, and the only
`input` it writes is a check: a cog whose journal holds anything else is
refused on opening, rather than folded as something it is not.
