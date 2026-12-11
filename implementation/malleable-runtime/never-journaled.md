# Inputs a cog never journals

```turtle folio:document
implementation:malleable-runtime\/never-journaled a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "A cell may declare an operation's input fields never journaled. The host replaces each such field with a keyed digest before the call reaches the cog, and holds the value in memory, keyed by the cell, the call and the field. A carried cell's fold reads the call through Views.read, which puts the cell's held values back and is answered by reference under a keyed digest, so the arrival and the read in the journal and its checkpoints hold digests a guess cannot be confirmed against without the host's key, and never the value. The guarantee covers the arrival and the read only: a fold that puts the value in a request, a commit or a reply journals it there. A resume does not read a turn that replied again; it reads the answer of a turn cut off again by its reference. A call whose value this process let go before its turn read it, as when its caller stopped waiting and the watch on it gave up, is refused at once as abandoned, by name. A process that knows nothing of a call, as one started after a crash, parks its turn until the caller asks again under the same id: only a value held under the journaled digest is given, the same value resumes the turn, another is refused by name, and none within the host's reply deadline ends that turn as abandoned, by name, while the cog goes on serving. Once a call to an entry that declares never-journaled fields is answered, every ask under its id is refused by name, whatever it gives and whichever verb it names, and so is an ask to such an entry under any answered id: as answered when its turn replied, since the call happened and its reply is not given again, and as abandoned when the machine ended its turn by name before it replied, so its caller asks again under a new id; no ask confirms a guess. A host not yet handed its key incarnates no cog of a cell that declares such fields: an ask to one waits for the key within its caller's deadline and is refused by name, as not performed, past it, and the cell host, which opens a cog its journal holds only at a seating, refuses every seating of such a cell while it holds no key." ;
    x0k:concerns "malleable-software", "cells", "journal", "privacy", "secrets" ;
    x0k:cites implementation:malleable-runtime\/cell-cogs,
        implementation:malleable-runtime\/views,
        implementation:platform\/cell-carrier,
        implementation:platform\/runtime-answers-withdrawn ;
    x0k:implements architecture:execution-journal ;
    x0k:motivatedBy intent:7ee609d0-cb16-17e5-26d5-dfafb7568227 ;
    folio:tangleCrate "crates/x0k-cell-hosting" ;
    folio:tangleRoot "src/never_journaled.rs" .
```

A cell's cog journals every input it hears before its fold runs
(`x0k:implementation/malleable-runtime/cell-cogs`). That is what lets a
resume replay the cog, and it is also why a credential pasted into a call
the fold then refuses is still kept under the cog root. A cell that takes
input it must never keep declares those fields per operation:

```json
{"verb": "memory.sync_turn", "never_journaled": ["content", "answered"]}
```

A declared field is a top-level field of the operation's input. Its
**digest** is BLAKE3 in keyed mode, under the host's key, of the canonical
CBOR of `[cell, call, field, value]`, spelled `b3k:<hex>`: equal values in
two calls, two fields or two cells digest apart. The key comes from the
node's key custody, x0kd, and the cell host never reads it from disk
("Handing the key to a host"). Every comparison of digests happens in the host,
which holds the key, and no refusal names a digest. **The journal alone
cannot confirm a guess**: a reader of `journal.x0kj` who guesses a held
value cannot compute any digest the journal holds of it without the key. A
host handed no key never digests a held value: an ask to a cell that
declares one waits for the key within its caller's deadline, and is
refused by name past it.

## What it covers

The guarantee covers two places a never-journaled value would otherwise
reach the journal: **the call's arrival and its read**. It holds for a fold
that never puts the value into a request, a commit or a reply: whatever a
fold sends out is journaled as that effect's argument, as every effect is.
The memory cell's `sync_turn` commits its accepted content verbatim
(agent-memory §10), so that content is journaled with the commit and is
outside this guarantee; what covers committed content is the per-entry key
decision (intent `b0b2b906`). A refused credential, which the fold commits
nowhere, never reaches the journal.

A fold's fault does not carry its input into a fault's text. An uncaught
throw is named by its payload's form (`x0k:implementation/plan-vm/machine`,
"Throw and Try"), and a resume out of turn by how it came
(`x0k:implementation/platform/runtime-plan`, "One run"). So a fold that
throws its input spells no held value in the row that records the fault,
in what its caller is told, or in the log of a stopped cog. A few of the
evaluator's own refusals still print the value they refuse, such as a
primitive's unknown name, and a fold that applies a primitive to a held
value can reach one (intent `c57b0194`).

Storage dispatch records a call and its envelope verbatim, so it refuses
a cell that declares any field never journaled, by name, before it
records anything (`x0k:implementation/malleable-runtime/cell-storage-dispatch`).

## What the host does

1. **The host holds the value and the cog hears its digest.** Before a call
   reaches the cog, each declared field the body gives is replaced with
   `{"never_journaled": {"call", "field", "digest"}}`, and the value is held
   in memory on the Haliwell under the cell, the call and the field. The
   arrival row journals the placeholder. A body that already holds anything
   spelled as a placeholder, at any depth, is refused, as is a call whose
   entry no route of the cell enters. Every digest is taken and compared
   before any value is held, so a call refused for one field holds nothing.
2. **The fold reads the call through `Views.read`.** Only a carried cell's
   carrier asks it (`x0k:implementation/platform/cell-carrier`), so a cell
   that is not carried is refused a never-journaled call by name. A call
   that declares reads binds them there as before; one that declares none
   asks a read of the held fields alone (`{"held": [fields]}`), which names
   no set. The views edge puts back the values its own cell holds, and is
   answered **by reference**: the journal records the reference, which
   holds the placeholders, and the answer's keyed digest, never the answer.
   It gives back only the placeholders of the call it was asked with: a
   value the read binds is never taken for one. A read of a call this
   process let go is refused at once, and a read of a value it knows
   nothing of waits for it ("When the value is gone").
3. **A completed turn is never read again.** Its reply is in the journal,
   and a carried cell's admission declares that it rests on its input
   (`x0k:implementation/platform/runtime-evolve`, "The boundary"): its
   receives carry no state, and wherever no call of it is under way it
   holds nothing past the input it was admitted on. A resume that would
   read again what a turn that replied recorded starts the program again
   where it rested instead, at its latest receive, or fresh when the
   journal ends past a reply
   (`x0k:implementation/platform/runtime-recovery`, "Opening"), so the
   turn's held values are never asked for, whether or not a checkpoint
   past it was kept. A turn has replied once its reply's `eff` row is
   written: a crash before the reply's answer row leaves the reply to be
   made again from that row, and the turn is not read again. A turn that
   ends as abandoned keeps the program, and the declaration with it. The
   machine checkpoints a serving cog at its receive once an answer by
   reference stands past its last checkpoint, which only makes the resume
   shorter.
4. **A resume reads by reference.** A turn cut off before its reply is read
   again: the views edge puts the held values back from memory and the
   machine checks the answer's keyed digest. A turn cut off after its
   arrival row and before its first read makes that read now, from the
   placeholders its arrival journaled.

