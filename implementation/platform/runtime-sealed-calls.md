# Sealed calls: a cog journal that a destroyed key erases

```turtle folio:document
implementation:platform\/runtime-sealed-calls a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "A sealed call has every row from its arrival to its reply written with its content sealed under the call's key, so destroying that one key makes every copy of the call's content unreadable while the journal stays append-only and its digests verify. The machine marks which rows those are; the embedder seals each marked row with the keys its host binds, and a sealed arrival before the machine hears it, so a request the keys refuse is refused by name and never arrives. The machine's state, and every checkpoint, holds placeholders that name the call and never its content. A resume opens only the rows of the turn it replays; a destroyed key there ends that turn by name and the cog serves on. A withdrawn sealed call is never read again, and withdrawing one destroys its key once the withdrawal's row is durable, a destroy every later open drives again." ;
    x0k:concerns "shared-runtime", "journal", "withdrawal", "privacy", "deletion" ;
    x0k:cites implementation:platform\/runtime,
        implementation:platform\/runtime-rows,
        implementation:platform\/runtime-recovery,
        implementation:platform\/runtime-evolve,
        implementation:platform\/runtime-answers-withdrawn,
        implementation:edges\/erasable-keys ;
    x0k:implements architecture:crypto-shredding,
        architecture:execution-journal ;
    x0k:motivatedBy intent:b0b2b906-4afd-e16f-3805-ac1e9d180829 ;
    folio:tangleCrate "crates/x0k-runtime" ;
    folio:tangleRoot "src/sealed.rs" .
```

A cog's journal keeps what every call said and was answered
(`x0k:implementation/platform/runtime`). A withdrawal stops a call's answers
from being given again (`x0k:implementation/platform/runtime-answers-withdrawn`),
and the bytes stay in the journal, its mirror, its snapshots and its
backups. Crypto-shredding erases them without rewriting anything
(`architecture:crypto-shredding` §8): each withdrawable call's content is
sealed under its own key, and withdrawing the call destroys the key.

This chapter is the machine's half. The machine is the journal's one writer
and knows each call's turn, so it decides which rows are sealed and under
which call. It does no I/O, so its embedder seals and opens them, with keys
its host binds, and destroys a key when the machine says. The erasable key
edge that holds the keys is `x0k:implementation/edges/erasable-keys`.

## What holds

- **A sealed call's rows are sealed, and no other row is.** A call is
  sealed when its embedder hands it in sealed
  (`Machine::sealed_input_of_family`). From its arrival to its reply, every
  row the cog writes is sealed under that call: its arrival, every effect
  issued while it is under way with each later attempt, and every answer to
  such an effect, whenever the answer comes.
- **A row's content is sealed whole.** An arrival's request, an effect's
  argument, and an answer's outcome with what was recorded beside it, but
  the meters a cog's budget is charged from. The row keeps everything else
  clear: positions, the id, the operation, the handle, the outcome's kind
  and the meters.
- **The machine holds no content of a sealed call.** Its state holds a
  placeholder naming the call in each place a sealed call's content would
  stand, and every checkpoint holds what the state holds. An argument stays
  in memory until the program hears its effect, and the program hears each
  answer from memory. No checkpoint is taken while a sealed call is under
  way, while a sealed call's effect awaits its answer, while an answer to
  one waits unheard, or on a row the embedder has yet to seal.
- **A fault seals its words under the call.** A fault's words can hold what
  the call carried (an edge's failure, an evaluator's refusal of a value).
  So the `evolve` row that rolls a faulted sealed call back seals what it
  answers the caller under the call, and a terminal row written while a
  sealed call is under way seals its value or its fault the same way. The
  `evolve` row's `to`, where the program goes on, stays clear. An `evolve`
  row that ends a turn whose key is gone names only its call, and is clear.
- **A sealed turn reaches no other cog.** A spawn, a call to another cog,
  or a reply to any caller but the sealed call, issued while a sealed call
  is under way, is refused before any handler: what it carries would reach
  another cog's rows, or a caller, in the clear. A reply refused answered
  no one, so the sealed turn goes on past it; its reply to the sealed call
  ends it. A resume refuses a replayed reply by the seal it was issued
  under, not by where the fold stands, so a refusal whose row a crash lost
  is made again; neither a fold nor a checkpoint's restore counts a refused
  reply as a reply; and a cog reports no outcome, and answers no call,
  until it has opened and replayed every row it replays, so its refusals
  are made again first.
- **A request the keys refuse never arrives.** The embedder seals a sealed
  call's request when it accepts the call, before the machine hears it, and
  that first seal creates the call's key. A refusal there refuses that call
  by name and the cog serves on. An input given under an id a cog already
  heard or withdrew is never sealed again: the machine answers it from what
  it recorded, or refuses it. A seal refused for any later row writes
  nothing and stops the cog by name, and the shell performs nothing more
  that step asked of the cog; a resume replays from what was written.
- **A resume opens only what it replays and settles.** It counts a sealed
  row as one it would read again, so a cog that rests on its input starts
  again at the newest receive it rested at, past every turn that replied
  before it. A receive issued while a reply had no answer yet is not one it
  rested at, a reply whose answer a crash lost included, and is walked back
  over; so a program that replies without waiting and receives at once
  rests at no receive after its first reply. It opens the rows of the effects it
  replays from where it starts; where it finds no point to start again at,
  every row since its checkpoint and its last `evolve` row, since a replay
  reads nothing before either; and the first row of each sealed effect
  settling performs again. It opens a row of each effect it replays, one
  the program withdrew included, since the replay matches its argument; it
  never opens a withdrawn effect's first row for settling. A destroyed key
  ends
  that turn by name, and the cog serves on, at that resume and every later
  one. A missing key stops the cog by name; a row that does not open under
  its key and at its own position is refused by name.
- **A withdrawn sealed call is never read again.** It counts as withdrawn
  at its reply, wherever its withdrawal's row is. A cog that seals and finds
  no point to start again at stops by name rather than replay a call it
  cannot open.
- **Its key goes after its withdrawal's row.** Withdrawing a sealed call
  destroys its key once the row that withdrew it is durable, and every open
  of the cog, an ended one included, destroys again the keys of every sealed
  call it withdrew. A withdrawal whose destroy was refused says so by name,
  naming every cog whose destroy was refused; asked again, it writes no row
  and destroys those keys again.
- **An ended cog's calls are withdrawn by its family.** A call heard by a
  cog that has ended, as a carried cell's cog does when the cell is seated
  anew, is withdrawn by a running cog of the same family, in a
  `withdrawn_for` row naming the ended cog, the ids and those that were
  sealed. That cog refuses asks under the ids and destroys the sealed ones'
  keys, so the embedder's keys name a call by its cell, never by its cog.
  While that cog still opens, the withdrawal is refused as opening; with no
  other cog of the family, it is refused by name. A `withdrawn_for` row that
  names the cog itself, an id it heard itself, a sealed call outside its
  ids, or a cog the machine holds running is refused as forged. A reader
  that predates the row refuses its input kind by name.

## What is open

- **A re-drive costs the withdrawn calls times the effects.** Every open
  destroys again the key of every sealed call the cog ever withdrew, and
  finding whether a withdrawn id was a sealed call reads the cog's issued
  effects once per id.
- **Whether the cog a `withdrawn_for` row names is of the family is the
  caller's to hold.** A fold reads one journal, and the machine refuses a
  named cog only when it holds that cog running, only at an open from the
  rows, not at a restore from a checkpoint, and only when the named cog was
  opened first.
- **Settling refuses no reply by its seal, and no proof shows it need not.**
  Every resume replays a sealed reply whose answer row is missing before
  it settles anything: a point to start again must be a receive the program
  rested at, and a sealed reply not yet opened counts against resting, so
  no restart passes it; and no checkpoint holds one, since a sealed effect
  without its final answer blocks checkpoints.
- **A program that replies without waiting and receives at once rests at
  no receive after its first reply.** The reply's answer row follows the
  receive it issued next, so a crash that loses a sealed reply's answer row
  finds no point to start again at: the resume replays from the checkpoint
  and the last `evolve` row, opening every sealed row since, and stops by
  name once that replay would read a sealed call the cog withdrew, or a row
  whose key is missing here. Counting a reply answered after the receive,
  and not refused, as answered before it would let the resume start past
  those turns; `rested_at` does not, since a program can wait on that
  answer after the receive. Restore and rest-point work is child intent
  a25ee6bd.
- **A refused reply made without waiting leaves its sealed answer unheard,**
  so no checkpoint is taken for the rest of the cog's life (child intent
  a25ee6bd).
- **A gated write from a call cut off at its cog's end** is released once
  its row is durable whether or not the call was withdrawn since, so it can
  be performed after that call's withdrawal answered (child intent
  634d48c8).
- **A late answer to a withdrawn sealed call's effect, and a sealed journal
  read or load answer heard again,** are child intents of this one (S1, S6
  of its first review).

The key of a call can also go with no withdrawal row of its own, when a
host destroys the keys of every call that opened a withdrawn key (intent
`c3344b59`). A turn that replied is never opened again, so nothing reads
it; a turn still under way when its key goes ends by name.

<a name="chunk-sealed-imports"></a><sub>[`src/sealed.rs`](../../crates/x0k-runtime/src/sealed.rs) · `#sealed-imports`</sub>

```rust {#sealed-imports}
//! A sealed call's rows: which rows the machine marks for sealing, what it
//! holds in their place, and how a resume opens them
//! (`corpora/x0k/implementation/platform/runtime-sealed-calls.md`).
use std::collections::BTreeMap;

use x0k_runtime_contract::Datum;

use crate::ids::{CogId, CogSlot, Now, Position};
use crate::install::{HandlerRef, MachineHandler};
use crate::machine::{Cog, Command, Issued, Machine, OpenRefused, Status};
use crate::row::{AttemptResult, Body, EffBody, Ended, FinalKind, InputBody, ResultBody, Row, Sealed};
use crate::row_datum::{as_text, read_outcome, read_text, spell_outcome, Fields, NotARow};
```

## A sealed row

A row's content is the one datum it holds of what the program said or
heard. The keys seal its canonical bytes in chunks of at most
`SEALED_CHUNK_BYTES`, each labelled by the row's kind and its index, so a
page of entries larger than one batch item still seals. A chunk's
ciphertext adds 57 bytes, and the keys bound an item at 4 MiB of plaintext
or ciphertext, so a chunk leaves room for that.

An answer's row keeps its outcome's kind and its meters, `cost` and
`budget`, clear: a resume charges the cog from them without opening
anything. A meter that counts the payload, such as a model's tokens,
discloses its length, and so does the ciphertext itself. Everything else
recorded beside an answer goes into the sealed content, an edge's digest of
the answer among it: a digest of a withdrawn answer kept in clear would
confirm a guess for as long as the key it was taken under lives.

<a name="chunk-sealed-row"></a><sub>[`src/sealed.rs`](../../crates/x0k-runtime/src/sealed.rs) · `#sealed-row`</sub>

