# An edge library and a host, each as the other

```turtle folio:document
implementation:platform\/runtime-library a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "The edge ABI crate's two adapters between the edge ABI and the runtime contract. A linked edge library's entries are edges any host binds into its Bound table, crossing as the argument's JSON and the datum envelope; and any host with a grant is an edge library whose entries are operation ids, each call one dispatch under that grant, its refusal crossing the envelope under the refusal's rule name. A call's position crosses too, and with it cancel and probe: a linked library is stopped and probed through its own entries, and a host offered as a library answers both from its canceller and its probe. A library states the argument scopes its grant holds and where each bounded argument lies, and a host offered as a library states its grant's and its host's. A host built from a library, and a library built from a host and back, both pass the contract's conformance suite." ;
    x0k:concerns "shared-runtime", "host-interface", "edges", "dispatch", "edge-abi" ;
    x0k:cites implementation:platform\/runtime-contract,
        implementation:platform\/runtime,
        implementation:plan-vm\/edge-abi,
        implementation:plan-vm\/table-dispatch ;
    x0k:constrainedBy architecture:plan-vm-public-surface ;
    x0k:implements architecture:core-and-edges ;
    x0k:motivatedBy intent:2fce7dbc-43bd-4bfb-b032-4b537dcf6978 ;
    folio:tangleCrate "crates/x0k-edge-abi" ;
    folio:tangleRoot "src/library.rs" .
```

An edge reaches a host in one of two shapes. A native library speaks the
edge ABI (`x0k:implementation/plan-vm/edge-abi`): an entry name, request
bytes in, an envelope out. A host speaks the runtime contract
(`x0k:implementation/platform/runtime-contract`): it declares what it has
bound and `dispatch` checks a grant before performing anything. Today
each host that wants a library's entries wraps them its own way, and a
host whose operations another host wants to call has no way to offer
them except by being linked into it.

`x0k:architecture/core-and-edges` asks for one vocabulary and one
dispatcher. So the two shapes have to convert into each other, in both
directions, once. This chapter holds both conversions in the edge ABI's
own crate rather than in any one host, so a host that adopts them takes no
dependency on another host's crate. They sit beside the native loading
they wrap: the crate links `libloading`, which no browser has, and the
machine's runtime (`x0k:implementation/platform/runtime`) builds for the
browser, so the adapters cannot live there.

Bob ships `libmail.so`, an edge library with a `send` entry. Alice's host
binds it, and Carol's host, which has never heard of the edge ABI, calls
Alice's operations through it:

```text
alice:  Bound::new().bind_artifact(mailer/send, ..., LinkedLibrary::open(libmail)?.entry("send"))
carol:  DispatchLibrary::new(alice, grant).call("mailer/send", b"{\"to\": \"bob\"}")
        -> {"ok": true, "value": ..., "binding": {"artifact": "libmail.so", ...}}
carol:  .call("mailer/purge", b"{}")
        -> {"ok": false, "error": "refused: mailer/purge is not in the caller's grant", "refused": "not-granted"}
```

## The contract

- **A linked library's entry is an edge.** `LinkedLibrary::entry` answers
  a contract `Effect` from one entry. The argument crosses as its JSON
  text; the answer is read as the datum envelope, `{"ok": true, "value":
  ..., "recorded": {...}}` or `{"ok": false, "error": ...}`. A refusal in
  the envelope and a negative code are both the edge failing, in words
  that name the entry.
- **A host and a grant are an edge library.** `DispatchLibrary`'s entries
  are operation ids, `interface/op`. Each call is exactly one `dispatch`
  under the grant it was made with, so the host's own refusal order holds
  and nothing reaches an edge the grant does not admit.
- **What an answer carries crosses with it**: the value, what the edge
  recorded beside it, and the binding that gave it.
- **A refusal keeps its rule, and a failure how far it got.** The
  envelope carries an error as text; a refusal adds `"refused"`, the
  rule's stable name (`Refusal::rule`), and an edge's own failure adds
  `"failure"`, its kind (`EdgeFailure::kind`). `LinkedLibrary` reads the
  kind back, so a failure crosses a library both ways as itself.