A field's value is let go, written over, at the later of its turn's answer
and its turn's deadline: a turn still running past its caller's deadline
keeps the values it may yet read. Its digests go with it once the turn's
outcome is journaled, and an ask under its id is then refused ("Asking
under an answered id"). A call whose caller stopped
waiting, or whose ask was dropped before it was told the outcome, is
watched for its outcome for twenty of the caller's deadlines, and never for
less than the host's reply deadline, and is let go after that, or at once
when its cog stops. The floor is for a caller that asks with no wait, as
the harness hook asks `memory.sync_turn` with `reply_within_ms` 0: twenty
of its deadlines are no time at all, and its turn, queued behind a busy
cog, would find its values let go and end abandoned, having written
nothing. With the floor its values stay at least as long as a caller that
waited the reply deadline keeps them. A field its turn
already read goes whole. A field it has not read keeps its digest, its
value written over, and the call is marked let go. A value is written
over whenever it is let go or replaced, and the host's key when the host
goes.

## When the value is gone

A crash mid-turn loses the held values with the process. A resume cannot
read the answer of the turn cut off again, nor make the first read of a
turn cut off before it, and the cog does not guess. A first read made on
resume is made by a process that knows nothing of the call, so a first
read and a re-read of a value that process knows nothing of wait alike:

- **it parks.** The read waits for the caller to ask again under the
  same id, at most the host's reply deadline;
- **the journaled digest wins.** A value held under another digest, as one
  asked again before the resume parked holds, is let go, and the read
  waits on;
- **the same value resumes it.** The new ask holds the value again, the read
  is answered, and the turn goes on;
- **another value is refused.** An ask whose field's digest differs from the
  one the cog journaled is refused, naming the call and the field, and the
  read waits on;
- **no ask ends that turn as abandoned, by name.** Past the deadline the
  read answers that the value is gone. On a re-read the machine ends that
  turn (`x0k:implementation/platform/runtime-answers-withdrawn`): an `evolve`
  row answers its caller `{error}` naming the call and that it was
  abandoned (after its writes landed, when any had), its unanswered effects
  are withdrawn, and the cog stands at its receive again and serves the
  calls after it. A first read is refused as abandoned instead, and the
  carrier answers its call with that refusal, as it answers any refused
  read. The turn's outcome stands in the journal, and an ask under the id
  later is refused by name: as abandoned after the `evolve` row, as
  answered after the carrier's reply ("Asking under an answered id").
  Never a silent halt, and never the cog.

A turn whose value this process let go before the turn read it does not
wait. That happens to a call whose caller stopped waiting and whose turn
had not replied within its watch, twenty of the caller's deadlines and at
least the host's reply deadline, or to a turn of a
cog that stopped. The process knows it let the call go, and a caller with
a short deadline could otherwise hold the cog one reply deadline per call,
since the cog takes one turn at a time. The turn's read is refused at once
as abandoned, by name, and the turn ends as one abandoned at its deadline
does. An ask under the id with the same value before the turn reads holds
the value again, and the turn reads it; one with another value is refused
by name. Only a process that knows nothing of a call, as one started after
a crash, parks a read of it, for at most one reply deadline.

## Asking under an answered id

Once the turn of a call to an entry that declares never-journaled fields
is answered, every ask under the call's id is refused by name: one that
gives a held field, one that gives none, and one that names another verb
of the cell. So is an ask to such an entry under any answered id. The
refusal is `NotAsked::Answered`, the same for each of them, in this
process and after a restart. It says that the call happened, and that its
reply is not given again.

A turn the machine ended by name before it replied, with an `evolve` row,
is refused `NotAsked::Abandoned` in its place: its held value was gone at
a re-read, or its fold faulted, and the row answered its caller an error
for a reply. The verdict names `refusal_kind` `abandoned`, beside
`answered` (`x0k:implementation/malleable-runtime/refusal-kinds`), so a
caller that counts an answered call as taken asks again under a new id.
The same refusal answers every such ask. A first read refused as abandoned
is different: the carrier answers its call with the refusal, which is a
reply, so that turn reads as replied and is refused as answered.

A comparison here would answer a wrong guess `diverges` and the right
value the turn's reply. Any local process that can rebuild the call's id
could then settle a guessed secret online, one ask per guess. An ask that
gives no held field, answered, would hand the turn's reply to whoever
holds the id, and so would an ask naming another verb: the machine answers
an id by the reply it recorded. So a re-ask is compared, or joins its
turn, only while its call is unanswered or its turn is parked. A caller
that lost its reply learns that the call is settled, and asks under a new
id. The refusal comes before any digest is taken, so it holds nothing and
leaves nothing behind. A turn whose rows cannot be read counts as
answered.

An ask to an entry that declares no never-journaled field, under an id
whose call entered no such entry either, is not refused here: asked again
under its id, it is given the turn's reply.

The rule for an ask that gives a held field is the operator's choice for
intent `feadeec6`, its option (b): compare held fields only while the turn
is unanswered or parked, and under an answered id refuse the ask by name,
the same refusal whatever the value, with no oracle and no reply leak.
That an ask giving no held field, or naming another verb, is refused too
is the runtime-core seat's inference from "no reply leak".

The machine itself takes an ask under an answered id without looking at
its value (`x0k:implementation/platform/runtime`), since a host stamps a
write's `now`, `from` and `client` afresh each time. These asks are
refused here, before the machine hears them. A dispatch answers the
refusal with status `refused` and `refusal_kind` `answered`
(`x0k:implementation/malleable-runtime/cell-cogs`), so a caller tells a
call that happened from one refused before it ran.

## Declarations

The host reads a cell's declarations from its checked manifest, never from
its raw JSON. `parse_manifest_value` refuses an entry that is not a string,
a field the operation's input schema does not declare at its top level,
and a field named twice (`x0k:implementation/platform/cell-manifest`). The
cog host refuses to incarnate a cell whose manifest does not load
(`x0k:implementation/malleable-runtime/cell-cogs`), so no call is asked of
it and nothing is held. The declarations are read once, when the cell is
incarnated: by the fold entry each route enters, the fields every route
entering it declares, together (`NeverJournaled`, beside the manifest in
`x0k:implementation/platform/cell-manifest`, since the cell host refuses a
seating by it too).

<a name="chunk-never-declared"></a><sub>[`src/never_journaled.rs`](../../crates/x0k-cell-hosting/src/never_journaled.rs) · `#never-declared`</sub>

```rust {#never-declared}
/// The manifest key an operation declares its never-journaled input
/// fields under.
pub const NEVER_JOURNALED: &str = "never_journaled";

/// The input a write states the instant it happened at under.
pub const NOW: &str = x0k_cell_manifest::NOW;

/// Whether the operation `verb` of `manifest` takes the instant it happened
/// at: its input schema names `now` a string, the RFC 3339 instant
/// (`x0k_cell_manifest::takes_now`, which a reader stating a read's instant
/// asks too).
pub fn takes_now(manifest: &Value, verb: &str) -> bool {
    manifest["operations"].as_array()
        .and_then(|operations| operations.iter().find(|operation| operation["verb"] == verb))
        .is_some_and(|operation| x0k_cell_manifest::takes_now(&operation["input_schema"]))
}

/// The reads a carried call is asked with: the set and its keys, whether
/// it is looked up, and the route's narrowings, which the views edge
/// applies less those the call's body reads whole.
pub fn declared_reads_value(reads: &ReadSetDeclaration) -> Value {
    let mut declared = json!({"set": reads.set, "keys": reads.keys});
    if reads.lookup {
        declared["lookup"] = Value::Bool(true);
    }
    if !reads.narrow.is_empty() {
        declared["narrow"] = json!(reads.narrow);
    }
    declared
}
```

## Digests and placeholders

A placeholder names its call, its field and its digest. Only the host makes
one: a body that holds anything spelled like a placeholder, at any depth, is
refused before the cog hears it, so a caller cannot name another call's
held value and have it put back into its own.

<a name="chunk-never-placeholder"></a><sub>[`src/never_journaled.rs`](../../crates/x0k-cell-hosting/src/never_journaled.rs) · `#never-placeholder`</sub>

```rust {#never-placeholder}
/// What the cog hears in the place of the field `field` of the call `call`.
pub fn placeholder(call: &str, field: &str, digest: &str) -> Value {
    json!({NEVER_JOURNALED: {"call": call, "field": field, "digest": digest}})
}

/// The call, field and digest a placeholder names, when `value` is one.
fn placeholder_of(value: &Value) -> Option<(String, String, String)> {
    let named = value.as_object().filter(|fields| fields.len() == 1)?.get(NEVER_JOURNALED)?;
    let text = |name: &str| named[name].as_str().map(str::to_string);
    Some((text("call")?, text("field")?, text("digest")?))
}

/// Whether `value`, or anything inside it, names a placeholder's key: what
/// no caller's body may hold.
fn holds_placeholder(value: &Value) -> bool {
    match value {
        Value::Object(fields) => fields.contains_key(NEVER_JOURNALED) || fields.values().any(holds_placeholder),
        Value::Array(items) => items.iter().any(holds_placeholder),
        _ => false,
    }
}

/// Write over every string `value` holds before it is dropped.
fn wipe(value: &mut Value) {
    match value {
        Value::String(text) => text.zeroize(),
        Value::Array(items) => items.iter_mut().for_each(wipe),
        Value::Object(fields) => fields.values_mut().for_each(wipe),
        _ => {}
    }
}
```

## Held values

A held value is keyed by its cell, its call and its field: one cell's
views edge never gives back another cell's value. Its digest binds the same
three, so equal values in two calls, or two cells, have different digests.
A read of a call this process let go before its turn read it is refused
at once. The mark of a let-go call holds its digests and no value. It goes
when the turn reads, when an ask under the call holds its value again, or
when the call is forgotten; a turn that never reads keeps it for the life
of the process. A field a read was given leaves no mark: the turn has its
value, and its watcher's give-up forgets it whole. A read of a value this
process knows nothing of waits for an ask under its call, at most the
deadline it is given: the process that held the value may be gone, as
after a crash before the turn's first read. The digest the cog journaled
wins, at every wake of the wait: only a value held under it is given, and
one asked again under the call that does not match it is dropped, and the
read waits on.

<a name="chunk-never-held"></a><sub>[`src/never_journaled.rs`](../../crates/x0k-cell-hosting/src/never_journaled.rs) · `#never-held`</sub>

```rust {#never-held}
/// Why a held field could not be given. No text names a digest.
#[derive(Debug, Clone, PartialEq, Eq, thiserror::Error)]
pub enum Unheld {
    /// The call was asked under the same id with another value.
    #[error("never_journaled: the field {field} of the call {call} diverges from the value the cog journaled for it")]
    Diverged { call: String, field: String },
    /// The value was lost, and no ask under the call's id brought it back
    /// in time.
    #[error("never_journaled: the call {call} was abandoned: its field {field} was held only in memory, and its caller did not ask again under {call} within {within:?}")]
    Abandoned { call: String, field: String, within: Duration },
    /// This process let the value go before the call's turn read it.
    #[error("never_journaled: the call {call} was abandoned: its field {field} was held only in memory, and this host let it go before the call's turn read it")]
    LetGo { call: String, field: String },
    /// This host was handed no key to digest held values under.
    #[error("never_journaled: this host was handed no key to digest held inputs under, so it holds none")]
    Unkeyed,
}

/// A held field by its cell, call and field.
type Field = (String, String, String);

/// One field of one call: the digest the cog heard, its value while the
/// host holds it, and whether a read was given the value.
struct Held {
    digest: String,
    value: Option<Value>,
    given: bool,
}

impl Held {
    /// Let go of the value, written over first.
    fn release(&mut self) {
        if let Some(mut value) = self.value.take() {
            wipe(&mut value);
        }
    }
}

/// What a call's values wait for before they go: its turn answered, and its
/// deadline passed.
#[derive(Default, Clone, Copy)]
struct Going {
    answered: bool,
    due: bool,
}

#[derive(Default)]
struct Holding {
    fields: BTreeMap<Field, Held>,
    going: BTreeMap<(String, String), Going>,
    /// The calls whose values this process let go before their turn read
    /// them.
    let_go: BTreeSet<(String, String)>,
}

impl Holding {
    /// Know that the cog journaled `digest` for the field: the journal wins
    /// over a value held under another digest, which is let go.
    fn expect(&mut self, cell: &str, call: &str, field: &str, digest: &str) {
        let standing = self.fields.entry(held_key(cell, call, field))
            .or_insert_with(|| Held { digest: digest.to_string(), value: None, given: false });
        if standing.digest != digest {
            tracing::warn!(cell, call, field, "cell.never_journaled.reask_dropped");
            standing.release();
            standing.digest = digest.to_string();
        }
    }

    /// Forget `call` to `cell` whole, digests and its let-go mark too, its
    /// values written over.
    fn forget(&mut self, cell: &str, call: &str) {
        self.fields.retain(|(holder, asked, _), standing| {
            let kept = holder != cell || asked != call;
            if !kept {
                standing.release();
            }
            kept
        });
        let asked = (cell.to_string(), call.to_string());
        self.going.remove(&asked);
        self.let_go.remove(&asked);
    }
}

/// The never-journaled values a Haliwell holds, by cell, call and field, in
/// memory only, and the keys their digests are taken under. One made by
/// `Default` holds no key until one is handed ([`HeldInputs::hand`]), and
/// refuses to hold anything until then.
#[derive(Default)]
pub struct HeldInputs {
    keys: std::sync::OnceLock<Arc<DigestKeys>>,
    /// Woken when a key is handed, for an ask that waits for one
    /// ([`HeldInputs::keyed_within`]).
    handed: tokio::sync::Notify,
    /// Whether nothing will hand this host a key, as nothing hands a face's
    /// host one: an ask then waits for none.
    no_key_source: bool,
    held: Mutex<Holding>,
    arrived: Condvar,
}

fn held_key(cell: &str, call: &str, field: &str) -> Field {
    (cell.to_string(), call.to_string(), field.to_string())
}

impl HeldInputs {
    /// Held inputs whose digests are taken under `key`, the key this host
    /// was handed when it was made.
    pub fn keyed(key: [u8; 32]) -> HeldInputs {
        let key = zeroize::Zeroizing::new(key);
        HeldInputs { keys: Arc::new(DigestKeys::handed(&key)).into(), handed: tokio::sync::Notify::new(), no_key_source: false,
            held: Mutex::default(), arrived: Condvar::new() }
    }

    /// Held inputs of a host nothing will hand a key: an ask to a cell that
    /// declares never-journaled fields is refused at once. A key handed all
    /// the same is taken.
    pub fn with_no_key_source() -> HeldInputs {
        HeldInputs { no_key_source: true, ..HeldInputs::default() }
    }

    fn lock(&self) -> MutexGuard<'_, Holding> {
        self.held.lock().unwrap_or_else(PoisonError::into_inner)
    }

    fn keyed_hash(&self, purpose: fn(&DigestKeys) -> &[u8; 32], parts: Vec<Datum>) -> Result<String, Unheld> {
        Ok(keyed_hash_under(purpose(self.keys.get().ok_or(Unheld::Unkeyed)?), parts))
    }

    /// The digest of `value` as the field `field` of the call `call` to the
    /// cell `cell`: BLAKE3 in keyed mode, under this host's field-digest
    /// key, of the canonical CBOR of `[cell, call, field, value]`.
    pub fn digest_of(&self, cell: &str, call: &str, field: &str, value: &Value) -> Result<String, Unheld> {
        let text = |text: &str| Datum::Text(text.to_string());
        self.keyed_hash(DigestKeys::fields, vec![text(cell), text(call), text(field), Datum::from_json(value)])
    }

    /// The digest the cell `cell`'s `Views.read` answer is recorded under:
    /// keyed as a held value's is, so a guess at what the answer holds
    /// cannot be confirmed from the journal. `None` with no key.
    pub fn answer_digest(&self, cell: &str, answer: &Datum) -> Option<String> {
        self.keys.get().map(|keys| answer_digest_under(keys, cell, answer))
    }

    /// Hold every field of `values`, each a field of the call `call` to the
    /// cell `cell` with its value and its digest, or none of them: each
    /// digest is compared, under one lock, with what is held or awaited for
    /// its field, and the first that diverges refuses them all, every value
    /// written over. A value held before under the same digest is written
    /// over as it is replaced. Held again, a call let go is no longer marked
    /// so. The placeholder the cog hears for each field, in order.
    pub fn hold_all(&self, cell: &str, call: &str, values: Vec<(String, Value, String)>) -> Result<Vec<(String, Value)>, Unheld> {
        let mut held = self.lock();
        let diverged = values.iter().find(|(field, _, digest)| {
            held.fields.get(&held_key(cell, call, field)).is_some_and(|standing| standing.digest != *digest)
        }).map(|(field, ..)| field.clone());
        if let Some(field) = diverged {
            values.into_iter().for_each(|(_, mut value, _)| wipe(&mut value));
            return Err(Unheld::Diverged { call: call.to_string(), field });
        }
        let mut placed = Vec::new();
        for (field, value, digest) in values {
            let standing = held.fields.entry(held_key(cell, call, &field))
                .or_insert_with(|| Held { digest: digest.clone(), value: None, given: false });
            standing.release();
            standing.value = Some(value);
            placed.push((field.clone(), placeholder(call, &field, &digest)));
        }
        let asked = (cell.to_string(), call.to_string());
        held.going.remove(&asked);
        held.let_go.remove(&asked);
        drop(held);
        self.arrived.notify_all();
        Ok(placed)
    }

    /// [`HeldInputs::hold_all`] of the one field `field`: its placeholder.
    pub fn hold(&self, cell: &str, call: &str, field: &str, value: Value, digest: &str) -> Result<Value, Unheld> {
        let mut placed = self.hold_all(cell, call, vec![(field.to_string(), value, digest.to_string())])?;
        Ok(placed.remove(0).1)
    }

    /// Know that the cog journaled `digest` for the field: the journal wins
    /// over a value held under another digest, which is let go.
    pub fn expect(&self, cell: &str, call: &str, field: &str, digest: &str) {
        self.lock().expect(cell, call, field, digest);
    }

    /// The value of the field `field` of `call` to `cell`, which the cog
    /// journaled as `digest`, first read or read again. A call this process
    /// let go before its turn read it is refused at once, and forgotten.
    /// Otherwise only a value held under `digest` is given: one held under
    /// another digest is let go, and a value not held is waited for at most
    /// `within`, for an ask under `call` to bring it back; past it, the call
    /// is abandoned and forgotten.
    pub fn value(&self, cell: &str, call: &str, field: &str, digest: &str, within: Duration) -> Result<Value, Unheld> {
        let (key, asked) = (held_key(cell, call, field), (cell.to_string(), call.to_string()));
        let deadline = Instant::now() + within;
        let mut held = self.lock();
        let mut parked = false;
        loop {
            if held.let_go.contains(&asked) {
                tracing::warn!(cell, call, field, "cell.never_journaled.let_go_read");
                held.forget(cell, call);
                return Err(Unheld::LetGo { call: call.to_string(), field: field.to_string() });
            }
            match held.fields.get_mut(&key) {
                Some(Held { digest: standing, value: Some(value), given }) if standing.as_str() == digest => {
                    *given = true;
                    if parked {
                        tracing::info!(cell, call, field, "cell.never_journaled.resumed");
                    }
                    return Ok(value.clone());
                }
                Some(standing) if standing.digest == digest => {}
                _ => held.expect(cell, call, field, digest),
            }
            let left = deadline.saturating_duration_since(Instant::now());
            if left.is_zero() {
                tracing::warn!(cell, call, field, ?within, "cell.never_journaled.abandoned");
                held.forget(cell, call);
                return Err(Unheld::Abandoned { call: call.to_string(), field: field.to_string(), within });
            }
            if !parked {
                tracing::warn!(cell, call, field, ?within, "cell.never_journaled.parked");
                parked = true;
            }
            held = self.arrived.wait_timeout(held, left).unwrap_or_else(PoisonError::into_inner).0;
        }
    }

    /// Whether a read waits for, or holds, a field of `call` to `cell`
    /// whose value is gone.
    pub fn awaited(&self, cell: &str, call: &str) -> bool {
        self.lock().fields.iter().any(|((held, asked, _), standing)| held == cell && asked == call && standing.value.is_none())
    }

    /// Whether any value of `call` to `cell` is held.
    pub fn holds_value(&self, cell: &str, call: &str) -> bool {
        self.lock().fields.iter().any(|((held, asked, _), standing)| held == cell && asked == call && standing.value.is_some())
    }

    /// Whether anything of `call` to `cell`, a value or a digest, is held.
    pub fn knows(&self, cell: &str, call: &str) -> bool {
        self.lock().fields.keys().any(|(held, asked, _)| held == cell && asked == call)
    }

    /// Forget `call` to `cell` whole, digests too, its values written over:
    /// its turn's outcome is journaled, and an ask under it is compared
    /// with the journal from here on.
    pub fn forget(&self, cell: &str, call: &str) {
        self.lock().forget(cell, call);
    }

    /// Let `call` to `cell` go while its turn may still read it. A field a
    /// read was given goes whole. One no read was given keeps its digest,
    /// its value written over, and the call is marked let go: a read of it
    /// is refused at once, an ask under it with another value diverges,
    /// and one with the same value holds it again.
    pub fn let_go(&self, cell: &str, call: &str) {
        let mut held = self.lock();
        let mut unread = false;
        held.fields.retain(|(holder, asked, _), standing| {
            if holder != cell || asked != call {
                return true;
            }
            standing.release();
            unread |= !standing.given;
            !standing.given
        });
        let asked = (cell.to_string(), call.to_string());
        held.going.remove(&asked);
        if unread {
            held.let_go.insert(asked);
        }
        drop(held);
        self.arrived.notify_all();
    }

    /// Mark what `call` to `cell` waits for to go: its turn `answered`, or
    /// its deadline passed. Once both hold, it is forgotten.
    fn going(&self, cell: &str, call: &str, answered: bool) {
        let mut held = self.lock();
        let going = held.going.entry((cell.to_string(), call.to_string())).or_default();
        if answered { going.answered = true } else { going.due = true }
        let gone = going.answered && going.due;
        drop(held);
        if gone {
            self.forget(cell, call);
        }
    }

    /// Know that the turn of `call` to `cell` is answered and its outcome
    /// journaled.
    pub fn answered(&self, cell: &str, call: &str) {
        self.going(cell, call, true);
    }

    /// Let `call` to `cell` go at the later of its turn's answer and
    /// `within`, its deadline: a turn still running past its deadline keeps
    /// its values, which it may yet read.
    pub fn let_go_after(self: &Arc<Self>, cell: &str, call: &str, within: Duration) {
        let (held, cell, call) = (Arc::clone(self), cell.to_string(), call.to_string());
        tokio::spawn(async move {
            tokio::time::sleep(within).await;
            held.going(&cell, &call, false);
        });
    }
}
```

## Asking with held fields

The host's ask paths (`asked_of_cog` and `asked_incarnated`, in
`x0k:implementation/malleable-runtime/cell-cogs`) call this before the cog
hears the call. A cell that declares never-journaled fields is held to its
declarations by the entry a call enters: the fields are the union of what
every route entering that entry declares, and an entry no route enters is
refused. Under an answered id, an ask to an entry that declares fields,
or any ask under the id of a call that entered one, is refused whether or
not it gives a held field, before any digest is taken ("Asking under an
answered id"). Every digest is taken first, and
all are compared and held under one lock, so a call refused for one field
holds nothing, even while another ask under its id is held. The ask path
settles the call it held fields for with its turn's outcome
(`HeldCall::settled`). A held call dropped unsettled, as when its caller's
future is dropped mid-ask, is watched as one that timed out, so its values
go with its turn's outcome and its deadline all the same. The host stamps its own `now`
first (`host-clock.md`): `now` is never a held field, and a digest never
depends on the caller's clock.

<a name="chunk-never-asked"></a><sub>[`src/never_journaled.rs`](../../crates/x0k-cell-hosting/src/never_journaled.rs) · `#never-asked`</sub>

```rust {#never-asked}
/// The read a call to the cell `cell`, which declares `declared`, is
/// asked with, the fields the routes entering `entry` declare never
/// journaled replaced in `fields` by their placeholders and held in `held`
/// under `call`: the route's declared reads `reads`, or a read of the held
/// fields alone, or `None` when the call reads nothing. Why the call is
/// refused: its body holds a placeholder, no route enters `entry`, the cell
/// is not carried, the caller supplied a read the fields would bypass,
/// `call` is already answered or abandoned and its reply withheld ([`withheld`]), or a
/// field diverges from what is held or awaited under `call`.
#[allow(clippy::too_many_arguments)]
pub async fn held_asked(held: &Arc<HeldInputs>, host: &CellHost, cell: &str, declared: &NeverJournaled, entry: &str,
    call: &str, reads: Option<Value>, carried: bool, within: Duration, fields: &mut Map<String, Value>)
    -> Result<(Option<Value>, HeldCall), NotAsked> {
    if !declared.any() {
        return Ok((reads, HeldCall(None)));
    }
    if fields.values().any(holds_placeholder) {
        return Err(NotAsked::Forged { entry: entry.to_string() });
    }
    let entering = declared.entering(entry).ok_or_else(|| NotAsked::NoRoute { entry: entry.to_string() })?;
    let given: Vec<String> = entering.iter().filter(|field| fields.get(*field).is_some_and(|value| !value.is_null())).cloned().collect();
    if !given.is_empty() {
        if !carried {
            return Err(NotAsked::NotCarried { entry: entry.to_string() });
        }
        let keys = match reads.as_ref().and_then(|reads| reads.get("keys")) { Some(Value::Array(keys)) => keys.clone(), _ => Vec::new() };
        if let Some(key) = keys.iter().filter_map(Value::as_str).find(|key| fields.get(*key).is_some_and(|value| !value.is_null())) {
            return Err(NotAsked::ReadSupplied { entry: entry.to_string(), key: key.to_string() });
        }
    }
    if let Some(refused) = withheld(host, declared, entry, call).await {
        return Err(refused);
    }
    if given.is_empty() {
        return Ok((reads, HeldCall(None)));
    }
    let digests = given.iter().map(|field| Ok((field.clone(), held.digest_of(cell, call, field, &fields[field])?)))
        .collect::<Result<Vec<_>, Unheld>>()?;
    let values = digests.into_iter().map(|(field, digest)| {
        let value = fields.remove(&field).unwrap_or_default();
        (field, value, digest)
    }).collect();
    let placed = held.hold_all(cell, call, values)?;
    held.let_go_after(cell, call, within);
    let watched = Watched { held: Arc::clone(held), turns: host.turns(), cell: cell.to_string(), call: call.to_string(), within };
    let names: Vec<String> = placed.iter().map(|(field, _)| field.clone()).collect();
    fields.extend(placed);
    Ok((Some(reads.unwrap_or_else(|| json!({"held": names}))), HeldCall(Some(watched))))
}

/// Why a call with held fields is not asked.
#[derive(Debug, thiserror::Error)]
pub enum NotAsked {
    /// The body holds a placeholder, which only the host makes.
    #[error("{entry}: a body may not hold a never_journaled placeholder")]
    Forged { entry: String },
    /// The cell declares never-journaled fields and no route enters the
    /// entry, so its fields cannot be told.
    #[error("{entry}: the cell declares never_journaled inputs, and no route enters {entry}")]
    NoRoute { entry: String },
    /// The cell is not carried, so nothing gives the values back.
    #[error("{entry} declares never_journaled inputs, and only a carried cell's reads give them back")]
    NotCarried { entry: String },
    /// The caller supplied a read key, which skips the carrier's read.
    #[error("{entry} holds never_journaled inputs, so its caller may not supply its read {key}")]
    ReadSupplied { entry: String, key: String },
    /// The call's turn is answered and its reply withheld: nothing the ask
    /// gives is compared, and the same refusal answers every such ask.
    #[error("{entry}: the call {call} is already answered, and its reply is withheld: the call happened, and an ask under its id is not given its reply again; ask under a new id")]
    Answered { entry: String, call: String },
    /// The call's turn was ended by name before it replied: nothing the ask
    /// gives is compared, and the same refusal answers every such ask.
    #[error("{entry}: the call {call} was abandoned: the machine ended its turn by name before it replied, and an ask under its id is not answered; ask under a new id")]
    Abandoned { entry: String, call: String },
    /// A field diverges from what the cog journaled under the call.
    #[error(transparent)]
    Unheld(#[from] Unheld),
}

/// How many deadlines a call whose caller stopped waiting is watched for
/// its outcome before it is let go regardless.
/// The host's reply deadline for a parked or watched never-journaled ask.
pub const REPLY_DEADLINE: Duration = Duration::from_secs(30);

const WATCHED_DEADLINES: u32 = 20;

/// How long a call whose caller stopped waiting after `within` is watched
/// for its outcome before it is let go: [`WATCHED_DEADLINES`] of its
/// deadlines, and never less than the host's reply deadline, so a caller
/// that asked with no wait leaves its turn as long to read its values as
/// one that waited. The one bound on how long this process keeps a call
/// whose caller is gone.
fn watched_for(within: Duration) -> Duration {
    within.saturating_mul(WATCHED_DEADLINES).max(REPLY_DEADLINE)
}

/// The call an ask held fields for, until its caller is told its turn's
/// outcome ([`HeldCall::settled`]). One dropped untold, as when its
/// caller's future is dropped mid-ask, is watched as one that timed out.
/// One that held nothing does nothing.
#[must_use = "a held call is settled with its turn's outcome"]
pub struct HeldCall(Option<Watched>);

/// A call whose fields are held, and what reads its turn back.
struct Watched {
    held: Arc<HeldInputs>,
    turns: Turns,
    cell: String,
    call: String,
    within: Duration,
}

impl HeldCall {
    /// Know that the call was answered, its outcome journaled, unless it
    /// timed out: one that timed out is watched ([`Watched::watch`]).
    pub fn settled<T>(mut self, asked: &Result<T, CellHostRefused>) {
        let Some(watched) = self.0.take() else { return };
        match asked {
            Err(CellHostRefused::TimedOut { .. }) => watched.watch(),
            _ => watched.held.answered(&watched.cell, &watched.call),
        }
    }
}

impl Drop for HeldCall {
    fn drop(&mut self) {
        if let Some(watched) = self.0.take() {
            watched.watch();
        }
    }
}

impl Watched {
    /// Watch the call [`WATCHED_DEADLINES`] times across its window
    /// ([`watched_for`]), until the journal reads its turn back. A cog that stops, a host
    /// stopped, a turn withdrawn or one never answered in that time is let
    /// go regardless ([`HeldInputs::let_go`]), so a read its turn makes
    /// after is refused at once; so is one dropped where no runtime runs to
    /// watch it.
    fn watch(self) {
        let Ok(runtime) = tokio::runtime::Handle::try_current() else {
            return self.held.let_go(&self.cell, &self.call);
        };
        runtime.spawn(async move {
            let Watched { held, turns, cell, call, within } = self;
            let each = watched_for(within) / WATCHED_DEADLINES;
            for _ in 0..WATCHED_DEADLINES {
                tokio::time::sleep(each).await;
                if !held.knows(&cell, &call) {
                    return;
                }
                match turns.turn(&call).await {
                    Ok(Some(_)) => return held.answered(&cell, &call),
                    Ok(None) => continue,
                    Err(_) => break,
                }
            }
            held.let_go(&cell, &call);
        });
    }
}
```

Whether an ask is refused as answered is read from the journal, since the
reply it would be given is there. The turn of the call's id is read once
per ask to a cell that declares any never-journaled field: a lookup the
machine answers from memory while the id is unanswered, and a read of the
turn's rows once it is. An answered turn's first row is its arrival. The
machine hears an input from outside as `{from, arg}`, and the `arg` names
the entry its call was asked. So an ask naming one verb under the id of a
call that named another is judged by both entries. The same rows say how
the turn ended: an `evolve` row among them ended it by name before it
replied, and the ask is refused as abandoned.

<a name="chunk-never-answered"></a><sub>[`src/never_journaled.rs`](../../crates/x0k-cell-hosting/src/never_journaled.rs) · `#never-answered`</sub>

```rust {#never-answered}
/// Why an ask to `entry` under `call` is refused as settled, when it is:
/// the turn of `call` is answered, or its rows cannot be read, and `entry`,
/// or the entry the answered call was asked, is one `declared` withholds
/// the reply of ([`NeverJournaled::withholds`]). A turn an `evolve` row
/// ended is refused as abandoned, any other as answered.
pub async fn withheld(host: &CellHost, declared: &NeverJournaled, entry: &str, call: &str) -> Option<NotAsked> {
    let (asked, under) = (entry.to_string(), call.to_string());
    match host.turn(call).await {
        Ok(Some(rows)) if declared.withholds(entry) || asked_entry(&rows).is_some_and(|asked| declared.withholds(&asked)) =>
            Some(match ended_by_name(&rows) {
                true => NotAsked::Abandoned { entry: asked, call: under },
                false => NotAsked::Answered { entry: asked, call: under },
            }),
        Err(CellHostRefused::TurnUnreadable { .. }) => Some(NotAsked::Answered { entry: asked, call: under }),
        Ok(_) | Err(_) => None,
    }
}

/// Whether an `evolve` row ended the turn `rows` by name before it replied.
fn ended_by_name(rows: &[(Position, Row)]) -> bool {
    rows.iter().any(|(_, row)| matches!(row.body, Body::Evolve(_)))
}

/// The entry the turn `rows` answered was asked: what the `arg` of its
/// arrival, `{from, arg}`, names.
fn asked_entry(rows: &[(Position, Row)]) -> Option<String> {
    fn field<'a>(datum: &'a Datum, name: &str) -> Option<&'a Datum> {
        match datum {
            Datum::Map(fields) => fields.get(name),
            _ => None,
        }
    }
    rows.iter().find_map(|(_, row)| match &row.body {
        Body::Input(InputBody::Arrival { value, .. }) => match field(field(value, "arg")?, "entry")? {
            Datum::Text(entry) => Some(entry.clone()),
            _ => None,
        },
        _ => None,
    })
}
```

## Giving the values back

A views edge wrapped in `RestoringViews` answers every operation as it did.
For a cell that declares never-journaled fields, its `Views.read` puts the
cell's held values back into the call it answers, and answers a read of held
fields alone itself. It restores a key of the answered call's body only
where the call it was asked holds the same placeholder at that key: a value
the read binds from the cell's views, spelled like a placeholder, is left as
it is, so it can neither name another call's value nor let it go. Its reference is the inner edge's, or the request for a
read of held fields alone: either holds the placeholders, never the values.
It records its answer under a keyed digest (`answer_digest`), since the
answer holds the values: the machine records that digest, and checks a
re-read against it, in the place of its own unkeyed one
(`x0k:implementation/platform/runtime-answers-withdrawn`). Its declared
shape is the inner edge's, with only `set` and `keys` made optional and
`held` added, for a read of held fields alone, and the cursor made optional
in its answer.

<a name="chunk-never-views"></a><sub>[`src/never_journaled.rs`](../../crates/x0k-cell-hosting/src/never_journaled.rs) · `#never-views`</sub>

```rust {#never-views}
/// A carried cell's views edge, its `Views.read` answered with the cell's
/// held fields given back when `restores`.
pub struct RestoringViews<V> {
    inner: V,
    cell: String,
    held: Arc<HeldInputs>,
    /// The keys its reads' answers are digested under, taken from `held`
    /// when it was made; `None` when it gives nothing back.
    keys: Option<Arc<DigestKeys>>,
    within: Duration,
}

impl<V: EdgeHandler> RestoringViews<V> {
    /// `inner`, the cell `cell`'s views edge, giving back the values `held`
    /// holds for it when `restores`, a lost one waited for at most
    /// `within`. One that restores takes `held`'s keys now, so a host with
    /// none makes none.
    pub fn over(inner: V, cell: &str, held: Arc<HeldInputs>, restores: bool, within: Duration) -> Result<RestoringViews<V>, NotIncarnated> {
        let keys = if restores { Some(held.keys.get().cloned().ok_or_else(|| NotIncarnated { cell: cell.to_string() })?) } else { None };
        Ok(RestoringViews { inner, cell: cell.to_string(), held, keys, within })
    }

    /// Whether it gives the cell's held values back.
    fn restores(&self) -> bool {
        self.keys.is_some()
    }

    /// What a read that could not give a value back answers: on a re-read,
    /// an abandoned value is gone (`NotSent`), so the machine ends its turn
    /// by name and the cog goes on
    /// (`x0k:implementation/platform/runtime-answers-withdrawn`); otherwise
    /// a refusal, which the carrier answers its call with.
    fn unheld(unheld: Unheld, again: bool) -> AttemptResult {
        match (unheld, again) {
            (abandoned @ (Unheld::Abandoned { .. } | Unheld::LetGo { .. }), true) => AttemptResult::NotSent(abandoned.to_string()),
            (unheld, _) => AttemptResult::Failed(EdgeFailure::Refused(unheld.to_string())),
        }
    }

    /// The call `call` a read answers, each placeholder that `asked`, the
    /// call the read was asked with, holds at the same key replaced by the
    /// value this cell holds under it: a value the read bound is never
    /// taken for a placeholder.
    fn restored(&self, call: &Value, asked: &Value) -> Result<Value, Unheld> {
        let mut call = call.clone();
        if let Some(Value::Object(body)) = call.get_mut("body") {
            for (key, value) in body.iter_mut() {
                if asked["body"].get(key.as_str()) != Some(&*value) {
                    continue;
                }
                if let Some((called, field, digest)) = placeholder_of(value) {
                    *value = self.held.value(&self.cell, &called, &field, &digest, self.within)?;
                }
            }
        }
        Ok(call)
    }

    /// `outcome`, the call a returned answer binds given back the values of
    /// `asked`, the call the read was asked with.
    fn restoring(&self, outcome: AttemptResult, asked: &Value, again: bool) -> AttemptResult {
        let AttemptResult::Returned(answer) = &outcome else { return outcome };
        let Ok(mut answer) = answer.to_json() else { return outcome };
        let Some(call) = answer.get("call").filter(|call| !call.is_null()) else { return outcome };
        match self.restored(call, asked) {
            Ok(call) => {
                answer["call"] = call;
                AttemptResult::Returned(Datum::from_json(&answer))
            }
            Err(unheld) => Self::unheld(unheld, again),
        }
    }

    /// A read of held fields alone, which names no set: the request asked
    /// with, when this is one.
    fn held_alone(&self, tag: &Tag, request: &Datum) -> Option<Value> {
        let request = request.to_json().ok()?;
        (self.restores() && tag.op.0 == READ && request.get("set").is_none()).then_some(request)
    }

    fn answered_alone(&self, request: &Value, again: bool) -> AttemptResult {
        match self.restored(&request["call"], &request["call"]) {
            Ok(call) => AttemptResult::Returned(Datum::from_json(&json!({"call": call}))),
            Err(unheld) => Self::unheld(unheld, again),
        }
    }
}

/// `spelled`, a struct's shape, with each field of `names` made optional.
fn optional(spelled: Datum, names: &[&str]) -> Datum {
    let Datum::Map(mut spelled) = spelled else { return spelled };
    if let Some(Datum::Map(fields)) = spelled.get_mut("fields") {
        for name in names {
            if let Some(Datum::Map(field)) = fields.get_mut(*name) {
                field.insert("presence".to_string(), Datum::Text("optional".to_string()));
            }
        }
    }
    Datum::Map(spelled)
}

impl<V: EdgeHandler> EdgeHandler for RestoringViews<V> {
    fn perform(&self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> AttemptResult {
        self.performed(effect, attempt, tag, arg).0
    }

    fn performed(&self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> (AttemptResult, Option<Datum>) {
        if let Some(request) = self.held_alone(tag, arg) {
            return (self.answered_alone(&request, false), Some(Datum::from_json(&json!({"reference": {"request": request}}))));
        }
        let (outcome, recorded) = self.inner.performed(effect, attempt, tag, arg);
        match self.restores() && tag.op.0 == READ {
            true => {
                let asked = arg.to_json().map(|request| request["call"].clone()).unwrap_or_default();
                (self.restoring(outcome, &asked, false), recorded)
            }
            false => (outcome, recorded),
        }
    }

    fn reread(&self, effect: &EffectName, attempt: Position, tag: &Tag, reference: &Datum) -> AttemptResult {
        let request = reference.to_json().ok().map(|reference| reference["request"].clone()).unwrap_or_default();
        if let Some(request) = self.held_alone(tag, &Datum::from_json(&request)) {
            return self.answered_alone(&request, true);
        }
        let outcome = self.inner.reread(effect, attempt, tag, reference);
        match self.restores() && tag.op.0 == READ {
            true => self.restoring(outcome, &request["call"], true),
            false => outcome,
        }
    }

    /// A read's answer holds the cell's values, so its digest is keyed.
    fn answer_digest(&self, tag: &Tag, answer: &Datum) -> Option<String> {
        match &self.keys {
            Some(keys) if tag.op.0 == READ => Some(answer_digest_under(keys, &self.cell, answer)),
            _ => self.inner.answer_digest(tag, answer),
        }
    }

    fn probe(&self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> Probed {
        self.inner.probe(effect, attempt, tag, arg)
    }

    fn cancel(&self, effect: &EffectName, attempt: Position, tag: &Tag) {
        self.inner.cancel(effect, attempt, tag)
    }

    fn scopes(&self) -> ArgumentScopes {
        self.inner.scopes()
    }

    fn places(&self, operation: &OperationId) -> ArgumentPlaces {
        self.inner.places(operation)
    }

    /// The inner edge's shapes; for a cell that holds fields, a read may
    /// name no set or keys and name its held fields, and answer no cursor.
    fn shapes(&self, operation: &OperationId) -> DeclaredShapes {
        let mut shapes = self.inner.shapes(operation);
        if self.restores() && operation.op() == READ {
            shapes.arg = shapes.arg.map(|arg| spell::with_optional(optional(arg, &["set", "keys"]), "held", spell::list(spell::text())));
            shapes.answer = shapes.answer.map(|answer| optional(answer, &["cursor"]));
        }
        shapes
    }

    fn declared(&self, operation: &OperationId) -> Option<Declaration> {
        self.inner.declared(operation)
    }
}
```

A carried cell's views edge is wrapped at every cog incarnation, and gives values
back only when its checked manifest declares a never-journaled field, waiting for a
lost one at most the host's reply deadline.

<a name="chunk-never-restoring"></a><sub>[`src/never_journaled.rs`](../../crates/x0k-cell-hosting/src/never_journaled.rs) · `#never-restoring`</sub>

```rust {#never-restoring}
/// `views`, the views edge of the carried cell `cell`, which declares
/// `declared`, incarnated on `haliwell`.
pub(crate) fn restoring<V: EdgeHandler>(haliwell: &Haliwell, cell: &str, declared: &NeverJournaled, views: V)
    -> Result<RestoringViews<V>, NotIncarnated> {
    RestoringViews::over(views, cell, Arc::clone(&haliwell.held_inputs), declared.any(), REPLY_DEADLINE)
}

/// Whether `haliwell` holds the never-journaled key, as the cell host it
/// starts asks at each seating.
pub(crate) fn never_key(haliwell: &Haliwell) -> x0k_cell_cog::host::NeverJournaledKey {
    let held = Arc::clone(&haliwell.held_inputs);
    Arc::new(move || held.holds_key())
}

```

## Handing the key to a host

The key is the node's. x0kd holds the node's key custody, and derives the
node's never-journaled key from its node identity key, the secret half of
its node id, with BLAKE3 `derive_key` under a context of its own
(`never_journaled_key`). A host derives one key per purpose from the key it
is handed, each under its own context: one for field digests, one for
answer digests (`DigestKeys`). So two nodes digest one value apart, and neither digest
kind is taken under the other's key.

The key is stable for the node's life, and it has to be: every digest a
cog journaled was taken under it. Under another key, every ask again under
an answered id would diverge, and every parked turn would end as abandoned.
A key change is therefore a journal migration, not a configuration edit,
and nothing here rotates the key. A host keeps a **key-check value** beside
its cogs' journal, derived from the key under a context of its own, never
the key: the first key a host over that root is handed writes it, and a
key whose value differs is refused by name, in this process or a later
one. So a node whose identity was recovered under a new node identity key,
which recovery makes, is told that its key changed rather than finding out
at its first re-read.

The key is only as secret as the node identity key it is derived from. On
a trusted-enrolled node other than iOS, macOS included, that key is a
plaintext file in the identity's storage under `~/.0k` (`x0k-identity`,
the trusted identity's `iroh_secret_key`), beside the cell journals: a copy
of `~/.0k` lets anyone derive the key, and confirm a guess against any
digest a journal holds. Serving the key on the execution host's session
alone keeps it from processes that cannot read that file; it protects
nothing from a process running as the same user, which can read the file
itself.

Where the key goes:

1. **The execution host asks x0kd for it.** As x0k-haliwell starts
   watching its reach, before x0kd's owner is found, it asks
   `host/digest_key` with no deadline
   (`x0k:implementation/platform/haliwell-process`). The ask goes over its
   live session to x0kd, opening one as any call does. x0kd answers that
   operation only on the execution host's conveyed session; no other
   connection to x0kd is served it. It answers once its identity is
   unlocked. An ask made before then is answered as the unlock runs, within
   one round-trip of it, and is never asked again on a timer. The answer
   also wakes the host's reach watcher, since x0kd's owner answers by then,
   so a cell whose incarnation waits for x0kd's owner is seated at once.
2. **x0kd keys its own host** where it keeps its cells' cogs itself, with no
   execution host beside it, as its identity unlocks.

Both come from one custody, `key_once_unlocked` in x0kd's
`node_digest_key`. It derives the key at once from an unlocked identity,
and otherwise when the next unlock runs. Every unlock path passes the
core's `after_unlock` step with its identity already unlocked. That step
first counts the unlock (`unlocks`, in `x0k-operations`), so the unlock
itself wakes a waiter for the key.
3. **An embedded host supplies its own,** to its constructor
   (`Haliwell::under_keyed`, `Haliwell::under_supplied`), or hands it once
   it has one (`Haliwell::hand_key`).
4. **A face process holds none.** The faces' dispatch registers the
   process's host with no key source (`register_cogs_with_no_key_source`,
   `Haliwell::under_with_no_key_source`): nothing hands it a key, so a
   never-journaled call on a face's own host is refused by name at once,
   and never waits for a key.