```rust {#sealed-row}
/// The most plaintext bytes one sealed chunk holds: the keys' bound on one
/// item, 4 MiB, less room for what a ciphertext adds to it
/// (`x0k:implementation/edges/erasable-keys`).
pub const SEALED_CHUNK_BYTES: usize = 4 * 1024 * 1024 - 64;

/// What an answer's row keeps clear beside its sealed content: the meters
/// a cog's budget is charged from.
const METERS: [&str; 2] = ["cost", "budget"];

impl FinalKind {
    /// The final kind `outcome` came to; `None` for one nobody hears.
    pub fn of(outcome: &AttemptResult) -> Option<FinalKind> {
        match outcome {
            AttemptResult::Returned(_) => Some(FinalKind::Returned),
            AttemptResult::Failed(_) => Some(FinalKind::Failed),
            AttemptResult::Refused(_) => Some(FinalKind::Refused),
            AttemptResult::Sealed { kind, .. } => Some(*kind),
            AttemptResult::NotSent(_) | AttemptResult::Unknown { .. } => None,
        }
    }

    pub fn as_str(self) -> &'static str {
        match self {
            FinalKind::Returned => "returned",
            FinalKind::Failed => "failed",
            FinalKind::Refused => "refused",
        }
    }

    pub fn named(name: &str) -> Option<FinalKind> {
        [FinalKind::Returned, FinalKind::Failed, FinalKind::Refused].into_iter().find(|kind| kind.as_str() == name)
    }
}

/// `recorded` split into the meters an answer's row keeps clear and the
/// rest, which it seals.
fn split_meters(recorded: &Option<Datum>) -> (Option<Datum>, Option<Datum>) {
    match recorded {
        Some(Datum::Map(beside)) => {
            let (meters, rest): (BTreeMap<String, Datum>, BTreeMap<String, Datum>) =
                beside.clone().into_iter().partition(|(name, _)| METERS.contains(&name.as_str()));
            ((!meters.is_empty()).then_some(Datum::Map(meters)), (!rest.is_empty()).then_some(Datum::Map(rest)))
        }
        other => (None, other.clone()),
    }
}

/// `content`'s canonical bytes in chunks, each labelled by `label` of its
/// index.
fn chunks_to_seal(content: &Datum, label: impl Fn(usize) -> String) -> Vec<(String, Vec<u8>)> {
    content.to_cbor().chunks(SEALED_CHUNK_BYTES).enumerate().map(|(n, chunk)| (label(n), chunk.to_vec())).collect()
}

/// The label chunk `n` of a row of `kind`, the row at `at` of `cog`, is
/// sealed under: its kind, its cog and its position, so a ciphertext opens
/// only in its own row. An arrival is sealed before its position is known,
/// and a call has one, so its label is its kind and index alone.
fn chunk_label(kind: &str, cog: &crate::ids::CogId, at: Position, n: usize) -> String {
    match kind {
        "input" => format!("input/{n}"),
        _ => format!("{kind}/{}/{at}/{n}", cog.as_str()),
    }
}

/// What the keys seal of a sealed call's arrival whose request is
/// `request`, before the machine hears it: the chunks `Row::to_seal`
/// gives of that arrival's row.
pub fn arrival_to_seal(request: &Datum) -> Vec<(String, Vec<u8>)> {
    chunks_to_seal(request, |n| format!("input/{n}"))
}

/// The input kind of a `withdrawn_for` row.
pub(crate) const WITHDRAWN_FOR: &str = "withdrawn_for";

/// The ids a row's `fields` hold under `name`.
pub(crate) fn read_ids(fields: &Fields, name: &str) -> Result<Vec<String>, NotARow> {
    match fields.get(name) {
        Some(Datum::List(ids)) => ids.iter().map(|id| match id {
            Datum::Text(id) => Ok(id.clone()),
            _ => Err(NotARow("a withdrawn id that is not text".into())),
        }).collect(),
        _ => Err(NotARow(format!("a withdrawal's {name} are not a list"))),
    }
}

/// The failure an `evolve` row answers a faulted call with, if it names one.
fn failed_value(evolved: &Datum) -> Option<&Datum> {
    match evolved {
        Datum::Map(fields) => match fields.get("failed") {
            Some(Datum::Map(failed)) => failed.get("value"),
            _ => None,
        },
        _ => None,
    }
}

/// `evolved` with the failure it answers replaced by `value`.
fn with_failed_value(evolved: &Datum, value: Datum) -> Datum {
    let mut evolved = evolved.clone();
    if let Datum::Map(fields) = &mut evolved {
        if let Some(Datum::Map(failed)) = fields.get_mut("failed") {
            failed.insert("value".into(), value);
        }
    }
    evolved
}

/// A sealed row's content, read back from its chunks as they opened.
pub fn content_of(chunks: &[Vec<u8>]) -> Result<Datum, NotARow> {
    Datum::from_cbor(&chunks.concat()).map_err(|_| NotARow("a sealed row's opened content is not canonical CBOR".into()))
}

impl Row {
    /// The content of this row a sealed call's key seals: an arrival's
    /// request, an effect's argument, or an answer's final outcome with what
    /// was recorded beside it but the meters. `None` for any other row.
    pub fn content(&self) -> Option<Datum> {
        match &self.body {
            Body::Input(InputBody::Arrival { value, .. }) => Some(value.clone()),
            Body::Eff(EffBody { handle: Some(_), arg, .. }) => Some(arg.clone()),
            Body::EffResult(result) if FinalKind::of(&result.outcome).is_some() => Some(Datum::Map(BTreeMap::from([
                ("result".to_string(), spell_outcome(&result.outcome)),
                ("recorded".to_string(), Datum::List(split_meters(&result.recorded).1.into_iter().collect())),
            ]))),
            Body::Evolve(evolved) => failed_value(evolved).cloned(),
            Body::Terminal(Ended::Faulted(why)) => Some(Datum::Text(why.clone())),
            Body::Terminal(Ended::Value(value)) => Some(value.clone()),
            _ => None,
        }
    }

    /// What the keys seal of this row, the row at `at` of `cog`: each chunk
    /// of its content, with its label. `None` for a row that holds no
    /// content.
    pub fn to_seal(&self, cog: &crate::ids::CogId, at: Position) -> Option<Vec<(String, Vec<u8>)>> {
        Some(chunks_to_seal(&self.content()?, |n| chunk_label(self.body.kind(), cog, at, n)))
    }

    /// This row as its journal holds it sealed under `call`: its content
    /// taken out, and the `chunks` the keys sealed it into held instead.
    pub fn sealed_as(&self, call: &str, chunks: Vec<Vec<u8>>) -> Row {
        let body = match &self.body {
            Body::Input(InputBody::Arrival { answers, id, read, opens_turn, .. }) =>
                Body::Input(InputBody::Arrival { answers: *answers, id: id.clone(), value: Datum::Null, read: *read,
                    opens_turn: *opens_turn }),
            Body::Eff(eff) => Body::Eff(EffBody { arg: Datum::Null, ..eff.clone() }),
            Body::EffResult(result) => Body::EffResult(ResultBody {
                outcome: FinalKind::of(&result.outcome)
                    .map_or_else(|| result.outcome.clone(), |kind| AttemptResult::Sealed { call: call.to_string(), kind }),
                recorded: split_meters(&result.recorded).0,
                ..result.clone()
            }),
            Body::Evolve(evolved) => Body::Evolve(with_failed_value(evolved, Datum::Null)),
            Body::Terminal(Ended::Faulted(_)) => Body::Terminal(Ended::Faulted(String::new())),
            Body::Terminal(Ended::Value(_)) => Body::Terminal(Ended::Value(Datum::Null)),
            other => other.clone(),
        };
        Row { mclock: self.mclock, body, sealed: Some(Sealed { call: call.to_string(), chunks }) }
    }

    /// What the keys open of this sealed row, the row at `at` of `cog`: its
    /// call, and each chunk with its label.
    pub fn to_open(&self, cog: &crate::ids::CogId, at: Position) -> Option<(&str, Vec<(String, &[u8])>)> {
        let sealed = self.sealed.as_ref().filter(|sealed| !sealed.chunks.is_empty())?;
        let items = sealed.chunks.iter().enumerate().map(|(n, chunk)| (chunk_label(self.body.kind(), cog, at, n), chunk.as_slice()));
        Some((sealed.call.as_str(), items.collect()))
    }

    /// This sealed row with its opened `content` put back, as it was
    /// written before it was sealed.
    pub fn opened_with(&self, content: &Datum) -> Result<Row, NotARow> {
        let body = match &self.body {
            Body::Input(InputBody::Arrival { answers, id, read, opens_turn, .. }) =>
                Body::Input(InputBody::Arrival { answers: *answers, id: id.clone(), value: content.clone(), read: *read,
                    opens_turn: *opens_turn }),
            Body::Eff(eff) => Body::Eff(EffBody { arg: content.clone(), ..eff.clone() }),
            Body::EffResult(result) => {
                let (outcome, rest) = opened_answer(content)?;
                let recorded = match (result.recorded.clone(), rest) {
                    (Some(Datum::Map(mut meters)), Some(Datum::Map(rest))) => {
                        meters.extend(rest);
                        Some(Datum::Map(meters))
                    }
                    (meters, None) => meters,
                    (_, rest) => rest,
                };
                Body::EffResult(ResultBody { outcome, recorded, ..result.clone() })
            }
            Body::Evolve(evolved) => Body::Evolve(with_failed_value(evolved, content.clone())),
            Body::Terminal(Ended::Faulted(_)) => match content {
                Datum::Text(why) => Body::Terminal(Ended::Faulted(why.clone())),
                _ => return Err(NotARow("a sealed fault that is not text".into())),
            },
            Body::Terminal(Ended::Value(_)) => Body::Terminal(Ended::Value(content.clone())),
            other => other.clone(),
        };
        Ok(Row { mclock: self.mclock, body, sealed: None })
    }
}

/// An answer's sealed content read back: its outcome, and what was recorded
/// beside it but the meters.
fn opened_answer(content: &Datum) -> Result<(AttemptResult, Option<Datum>), NotARow> {
    let Datum::Map(fields) = content else { return Err(NotARow("a sealed answer that is not a map".into())) };
    let outcome = read_outcome(fields.get("result").ok_or_else(|| NotARow("a sealed answer with no result".into()))?)?;
    match fields.get("recorded") {
        Some(Datum::List(held)) if held.len() <= 1 => Ok((outcome, held.first().cloned())),
        _ => Err(NotARow("a sealed answer whose recorded is not a list of none or one".into())),
    }
}
```

A sealed row is spelled as its clear form is, its content field taken out
and `sealed: {call, ct}` in its place
(`x0k:implementation/platform/runtime-rows`). A checkpoint spells an
effect of a sealed call with the call beside it, so a restore keeps sealing
its later attempts and answers.

<a name="chunk-sealed-spelling"></a><sub>[`src/sealed.rs`](../../crates/x0k-runtime/src/sealed.rs) · `#sealed-spelling`</sub>

```rust {#sealed-spelling}
/// Spell `sealed` into a row's `fields`, taking out the content field it
/// holds instead: an arrival's `value`, an effect's `arg`.
pub(crate) fn spell_sealed(fields: &mut Fields, body: &Body, sealed: &Sealed) {
    match body {
        Body::Input(InputBody::Arrival { .. }) => {
            fields.remove("value");
        }
        Body::Eff(_) => {
            fields.remove("arg");
        }
        _ => {}
    }
    let ct = Datum::List(sealed.chunks.iter().map(|chunk| Datum::Bytes(chunk.clone())).collect());
    fields.insert("sealed".into(), Datum::Map(BTreeMap::from([("call".to_string(), as_text(&sealed.call)), ("ct".to_string(), ct)])));
}

/// The sealed content a row's `fields` hold, if it is sealed.
pub(crate) fn read_sealed(fields: &Fields) -> Result<Option<Sealed>, NotARow> {
    let Some(sealed) = fields.get("sealed") else { return Ok(None) };
    let Datum::Map(sealed) = sealed else { return Err(NotARow("a row's sealed content is not a map".into())) };
    let chunks = match sealed.get("ct") {
        Some(Datum::List(chunks)) => chunks.iter().map(|chunk| match chunk {
            Datum::Bytes(chunk) => Ok(chunk.clone()),
            _ => Err(NotARow("a sealed chunk that is not bytes".into())),
        }).collect::<Result<Vec<_>, _>>()?,
        _ => return Err(NotARow("a row's sealed chunks are not a list".into())),
    };
    Ok(Some(Sealed { call: read_text(sealed, "call")?, chunks }))
}

/// `fields`, a checkpoint's spelling of `issued`, with the call that seals
/// it beside them when it is a sealed call's.
pub(crate) fn spelled_issued(issued: &Issued, mut fields: Datum) -> Datum {
    if let (Some(call), Datum::Map(fields)) = (&issued.sealed, &mut fields) {
        fields.insert("sealed".into(), as_text(call));
    }
    fields
}

/// The call that seals the effect a checkpoint's `entry` spells.
pub(crate) fn read_issued_sealed(entry: &Fields) -> Result<Option<String>, NotARow> {
    entry.get("sealed").map(|_| read_text(entry, "sealed")).transpose()
}

/// The argument a checkpoint holds of `issued`, first issued at `first`: of
/// a sealed call's effect, only whom a reply went to.
pub(crate) fn held_arg(cog: &Cog, first: Position, issued: &Issued) -> Datum {
    match (&issued.sealed, &issued.arg) {
        (None, arg) => arg.clone(),
        (Some(_), Datum::Map(reply)) if cog.serves(first) && issued.tag.op.0 == "reply" =>
            Datum::Map(reply.iter().filter(|(name, _)| *name == "to").map(|(name, to)| (name.clone(), to.clone())).collect()),
        (Some(_), _) => Datum::Null,
    }
}
```

## What the machine marks

Each row the machine writes is marked with the call to seal it under, when
it is a sealed call's: an effect issued while the call is under way, a
later attempt of an effect it issued, or a final answer to one. The
embedder seals a marked row before it writes it, and the machine holds the
row as written by no one, so no checkpoint stands on it. A sealed
arrival comes sealed already.

The call is under way from its arrival on one of the cog's receives to its
reply's `eff` row, or to an `evolve` row that ends its turn. A cog takes one
call at a time, so every row in between is that call's. A call that reaches
a receive while a sealed call is under way would break that, and so would
a sealed call reaching a cog whose receives may carry what a call left: the
machine stops the cog by name in either case, before it writes anything.

<a name="chunk-sealed-marks"></a><sub>[`src/sealed.rs`](../../crates/x0k-runtime/src/sealed.rs) · `#sealed-marks`</sub>