- **A call's position crosses, and with it cancel and probe.** A request
  with a position reaches the library through `call_at`, so a library can
  name the call later: `LinkedLibrary::cancel` stops it and
  `LinkedLibrary::probe` asks whether it happened, each by the edge ABI's
  optional entries (`x0k:implementation/plan-vm/edge-abi`, "A call's
  position"). A host offered as a library answers both from its own
  `Canceller` and `probe`, so a host and its library form recover alike.
- **A library states what its grant bounds.** `LinkedLibrary::scopes`
  reads the argument scopes a library's grant holds every request to, and
  `LinkedLibrary::places` where each bounded argument lies in a request of
  an entry, each by the edge ABI's optional entries
  (`x0k:implementation/plan-vm/edge-abi`, "What a library's grant
  bounds"). A host offered as a library states its grant's scopes and its
  host's places, so the host that binds it can refuse a request outside
  them before the library is called. A library that states nothing bounds
  nothing there, and is held by its own refusal alone.
- **Neither adapter journals or recovers.** A request through a library
  names no recorded binding, and whatever journal the call belongs to is
  the calling host's; the adapters carry what recovery asks and decide
  nothing.

What this does not cover: the bytes codec (a Nat's bytes, which only a
PLAN host has a reading for), opening a library from a file (the host
that loads files does that), and asynchronous answers.

<a name="chunk-library-module-doc"></a><sub>[`src/library.rs`](../../crates/x0k-edge-abi/src/library.rs) · `#library-module-doc`</sub>

```rust {#library-module-doc}
//! An edge library and a host, each as the other
//! (`corpora/x0k/implementation/platform/runtime-library.md`).

use std::sync::{Arc, Mutex, PoisonError};

use serde_json::{json, Value as J};
use crate::{
    code_name, envelope_fields, Envelope, RoleLibrary, EDGE_PLACES_SYMBOL, EDGE_SCOPES_SYMBOL, LAST_RESERVED, NULL_OUT,
    NULL_REQUEST, UNSTATED,
};
use x0k_runtime_contract::{
    dispatch, ArgumentPlaces, ArgumentScopes, Canceller, EffectResult, Datum, Dispatched, Dispatcher, Edge, EdgeFailure,
    Failure, Grant, OperationId, Effect, ProbeEdge, Probed, Refusal, Unrepresentable,
};
```

## A library's entries as edges

A library is opened once, with whatever context the linking host hands
it, and then any number of its entries are bound. The entries share the
library, so it is held behind an `Arc` and each edge keeps its own handle.
An open that answers anything but zero is the library refusing to run
here, and the code is handed back for the linking host to name.

<a name="chunk-linked-library"></a><sub>[`src/library.rs`](../../crates/x0k-edge-abi/src/library.rs) · `#linked-library`</sub>

```rust {#linked-library}
/// An edge library linked into this process and opened, whose entries a
/// host binds as edges.
#[derive(Clone)]
pub struct LinkedLibrary<'l> {
    library: Arc<dyn RoleLibrary + 'l>,
}

impl<'l> LinkedLibrary<'l> {
    /// `library`, opened with `context`, or the code its open refused with.
    pub fn open(library: impl RoleLibrary + 'l, context: &[u8]) -> Result<LinkedLibrary<'l>, i32> {
        match library.open(context) {
            0 => Ok(LinkedLibrary { library: Arc::new(library) }),
            code => Err(code),
        }
    }
}
```

The edge itself is the datum codec with the contract's value in place of
a PLAN value table. Nothing is converted on the way that the contract
does not already convert: every value crosses in its JSON spelling, bytes
and references as the datum's tags, and every JSON answer is a datum. When `vm_host`
is the host, the datum it hands is its value table's JSON, so a library
written for the datum codec sees through this edge the bytes it saw
before.

An entry fails in four ways a caller can tell apart, and `ask` answers
which. The contract carries an edge's failure as how far it got, so the
edge `entry` binds reads each of the four that way at that boundary and
nowhere earlier. An argument the entry was never handed was not
performed. A negative code below the ABI's own is the entry's own
refusal; a null pointer is the host's mistake, caught before the entry
ran; any other code, and an answer that is not the envelope, come from
an entry that ran, so it began and cannot say how it ended. An envelope
that says `"ok": false` is a refusal unless it names how far it got
under `"failure"`, which is how a host offered as a library says it.

<a name="chunk-library-entry-failure"></a><sub>[`src/library.rs`](../../crates/x0k-edge-abi/src/library.rs) · `#library-entry-failure`</sub>

```rust {#library-entry-failure}
/// Why an edge library's entry gave no answer.
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum EntryFailure {
    /// The argument holds a value JSON cannot spell; the entry was not asked.
    Argument(Unrepresentable),
    /// The entry returned this negative code.
    Code { entry: String, code: i32 },
    /// The entry's answer is not the datum envelope.
    Envelope { entry: String, why: String },
    /// The envelope says the entry gave no answer, and how far it got.
    Refused { entry: String, failure: EdgeFailure },
}

impl std::fmt::Display for EntryFailure {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            EntryFailure::Argument(error) => write!(f, "{error}"),
            EntryFailure::Code { entry, code } => write!(f, "{entry} refused with code {code}, {}", code_name(*code)),
            EntryFailure::Envelope { entry, why } => write!(f, "{entry} answered outside the edge ABI: {why}"),
            EntryFailure::Refused { entry, failure } => write!(f, "{entry} {failure}"),
        }
    }
}

impl std::error::Error for EntryFailure {}

/// An entry's failure as how far it got.
impl From<EntryFailure> for EdgeFailure {
    fn from(failure: EntryFailure) -> EdgeFailure {
        let words = failure.to_string();
        match failure {
            EntryFailure::Argument(_) => EdgeFailure::NotPerformed(words),
            EntryFailure::Code { code: NULL_REQUEST | NULL_OUT, .. } => EdgeFailure::NotPerformed(words),
            EntryFailure::Code { code, .. } if code < LAST_RESERVED && code != i32::MIN => EdgeFailure::Refused(words),
            EntryFailure::Code { .. } | EntryFailure::Envelope { .. } => EdgeFailure::Unknown(words),
            EntryFailure::Refused { entry, failure } => {
                let reason = format!("{entry}: {}", failure.reason());
                EdgeFailure::of_kind(failure.kind(), reason).unwrap_or(EdgeFailure::Unknown(words))
            }
        }
    }
}
```

<a name="chunk-library-entry-edge"></a><sub>[`src/library.rs`](../../crates/x0k-edge-abi/src/library.rs) · `#library-entry-edge`</sub>

```rust {#library-entry-edge}
impl<'l> LinkedLibrary<'l> {
    /// `entry`'s answer to `request`: the argument crosses as JSON text,
    /// and the answer is the datum envelope's value and recorded fields.
    pub fn ask(&self, entry: &str, request: Effect<'_>) -> Result<EffectResult, EntryFailure> {
        let argument = request.argument.to_json().map_err(EntryFailure::Argument)?.to_string();
        let answer = match request.position {
            Some(position) => self.library.call_at(entry, position, argument.as_bytes()),
            None => self.library.call(entry, argument.as_bytes()),
        };
        let answer = answer.map_err(|code| EntryFailure::Code { entry: entry.to_string(), code })?;
        let outside = |why: String| EntryFailure::Envelope { entry: entry.to_string(), why };
        let (envelope, fields) = envelope_fields(&answer).map_err(outside)?;
        if let Envelope::Refused(error) = envelope {
            let named = fields.get("failure").and_then(J::as_str);
            let failure = match named {
                Some(kind) => EdgeFailure::of_kind(kind, error.clone()).unwrap_or(EdgeFailure::Unknown(error)),
                None => EdgeFailure::Refused(error),
            };
            return Err(EntryFailure::Refused { entry: entry.to_string(), failure });
        }
        let value = fields.get("value").ok_or_else(|| outside("the answer says \"ok\": true with no \"value\"".into()))?;
        let recorded = match fields.get("recorded") {
            Some(J::Object(recorded)) => {
                Some(recorded.iter().map(|(name, value)| (name.clone(), Datum::from_json(value))).collect())
            }
            _ => None,
        };
        Ok(EffectResult { value: Datum::from_json(value), recorded, typed: None })
    }

    /// The edge that answers from `entry`, for a host's `Bound` table.
    pub fn entry(&self, entry: &str) -> Edge<'l> {
        let (library, entry) = (self.clone(), entry.to_string());
        Box::new(move |request: Effect<'_>| library.ask(&entry, request).map_err(EdgeFailure::from))
    }
}
```

A call is stopped and probed by its position. A request with none cannot
be named, so a probe of it finds nothing to say.

<a name="chunk-library-recovery"></a><sub>[`src/library.rs`](../../crates/x0k-edge-abi/src/library.rs) · `#library-recovery`</sub>

```rust {#library-recovery}
impl<'l> LinkedLibrary<'l> {
    /// Stop what can still be stopped of the call of `entry` at
    /// `position`; the call then answers how far it got.
    pub fn cancel(&self, entry: &str, position: u64) {
        self.library.cancel(entry, position);
    }

    /// What `entry`'s probe finds of `request`, a call that began and has
    /// no recorded answer.
    pub fn probe(&self, entry: &str, request: Effect<'_>) -> Result<Probed, EntryFailure> {
        let Some(position) = request.position else { return Ok(Probed::Unknowable) };
        let argument = request.argument.to_json().map_err(EntryFailure::Argument)?.to_string();
        let answer = self
            .library
            .probe(entry, position, argument.as_bytes())
            .map_err(|code| EntryFailure::Code { entry: entry.to_string(), code })?;
        let outside = |why: String| EntryFailure::Envelope { entry: entry.to_string(), why };
        let (envelope, fields) = envelope_fields(&answer).map_err(outside)?;
        if let Envelope::Refused(error) = envelope {
            return Err(EntryFailure::Refused { entry: entry.to_string(), failure: EdgeFailure::Refused(error) });
        }
        probed_of(entry, &fields)
    }

    /// The probe that answers from `entry`, for a host's `Bound` table.
    pub fn probe_entry(&self, entry: &str) -> ProbeEdge<'l> {
        let (library, entry) = (self.clone(), entry.to_string());
        Box::new(move |request: Effect<'_>| library.probe(&entry, request).map_err(EdgeFailure::from))
    }
}

/// What `entry`'s probe envelope's fields say.
fn probed_of(entry: &str, fields: &serde_json::Map<String, J>) -> Result<Probed, EntryFailure> {
    let outside = |why: String| EntryFailure::Envelope { entry: entry.to_string(), why };
    let text = |name: &str| fields.get(name).and_then(J::as_str).unwrap_or_default().to_string();
    let result = || {
        let value = fields.get("value")
            .ok_or_else(|| outside("a probe that found an answer carries no \"value\"".into()))?;
        let recorded = match fields.get("recorded") {
            Some(J::Object(recorded)) => {
                Some(recorded.iter().map(|(name, value)| (name.clone(), Datum::from_json(value))).collect())
            }
            _ => None,
        };
        Ok::<_, EntryFailure>(EffectResult { value: Datum::from_json(value), recorded, typed: None })
    };
    match fields.get("probed").and_then(J::as_str) {
        Some("happened") => Ok(Probed::Happened(result()?)),
        Some("continued") => Ok(Probed::Continued {
            result: result()?,
            continuation: fields.get("continuation").map(Datum::from_json).unwrap_or(Datum::Null),
        }),
        Some("not-happened") => Ok(Probed::NotHappened(text("why"))),
        Some("ask-again") => Ok(Probed::AskAgain(text("why"))),
        Some("unknowable") => Ok(Probed::Unknowable),
        other => Err(outside(format!("a probe envelope whose \"probed\" is {other:?}"))),
    }
}

/// A probe's finding as its envelope.
fn probe_envelope(probed: Probed) -> Result<J, Unrepresentable> {
    let answered = |kind: &str, result: EffectResult| -> Result<J, Unrepresentable> {
        let mut envelope = json!({"ok": true, "probed": kind, "value": result.value.to_json()?});
        if let Some(recorded) = result.recorded {
            let fields = recorded
                .iter()
                .map(|(name, value)| Ok((name.clone(), value.to_json()?)))
                .collect::<Result<serde_json::Map<_, _>, Unrepresentable>>()?;
            envelope["recorded"] = J::Object(fields);
        }
        Ok(envelope)
    };
    Ok(match probed {
        Probed::Happened(result) => answered("happened", result)?,
        Probed::Continued { result, continuation } => {
            let mut envelope = answered("continued", result)?;
            envelope["continuation"] = continuation.to_json()?;
            envelope
        }
        Probed::NotHappened(why) => json!({"ok": true, "probed": "not-happened", "why": why}),
        Probed::AskAgain(why) => json!({"ok": true, "probed": "ask-again", "why": why}),
        Probed::Unknowable => json!({"ok": true, "probed": "unknowable"}),
    })
}
```

A library states its grant's argument scopes once and an entry's places
on request, each as the contract's own type in JSON. A library that
states nothing writes `{}`, which reads as no scopes and no places, so
the poorer form needs no case of its own. A statement that does not read
is the entry answering outside the edge ABI, under the statement entry's
name, and the caller decides what an unread statement costs.

<a name="chunk-library-statements"></a><sub>[`src/library.rs`](../../crates/x0k-edge-abi/src/library.rs) · `#library-statements`</sub>

```rust {#library-statements}
impl<'l> LinkedLibrary<'l> {
    /// The argument scopes the library's grant holds every request to, as
    /// it states them: none, when it states none.
    pub fn scopes(&self) -> Result<ArgumentScopes, EntryFailure> {
        let named = EDGE_SCOPES_SYMBOL.to_string();
        let stated = self.library.scopes().map_err(|code| EntryFailure::Code { entry: named.clone(), code })?;
        serde_json::from_slice(&stated)
            .map_err(|error| EntryFailure::Envelope { entry: named, why: format!("its scopes do not read: {error}") })
    }

    /// Where each argument the library bounds lies in a request of
    /// `entry`, as it states them: none, when it states none.
    pub fn places(&self, entry: &str) -> Result<ArgumentPlaces, EntryFailure> {
        let named = format!("{EDGE_PLACES_SYMBOL} {entry}");
        let stated = self.library.places(entry).map_err(|code| EntryFailure::Code { entry: named.clone(), code })?;
        serde_json::from_slice(&stated)
            .map_err(|error| EntryFailure::Envelope { entry: named, why: format!("its places do not read: {error}") })
    }
}
```

## A host as a library

The other direction is a host behind the edge ABI's one call. The entry
name is the operation id, so the library has exactly the entries the host
binds, under the names a grant already uses, and needs no table of its
own. The grant is fixed when the library is made: the caller of a library
has no grant to present, so whoever builds the library decides what it
may reach.

`handle` takes the host mutably and an edge library is called from any
thread, so the host sits behind a mutex and the library answers one call
at a time. A host whose edges block holds every other caller of the
library while it does; that is the synchronous contract's limit, not
this adapter's.

The library states what its grant bounds: the grant's argument scopes,
and for each entry that names an operation the places its host reads
that operation's bounded arguments from (`Dispatcher::argument_places`),
the one reading its own admission uses. An entry that is no operation id
has no places.

<a name="chunk-dispatch-library"></a><sub>[`src/library.rs`](../../crates/x0k-edge-abi/src/library.rs) · `#dispatch-library`</sub>

```rust {#dispatch-library}
/// A host and a grant as an edge library: each entry is an operation id,
/// and each call is one [`dispatch`] under the grant.
pub struct DispatchLibrary<D> {
    host: Mutex<D>,
    grant: Grant,
    /// What stops the host's requests, held apart from the host, which a
    /// call holds while it is handled.
    canceller: Option<Arc<dyn Canceller>>,
}

impl<D: Dispatcher + Send> DispatchLibrary<D> {
    /// `host`, reached only under `grant`.
    pub fn new(host: D, grant: Grant) -> DispatchLibrary<D> {
        let canceller = host.canceller();
        DispatchLibrary { host: Mutex::new(host), grant, canceller }
    }

    /// The host, given back.
    pub fn into_host(self) -> D {
        self.host.into_inner().unwrap_or_else(PoisonError::into_inner)
    }
}

impl<D: Dispatcher + Send> RoleLibrary for DispatchLibrary<D> {
    fn call(&self, entry: &str, request: &[u8]) -> Result<Vec<u8>, i32> {
        Ok(self.answer(entry, None, request).to_string().into_bytes())
    }

    fn call_at(&self, entry: &str, position: u64, request: &[u8]) -> Result<Vec<u8>, i32> {
        Ok(self.answer(entry, Some(position), request).to_string().into_bytes())
    }

    fn cancel(&self, entry: &str, position: u64) {
        if let (Some(canceller), Ok(operation)) = (&self.canceller, OperationId::parse(entry)) {
            canceller.cancel(&operation, position);
        }
    }

    fn probe(&self, entry: &str, position: u64, request: &[u8]) -> Result<Vec<u8>, i32> {
        Ok(self.probed(entry, position, request).to_string().into_bytes())
    }

    fn scopes(&self) -> Result<Vec<u8>, i32> {
        serde_json::to_vec(&self.grant.arguments).map_err(|_| UNSTATABLE)
    }

    fn places(&self, entry: &str) -> Result<Vec<u8>, i32> {
        let Ok(operation) = OperationId::parse(entry) else { return Ok(UNSTATED.to_vec()) };
        let places = self.host.lock().unwrap_or_else(PoisonError::into_inner).argument_places(&operation);
        serde_json::to_vec(&places).map_err(|_| UNSTATABLE)
    }
}

/// The code a host offered as a library states nothing with when its
/// grant or its places have no JSON text: the first of the edge's own
/// codes.
const UNSTATABLE: i32 = LAST_RESERVED - 1;
```

Every outcome is an envelope, never a negative code. The codes from -1
to -15 are the ABI's own, and a code says nothing a caller can read
beyond a number; an entry that is no operation id, a request that is not
JSON, and a dispatch the host refused all have a reason worth reading. An
empty request is `null`, the argument of an operation that takes none.

<a name="chunk-dispatch-library-answer"></a><sub>[`src/library.rs`](../../crates/x0k-edge-abi/src/library.rs) · `#dispatch-library-answer`</sub>

```rust {#dispatch-library-answer}
impl<D: Dispatcher + Send> DispatchLibrary<D> {
    /// The operation `entry` names and the argument `request` carries, or
    /// the envelope that says why not.
    fn read(entry: &str, request: &[u8]) -> Result<(OperationId, Datum), J> {
        let failed = |error: String| json!({"ok": false, "error": error});
        let operation = OperationId::parse(entry).map_err(|error| failed(error.to_string()))?;
        let argument = match request {
            [] => Datum::Null,
            bytes => match serde_json::from_slice::<J>(bytes) {
                Ok(json) => Datum::from_json(&json),
                Err(error) => return Err(failed(format!("the request is not one JSON text: {error}"))),
            },
        };
        Ok((operation, argument))
    }

    /// The envelope for one call: the dispatch's answer, or why there is
    /// none.
    fn answer(&self, entry: &str, position: Option<u64>, request: &[u8]) -> J {
        let failed = |error: String| json!({"ok": false, "error": error});
        let (operation, argument) = match Self::read(entry, request) {
            Ok(read) => read,
            Err(envelope) => return envelope,
        };
        let mut host = self.host.lock().unwrap_or_else(PoisonError::into_inner);
        let request = Effect { position, ..Effect::of(&operation, &argument) };
        match dispatch(&mut *host, &self.grant, request) {
            Ok(dispatched) => envelope_of(dispatched)
                .unwrap_or_else(|error| failed(format!("{operation} answered, and {error}"))),
            Err(Failure::Refused(refusal)) => json!({
                "ok": false,
                "error": format!("refused: {refusal}"),
                "refused": refusal.rule(),
            }),
            Err(Failure::Edge { operation, failure }) => json!({
                "ok": false,
                "error": format!("edge {operation} {failure}"),
                "failure": failure.kind(),
            }),
        }
    }

    /// The probe envelope for the call of `entry` at `position`: what the
    /// host's probe finds, under the binding it handles the operation
    /// with. An operation outside the grant is refused, as its call would
    /// be.
    fn probed(&self, entry: &str, position: u64, request: &[u8]) -> J {
        let (operation, argument) = match Self::read(entry, request) {
            Ok(read) => read,
            Err(envelope) => return envelope,
        };
        if !self.grant.names(&operation) {
            let refusal = Refusal::NotGranted(operation);
            return json!({"ok": false, "error": format!("refused: {refusal}"), "refused": refusal.rule()});
        }
        let mut host = self.host.lock().unwrap_or_else(PoisonError::into_inner);
        let binding = host.binding_of(&operation);
        let request = Effect { position: Some(position), ..Effect::of(&operation, &argument) };
        match host.probe(request, binding.as_ref()) {
            Ok(probed) => probe_envelope(probed)
                .unwrap_or_else(|error| json!({"ok": false, "error": format!("{operation} probed, and {error}")})),
            Err(failure) => json!({"ok": false, "error": failure.to_string()}),
        }
    }
}
```

The one outcome without a clean answer is an edge that performed and
answered a value JSON cannot carry, bytes or a reference. The effect has
happened, and the envelope can only say so in words: the caller hears a
failure for a request that took effect. A host with such an edge needs a
wire spelling for those leaves before it is offered as a library, and
the contract has none yet.

<a name="chunk-dispatch-library-envelope"></a><sub>[`src/library.rs`](../../crates/x0k-edge-abi/src/library.rs) · `#dispatch-library-envelope`</sub>

```rust {#dispatch-library-envelope}
/// The envelope of an answered dispatch: its value, what it recorded, and
/// the binding that gave it.
fn envelope_of(dispatched: Dispatched) -> Result<J, Unrepresentable> {
    let mut envelope = json!({"ok": true, "value": dispatched.answer.value.to_json()?});
    if let Some(recorded) = dispatched.answer.recorded {
        let fields = recorded
            .iter()
            .map(|(name, value)| Ok((name.clone(), value.to_json()?)))
            .collect::<Result<serde_json::Map<_, _>, Unrepresentable>>()?;
        envelope["recorded"] = J::Object(fields);
    }
    if let Some(binding) = dispatched.binding {
        envelope["binding"] = json!({
            "artifact": binding.artifact,
            "interface": binding.interface,
            "admission": binding.admission,
        });
    }
    Ok(envelope)
}
```

## The gate

Both adapters are held to the contract's own suite. A `Bound` host whose
edges are a library's entries must pass it; so must a `Bound` host whose
edges are the entries of a `DispatchLibrary` over another host, which is
the round trip a host offered as a library and bound by a second host
makes. The other tests pin what the suite cannot see: a refusal's rule
crossing the envelope, an entry that is no operation id, what was
recorded and the binding crossing, a library's own refusals reaching
the host as the edge failing, and a grant's scopes and places crossing
as themselves, or as nothing from a library that states none.

<a name="chunk-library-tests"></a><sub>[`src/library.rs`](../../crates/x0k-edge-abi/src/library.rs) · `#library-tests`</sub>

```rust {#library-tests}
#[cfg(test)]
mod tests {
    use super::*;
    use std::sync::atomic::{AtomicU64, Ordering};
    use x0k_runtime_contract::{conformance, Binding, Bound, Declaration, EffectCeiling, Place};

    /// An edge library whose entries answer their request as their value,
    /// counting the calls that answer.
    struct Echo<'c>(&'c AtomicU64);

    impl RoleLibrary for Echo<'_> {
        fn call(&self, entry: &str, request: &[u8]) -> Result<Vec<u8>, i32> {
            match entry {
                "silent" => Err(-16),
                "refuses" => Ok(br#"{"ok": false, "error": "no"}"#.to_vec()),
                _ => {
                    self.0.fetch_add(1, Ordering::SeqCst);
                    let value: J = serde_json::from_slice(request).map_err(|_| -17)?;
                    Ok(json!({"ok": true, "value": value, "recorded": {"entry": entry}}).to_string().into_bytes())
                }
            }
        }
    }

    /// A host that may cross threads: the suite's read and action, each
    /// answering its argument and counting.
    struct Counted(Arc<AtomicU64>);

    impl Dispatcher for Counted {
        fn declaration_of(&self, operation: &OperationId) -> Option<Declaration> {
            match operation {
                op if *op == conformance::read() => Some(Declaration::read()),
                op if *op == conformance::act() => Some(conformance::acts()),
                _ => None,
            }
        }

        fn binding_of(&self, operation: &OperationId) -> Option<Binding> {
            (*operation == conformance::act()).then(conformance::artifact)
        }

        fn handle(&mut self, request: Effect<'_>, _: Option<&Binding>) -> Result<EffectResult, Failure> {
            self.0.fetch_add(1, Ordering::SeqCst);
            Ok(EffectResult::of(request.argument.clone()))
        }
    }

    fn the_suites<'l>(library: &LinkedLibrary<'l>, read: &str, act: &str) -> Bound<'l> {
        Bound::new()
            .bind(conformance::read(), Declaration::read(), library.entry(read))
            .bind_artifact(conformance::act(), conformance::acts(), conformance::artifact(), library.entry(act))
    }

    fn reaching(ceiling: EffectCeiling) -> Grant {
        Grant::of(vec![conformance::read(), conformance::act()], ceiling)
    }

    #[test]
    fn a_host_over_an_edge_library_is_a_host_by_the_contracts_suite() {
        let calls = AtomicU64::new(0);
        let library = LinkedLibrary::open(Echo(&calls), b"").unwrap();
        let mut host = the_suites(&library, "read", "act");
        assert_eq!(conformance::check(&mut host, &|| calls.load(Ordering::SeqCst)), Vec::<&str>::new());
    }

    #[test]
    fn a_host_offered_as_a_library_and_bound_again_is_still_a_host() {
        let calls = Arc::new(AtomicU64::new(0));
        let offered = DispatchLibrary::new(Counted(Arc::clone(&calls)), reaching(EffectCeiling::NonIdempotent));
        let library = LinkedLibrary::open(offered, b"").unwrap();
        let mut host = the_suites(&library, "conformance/read", "conformance/act");
        assert_eq!(conformance::check(&mut host, &|| calls.load(Ordering::SeqCst)), Vec::<&str>::new());
    }

    #[test]
    fn a_refusal_crosses_the_envelope_under_its_rule() {
        let calls = Arc::new(AtomicU64::new(0));
        let library = DispatchLibrary::new(Counted(Arc::clone(&calls)), reaching(EffectCeiling::ReadOnly));
        let envelope = |entry: &str, request: &[u8]| -> J {
            serde_json::from_slice(&library.call(entry, request).unwrap()).unwrap()
        };
        assert_eq!(envelope("conformance/act", b"{}")["refused"], "past-ceiling");
        assert_eq!(envelope("conformance/absent", b"{}")["refused"], "not-granted");
        let unnamed = envelope("act", b"{}");
        assert_eq!(unnamed["ok"], false, "an entry that is no operation id answers why");
        assert!(unnamed.get("refused").is_none(), "and is no rule's refusal");
        assert_eq!(envelope("conformance/read", b"not json")["ok"], false);
        assert_eq!(calls.load(Ordering::SeqCst), 0, "nothing refused reached the host's edges");
        let read = envelope("conformance/read", b"");
        assert_eq!((&read["ok"], &read["value"]), (&J::Bool(true), &J::Null), "an empty request is null");
        assert!(read.get("binding").is_none(), "a read bound to no artifact names none");
    }

    #[test]
    fn what_was_recorded_and_the_binding_that_answered_cross() {
        let library = DispatchLibrary::new(Counted(Arc::default()), reaching(EffectCeiling::NonIdempotent));
        let answered = library.call("conformance/act", br#"{"n": 18446744073709551615}"#).unwrap();
        let answered: J = serde_json::from_slice(&answered).unwrap();
        assert_eq!(answered["value"]["n"], u64::MAX);
        assert_eq!(answered["binding"]["artifact"], "conformance:act");

        let calls = AtomicU64::new(0);
        let linked = LinkedLibrary::open(Echo(&calls), b"").unwrap();
        let (operation, argument) = (conformance::read(), Datum::from_json(&json!({"n": [1, "two", null]})));
        let mut read = linked.entry("read");
        let answer = read(Effect::of(&operation, &argument)).unwrap();
        assert_eq!(answer.value, argument);
        assert_eq!(answer.recorded.unwrap()["entry"], Datum::Text("read".into()));
    }

    /// A host that may cross threads whose every operation fails as the
    /// suite's failing operations do.
    struct Failing(Arc<AtomicU64>);

    impl Dispatcher for Failing {
        fn declaration_of(&self, operation: &OperationId) -> Option<Declaration> {
            conformance::failing().contains(operation).then(conformance::fails)
        }

        fn binding_of(&self, _: &OperationId) -> Option<Binding> {
            None
        }

        fn handle(&mut self, request: Effect<'_>, _: Option<&Binding>) -> Result<EffectResult, Failure> {
            self.0.fetch_add(1, Ordering::SeqCst);
            let kind = match request.operation.op() {
                "refuses" => "refused",
                "unperformed" => "not-performed",
                _ => "unknown",
            };
            let failure = EdgeFailure::of_kind(kind, "suite".into()).unwrap_or(EdgeFailure::Unknown(String::new()));
            Err(Failure::Edge { operation: request.operation.clone(), failure })
        }
    }

    #[test]
    fn a_failure_crosses_a_library_as_itself() {
        let calls = Arc::new(AtomicU64::new(0));
        let grant = Grant::of(conformance::failing().to_vec(), EffectCeiling::IdempotentWrite);
        let library = LinkedLibrary::open(DispatchLibrary::new(Failing(Arc::clone(&calls)), grant), b"").unwrap();
        let mut host = conformance::failing().into_iter().fold(Bound::new(), |host, operation| {
            let edge = library.entry(&operation.to_string());
            host.bind(operation, conformance::fails(), edge)
        });
        assert_eq!(conformance::check_failures(&mut host, &|| calls.load(Ordering::SeqCst)), Vec::<&str>::new());
    }

    #[test]
    fn a_librarys_own_refusals_are_the_edge_failing() {
        let calls = AtomicU64::new(0);
        let linked = LinkedLibrary::open(Echo(&calls), b"").unwrap();
        let (operation, argument) = (conformance::read(), Datum::Null);
        let mut silent = linked.entry("silent");
        let failed = silent(Effect::of(&operation, &argument)).unwrap_err();
        assert!(matches!(failed, EdgeFailure::Refused(_)), "the entry's own code is its refusal: {failed}");
        assert!(failed.reason().contains("code -16") && failed.reason().contains("the edge's own refusal"), "{failed}");
        let mut refuses = linked.entry("refuses");
        assert_eq!(refuses(Effect::of(&operation, &argument)).unwrap_err(), EdgeFailure::Refused("refuses: no".into()));
        let refused = linked.ask("refuses", Effect::of(&operation, &argument)).unwrap_err();
        assert_eq!(refused, EntryFailure::Refused { entry: "refuses".into(), failure: EdgeFailure::Refused("no".into()) });
        let mut read = linked.entry("read");
        let bytes = Datum::Bytes(vec![1]);
        let crossed = read(Effect::of(&operation, &bytes)).expect("bytes cross in their JSON spelling");
        assert_eq!(crossed.value.to_cbor(), bytes.to_cbor(), "and come back as the bytes they were");
        assert_eq!(calls.load(Ordering::SeqCst), 1);

        struct Closed;
        impl RoleLibrary for Closed {
            fn call(&self, _: &str, _: &[u8]) -> Result<Vec<u8>, i32> {
                Ok(Vec::new())
            }
            fn open(&self, _: &[u8]) -> i32 {
                -20
            }
        }
        assert_eq!(LinkedLibrary::open(Closed, b"ctx").err(), Some(-20));
    }

    /// The cancels a host's canceller was asked for.
    #[derive(Default)]
    struct Cancels(Mutex<Vec<(OperationId, u64)>>);

    impl Canceller for Cancels {
        fn cancel(&self, operation: &OperationId, position: u64) {
            self.0.lock().unwrap().push((operation.clone(), position));
        }
    }

    /// A host that remembers the positions it handled and probes by them.
    struct Remembers {
        handled: Vec<u64>,
        cancels: Arc<Cancels>,
    }

    impl Dispatcher for Remembers {
        fn declaration_of(&self, operation: &OperationId) -> Option<Declaration> {
            (*operation == conformance::read()).then(Declaration::read)
        }

        fn binding_of(&self, _: &OperationId) -> Option<Binding> {
            None
        }

        fn handle(&mut self, request: Effect<'_>, _: Option<&Binding>) -> Result<EffectResult, Failure> {
            self.handled.extend(request.position);
            Ok(EffectResult::of(request.argument.clone()))
        }

        fn probe(&mut self, request: Effect<'_>, _: Option<&Binding>) -> Result<Probed, Failure> {
            Ok(match request.position.filter(|position| self.handled.contains(position)) {
                Some(position) => Probed::Happened(EffectResult {
                    value: Datum::Text("sent".into()),
                    recorded: Some([("at".to_string(), Datum::Integer(position.into()))].into()), typed: None,
                }),
                None => Probed::NotHappened("never handled".into()),
            })
        }

        fn canceller(&self) -> Option<Arc<dyn Canceller>> {
            Some(self.cancels.clone())
        }
    }

    #[test]
    fn a_calls_position_crosses_and_with_it_cancel_and_probe() {
        let cancels = Arc::new(Cancels::default());
        let host = Remembers { handled: Vec::new(), cancels: Arc::clone(&cancels) };
        let linked = LinkedLibrary::open(DispatchLibrary::new(host, reaching(EffectCeiling::ReadOnly)), b"").unwrap();
        let (operation, argument) = (conformance::read(), Datum::Text("hi".into()));
        let at = |position: u64| Effect { position: Some(position), ..Effect::of(&operation, &argument) };
        let entry = operation.to_string();
        linked.ask(&entry, at(4)).unwrap();
        let happened = linked.probe(&entry, at(4)).unwrap();
        let expected = EffectResult {
            value: Datum::Text("sent".into()),
            recorded: Some([("at".to_string(), Datum::Integer(4u64.into()))].into()), typed: None,
        };
        assert_eq!(happened, Probed::Happened(expected), "the host handled the call at 4");
        assert!(matches!(linked.probe(&entry, at(5)).unwrap(), Probed::NotHappened(_)));
        assert_eq!(linked.probe(&entry, Effect::of(&operation, &argument)).unwrap(), Probed::Unknowable,
            "a call with no position cannot be named");
        linked.cancel(&entry, 9);
        assert_eq!(*cancels.0.lock().unwrap(), [(operation.clone(), 9)]);
        let calls = AtomicU64::new(0);
        let plain = LinkedLibrary::open(Echo(&calls), b"").unwrap();
        assert_eq!(plain.probe("read", at(4)).unwrap(), Probed::Unknowable, "a library with no probe cannot say");
    }

    /// A host whose action reads its bounded `stream` from `entry.stream`.
    struct Placed;

    impl Dispatcher for Placed {
        fn declaration_of(&self, operation: &OperationId) -> Option<Declaration> {
            (*operation == conformance::act()).then(conformance::acts)
        }

        fn binding_of(&self, _: &OperationId) -> Option<Binding> {
            None
        }

        fn handle(&mut self, request: Effect<'_>, _: Option<&Binding>) -> Result<EffectResult, Failure> {
            Ok(EffectResult::of(request.argument.clone()))
        }

        fn argument_places(&self, operation: &OperationId) -> ArgumentPlaces {
            match *operation == conformance::act() {
                true => ArgumentPlaces::default().with("stream", vec![Place::text(&["entry", "stream"])]),
                false => ArgumentPlaces::default(),
            }
        }
    }

    #[test]
    fn a_grants_scopes_and_its_hosts_places_cross_a_library() {
        let act = conformance::act();
        let grant = reaching(EffectCeiling::NonIdempotent)
            .with_argument_scopes(&act.command(), "stream", vec!["mail".into()]);
        let linked = LinkedLibrary::open(DispatchLibrary::new(Placed, grant.clone()), b"").unwrap();
        assert_eq!(linked.scopes(), Ok(grant.arguments.clone()), "the grant's scopes cross as themselves");
        assert_eq!(linked.places(&act.to_string()), Ok(Placed.argument_places(&act)), "and the host's places");
        assert_eq!(linked.places("act"), Ok(ArgumentPlaces::default()), "an entry that is no operation id has none");

        let calls = AtomicU64::new(0);
        let plain = LinkedLibrary::open(Echo(&calls), b"").unwrap();
        assert_eq!(plain.scopes(), Ok(ArgumentScopes::default()), "a library that states nothing bounds nothing");
        assert_eq!(plain.places("read"), Ok(ArgumentPlaces::default()));

        struct Garbled;
        impl RoleLibrary for Garbled {
            fn call(&self, _: &str, _: &[u8]) -> Result<Vec<u8>, i32> {
                Ok(Vec::new())
            }
            fn scopes(&self) -> Result<Vec<u8>, i32> {
                Ok(b"[\"drive-7\"]".to_vec())
            }
            fn places(&self, _: &str) -> Result<Vec<u8>, i32> {
                Err(-16)
            }
        }
        let garbled = LinkedLibrary::open(Garbled, b"").unwrap();
        let Err(EntryFailure::Envelope { entry, .. }) = garbled.scopes() else { panic!("an unread statement is named") };
        assert_eq!(entry, "x0k_edge_scopes");
        assert_eq!(garbled.places("read"), Err(EntryFailure::Code { entry: "x0k_edge_places read".into(), code: -16 }));
    }
}
```

<a name="chunk-library-module"></a><sub>[`src/library.rs`](../../crates/x0k-edge-abi/src/library.rs) · `#library-module` · assembles [library-module-doc](#chunk-library-module-doc) · [linked-library](#chunk-linked-library) · [library-entry-failure](#chunk-library-entry-failure) · [library-entry-edge](#chunk-library-entry-edge) · [library-recovery](#chunk-library-recovery) · [library-statements](#chunk-library-statements) · [dispatch-library](#chunk-dispatch-library) · [dispatch-library-answer](#chunk-dispatch-library-answer) · [dispatch-library-envelope](#chunk-dispatch-library-envelope) · [library-tests](#chunk-library-tests)</sub>

```rust {#library-module}
<<library-module-doc>>

<<linked-library>>

<<library-entry-failure>>

<<library-entry-edge>>

<<library-recovery>>

<<library-statements>>

<<dispatch-library>>

<<dispatch-library-answer>>

<<dispatch-library-envelope>>

<<library-tests>>
```

## What this does not do yet

- **No host adopts them yet.** `vm_host` binds a linked library through
  its own `Entry`, and Servitor's seat wraps its model operation in a
  library of its own. Each is replaced by binding through these adapters,
  one host at a time.
- **The daemon's service edges are not here.** A cell's `ServiceEdge`
  becomes a contract edge, and a host a `ServiceEdge`, in the daemon's
  own crate, which depends on this one and not the other way: a service
  edge and an edge library meet through the contract.
- **An answer is synchronous.** An operation that does not return at once
  needs the contract's pending answer before it crosses either adapter.