A host takes one key (`Haliwell::hand_key`). The same key handed again
changes nothing; another is refused by name, and the host keeps the first.
Until a key is handed, the host incarnates and resumes no cog of a cell
that declares a never-journaled field, whatever verb is asked. The cell
host holds whether the key is held (`never_key`, `HeldInputs::holds_key`),
and every seating is given the cell's declaration and refused
`NotIncarnated` without the key
(`x0k:implementation/platform/cell-cog-host`). A carried cell's
incarnation asks the cell host the same (`may_seat`) before its seed is
kept, its services are offered or its fence moves. Its cog journaled digests under
the key, and a resume reads by reference again under it: a host without
the key would record a read's answer under a digest no keyed host matches,
or stop the cog where a keyed one recorded it.

So the ask waits for the key, as a read waits for a lost value ("When the
value is gone"). Both ask paths (`asked_of_cog` and `asked_incarnated`, in
`x0k:implementation/malleable-runtime/cell-cogs`) let go of the host's
incarnation lock and wait on the key's notification (`keyed_within`), at
most what is left of the caller's deadline: its `reply_within_ms` or
`within_ms`, at most thirty seconds, and thirty seconds for a call one cog
asks of another through its roster. Other cells are incarnated meanwhile.
A host with no key source, a face's, waits for none: its call is refused
at once, and the refusal says the host has no key source, so a caller
reads that no wait would have keyed it.
Once the key is handed, the ask incarnates the cell and its turn is given
what is left of the deadline. Past the deadline the call is refused by
name, as not performed: nothing ran, the cog's journal is not touched, and
asking again may answer once the host is keyed. A turn a crash left parked
waits too; the first call after the key incarnates the cell and the turn
resumes.