```rust {#sealed-marks}
/// How a row the machine appends is sealed.
pub(crate) enum Marked {
    /// As its kind and the sealed call under way say.
    ByRow,
    /// Its content already sealed, as a sealed arrival's request is.
    Sealed(Sealed),
    /// Under this call, as a faulted sealed call's failure is.
    Under(String),
}

impl Cog {
    /// `row` as it is written, and the call the embedder seals it under.
    pub(crate) fn as_written(&mut self, row: Row, marked: Marked) -> (Row, Option<String>) {
        let (row, seal, under) = match marked {
            Marked::Sealed(sealed) => {
                let call = sealed.call.clone();
                (row.sealed_as(&call, sealed.chunks), None, Some(call))
            }
            Marked::Under(call) => (row, Some(call.clone()), Some(call)),
            Marked::ByRow => match self.seal_of(&row.body) {
                Some(call) => (row, Some(call.clone()), Some(call)),
                None => (row, None, None),
            },
        };
        self.track_sealing(&row.body, under.as_deref());
        (row, seal)
    }

    /// The call a row with `body` is sealed under, if any.
    fn seal_of(&self, body: &Body) -> Option<String> {
        match body {
            Body::Eff(EffBody { handle: Some(_), attempt_of: None, .. }) => self.sealing.clone(),
            Body::Eff(EffBody { attempt_of: Some(first), .. }) => self.issued.get(first)?.sealed.clone(),
            Body::EffResult(result) if FinalKind::of(&result.outcome).is_some() =>
                self.issued.get(self.attempts.get(&result.answers)?)?.sealed.clone(),
            // A program's value or fault, written while a sealed call is under way.
            Body::Terminal(Ended::Faulted(_) | Ended::Value(_)) => self.sealing.clone(),
            _ => None,
        }
    }

    /// Follow the sealed call under way past a row with `body`, sealed
    /// under `under`: its arrival starts it, its reply or an `evolve` row
    /// ends it, and a reply refused, which answered no one, leaves it under
    /// way and counts no caller replied. A resume's fold follows it the
    /// same way: a sealed reply's row hides whom it went to, and every reply
    /// not refused while a sealed call is under way went to that call.
    pub(crate) fn track_sealing(&mut self, body: &Body, under: Option<&str>) {
        match body {
            Body::Input(InputBody::Arrival { answers, id, .. }) if under.is_some() => {
                if self.attempts.get(answers).is_some_and(|first| self.serves(*first)) {
                    self.sealing = Some(id.clone());
                }
            }
            Body::Eff(EffBody { handle: Some(handle), tag, attempt_of: None, .. })
                if tag.op.0 == "reply" && under.is_some() && under == self.sealing.as_deref() && self.serves_handle(*handle) => {
                self.sealing = None;
            }
            Body::Evolve(_) => self.sealing = None,
            Body::EffResult(result) if answered_refused(&result.outcome) => {
                let Some(&first) = self.attempts.get(&result.answers) else { return };
                let Some(issued) = self.issued.get(&first) else { return };
                if issued.tag.op.0 != "reply" || !self.serves(first) {
                    return;
                }
                let reopened = issued.sealed.clone().filter(|_| self.sealing.is_none());
                if let Some(call) = reopened {
                    self.sealing = Some(call);
                }
                self.replied.retain(|_, at| *at != first);
            }
            _ => {}
        }
    }

    fn serves_handle(&self, handle: crate::ids::Handle) -> bool {
        matches!(self.table.resolve(handle).map(|installed| &installed.install.handler),
            Some(HandlerRef::Machine(MachineHandler::Serve)))
    }

    /// What the cog holds of `written`, the answer to the effect first
    /// issued at `first`: a sealed call's final answer by its kind alone.
    pub(crate) fn held_sealed(&self, first: Position, written: AttemptResult) -> AttemptResult {
        match (&self.issued[&first].sealed, FinalKind::of(&written)) {
            (Some(call), Some(kind)) => AttemptResult::Sealed { call: call.clone(), kind },
            _ => written,
        }
    }

    /// Why the call `call` may not arrive on the receive first issued at
    /// `first`, `sealed` or not: another sealed call is under way, or a
    /// sealed call reached a cog that does not rest on its input.
    pub(crate) fn unsealable(&self, first: Position, call: &str, sealed: bool) -> Option<String> {
        if !self.serves(first) {
            return None;
        }
        if let Some(under) = &self.sealing {
            return Some(format!("the call {call} reached the cog while the sealed call {under} was under way"));
        }
        (sealed && !self.rests_on_input).then(|| format!("the sealed call {call} reached a cog that does not rest on its input"))
    }

    /// Whether a checkpoint would lose what a sealed call's effect needs:
    /// one not withdrawn has no final answer, so a restore would perform it
    /// again, and a checkpoint never holds its argument.
    pub(crate) fn sealed_unanswered(&self) -> bool {
        self.issued.values().any(|issued| issued.sealed.is_some() && !issued.withdrawn
            && !issued.attempts.iter().any(|attempt| attempt.outcome.as_ref().is_some_and(AttemptResult::is_final)))
    }

    /// Whether a checkpoint would hold a sealed call's content: an answer
    /// to one of its effects waits unheard in the outstanding set, where
    /// the program hears it from, and a restore could not open it.
    pub(crate) fn sealed_unheard(&self) -> bool {
        self.set.entries().iter().any(|(ticket, state)| matches!(state, crate::set::State::Arrived { .. })
            && self.tickets.get(ticket).and_then(|first| self.issued.get(first)).is_some_and(|issued| issued.sealed.is_some()))
    }

    /// The refusal of a spawn, a call to another cog, or a reply to any
    /// caller but the sealed call, through `handler`, as `op` with `arg`,
    /// issued while the sealed call `sealing` is under way.
    pub(crate) fn sealed_turn_refusal(&self, handler: &HandlerRef, op: &crate::ids::OpName, arg: &Datum,
        sealing: Option<&str>) -> Option<crate::row::Refused> {
        let sealing = sealing?;
        let reaches = match handler {
            HandlerRef::Machine(MachineHandler::Spawn) => true,
            HandlerRef::Machine(MachineHandler::Cog { .. }) => op.0 == "call",
            HandlerRef::Machine(MachineHandler::Serve) => op.0 == "reply"
                && crate::invocation::reply_of(arg).map(|(to, _)| to).as_deref() != Some(sealing),
            _ => false,
        };
        reaches.then(|| crate::row::Refused::SealedTurn { op: op.0.clone() })
    }

    /// Hear that the answers under `ids`, heard by an ended cog of the
    /// family, are withdrawn, and that `sealed` of them are sealed calls
    /// whose keys this cog destroys.
    pub(crate) fn withdrawn_for(&mut self, ids: &[String], sealed: &[String]) {
        self.withdrawn_answers.extend(ids.iter().cloned());
        self.sealed_for.extend(sealed.iter().cloned());
    }

    /// Whether the call `id` was sealed: its arrival on a receive is held
    /// as sealed under it.
    pub(crate) fn sealed_call(&self, id: &str) -> bool {
        self.issued.iter().any(|(first, issued)| issued.tag.op.0 == "next" && self.serves(*first)
            && issued.attempts.iter().any(|attempt| matches!(&attempt.outcome, Some(AttemptResult::Sealed { call, .. }) if call == id)))
    }
}

/// Whether `outcome` is a refusal, read from the clear or kept as a sealed
/// answer's kind.
pub(crate) fn answered_refused(outcome: &AttemptResult) -> bool {
    matches!(outcome, AttemptResult::Refused(_) | AttemptResult::Sealed { kind: FinalKind::Refused, .. })
}

/// The caller a receive's answer names: a request's `from`, or the call a
/// sealed request is sealed under.
pub(crate) fn caller_of(outcome: &AttemptResult) -> Option<String> {
    match outcome {
        AttemptResult::Returned(Datum::Map(request)) => match request.get("from") {
            Some(Datum::Text(from)) => Some(from.clone()),
            _ => None,
        },
        AttemptResult::Sealed { call, kind: FinalKind::Returned } => Some(call.clone()),
        _ => None,
    }
}
```

## Opening a resume's sealed rows

A resume counts a sealed row as one it would read again, beside the
answers it reads again by reference, so a cog that rests on its input starts
again at its latest receive or past every row
(`x0k:implementation/platform/runtime-recovery`, "Opening"). It then opens,
in one `Command::Open`, the sealed rows of the effects it replays from where
it starts, and the first row of each sealed effect left without a final
answer, which settling performs again with the argument opened. A withdrawn
call's reply cut off before its answer is performed again unopened, and
holds nothing. Replaying a withdrawn call is refused: its key may be gone.

What each row opens to takes its place. A request arrives at its receive,
an argument is held for the replay to match and settling to perform, and
an answer arrives at its effect; an answer by reference is read again by
the reference it opens to. A destroyed key ends the turn under way by name,
as an answer read again that is gone does
(`x0k:implementation/platform/runtime-answers-withdrawn`, "A turn whose
answer is gone"), and the cog stands at its receive again. A key this node
does not hold stops the cog by name, since the key can arrive; a row that
does not open under its key is refused by name.

<a name="chunk-sealed-open"></a><sub>[`src/sealed.rs`](../../crates/x0k-runtime/src/sealed.rs) · `#sealed-open`</sub>

```rust {#sealed-open}
/// Why a sealed row did not open.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum Unopened {
    /// Its call's key was destroyed. Final.
    Destroyed,
    /// This node holds no key of its call; the key may arrive.
    Missing,
    /// It does not open under its call's key and label.
    Forged,
    /// The keys performed nothing, in their words.
    Refused(String),
}

impl std::fmt::Display for Unopened {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Unopened::Destroyed => f.write_str("its call's key was destroyed"),
            Unopened::Missing => f.write_str("this node holds no key of its call"),
            Unopened::Forged => f.write_str("it does not open under its call's key"),
            Unopened::Refused(why) => write!(f, "the keys refused to open it: {why}"),
        }
    }
}

impl Cog {
    /// The effect a sealed row this opening read belongs to, by its first
    /// position: an arrival's is the receive it answers.
    pub(crate) fn effect_of_row(&self, at: Position) -> Option<Position> {
        match &self.sealed_rows.get(&at)?.body {
            Body::Eff(EffBody { attempt_of, .. }) => Some(attempt_of.unwrap_or(at)),
            Body::EffResult(ResultBody { answers, .. }) | Body::Input(InputBody::Arrival { answers, .. }) =>
                self.attempts.get(answers).copied(),
            _ => None,
        }
    }

    /// Ask to open the sealed rows a resume that replays from
    /// `replays_from` reads: those of every effect it replays, and the first
    /// row of each sealed effect settling performs again. Answers the
    /// withdrawn call the replay would read again, if there is one, and
    /// asks nothing then.
    pub(crate) fn open_sealed(&mut self, id: CogSlot, replays_from: Position, out: &mut Vec<Command>) -> Option<String> {
        let mut wanted = Vec::new();
        for (at, row) in &self.sealed_rows {
            let (Some(first), Some(sealed)) = (self.effect_of_row(*at), row.sealed.as_ref()) else { continue };
            let withdrawn = self.withdrawn_answers.contains(&sealed.call);
            if first >= replays_from {
                if withdrawn {
                    return Some(sealed.call.clone());
                }
                wanted.push(*at);
            } else if !withdrawn && self.unsettled.contains(&first) && !self.issued.get(&first).is_some_and(|issued| issued.withdrawn)
                && matches!(row.body, Body::Eff(EffBody { attempt_of: None, .. })) {
                wanted.push(*at);
            }
        }
        self.sealed_rows.retain(|at, _| wanted.contains(at));
        if !wanted.is_empty() {
            self.unopened = wanted.iter().copied().collect();
            let rows = self.sealed_rows.iter().map(|(at, row)| (*at, row.clone())).collect();
            out.push(Command::Open { cog: id, cog_id: self.cog_id.clone(), rows });
        }
        None
    }

    /// What the sealed rows asked to be opened opened to: each takes its
    /// place, and the instance is made once every row is opened and every
    /// answer by reference read again.
    pub(crate) fn rows_opened(&mut self, now: Now, id: CogSlot, opened: Vec<(Position, Result<Datum, Unopened>)>,
        out: &mut Vec<Command>) {
        for (at, content) in opened {
            if !self.unopened.remove(&at) {
                continue;
            }
            let first = self.effect_of_row(at);
            let Some((row, first)) = self.sealed_rows.remove(&at).zip(first) else { continue };
            let call = row.sealed.as_ref().map(|sealed| sealed.call.clone()).unwrap_or_default();
            match content {
                Ok(content) => {
                    if let Err(refused) = self.heard_opened(id, at, first, &row, content, out) {
                        return self.halt(id, Status::Refused(refused), out);
                    }
                }
                Err(Unopened::Destroyed) => {
                    self.unopened.clear();
                    self.sealed_rows.clear();
                    self.rereading.clear();
                    let turn = if matches!(row.body, Body::Input(_)) { at } else { first };
                    if !self.turn_abandoned(now, id, turn, &format!("the key of the call {call} was destroyed"), out) {
                        let why = format!("the row at {at} is sealed under the key of the call {call}, which was destroyed");
                        self.halt(id, Status::Stopped(why), out);
                    }
                    return;
                }
                Err(Unopened::Forged) => {
                    let why = format!("the row at {at} does not open under the key of the call {call}");
                    return self.halt(id, Status::Refused(OpenRefused::Forged(why)), out);
                }
                Err(unopened) => {
                    let why = format!("the row at {at}, sealed under the key of the call {call}, did not open: {unopened}");
                    return self.halt(id, Status::Stopped(why), out);
                }
            }
        }
        if self.unopened.is_empty() && self.rereading.is_empty() {
            if let Some(opening) = self.opening.take() {
                self.open_finished(now, id, opening, out);
            }
        }
    }

    /// Put what the sealed `row` at `at`, of the effect first issued at
    /// `first`, opened to in its place.
    fn heard_opened(&mut self, id: CogSlot, at: Position, first: Position, row: &Row, content: Datum, out: &mut Vec<Command>)
        -> Result<(), OpenRefused> {
        let forged = |why: &str| OpenRefused::Forged(format!("the sealed row at {at}: {why}"));
        let ticket = self.issued[&first].ticket;
        match &row.body {
            Body::Input(InputBody::Arrival { .. }) => {
                self.set.arrive(ticket, at, AttemptResult::Returned(content));
            }
            Body::Eff(EffBody { attempt_of: None, .. }) => {
                self.issued.get_mut(&first).expect("an opened effect is held").arg = content;
            }
            Body::EffResult(result) => {
                let opened = row.opened_with(&content).map_err(|NotARow(why)| forged(&why))?;
                let Body::EffResult(opened) = opened.body else { return Err(forged("it opened to no answer")) };
                match opened.outcome {
                    AttemptResult::Returned(answered) if self.by_reference_of(first) => {
                        let reread = crate::open::answered_by_reference(at, &answered)
                            .ok_or_else(|| forged("an answer by reference that names no reference and digest"))?;
                        self.rereading.insert(result.answers, reread);
                        out.push(self.perform(id, first, result.answers, false));
                    }
                    outcome if outcome.is_final() => {
                        self.set.arrive(ticket, at, outcome);
                    }
                    _ => {}
                }
            }
            _ => {}
        }
        Ok(())
    }
}
```

## Withdrawing a sealed call

Withdrawing answers writes the withdrawal's row, waits for it to be
durable, and then has the embedder destroy the key of each sealed call it
withdrew (`Command::Destroy`, after that row). So a crash between the two
leaves a withdrawn call whose key stands, never a destroyed key whose call
still answers. Every open of the cog destroys again the keys of every
sealed call it withdrew: a key the keys already destroyed costs nothing to
destroy again, so the machine keeps no record of which destroys finished.

<a name="chunk-sealed-destroy"></a><sub>[`src/sealed.rs`](../../crates/x0k-runtime/src/sealed.rs) · `#sealed-destroy`</sub>

```rust {#sealed-destroy}
impl Cog {
    /// Destroy again the key of every sealed call the cog withdrew, once
    /// its last row is durable.
    pub(crate) fn redrive_destroys(&self, out: &mut Vec<Command>) {
        let calls: Vec<String> = self.withdrawn_answers.iter().filter(|id| self.sealed_call(id) || self.sealed_for.contains(*id))
            .cloned().collect();
        if let (false, Some(after)) = (calls.is_empty(), self.head.checked_sub(1)) {
            out.push(Command::Destroy { cog_id: self.cog_id.clone(), after, calls });
        }
    }
}
```

A call heard by a cog that has ended is withdrawn by a running cog of the
same family, among the cogs the caller names: a `withdrawn_for` row in its
journal names the ended cog, the ids, and those of them the ended cog held
as sealed calls. The running cog adds the ids to its withdrawals, so an ask
under one is refused before anyone looks at who heard it, and holds the
sealed ones as its own to destroy, after the row is durable and at every
open, so the embedder's keys for the family must reach the ended cog's
calls: keys name a call by its cell, never by its cog (`CallKeys`, in
`x0k:implementation/platform/runtime-native`; on an x0k node a key id is
`cog/<cell>/<call key>`). A checkpoint holds those sealed ids under
`sealed_for`, only when there are some. A cog of the family that is still
opening writes no row yet, so the withdrawal is refused as opening, to be
asked again; with no running or opening cog among those named, it is
refused by name, as before.

A withdrawal asked again for an id a cog already withdrew writes no row:
it waits again on the cog's last row being durable, whatever the id was,
and destroys again, once that row is durable, the key of each such id that
was a sealed call the cog heard or withdrew for an ended cog, so the caller
is told what that wait and destroy achieved.

A `withdrawn_for` row folds only when it names another cog, holds no id
the folding cog heard itself, and lists as sealed only ids it withdraws;
and an open from the rows refuses a cog whose rows name a cog the machine
holds running. Any other is refused as forged, as a withdrawal of a
request the cog never heard is.

<a name="chunk-sealed-for"></a><sub>[`src/sealed.rs`](../../crates/x0k-runtime/src/sealed.rs) · `#sealed-for`</sub>

```rust {#sealed-for}
impl Machine {
    /// The running cog among `cogs`, other than `ended`, that withdraws
    /// the answers `ended` gave; `None` when none runs.
    pub(crate) fn withdrawing_for(&self, cogs: &[CogId], ended: CogSlot) -> Option<CogSlot> {
        cogs.iter().filter_map(|cog_id| self.slots.get(cog_id).copied())
            .find(|slot| *slot != ended && matches!(self.cogs[slot].status, Status::Running | Status::Waiting(_)))
    }

    /// Whether a cog among `cogs` is still opening: it withdraws nothing
    /// until it runs.
    pub(crate) fn opening_among(&self, cogs: &[CogId]) -> bool {
        cogs.iter().filter_map(|cog_id| self.slots.get(cog_id)).any(|slot| matches!(self.cogs[slot].status, Status::Opening))
    }

    /// Write, in each running cog, one `withdrawn_for` row for each ended
    /// cog whose answers under the ids it withdraws, and destroy the sealed
    /// ones' keys once that row is durable.
    pub(crate) fn withdraw_for_ended(&mut self, now: Now, for_ended: Vec<(CogSlot, CogSlot, String)>, out: &mut Vec<Command>) {
        let mut rows: BTreeMap<(CogSlot, CogSlot), Vec<String>> = BTreeMap::new();
        let mut again: BTreeMap<CogSlot, Vec<String>> = BTreeMap::new();
        for (running, ended, id) in for_ended {
            let ids = match self.cogs[&running].withdrawn_answers.contains(&id) {
                true => again.entry(running).or_default(),
                false => rows.entry((running, ended)).or_default(),
            };
            if !ids.contains(&id) {
                ids.push(id);
            }
        }
        for ((running, ended), ids) in rows.into_iter().filter(|(_, ids)| !ids.is_empty()) {
            let (ended_id, sealed) = {
                let ended = &self.cogs[&ended];
                (ended.cog_id.clone(), ids.iter().filter(|id| ended.sealed_call(id)).cloned().collect::<Vec<String>>())
            };
            let cog = self.cogs.get_mut(&running).expect("a running cog");
            let body = Body::Input(InputBody::WithdrawnFor { cog: ended_id, ids: ids.clone(), sealed: sealed.clone() });
            let position = cog.append(now, body, out);
            cog.withdrawn_for(&ids, &sealed);
            let cog_id = cog.cog_id.clone();
            tracing::info!(event_type = "runtime.answers.withdrawn_for", cog = %cog_id.as_str(), ids = ids.len(), position,
                "answers an ended cog gave were withdrawn by a running cog of its family");
            out.push(Command::WaitDurable { cog_id: cog_id.clone(), position });
            if !sealed.is_empty() {
                out.push(Command::Destroy { cog_id: cog_id.clone(), after: position, calls: sealed });
            }
            for id in ids.into_iter().filter(|id| self.inputs.remove(id).is_some()) {
                self.sealed_inputs.remove(&id);
                out.push(Command::Withdrawn { cog_id: cog_id.clone(), id });
            }
        }
        self.destroy_again(again, out);
    }

    /// Wait again on each cog of `again`'s last row, and destroy again,
    /// once it is durable, the keys of the sealed calls among the ids it
    /// already withdrew: one it heard, or one it withdrew for an ended cog
    /// of its family. No row is written.
    pub(crate) fn destroy_again(&self, again: BTreeMap<CogSlot, Vec<String>>, out: &mut Vec<Command>) {
        for (slot, ids) in again {
            let cog = &self.cogs[&slot];
            let Some(after) = cog.head.checked_sub(1) else { continue };
            out.push(Command::WaitDurable { cog_id: cog.cog_id.clone(), position: after });
            let calls: Vec<String> = ids.into_iter().filter(|id| cog.sealed_call(id) || cog.sealed_for.contains(id)).collect();
            if !calls.is_empty() {
                out.push(Command::Destroy { cog_id: cog.cog_id.clone(), after, calls });
            }
        }
    }

    /// Why `rows` do not open: a `withdrawn_for` row among them names a cog
    /// this machine holds running, whose answers no cog withdraws for it.
    pub(crate) fn withdrawn_for_a_running_cog(&self, rows: &[x0k_journal::Recorded<Row>]) -> Option<String> {
        rows.iter().find_map(|recorded| match &recorded.row.body {
            Body::Input(InputBody::WithdrawnFor { cog, .. }) => self.slots.get(cog).copied()
                .filter(|slot| matches!(self.cogs[slot].status, Status::Running | Status::Waiting(_)))
                .map(|_| format!("the row at {} withdraws for {cog}, a cog that runs", recorded.position)),
            _ => None,
        })
    }
}

/// `fold`, a checkpoint's state, with the sealed calls `cog` withdrew for
/// an ended cog of its family beside it, when there are any.
pub(crate) fn spelled_with_sealed_for(cog: &Cog, mut fold: Datum) -> Datum {
    if let (Datum::Map(fields), false) = (&mut fold, cog.sealed_for.is_empty()) {
        fields.insert("sealed_for".into(), Datum::List(cog.sealed_for.iter().map(|id| as_text(id)).collect()));
    }
    fold
}

/// The sealed calls a checkpoint's state says its cog withdrew for its
/// family: none when it names none.
pub(crate) fn read_sealed_for(fields: &Fields) -> Result<std::collections::BTreeSet<String>, NotARow> {
    match fields.get("sealed_for") {
        None => Ok(std::collections::BTreeSet::new()),
        Some(_) => Ok(read_ids(fields, "sealed_for")?.into_iter().collect()),
    }
}
```

## The simulator's keys

The simulator seals with keys of its own: each chunk becomes a token that
names where the keys keep its plaintext, so a row holds none of it, and a
destroy drops every plaintext of a call. Its keys name a call by its cell,
never by its cog, as every embedder's must: every cog the simulator runs is
of one cell unless the suite puts it in another, so a running cog's
destroy reaches the rows an ended cog of its cell wrote. A chunk opens only
under the cell, the call and the label it was sealed with, and the label
names the row's cog and position. A host's keys are an erasable
key edge (`x0k:implementation/edges/erasable-keys`), which the native
shell's suite runs.

<a name="chunk-sealed-sim-keys"></a><sub>[`src/sealed.rs`](../../crates/x0k-runtime/src/sealed.rs) · `#sealed-sim-keys`</sub>

```rust {#sealed-sim-keys}
/// Why the simulator's keys sealed nothing.
#[cfg(any(test, feature = "sim"))]
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum SimRefused {
    /// The keys are locked, as a locked keyring is.
    Locked,
    /// The call's key was destroyed.
    Destroyed,
    /// The row holds nothing to seal.
    Empty,
}

#[cfg(any(test, feature = "sim"))]
impl std::fmt::Display for SimRefused {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.write_str(match self {
            SimRefused::Locked => "the keys are locked",
            SimRefused::Destroyed => "its call's key was destroyed",
            SimRefused::Empty => "the row holds nothing to seal",
        })
    }
}

/// The simulator's keys for sealed calls: a call's key is named by its
/// cell and the call, never by the cog.
#[cfg(any(test, feature = "sim"))]
#[derive(Clone, Debug, Default)]
pub struct SimKeys {
    /// Each chunk's plaintext, by the token a sealed row holds in its
    /// place, with the cell, the call and the label it was sealed under.
    held: BTreeMap<Vec<u8>, (String, String, String, Vec<u8>)>,
    destroyed: std::collections::BTreeSet<(String, String)>,
    /// The cell of each cog put in one other than the simulator's own.
    cells: BTreeMap<crate::ids::CogId, String>,
    minted: u64,
    /// Refuse every seal and open, as a locked keyring does.
    pub locked: bool,
    /// Each destroy carried out, in order: the call, and whether the row it
    /// waited on was durable then.
    pub destroys: Vec<(String, bool)>,
}

#[cfg(any(test, feature = "sim"))]
impl SimKeys {
    /// Put `cog` in the cell `cell`: its calls' keys are that cell's.
    pub fn in_cell(&mut self, cog: &crate::ids::CogId, cell: &str) {
        self.cells.insert(cog.clone(), cell.to_string());
    }

    /// The cell whose keys `cog`'s calls are sealed under.
    fn cell_of(&self, cog: &crate::ids::CogId) -> String {
        self.cells.get(cog).cloned().unwrap_or_else(|| "cell".to_string())
    }

    /// Seal each `(label, plaintext)` item under `call` of `cog`'s cell:
    /// the tokens in order, `None` once the call's key was destroyed.
    pub fn seal(&mut self, cog: &crate::ids::CogId, call: &str, items: Vec<(String, Vec<u8>)>) -> Result<Vec<Vec<u8>>, SimRefused> {
        if self.locked {
            return Err(SimRefused::Locked);
        }
        let cell = self.cell_of(cog);
        if self.destroyed.contains(&(cell.clone(), call.to_string())) {
            return Err(SimRefused::Destroyed);
        }
        Ok(items.into_iter().map(|(label, plaintext)| {
            self.minted += 1;
            let token = blake3::hash(format!("{cell}/{call}/{label}/{}", self.minted).as_bytes()).as_bytes().to_vec();
            self.held.insert(token.clone(), (cell.clone(), call.to_string(), label, plaintext));
            token
        }).collect())
    }

    /// `row`, at `at`, sealed under `call`, as the journal holds it.
    pub fn seal_row(&mut self, cog: &crate::ids::CogId, call: &str, at: crate::ids::Position, row: &Row) -> Result<Row, SimRefused> {
        let items = row.to_seal(cog, at).ok_or(SimRefused::Empty)?;
        Ok(row.sealed_as(call, self.seal(cog, call, items)?))
    }

    /// What the sealed `row` of `cog`, at `at`, holds.
    pub fn open_row(&self, cog: &crate::ids::CogId, at: crate::ids::Position, row: &Row) -> Result<Datum, Unopened> {
        if self.locked {
            return Err(Unopened::Refused("the keys are locked".into()));
        }
        let (call, items) = row.to_open(cog, at).ok_or(Unopened::Forged)?;
        let cell = self.cell_of(cog);
        if self.destroyed.contains(&(cell.clone(), call.to_string())) {
            return Err(Unopened::Destroyed);
        }
        let mut plain = Vec::new();
        for (label, token) in items {
            match self.held.get(token) {
                Some((held_cell, held_call, held_label, plaintext)) if *held_cell == cell && held_call == call && *held_label == label =>
                    plain.push(plaintext.clone()),
                Some(_) => return Err(Unopened::Forged),
                None => return Err(Unopened::Missing),
            }
        }
        content_of(&plain).map_err(|_| Unopened::Forged)
    }

    /// Destroy the keys of `calls` of `cog`'s cell: every plaintext sealed
    /// under them goes, whichever cog of the cell sealed it. `durable` says
    /// whether the row the destroy waited on was.
    pub fn destroy(&mut self, cog: &crate::ids::CogId, calls: &[String], durable: bool) {
        let cell = self.cell_of(cog);
        for call in calls {
            self.destroyed.insert((cell.clone(), call.clone()));
            self.held.retain(|_, (held_cell, held_call, ..)| !(*held_cell == cell && held_call == call));
            self.destroys.push((call.clone(), durable));
        }
    }
}
```

## The proofs

A script cog serves forever, resting on its input as a carried cell does.
Each call it takes it says to an echo, which answers what it was told, and
it replies with that answer: so a call's request, an effect's argument, an
answer and a reply all hold what the caller sent. A canary sent in a sealed
call is looked for in every byte the journal holds and in every checkpoint
the machine keeps. A checkpoint's instance is the adapter's: the script's
holds every answer it heard, where a carried cell's holds its program alone
at its receive, so the native shell's suite looks in a carried cell's
instance and this suite in the machine's state.

A request whose arg begins `issue:` is said without waiting for the echo,
so a turn can reply with its effect unanswered; any other is said and
waited on. An echo fails a request whose arg begins `fail:`, naming it, and
can hold its answers until the suite lets it go.

<a name="chunk-sealed-tests"></a><sub>[`src/sealed.rs`](../../crates/x0k-runtime/src/sealed.rs) · `#sealed-tests`</sub>

```rust {#sealed-tests}
#[cfg(test)]
mod tests {
    use std::collections::BTreeMap;
    use std::sync::{Arc, Mutex};

    use x0k_journal::{ByteRow, Recorded};
    use x0k_runtime_contract::{Binding, Datum, Declaration, EdgeFailure, Probed};

    use crate::budget::Budget;
    use crate::ids::{CogId, EffectName, InterfacePin, OpName, Position, Tag};
    use crate::install::{HandlerRef, Install, MachineHandler};
    use crate::machine::{CogSpec, InputClass, OpenRefused, Status};
    use crate::row::{AttemptResult, Body, InputBody, ResultBody, Row, Sealed};
    use crate::sim::{Crash, Given, Handler, Script, ScriptFn, ScriptStep, Sim, Store, World};

    use super::{content_of, SimKeys, SEALED_CHUNK_BYTES, WITHDRAWN_FOR};

    const CANARY: &str = "canary-7f3a9c41e2d8b605";

    #[derive(Default)]
    struct Echoing {
        holds: bool,
        held: Vec<Given>,
        performs: BTreeMap<EffectName, u32>,
    }

    /// An echo the suite can make hold its answers, shared across crashes.
    #[derive(Clone, Default)]
    struct Echo(Arc<Mutex<Echoing>>);

    impl Echo {
        fn holding(&self, holds: bool) {
            let mut echoing = self.0.lock().expect("the echo's lock");
            echoing.holds = holds;
        }

        fn forget(&self) {
            self.0.lock().expect("the echo's lock").held.clear();
        }
    }

    impl Handler for Echo {
        fn perform(&mut self, effect: &EffectName, _: &Tag, arg: &Datum) -> AttemptResult {
            *self.0.lock().expect("the echo's lock").performs.entry(effect.clone()).or_default() += 1;
            AttemptResult::Returned(Datum::Map(BTreeMap::from([("echo".to_string(), arg.clone())])))
        }

        fn give(&mut self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> Vec<Given> {
            let outcome = match arg {
                Datum::Text(said) if said.starts_with("fail:") => AttemptResult::Failed(EdgeFailure::Refused(said.clone())),
                _ => self.perform(effect, tag, arg),
            };
            let given = Given { effect: effect.clone(), attempt, outcome, recorded: None, binding: None, declined: false };
            let mut echoing = self.0.lock().expect("the echo's lock");
            if echoing.holds {
                // What the world gives back when it idles names its binding.
                echoing.held.push(Given { binding: Some(echo_binding()), ..given });
                return Vec::new();
            }
            vec![given]
        }

        fn idle(&mut self) -> Vec<Given> {
            let mut echoing = self.0.lock().expect("the echo's lock");
            if echoing.holds { Vec::new() } else { std::mem::take(&mut echoing.held) }
        }

        fn probe(&mut self, _: &EffectName) -> Probed {
            Probed::Unknowable
        }

        fn performs(&self) -> BTreeMap<EffectName, u32> {
            self.0.lock().expect("the echo's lock").performs.clone()
        }
    }

    fn echo_binding() -> Binding {
        Binding { artifact: "echo".into(), interface: "pin:echo".into(), admission: "sim".into() }
    }

    fn echo_install() -> Install {
        Install {
            interface: InterfacePin("pin:echo".into()),
            name: "Echo".into(),
            ops: [(OpName("say".into()), Declaration::read())].into_iter().collect(),
            handler: HandlerRef::Edge(echo_binding()),
            scopes: Default::default(),
            shapes: Default::default(),
        }
    }

    fn field(request: &Datum, name: &str) -> Datum {
        match request {
            Datum::Map(fields) => fields.get(name).cloned().unwrap_or(Datum::Null),
            _ => Datum::Null,
        }
    }

    /// The second item of what a wait heard, `[ticket, value]`.
    fn second(heard: &Datum) -> Datum {
        match heard {
            Datum::List(items) => items.get(1).cloned().unwrap_or(Datum::Null),
            _ => Datum::Null,
        }
    }

    /// Serve forever: say each call to the echo, wait for its answer unless
    /// the call says `issue:`, and reply with what was heard.
    fn keeps(heard: &[Datum]) -> ScriptStep {
        let last = heard.len().saturating_sub(1);
        match heard.len() % 4 {
            1 => ScriptStep::Issue { interface: "Echo", op: "say", arg: field(&heard[last], "arg") },
            2 => match (&field(&heard[last - 1], "arg"), &heard[last]) {
                (Datum::Text(said), _) if said.starts_with("issue:") => ScriptStep::Work,
                (_, Datum::Integer(ticket)) => ScriptStep::Wait(vec![ticket.to_u64().and_then(|n| u32::try_from(n).ok()).unwrap_or(0)]),
                _ => ScriptStep::Work,
            },
            3 => ScriptStep::Call { interface: "Serve", op: "reply", arg: Datum::Map(BTreeMap::from([
                ("to".into(), field(&heard[last - 2], "from")), ("value".into(), second(&heard[last])),
            ])) },
            _ => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        }
    }

    /// Serve forever, calling the echo with each call and replying with its
    /// answer, the receive carrying `state`: a failed answer faults the call.
    fn calling(heard: &[Datum], state: Datum) -> ScriptStep {
        let last = heard.len().saturating_sub(1);
        match heard.len() % 3 {
            1 => ScriptStep::Call { interface: "Echo", op: "say", arg: field(&heard[last], "arg") },
            2 => ScriptStep::Call { interface: "Serve", op: "reply", arg: Datum::Map(BTreeMap::from([
                ("to".into(), field(&heard[last - 1], "from")), ("value".into(), heard[last].clone()),
            ])) },
            _ => ScriptStep::Call { interface: "Serve", op: "next", arg: state },
        }
    }

    fn calls(heard: &[Datum]) -> ScriptStep {
        calling(heard, Datum::Null)
    }

    fn calls_holding(heard: &[Datum]) -> ScriptStep {
        calling(heard, text("state"))
    }

    /// Serve as `calls-holding` does, the receive carrying a state. A script
    /// started from an `evolve` row hears that state first, so this one
    /// takes it as the state it stands at and receives at once.
    fn holding_state(heard: &[Datum]) -> ScriptStep {
        match heard.split_first() {
            Some((first, rest)) if *first == text("state") => calling(rest, text("state")),
            _ => calling(heard, text("state")),
        }
    }

    /// Serve forever, spawning a child on each call's argument.
    fn spawns(heard: &[Datum]) -> ScriptStep {
        let last = heard.len().saturating_sub(1);
        match heard.len() % 3 {
            1 => ScriptStep::Call { interface: "Children", op: "spawn", arg: Datum::Map(BTreeMap::from([
                ("program".to_string(), text("keeps")), ("handles".to_string(), Datum::List(Vec::new())),
                ("parent".to_string(), Datum::Bool(false)), ("detach".to_string(), Datum::Bool(true)),
                ("input".to_string(), field(&heard[last], "arg")),
            ])) },
            2 => ScriptStep::Call { interface: "Serve", op: "reply", arg: Datum::Map(BTreeMap::from([
                ("to".into(), field(&heard[last - 1], "from")), ("value".into(), Datum::Null),
            ])) },
            _ => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        }
    }

    /// Serve a peer's call and then a sealed one: reply to the peer with the
    /// sealed call's argument without waiting, say that argument to the
    /// echo, and reply to the sealed call with what the echo answered.
    fn relays(heard: &[Datum]) -> ScriptStep {
        match heard.len() {
            2 => ScriptStep::Issue { interface: "Serve", op: "reply", arg: Datum::Map(BTreeMap::from([
                ("to".into(), field(&heard[0], "from")), ("value".into(), field(&heard[1], "arg")),
            ])) },
            3 => ScriptStep::Call { interface: "Echo", op: "say", arg: field(&heard[1], "arg") },
            4 => ScriptStep::Call { interface: "Serve", op: "reply", arg: Datum::Map(BTreeMap::from([
                ("to".into(), field(&heard[1], "from")), ("value".into(), heard[3].clone()),
            ])) },
            _ => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        }
    }

    /// Call the server once, and end with its answer.
    fn asks(heard: &[Datum]) -> ScriptStep {
        match heard {
            [] => ScriptStep::Call { interface: "Server", op: "call", arg: text("ping") },
            [answer, ..] => ScriptStep::Finish(answer.clone()),
        }
    }

    /// The ticket a step heard.
    fn ticket_of(heard: &Datum) -> u32 {
        match heard {
            Datum::Integer(ticket) => ticket.to_u64().and_then(|n| u32::try_from(n).ok()).unwrap_or(0),
            _ => 0,
        }
    }

    /// The reply to the call `request` came under, of `value`.
    fn reply_to(request: &Datum, value: Datum) -> Datum {
        Datum::Map(BTreeMap::from([("to".into(), field(request, "from")), ("value".into(), value)]))
    }

    /// Take a call, set a wake without waiting, say the call to the echo,
    /// withdraw the wake, wait on a later wake, and take the next call: the
    /// simulator fires a wake by moving its clock, so the program then waits
    /// on input it never gets.
    fn races(heard: &[Datum]) -> ScriptStep {
        match heard.len() {
            1 => ScriptStep::Issue { interface: "Wake", op: "at", arg: Datum::Integer((1u64 << 40).into()) },
            2 => ScriptStep::Call { interface: "Echo", op: "say", arg: field(&heard[0], "arg") },
            3 => ScriptStep::Withdraw(ticket_of(&heard[1])),
            4 => ScriptStep::Call { interface: "Wake", op: "at", arg: Datum::Integer((1u64 << 41).into()) },
            _ => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        }
    }

    /// [`relays`], waiting on its reply to the peer, so its refusal is heard.
    fn relays_waiting(heard: &[Datum]) -> ScriptStep {
        match heard.len() {
            2 => ScriptStep::Issue { interface: "Serve", op: "reply", arg: reply_to(&heard[0], field(&heard[1], "arg")) },
            3 => ScriptStep::Wait(vec![ticket_of(&heard[2])]),
            4 => ScriptStep::Call { interface: "Echo", op: "say", arg: field(&heard[1], "arg") },
            5 => ScriptStep::Call { interface: "Serve", op: "reply", arg: reply_to(&heard[1], heard[4].clone()) },
            _ => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        }
    }

    /// Serve forever: say each call to the echo, reply with its answer
    /// without waiting, and take the next call. For a call that asks to
    /// pause it says a word to the echo between its reply and its next
    /// receive, so that reply is answered before the receive, and the
    /// program rests there.
    fn hands_on(heard: &[Datum]) -> ScriptStep {
        let mut turn = 0;
        while let Some(request) = heard.get(turn) {
            let pauses = field(request, "arg") == text("pause");
            match heard.len() - turn {
                1 => return ScriptStep::Call { interface: "Echo", op: "say", arg: field(request, "arg") },
                2 => return ScriptStep::Issue { interface: "Serve", op: "reply", arg: reply_to(request, heard[turn + 1].clone()) },
                3 if pauses => return ScriptStep::Call { interface: "Echo", op: "say", arg: text("between") },
                _ => turn += if pauses { 4 } else { 3 },
            }
        }
        ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null }
    }

    /// Add one to the counter without waiting, and end.
    fn finishes(heard: &[Datum]) -> ScriptStep {
        match heard {
            [] => ScriptStep::Issue { interface: "Counter", op: "next", arg: Datum::Integer(1u64.into()) },
            _ => ScriptStep::Finish(Datum::Null),
        }
    }

    fn spec() -> CogSpec {
        spec_of("keeps")
    }

    /// The server running `program` and a peer that has called it once,
    /// before the sealed call `c1` is given to the server.
    fn server_and_peer(echo: &Echo, every: Option<u64>, program: &str) -> (Sim<Script>, CogId, CogId) {
        let (mut live, server) = admitted_as(echo, every, program);
        let peer = live.admit(CogSpec { program: "asks".into(), nonce: "peer".into(), rests_on_input: false,
            installs: vec![MachineHandler::Cog { cog_id: server.to_string() }.install("Server")], ..spec() });
        let peer = live.machine.cog_id(peer).expect("admitted").clone();
        live.run(None);
        live.sealed_input(&server, "c1", text(CANARY), InputClass::Write);
        (live, server, peer)
    }

    /// `live` stepped until `stop` holds of `server`'s rows, then crashed.
    fn cut_at(mut live: Sim<Script>, server: &CogId, stop: impl Fn(&[Recorded<Row>]) -> bool) -> World {
        while !stop(&live.world.store.read(server)) {
            assert!(live.step(), "the sim went idle before the point to crash at");
        }
        live.crash(Crash::Process)
    }

    /// Whether `recorded` is a receive's first row.
    fn is_receive(recorded: &Recorded<Row>) -> bool {
        matches!(&recorded.row.body, Body::Eff(crate::row::EffBody { tag, attempt_of: None, .. }) if tag.op.0 == "next")
    }

    /// Whether `recorded` is a reply's first row.
    fn is_reply(recorded: &Recorded<Row>) -> bool {
        matches!(&recorded.row.body, Body::Eff(crate::row::EffBody { tag, attempt_of: None, .. }) if tag.op.0 == "reply")
    }

    /// `world` opened again: the server, then the peer.
    fn both_opened(world: World, server: &CogId, peer: &CogId, every: Option<u64>) -> Sim<Script> {
        let mut resumed = sim(world, every);
        resumed.open(server.clone(), Budget::default());
        resumed.run(None);
        resumed.open(peer.clone(), Budget::default());
        resumed.run(None);
        resumed
    }

    /// A cog that heard and answered the sealed call `c1`, and its world
    /// after a process crash.
    fn heard_c1() -> (CogId, World) {
        let echo = Echo::default();
        let (mut sim, cog_id) = admitted(&echo, None);
        sim.sealed_input(&cog_id, "c1", text(CANARY), InputClass::Write);
        sim.run(None);
        (cog_id, sim.crash(Crash::Process))
    }

    /// `world` with a row of `body` appended to `cog_id`'s rows, every other
    /// cog's rows kept as they were.
    fn appended(mut world: World, cog_id: &CogId, body: Body) -> World {
        let held: Vec<(CogId, Vec<Recorded<Row>>)> =
            world.store.cog_ids().into_iter().map(|id| { let rows = world.store.read(&id); (id, rows) }).collect();
        world.store = Store::default();
        for (id, mut rows) in held {
            if &id == cog_id {
                let (position, mclock) = (rows.len() as u64, rows.last().map_or(0, |last| last.row.mclock) + 1);
                rows.push(Recorded { execution: id.clone(), position, seq: position, row: Row { mclock, body: body.clone(), sealed: None } });
            }
            let rows = rows.into_iter().map(|recorded| Recorded {
                execution: recorded.execution, position: recorded.position, seq: recorded.seq,
                row: ByteRow::new(recorded.row.body.kind(), recorded.row.to_datum().to_cbor()),
            });
            world.store.take_in(&id, rows).expect("the rows are taken in");
        }
        world
    }

    fn spec_of(program: &str) -> CogSpec {
        CogSpec { adapter: "script", program: program.into(), interpreter: Datum::Null, input: Datum::Null,
            installs: vec![MachineHandler::Serve.install("Serve"), echo_install(), MachineHandler::Spawn.install("Children")],
            budget: Budget::default(), nonce: "seals".into(), contained: false, rests_on_input: true }
    }

    fn sim(world: World, every: Option<u64>) -> Sim<Script> {
        let programs = [("keeps", keeps as ScriptFn), ("calls", calls as ScriptFn), ("calls-holding", calls_holding as ScriptFn),
            ("spawns", spawns as ScriptFn), ("relays", relays as ScriptFn), ("asks", asks as ScriptFn),
            ("finishes", finishes as ScriptFn), ("races", races as ScriptFn), ("relays-waiting", relays_waiting as ScriptFn),
            ("hands-on", hands_on as ScriptFn), ("holds", holding_state as ScriptFn)];
        let mut sim = Sim::new(Script, programs.into_iter().map(|(name, program)| (name.to_string(), program)).collect(), world);
        if let Some(every) = every {
            sim.machine.checkpoint_every(every);
        }
        sim
    }

    fn admitted(echo: &Echo, every: Option<u64>) -> (Sim<Script>, CogId) {
        admitted_as(echo, every, "keeps")
    }

    fn admitted_as(echo: &Echo, every: Option<u64>, program: &str) -> (Sim<Script>, CogId) {
        let mut sim = sim(World::default().handler("echo", echo.clone(), false), every);
        let cog = sim.admit(spec_of(program));
        let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
        sim.run(None);
        (sim, cog_id)
    }

    fn opened(world: World, cog_id: &CogId, every: Option<u64>) -> Sim<Script> {
        let mut sim = sim(world, every);
        sim.open(cog_id.clone(), Budget::default());
        sim.run(None);
        sim
    }

    fn text(value: &str) -> Datum {
        Datum::Text(value.into())
    }

    fn holds(haystack: &[u8], needle: &str) -> bool {
        haystack.windows(needle.len()).any(|window| window == needle.as_bytes())
    }

    fn status(sim: &Sim<Script>, cog_id: &CogId) -> Option<Status> {
        sim.machine.status(sim.machine.cog_of(cog_id)?).cloned()
    }

    fn sealed_under(sim: &Sim<Script>, cog_id: &CogId, call: &str) -> Vec<Recorded<Row>> {
        sim.world.store.read(cog_id).into_iter()
            .filter(|recorded| recorded.row.sealed.as_ref().is_some_and(|sealed| sealed.call == call)).collect()
    }

    fn echoed(said: &str) -> Datum {
        Datum::Map(BTreeMap::from([("echo".to_string(), text(said))]))
    }

    /// `world` with `cog_id`'s rows replaced by `rows`.
    fn rewritten(mut world: World, cog_id: &CogId, rows: Vec<Recorded<Row>>) -> World {
        world.store = Store::default();
        let rows = rows.into_iter().map(|recorded| Recorded {
            execution: recorded.execution, position: recorded.position, seq: recorded.seq,
            row: ByteRow::new(recorded.row.body.kind(), recorded.row.to_datum().to_cbor()),
        });
        world.store.take_in(cog_id, rows).expect("the rows are taken in");
        world
    }

    /// A cog that took the sealed call `c1` and is cut off before its echo
    /// answered, and its world after a process crash.
    fn cut_off() -> (Echo, CogId, World) {
        let echo = Echo::default();
        let (mut sim, cog_id) = admitted(&echo, None);
        echo.holding(true);
        sim.sealed_input(&cog_id, "c1", text(CANARY), InputClass::Write);
        sim.run(None);
        assert_eq!(sealed_under(&sim, &cog_id, "c1").len(), 2, "the arrival and the echo's effect are written");
        let world = sim.crash(Crash::Process);
        echo.forget();
        echo.holding(false);
        (echo, cog_id, world)
    }

    #[test]
    fn a_sealed_row_holds_no_content_and_opens_to_the_row_it_was() {
        let cog_id = CogId::new("b3:cog");
        let mut keys = SimKeys::default();
        let recorded = Datum::Map(BTreeMap::from([
            ("cost".to_string(), Datum::Map(BTreeMap::from([("tokens".to_string(), Datum::Integer(9u64.into()))]))),
            ("answer_digest".to_string(), text(CANARY)),
        ]));
        let rows = [
            Body::Input(crate::row::InputBody::Arrival { answers: 1, id: "c1".into(), value: text(CANARY), read: false, opens_turn: false }),
            Body::Eff(crate::row::EffBody { tag: Tag { interface: InterfacePin("pin:echo".into()), op: OpName("say".into()) },
                handle: Some(crate::ids::Handle(1)), arg: text(CANARY), class: x0k_runtime_contract::DurabilityClass::ReadLocal,
                attempt_of: None }),
            Body::EffResult(ResultBody { answers: 2, outcome: AttemptResult::Returned(echoed(CANARY)), binding: None,
                recorded: Some(recorded), by_probe: false, closure: crate::ids::ClosurePin("pin".into()) }),
        ];
        for body in rows {
            let row = Row { mclock: 3, body, sealed: None };
            let sealed = keys.seal_row(&cog_id, "c1", 5, &row).expect("sealed");
            let spelled = sealed.to_datum().to_cbor();
            assert!(!holds(&spelled, CANARY), "{}: no content in the row as its journal holds it", row.body.kind());
            let Datum::Map(fields) = sealed.to_datum() else { panic!("a row spells as a map") };
            assert!(!fields.contains_key("value") && !fields.contains_key("arg"),
                "{}: no content field at all, so a reader that predates sealing refuses the row", row.body.kind());
            let read = Row::from_datum(&x0k_runtime_contract::Datum::from_cbor(&spelled).expect("canonical")).expect("reads back");
            assert_eq!(read, sealed, "a sealed row reads back as it was spelled");
            let content = keys.open_row(&cog_id, 5, &read).expect("it opens");
            assert_eq!(read.opened_with(&content).expect("put back"), row, "opened, it is the row that was sealed");
        }
        let answer = Row { mclock: 3, body: Body::EffResult(ResultBody { answers: 2, outcome: AttemptResult::Returned(Datum::Null),
            binding: None, recorded: Some(Datum::Map(BTreeMap::from([("cost".to_string(),
                Datum::Map(BTreeMap::from([("tokens".to_string(), Datum::Integer(9u64.into()))])))]))),
            by_probe: false, closure: crate::ids::ClosurePin("pin".into()) }), sealed: None };
        let Body::EffResult(sealed) = keys.seal_row(&cog_id, "c1", 5, &answer).expect("sealed").body else { panic!("an answer") };
        assert_eq!(sealed.outcome, AttemptResult::Sealed { call: "c1".into(), kind: crate::row::FinalKind::Returned });
        let charged = crate::budget::recorded_units(sealed.recorded.as_ref(), "cost");
        assert!(!charged.0.is_empty(), "a meter is charged");
        assert_eq!(charged, crate::budget::recorded_units(answer_recorded(&answer), "cost"),
            "the meters stay clear, so a resume charges the cog without opening");
    }

    fn answer_recorded(row: &Row) -> Option<&Datum> {
        match &row.body {
            Body::EffResult(result) => result.recorded.as_ref(),
            _ => None,
        }
    }

    #[test]
    fn content_larger_than_a_chunk_is_sealed_in_chunks() {
        let cog_id = CogId::new("b3:cog");
        let mut keys = SimKeys::default();
        let big = "x".repeat(2 * SEALED_CHUNK_BYTES + 10);
        let row = Row { mclock: 1, body: Body::Input(crate::row::InputBody::Arrival { answers: 1, id: "c1".into(),
            value: text(&big), read: false, opens_turn: false }), sealed: None };
        let items = row.to_seal(&cog_id, 5).expect("an arrival holds content");
        assert_eq!(items.iter().map(|(label, _)| label.as_str()).collect::<Vec<_>>(), ["input/0", "input/1", "input/2"]);
        assert!(items.iter().all(|(_, chunk)| chunk.len() <= SEALED_CHUNK_BYTES));
        let sealed = keys.seal_row(&cog_id, "c1", 5, &row).expect("sealed");
        let content = keys.open_row(&cog_id, 5, &sealed).expect("it opens");
        assert_eq!(sealed.opened_with(&content).expect("put back"), row);
        assert_eq!(content_of(&[]).ok(), None, "no chunk is no content");
    }

    #[test]
    fn every_row_of_a_sealed_call_is_sealed_and_no_other_row_is() {
        let echo = Echo::default();
        let (mut sim, cog_id) = admitted(&echo, None);
        sim.sealed_input(&cog_id, "c1", text(CANARY), InputClass::Write);
        sim.input(&cog_id, "c2", text("plain-c2"), InputClass::Write);
        sim.run(None);
        assert_eq!(sim.world.outcomes.get("c1"), Some(&Ok(echoed(CANARY))), "the caller is answered in the clear");
        let kinds: Vec<&str> = sealed_under(&sim, &cog_id, "c1").iter().map(|recorded| recorded.row.body.kind()).collect();
        assert_eq!(kinds, ["input", "eff", "eff_result", "eff", "eff_result"], "arrival, effect, answer, reply, its answer");
        for recorded in sim.world.store.read(&cog_id) {
            if let Body::Eff(eff) = &recorded.row.body {
                if eff.tag.op.0 == "next" {
                    assert_eq!(recorded.row.sealed, None, "a receive is issued before its call: clear");
                }
            }
        }
        let bytes = sim.world.store.bytes(&cog_id);
        assert!(!holds(&bytes, CANARY), "the canary is nowhere in the journal");
        assert!(holds(&bytes, "plain-c2"), "a call not sealed is written as it came");
        assert_eq!(sim.world.outcomes.get("c2"), Some(&Ok(echoed("plain-c2"))));
    }

    #[test]
    fn no_checkpoint_holds_a_sealed_calls_content() {
        let echo = Echo::default();
        let (mut sim, cog_id) = admitted(&echo, Some(1));
        sim.sealed_input(&cog_id, "c1", text(&format!("fail:{CANARY}")), InputClass::Write);
        sim.run(None);
        let Some(Ok(Datum::Text(failed))) = sim.world.outcomes.get("c1") else { panic!("{:?}", sim.world.outcomes.get("c1")) };
        assert!(failed.contains(CANARY), "the caller hears the failure in the clear: {failed}");
        let reply = sealed_under(&sim, &cog_id, "c1").last().expect("its rows").position;
        let kept = sim.world.kept.get(&cog_id).expect("a checkpoint is kept");
        assert!(kept.at > reply, "a checkpoint at the receive after the call");
        assert!(!holds(&kept.fold.to_cbor(), CANARY), "a heard failure is held by its kind, never its words");
        sim.sealed_input(&cog_id, "c2", text(&format!("issue:{CANARY}")), InputClass::Write);
        sim.run(None);
        let kept = sim.world.kept.get(&cog_id).expect("a checkpoint is kept");
        assert!(!holds(&kept.fold.to_cbor(), CANARY), "an answer that waits unheard is never checkpointed");
        let restored = opened(sim.crash(Crash::Process), &cog_id, Some(1));
        assert!(matches!(status(&restored, &cog_id), Some(Status::Waiting(_))), "{:?}", status(&restored, &cog_id));
    }

    #[test]
    fn a_turn_cut_off_is_opened_and_replayed_to_its_reply() {
        let (_echo, cog_id, world) = cut_off();
        let mut sim = opened(world, &cog_id, None);
        assert_eq!(sim.opened, 2, "the arrival and the effect of the turn under way are opened");
        sim.input(&cog_id, "c1", text("asked again"), InputClass::Write);
        sim.run(None);
        assert_eq!(sim.world.outcomes.get("c1"), Some(&Ok(echoed(CANARY))), "the replayed turn replies what it was asked");
        assert!(!holds(&sim.world.store.bytes(&cog_id), CANARY), "the rows written after the resume are sealed too");
    }

    #[test]
    fn a_turn_whose_key_was_destroyed_ends_by_name_and_the_cog_serves_on() {
        let (_echo, cog_id, mut world) = cut_off();
        world.keys.destroy(&cog_id, &["c1".to_string()], true);
        let mut sim = opened(world, &cog_id, None);
        assert!(matches!(status(&sim, &cog_id), Some(Status::Waiting(_))), "never a halt: {:?}", status(&sim, &cog_id));
        sim.input(&cog_id, "c1", text("asked again"), InputClass::Write);
        sim.sealed_input(&cog_id, "c2", text("second"), InputClass::Write);
        sim.run(None);
        let Some(Ok(Datum::Map(ended))) = sim.world.outcomes.get("c1") else { panic!("{:?}", sim.world.outcomes.get("c1")) };
        assert!(matches!(ended.get("error"), Some(Datum::Text(why)) if why.contains("destroyed")), "{ended:?}");
        assert_eq!(sim.world.outcomes.get("c2"), Some(&Ok(echoed("second"))), "the next call is served");
        let again = opened(sim.crash(Crash::Process), &cog_id, None);
        assert!(matches!(status(&again, &cog_id), Some(Status::Waiting(_))),
            "every later resume serves on too: {:?}", status(&again, &cog_id));
    }

    #[test]
    fn a_missing_key_stops_the_cog_by_name() {
        let (_echo, cog_id, mut world) = cut_off();
        world.keys = SimKeys::default();
        let sim = opened(world, &cog_id, None);
        let Some(Status::Stopped(why)) = status(&sim, &cog_id) else { panic!("{:?}", status(&sim, &cog_id)) };
        assert!(why.contains("holds no key"), "{why}");
    }

    #[test]
    fn a_row_that_does_not_open_under_its_key_is_refused_by_name() {
        let (_echo, cog_id, world) = cut_off();
        let mut rows = world.store.read(&cog_id);
        let effect = rows.iter().rposition(|recorded| matches!(recorded.row.body, Body::Eff(_)) && recorded.row.sealed.is_some())
            .expect("the effect's row");
        let arrival = rows.iter().position(|recorded| matches!(recorded.row.body, Body::Input(_)) && recorded.row.sealed.is_some())
            .expect("the arrival's row");
        let chunks = rows[effect].row.sealed.clone().expect("sealed").chunks;
        rows[arrival].row.sealed = Some(Sealed { call: "c1".into(), chunks });
        let sim = opened(rewritten(world, &cog_id, rows), &cog_id, None);
        let Some(Status::Refused(OpenRefused::Forged(why))) = status(&sim, &cog_id) else { panic!("{:?}", status(&sim, &cog_id)) };
        assert!(why.contains("does not open"), "{why}");
    }

    #[test]
    fn a_sealed_call_that_replied_is_never_opened_and_withdrawing_it_destroys_its_key() {
        let echo = Echo::default();
        let (mut sim, cog_id) = admitted(&echo, None);
        sim.sealed_input(&cog_id, "c1", text(CANARY), InputClass::Write);
        sim.run(None);
        let mut sim = opened(sim.crash(Crash::Process), &cog_id, None);
        assert_eq!(sim.opened, 0, "a turn that replied is never read again");
        sim.withdraw_answers(&[cog_id.clone()], &["c1".into()]).expect("withdrawn");
        sim.run(None);
        assert_eq!(sim.world.keys.destroys, [("c1".to_string(), true)], "its key goes once the withdrawal's row is durable");
        let mut sim = opened(sim.crash(Crash::Process), &cog_id, None);
        assert!(matches!(status(&sim, &cog_id), Some(Status::Waiting(_))), "never a halt: {:?}", status(&sim, &cog_id));
        assert_eq!(sim.opened, 0, "a withdrawn call is never opened");
        assert_eq!(sim.world.keys.destroys.len(), 2, "every open destroys its withdrawn calls' keys again");
        sim.sealed_input(&cog_id, "c2", text("second"), InputClass::Write);
        sim.run(None);
        assert_eq!(sim.world.outcomes.get("c2"), Some(&Ok(echoed("second"))));
    }

    /// A cog whose sealed call `c1` replied with its effect unanswered, then
    /// `c1` withdrawn, and the sealed call `c2` cut off mid-turn. With
    /// `answered_late`, `c1`'s effect is answered after the receive that
    /// took `c2`, before the withdrawal.
    fn withdrawn_behind(answered_late: bool) -> (CogId, World) {
        let echo = Echo::default();
        let (mut sim, cog_id) = admitted(&echo, None);
        echo.holding(true);
        sim.sealed_input(&cog_id, "c1", text(&format!("issue:{CANARY}")), InputClass::Write);
        sim.run(None);
        if answered_late {
            echo.holding(false);
            sim.run(None);
            echo.holding(true);
        }
        sim.withdraw_answers(&[cog_id.clone()], &["c1".into()]).expect("withdrawn");
        sim.run(None);
        sim.sealed_input(&cog_id, "c2", text("call:second"), InputClass::Write);
        sim.run(None);
        let world = sim.crash(Crash::Process);
        echo.forget();
        echo.holding(false);
        (cog_id, world)
    }

    #[test]
    fn a_withdrawn_sealed_call_is_a_point_to_start_again_and_never_replayed() {
        let (cog_id, world) = withdrawn_behind(false);
        let mut sim = opened(world, &cog_id, None);
        assert!(matches!(status(&sim, &cog_id), Some(Status::Waiting(_))), "{:?}", status(&sim, &cog_id));
        sim.input(&cog_id, "c2", text("asked again"), InputClass::Write);
        sim.run(None);
        assert_eq!(sim.world.outcomes.get("c2"), Some(&Ok(echoed("call:second"))), "the turn under way replays past the withdrawn call");
    }

    /// What the sealed row `recorded` of `cog_id` opens to with the world's keys.
    fn opens_to(sim: &Sim<Script>, cog_id: &CogId, recorded: &Recorded<Row>) -> Datum {
        sim.world.keys.open_row(cog_id, recorded.position, &recorded.row).expect("it opens")
    }

    #[test]
    fn an_effect_whose_answer_is_pending_keeps_its_argument_across_a_restore() {
        let echo = Echo::default();
        let (mut sim, cog_id) = admitted(&echo, Some(1));
        echo.holding(true);
        let said = format!("issue:{CANARY}");
        sim.sealed_input(&cog_id, "c1", text(&said), InputClass::Write);
        sim.run(None);
        let world = sim.crash(Crash::Process);
        echo.forget();
        echo.holding(false);
        let sim = opened(world, &cog_id, Some(1));
        let effect = sealed_under(&sim, &cog_id, "c1").into_iter()
            .filter(|recorded| matches!(&recorded.row.body, Body::Eff(eff) if eff.tag.op.0 == "say")).last().expect("the echo's rows");
        assert_eq!(opens_to(&sim, &cog_id, &effect), text(&said), "asked again, the effect carries the argument it was issued with");
    }

    #[test]
    fn a_fault_that_ends_a_sealed_call_holds_none_of_its_content_in_the_clear() {
        for program in ["calls", "calls-holding"] {
            let echo = Echo::default();
            let (mut sim, cog_id) = admitted_as(&echo, None, program);
            sim.sealed_input(&cog_id, "c1", text(&format!("fail:{CANARY}")), InputClass::Write);
            sim.run(None);
            assert!(!holds(&sim.world.store.bytes(&cog_id), CANARY), "{program}: the fault's words name the canary only sealed");
        }
    }

    #[test]
    fn a_call_asked_again_after_it_was_heard_leaves_no_sealed_request_behind() {
        let echo = Echo::default();
        let (mut sim, cog_id) = admitted(&echo, None);
        sim.sealed_input(&cog_id, "c1", text(CANARY), InputClass::Write);
        sim.run(None);
        sim.sealed_input(&cog_id, "c1", text(CANARY), InputClass::Write);
        sim.run(None);
        assert_eq!(sim.world.outcomes.get("c1"), Some(&Ok(echoed(CANARY))));
        assert!(sim.machine.sealed_inputs.is_empty(), "asked again, its request was answered from the reply and held nowhere");
        // The machine itself, handed a sealed request under the heard id, keeps none.
        let again = Sealed { call: "c1".into(), chunks: vec![b"asked again".to_vec()] };
        let _ = sim.machine.sealed_input_of_family(crate::ids::Now(1 << 40), &cog_id, "c1", text(CANARY), again, InputClass::Write, &[]);
        assert!(sim.machine.sealed_inputs.is_empty(), "no sealed request is kept under an id a cog heard");
    }

    #[test]
    fn a_sealed_turn_spawns_no_child() {
        let echo = Echo::default();
        let (mut sim, cog_id) = admitted_as(&echo, None, "spawns");
        sim.sealed_input(&cog_id, "c1", text(CANARY), InputClass::Write);
        sim.run(None);
        assert_eq!(sim.world.store.cog_ids(), vec![cog_id.clone()], "no child is admitted from a sealed turn");
        assert!(!holds(&sim.world.store.bytes(&cog_id), CANARY));
    }

    /// A `withdrawn_for` row reads back as it was spelled, and its input
    /// kind is none a reader before it knows; a reader refuses an input kind
    /// it does not know, naming it, so an older binary refuses the row.
    #[test]
    fn a_withdrawn_for_row_reads_back_and_a_reader_that_predates_it_refuses_it_by_name() {
        let row = Row { mclock: 3, sealed: None, body: Body::Input(InputBody::WithdrawnFor {
            cog: CogId::new("b3:ended"), ids: vec!["c1".into(), "c2".into()], sealed: vec!["c1".into()],
        }) };
        assert_eq!(Row::from_datum(&row.to_datum()).expect("reads back"), row);
        let older = ["check", "revoked", "granted", "arrival", "interrupted", "withdrawn"];
        assert!(!older.contains(&WITHDRAWN_FOR), "a reader before it knows only {older:?}");
        let Datum::Map(mut fields) = row.to_datum() else { panic!("a row spells as a map") };
        fields.insert("input".into(), Datum::Text("withdrawn_later".into()));
        let refused = Row::from_datum(&Datum::Map(fields)).expect_err("an input kind the reader does not know");
        assert!(refused.0.contains("withdrawn_later"), "refused by name: {refused:?}");
    }

    /// A sealed call heard by a cog that has ended is withdrawn by a running
    /// cog of the family named, which destroys its key once its row is
    /// durable; while that cog still opens the withdrawal is refused as
    /// opening, and with no other cog it is refused by name.
    #[test]
    fn an_ended_cogs_sealed_call_is_withdrawn_by_a_running_cog_of_its_family() {
        use crate::answers_withdrawn::WithdrawRefused;
        let echo = Echo::default();
        let (mut sim, first) = admitted(&echo, None);
        sim.sealed_input(&first, "c1", text(CANARY), InputClass::Write);
        sim.run(None);
        let slot = sim.machine.cog_of(&first).expect("held");
        sim.end(slot, "superseded");
        sim.run(None);
        let alone = sim.withdraw_answers(std::slice::from_ref(&first), &["c1".to_string()]);
        assert!(matches!(&alone, Err(WithdrawRefused::Ended { id, .. }) if id == "c1"), "no other cog: {alone:?}");
        let next = sim.admit(CogSpec { nonce: "next".into(), ..spec_of("keeps") });
        let next_id = sim.machine.cog_id(next).expect("admitted").clone();
        let family = [first.clone(), next_id.clone()];
        let opening = sim.withdraw_answers(&family, &["c1".to_string()]);
        assert!(matches!(&opening, Err(WithdrawRefused::Opening(id)) if id == "c1"), "still opening: {opening:?}");
        sim.run(None);
        sim.withdraw_answers(&family, &["c1".to_string()]).expect("withdrawn by the running cog");
        sim.run(None);
        let arrival = sealed_under(&sim, &first, "c1").into_iter().next().expect("the ended cog's sealed arrival");
        assert_eq!(sim.world.keys.open_row(&first, arrival.position, &arrival.row), Err(crate::machine::Unopened::Destroyed),
            "the running cog's destroy reached the row the ended cog wrote: keys name the cell");
        assert!(sim.machine.knows_call("c1") && sim.machine.turn_of("c1").is_none(), "withdrawn, it has no turn");
        let rows = sim.world.store.read(&next_id);
        assert!(rows.iter().any(|recorded| matches!(&recorded.row.body,
            Body::Input(InputBody::WithdrawnFor { cog, ids, sealed }) if cog == &first && ids == &["c1"] && sealed == &["c1"])),
            "the running cog's journal names the ended cog and its sealed call");
    }

    /// A turn ended for a destroyed key stays ended at every later resume,
    /// an earlier turn's effect still unanswered. A cog whose receive
    /// carries a state finds no point to start again at, so the resume
    /// replays from its last `evolve` row and opens nothing before it, not
    /// the turn ended. One that rests on its input alone starts again at the
    /// receive after that row, which it rested at, and reads neither the
    /// turn ended nor a sealed call withdrawn before it.
    #[test]
    fn a_turn_ended_for_a_destroyed_key_stays_ended_at_every_later_resume() {
        for program in ["holds", "keeps"] {
            let echo = Echo::default();
            let (mut sim, cog_id) = admitted_as(&echo, None, program);
            // A cog with no point to start again stops rather than replay a call it withdrew.
            if program == "keeps" {
                sim.sealed_input(&cog_id, "c0", text(CANARY), InputClass::Write);
                sim.run(None);
                sim.withdraw_answers(std::slice::from_ref(&cog_id), &["c0".to_string()]).expect("withdrawn");
                sim.run(None);
            }
            echo.holding(true);
            sim.sealed_input(&cog_id, "c1", text(CANARY), InputClass::Write);
            sim.run(None);
            assert!(!sealed_under(&sim, &cog_id, "c1").is_empty(), "{program}: the sealed call was heard");
            let mut world = sim.crash(Crash::Process);
            echo.forget();
            echo.holding(false);
            world.keys.destroy(&cog_id, &["c1".into()], true);
            let mut sim = opened(world, &cog_id, None);
            assert!(matches!(status(&sim, &cog_id), Some(Status::Waiting(_))), "{program}: the first resume ends the turn and serves on: {:?}",
                status(&sim, &cog_id));
            echo.holding(true);
            sim.input(&cog_id, "u1", text("issue:x"), InputClass::Write);
            sim.run(None);
            let world = sim.crash(Crash::Process);
            echo.forget();
            echo.holding(false);
            let again = opened(world, &cog_id, None);
            assert!(matches!(status(&again, &cog_id), Some(Status::Waiting(_))), "{program}: a later resume serves on: {:?}",
                status(&again, &cog_id));
            let ended = again.world.store.read(&cog_id).into_iter().filter(|recorded| matches!(recorded.row.body, Body::Evolve(_))).count();
            assert_eq!(ended, 1, "{program}: the turn was ended once");
        }
    }

    /// A `withdrawn_for` row the machine would never write does not fold.
    #[test]
    fn a_withdrawn_for_row_the_machine_would_never_write_is_refused_as_forged() {
        let other = CogId::new("b3:other");
        let forged = |cog_id: &CogId| [
            ("it names the cog itself", InputBody::WithdrawnFor { cog: cog_id.clone(), ids: vec!["x".into()], sealed: Vec::new() }),
            ("it lists as sealed an id it does not withdraw",
                InputBody::WithdrawnFor { cog: other.clone(), ids: vec!["a".into()], sealed: vec!["b".into()] }),
            ("it names a call the cog heard itself", InputBody::WithdrawnFor { cog: other.clone(), ids: vec!["c1".into()], sealed: Vec::new() }),
        ];
        for n in 0..3 {
            let (cog_id, world) = heard_c1();
            let (why, body) = forged(&cog_id)[n].clone();
            let resumed = opened(appended(world, &cog_id, Body::Input(body)), &cog_id, None);
            let Some(Status::Refused(OpenRefused::Forged(reason))) = status(&resumed, &cog_id) else {
                panic!("{why}: {:?}", status(&resumed, &cog_id))
            };
            assert!(reason.contains("a withdrawal for an ended cog"), "{why}: {reason}");
        }
    }

    /// No cog withdraws for a cog that runs: rows naming one do not open.
    #[test]
    fn a_withdrawn_for_row_naming_a_cog_that_runs_is_refused_as_forged() {
        let echo = Echo::default();
        let (mut live, first) = admitted(&echo, None);
        let second = live.admit(CogSpec { nonce: "second".into(), ..spec() });
        let second = live.machine.cog_id(second).expect("admitted").clone();
        live.run(None);
        live.sealed_input(&first, "c1", text(CANARY), InputClass::Write);
        live.run(None);
        let body = InputBody::WithdrawnFor { cog: first.clone(), ids: vec!["c1".into()], sealed: vec!["c1".into()] };
        let mut resumed = sim(appended(live.crash(Crash::Process), &second, Body::Input(body)), None);
        resumed.open(first.clone(), Budget::default());
        resumed.run(None);
        resumed.open(second.clone(), Budget::default());
        resumed.run(None);
        assert!(matches!(status(&resumed, &first), Some(Status::Waiting(_))), "the cog named serves on");
        let Some(Status::Refused(OpenRefused::Forged(reason))) = status(&resumed, &second) else {
            panic!("{:?}", status(&resumed, &second))
        };
        assert!(reason.contains("a cog that runs"), "{reason}");
    }

    /// A world-changing write issued in the step a cog ends in waits for its
    /// row to be durable, and is performed though the cog has ended.
    #[test]
    fn a_write_issued_in_a_cogs_last_step_is_performed_once() {
        let mut sim = sim(World::default().handler("counter", crate::sim::Counter::default(), true), None);
        sim.admit(CogSpec { program: "finishes".into(), installs: vec![crate::sim::counter_install(true)], nonce: "finishes".into(),
            rests_on_input: false, ..spec() });
        sim.run(None);
        assert_eq!(sim.world.performs("counter"), 1, "the write the last step issued was performed once");
    }

    /// While a sealed call is under way, a reply to another caller is
    /// refused, so the sealed call's content reaches neither that caller's
    /// cog nor, as the turn goes on, the server's journal in the clear.
    #[test]
    fn a_reply_to_another_caller_is_refused_while_a_sealed_call_is_under_way() {
        let echo = Echo::default();
        let (mut sim, server) = admitted_as(&echo, None, "relays");
        let peer = sim.admit(CogSpec { program: "asks".into(), nonce: "peer".into(), rests_on_input: false,
            installs: vec![MachineHandler::Cog { cog_id: server.to_string() }.install("Server")], ..spec() });
        let peer = sim.machine.cog_id(peer).expect("admitted").clone();
        sim.run(None);
        sim.sealed_input(&server, "c1", text(CANARY), InputClass::Write);
        sim.run(None);
        assert!(!holds(&sim.world.store.bytes(&peer), CANARY), "the peer's journal holds none of the sealed call");
        assert!(!holds(&sim.world.store.bytes(&server), CANARY), "the server's journal holds the sealed call only sealed");
        assert_eq!(sim.world.outcomes.get("c1"), Some(&Ok(echoed(CANARY))), "the sealed call is answered");
    }

    /// A sealed turn whose program withdrew one of its effects replays to
    /// where it waited: the withdrawn effect's row is opened, so the replay
    /// matches its argument.
    #[test]
    fn a_sealed_turn_that_withdrew_an_effect_replays_after_a_crash() {
        let echo = Echo::default();
        let mut live = sim(World::default().handler("echo", echo.clone(), false), None);
        let cog = live.admit(CogSpec { program: "races".into(), nonce: "races".into(),
            installs: vec![MachineHandler::Serve.install("Serve"), echo_install(), MachineHandler::Wake.install("Wake")], ..spec() });
        let cog_id = live.machine.cog_id(cog).expect("admitted").clone();
        live.run(None);
        live.sealed_input(&cog_id, "c1", text(CANARY), InputClass::Write);
        // Bounded runs: a program that never settles fails here rather than hangs.
        live.run(Some(100_000));
        assert!(matches!(status(&live, &cog_id), Some(Status::Waiting(_))), "the cog waits on its next call");
        let mut resumed = sim(live.crash(Crash::Process), None);
        resumed.open(cog_id.clone(), Budget::default());
        resumed.run(Some(100_000));
        assert!(matches!(status(&resumed, &cog_id), Some(Status::Waiting(_))), "the replay matched: {:?}", status(&resumed, &cog_id));
    }

    /// A checkpoint kept past a sealed turn that refused a reply to a peer
    /// restores no reply to that peer, so the peer, asking again, hears
    /// nothing of the sealed call.
    #[test]
    fn a_reply_refused_in_a_sealed_turn_is_no_reply_after_a_checkpoint_restore() {
        let echo = Echo::default();
        let (mut live, server, peer) = server_and_peer(&echo, Some(1), "relays-waiting");
        live.run(None);
        let refused_at = live.world.store.read(&server).iter().find(|recorded| is_reply(recorded)).map(|recorded| recorded.position);
        let kept_at = live.world.kept.get(&server).map(|kept| kept.at);
        assert!(refused_at.zip(kept_at).is_some_and(|(refused, kept)| kept > refused), "a checkpoint past the refusal: {kept_at:?}");
        let resumed = both_opened(live.crash(Crash::Process), &server, &peer, Some(1));
        assert!(!holds(&resumed.world.store.bytes(&peer), CANARY), "the peer's journal holds none of the sealed call");
        assert!(matches!(status(&resumed, &peer), Some(Status::Waiting(_))), "the peer still waits on its call");
    }

    /// A refused reply whose refusal a crash lost is refused again by its
    /// own seal: neither the peer nor the rest of the sealed turn holds the
    /// sealed call in the clear, and the sealed call is answered.
    #[test]
    fn a_reply_whose_refusal_was_lost_is_refused_again_by_its_own_seal() {
        let echo = Echo::default();
        let (live, server, peer) = server_and_peer(&echo, None, "relays");
        let world = cut_at(live, &server, |rows| rows.last().is_some_and(is_reply));
        let mut resumed = both_opened(world, &server, &peer, None);
        resumed.sealed_input(&server, "c1", text(CANARY), InputClass::Write);
        resumed.run(None);
        assert!(!holds(&resumed.world.store.bytes(&peer), CANARY), "the peer's journal holds none of the sealed call");
        assert!(!holds(&resumed.world.store.bytes(&server), CANARY), "the turn went on sealed");
        assert_eq!(resumed.world.outcomes.get("c1"), Some(&Ok(echoed(CANARY))), "the sealed call is answered");
    }

    /// Resumed after a refused reply's refusal, the sealed turn goes on
    /// sealed and counts the sealed call not yet replied.
    #[test]
    fn a_resume_past_a_refused_reply_keeps_its_turn_sealed_and_unreplied() {
        let echo = Echo::default();
        let (live, server, peer) = server_and_peer(&echo, None, "relays");
        let world = cut_at(live, &server, |rows| rows.last().is_some_and(|recorded| matches!(&recorded.row.body,
            Body::EffResult(result) if matches!(result.outcome, AttemptResult::Sealed { kind: crate::row::FinalKind::Refused, .. }))));
        echo.holding(true);
        let mut resumed = both_opened(world, &server, &peer, None);
        resumed.sealed_input(&server, "c1", text(CANARY), InputClass::Write);
        resumed.run(None);
        assert_eq!(resumed.world.outcomes.get("c1"), None, "asked again before its reply, the sealed call is not answered");
        assert!(resumed.machine.turn_of("c1").is_none(), "the refused reply is no reply, so the sealed call has no turn yet");
        assert!(!holds(&resumed.world.store.bytes(&server), CANARY), "the turn went on sealed");
        assert!(!holds(&resumed.world.store.bytes(&peer), CANARY), "the peer's journal holds none of the sealed call");
    }

    /// A withdrawal asked again waits on the cog's last row, a clear call's
    /// included, so it is never told done before that row is durable.
    #[test]
    fn a_withdrawal_asked_again_waits_on_the_cogs_last_row() {
        let echo = Echo::default();
        let (mut sim, cog_id) = admitted(&echo, None);
        sim.input(&cog_id, "u1", text("clear"), InputClass::Write);
        sim.run(None);
        sim.withdraw_answers(std::slice::from_ref(&cog_id), &["u1".to_string()]).expect("withdrawn");
        sim.run(None);
        let again = sim.machine.withdraw_answers(crate::ids::Now(1 << 40), std::slice::from_ref(&cog_id), &["u1".to_string()])
            .expect("asked again");
        assert!(again.iter().any(|command| matches!(command, crate::machine::Command::WaitDurable { cog_id: waited, .. }
            if waited == &cog_id)), "{again:?}");
    }

    /// Keys name a call by its cell: a destroy by one cog of a cell reaches
    /// every cog of it, and no cog of another cell.
    #[test]
    fn a_destroy_reaches_every_cog_of_its_cell_and_no_other() {
        let (first, second, other) = (CogId::new("b3:first"), CogId::new("b3:second"), CogId::new("b3:other"));
        let mut keys = SimKeys::default();
        keys.in_cell(&other, "another cell");
        let row = Row { mclock: 1, sealed: None,
            body: Body::Input(InputBody::Arrival { answers: 1, id: "c1".into(), value: text(CANARY), read: false, opens_turn: false }) };
        let mine = keys.seal_row(&first, "c1", 5, &row).expect("sealed");
        let theirs = keys.seal_row(&other, "c1", 5, &row).expect("sealed");
        keys.destroy(&second, &["c1".to_string()], true);
        assert_eq!(keys.open_row(&first, 5, &mine), Err(crate::machine::Unopened::Destroyed), "a cog of the same cell");
        assert!(keys.open_row(&other, 5, &theirs).is_ok(), "a cog of another cell keeps its call's key");
    }

    /// A receive after a reply whose answer a crash lost is no point to
    /// start again at, so the resume walks back to the receive before it,
    /// which the program rested at: the sealed call withdrawn earlier is
    /// never read again, and the reply is made.
    #[test]
    fn a_resume_starts_again_at_the_newest_receive_the_program_rested_at() {
        let echo = Echo::default();
        let (mut live, cog_id) = admitted_as(&echo, None, "hands-on");
        live.sealed_input(&cog_id, "c0", text("pause"), InputClass::Write);
        live.run(None);
        live.withdraw_answers(std::slice::from_ref(&cog_id), &["c0".to_string()]).expect("withdrawn");
        live.run(None);
        live.sealed_input(&cog_id, "c1", text("second"), InputClass::Write);
        let world = cut_at(live, &cog_id, |rows| rows.len() > 1 && is_receive(&rows[rows.len() - 1]) && is_reply(&rows[rows.len() - 2]));
        let mut resumed = opened(world, &cog_id, None);
        assert!(matches!(status(&resumed, &cog_id), Some(Status::Waiting(_))), "the resume serves on: {:?}", status(&resumed, &cog_id));
        resumed.sealed_input(&cog_id, "c1", text("second"), InputClass::Write);
        resumed.run(None);
        assert_eq!(resumed.world.outcomes.get("c1"), Some(&Ok(echoed("second"))), "the reply is made");
    }

    /// A server reports no outcome until it has opened and replayed: asked
    /// again while its sealed rows open, the sealed call is not told its
    /// reply is unreadable from the refused reply the fold counted as its
    /// reply, and is answered the reply the replay makes.
    #[test]
    fn a_server_reports_no_outcome_until_it_has_replayed() {
        let echo = Echo::default();
        let (live, server, _peer) = server_and_peer(&echo, None, "relays");
        let world = cut_at(live, &server, |rows| rows.last().is_some_and(is_reply));
        let mut resumed = sim(world, None);
        let slot = resumed.open(server.clone(), Budget::default());
        while resumed.machine.cogs.get(&slot).is_some_and(|cog| cog.unopened.is_empty()) {
            assert!(resumed.step(), "the server never asked to open its sealed rows");
        }
        resumed.sealed_input(&server, "c1", text(CANARY), InputClass::Write);
        resumed.run(None);
        assert_eq!(resumed.world.unreadable.get("c1"), None, "never told its reply is unreadable");
        assert_eq!(resumed.world.outcomes.get("c1"), Some(&Ok(echoed(CANARY))), "the sealed call is answered its own reply");
    }

    /// A cog whose rows are refused takes no withdrawal: asked again for a
    /// call it withdrew before the refused row, it is refused by name, never
    /// told done with nothing destroyed.
    #[test]
    fn a_cog_whose_rows_are_refused_takes_no_withdrawal() {
        let echo = Echo::default();
        let (mut live, cog_id) = admitted(&echo, None);
        live.sealed_input(&cog_id, "c1", text(CANARY), InputClass::Write);
        live.run(None);
        live.withdraw_answers(std::slice::from_ref(&cog_id), &["c1".to_string()]).expect("withdrawn");
        live.run(None);
        let forged = InputBody::WithdrawnFor { cog: cog_id.clone(), ids: vec!["x".into()], sealed: Vec::new() };
        let mut resumed = opened(appended(live.crash(Crash::Process), &cog_id, Body::Input(forged)), &cog_id, None);
        assert!(matches!(status(&resumed, &cog_id), Some(Status::Refused(OpenRefused::Forged(_)))), "{:?}", status(&resumed, &cog_id));
        let again = resumed.withdraw_answers(std::slice::from_ref(&cog_id), &["c1".to_string()]);
        assert!(matches!(&again, Err(crate::answers_withdrawn::WithdrawRefused::Refused { id, .. }) if id == "c1"), "{again:?}");
    }

    #[test]
    fn two_rows_of_one_call_that_trade_ciphertexts_open_as_forged() {
        let echo = Echo::default();
        let (mut sim, cog_id) = admitted(&echo, None);
        sim.sealed_input(&cog_id, "c1", text(CANARY), InputClass::Write);
        sim.run(None);
        let effects: Vec<Recorded<Row>> = sealed_under(&sim, &cog_id, "c1").into_iter()
            .filter(|recorded| matches!(recorded.row.body, Body::Eff(_))).collect();
        assert_eq!(effects.len(), 2, "the echo's effect and the reply");
        let mut traded = effects[0].clone();
        traded.row.sealed = effects[1].row.sealed.clone();
        assert_eq!(sim.world.keys.open_row(&cog_id, traded.position, &traded.row), Err(super::Unopened::Forged),
            "a row's ciphertext opens only at its own position");
    }

    #[test]
    fn a_cog_that_seals_and_finds_no_point_to_start_again_stops_by_name() {
        let (cog_id, world) = withdrawn_behind(true);
        let answers = world.store.read(&cog_id).iter().filter(|recorded| matches!(recorded.row.body, Body::EffResult(_))).count();
        assert_eq!(answers, 2, "the first call's reply's answer, and its effect's answer after the receive that took the second");
        let sim = opened(world, &cog_id, None);
        let Some(Status::Stopped(why)) = status(&sim, &cog_id) else { panic!("{:?}", status(&sim, &cog_id)) };
        assert!(why.contains("withdrawn call c1"), "{why}");
    }
}
```

<a name="chunk-sealed-module"></a><sub>[`src/sealed.rs`](../../crates/x0k-runtime/src/sealed.rs) · `#sealed-module` · assembles [sealed-imports](#chunk-sealed-imports) · [sealed-row](#chunk-sealed-row) · [sealed-spelling](#chunk-sealed-spelling) · [sealed-marks](#chunk-sealed-marks) · [sealed-open](#chunk-sealed-open) · [sealed-destroy](#chunk-sealed-destroy) · [sealed-for](#chunk-sealed-for) · [sealed-sim-keys](#chunk-sealed-sim-keys) · [sealed-tests](#chunk-sealed-tests)</sub>

```rust {#sealed-module file="src/sealed.rs"}
<<sealed-imports>>

<<sealed-row>>

<<sealed-spelling>>

<<sealed-marks>>

<<sealed-open>>

<<sealed-destroy>>

<<sealed-for>>

<<sealed-sim-keys>>

<<sealed-tests>>
```