The cell host opens a cog its journal holds only when the cog's cell is
seated, once the cell's edges are mounted
(`x0k:implementation/platform/cell-cog-host`), and a host with no key seats
no cell that declares never-journaled fields, whoever asks it to. So the execution host, which starts its kept
sessions as it starts and is keyed only as x0kd unlocks, never resumes such
a cog unkeyed; its cut-off turn resumes after the key, by reference under
it. A restoring views edge takes
the host's keys when the cog is incarnated (`RestoringViews::over`), so
the answer of every read it gives values back to is digested under the
key, never the unkeyed digest. A host keeps its key for its life, across
x0kd's lock: x0kd locked answers no key, and takes none back from a host
that holds one. The key never enters a journal, a checkpoint, a log, or
any cell's reply or verdict; the one reply that carries it is x0kd's answer to
`host/digest_key`, on the execution host's session. The host keeps only
the keys it derives from it, in memory, written over (`zeroize`) when they
go, and no text names any of them. The copies a hand-off makes in passing,
the answer's frame and its decoding, a value moved on the stack, are not
written over: what is wiped is what a host keeps.

The process's host is registered by `register_cogs_under(cells_root, key)`
(`x0k:implementation/malleable-runtime/repl-cell`), which
`serve_cells_keyed(core, cells_root, key, manifests)` makes and the core is
hosted on (`x0k:implementation/malleable-runtime/cell-cogs`); `serve_cells`
is the same call with no key. The first registration holds, and a later
registration's key is handed to it, never dropped. A suite that serves a
cell declaring never-journaled fields hands the fixed test key
(`cell_host_stand::held_test_key`), behind `test-support`; no production
build holds it:

```rust
serve_cells_keyed(&core, cells, Some(held_test_key()), [manifest]).await;
```

The derivation is two `derive_key` steps. The node's key never leaves key
custody and the host; the purpose keys never leave the host.

<a name="chunk-never-key-derived"></a><sub>[`src/never_journaled.rs`](../../crates/x0k-cell-hosting/src/never_journaled.rs) · `#never-key-derived`</sub>

```rust {#never-key-derived}
/// The context x0kd derives the node's never-journaled key under.
const NODE_KEY: &str = "x0k never-journaled: the node's digest key, from its node identity key";

/// The context a host derives its field-digest key under.
const FIELD_DIGESTS: &str = "x0k never-journaled: field digests";

/// The context a host derives its answer-digest key under.
const ANSWER_DIGESTS: &str = "x0k never-journaled: answer digests";

/// The node's never-journaled key, derived from `identity`, the secret half
/// of its node identity key. Stable for the node's life: a change is a
/// journal migration.
pub fn never_journaled_key(identity: &[u8; 32]) -> [u8; 32] {
    blake3::derive_key(NODE_KEY, identity)
}

/// The keys a host takes its digests under, one per purpose, each derived
/// from the key it was handed; written over when they go.
pub struct DigestKeys {
    fields: [u8; 32],
    answers: [u8; 32],
}

impl DigestKeys {
    pub fn handed(key: &[u8; 32]) -> DigestKeys {
        DigestKeys { fields: blake3::derive_key(FIELD_DIGESTS, key), answers: blake3::derive_key(ANSWER_DIGESTS, key) }
    }

    pub fn fields(&self) -> &[u8; 32] {
        &self.fields
    }

    pub fn answers(&self) -> &[u8; 32] {
        &self.answers
    }
}

/// BLAKE3 in keyed mode under `key` of the canonical CBOR of `parts`,
/// spelled `b3k:<hex>`.
fn keyed_hash_under(key: &[u8; 32], parts: Vec<Datum>) -> String {
    format!("b3k:{}", blake3::keyed_hash(key, &Datum::List(parts).to_cbor()).to_hex())
}

/// The digest the cell `cell`'s `Views.read` answer `answer` is recorded
/// under, taken under `keys`' answer-digest key.
fn answer_digest_under(keys: &DigestKeys, cell: &str, answer: &Datum) -> String {
    keyed_hash_under(keys.answers(), vec![Datum::Text("views.read".into()), Datum::Text(cell.to_string()), answer.clone()])
}

impl Drop for DigestKeys {
    fn drop(&mut self) {
        self.fields.zeroize();
        self.answers.zeroize();
    }
}
```

A host takes the first key it is handed. A second compares by the key it
derives, in constant time, so the raw key is never kept past the call that
hands it. The
key-check value a host keeps beside its cogs' journal is derived under a
context of its own, so the file names neither the key nor a key a digest
is taken under; it is written once, by the first key handed over that
root, and only compared after, in constant time.

<a name="chunk-never-key-handed"></a><sub>[`src/never_journaled.rs`](../../crates/x0k-cell-hosting/src/never_journaled.rs) · `#never-key-handed`</sub>

```rust {#never-key-handed}
/// The context a host derives the key-check value it keeps beside its cogs'
/// journal under.
const KEY_CHECK: &str = "x0k never-journaled: the key-check value a host keeps beside its journals";

/// The file under a host's cog root that holds its key-check value.
pub const KEY_CHECK_FILE: &str = "never-journaled.key-check";

/// Why a host refused the key it was handed. No text names a key or a
/// key-check value.
#[derive(Debug, Clone, PartialEq, Eq, thiserror::Error)]
pub enum KeyRefused {
    /// This host holds another key, handed it first.
    #[error("never_journaled: this host was handed another digest key before, and keeps it: a key change is a journal migration")]
    Another,
    /// The journals under the cog root were digested under another key.
    #[error("never_journaled: the cog journals under {root} hold digests taken under another digest key, so this host takes none: a key change is a journal migration")]
    Journaled { root: String },
    /// The key-check value under the cog root could not be read or kept.
    #[error("never_journaled: the key-check value under {root} could not be read or kept ({why}), so this host takes no digest key")]
    Unchecked { root: String, why: String },
}

/// Stand `key` against the key-check value kept under `root`, a host's cog
/// root: kept there by the first key handed, and a key whose value differs
/// refused by name.
pub fn checked_under(root: &std::path::Path, key: &[u8; 32]) -> Result<(), KeyRefused> {
    let check = blake3::Hash::from(blake3::derive_key(KEY_CHECK, key));
    let kept = root.join(KEY_CHECK_FILE);
    let unchecked = |why: std::io::Error| KeyRefused::Unchecked { root: root.display().to_string(), why: why.to_string() };
    let created = std::fs::create_dir_all(root).and_then(|()| std::fs::OpenOptions::new().write(true).create_new(true).open(&kept));
    match created {
        Ok(mut file) => return std::io::Write::write_all(&mut file, check.to_hex().as_bytes()).and_then(|()| file.sync_all()).map_err(unchecked),
        Err(exists) if exists.kind() == std::io::ErrorKind::AlreadyExists => {}
        Err(other) => return Err(unchecked(other)),
    }
    match blake3::Hash::from_hex(std::fs::read_to_string(&kept).map_err(unchecked)?.trim()) {
        Ok(held) if held == check => Ok(()),
        _ => Err(KeyRefused::Journaled { root: root.display().to_string() }),
    }
}

/// Why a host incarnates no cog of a cell. The text names no key.
#[derive(Debug, Clone, PartialEq, Eq, thiserror::Error)]
#[error("never_journaled: the cell {cell} declares never_journaled inputs, and this host was handed no key to digest them under, so it incarnates and resumes no cog of it until it is")]
pub struct NotIncarnated {
    pub cell: String,
}

impl HeldInputs {
    /// Whether this host holds a key: what its cell host seats a cell that
    /// declares never-journaled fields under
    /// (`x0k:implementation/platform/cell-cog-host`), since every digest its
    /// cog journals, and every read it answers again, is taken under the key.
    pub fn holds_key(&self) -> bool {
        self.keys.get().is_some()
    }

    /// Whether anything hands this host a key: false for a face's host
    /// ([`HeldInputs::with_no_key_source`]), whose ask waits for none.
    pub fn has_key_source(&self) -> bool {
        !self.no_key_source
    }

    /// Hand this host `key`, the node's never-journaled key, to digest held
    /// inputs under. The first key handed holds: the same key again changes
    /// nothing, and another is refused. Every ask waiting for a key is woken.
    pub fn hand(&self, key: &[u8; 32]) -> Result<(), KeyRefused> {
        let handed = match self.keys.set(Arc::new(DigestKeys::handed(key))) {
            Ok(()) => Ok(()),
            Err(offered) => match self.keys.get() {
                Some(held) if blake3::Hash::from(held.fields) == blake3::Hash::from(offered.fields) => Ok(()),
                _ => Err(KeyRefused::Another),
            },
        };
        if handed.is_ok() {
            self.handed.notify_waiters();
        }
        handed
    }

    /// Whether this host holds a key, waiting at most `within` for one to
    /// be handed; at once on a host with no key source.
    pub async fn keyed_within(&self, within: Duration) -> bool {
        if self.no_key_source {
            return self.keys.get().is_some();
        }
        let handed = self.handed.notified();
        tokio::pin!(handed);
        // Enabled before the key is looked at, so a key handed in between still wakes it.
        handed.as_mut().enable();
        if self.keys.get().is_some() {
            return true;
        }
        let _ = tokio::time::timeout(within, handed).await;
        self.keys.get().is_some()
    }
}
```

<a name="chunk-never-test-key"></a><sub>[`src/never_journaled.rs`](../../crates/x0k-cell-hosting/src/never_journaled.rs) · `#never-test-key` · assembles [never-key-derived](#chunk-never-key-derived) · [never-key-handed](#chunk-never-key-handed)</sub>

```rust {#never-test-key}
<<never-key-derived>>

<<never-key-handed>>

/// The key a cell suite hands its process host (`serve_cells_keyed`), so its
/// cells' never-journaled calls are answered. Fixed and public, so only a
/// test build holds it.
#[cfg(any(test, feature = "test-support"))]
pub fn held_test_key() -> [u8; 32] {
    [0x7e; 32]
}

/// The keys a host derives from `key`, one per purpose, for a suite that
/// looks for them where none may be. Only a test build holds it.
#[cfg(any(test, feature = "test-support"))]
pub fn purpose_keys_of(key: &[u8; 32]) -> [[u8; 32]; 2] {
    let keys = DigestKeys::handed(key);
    [keys.fields, keys.answers]
}
```

Four claims hold for the key itself. Two nodes digest one value apart,
and one node digests it alike each time its key is derived. Field and
answer digests are taken under keys of their own. A host handed its key
late digests as one made with it, and refuses another. A host over a root
whose journals were digested under one key refuses another by name, in a
later process too, and takes no digest under it.

<a name="chunk-never-key-tests"></a><sub>[`src/never_journaled.rs`](../../crates/x0k-cell-hosting/src/never_journaled.rs) · `#never-key-tests`</sub>

```rust {#never-key-tests}
#[cfg(test)]
mod handed_key {
    use serde_json::json;

    use super::{never_journaled_key, DigestKeys, HeldInputs, KeyRefused, Unheld, KEY_CHECK_FILE};
    use crate::operations::haliwell::Haliwell;

    /// Two nodes' identity keys.
    const ALICE: [u8; 32] = [0xa1; 32];
    const BOB: [u8; 32] = [0xb0; 32];

    fn digest(held: &HeldInputs) -> Result<String, Unheld> {
        held.digest_of("memory", "c1", "content", &json!("sk-canary-ae89f2d8"))
    }

    #[test]
    fn two_nodes_digest_one_value_apart_and_a_node_digests_it_alike_each_time() {
        let alice = digest(&HeldInputs::keyed(never_journaled_key(&ALICE))).expect("keyed");
        assert_ne!(alice, digest(&HeldInputs::keyed(never_journaled_key(&BOB))).expect("keyed"), "two nodes' digests of one value differ");
        assert_eq!(alice, digest(&HeldInputs::keyed(never_journaled_key(&ALICE))).expect("keyed"),
            "a node's key is derived alike each time, so an ask again matches its journal");
    }

    #[test]
    fn field_and_answer_digests_are_taken_under_keys_of_their_own() {
        let keys = DigestKeys::handed(&never_journaled_key(&ALICE));
        assert_ne!(keys.fields(), keys.answers(), "one key per purpose");
        assert!(keys.fields() != &never_journaled_key(&ALICE) && keys.answers() != &never_journaled_key(&ALICE), "neither is the handed key");
    }

    #[test]
    fn a_host_handed_its_key_late_digests_as_one_made_with_it_and_refuses_another() {
        let held = HeldInputs::default();
        assert_eq!(digest(&held), Err(Unheld::Unkeyed), "with none handed, a digest is refused by name");
        held.hand(&never_journaled_key(&ALICE)).expect("the first key is taken");
        let made_with_it = digest(&HeldInputs::keyed(never_journaled_key(&ALICE))).expect("keyed");
        assert_eq!(digest(&held), Ok(made_with_it.clone()), "handed late, it digests as a host made with the key");
        assert_eq!(held.hand(&never_journaled_key(&ALICE)), Ok(()), "the same key again changes nothing");
        assert_eq!(held.hand(&never_journaled_key(&BOB)), Err(KeyRefused::Another), "another key is refused");
        assert_eq!(digest(&held), Ok(made_with_it), "and the first is kept");
        let refused = KeyRefused::Another.to_string();
        for key in [never_journaled_key(&ALICE), never_journaled_key(&BOB)] {
            assert!(!refused.contains(&blake3::Hash::from(key).to_hex().to_string()), "the refusal names no key: {refused}");
        }
    }

    #[test]
    fn a_root_digested_under_one_key_refuses_another_by_name_in_a_later_process_and_digests_nothing_under_it() {
        let root = tempfile::tempdir().expect("a scratch root");
        let (alice, bob) = (never_journaled_key(&ALICE), never_journaled_key(&BOB));
        Haliwell::under(root.path()).hand_key(alice).expect("the root's first key is taken");
        let kept = root.path().join("cogs").join(KEY_CHECK_FILE);
        let check = std::fs::read(&kept).expect("the key-check value is kept beside the cogs' journal");
        let later = Haliwell::under(root.path());
        let refused = later.hand_key(bob).expect_err("another key over the same root is refused");
        assert!(matches!(&refused, KeyRefused::Journaled { root: named } if named.contains(&root.path().display().to_string())),
            "refused by name, naming the root: {refused}");
        assert_eq!(digest(&later.held_inputs), Err(Unheld::Unkeyed), "the host takes no digest under the refused key");
        assert_eq!(std::fs::read(&kept).expect("still kept"), check, "the kept value is the first key's");
        let said = refused.to_string();
        for named in [alice, bob].map(|key| blake3::Hash::from(key).to_hex().to_string()).into_iter()
            .chain([String::from_utf8_lossy(&check).to_string()]) {
            assert!(!said.contains(&named), "the refusal names no key and no key-check value: {said}");
        }
        assert!(!check.windows(64).any(|window| [alice, bob].iter().any(|key| window == blake3::Hash::from(*key).to_hex().as_bytes())),
            "the kept value is no key");
        assert_eq!(Haliwell::under(root.path()).hand_key(alice), Ok(()), "the root's own key is taken again by a later host");
    }
}
```

The proof is a carried cell whose one verb declares its `content` never
journaled, served on a scratch node the way a cell suite serves its cells.
Its fold is a carried test cell's, done with `{}` whatever it is asked
(`cell_host_stand::carried_fold`). A node served keyed answers the call, and no
byte under its cogs' directory holds the value; one served by
`serve_cells` refuses it once its deadline passes, as not performed,
naming the call and the missing key. A cell
whose declaration does not load, a field its input schema lacks or an
entry that is not a string, is refused by name before its cog is
incarnated, and nothing of the call is journaled. A process holds the
first host registered in it, with that registration's key and cells root
(`Haliwell::host_process_under`), so each claim that serves a node runs in
a process of its own, which its test starts: run in one process, two keyed
claims would race to register, and the loser's cog would journal under the
winner's root.

<a name="chunk-never-faces-tests"></a><sub>`../x0k-cell-faces/tests/never_journaled.rs` · `#never-faces-tests`</sub>

```rust {#never-faces-tests file="../x0k-cell-faces/tests/never_journaled.rs"}
//! A cell that declares a field never journaled, served on a scratch node as
//! a cell suite serves its cells: answered on a host handed a key, refused by
//! name on one handed none
//! (`corpora/x0k/implementation/malleable-runtime/never-journaled.md`).
use std::path::{Path, PathBuf};

use serde_json::{json, Value};
use x0k_operations::operations::cell_dispatch::{dispatch_verb_with, HostServices};
use x0k_operations::operations::cell_host_stand::{carried_fold, held_test_key, serve_cells, serve_cells_keyed, CellHostStand};
use x0k_operations::{x0k, SessionConfig};
use x0k_types::operations::CellDispatchVerb;

const CELL: &str = "keeper";

/// What the fixture's never-journaled field is given.
const CANARY: &str = "sk-canary-91c776d8-never-journaled";

/// A scratch node serving the fixture cell.
struct Node {
    core: x0k,
    root: tempfile::TempDir,
    _stand: CellHostStand,
}

/// The fixture cell under `root`, carried from a fold that is done with
/// `{}`: its verb `keeper.keep` declares `never_journaled`, `["content"]`
/// for the cell as it ships.
fn written(root: &Path, never_journaled: &Value) -> PathBuf {
    std::fs::create_dir_all(root.join("roster")).expect("a roster");
    std::fs::create_dir_all(root.join("programs/by-name")).expect("a programs root");
    std::fs::write(root.join(format!("programs/by-name/{CELL}.seed")), carried_fold(&[])).expect("the seed is written");
    let manifest = json!({ "view": CELL, "cog": { "seed": CELL },
        "binding": { "slot": format!("{CELL}.surface"), "surface": { "kind": "seed", "name": CELL }, "source": {},
            "intents": [{ "kind": format!("{CELL}.keep"), "action": { "action": "fold", "entry": "keep" } }] },
        "services": [], "operations": [{ "verb": format!("{CELL}.keep"), "side_effect": "non_idempotent",
            "description": "fixture", "never_journaled": never_journaled, "input_schema": { "type": "object",
                "properties": { "content": { "type": "string" } }, "additionalProperties": true } }] });
    let path = root.join(format!("roster/{CELL}.json"));
    std::fs::write(&path, manifest.to_string()).expect("the manifest is written");
    path
}

/// A scratch node serving the fixture cell, which declares
/// `never_journaled`, its process host handed `key`: through
/// `serve_cells_keyed` with a key, through `serve_cells` with none.
async fn node(key: Option<[u8; 32]>, never_journaled: Value) -> Node {
    let root = tempfile::tempdir().expect("a scratch root");
    let profile = root.path().join("profile");
    let config = SessionConfig::new_isolated(profile.join("session")).with_entry_store_dir(profile.clone()).with_network(false);
    let log = config.session_log_db();
    std::fs::create_dir_all(log.parent().expect("the log's directory")).expect("the profile's directory");
    let stand = CellHostStand::host(&log, &profile.join("storage"), None).await.expect("the owner starts");
    let core = stand.scratch_node(config).await.expect("a scratch node");
    let (manifest, cells) = (written(root.path(), &never_journaled), root.path().join("cells"));
    match key {
        Some(key) => serve_cells_keyed(&core, &cells, Some(key), [manifest]).await,
        None => serve_cells(&core, &cells, [manifest]).await,
    }
    Node { core, root, _stand: stand }
}

impl Node {
    /// Ask `keeper.keep` with `content`, its caller waiting at most
    /// `within_ms` when it says: the dispatch's verdict, or why it was
    /// refused.
    async fn dispatched(&self, content: &str, within_ms: Option<u64>) -> anyhow::Result<Value> {
        let root = self.root.path();
        let asked = json!({ "manifest_path": root.join(format!("roster/{CELL}.json")), "program_root": root.join("programs"),
            "journal_root": root.join("cells"), "verb": format!("{CELL}.keep"), "reply_within_ms": within_ms,
            "body_json": json!({ "content": content }).to_string() });
        let reply = dispatch_verb_with(&self.core, CellDispatchVerb { request_json: asked.to_string() }, &HostServices::mounted()).await?;
        Ok(serde_json::from_str(&reply.result_json)?)
    }

    /// Ask `keeper.keep` with `content`, and give its verdict.
    async fn keep(&self, content: &str, within_ms: Option<u64>) -> Value {
        self.dispatched(content, within_ms).await.expect("dispatched")
    }

    /// Every file under the cogs' directory, the journal and its
    /// checkpoints among them.
    fn cog_files(&self) -> Vec<PathBuf> {
        fn files(dir: &Path, into: &mut Vec<PathBuf>) {
            for entry in std::fs::read_dir(dir).into_iter().flatten().flatten() {
                let path = entry.path();
                if path.is_dir() { files(&path, into) } else { into.push(path) }
            }
        }
        let mut found = Vec::new();
        files(&self.root.path().join("cells/cogs"), &mut found);
        found
    }

    /// Whether any of `files` holds `text`.
    fn any_holds(files: &[PathBuf], text: &str) -> bool {
        files.iter().filter_map(|path| std::fs::read(path).ok())
            .any(|bytes| bytes.windows(text.len()).any(|window| window == text.as_bytes()))
    }

    /// Whether any file under the cogs' directory holds `text`, once the cog
    /// journaled there.
    fn journaled(&self, text: &str) -> bool {
        let found = self.cog_files();
        assert!(!found.is_empty(), "the cog journaled under the cells root");
        Self::any_holds(&found, text)
    }
}

/// Run this binary's ignored test `name` in a process of its own, so the
/// host it serves is the first registered there.
fn in_a_process_of_its_own(name: &str) {
    let ran = std::process::Command::new(std::env::current_exe().expect("this test binary"))
        .args(["--exact", name, "--ignored", "--nocapture"])
        .output().expect("the test binary runs");
    assert!(ran.status.success() && String::from_utf8_lossy(&ran.stdout).contains("1 passed"),
        "the claim holds in a process of its own: {}\n{}", String::from_utf8_lossy(&ran.stdout), String::from_utf8_lossy(&ran.stderr));
}

#[test]
fn a_cell_declaring_a_field_never_journaled_is_answered_on_a_host_served_keyed() {
    in_a_process_of_its_own("answered_on_a_host_served_keyed_in_a_process_of_its_own");
}

#[tokio::test(flavor = "multi_thread", worker_threads = 4)]
#[ignore = "run by a_cell_declaring_a_field_never_journaled_is_answered_on_a_host_served_keyed, in a process whose first host is this one"]
async fn answered_on_a_host_served_keyed_in_a_process_of_its_own() {
    let node = node(Some(held_test_key()), json!(["content"])).await;
    let verdict = node.keep(CANARY, None).await;
    assert!(verdict["status"] == "dispatched" && verdict["value"]["error"].is_null(), "the call is answered: {verdict}");
    assert!(!node.journaled(CANARY), "no journal byte holds the never-journaled value");
}

#[test]
fn a_cell_declaring_a_field_never_journaled_is_refused_by_name_on_a_host_served_with_no_key() {
    in_a_process_of_its_own("refused_on_a_host_served_with_no_key_in_a_process_of_its_own");
}

#[tokio::test(flavor = "multi_thread", worker_threads = 4)]
#[ignore = "run by a_cell_declaring_a_field_never_journaled_is_refused_by_name_on_a_host_served_with_no_key, in a process whose first host is unkeyed"]
async fn refused_on_a_host_served_with_no_key_in_a_process_of_its_own() {
    let node = node(None, json!(["content"])).await;
    let asked = std::time::Instant::now();
    let verdict = node.keep(CANARY, Some(2_000)).await;
    assert!(verdict["status"] == "refused" && verdict["refusal_kind"] == "not-performed"
        && verdict["refusal"].as_str().is_some_and(|why| why.contains("keeper.keep") && why.contains("handed no key")),
        "refused as not performed, naming the call and the missing key: {verdict}");
    assert!(asked.elapsed() >= std::time::Duration::from_secs(2), "refused only once its caller's deadline passed: {:?}", asked.elapsed());
}

#[test]
fn a_cell_whose_never_journaled_declaration_does_not_load_is_refused_by_name_and_holds_nothing() {
    in_a_process_of_its_own("not_loading_refused_in_a_process_of_its_own");
}

/// The process's host is the first node's, served keyed with a declaration
/// that loads: a cog incarnated for either case would journal under its root.
#[tokio::test(flavor = "multi_thread", worker_threads = 4)]
#[ignore = "run by a_cell_whose_never_journaled_declaration_does_not_load_is_refused_by_name_and_holds_nothing, in a process whose first host is its own"]
async fn not_loading_refused_in_a_process_of_its_own() {
    let host = node(Some(held_test_key()), json!(["content"])).await;
    for (declared, why) in [(json!(["contnet"]), "contnet"), (json!([7]), "a string")] {
        let node = node(Some(held_test_key()), declared).await;
        let refused = node.dispatched(CANARY, None).await.expect_err("a cell whose manifest does not load is refused");
        let refused = format!("{refused:#}");
        assert!(refused.contains(CELL) && refused.contains("manifest does not load") && refused.contains(why), "{refused}");
        assert!(!Node::any_holds(&host.cog_files(), CANARY) && !Node::any_holds(&node.cog_files(), CANARY),
            "nothing of the call is journaled, under the process host's root or the node's");
    }
}
```

## The proofs

The fixture is the memory cell's own declarations, beside one verb,
`memory.open`, that declares none. Its cell is carried by a fold that
answers `{}` whatever it is asked, so nothing it answers holds an input,
and its other edges answer nothing it does not need.

<a name="chunk-never-tests"></a><sub>[`src/never_journaled.rs`](../../crates/x0k-cell-hosting/src/never_journaled.rs) · `#never-tests` · assembles [never-tests-finished](#chunk-never-tests-finished) · [never-tests-first-read](#chunk-never-tests-first-read) · [never-tests-let-go](#chunk-never-tests-let-go) · [never-tests-faulted](#chunk-never-tests-faulted)</sub>

```rust {#never-tests}
#[cfg(test)]
mod tests {
    use std::collections::BTreeMap;
    use std::path::Path;

    use x0k_cell_cog::carrier::{facts_install, fold_install, COUNT, ROW, VIEWS};
    use x0k_runtime::install::Install;
    use x0k_runtime::row::{Body, InputBody};
    use x0k_runtime_native::InputClass;

    use crate::operations::cell_cogs::carried::carried_fold;
    use crate::operations::views_edge::answered_by_reference;

    use super::*;

    const CELL: &str = "memory";
    const CANARY: &str = "sk-canary-7ee609d0-never-journaled";

    /// The key the fixture's host is handed.
    const KEY: [u8; 32] = [9; 32];

    /// A value's digest as the field `field` of the call `call` to the
    /// memory cell, under the fixture's key.
    fn digest(call: &str, field: &str, value: &str) -> String {
        HeldInputs::keyed(KEY).digest_of(CELL, call, field, &json!(value)).expect("a keyed host digests")
    }

    /// A value's BLAKE3 with no key: what a reader of the journal could
    /// compute from a guess.
    fn unkeyed(value: &Value) -> String {
        blake3::hash(&Datum::from_json(value).to_cbor()).to_hex().to_string()
    }

    /// The memory cell's operations, with the fields each declares never
    /// journaled: `memory.open` declares none.
    fn manifest() -> Value {
        let operation = |verb: &str, fields: &[&str]| json!({"verb": verb, "side_effect": "non_idempotent",
            "description": verb, "input_schema": {"type": "object",
                "properties": fields.iter().map(|field| (field.to_string(), json!({"type": "string"}))).collect::<Map<_, _>>()},
            NEVER_JOURNALED: fields});
        let route = |verb: &str| json!({"kind": verb, "action": {"action": "fold", "entry": verb.rsplit('.').next()}});
        let verbs = [("memory.sync_turn", &["content", "answered"][..]), ("memory.memo", &["content"][..]),
            ("memory.tool", &["arguments"][..]), ("memory.join", &["tail"][..]), ("memory.open", &[][..])];
        json!({"view": CELL, "operations": verbs.iter().map(|(verb, fields)| operation(verb, fields)).collect::<Vec<_>>(),
            "binding": {"slot": "memory.surface", "surface": {"kind": "seed", "name": CELL}, "source": {},
                "intents": verbs.iter().map(|(verb, _)| route(verb)).collect::<Vec<_>>()}})
    }

    /// What `manifest` declares never journaled, once it loads.
    fn declared_by(manifest: Value) -> NeverJournaled {
        NeverJournaled::of(&x0k_cell_manifest::parse_manifest_value(manifest).expect("the manifest loads"))
    }

    /// The fold's requests, each answered `{}` after `after`; a request
    /// left without an answer by a crash happened not at all.
    struct Requests(Option<Duration>);

    impl EdgeHandler for Requests {
        fn perform(&self, _: &EffectName, _: Position, _: &Tag, _: &Datum) -> AttemptResult {
            if let Some(after) = self.0 {
                std::thread::sleep(after);
            }
            AttemptResult::Returned(Datum::from_json(&json!({})))
        }

        fn probe(&self, _: &EffectName, _: Position, _: &Tag, _: &Datum) -> Probed {
            Probed::NotHappened("a request is answered or never made".into())
        }
    }

    /// An edge the fixture's calls never reach.
    struct Unreached;

    impl EdgeHandler for Unreached {
        fn perform(&self, _: &EffectName, _: Position, tag: &Tag, _: &Datum) -> AttemptResult {
            AttemptResult::Failed(EdgeFailure::Refused(format!("{} is not reached", tag.op.0)))
        }
    }

    fn edges(held: &Arc<HeldInputs>, within: Duration, requests: Option<Duration>) -> BTreeMap<String, Arc<dyn EdgeHandler>> {
        BTreeMap::from([
            ("fold:memory".to_string(), Arc::new(Requests(requests)) as Arc<dyn EdgeHandler>),
            ("facts:memory".to_string(), Arc::new(Unreached)),
            ("views:memory".to_string(), Arc::new(RestoringViews::over(Unreached, CELL, Arc::clone(held), true, within).expect("a keyed host restores"))),
        ])
    }

    fn installs() -> Vec<Install> {
        let read = x0k_cell_cog::edge_install(x0k_plan::signature::SHARED_NAMER, VIEWS,
            &[(READ, answered_by_reference()), (ROW, Declaration::read()), (COUNT, Declaration::read())], "views:memory");
        vec![fold_install("fold:memory"), facts_install("facts:memory"), read]
    }

    async fn started(dir: &Path, held: &Arc<HeldInputs>, within: Duration, requests: Option<Duration>, seed: &[u8]) -> CellHost {
        let host = CellHost::start(dir, edges(held, within, requests)).await.expect("the host starts");
        host.seat_carried(CELL, seed, &Default::default(), installs()).await.expect("incarnated");
        host
    }

    /// Why a fixture call was not answered.
    #[derive(Debug, thiserror::Error)]
    enum Unanswered {
        #[error(transparent)]
        Asked(#[from] NotAsked),
        #[error(transparent)]
        Host(#[from] CellHostRefused),
    }

    /// Ask the cell `verb` with `body` under `call`, as the host's ask paths
    /// do: its never-journaled fields held, and the held call settled with
    /// its turn's outcome.
    async fn ask(host: &CellHost, held: &Arc<HeldInputs>, verb: &str, call: &str, mut body: Value, within: Duration)
        -> Result<Value, Unanswered> {
        let entry = verb.rsplit('.').next().expect("a verb has an entry");
        let fields = body.as_object_mut().expect("a body is an object");
        let (reads, holding) = held_asked(held, host, CELL, &declared_by(manifest()), entry, call, None, true, within, fields).await?;
        let asked = match reads {
            Some(reads) => host.input_reading(CELL, call, entry, Datum::from_json(&body), Datum::from_json(&reads),
                InputClass::Write, within).await,
            None => host.input(CELL, call, entry, Datum::from_json(&body), InputClass::Write, within).await,
        };
        holding.settled(&asked);
        Ok(asked?.to_json().expect("an answer in json"))
    }

    /// Every byte under the cog root's journal and its checkpoints.
    fn journaled(dir: &Path) -> Vec<(String, Vec<u8>)> {
        let mut files = vec![dir.join("journal.x0kj")];
        if let Ok(kept) = std::fs::read_dir(dir.join("journal.x0kj.checkpoints")) {
            files.extend(kept.filter_map(|entry| entry.ok()).map(|entry| entry.path()));
        }
        files.into_iter().filter_map(|path| Some((path.display().to_string(), std::fs::read(&path).ok()?))).collect()
    }

    fn holds(bytes: &[u8], text: &str) -> bool {
        bytes.windows(text.len()).any(|window| window == text.as_bytes())
    }

    async fn until(what: &str, mut holds: impl FnMut() -> bool) {
        for _ in 0..200 {
            if holds() {
                return;
            }
            tokio::time::sleep(Duration::from_millis(50)).await;
        }
        panic!("{what} never came to hold");
    }

    /// The rows the journal holds of the turn of `call`, spelled out, once
    /// it is answered: where its outcome is read, since an ask under its id
    /// that gives a held field is refused.
    async fn outcome(host: &CellHost, call: &str) -> String {
        for _ in 0..200 {
            if let Some(turn) = host.turn(call).await.expect("the journal reads") {
                return format!("{turn:?}");
            }
            tokio::time::sleep(Duration::from_millis(50)).await;
        }
        panic!("the turn of {call} is never answered");
    }

    #[test]
    fn the_memory_cells_declarations_are_read_per_operation_and_by_entry() {
        let manifest = manifest();
        let checked = x0k_cell_manifest::parse_manifest_value(manifest.clone()).expect("the memory cell's manifest loads");
        assert_eq!(never_journaled_of(&checked, "memory.sync_turn"), ["content", "answered"]);
        assert_eq!(never_journaled_of(&checked, "memory.memo"), ["content"]);
        assert_eq!(never_journaled_of(&checked, "memory.tool"), ["arguments"]);
        assert_eq!(never_journaled_of(&checked, "memory.join"), ["tail"]);
        assert!(never_journaled_of(&checked, "memory.other").is_empty());
        let declared = NeverJournaled::of(&checked);
        assert!(declared.any());
        let mut aliased = manifest.clone();
        aliased["binding"]["intents"].as_array_mut().expect("routes")
            .push(json!({"kind": "memory.join", "action": {"action": "fold", "entry": "tool"}}));
        assert_eq!(declared_by(aliased).entering("tool"), Some(&["arguments".to_string(), "tail".to_string()][..]),
            "every route entering an entry declares its fields together");
        assert_eq!(declared.entering("nowhere"), None);
        let operation: x0k_cell_manifest::CellOperation =
            serde_json::from_value(manifest["operations"][0].clone()).expect("an operation parses");
        assert_eq!(operation.never_journaled, ["content", "answered"]);
        assert_eq!(HeldInputs::default().digest_of(CELL, "c", "content", &json!(CANARY)), Err(Unheld::Unkeyed),
            "a host handed no key digests nothing");
        assert_ne!(digest("c1", "content", CANARY), digest("c2", "content", CANARY), "the digest binds its call");
        assert_ne!(digest("c1", "content", CANARY), digest("c1", "answered", CANARY), "and its field");
    }

    #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
    async fn a_held_field_is_journaled_as_its_digest_and_never_as_its_value() {
        let root = tempfile::tempdir().expect("a scratch root");
        let dir = root.path().join("cogs");
        let held = Arc::new(HeldInputs::keyed(KEY));
        let host = started(&dir, &held, Duration::from_secs(20), None, &carried_fold(&[])).await;
        let answered = format!("{CANARY}-answered");
        let body = json!({"content": CANARY, "answered": answered});
        assert_eq!(ask(&host, &held, "memory.sync_turn", "t1", body.clone(), Duration::from_secs(30)).await.expect("answered"), json!({}));
        let refused = ask(&host, &held, "memory.sync_turn", "t1", body.clone(), Duration::from_secs(30)).await
            .expect_err("the same value under the answered id, in this process").to_string();
        assert!(refused.contains("t1") && refused.contains("already answered"), "{refused}");
        until("a checkpoint past the turn", || journaled(&dir).len() > 1).await;
        host.stop().await;
        let files = journaled(&dir);
        for (file, bytes) in &files {
            assert!(!holds(bytes, CANARY), "{file} holds the never-journaled value");
        }
        let journal = &files[0].1;
        assert!(holds(journal, &digest("t1", "content", CANARY)) && holds(journal, &digest("t1", "answered", &answered)),
            "the journal holds each field's keyed digest");
        // A guess at the read's answer, digested as anyone could without the key, is in no file; only the keyed digest is.
        let guess = Datum::from_json(&json!({"call": {"entry": "sync_turn", "body": body.clone()}}));
        let unkeyed_answer = format!("b3:{}", blake3::hash(&guess.to_cbor()).to_hex());
        for (file, bytes) in &files {
            assert!(!holds(bytes, &unkeyed(&json!(CANARY))) && !holds(bytes, &unkeyed_answer),
                "{file} holds a digest a guess could confirm");
        }
        assert!(holds(journal, &held.answer_digest(CELL, &guess).expect("keyed")), "the read's answer is recorded under its keyed digest");

        // After a restart, the right value and a wrong guess under the answered id are refused alike: no ask confirms a guess.
        let held = Arc::new(HeldInputs::keyed(KEY));
        let host = started(&dir, &held, Duration::from_secs(20), None, &carried_fold(&[])).await;
        let right = ask(&host, &held, "memory.sync_turn", "t1", body, Duration::from_secs(30)).await
            .expect_err("the same value under the answered id").to_string();
        let guess = ask(&host, &held, "memory.sync_turn", "t1", json!({"content": CANARY, "answered": "another"}),
            Duration::from_secs(30)).await.expect_err("another value under the answered id").to_string();
        assert_eq!(right, guess, "the right value and a wrong guess get the same refusal");
        assert!(right.contains("t1") && right.contains("already answered") && !right.contains("diverges") && !right.contains("b3k:"),
            "{right}");
        assert!(!held.knows(CELL, "t1"), "a refused re-ask leaves nothing held");
        host.stop().await;
    }

    /// While a call is unanswered, an ask under its id is compared, field by
    /// field, with the digests the cog heard for it, as a parked read knows
    /// them: one that diverges in a field is refused by name, and holds none
    /// of its fields.
    #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
    async fn an_unanswered_call_refused_for_one_field_holds_none_of_them() {
        let root = tempfile::tempdir().expect("a scratch root");
        let held = Arc::new(HeldInputs::keyed(KEY));
        let host = started(&root.path().join("cogs"), &held, Duration::from_secs(20), None, &carried_fold(&[])).await;
        held.expect(CELL, "u1", "content", &digest("u1", "content", CANARY));
        let refused = ask(&host, &held, "memory.sync_turn", "u1", json!({"answered": "mine", "content": "another"}),
            Duration::from_secs(5)).await.expect_err("another value for a field the cog heard").to_string();
        assert!(refused.contains("diverges") && refused.contains("content") && refused.contains("u1") && !refused.contains("b3k:"),
            "{refused}");
        assert!(!held.holds_value(CELL, "u1"), "a call refused for one field holds none of them");
        host.stop().await;
    }

    /// Under an answered id, an ask to a verb that declares held fields is
    /// refused as answered whether or not it gives one, and the refusal is
    /// the same for both: the call happened, and its reply is not given
    /// again.
    #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
    async fn under_an_answered_id_an_ask_giving_no_held_field_is_refused_as_one_giving_one_is() {
        let root = tempfile::tempdir().expect("a scratch root");
        let held = Arc::new(HeldInputs::keyed(KEY));
        let host = started(&root.path().join("cogs"), &held, Duration::from_secs(20), None, &carried_fold(&[])).await;
        assert_eq!(ask(&host, &held, "memory.memo", "w1", json!({"content": CANARY}), Duration::from_secs(30)).await.expect("answered"),
            json!({}));
        let bare = ask(&host, &held, "memory.memo", "w1", json!({}), Duration::from_secs(30)).await
            .expect_err("an ask under the answered id that gives no held field").to_string();
        let giving = ask(&host, &held, "memory.memo", "w1", json!({"content": CANARY}), Duration::from_secs(30)).await
            .expect_err("an ask under the answered id that gives one").to_string();
        assert_eq!(bare, giving, "the same refusal whether or not the ask gives a held field");
        assert!(bare.contains("w1") && bare.contains("already answered") && bare.contains("reply is withheld"), "{bare}");
        host.stop().await;
    }

    /// An ask to a verb that declares no held field is refused as answered
    /// under the id of a call that gave one, since the machine would answer
    /// it that call's reply. Under the id of a call to a verb that declares
    /// none, it is answered as any call is.
    #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
    async fn a_verb_holding_nothing_is_answered_again_only_under_an_id_whose_call_held_nothing() {
        let root = tempfile::tempdir().expect("a scratch root");
        let held = Arc::new(HeldInputs::keyed(KEY));
        let host = started(&root.path().join("cogs"), &held, Duration::from_secs(20), None, &carried_fold(&[])).await;
        assert_eq!(ask(&host, &held, "memory.memo", "v1", json!({"content": CANARY}), Duration::from_secs(30)).await.expect("answered"),
            json!({}));
        let switched = ask(&host, &held, "memory.open", "v1", json!({}), Duration::from_secs(30)).await
            .expect_err("another verb under the id of a call that gave a held field").to_string();
        assert!(switched.contains("v1") && switched.contains("already answered"), "{switched}");
        assert_eq!(ask(&host, &held, "memory.open", "o1", json!({}), Duration::from_secs(30)).await.expect("answered"), json!({}));
        assert_eq!(ask(&host, &held, "memory.open", "o1", json!({}), Duration::from_secs(30)).await
            .expect("asked again under its answered id, a verb holding nothing is answered"), json!({}));
        host.stop().await;
    }

    /// While a call's turn is under way, an ask under its id that gives no
    /// held field joins the turn, and is answered its reply.
    #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
    async fn an_ask_under_the_id_of_a_turn_under_way_joins_it() {
        let root = tempfile::tempdir().expect("a scratch root");
        let held = Arc::new(HeldInputs::keyed(KEY));
        let fold = carried_fold(&[("hang", json!({}))]);
        let host = started(&root.path().join("cogs"), &held, Duration::from_secs(20), Some(Duration::from_millis(600)), &fold).await;
        let (first, joined) = tokio::join!(
            ask(&host, &held, "memory.memo", "j1", json!({"content": CANARY}), Duration::from_secs(30)),
            async {
                tokio::time::sleep(Duration::from_millis(200)).await;
                ask(&host, &held, "memory.memo", "j1", json!({}), Duration::from_secs(30)).await
            });
        assert_eq!(first.expect("answered"), json!({}));
        assert_eq!(joined.expect("an ask under the id while its turn is under way joins it"), json!({}));
        host.stop().await;
    }

    /// A views edge that gives values back takes the host's keys when it is
    /// made: on a host with none it is not made, refused naming the cell,
    /// and one that gives nothing back needs none.
    #[test]
    fn a_views_edge_that_gives_values_back_is_made_only_on_a_keyed_host() {
        let unkeyed = RestoringViews::over(Unreached, CELL, Arc::new(HeldInputs::default()), true, Duration::from_millis(50));
        assert!(matches!(&unkeyed, Err(NotIncarnated { cell }) if cell == CELL), "an unkeyed host makes no edge that gives values back");
        assert!(RestoringViews::over(Unreached, CELL, Arc::new(HeldInputs::default()), false, Duration::from_millis(50)).is_ok(),
            "one that gives nothing back is made unkeyed");
    }

    /// The views edge gives a held value back into the call it answers; its
    /// reference holds only the placeholder, and reads the same again. A
    /// read of a value this process knows nothing of waits its deadline,
    /// then answers it gone: a first read refuses it as abandoned, and a
    /// re-read answers it not sent.
    #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
    async fn the_views_read_gives_the_held_value_back_and_its_reference_holds_none() {
        let held = Arc::new(HeldInputs::keyed(KEY));
        let digested = digest("e1", "arguments", "{\"q\": 1}");
        let placeholder = held.hold(CELL, "e1", "arguments", json!("{\"q\": 1}"), &digested).expect("held");
        let views = RestoringViews::over(Unreached, CELL, Arc::clone(&held), true, Duration::from_millis(50)).expect("a keyed host restores");
        let request = json!({"call": {"entry": "tool", "body": {"arguments": placeholder, "kept": "plain"}}, "held": ["arguments"]});
        let tag = Tag { interface: x0k_runtime::ids::InterfacePin(String::new()), op: x0k_runtime::ids::OpName(READ.to_string()) };
        let effect = EffectName { cog_id: x0k_runtime::ids::CogId::new("b3:fixture"), first: 1 };
        let (answer, reference) = views.performed(&effect, 1, &tag, &Datum::from_json(&request));
        let AttemptResult::Returned(answer) = answer else { panic!("{answer:?}") };
        let answer = answer.to_json().expect("an answer in json");
        assert_eq!(answer["call"]["body"], json!({"arguments": "{\"q\": 1}", "kept": "plain"}));
        let reference = reference.expect("a reference").to_json().expect("a reference in json");
        assert!(!reference.to_string().contains("\\\"q\\\"") && reference.to_string().contains(&digested), "{reference}");
        assert_eq!(views.reread(&effect, 1, &tag, &Datum::from_json(&reference["reference"])),
            AttemptResult::Returned(Datum::from_json(&answer)), "read again by its reference, the same answer");
        assert!(views.answer_digest(&tag, &Datum::from_json(&answer)).is_some_and(|keyed| keyed.starts_with("b3k:")));

        let other = RestoringViews::over(Unreached, "other", Arc::clone(&held), true, Duration::from_millis(50)).expect("a keyed host restores");
        let AttemptResult::Failed(failure) = other.perform(&effect, 1, &tag, &Datum::from_json(&request)) else {
            panic!("another cell's held value is given back")
        };
        assert!(format!("{failure:?}").contains("abandoned"), "{failure:?}");

        held.forget(CELL, "e1");
        let started = std::time::Instant::now();
        let AttemptResult::Failed(failure) = views.perform(&effect, 1, &tag, &Datum::from_json(&request)) else {
            panic!("a value let go is not given back")
        };
        assert!(format!("{failure:?}").contains("abandoned") && format!("{failure:?}").contains("e1"),
            "a first read waits for a value not held, then refuses it as abandoned: {failure:?}");
        assert!(started.elapsed() >= Duration::from_millis(50), "it waits its whole deadline first: {:?}", started.elapsed());
        let AttemptResult::NotSent(gone) = views.reread(&effect, 1, &tag, &Datum::from_json(&reference["reference"])) else {
            panic!("a value gone is gone on a re-read")
        };
        assert!(gone.contains("abandoned") && gone.contains("e1"), "{gone}");
    }

    /// A body that holds a placeholder is refused before anything is held,
    /// so no caller names a held value it did not give.
    #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
    async fn a_forged_placeholder_is_refused() {
        let root = tempfile::tempdir().expect("a scratch root");
        let held = Arc::new(HeldInputs::keyed(KEY));
        let host = started(&root.path().join("cogs"), &held, Duration::from_secs(20), None, &carried_fold(&[])).await;
        let forged = json!({"content": "mine", "kept": [{NEVER_JOURNALED: {"call": "t9", "field": "content", "digest": "b3k:00"}}]});
        let refused = ask(&host, &held, "memory.memo", "f1", forged, Duration::from_secs(5)).await
            .expect_err("a placeholder in a body").to_string();
        assert!(refused.contains("placeholder"), "{refused}");
        assert!(!held.knows(CELL, "f1"), "nothing is held for it");
        host.stop().await;
    }

    /// A held value stays until its turn is answered and its deadline has
    /// passed, whichever is later.
    #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
    async fn a_held_value_goes_at_the_later_of_its_answer_and_its_deadline() {
        let held = Arc::new(HeldInputs::keyed(KEY));
        held.hold(CELL, "d1", "content", json!(CANARY), &digest("d1", "content", CANARY)).expect("held");
        held.let_go_after(CELL, "d1", Duration::from_millis(50));
        tokio::time::sleep(Duration::from_millis(200)).await;
        assert!(held.holds_value(CELL, "d1"), "past its deadline, a turn not answered keeps its value");
        held.answered(CELL, "d1");
        assert!(!held.knows(CELL, "d1"), "answered and past its deadline, it is gone");
    }

    /// A call whose caller's future is dropped while its turn runs is let go
    /// as one that timed out: once its turn is answered and its deadline
    /// passed, nothing of it is held.
    #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
    async fn a_call_dropped_mid_ask_is_let_go_once_its_turn_is_answered_and_its_deadline_passed() {
        let root = tempfile::tempdir().expect("a scratch root");
        let held = Arc::new(HeldInputs::keyed(KEY));
        let fold = carried_fold(&[("hang", json!({}))]);
        let host = started(&root.path().join("cogs"), &held, Duration::from_secs(20), Some(Duration::from_millis(300)), &fold).await;
        let asking = ask(&host, &held, "memory.memo", "k1", json!({"content": CANARY}), Duration::from_millis(200));
        assert!(tokio::time::timeout(Duration::from_millis(100), asking).await.is_err(), "the ask is dropped mid-turn");
        assert!(held.knows(CELL, "k1"), "its turn may still read its value");
        until("the dropped call let go past its answer and its deadline", || !held.knows(CELL, "k1")).await;
        host.stop().await;
    }

    /// A call whose caller stops waiting at once does not stall the cog: its
    /// value stays until its turn is answered, so the turn reads it.
    #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
    async fn a_call_whose_deadline_is_one_millisecond_does_not_stall_the_cog() {
        let root = tempfile::tempdir().expect("a scratch root");
        let held = Arc::new(HeldInputs::keyed(KEY));
        let host = started(&root.path().join("cogs"), &held, Duration::from_secs(20), None, &carried_fold(&[])).await;
        let _ = ask(&host, &held, "memory.memo", "x1", json!({"content": CANARY}), Duration::from_millis(1)).await;
        assert_eq!(ask(&host, &held, "memory.memo", "x2", json!({"content": "next"}), Duration::from_secs(10)).await
            .expect("the next call is answered"), json!({}));
        host.stop().await;
    }

    /// A turn cut off by a crash after its read and before its reply: the
    /// first process's request never answers before it stops.
    async fn cut_off(dir: &Path, call: &str, value: &str) {
        let held = Arc::new(HeldInputs::keyed(KEY));
        let host = started(dir, &held, Duration::from_secs(20), Some(Duration::from_secs(20)), &carried_fold(&[("hang", json!({}))])).await;
        let asked = ask(&host, &held, "memory.memo", call, json!({"content": value}), Duration::from_secs(2)).await;
        assert!(asked.as_ref().is_err_and(|why| why.to_string().contains("did not reply")), "{asked:?}");
        host.stop().await;
    }

    #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
    async fn a_turn_cut_off_parks_until_its_caller_asks_again_with_the_same_value() {
        let root = tempfile::tempdir().expect("a scratch root");
        let dir = root.path().join("cogs");
        cut_off(&dir, "m1", CANARY).await;
        let held = Arc::new(HeldInputs::keyed(KEY));
        let host = started(&dir, &held, Duration::from_secs(20), None, &carried_fold(&[("hang", json!({}))])).await;
        until("the resume parks on the lost value", || held.awaited(CELL, "m1")).await;
        let diverged = ask(&host, &held, "memory.memo", "m1", json!({"content": "another"}), Duration::from_secs(5)).await
            .expect_err("another value is refused").to_string();
        assert!(diverged.contains("diverges") && !diverged.contains("b3k:"), "{diverged}");
        assert_eq!(ask(&host, &held, "memory.memo", "m1", json!({"content": CANARY}), Duration::from_secs(30)).await.expect("answered"), json!({}),
            "the same value resumes the turn, which replies");
        host.stop().await;
        for (file, bytes) in journaled(&dir) {
            assert!(!holds(&bytes, CANARY), "{file} holds the never-journaled value");
        }
    }

    /// A re-ask with another value that lands before the resume parks does
    /// not win: the digest the cog journaled does, the read keeps waiting,
    /// and the right value resumes the turn.
    #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
    async fn a_reask_racing_the_resume_with_another_value_never_wins_and_the_cog_serves_on() {
        let root = tempfile::tempdir().expect("a scratch root");
        let dir = root.path().join("cogs");
        cut_off(&dir, "m4", CANARY).await;
        let held = Arc::new(HeldInputs::keyed(KEY));
        held.hold(CELL, "m4", "content", json!("another"), &digest("m4", "content", "another")).expect("the racing value");
        let host = started(&dir, &held, Duration::from_secs(20), None, &carried_fold(&[("hang", json!({}))])).await;
        until("the resume parks on the journaled digest", || held.awaited(CELL, "m4")).await;
        assert_eq!(ask(&host, &held, "memory.memo", "m4", json!({"content": CANARY}), Duration::from_secs(30)).await.expect("answered"), json!({}),
            "the journaled value resumes the turn");
        assert_eq!(ask(&host, &held, "memory.memo", "m5", json!({"content": "later"}), Duration::from_secs(30)).await.expect("answered"), json!({}),
            "and the cog serves on");
        host.stop().await;
    }

    /// The fold's requests, each answered `{}` and counted.
    struct Counted(Arc<std::sync::atomic::AtomicUsize>);

    impl EdgeHandler for Counted {
        fn perform(&self, _: &EffectName, _: Position, _: &Tag, _: &Datum) -> AttemptResult {
            self.0.fetch_add(1, std::sync::atomic::Ordering::SeqCst);
            AttemptResult::Returned(Datum::from_json(&json!({})))
        }

        fn probe(&self, _: &EffectName, _: Position, _: &Tag, _: &Datum) -> Probed {
            Probed::NotHappened("a request is answered or never made".into())
        }
    }

    /// A call whose answers are withdrawn: asked again under its id, in this
    /// process or the next, it is refused by name, its turn reads as none,
    /// and the request its fold made with the call's content is never made
    /// again.
    #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
    async fn a_withdrawn_call_is_refused_by_name_and_its_request_is_never_made_again() {
        let root = tempfile::tempdir().expect("a scratch root");
        let dir = root.path().join("cogs");
        let performed = Arc::new(std::sync::atomic::AtomicUsize::new(0));
        let fold = carried_fold(&[("store/append", json!({"entry": "accepted"}))]);
        let start = |held: &Arc<HeldInputs>| {
            let mut edges = edges(held, Duration::from_secs(20), None);
            edges.insert("fold:memory".to_string(), Arc::new(Counted(Arc::clone(&performed))));
            CellHost::start(&dir, edges)
        };
        let held = Arc::new(HeldInputs::keyed(KEY));
        let host = start(&held).await.expect("the host starts");
        host.seat_carried(CELL, &fold, &Default::default(), installs()).await.expect("incarnated");
        let body = json!({"content": CANARY});
        assert_eq!(ask(&host, &held, "memory.memo", "c1", body.clone(), Duration::from_secs(30)).await.expect("answered"), json!({}));
        assert_eq!(performed.load(std::sync::atomic::Ordering::SeqCst), 1);
        assert!(host.turn("c1").await.expect("the journal reads").is_some());

        let refused = host.withdraw_answers(CELL, &["c1".into(), "never".into()]).await.expect_err("an id never heard").to_string();
        assert!(refused.contains("never"), "{refused}");
        assert!(host.turn("c1").await.expect("the journal reads").is_some(), "a refused withdrawal withdraws nothing");
        host.withdraw_answers(CELL, &["c1".into()]).await.expect("withdrawn");
        assert!(host.turn("c1").await.expect("the journal reads").is_none(), "its turn reads as none");
        let withdrawn = ask(&host, &held, "memory.memo", "c1", body.clone(), Duration::from_secs(30)).await
            .expect_err("asked again, it is refused").to_string();
        assert!(withdrawn.contains("withdrawn") && withdrawn.contains("c1"), "{withdrawn}");
        host.stop().await;

        let held = Arc::new(HeldInputs::keyed(KEY));
        let host = start(&held).await.expect("the host starts again");
        host.seat_carried(CELL, &fold, &Default::default(), installs()).await.expect("incarnated");
        let withdrawn = ask(&host, &held, "memory.memo", "c1", body, Duration::from_secs(30)).await
            .expect_err("after a restart, still refused").to_string();
        assert!(withdrawn.contains("withdrawn"), "{withdrawn}");
        assert_eq!(performed.load(std::sync::atomic::Ordering::SeqCst), 1, "its request is never made again");
        host.stop().await;
    }

    #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
    async fn a_turn_cut_off_and_never_asked_again_ends_as_abandoned_and_the_cog_serves_on() {
        let root = tempfile::tempdir().expect("a scratch root");
        let dir = root.path().join("cogs");
        cut_off(&dir, "m2", CANARY).await;
        let held = Arc::new(HeldInputs::keyed(KEY));
        let host = started(&dir, &held, Duration::from_millis(500), None, &carried_fold(&[("hang", json!({}))])).await;
        until("the resume parks on the lost value", || held.awaited(CELL, "m2")).await;
        let why = outcome(&host, "m2").await;
        assert!(why.contains("the call m2 was abandoned"), "{why}");
        let refused = ask(&host, &held, "memory.memo", "m2", json!({"content": CANARY}), Duration::from_secs(30)).await
            .expect_err("an ask under the abandoned call's id");
        assert!(matches!(&refused, Unanswered::Asked(NotAsked::Abandoned { call, .. }) if call == "m2"),
            "an ask under a turn ended by name is refused as abandoned: {refused}");
        assert_eq!(ask(&host, &held, "memory.memo", "m3", json!({"content": "a later call"}), Duration::from_secs(30)).await
            .expect("answered"), json!({}), "the cog goes on serving the calls after it");
        host.stop().await;
    }

    <<never-tests-finished>>

    <<never-tests-first-read>>

    <<never-tests-let-go>>

    <<never-tests-faulted>>
}
```

A turn that replied is never read again, whether or not a checkpoint past
it was kept: a checkpoint is a cache, and a stop or a crash before it is
written loses it. The first proof loses it after a turn replied, so a
resume replays from the first row, and the next call is answered with no
ask under the finished call's id, past the deadline a re-read would wait.
The second puts a turn cut off behind the finished one: the finished turn
is not read again, and the one cut off still parks and ends as abandoned,
by name. A later restart, its checkpoints lost again, reads neither that
turn nor the one finished after it again: the abandoned turn's row named
the program the cog runs, so the declaration stands. The third cuts the
journal right after a reply's `eff` row, before its answer row: the reply
is made again from its row, the turn is not read again, and the next call
is answered.

<a name="chunk-never-tests-finished"></a><sub>[`src/never_journaled.rs`](../../crates/x0k-cell-hosting/src/never_journaled.rs) · `#never-tests-finished`</sub>

```rust {#never-tests-finished}
/// Lose every checkpoint beside the cog root's journal, as a stop or crash
/// before the checkpoint was written does.
fn checkpoints_lost(dir: &Path) {
    let _ = std::fs::remove_dir_all(dir.join("journal.x0kj.checkpoints"));
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_finished_turn_whose_checkpoint_was_lost_is_not_read_again_and_the_cog_serves_on() {
    let root = tempfile::tempdir().expect("a scratch root");
    let dir = root.path().join("cogs");
    let held = Arc::new(HeldInputs::keyed(KEY));
    let host = started(&dir, &held, Duration::from_secs(20), None, &carried_fold(&[])).await;
    let body = json!({"content": CANARY, "answered": format!("{CANARY}-answered")});
    assert_eq!(ask(&host, &held, "memory.sync_turn", "t1", body, Duration::from_secs(30)).await.expect("answered"), json!({}));
    host.stop().await;
    checkpoints_lost(&dir);
    let held = Arc::new(HeldInputs::keyed(KEY));
    let host = started(&dir, &held, Duration::from_millis(500), None, &carried_fold(&[])).await;
    tokio::time::sleep(Duration::from_secs(1)).await;
    assert!(!held.knows(CELL, "t1"), "nothing waits for the finished call's value");
    assert_eq!(ask(&host, &held, "memory.memo", "t2", json!({"content": "the next call"}), Duration::from_secs(30)).await
        .expect("the next call is answered"), json!({}), "the cog serves on, and t1 was never asked again");
    host.stop().await;
    for (file, bytes) in journaled(&dir) {
        assert!(!holds(&bytes, CANARY), "{file} holds the never-journaled value");
    }
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_turn_cut_off_behind_a_finished_one_still_parks_and_ends_as_abandoned() {
    let root = tempfile::tempdir().expect("a scratch root");
    let dir = root.path().join("cogs");
    let fold = carried_fold(&[("hang", json!({}))]);
    let held = Arc::new(HeldInputs::keyed(KEY));
    let host = started(&dir, &held, Duration::from_secs(20), None, &fold).await;
    assert_eq!(ask(&host, &held, "memory.memo", "f1", json!({"content": CANARY}), Duration::from_secs(30)).await.expect("answered"), json!({}));
    host.stop().await;
    cut_off(&dir, "m6", CANARY).await;
    checkpoints_lost(&dir);
    let held = Arc::new(HeldInputs::keyed(KEY));
    let host = started(&dir, &held, Duration::from_millis(500), None, &fold).await;
    until("the resume parks on the value cut off", || held.awaited(CELL, "m6")).await;
    assert!(!held.knows(CELL, "f1"), "the finished turn is not read again");
    let why = outcome(&host, "m6").await;
    assert!(why.contains("the call m6 was abandoned"), "{why}");
    assert_eq!(ask(&host, &held, "memory.memo", "m7", json!({"content": "a later call"}), Duration::from_secs(30)).await
        .expect("answered"), json!({}), "the cog goes on serving the calls after it");
    host.stop().await;
    checkpoints_lost(&dir);
    let held = Arc::new(HeldInputs::keyed(KEY));
    let host = started(&dir, &held, Duration::from_millis(500), None, &fold).await;
    tokio::time::sleep(Duration::from_secs(1)).await;
    assert!(!held.knows(CELL, "m7"), "the turn finished after the abandoned one is not read again");
    assert_eq!(ask(&host, &held, "memory.memo", "m8", json!({"content": "a call after the restart"}), Duration::from_secs(30)).await
        .expect("answered"), json!({}), "the cog still rests on its input past the abandoned turn, and serves on");
    host.stop().await;
}

/// Cut the cog root's journal right after the last row whose body `what`
/// holds of, as a crash before the next row was written does.
fn cut_after_last(dir: &Path, what: impl Fn(&Body) -> bool) {
    let path = dir.join("journal.x0kj");
    let bytes = std::fs::read(&path).expect("the journal reads");
    let scratch = dir.join("journal.prefix");
    let rows_in = |len: usize| {
        std::fs::write(&scratch, &bytes[..len]).expect("a prefix is written");
        x0k_journal::FileJournal::<x0k_journal::ByteRow>::read_existing_as(&scratch).expect("a prefix reads")
    };
    let last = rows_in(bytes.len()).into_iter()
        .map(|recorded| x0k_runtime_native::store::machine_row(recorded).expect("a machine row"))
        .rposition(|recorded| what(&recorded.row.body))
        .expect("such a row was written");
    let (mut short, mut long) = (0, bytes.len());
    while short < long {
        let mid = (short + long) / 2;
        if rows_in(mid).len() > last { long = mid } else { short = mid + 1 }
    }
    std::fs::remove_file(&scratch).expect("the prefix goes");
    std::fs::write(&path, &bytes[..short]).expect("the journal is cut past the row");
    assert_eq!(rows_in_file(&path), last + 1, "that row is the last");
}

/// A reply's `eff` row.
fn a_reply(body: &Body) -> bool {
    matches!(body, Body::Eff(eff) if eff.tag.op.0 == "reply" && eff.attempt_of.is_none())
}

fn rows_in_file(path: &Path) -> usize {
    x0k_journal::FileJournal::<x0k_journal::ByteRow>::read_existing_as(path).expect("the journal reads").len()
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_reply_cut_off_before_its_answer_row_is_made_again_and_its_turn_is_not_read_again() {
    let root = tempfile::tempdir().expect("a scratch root");
    let dir = root.path().join("cogs");
    let held = Arc::new(HeldInputs::keyed(KEY));
    let host = started(&dir, &held, Duration::from_secs(20), None, &carried_fold(&[])).await;
    let body = json!({"content": CANARY, "answered": format!("{CANARY}-answered")});
    assert_eq!(ask(&host, &held, "memory.sync_turn", "t1", body, Duration::from_secs(30)).await.expect("answered"), json!({}));
    host.stop().await;
    cut_after_last(&dir, a_reply);
    checkpoints_lost(&dir);
    let held = Arc::new(HeldInputs::keyed(KEY));
    let host = started(&dir, &held, Duration::from_millis(500), None, &carried_fold(&[])).await;
    tokio::time::sleep(Duration::from_secs(1)).await;
    assert!(!held.knows(CELL, "t1"), "nothing waits for the replied call's value");
    assert_eq!(ask(&host, &held, "memory.memo", "t2", json!({"content": "the next call"}), Duration::from_secs(30)).await
        .expect("the next call is answered"), json!({}), "the cog serves on");
    host.stop().await;
}
```

A turn cut off between its arrival row and its first read is under way,
and no process holds its value: the one that heard the call stopped before
the fold read it. The proofs cut the journal right after a call's arrival
row. The resume parks on the value, the same value asked again under the
call's id resumes the turn, and no ask ends it as abandoned, by name, while
the cog serves on.

<a name="chunk-never-tests-first-read"></a><sub>[`src/never_journaled.rs`](../../crates/x0k-cell-hosting/src/never_journaled.rs) · `#never-tests-first-read`</sub>

```rust {#never-tests-first-read}
/// A turn cut off after its arrival row and before its first read: the
/// journal ends at the call's arrival, and no checkpoint is past it.
async fn cut_before_its_first_read(dir: &Path, call: &str, value: &str) {
    let held = Arc::new(HeldInputs::keyed(KEY));
    let host = started(dir, &held, Duration::from_secs(20), None, &carried_fold(&[])).await;
    assert_eq!(ask(&host, &held, "memory.memo", call, json!({"content": value}), Duration::from_secs(30)).await.expect("answered"), json!({}));
    host.stop().await;
    cut_after_last(dir, |body| matches!(body, Body::Input(InputBody::Arrival { id, .. }) if id == call));
    checkpoints_lost(dir);
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_turn_cut_off_before_its_first_read_parks_until_its_caller_asks_again_with_the_same_value() {
    let root = tempfile::tempdir().expect("a scratch root");
    let dir = root.path().join("cogs");
    cut_before_its_first_read(&dir, "r1", CANARY).await;
    let held = Arc::new(HeldInputs::keyed(KEY));
    let host = started(&dir, &held, Duration::from_secs(20), None, &carried_fold(&[])).await;
    until("the resume parks on the value it never held", || held.awaited(CELL, "r1")).await;
    assert_eq!(ask(&host, &held, "memory.memo", "r1", json!({"content": CANARY}), Duration::from_secs(30)).await.expect("answered"), json!({}),
        "the same value resumes the turn, which replies");
    assert_eq!(ask(&host, &held, "memory.memo", "r2", json!({"content": "later"}), Duration::from_secs(30)).await.expect("answered"), json!({}),
        "and the cog serves on");
    host.stop().await;
    for (file, bytes) in journaled(&dir) {
        assert!(!holds(&bytes, CANARY), "{file} holds the never-journaled value");
    }
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_turn_cut_off_before_its_first_read_and_never_asked_again_ends_as_abandoned_and_the_cog_serves_on() {
    let root = tempfile::tempdir().expect("a scratch root");
    let dir = root.path().join("cogs");
    cut_before_its_first_read(&dir, "r3", CANARY).await;
    let held = Arc::new(HeldInputs::keyed(KEY));
    let host = started(&dir, &held, Duration::from_millis(500), None, &carried_fold(&[])).await;
    until("the resume parks on the value it never held", || held.awaited(CELL, "r3")).await;
    let why = outcome(&host, "r3").await;
    assert!(why.contains("the call r3 was abandoned"), "{why}");
    assert_eq!(ask(&host, &held, "memory.memo", "r4", json!({"content": "a later call"}), Duration::from_secs(30)).await
        .expect("answered"), json!({}), "the cog goes on serving the calls after it");
    host.stop().await;
}
```

A call this process let go is a different case from one it knows nothing
of. The first proof asks a call with a deadline of one millisecond while
the cog is busy, and lets it go as the watcher does when it gives up: its
turn is refused at once when it reads, and the next call, asked with a
deadline far shorter than the read's, is answered. A call whose turn read
its values leaves nothing behind when let go. The second parks a read,
forgets its call, and holds another value under it: the read is never
given that value, and ends as abandoned at its deadline. The third binds,
through the read, a value spelled like another call's placeholder: it is
left as it is, and that call's value is neither given nor let go.

The watcher's floor gets a proof of its own. A call asked with no wait,
as the harness hook asks `memory.sync_turn`, waits behind a turn that holds
the cog. Its caller is told at once that the cog did not reply, and the
watcher keeps its values for the host's reply deadline: its turn reads
them, its fold makes its request, and the turn is not abandoned.

<a name="chunk-never-tests-let-go"></a><sub>[`src/never_journaled.rs`](../../crates/x0k-cell-hosting/src/never_journaled.rs) · `#never-tests-let-go`</sub>

```rust {#never-tests-let-go}
/// The tag of a `Views.read`, and an effect that names it.
fn a_read() -> (EffectName, Tag) {
    let tag = Tag { interface: x0k_runtime::ids::InterfacePin(String::new()), op: x0k_runtime::ids::OpName(READ.to_string()) };
    (EffectName { cog_id: x0k_runtime::ids::CogId::new("b3:fixture"), first: 1 }, tag)
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_call_let_go_before_its_turn_read_it_is_refused_at_once_and_the_cog_serves_on() {
    let root = tempfile::tempdir().expect("a scratch root");
    let held = Arc::new(HeldInputs::keyed(KEY));
    let fold = carried_fold(&[("hang", json!({}))]);
    let host = started(&root.path().join("cogs"), &held, Duration::from_secs(30), Some(Duration::from_millis(300)), &fold).await;
    let (first, ()) = tokio::join!(
        ask(&host, &held, "memory.memo", "c1", json!({"content": "first"}), Duration::from_secs(30)),
        async {
            tokio::time::sleep(Duration::from_millis(50)).await;
            let asked = ask(&host, &held, "memory.memo", "c2", json!({"content": CANARY}), Duration::from_millis(1)).await;
            assert!(asked.as_ref().is_err_and(|why| why.to_string().contains("did not reply")), "{asked:?}");
            held.let_go(CELL, "c2");
        });
    assert_eq!(first.expect("answered"), json!({}));
    assert_eq!(ask(&host, &held, "memory.memo", "c3", json!({"content": "next"}), Duration::from_secs(5)).await
        .expect("the next call is answered well inside its deadline"), json!({}));
    let why = outcome(&host, "c2").await;
    assert!(why.contains("the call c2 was abandoned"), "{why}");
    held.let_go(CELL, "c1");
    assert!(!held.knows(CELL, "c1"), "a call whose turn read its values leaves nothing behind when let go");
    host.stop().await;
}

/// The fold's requests, each counted and answered `{}` after `after`.
struct Busy {
    after: Duration,
    performed: Arc<std::sync::atomic::AtomicUsize>,
}

impl EdgeHandler for Busy {
    fn perform(&self, _: &EffectName, _: Position, _: &Tag, _: &Datum) -> AttemptResult {
        std::thread::sleep(self.after);
        self.performed.fetch_add(1, std::sync::atomic::Ordering::SeqCst);
        AttemptResult::Returned(Datum::from_json(&json!({})))
    }

    fn probe(&self, _: &EffectName, _: Position, _: &Tag, _: &Datum) -> Probed {
        Probed::NotHappened("a request is answered or never made".into())
    }
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_call_asked_with_no_wait_behind_a_busy_cog_is_read_by_its_turn_and_written() {
    let root = tempfile::tempdir().expect("a scratch root");
    let held = Arc::new(HeldInputs::keyed(KEY));
    let performed = Arc::new(std::sync::atomic::AtomicUsize::new(0));
    let mut edges = edges(&held, Duration::from_secs(30), None);
    edges.insert("fold:memory".to_string(), Arc::new(Busy { after: Duration::from_millis(500), performed: Arc::clone(&performed) }));
    let host = CellHost::start(&root.path().join("cogs"), edges).await.expect("the host starts");
    host.seat_carried(CELL, &carried_fold(&[("hang", json!({}))]), &Default::default(), installs()).await.expect("incarnated");
    let body = json!({"content": CANARY, "answered": format!("{CANARY}-answered")});
    let (first, ()) = tokio::join!(
        ask(&host, &held, "memory.memo", "w1", json!({"content": "first"}), Duration::from_secs(30)),
        async {
            tokio::time::sleep(Duration::from_millis(50)).await;
            let asked = ask(&host, &held, "memory.sync_turn", "w2", body, Duration::ZERO).await;
            assert!(asked.as_ref().is_err_and(|why| why.to_string().contains("did not reply")), "{asked:?}");
        });
    assert_eq!(first.expect("answered"), json!({}));
    let turn = outcome(&host, "w2").await;
    assert!(!turn.contains("abandoned"), "a call asked with no wait is read by its turn: {turn}");
    until("the turn of the call asked with no wait makes its request", || performed.load(std::sync::atomic::Ordering::SeqCst) == 2).await;
    host.stop().await;
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_parked_read_is_given_only_the_value_whose_digest_the_cog_journaled() {
    let held = Arc::new(HeldInputs::keyed(KEY));
    let views = RestoringViews::over(Unreached, CELL, Arc::clone(&held), true, Duration::from_secs(2)).expect("a keyed host restores");
    let request = json!({"call": {"entry": "tool", "body": {"arguments": placeholder("e1", "arguments", &digest("e1", "arguments", "mine"))}},
        "held": ["arguments"]});
    let reading = std::thread::spawn(move || {
        let (effect, tag) = a_read();
        views.perform(&effect, 1, &tag, &Datum::from_json(&request))
    });
    until("the read parks", || held.awaited(CELL, "e1")).await;
    held.forget(CELL, "e1");
    held.hold(CELL, "e1", "arguments", json!("other"), &digest("e1", "arguments", "other")).expect("held under its own digest");
    let read = reading.join().expect("the read ends");
    let AttemptResult::Failed(failure) = read else { panic!("a value under another digest is given: {read:?}") };
    assert!(format!("{failure:?}").contains("abandoned"), "{failure:?}");
    assert!(!held.holds_value(CELL, "e1"), "the value under another digest is let go");
}

/// A views edge whose read binds `0` into the call it is asked, under
/// `bound`.
struct Binding(Value);

impl EdgeHandler for Binding {
    fn perform(&self, _: &EffectName, _: Position, _: &Tag, arg: &Datum) -> AttemptResult {
        let mut call = arg.to_json().expect("a request in json")["call"].clone();
        call["body"]["bound"] = self.0.clone();
        AttemptResult::Returned(Datum::from_json(&json!({"call": call})))
    }
}

#[test]
fn a_value_a_read_binds_is_never_taken_for_a_placeholder() {
    let held = Arc::new(HeldInputs::keyed(KEY));
    let mine = held.hold(CELL, "e1", "arguments", json!("mine"), &digest("e1", "arguments", "mine")).expect("held");
    let theirs = held.hold(CELL, "e2", "arguments", json!("theirs"), &digest("e2", "arguments", "theirs")).expect("held");
    let views = RestoringViews::over(Binding(theirs.clone()), CELL, Arc::clone(&held), true, Duration::from_millis(50)).expect("a keyed host restores");
    let request = json!({"set": "notes", "keys": ["bound"], "call": {"entry": "tool", "body": {"arguments": mine}}});
    let (effect, tag) = a_read();
    let AttemptResult::Returned(answer) = views.perform(&effect, 1, &tag, &Datum::from_json(&request)) else {
        panic!("the read is answered")
    };
    let body = answer.to_json().expect("an answer in json")["call"]["body"].clone();
    assert_eq!(body["arguments"], json!("mine"), "the call's own placeholder is given back");
    assert_eq!(body["bound"], theirs, "a bound value spelled like a placeholder is left as it is");
    assert!(held.holds_value(CELL, "e2"), "and the call it names keeps its value");
}
```

A fold that throws the call it is given throws the held values put back
into it. The fault reaches the caller, and neither what the caller is told
nor the journal and its checkpoints spell the value, as text or as the
number the fold's machine holds it as: a fault names a thrown value by its
form alone (`x0k:implementation/plan-vm/machine`, "Throw and Try").

<a name="chunk-never-tests-faulted"></a><sub>[`src/never_journaled.rs`](../../crates/x0k-cell-hosting/src/never_journaled.rs) · `#never-tests-faulted`</sub>

```rust {#never-tests-faulted}
/// A fold that throws the call it is applied to, held values and all.
fn throwing_fold() -> Vec<u8> {
    let fold = x0k_plan::notation::parse("{1 'throws' (0 <66> (0 'Throw' 1))}", &[]).expect("the fold reads");
    x0k_plan::seed::save_seed(&x0k_plan::value::pin(fold)).expect("the fold saves")
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_fold_that_throws_its_held_input_faults_the_call_and_nothing_spells_the_value() {
    let root = tempfile::tempdir().expect("a scratch root");
    let dir = root.path().join("cogs");
    let held = Arc::new(HeldInputs::keyed(KEY));
    let host = started(&dir, &held, Duration::from_secs(20), None, &throwing_fold()).await;
    let told = match ask(&host, &held, "memory.memo", "f1", json!({"content": CANARY}), Duration::from_secs(30)).await {
        Ok(replied) => replied.to_string(),
        Err(unanswered) => unanswered.to_string(),
    };
    host.stop().await;
    assert!(told.contains("thrown: "), "the caller is told the fold threw: {told}");
    for spelled in [CANARY.to_string(), x0k_plan::value::str_nat(CANARY).to_string()] {
        assert!(!told.contains(&spelled), "what the caller is told spells the held value: {told}");
        for (file, bytes) in journaled(&dir) {
            assert!(!holds(&bytes, &spelled), "{file} spells the held value");
        }
    }
}
```

<a name="chunk-never-hosting-module"></a><sub>[`src/never_journaled.rs`](../../crates/x0k-cell-hosting/src/never_journaled.rs) · `#never-hosting-module` · assembles [never-declared](#chunk-never-declared) · [never-placeholder](#chunk-never-placeholder) · [never-held](#chunk-never-held) · [never-asked](#chunk-never-asked) · [never-answered](#chunk-never-answered) · [never-views](#chunk-never-views) · [never-test-key](#chunk-never-test-key)</sub>

```rust {#never-hosting-module file="src/never_journaled.rs"}
//! Input fields a cog never journals: digested at the host, held in memory,
//! and given back only to the carried cell's reads
//! (`corpora/x0k/implementation/malleable-runtime/never-journaled.md`).
use std::collections::{BTreeMap, BTreeSet};
use std::sync::{Arc, Condvar, Mutex, MutexGuard, PoisonError};
use std::time::{Duration, Instant};

use serde_json::{json, Map, Value};
use x0k_cell_cog::host::{CellHost, CellHostRefused, Turns};
use x0k_cell_manifest::{NeverJournaled, ReadSetDeclaration};
use x0k_runtime::ids::{EffectName, Position, Tag};
use x0k_runtime::row::{AttemptResult, Body, InputBody, Row};
use x0k_runtime_contract::shape::{spell, DeclaredShapes};
use x0k_runtime_contract::{ArgumentPlaces, ArgumentScopes, Datum, Declaration, EdgeFailure, OperationId, Probed};
use x0k_runtime_native::EdgeHandler;
use zeroize::Zeroize;

const READ: &str = "read";

<<never-declared>>

<<never-placeholder>>

<<never-held>>

<<never-asked>>

<<never-answered>>

<<never-views>>

<<never-test-key>>

#[cfg(test)]
mod hosting_tests {
    use super::*;

    #[test]
    fn hosting_key_check_and_declaring_roots_work_without_x0k_operations() {
        let dir = tempfile::tempdir().expect("scratch root");
        let alice = never_journaled_key(&[0xa1; 32]);
        let bob = never_journaled_key(&[0xb0; 32]);
        checked_under(dir.path(), &alice).expect("first key accepted");
        checked_under(dir.path(), &alice).expect("same key accepted again");
        assert!(matches!(checked_under(dir.path(), &bob), Err(KeyRefused::Journaled { .. })));

        let held = HeldInputs::default();
        let manifest: x0k_cell_manifest::CellManifest = serde_json::from_value(json!({
            "view": "keeper",
            "cog": { "seed": "keeper" },
            "binding": {
                "slot": "keeper.surface",
                "surface": { "kind": "seed", "name": "keeper" },
                "source": {},
                "intents": [{ "kind": "keeper.keep", "action": { "action": "fold", "entry": "keep" } }]
            },
            "services": [],
            "operations": [{
                "verb": "keeper.keep",
                "side_effect": "non_idempotent",
                "description": "fixture",
                "never_journaled": ["content"],
                "input_schema": { "type": "object", "properties": { "content": { "type": "string" } } }
            }]
        })).expect("manifest");
        assert!(NeverJournaled::of(&manifest).any(), "the keeper declares a never-journaled field");
        assert!(!held.holds_key(), "an unkeyed host holds no key");
        held.hand(&alice).expect("hand key");
        assert!(held.holds_key(), "a keyed host holds its key");
        assert!(!HeldInputs::default().holds_key(), "an unkeyed restart holds none again");
    }
}
```

<a name="chunk-never-module"></a><sub>`../x0k-operations/src/operations/never_journaled.rs` · `#never-module` · assembles [never-restoring](#chunk-never-restoring) · [never-key-tests](#chunk-never-key-tests) · [never-tests](#chunk-never-tests)</sub>

```rust {#never-module file="../x0k-operations/src/operations/never_journaled.rs"}
//! Re-exports the never-journaled hosting primitives from `x0k-cell-hosting`
//! alongside the `Haliwell`-adapting wrappers and integration tests
//! (`corpora/x0k/implementation/malleable-runtime/never-journaled.md`).
use std::collections::BTreeSet;
use std::sync::Arc;

use x0k_runtime_native::EdgeHandler;

pub use x0k_cell_hosting::never_journaled::*;
pub use x0k_cell_hosting::never_journaled::declared_reads_value as declared_reads;
use x0k_cell_manifest::NeverJournaled;
#[cfg(test)]
use x0k_cell_manifest::never_journaled_of;

use super::haliwell::Haliwell;
#[cfg(test)]
use std::time::Duration;
#[cfg(test)]
use serde_json::{json, Map, Value};
#[cfg(test)]
use x0k_cell_cog::host::{CellHost, CellHostRefused};
#[cfg(test)]
use x0k_runtime::ids::{EffectName, Position, Tag};
#[cfg(test)]
use x0k_runtime::row::AttemptResult;
#[cfg(test)]
use x0k_runtime_contract::{Datum, Declaration, EdgeFailure, Probed};
#[cfg(test)]
use super::views_edge::READ;

<<never-restoring>>

<<never-key-tests>>

<<never-tests>>
```
