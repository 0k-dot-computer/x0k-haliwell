# A tape: re-running a changed procedure against a recorded run

```turtle folio:document
implementation:platform\/runtime-tape a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "The tape: a handler made from one cog's journal. Installed for a re-run's interfaces, it gives each effect the re-run makes the result the journal recorded for the recorded effect it matches (same tag, same argument bytes, in issue order), gives those results in the order the journal wrote them, and on the first effect that does not match refuses with a divergence report: the step, the recorded effect and the new one. A recorded effect the re-run never made is reported at the end. The re-run keeps its own journal and closed procedure's pin, and every result the tape gives records the journal and pin it came from. From its divergence on the tape declines what it refuses, so installed as first-of(tape, live) it makes a fork that performs live from the point it left the recording." ;
    x0k:concerns "shared-runtime", "replay", "re-run", "journal", "effects", "self-modification" ;
    x0k:cites implementation:platform\/runtime,
        implementation:platform\/runtime-first-of,
        implementation:platform\/runtime-recovery,
        implementation:platform\/runtime-conformance ;
    x0k:constrainedBy architecture:execution-journal,
        architecture:machine-of-cogs ;
    x0k:implements architecture:core-and-edges ;
    x0k:motivatedBy intent:368a6743-a1e7-d4f9-bbbc-407b1ce176b9 ;
    folio:tangleCrate "crates/x0k-runtime" ;
    folio:tangleRoot "src/tape.rs" .
```

A harness that changes one of its own procedures needs to know what the
change did. The direct way is to take runs it recorded, run the changed
procedure on the same inputs, and compare. The changed procedure cannot be
let loose on the world for that: its effects would reach a model, a
counter, a mailbox, again. It needs the recorded run's results instead.

`core-and-edges` §7 names three things a recorded run can be used for, and
keeps them apart. **Replay** reads the journal and needs no handler: the
same closed procedure hears every recorded result again, which is how a
cog resumes (`x0k:implementation/platform/runtime-recovery`). A **fork**
shares a journal up to a point and runs on from there. A **re-run** is a
new closure with a new pin. A tape serves a re-run: the changed procedure
is a new closed procedure with its own cog and its own journal, and the
tape, made from the recorded journal, is the handler its effects reach.

A tape is a handler like any other (`core-and-edges` §5, "Replays, tapes
and test doubles are handlers, installed the same way"). Nothing in the
machine knows about it. Installing it is partial application: the re-run's
closed procedure binds the tape where the recording bound its edges, so the
re-run's pin says that its results came from this tape. Installed as the
first member of `first-of(tape, live)`
(`x0k:implementation/platform/runtime-first-of`), it makes a fork: the tape
gives what it recorded, and from the point the re-run leaves the recording
it declines each effect, which the live handler then performs.

## What a tape plays

Take a cog that counts by one through a counter, reads a clock, counts by
what the first count gave, and ends with the two counts' sum. Its journal
holds three effects on two edges. Change the procedure so the last count
adds one more, and re-run it with the tape of that journal installed. The
first count matches the recorded first count, same tag and same argument
bytes, so the tape gives the recorded `1`; the clock read matches and gets
the recorded time. The last count's argument is `2` where the recording
has `1`. That is the divergence: the tape refuses the effect, and the
refusal carries the report: step 2, the recorded `Counter.next 1`, the new
`Counter.next 2`. The counter itself is never reached.

The rules:

- **A step is a recorded effect on an interface with an edge handler**, in
  the order the cog issued them. Effects on the machine's own handlers
  (ingress, egress, the loader, the clock the machine reads itself) are
  not steps: the re-run's machine performs those itself. Nor is an effect
  the machine refused before any handler, which the re-run's machine
  refuses again, or one withdrawn before it was performed. Steps are
  counted over the interfaces the tape is installed for.
- **Authority comes before the tape.** The machine holds every effect to
  the re-run's grant before any handler, so an effect the recording was
  answered and the re-run's narrower grant refuses never reaches the tape:
  the program hears the machine's refusal, never the recorded result, and
  the tape counts the step made and refused, not diverged.
- **A match is the same tag and the same argument bytes.** The tag is the
  interface's pin and the operation (`effect-identity` §2), never the
  handler, so a recording made with one edge plays for a re-run bound to
  the tape.
- **A matched step gets the recorded final outcome**: a value, or the
  edge's failure. A step the recording left without a final outcome — the
  run stopped first, or recovery parked it — gets a refusal saying the tape
  holds no result. The tape never makes a result up, for a world-changing
  effect or any other.
- **The first effect that does not match is refused with the divergence
  report**, and so is every effect after it: from there on the re-run is
  no longer the recording, and nothing in the recording speaks for it. An
  effect made past the end of the recording is such an effect. The tape
  declines each of these refusals, so a handler placed after it may
  perform the effect instead. It never declines a step it holds: the
  refusal of a step the recording left without a result stands, since the
  recorded run may have performed it.
- **A recorded effect the re-run never made** is reported when the re-run
  is done: the report's divergence names the first such step, with no new
  effect.

### Order when several effects are outstanding

A cog may have many effects outstanding, and they do not reach their
handler in the order the cog issued them. A read or a local write is
performed as soon as it is issued; a world-changing effect waits until its
`eff` row is durable (`execution-journal` §8), so a read issued after it
can reach the tape first. Issue order is still known: an effect's name is
the position of its first `eff` row, and positions grow with every issue.
So the tape matches in issue order. It keeps the effects that have reached
it and are not matched yet, and matches the earliest-issued of them against
the earliest recorded step not yet made. When they differ, and the step
waits for durability while the effect does not, the effect may have
overtaken the very effect the step recorded, still waiting for its row to
be durable; the tape holds it until that one arrives. Any other difference
is the divergence. If the effect it is waiting for never arrives — the
embedder runs out of things to do with the tape still holding one — the
re-run diverged there, at that step, with the effect it holds as the new
one.

What the program hears is the other half. `execution-journal` §1: a wait
hears the earliest written result, among the effects it names, that it
has not heard. If the tape gave each result the moment its effect arrived,
a re-run that issued two effects and waited on both would hear them in
issue order, though the recorded run may have heard the second first; the
re-run would then go its own way for no reason in its procedure. So **the
tape gives results in the order the recording wrote them**. A matched
step's result is held until every step whose result the recording wrote
earlier has been given. A procedure that matches the recording up to here
issues those earlier steps before it needs the held one, because it did so
in the recording, so holding never stalls a matching re-run. A re-run that
diverges gets every held result at once, in the recording's order, and
then its refusal.

The tape answers one cog: the journal it plays is one cog's, and the
re-run it serves is one cog. A child cog's effects are in its own journal,
and its own tape plays them.

## What a re-run records

The re-run is a new cog with its own journal and its own closed
procedure's pin, written in its `admit` row as any cog's is. Its installs
bind the tape: each is the recording's install with its handler replaced
by an edge whose artifact names the tape, `tape:<journal>#<pin>`, the
journal it was made from and that journal's closed procedure's pin. Every
result row the tape gives names that binding, and records beside its
result where it came from: `{tape: {journal, closure, step}}`, with
`diverged` holding the report when the result is a refusal, and
`unrecorded` when the recording held no result. A re-run's journal says,
row by row, which results came from a tape and from which run.

## The code

<a name="chunk-tape-imports"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-imports`</sub>

```rust {#tape-imports}
//! A tape: a handler made from one cog's journal. It gives a re-run's
//! effects the results the journal recorded, in the order the journal
//! wrote them, and says where the re-run left the recording
//! (`corpora/x0k/implementation/platform/runtime-tape.md`).
use std::collections::{BTreeMap, BTreeSet};
use std::fmt;

use x0k_journal::Recorded;
use x0k_runtime_contract::{Binding, Datum, EdgeFailure, EffectResult, Probed};

use crate::ids::{is_machine_interface, ClosurePin, CogId, EffectName, InterfacePin, Position, Tag};
use crate::install::{HandlerRef, Install, MachineHandler};
use crate::row::{Body, AttemptResult, Ended, InputBody, Refused, Row};
use crate::row_datum::{spell_outcome, spell_refusal};
```

An effect, as a report shows it, carries the name its interface is
installed under as well as its tag, so a reader sees `Counter.next`, not
only a pin. Both forms a bench needs are here: a value a guest can draw
and a line of text.

<a name="chunk-tape-effect"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-effect`</sub>

```rust {#tape-effect}
/// One effect as a tape shows it: the name its interface is installed
/// under, its tag (the interface's pin and the operation) and its argument.
#[derive(Clone, Debug, PartialEq)]
pub struct TapeEffect {
    pub interface: String,
    pub tag: Tag,
    pub arg: Datum,
}

impl TapeEffect {
    /// As a value: `{interface, pin, op, arg}`.
    pub fn to_datum(&self) -> Datum {
        Datum::Map(BTreeMap::from([
            ("interface".to_string(), Datum::Text(self.interface.clone())),
            ("pin".to_string(), Datum::Text(self.tag.interface.0.clone())),
            ("op".to_string(), Datum::Text(self.tag.op.0.clone())),
            ("arg".to_string(), self.arg.clone()),
        ]))
    }
}

impl fmt::Display for TapeEffect {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let arg = self.arg.to_json().map_or_else(|_| format!("{:?}", self.arg), |json| json.to_string());
        write!(f, "{}.{} ({}) {arg}", self.interface, self.tag.op.0, self.tag.interface.0)
    }
}
```

<a name="chunk-tape-divergence"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-divergence`</sub>

```rust {#tape-divergence}
/// Where a re-run left its recording: the step, counted over the recorded
/// effects the tape plays, and the recorded and the new effect there. An
/// effect the re-run made past the end of the recording has no recorded
/// one; a recorded effect the re-run never made has no new one.
#[derive(Clone, Debug, PartialEq)]
pub struct Divergence {
    pub step: usize,
    pub recorded: Option<TapeEffect>,
    pub new: Option<TapeEffect>,
}

impl Divergence {
    /// As a value: `{step, recorded, new}`, each effect a list of none or
    /// one.
    pub fn to_datum(&self) -> Datum {
        let effect = |effect: &Option<TapeEffect>| Datum::List(effect.iter().map(TapeEffect::to_datum).collect());
        Datum::Map(BTreeMap::from([
            ("step".to_string(), Datum::Integer((self.step as u64).into())),
            ("recorded".to_string(), effect(&self.recorded)),
            ("new".to_string(), effect(&self.new)),
        ]))
    }
}

impl fmt::Display for Divergence {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let shown = |effect: &Option<TapeEffect>| effect.as_ref().map_or_else(|| "nothing".to_string(), ToString::to_string);
        write!(f, "the re-run left its tape at step {}: recorded {}, new {}", self.step, shown(&self.recorded),
            shown(&self.new))
    }
}
```

A re-run may be refused what its recording was answered. Authority is
checked before any handler (`x0k:implementation/platform/runtime-adapters`,
"Authority is checked at the same boundary"): a re-run under a narrower
grant has an effect the recording made refused by the machine, and the tape
never hears of it. The embedder tells the tape of such a refusal, and the
tape counts the step it matches as made and refused, not as a divergence:
the re-run made the effect the recording made, and its grant refused it.
The report lists each, as a value a guest can draw and as text.

<a name="chunk-tape-refused-step"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-refused-step`</sub>

```rust {#tape-refused-step}
/// A recorded step the re-run made and the machine refused before any
/// handler: the step, the effect as recorded, and the refusal.
#[derive(Clone, Debug, PartialEq)]
pub struct RefusedStep {
    pub step: usize,
    pub recorded: TapeEffect,
    pub refused: Refused,
}

impl RefusedStep {
    /// As a value: `{step, recorded, refused}`, the refusal as its row
    /// spells it (`{rule, ...}`).
    pub fn to_datum(&self) -> Datum {
        Datum::Map(BTreeMap::from([
            ("step".to_string(), Datum::Integer((self.step as u64).into())),
            ("recorded".to_string(), self.recorded.to_datum()),
            ("refused".to_string(), spell_refusal(&self.refused)),
        ]))
    }
}

impl fmt::Display for RefusedStep {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "the machine refused step {} before the tape: recorded {}, refused: {}", self.step, self.recorded,
            self.refused)
    }
}
```

Each recorded step holds its effect, its kind, its final outcome and the
row that wrote it, and where it stands in the re-run.

<a name="chunk-tape-track"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-track`</sub>

```rust {#tape-track}
/// Where one recorded step stands in a re-run.
#[derive(Clone, Debug, PartialEq)]
enum Play {
    /// The re-run has not made it.
    Due,
    /// The re-run made it; its result waits until every result the
    /// recording wrote before it has been given.
    Held { effect: EffectName, attempt: Position },
    /// Given to the re-run's effect.
    Given,
    /// The re-run made it and the machine refused it before any handler.
    Refused,
}

/// One recorded effect the tape plays.
#[derive(Clone, Debug)]
struct Track {
    effect: TapeEffect,
    /// Whether it matches an effect whatever its argument: a step written
    /// by hand may; a recorded step never does.
    any: bool,
    /// Whether it answers every effect it matches and is never used up: a
    /// step written by hand may stand; a recorded step never does.
    standing: bool,
    /// Whether its operation waits for its row to be durable.
    waits: bool,
    /// Its final outcome and the row that wrote it, when the recording has
    /// one.
    outcome: Option<(Position, AttemptResult)>,
    play: Play,
}
```

What the tape gives back is an outcome for an attempt, with what to
record beside it, and where the outcome came from: the recording, a step
whose recording holds no result, or a re-run that has left the recording.
Only the last is declined.

<a name="chunk-tape-played"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-played`</sub>

```rust {#tape-played}
/// Where an outcome the tape gives came from.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum Source {
    /// The recording's outcome for the step.
    Recording,
    /// A refusal: the recording holds the step but no result for it. It
    /// stands, since the recorded run may have performed the step.
    Unrecorded,
    /// A refusal: the re-run has left the recording, at its divergence or
    /// past its end. The tape declines the effect.
    Diverged,
}

/// What a tape gives one attempt: its outcome, what is recorded beside it,
/// and where the outcome came from.
#[derive(Clone, Debug, PartialEq)]
pub struct Played {
    pub effect: EffectName,
    pub attempt: Position,
    pub outcome: AttemptResult,
    pub recorded: Datum,
    pub source: Source,
    /// The tape, as the result row names the handler that gave it.
    pub binding: Binding,
}

impl Played {
    /// Whether the tape declines the effect: a handler placed after it may
    /// perform it instead.
    pub fn declined(&self) -> bool {
        self.source == Source::Diverged
    }
}

/// What a tape says of a re-run: the journal and pin it was made from, how
/// many recorded steps it plays and how many the re-run made, and the first
/// divergence, a recorded step the re-run never made among them.
#[derive(Clone, Debug, PartialEq)]
pub struct TapeReport {
    pub journal: CogId,
    pub closure: ClosurePin,
    pub steps: usize,
    pub made: usize,
    pub divergence: Option<Divergence>,
}

/// Rows a tape cannot be made from: no `admit` row first, or one that names
/// no closed procedure.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct NotATape(pub String);
```

<a name="chunk-tape-struct"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-struct`</sub>

```rust {#tape-struct}
/// An effect of the re-run the tape holds unmatched: its latest attempt,
/// its tag and its argument, and the machine's refusal when it refused the
/// effect before any handler.
#[derive(Clone, Debug)]
struct Waiting {
    attempt: Position,
    tag: Tag,
    arg: Datum,
    refused: Option<Refused>,
}

/// A handler made from one cog's journal.
#[derive(Clone, Debug)]
pub struct Tape {
    journal: CogId,
    closure: ClosurePin,
    /// The recorded steps, in issue order.
    tracks: Vec<Track>,
    /// The steps with a final outcome, in the order the recording wrote them.
    arrivals: Vec<usize>,
    /// Each interface's name, by pin.
    names: BTreeMap<InterfacePin, String>,
    /// Whether each recorded operation waits for durability, by tag.
    waits: BTreeMap<Tag, bool>,
    /// The interfaces the tape is installed for: only their steps play.
    installed: BTreeSet<InterfacePin>,
    /// Each of the re-run's effects matched to a step.
    matched: BTreeMap<EffectName, usize>,
    /// The re-run's effects not matched yet, earliest issued first.
    waiting: BTreeMap<EffectName, Waiting>,
    /// How many times each effect reached the tape.
    performs: BTreeMap<EffectName, u32>,
    divergence: Option<Divergence>,
    /// The steps the machine refused before any handler, in the order matched.
    refusals: Vec<RefusedStep>,
}
```

### Reading the journal

A tape reads its journal once. The `admit` row gives the journal's closed
procedure's pin, the installs (which are edges, what each is called, and
which operations wait for durability), and from there each `eff` row with
no earlier attempt is an effect, each later attempt names its first, and
each final result row settles the effect its attempt belongs to. A
withdrawal is an effect on the machine's own interface whose result says
what came of it; one that says `never-performed` drops the step it
withdrew.

<a name="chunk-tape-from-journal"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-from-journal`</sub>

```rust {#tape-from-journal}
impl Tape {
    /// The tape of the journal `rows`, read in order from its `admit` row:
    /// its steps are the effects on edges.
    pub fn from_journal(rows: &[Recorded<Row>]) -> Result<Tape, NotATape> {
        Tape::from_rows(rows, |handler| matches!(handler, HandlerRef::Edge(_)))
    }

    /// The tape of a whole run: its steps are every effect the run issued
    /// but a load, whatever answered it. A receive's step is answered by
    /// the arrival that answered it.
    pub fn of_run(rows: &[Recorded<Row>]) -> Result<Tape, NotATape> {
        Tape::from_rows(rows, |handler| !matches!(handler, HandlerRef::Machine(MachineHandler::Load)))
    }

    /// The tape of `rows`, its steps the effects on the installs whose
    /// handler `plays`.
    fn from_rows(rows: &[Recorded<Row>], plays: impl Fn(&HandlerRef) -> bool) -> Result<Tape, NotATape> {
        let Some(Recorded { execution: journal, row: Row { body: Body::Admit(admit), .. }, .. }) = rows.first() else {
            return Err(NotATape("the rows do not begin with an admit row".into()));
        };
        let closure = admit.closure.clone().ok_or_else(|| NotATape("its admit row names no closed procedure".into()))?;
        let edges: Vec<bool> = admit.installs.iter().map(|install| plays(&install.handler)).collect();
        let mut tape = Tape {
            journal: journal.clone(), closure, tracks: Vec::new(), arrivals: Vec::new(),
            names: admit.installs.iter().map(|install| (install.interface.clone(), install.name.clone())).collect(),
            waits: admit.installs.iter().flat_map(|install| install.ops.iter().map(|(op, declared)| {
                (Tag { interface: install.interface.clone(), op: op.clone() }, declared.durability().waits())
            })).collect(),
            installed: BTreeSet::new(), matched: BTreeMap::new(), waiting: BTreeMap::new(), performs: BTreeMap::new(),
            divergence: None, refusals: Vec::new(),
        };
        let mut steps: BTreeMap<Position, Track> = BTreeMap::new();
        let mut firsts: BTreeMap<Position, Position> = BTreeMap::new();
        let mut withdrawals: BTreeMap<Position, Position> = BTreeMap::new();
        let mut never_performed = BTreeSet::new();
        for recorded in &rows[1..] {
            let at = recorded.position;
            match &recorded.row.body {
                Body::Eff(eff) => match eff.attempt_of {
                    Some(first) => {
                        firsts.insert(at, first);
                    }
                    None if is_machine_interface(&eff.tag.interface.0) && eff.tag.op.0 == "withdraw" => {
                        if let Some(withdrew) = match &eff.arg { Datum::Integer(first) => first.to_u64(), _ => None } {
                            withdrawals.insert(at, withdrew);
                        }
                    }
                    None => {
                        firsts.insert(at, at);
                        if eff.handle.is_some_and(|handle| edges.get(handle.0 as usize) == Some(&true)) {
                            let effect = TapeEffect {
                                interface: tape.name_of(&eff.tag.interface), tag: eff.tag.clone(), arg: eff.arg.clone(),
                            };
                            steps.insert(at, Track { effect, any: false, standing: false, waits: eff.class.waits(), outcome: None, play: Play::Due });
                        }
                    }
                },
                Body::EffResult(result) if result.outcome.is_final() => {
                    if let Some(withdrew) = withdrawals.get(&result.answers) {
                        if let AttemptResult::Returned(Datum::Map(came)) = &result.outcome {
                            if came.get("withdrawn") == Some(&Datum::Text("never-performed".into())) {
                                never_performed.insert(*withdrew);
                            }
                        }
                    }
                    let step = firsts.get(&result.answers).and_then(|first| steps.get_mut(first));
                    if let Some(step) = step.filter(|step| step.outcome.is_none()) {
                        step.outcome = Some((at, result.outcome.clone()));
                    }
                }
                Body::Input(InputBody::Arrival { answers, value, .. }) => {
                    let step = firsts.get(answers).and_then(|first| steps.get_mut(first));
                    if let Some(step) = step.filter(|step| step.outcome.is_none()) {
                        step.outcome = Some((at, AttemptResult::Returned(value.clone())));
                    }
                }
                _ => {}
            }
        }
        tape.tracks = steps.into_iter()
            .filter(|(first, step)| !never_performed.contains(first)
                && !matches!(step.outcome, Some((_, AttemptResult::Refused(_)))))
            .map(|(_, step)| step).collect();
        let mut arrivals: Vec<(Position, usize)> = tape.tracks.iter().enumerate()
            .filter_map(|(track, step)| step.outcome.as_ref().map(|(at, _)| (*at, track))).collect();
        arrivals.sort();
        tape.arrivals = arrivals.into_iter().map(|(_, track)| track).collect();
        Ok(tape)
    }

    fn name_of(&self, interface: &InterfacePin) -> String {
        self.names.get(interface).cloned().unwrap_or_else(|| interface.0.clone())
    }
}
```

### Written by hand

A tape need not come from a journal. Trying code that performs effects
wants stand-ins that answer the same way every time: an agent that answers
turns from a list, a clock that reads what the person set, a store with
canned content. Each is a tape written by hand: its steps are entries,
each the effect it answers and the outcome it gives, in the order they are
answered. A hand-written step may answer its operation whatever the
argument, as an agent's next turn does; one that names an argument
answers only that argument. Everything else is the tape's: steps are
matched in issue order, an effect the script does not hold is the
divergence and is refused with the report, and nothing past the script is
made up. A script performs nothing in the world, so no step waits for
durability.

A hand-written step may also **stand**: it answers every effect it
matches, as often as it is asked, and is never used up, as a clock reads
the time the person set until it is set again, or a store holds a key's
content. An effect is matched against the standing steps first, then
against the next step due; standing steps are no steps of the sequence,
so they neither count among its steps nor keep it from its end.

The tape's journal is `script:<name>`, and its pin is the BLAKE3 of the
entries' canonical bytes, so a re-run's admit row names which script
answered it, and two scripts with one name are told apart by their pins.

<a name="chunk-tape-scripted"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-scripted`</sub>

```rust {#tape-scripted}
/// One step of a tape written by hand: the effect it answers, on the
/// interface installed under `interface`, the argument it answers (`None`:
/// any), the outcome it gives, and whether it stands, answering every
/// effect it matches.
#[derive(Clone, Debug, PartialEq)]
pub struct Scripted {
    pub interface: String,
    pub tag: Tag,
    pub arg: Option<Datum>,
    pub outcome: AttemptResult,
    pub standing: bool,
}

impl Scripted {
    /// As a value: `{interface, pin, op, arg, outcome}`, `arg` a list of
    /// none or one.
    pub fn to_datum(&self) -> Datum {
        Datum::Map(BTreeMap::from([
            ("interface".to_string(), Datum::Text(self.interface.clone())),
            ("pin".to_string(), Datum::Text(self.tag.interface.0.clone())),
            ("op".to_string(), Datum::Text(self.tag.op.0.clone())),
            ("arg".to_string(), Datum::List(self.arg.iter().cloned().collect())),
            ("outcome".to_string(), spell_outcome(&self.outcome)),
            ("standing".to_string(), Datum::Bool(self.standing)),
        ]))
    }
}

impl Tape {
    /// A tape written by hand, named `name`: each entry a step, answered in
    /// order.
    pub fn scripted(name: &str, entries: Vec<Scripted>) -> Tape {
        let spelled = Datum::List(entries.iter().map(Scripted::to_datum).collect());
        let closure = ClosurePin(format!("b3:{}", blake3::hash(&spelled.to_cbor()).to_hex()));
        let names = entries.iter().map(|entry| (entry.tag.interface.clone(), entry.interface.clone())).collect();
        let tracks: Vec<Track> = entries.into_iter().enumerate().map(|(at, entry)| Track {
            effect: TapeEffect { interface: entry.interface, tag: entry.tag, arg: entry.arg.clone().unwrap_or(Datum::Null) },
            any: entry.arg.is_none(), standing: entry.standing, waits: false,
            outcome: Some((at as Position, entry.outcome)), play: Play::Due,
        }).collect();
        let arrivals = (0..tracks.len()).filter(|&track| !tracks[track].standing).collect();
        Tape {
            journal: CogId::new(format!("script:{name}")), closure, arrivals, tracks, names,
            waits: BTreeMap::new(), installed: BTreeSet::new(), matched: BTreeMap::new(), waiting: BTreeMap::new(),
            performs: BTreeMap::new(), divergence: None, refusals: Vec::new(),
        }
    }

    /// The tape with its first `made` steps answered already: a script
    /// that resumes where a journal shows it left off. Standing steps are
    /// never used up, so they are not counted.
    pub fn resumed(mut self, made: usize) -> Tape {
        for track in self.tracks.iter_mut().filter(|track| !track.standing).take(made) {
            track.play = Play::Given;
        }
        self
    }
}
```

### Installing

Installing the tape for an interface is the recording's install with the
tape as its handler. The artifact names the journal and its pin, so the
re-run's closed procedure, which binds its handlers, has a pin of its own
that names the tape.

<a name="chunk-tape-install"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-install`</sub>

```rust {#tape-install}
impl Tape {
    /// Install the tape for `install`'s interface: the same install, its
    /// handler the tape. Only installed interfaces' steps play.
    pub fn install(&mut self, install: &Install) -> Install {
        self.installed.insert(install.interface.clone());
        self.names.entry(install.interface.clone()).or_insert_with(|| install.name.clone());
        Install { handler: HandlerRef::Edge(self.binding(&install.interface)), ..install.clone() }
    }

    /// Read the steps recorded on the interface pinned `recorded` as steps
    /// on `live`, the same interface under the pin a later formula gives
    /// it: how many steps it renamed. The journal is not touched.
    pub fn alias(&mut self, recorded: &InterfacePin, live: &InterfacePin) -> usize {
        let mut renamed = 0;
        for track in self.tracks.iter_mut().filter(|track| track.effect.tag.interface == *recorded) {
            track.effect.tag.interface = live.clone();
            renamed += 1;
        }
        if let Some(name) = self.names.remove(recorded) {
            self.names.entry(live.clone()).or_insert(name);
        }
        let waits: Vec<(Tag, bool)> = self.waits.iter().filter(|(tag, _)| tag.interface == *recorded)
            .map(|(tag, waits)| (tag.clone(), *waits)).collect();
        for (tag, waits) in waits {
            self.waits.remove(&tag);
            self.waits.insert(Tag { interface: live.clone(), op: tag.op }, waits);
        }
        renamed
    }

    /// The tape bound for `interface`.
    pub fn binding(&self, interface: &InterfacePin) -> Binding {
        Binding { artifact: self.artifact(), interface: interface.0.clone(), admission: self.closure.0.clone() }
    }

    /// The artifact a tape is bound as: the journal it plays and that
    /// journal's closed procedure's pin.
    pub fn artifact(&self) -> String {
        format!("tape:{}#{}", self.journal, self.closure.0)
    }

    /// The journal the tape was made from, and its closed procedure's pin.
    pub fn source(&self) -> (&CogId, &ClosurePin) {
        (&self.journal, &self.closure)
    }
}
```

### Playing

An effect reaches the tape as an attempt. A later attempt of an effect
the tape already holds or has matched, which recovery makes after a crash,
moves the hold to itself, or gets the same result again. A new effect
joins the effects waiting to be matched, and the tape matches what it can
in issue order; then every result whose turn has come is given.

<a name="chunk-tape-perform"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-perform`</sub>

```rust {#tape-perform}
impl Tape {
    /// Play the re-run's attempt `attempt` of `effect`, and give back every
    /// result now due, in the order the recording wrote them.
    pub fn perform(&mut self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> Vec<Played> {
        *self.performs.entry(effect.clone()).or_default() += 1;
        if let Some(&track) = self.matched.get(effect) {
            if self.tracks[track].standing {
                return vec![self.stand(track, effect.clone(), attempt)];
            }
            if let Play::Held { attempt: held, .. } = &mut self.tracks[track].play {
                *held = attempt;
                return Vec::new();
            }
            return vec![self.give(track, effect.clone(), attempt)];
        }
        if let Some(waiting) = self.waiting.get_mut(effect) {
            waiting.attempt = attempt;
            return Vec::new();
        }
        if let Some(divergence) = self.divergence.clone() {
            return vec![self.refuse(effect.clone(), attempt, &tag.interface, divergence)];
        }
        self.waiting.insert(effect.clone(), Waiting { attempt, tag: tag.clone(), arg: arg.clone(), refused: None });
        self.settle(false)
    }

    /// The machine refused the re-run's `effect` before any handler: it is
    /// matched like any effect, and the step it matches is made and refused,
    /// never given. A refused effect that matches no step is no step: the
    /// recording's machine refused it too, or it is on an interface the tape
    /// does not play. Gives back every result now due.
    pub fn refused(&mut self, effect: &EffectName, tag: &Tag, arg: &Datum, refused: &Refused) -> Vec<Played> {
        let known = self.matched.contains_key(effect) || self.waiting.contains_key(effect);
        if known || self.divergence.is_some() || !self.installed.contains(&tag.interface) {
            return Vec::new();
        }
        let attempt = effect.first;
        self.waiting.insert(effect.clone(), Waiting { attempt, tag: tag.clone(), arg: arg.clone(), refused: Some(refused.clone()) });
        self.settle(false)
    }

    /// The embedder has nothing left to carry out. An effect the tape holds
    /// for a world-changing one issued before it waits in vain: the re-run
    /// diverged there.
    pub fn idle(&mut self) -> Vec<Played> {
        if self.waiting.is_empty() {
            return Vec::new();
        }
        self.settle(true)
    }

    /// Match the earliest-issued waiting effect against the earliest step
    /// not yet made, for as long as they match. An effect that differs
    /// from a step waiting for durability, and does not wait itself, is
    /// held, unless `idle`; a refused effect that differs otherwise is no
    /// step and is let go; any other difference is the divergence, and
    /// every waiting effect the machine did not refuse is refused with it.
    fn settle(&mut self, idle: bool) -> Vec<Played> {
        let mut played = Vec::new();
        while let Some((effect, waiting)) = self.waiting.first_key_value().map(|(effect, waiting)| (effect.clone(), waiting.clone())) {
            if let (Some(track), None) = (self.standing_for(&waiting), &waiting.refused) {
                self.waiting.remove(&effect);
                self.matched.insert(effect.clone(), track);
                played.push(self.stand(track, effect, waiting.attempt));
                continue;
            }
            let next = self.next_due();
            let matches = next.is_some_and(|track| {
                self.tracks[track].effect.tag == waiting.tag
                    && (self.tracks[track].any || self.tracks[track].effect.arg.to_cbor() == waiting.arg.to_cbor())
            });
            if let (Some(track), true) = (next, matches) {
                self.waiting.remove(&effect);
                self.matched.insert(effect.clone(), track);
                self.tracks[track].play = match waiting.refused {
                    Some(refused) => {
                        self.refusals.push(RefusedStep { step: self.step_of(track), recorded: self.tracks[track].effect.clone(), refused });
                        Play::Refused
                    }
                    None => Play::Held { effect, attempt: waiting.attempt },
                };
                played.extend(self.release(false));
                continue;
            }
            let overtaking = next.is_some_and(|track| self.tracks[track].waits)
                && !self.waits.get(&waiting.tag).copied().unwrap_or(false);
            if overtaking && !idle {
                break;
            }
            if waiting.refused.is_some() {
                self.waiting.remove(&effect);
                continue;
            }
            let divergence = Divergence {
                step: next.map_or_else(|| self.steps(), |track| self.step_of(track)),
                recorded: next.map(|track| self.tracks[track].effect.clone()),
                new: Some(TapeEffect { interface: self.name_of(&waiting.tag.interface), tag: waiting.tag, arg: waiting.arg }),
            };
            self.divergence = Some(divergence.clone());
            played.extend(self.release(true));
            for (effect, waiting) in std::mem::take(&mut self.waiting).into_iter().filter(|(_, waiting)| waiting.refused.is_none()) {
                played.push(self.refuse(effect, waiting.attempt, &waiting.tag.interface, divergence.clone()));
            }
        }
        played
    }

    /// The earliest step not yet made among the installed interfaces'.
    fn next_due(&self) -> Option<usize> {
        (0..self.tracks.len()).find(|&track| {
            self.installed.contains(&self.tracks[track].effect.tag.interface) && !self.tracks[track].standing
                && self.tracks[track].play == Play::Due
        })
    }

    /// The standing step on an installed interface that answers `waiting`.
    fn standing_for(&self, waiting: &Waiting) -> Option<usize> {
        (0..self.tracks.len()).find(|&track| {
            let step = &self.tracks[track];
            step.standing && self.installed.contains(&step.effect.tag.interface) && step.effect.tag == waiting.tag
                && (step.any || step.effect.arg.to_cbor() == waiting.arg.to_cbor())
        })
    }

    /// How many steps play: those on installed interfaces, standing ones
    /// aside.
    fn steps(&self) -> usize {
        self.tracks.iter().filter(|step| !step.standing && self.installed.contains(&step.effect.tag.interface)).count()
    }

    /// The step `track` is, counted over the installed interfaces' steps,
    /// standing ones aside.
    fn step_of(&self, track: usize) -> usize {
        self.tracks[..track].iter().filter(|step| !step.standing && self.installed.contains(&step.effect.tag.interface)).count()
    }
}
```

A held result is given when its turn comes. Steps the recording left
without a result have no place in its order, so they are given as soon as
they are made; the rest go in the order the recording wrote them, stopping
at the first the re-run has not made. After a divergence nothing waits:
the order is no longer the recording's.

<a name="chunk-tape-release"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-release`</sub>

```rust {#tape-release}
impl Tape {
    /// Give every held result whose turn has come; with `all`, every held
    /// result.
    fn release(&mut self, all: bool) -> Vec<Played> {
        let unrecorded = (0..self.tracks.len()).filter(|&track| self.tracks[track].outcome.is_none());
        let order: Vec<usize> = unrecorded.chain(self.arrivals.iter().copied()).collect();
        let mut played = Vec::new();
        for track in order {
            if !self.installed.contains(&self.tracks[track].effect.tag.interface) {
                continue;
            }
            match self.tracks[track].play.clone() {
                Play::Held { effect, attempt } => played.push(self.give(track, effect, attempt)),
                Play::Due if !all && self.tracks[track].outcome.is_some() => break,
                _ => {}
            }
        }
        played
    }

    /// The recorded result of `track`, given to `effect`'s attempt; a
    /// refusal when the recording holds none.
    fn give(&mut self, track: usize, effect: EffectName, attempt: Position) -> Played {
        let step = self.step_of(track);
        self.tracks[track].play = Play::Given;
        let binding = self.binding(&self.tracks[track].effect.tag.interface);
        let mut recorded = self.provenance(step);
        match self.tracks[track].outcome.clone() {
            Some((_, outcome)) => {
                Played { effect, attempt, outcome, recorded: Datum::Map(recorded), source: Source::Recording, binding }
            }
            None => {
                recorded.insert("unrecorded".into(), Datum::Bool(true));
                let why = format!("the tape holds no result for step {step}");
                Played {
                    effect, attempt, outcome: AttemptResult::Failed(EdgeFailure::Refused(why)), recorded: Datum::Map(recorded),
                    source: Source::Unrecorded, binding,
                }
            }
        }
    }

    /// The outcome of the standing step `track`, given to `effect`'s
    /// attempt; the step stays to answer the next.
    fn stand(&self, track: usize, effect: EffectName, attempt: Position) -> Played {
        let mut recorded = self.provenance(self.step_of(track));
        recorded.insert("standing".into(), Datum::Bool(true));
        let binding = self.binding(&self.tracks[track].effect.tag.interface);
        let outcome = self.tracks[track].outcome.clone().map_or_else(
            || AttemptResult::Failed(EdgeFailure::Refused("a standing step holds no result".into())), |(_, outcome)| outcome);
        Played { effect, attempt, outcome, recorded: Datum::Map(recorded), source: Source::Recording, binding }
    }

    /// The refusal an effect on `interface` gets once the re-run has
    /// diverged.
    fn refuse(&self, effect: EffectName, attempt: Position, interface: &InterfacePin, divergence: Divergence) -> Played {
        let mut recorded = self.provenance(divergence.step);
        recorded.insert("diverged".into(), divergence.to_datum());
        let outcome = AttemptResult::Failed(EdgeFailure::Refused(divergence.to_string()));
        let binding = self.binding(interface);
        Played { effect, attempt, outcome, recorded: Datum::Map(recorded), source: Source::Diverged, binding }
    }

    /// What every result the tape gives records beside it: the journal and
    /// pin the tape was made from, and the step.
    fn provenance(&self, step: usize) -> BTreeMap<String, Datum> {
        BTreeMap::from([("tape".to_string(), Datum::Map(BTreeMap::from([
            ("journal".to_string(), Datum::Text(self.journal.to_string())),
            ("closure".to_string(), Datum::Text(self.closure.0.clone())),
            ("step".to_string(), Datum::Integer((step as u64).into())),
        ])))])
    }
}
```

### Probing and the report

A tape changes nothing in the world, so its probe has an exact answer. An
effect the tape gave a recorded value happened, with that value; anything
else did not, and recovery may perform it again, which reaches the tape
again and gets the same result.

<a name="chunk-tape-report"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-report`</sub>

```rust {#tape-report}
impl Tape {
    /// Whether the tape gave `effect` a recorded value.
    pub fn probe(&self, effect: &EffectName) -> Probed {
        let given = self.matched.get(effect).copied().filter(|track| self.tracks[*track].play == Play::Given);
        match given.and_then(|track| self.tracks[track].outcome.as_ref().map(|(_, outcome)| (track, outcome))) {
            Some((track, AttemptResult::Returned(value))) => Probed::Happened(EffectResult {
                value: value.clone(), recorded: Some(self.provenance(self.step_of(track))), typed: None,
            }),
            _ => Probed::NotHappened("the tape gave this effect no recorded value".into()),
        }
    }

    /// What the tape says of the re-run so far: its divergence, or else the
    /// first recorded step the re-run has not made.
    pub fn report(&self) -> TapeReport {
        let missing = (0..self.tracks.len())
            .find(|&track| self.installed.contains(&self.tracks[track].effect.tag.interface)
                && !self.tracks[track].standing && self.tracks[track].play == Play::Due)
            .map(|track| Divergence { step: self.step_of(track), recorded: Some(self.tracks[track].effect.clone()), new: None });
        TapeReport {
            journal: self.journal.clone(), closure: self.closure.clone(), steps: self.steps(),
            made: self.matched.values().filter(|&&track| !self.tracks[track].standing).count(),
            divergence: self.divergence.clone().or(missing),
        }
    }

    /// How many times each effect reached the tape.
    pub fn performs(&self) -> &BTreeMap<EffectName, u32> {
        &self.performs
    }

    /// The steps the re-run made and the machine refused before any
    /// handler, in the order they were matched.
    pub fn refusals(&self) -> &[RefusedStep] {
        &self.refusals
    }
}
```

### In the simulated world

The simulated world (`x0k:implementation/platform/runtime-conformance`)
hands each attempt on an edge to its handler's `give`, which may give
back outcomes for earlier attempts too, tells a handler through `refused`
of each effect bound to it that the machine refused before any handler,
and calls each handler's `idle` when it has nothing else to carry out. The tape is shared between the
world, which holds it as the handler, and whoever reads its report.

<a name="chunk-tape-sim"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-sim`</sub>

```rust {#tape-sim}
/// A tape the simulated world holds as a handler, shared with whoever
/// reads its report.
#[cfg(any(test, feature = "sim"))]
#[derive(Clone, Debug)]
pub struct SharedTape(pub std::rc::Rc<std::cell::RefCell<Tape>>);

#[cfg(any(test, feature = "sim"))]
impl SharedTape {
    fn given(played: Played) -> crate::sim::Given {
        crate::sim::Given {
            declined: played.declined(), effect: played.effect, attempt: played.attempt, outcome: played.outcome,
            recorded: Some(played.recorded), binding: Some(played.binding),
        }
    }
}

#[cfg(any(test, feature = "sim"))]
impl crate::sim::Handler for SharedTape {
    /// A tape gives its results through `give`, in the recording's order.
    /// Called on its own it performs nothing and says so, and recovery
    /// performs the effect again.
    fn perform(&mut self, _: &EffectName, _: &Tag, _: &Datum) -> AttemptResult {
        AttemptResult::NotSent("a tape gives its results in the recording's order, through give".into())
    }

    fn give(&mut self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> Vec<crate::sim::Given> {
        self.0.borrow_mut().perform(effect, attempt, tag, arg).into_iter().map(SharedTape::given).collect()
    }

    fn idle(&mut self) -> Vec<crate::sim::Given> {
        self.0.borrow_mut().idle().into_iter().map(SharedTape::given).collect()
    }

    fn refused(&mut self, effect: &EffectName, tag: &Tag, arg: &Datum, refused: &Refused) -> Vec<crate::sim::Given> {
        self.0.borrow_mut().refused(effect, tag, arg, refused).into_iter().map(SharedTape::given).collect()
    }

    fn probe(&mut self, effect: &EffectName) -> Probed {
        self.0.borrow().probe(effect)
    }

    fn performs(&self) -> BTreeMap<EffectName, u32> {
        self.0.borrow().performs.clone()
    }
}
```

## Re-running a whole run

A change to a procedure is judged by running it against what the
unchanged procedure did: every effect answered from the recording, and
the first point where it asks something different reported. That is a
re-run in `core-and-edges` §7's sense, a new closure heard through a tape,
of the whole run rather than of its edges alone. The tape of a run
(`Tape::of_run`) plays every effect the run issued, on the machine's own
handlers as on edges. A receive is answered by the arrival that answered
it; a reply, an egress, the clock and a call to another cog by their
recorded results. Only a load is left to the machine: its pin is content,
so it is answered from the seeds the recording loaded.

`rerun_whole` admits the changed program on the simulated machine with
the recorded run's input and installs, every install bound to that tape
but a load, in a world that holds the tape and nothing else. So nothing
the re-run does reaches anything real. It runs the program until nothing
is left to do, under a budget whose total bounds a program that runs
away. It answers what the tape found, how the recording ended, how the
re-run ended, and the re-run's own journal.

A re-run matches when the program made every recorded step as recorded
and, if the recording ended, ended the same way. A recording that has not
ended, such as a session still running, matches when the program makes
every recorded step as recorded. What the program does past the
recording's end is not judged.

A re-run cannot make again what came into the run from outside its
effects, or what needs another journal. A run that holds an interrupt, a
revocation, a handle granted while it ran, an evolve, a spawn or a read
of another execution's journal is refused, naming the row.

<a name="chunk-tape-rerun-whole"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-rerun-whole`</sub>

```rust {#tape-rerun-whole}
/// Why a recorded run cannot be re-run whole.
#[cfg(any(test, feature = "sim"))]
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum NotRerunnable {
    /// The rows make no tape.
    NotATape(String),
    /// The row at `at` holds `what`, which a re-run cannot make again.
    Holds { at: Position, what: &'static str },
}

#[cfg(any(test, feature = "sim"))]
impl fmt::Display for NotRerunnable {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            NotRerunnable::NotATape(why) => write!(f, "{why}"),
            NotRerunnable::Holds { at, what } => write!(f, "the run holds {what} at row {at}, which a re-run cannot make again"),
        }
    }
}

/// What re-running a program against a whole recorded run found: the
/// tape's report, how the recording ended and how the re-run did (`None` for one
/// that has not), and the re-run's own journal.
#[cfg(any(test, feature = "sim"))]
#[derive(Clone, Debug)]
pub struct WholeRerun {
    pub report: TapeReport,
    pub recorded: Option<Ended>,
    pub rerun: Option<Ended>,
    pub rows: Vec<Recorded<Row>>,
}

#[cfg(any(test, feature = "sim"))]
impl WholeRerun {
    /// Whether the program made every recorded step as recorded and, if
    /// the recording ended, ended the same way. Past the end of a recording
    /// that has not ended, nothing is judged.
    pub fn matched(&self) -> bool {
        match (&self.report.divergence, &self.recorded) {
            (None, recorded) => recorded.is_none() || self.rerun == *recorded,
            (Some(divergence), None) => divergence.recorded.is_none() && divergence.step >= self.report.steps,
            (Some(_), Some(_)) => false,
        }
    }
}

/// What in `rows` a re-run cannot make again, and where.
#[cfg(any(test, feature = "sim"))]
fn not_rerunnable(rows: &[Recorded<Row>], installs: &[Install]) -> Option<NotRerunnable> {
    rows.iter().find_map(|recorded| {
        let what = match &recorded.row.body {
            Body::Input(InputBody::Interrupted { .. }) => "an interrupt",
            Body::Input(InputBody::Revoked { .. }) => "a revocation",
            Body::Input(InputBody::Granted { .. }) => "a handle granted while it ran",
            Body::Input(InputBody::Withdrawn { .. } | InputBody::WithdrawnFor { .. }) => "a withdrawal of a request's answers",
            Body::Evolve(_) => "an evolve",
            Body::Eff(eff) => match eff.handle.and_then(|handle| installs.get(handle.0 as usize)).map(|install| &install.handler) {
                Some(HandlerRef::Machine(MachineHandler::Spawn)) => "a spawn",
                Some(HandlerRef::Machine(MachineHandler::JournalRead)) => "a read of another execution's journal",
                _ => return None,
            },
            _ => return None,
        };
        Some(NotRerunnable::Holds { at: recorded.position, what })
    })
}

/// Re-run `program`, under the name `name`, against the whole recorded run
/// `rows`: admitted on the simulated machine with the run's input and
/// installs, each bound to the tape of the run but a load, which `seeds`
/// answer by its pin, in a world holding nothing else, and run under
/// `budget` until nothing is left to do.
#[cfg(any(test, feature = "sim"))]
pub fn rerun_whole<A: crate::adapter::Adapter>(adapter: A, name: &str, program: A::Program, rows: &[Recorded<Row>],
    seeds: &dyn crate::install::SeedSource, budget: crate::budget::Budget) -> Result<WholeRerun, NotRerunnable> {
    let mut tape = Tape::of_run(rows).map_err(|not| NotRerunnable::NotATape(not.0))?;
    let Some(Body::Admit(admit)) = rows.first().map(|recorded| &recorded.row.body) else {
        return Err(NotRerunnable::NotATape("the rows do not begin with an admit row".into()));
    };
    if let Some(refused) = not_rerunnable(rows, &admit.installs) {
        return Err(refused);
    }
    let installs = admit.installs.iter().map(|install| match install.handler {
        HandlerRef::Machine(MachineHandler::Load) => install.clone(),
        _ => tape.install(install),
    }).collect();
    let artifact = tape.artifact();
    let tape = SharedTape(std::rc::Rc::new(std::cell::RefCell::new(tape)));
    let mut world = crate::sim::World::default().handler(&artifact, tape.clone(), false);
    world.pins = crate::install::seeds_loaded(rows, seeds);
    let adapter_name = adapter.caps().name;
    let mut sim = crate::sim::Sim::new(adapter, BTreeMap::from([(name.to_string(), program)]), world);
    let cog = sim.admit(crate::machine::CogSpec {
        adapter: adapter_name, program: name.to_string(), interpreter: admit.interpreter.clone(),
        input: admit.input.clone(), installs, budget, nonce: admit.nonce.clone(), contained: false, rests_on_input: admit.rests_on_input,
    });
    sim.run(None);
    let rerun = match sim.machine.status(cog) {
        Some(crate::machine::Status::Ended(ended)) => Some(ended.clone()),
        _ => None,
    };
    let journal = sim.machine.cog_id(cog).cloned();
    let recorded = match rows.last().map(|recorded| &recorded.row.body) {
        Some(Body::Terminal(ended)) => Some(ended.clone()),
        _ => None,
    };
    let report = tape.0.borrow().report();
    Ok(WholeRerun { report, recorded, rerun, rows: journal.map(|journal| sim.world.store.read(&journal)).unwrap_or_default() })
}
```


## Tests

The suite records script cogs on the simulated machine
(`x0k:implementation/platform/runtime-conformance`) and re-runs changed
procedures with the recording's tape installed in a world that holds no
other edge, so anything the tape did not give would sit unperformed. It
holds that an exact re-run plays every step, that a changed argument, an
extra effect and a missing one are each reported at the right step, that
results reach the re-run in the order the recording wrote them, that a
world-changing effect held for durability keeps its step while a swap of
the two kinds diverges, that a read held for a world-changing effect that
never comes diverges once the world is idle, and that a step the recording
left without a result is refused rather than made up, and that a re-run
under a narrower grant hears the machine's refusal at the effect its grant
refuses, before the tape, with no divergence. Installed as
`first-of(tape, live)`, the same recordings make forks: one that leaves the
recording at a step performs live from that step, one that matches it
never reaches the live handlers, one that runs past the end of its
recording performs live past the end, a step left without a result is
still refused, and a fork crashed at every command boundary ends as it
does uncrashed and counts nothing twice.

<a name="chunk-tape-tests-fixtures"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-tests-fixtures`</sub>

```rust {#tape-tests-fixtures}
#[cfg(test)]
mod tests {
    use std::cell::RefCell;
    use std::rc::Rc;

    use x0k_runtime_contract::{ArgumentScopes, Binding, Declaration};
    // Under wasm32 the suite's tests run through wasm-bindgen-test.
    #[cfg(target_arch = "wasm32")]
    use wasm_bindgen_test::wasm_bindgen_test as test;

    use super::*;
    use crate::budget::Budget;
    use crate::ids::OpName;
    use crate::machine::CogSpec;
    use crate::row::Ended;
    use crate::sim::{clock_install, counter_and_clock, counter_install, terminal, Clock, Script, ScriptFn, ScriptStep, Sim, World};

    fn int(n: u64) -> Datum {
        Datum::Integer(n.into())
    }

    fn count(heard: &[Datum], at: usize) -> u64 {
        match heard.get(at) {
            Some(Datum::Integer(n)) => n.to_u64().unwrap_or(0),
            _ => 0,
        }
    }

    /// The recording: count by one, read the clock, count by what the first
    /// count gave, and end with the two counts' sum.
    fn counts_twice(heard: &[Datum]) -> ScriptStep {
        match heard.len() {
            0 => ScriptStep::Call { interface: "Counter", op: "next", arg: int(1) },
            1 => ScriptStep::Call { interface: "Clock", op: "now", arg: Datum::Null },
            2 => ScriptStep::Call { interface: "Counter", op: "next", arg: int(count(heard, 0)) },
            _ => ScriptStep::Finish(int(count(heard, 0) + count(heard, 2))),
        }
    }

    /// Its last count by one more.
    fn counts_more(heard: &[Datum]) -> ScriptStep {
        match heard.len() {
            2 => ScriptStep::Call { interface: "Counter", op: "next", arg: int(count(heard, 0) + 1) },
            _ => counts_twice(heard),
        }
    }

    /// One more clock read after the last count.
    fn reads_again(heard: &[Datum]) -> ScriptStep {
        match heard.len() {
            3 => ScriptStep::Call { interface: "Clock", op: "now", arg: Datum::Null },
            4 => ScriptStep::Finish(Datum::Null),
            _ => counts_twice(heard),
        }
    }

    /// Ends before the last count.
    fn counts_once(heard: &[Datum]) -> ScriptStep {
        match heard.len() {
            2 => ScriptStep::Finish(int(count(heard, 0))),
            _ => counts_twice(heard),
        }
    }

    /// The ticket a `[ticket, value]` it heard names.
    fn ticket(heard: &Datum) -> u32 {
        match heard {
            Datum::List(pair) => count(pair, 0) as u32,
            _ => u32::MAX,
        }
    }

    /// Having issued two effects without waiting: wait on both, then on the
    /// other, and end with the two `[ticket, value]`s in the order heard.
    fn hears_both(heard: &[Datum]) -> ScriptStep {
        match heard.len() {
            2 => ScriptStep::Wait(vec![0, 1]),
            3 => ScriptStep::Wait(vec![1 - ticket(&heard[2])]),
            _ => ScriptStep::Finish(Datum::List(heard[2..4].to_vec())),
        }
    }

    /// Two reads of a slow interface no handler holds.
    fn slow_both(heard: &[Datum]) -> ScriptStep {
        match heard.len() {
            0 => ScriptStep::Issue { interface: "Slow", op: "get", arg: int(1) },
            1 => ScriptStep::Issue { interface: "Slow", op: "get", arg: int(2) },
            _ => hears_both(heard),
        }
    }

    /// A count, which waits for durability, and a clock read issued after it.
    fn count_and_read(heard: &[Datum]) -> ScriptStep {
        match heard.len() {
            0 => ScriptStep::Issue { interface: "Counter", op: "next", arg: int(1) },
            1 => ScriptStep::Issue { interface: "Clock", op: "now", arg: Datum::Null },
            _ => hears_both(heard),
        }
    }

    /// Read the clock, then count by one.
    fn read_then_count(heard: &[Datum]) -> ScriptStep {
        match heard.len() {
            0 => ScriptStep::Call { interface: "Clock", op: "now", arg: Datum::Null },
            1 => ScriptStep::Call { interface: "Counter", op: "next", arg: int(1) },
            _ => ScriptStep::Finish(Datum::Null),
        }
    }

    /// Count by one, then read the clock.
    fn count_then_read(heard: &[Datum]) -> ScriptStep {
        match heard.len() {
            0 => ScriptStep::Call { interface: "Counter", op: "next", arg: int(1) },
            1 => ScriptStep::Call { interface: "Clock", op: "now", arg: Datum::Null },
            _ => ScriptStep::Finish(Datum::Null),
        }
    }

    /// Read the clock alone, without the count before it.
    fn reads_only(heard: &[Datum]) -> ScriptStep {
        match heard.len() {
            0 => ScriptStep::Issue { interface: "Clock", op: "now", arg: Datum::Null },
            1 => ScriptStep::Wait(vec![0]),
            _ => ScriptStep::Finish(Datum::List(heard.to_vec())),
        }
    }

    /// A read of an interface whose artifact no handler holds: a hand gives
    /// its results.
    fn slow_install() -> Install {
        Install {
            interface: InterfacePin("pin:slow".into()), name: "Slow".into(),
            ops: [(OpName("get".into()), Declaration::read())].into_iter().collect(),
            handler: HandlerRef::Edge(Binding { artifact: "slow".into(), interface: "pin:slow".into(), admission: "sim".into() }),
            scopes: Default::default(), shapes: Default::default(),
        }
    }

    fn spec(program: &str, installs: Vec<Install>) -> CogSpec {
        CogSpec {
            adapter: "script", program: program.into(), interpreter: Datum::Null, input: Datum::Null, installs,
            budget: Budget::default(), nonce: "tape-1".into(), contained: false, rests_on_input: false,
        }
    }

    fn sim(world: World) -> Sim<Script> {
        let programs: [(&str, ScriptFn); 12] = [
            ("counts-twice", counts_twice), ("counts-twice-again", counts_twice), ("counts-more", counts_more),
            ("reads-again", reads_again), ("counts-once", counts_once), ("slow-both", slow_both),
            ("count-and-read", count_and_read), ("count-and-read-again", count_and_read),
            ("read-then-count", read_then_count), ("count-then-read", count_then_read), ("reads-only", reads_only),
            ("reads-mail-and-notes", reads_mail_and_notes),
        ];
        Sim::new(Script, programs.into_iter().map(|(name, program)| (name.to_string(), program)).collect(), world)
    }

    fn counter_and_clock_installs() -> Vec<Install> {
        vec![counter_install(true), clock_install()]
    }

    /// Run `program` to its end in `world`: its journal.
    fn record(program: &str, installs: Vec<Install>, world: World) -> Vec<Recorded<Row>> {
        let mut sim = sim(world);
        let cog = sim.admit(spec(program, installs));
        sim.run(None);
        let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
        sim.world.store.read(&cog_id)
    }

    /// A re-run of `program` with the tape of `rows` installed for every
    /// edge the recording installed, in a world holding no other edge.
    struct Rerun {
        sim: Sim<Script>,
        rows: Vec<Recorded<Row>>,
        tape: SharedTape,
        artifact: String,
    }

    fn rerun(rows: &[Recorded<Row>], program: &str) -> Rerun {
        rerun_within(rows, program, &ArgumentScopes::default())
    }

    /// The re-run under a grant narrowed by `scopes`: each install's
    /// argument scopes narrowed by them.
    fn rerun_within(rows: &[Recorded<Row>], program: &str, scopes: &ArgumentScopes) -> Rerun {
        let mut tape = Tape::from_journal(rows).expect("a journal makes a tape");
        let Body::Admit(admit) = &rows[0].row.body else { unreachable!("from_journal read an admit row") };
        let installs = admit.installs.iter().map(|install| match install.handler {
            HandlerRef::Edge(_) => Install { scopes: install.scopes.narrowed_by(scopes), ..tape.install(install) },
            HandlerRef::Machine(_) => install.clone(),
        }).collect();
        let artifact = tape.artifact();
        let tape = SharedTape(Rc::new(RefCell::new(tape)));
        let mut sim = sim(World::default().handler(&artifact, tape.clone(), false));
        let cog = sim.admit(spec(program, installs));
        sim.run(None);
        let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
        let rows = sim.world.store.read(&cog_id);
        Rerun { sim, rows, tape, artifact }
    }

    fn ended(rows: &[Recorded<Row>]) -> Option<Ended> {
        match rows.last().map(|recorded| &recorded.row.body) {
            Some(Body::Terminal(ended)) => Some(ended.clone()),
            _ => None,
        }
    }

    fn effect(interface: &str, pin: &str, op: &str, arg: Datum) -> TapeEffect {
        TapeEffect { interface: interface.into(), tag: Tag { interface: InterfacePin(pin.into()), op: OpName(op.into()) }, arg }
    }

    /// The re-run's result rows, in the order written.
    fn results(rows: &[Recorded<Row>]) -> Vec<crate::row::ResultBody> {
        rows.iter().filter_map(|recorded| match &recorded.row.body {
            Body::EffResult(result) => Some(result.clone()),
            _ => None,
        }).collect()
    }

    /// The field `name` of a map.
    fn field<'a>(datum: &'a Datum, name: &str) -> Option<&'a Datum> {
        match datum {
            Datum::Map(fields) => fields.get(name),
            _ => None,
        }
    }
```

An exact re-run is the same procedure under another name: another closed
procedure, the same effects. Every step plays, the re-run ends where the
recording did, and nothing reached the counter.

<a name="chunk-tape-tests-exact"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-tests-exact`</sub>

```rust {#tape-tests-exact}
    #[test]
    fn an_exact_re_run_plays_every_step() {
        assert!(Tape::from_journal(&[]).is_err(), "no rows are no tape");
        let rows = record("counts-twice", counter_and_clock_installs(), counter_and_clock());
        assert_eq!(ended(&rows), Some(Ended::Value(int(3))));
        let run = rerun(&rows, "counts-twice-again");
        assert_eq!(ended(&run.rows), Some(Ended::Value(int(3))), "the re-run ends as the recording did");
        let Body::Admit(recorded) = &rows[0].row.body else { unreachable!() };
        let Body::Admit(admitted) = &run.rows[0].row.body else { unreachable!() };
        let report = run.tape.0.borrow().report();
        assert_eq!(report, TapeReport {
            journal: rows[0].execution.clone(), closure: recorded.closure.clone().expect("a pin"), steps: 3, made: 3,
            divergence: None,
        });
        assert_ne!(admitted.closure, recorded.closure, "a re-run is a new closed procedure");
        assert!(run.sim.held().is_empty(), "nothing waits for a hand");
        assert_eq!(run.sim.world.performs(&run.artifact), 3);
        for (step, result) in results(&run.rows).iter().enumerate() {
            assert_eq!(result.binding.as_ref().map(|binding| binding.artifact.as_str()), Some(run.artifact.as_str()));
            let tape = result.recorded.as_ref().and_then(|recorded| field(recorded, "tape")).expect("the tape's provenance");
            assert_eq!(field(tape, "journal"), Some(&Datum::Text(rows[0].execution.to_string())));
            assert_eq!(field(tape, "closure"), Some(&Datum::Text(report.closure.0.clone())));
            assert_eq!(field(tape, "step"), Some(&int(step as u64)));
        }
        let first = run.rows.iter().find(|recorded| matches!(recorded.row.body, Body::Eff(_))).expect("an effect").position;
        let name = EffectName { cog_id: run.rows[0].execution.clone(), first };
        assert!(matches!(run.tape.0.borrow().probe(&name), Probed::Happened(result) if result.value == int(1)));
    }
```

A changed argument diverges at its own step. The program hears the
refusal, its call fails, and the counter is never reached.

<a name="chunk-tape-tests-diverge"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-tests-diverge`</sub>

```rust {#tape-tests-diverge}
    #[test]
    fn a_changed_argument_diverges_at_its_step() {
        let rows = record("counts-twice", counter_and_clock_installs(), counter_and_clock());
        let run = rerun(&rows, "counts-more");
        let divergence = Divergence {
            step: 2,
            recorded: Some(effect("Counter", "pin:counter", "next", int(1))),
            new: Some(effect("Counter", "pin:counter", "next", int(2))),
        };
        assert_eq!(run.tape.0.borrow().report().divergence, Some(divergence.clone()));
        assert!(matches!(ended(&run.rows), Some(Ended::Faulted(_))), "{:?}", ended(&run.rows));
        let last = results(&run.rows).pop().expect("a result");
        assert_eq!(last.outcome, AttemptResult::Failed(EdgeFailure::Refused(divergence.to_string())));
        assert_eq!(last.recorded.as_ref().and_then(|recorded| field(recorded, "diverged")), Some(&divergence.to_datum()));
        assert!(run.sim.held().is_empty(), "nothing was left for the world to perform");
    }

    #[test]
    fn an_extra_effect_diverges() {
        let rows = record("counts-twice", counter_and_clock_installs(), counter_and_clock());
        let run = rerun(&rows, "reads-again");
        let report = run.tape.0.borrow().report();
        assert_eq!(report.divergence, Some(Divergence {
            step: 3, recorded: None, new: Some(effect("Clock", "pin:clock", "now", Datum::Null)),
        }));
        assert_eq!(report.made, 3);
    }

    #[test]
    fn a_missing_effect_is_reported_at_the_end() {
        let rows = record("counts-twice", counter_and_clock_installs(), counter_and_clock());
        let run = rerun(&rows, "counts-once");
        assert_eq!(ended(&run.rows), Some(Ended::Value(int(1))), "nothing refused the re-run");
        let report = run.tape.0.borrow().report();
        assert_eq!(report.divergence, Some(Divergence {
            step: 2, recorded: Some(effect("Counter", "pin:counter", "next", int(1))), new: None,
        }));
        assert_eq!((report.steps, report.made), (3, 2));
    }
```

Order. A recording that heard its second read first, because a hand gave
that one first, is re-run: the tape holds the first read's result until it
has given the second's, so the re-run hears them in the same order. And a
count, which waits for durability, issued before a clock read, reaches the
tape after the read; it still matches its own step.

<a name="chunk-tape-tests-order"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-tests-order`</sub>

```rust {#tape-tests-order}
    #[test]
    fn results_reach_the_re_run_in_the_order_the_recording_wrote_them() {
        let mut recording = sim(World::default());
        let cog = recording.admit(spec("slow-both", vec![slow_install()]));
        recording.run(None);
        let held = recording.held().to_vec();
        assert_eq!(held.len(), 2, "both reads wait for a hand");
        assert!(recording.by_hand(cog, held[1].attempt, AttemptResult::Returned(int(20))));
        recording.run(None);
        assert!(recording.by_hand(cog, held[0].attempt, AttemptResult::Returned(int(10))));
        recording.run(None);
        let cog_id = recording.machine.cog_id(cog).expect("admitted").clone();
        let rows = recording.world.store.read(&cog_id);
        let heard = Ended::Value(Datum::List(vec![
            Datum::List(vec![int(1), int(20)]), Datum::List(vec![int(0), int(10)]),
        ]));
        assert_eq!(terminal(&recording.world.store, &cog_id), Some(heard.clone()), "the second read was heard first");
        let run = rerun(&rows, "slow-both");
        assert_eq!(ended(&run.rows), Some(heard), "the re-run heard them in the recording's order");
        assert_eq!(run.tape.0.borrow().report().divergence, None);
    }

    #[test]
    fn a_world_changing_effect_held_for_durability_keeps_its_step() {
        let rows = record("count-and-read", counter_and_clock_installs(), counter_and_clock());
        assert!(matches!(ended(&rows), Some(Ended::Value(_))));
        let run = rerun(&rows, "count-and-read-again");
        assert_eq!(run.tape.0.borrow().report().divergence, None);
        assert_eq!(ended(&run.rows), ended(&rows));
        let effects: Vec<(Position, String)> = run.rows.iter().filter_map(|recorded| match &recorded.row.body {
            Body::Eff(eff) => Some((recorded.position, eff.tag.op.0.clone())),
            _ => None,
        }).collect();
        let answered: Vec<String> = results(&run.rows).iter()
            .filter_map(|result| effects.iter().find(|(at, _)| *at == result.answers).map(|(_, op)| op.clone()))
            .collect();
        assert_eq!(effects.iter().map(|(_, op)| op.as_str()).collect::<Vec<_>>(), ["next", "now"], "issued count first");
        assert_eq!(answered, ["now", "next"], "the read reached the tape first");
    }

    #[test]
    fn effects_of_both_kinds_swapped_diverge_at_the_first() {
        let rows = record("read-then-count", counter_and_clock_installs(), counter_and_clock());
        let run = rerun(&rows, "count-then-read");
        assert_eq!(run.tape.0.borrow().report().divergence, Some(Divergence {
            step: 0,
            recorded: Some(effect("Clock", "pin:clock", "now", Datum::Null)),
            new: Some(effect("Counter", "pin:counter", "next", int(1))),
        }));
    }

    #[test]
    fn a_read_waiting_for_a_count_that_never_comes_diverges_when_the_world_is_idle() {
        let rows = record("count-and-read", counter_and_clock_installs(), counter_and_clock());
        let run = rerun(&rows, "reads-only");
        assert_eq!(run.tape.0.borrow().report().divergence, Some(Divergence {
            step: 0,
            recorded: Some(effect("Counter", "pin:counter", "next", int(1))),
            new: Some(effect("Clock", "pin:clock", "now", Datum::Null)),
        }));
        assert!(matches!(ended(&run.rows), Some(Ended::Value(_))), "the read heard its refusal: {:?}", ended(&run.rows));
    }
```

A step the recording left without a result: the recorded run's count
waited for a hand that never came. The tape refuses it, saying it holds no
result, and records that; the refusal is not a divergence.

<a name="chunk-tape-tests-unrecorded"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-tests-unrecorded`</sub>

```rust {#tape-tests-unrecorded}
    #[test]
    fn a_step_recorded_without_a_result_is_refused_not_made_up() {
        let rows = record("counts-twice", counter_and_clock_installs(), World::default().handler("clock", Clock::default(), false));
        assert!(ended(&rows).is_none(), "the recording stopped at its count");
        let run = rerun(&rows, "counts-twice-again");
        let first = results(&run.rows).into_iter().next().expect("a result");
        assert_eq!(first.outcome, AttemptResult::Failed(EdgeFailure::Refused("the tape holds no result for step 0".into())));
        assert_eq!(first.recorded.as_ref().and_then(|recorded| field(recorded, "unrecorded")), Some(&Datum::Bool(true)));
        assert!(matches!(ended(&run.rows), Some(Ended::Faulted(_))));
        let report = run.tape.0.borrow().report();
        assert_eq!((report.steps, report.made, report.divergence), (1, 1, None));
    }
```

### Forks

A fork binds each edge the recording installed to `first-of(tape, live)`,
the live member being the recording's own binding, in a world that holds
the live handlers as well as the tape.

<a name="chunk-tape-tests-fork-fixtures"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-tests-fork-fixtures`</sub>

```rust {#tape-tests-fork-fixtures}
    use crate::first_of::FirstOf;
    use crate::sim::crash_everywhere;

    /// The installs and the world of a fork of `rows`: each edge the
    /// recording installed bound to first-of(the tape, its own binding),
    /// with the live handlers of `live`, and the tape.
    fn forked(rows: &[Recorded<Row>], live: World) -> (Vec<Install>, World, SharedTape) {
        let mut tape = Tape::from_journal(rows).expect("a journal makes a tape");
        let Body::Admit(admit) = &rows[0].row.body else { unreachable!("from_journal read an admit row") };
        let mut combinators = Vec::new();
        let installs = admit.installs.iter().map(|install| match &install.handler {
            HandlerRef::Edge(own) => {
                let HandlerRef::Edge(played) = tape.install(install).handler else { unreachable!("a tape binds an edge") };
                let first_of = FirstOf::new(vec![played, own.clone()]);
                combinators.push(first_of.clone());
                first_of.install(install)
            }
            HandlerRef::Machine(_) => install.clone(),
        }).collect();
        let artifact = tape.artifact();
        let tape = SharedTape(Rc::new(RefCell::new(tape)));
        let world = combinators.iter()
            .fold(live.handler(&artifact, tape.clone(), false), |world, first_of| world.first_of(first_of));
        (installs, world, tape)
    }

    /// A fork of `rows` running `program`, the live handlers those of
    /// `live`, run to its end.
    fn fork(rows: &[Recorded<Row>], program: &str, live: World) -> Rerun {
        let (installs, world, tape) = forked(rows, live);
        let artifact = tape.0.borrow().artifact();
        let mut sim = sim(world);
        let cog = sim.admit(spec(program, installs));
        sim.run(None);
        let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
        let rows = sim.world.store.read(&cog_id);
        Rerun { sim, rows, tape, artifact }
    }

    /// Which handler gave each result, by artifact.
    fn givers(run: &Rerun) -> Vec<String> {
        results(&run.rows).iter()
            .map(|result| result.binding.as_ref().map_or_else(String::new, |binding| binding.artifact.clone()))
            .collect()
    }
```

A fork that leaves the recording at step 2 hears the recording's first two
results and the counter's for the third. Its journal shows the hand-off:
two results bound to the tape, then one bound to the counter, recording the
tape's divergence report as the reason the tape declined.

<a name="chunk-tape-tests-fork"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-tests-fork`</sub>

```rust {#tape-tests-fork}
    #[test]
    fn a_fork_performs_live_from_the_step_it_leaves_the_recording_at() {
        let rows = record("counts-twice", counter_and_clock_installs(), counter_and_clock());
        let run = fork(&rows, "counts-more", counter_and_clock());
        let divergence = Divergence {
            step: 2,
            recorded: Some(effect("Counter", "pin:counter", "next", int(1))),
            new: Some(effect("Counter", "pin:counter", "next", int(2))),
        };
        assert_eq!(run.tape.0.borrow().report().divergence, Some(divergence.clone()), "the report still says where");
        assert_eq!(givers(&run), [run.artifact.as_str(), run.artifact.as_str(), "counter"]);
        let handed = results(&run.rows).pop().expect("a result");
        assert_eq!(handed.outcome, AttemptResult::Returned(int(2)), "the live counter, fresh, counted 2");
        let declined = handed.recorded.as_ref().and_then(|recorded| field(recorded, "declined")).expect("why the tape declined");
        let Datum::List(declined) = declined else { panic!("{declined:?}") };
        assert_eq!(field(&declined[0], "diverged"), Some(&divergence.to_datum()));
        assert_eq!(ended(&run.rows), Some(Ended::Value(int(3))), "the recorded first count and the live second");
        assert_eq!((run.sim.world.performs("counter"), run.sim.world.performs("clock")), (1, 0));
        assert!(run.sim.world.below_watermark.is_empty());
    }

    #[test]
    fn a_fork_that_matches_its_recording_never_reaches_the_live_handlers() {
        let rows = record("counts-twice", counter_and_clock_installs(), counter_and_clock());
        let run = fork(&rows, "counts-twice-again", counter_and_clock());
        assert_eq!(ended(&run.rows), Some(Ended::Value(int(3))));
        assert_eq!(run.tape.0.borrow().report().divergence, None);
        assert_eq!(givers(&run), [run.artifact.as_str(); 3]);
        let declined = |result: &crate::row::ResultBody| {
            result.recorded.as_ref().is_some_and(|recorded| field(recorded, "declined").is_some())
        };
        assert!(!results(&run.rows).iter().any(declined));
        assert_eq!((run.sim.world.performs("counter"), run.sim.world.performs("clock")), (0, 0));
    }

    #[test]
    fn a_fork_past_the_end_of_its_recording_performs_live() {
        let rows = record("counts-once", counter_and_clock_installs(), counter_and_clock());
        assert_eq!(ended(&rows), Some(Ended::Value(int(1))), "the recording ended after two effects");
        let run = fork(&rows, "counts-twice", counter_and_clock());
        assert_eq!(run.tape.0.borrow().report().divergence, Some(Divergence {
            step: 2, recorded: None, new: Some(effect("Counter", "pin:counter", "next", int(1))),
        }));
        assert_eq!(givers(&run), [run.artifact.as_str(), run.artifact.as_str(), "counter"]);
        assert_eq!(ended(&run.rows), Some(Ended::Value(int(2))), "the recorded count and the live one");
        assert_eq!(run.sim.world.performs("counter"), 1);
    }

    #[test]
    fn a_fork_still_refuses_a_step_its_recording_left_without_a_result() {
        let rows = record("counts-twice", counter_and_clock_installs(), World::default().handler("clock", Clock::default(), false));
        let run = fork(&rows, "counts-twice-again", counter_and_clock());
        let first = results(&run.rows).into_iter().next().expect("a result");
        assert_eq!(first.outcome, AttemptResult::Failed(EdgeFailure::Refused("the tape holds no result for step 0".into())));
        assert_eq!(givers(&run)[0], run.artifact, "the tape's refusal stands");
        assert_eq!(run.sim.world.performs("counter"), 0, "the recorded run may have counted: the fork does not count again");
        assert!(matches!(ended(&run.rows), Some(Ended::Faulted(_))));
    }

    #[test]
    fn a_fork_crashed_at_every_boundary_ends_the_same_and_counts_nothing_twice() {
        let rows = record("counts-twice", counter_and_clock_installs(), counter_and_clock());
        let (installs, _, _) = forked(&rows, counter_and_clock());
        let world = || forked(&rows, counter_and_clock()).1;
        let (reference, recovered) = crash_everywhere(&sim, &world, &spec("counts-more", installs));
        assert_eq!(reference, Ended::Value(int(3)));
        assert!(!recovered.is_empty());
        for run in &recovered {
            assert_eq!(run.ended.as_ref(), Some(&reference), "{:?} at {}", run.crash, run.at);
            assert!(run.world.performed_twice("counter").is_empty(), "{:?} at {}", run.crash, run.at);
            assert!(run.world.below_watermark.is_empty(), "{:?} at {}", run.crash, run.at);
        }
    }
```

A re-run of a whole run judges a changed procedure. The recorded cog
serves one request: it receives it, reads the machine's clock, counts by
the request's argument through the counter edge, replies with the count,
and ends with it. Re-run unchanged against its own journal, it matches,
four steps made as recorded, the machine's receive, clock and reply among
them, and every answer it heard came from the tape. Changed in one line, to
count by one more, it is reported at the third step with both versions of
the count. A recording cut short before the count matches as far as it
goes. A recording holding an interrupt is refused, naming its row.

<a name="chunk-tape-tests-rerun-whole"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-tests-rerun-whole`</sub>

```rust {#tape-tests-rerun-whole}
    /// Serve one request: receive it, read the machine's clock, count by
    /// its argument, reply with the count, and end with it.
    fn serves_a_count(heard: &[Datum]) -> ScriptStep {
        serves_counting(heard, 0)
    }

    /// The same, counting by one more.
    fn serves_a_count_by_one_more(heard: &[Datum]) -> ScriptStep {
        serves_counting(heard, 1)
    }

    fn serves_counting(heard: &[Datum], more: u64) -> ScriptStep {
        let request = |name: &str| heard.first().and_then(|request| field(request, name)).cloned().unwrap_or(Datum::Null);
        match heard.len() {
            0 => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
            1 => ScriptStep::Call { interface: "Time", op: "now", arg: Datum::Null },
            2 => ScriptStep::Call { interface: "Counter", op: "next", arg: int(count(&[request("arg")], 0) + more) },
            3 => ScriptStep::Call { interface: "Serve", op: "reply",
                arg: Datum::Map(BTreeMap::from([("to".to_string(), request("from")), ("value".to_string(), heard[2].clone())])) },
            _ => ScriptStep::Finish(heard[2].clone()),
        }
    }

    /// The recorded run: the server given `q1`, three, in the world that
    /// counts and keeps time.
    fn served() -> Vec<Recorded<Row>> {
        let programs: [(&str, ScriptFn); 1] = [("serves-a-count", serves_a_count)];
        let mut sim = Sim::new(Script, programs.into_iter().map(|(name, program)| (name.to_string(), program)).collect(),
            counter_and_clock());
        let installs = vec![MachineHandler::Serve.install("Serve"), MachineHandler::Clock.install("Time"), counter_install(true)];
        let cog = sim.admit(spec("serves-a-count", installs));
        sim.run(None);
        let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
        sim.input(&cog_id, "q1", int(3), crate::machine::InputClass::Write);
        sim.run(None);
        sim.world.store.read(&cog_id)
    }

    fn rerun_against(rows: &[Recorded<Row>], name: &str, program: ScriptFn) -> Result<WholeRerun, NotRerunnable> {
        rerun_whole(Script, name, program, rows, &BTreeMap::<String, Vec<u8>>::new(), Budget::default())
    }

    #[test]
    fn a_program_rerun_against_its_own_run_matches_every_answer_from_the_recording() {
        let rows = served();
        assert!(matches!(terminal_of(&rows), Some(Ended::Value(_))), "the recording ended: {:?}", terminal_of(&rows));
        let again = rerun_against(&rows, "serves-a-count-again", serves_a_count).expect("re-runnable");
        assert!(again.matched(), "{:?}", again.report);
        assert_eq!((again.report.steps, again.report.made), (4, 4), "the receive, the clock, the count and the reply");
        assert_eq!(again.rerun, again.recorded);
        let results: Vec<_> = again.rows.iter().filter_map(|recorded| match &recorded.row.body {
            Body::EffResult(result) => Some(result.binding.as_ref().map(|binding| binding.artifact.starts_with("tape:"))),
            Body::Input(InputBody::Arrival { .. }) => Some(Some(false)),
            _ => None,
        }).collect();
        assert!(!results.is_empty() && results.iter().all(|from_tape| *from_tape == Some(true)), "{results:?}");
    }

    #[test]
    fn a_program_changed_in_one_line_is_reported_at_its_first_different_effect() {
        let rows = served();
        let changed = rerun_against(&rows, "serves-a-count-by-one-more", serves_a_count_by_one_more).expect("re-runnable");
        assert!(!changed.matched());
        let divergence = changed.report.divergence.clone().expect("a divergence");
        assert_eq!(divergence.step, 2, "the count, after the receive and the clock");
        assert_eq!(divergence.recorded.map(|effect| (effect.interface, effect.arg)), Some(("Counter".to_string(), int(3))));
        assert_eq!(divergence.new.map(|effect| (effect.interface, effect.arg)), Some(("Counter".to_string(), int(4))));
    }

    #[test]
    fn a_recording_that_has_not_ended_matches_as_far_as_it_goes() {
        let rows = served();
        let counted = rows.iter().position(|recorded| matches!(&recorded.row.body, Body::Eff(eff) if eff.tag.op.0 == "next"
            && eff.tag.interface.0 == "pin:counter")).expect("the count");
        let cut = &rows[..counted];
        let again = rerun_against(cut, "serves-a-count-again", serves_a_count).expect("re-runnable");
        assert_eq!(again.recorded, None);
        assert_eq!(again.report.steps, 2, "the receive and the clock");
        assert!(again.matched(), "{:?}", again.report);
    }

    #[test]
    fn a_run_that_holds_an_interrupt_is_not_rerun() {
        let mut rows = served();
        let mut interrupt = rows.last().expect("rows").clone();
        interrupt.position += 1;
        interrupt.row.body = Body::Input(InputBody::Interrupted { spent: crate::budget::Units::default(), why: "stop".into(), reduce: None });
        rows.push(interrupt);
        let at = rows.last().expect("rows").position;
        assert_eq!(rerun_against(&rows, "serves-a-count-again", serves_a_count).err(),
            Some(NotRerunnable::Holds { at, what: "an interrupt" }));
    }

    fn terminal_of(rows: &[Recorded<Row>]) -> Option<Ended> {
        match rows.last().map(|recorded| &recorded.row.body) {
            Some(Body::Terminal(ended)) => Some(ended.clone()),
            _ => None,
        }
    }
```


Authority comes before the tape. A recording reads the mail and the
notes under a grant that bounds neither path; its re-run, under a grant
whose scopes hold the path to `notes`, makes the same two reads with the
tape installed. The machine refuses the mail read before any handler, so
the program hears the refusal, not the recorded value; the notes read
gets its recorded result; and the tape reports no divergence. A fork of
the same recording under the same narrower grant is refused the same way,
before either member: the live handler is never reached.

<a name="chunk-tape-tests-authority"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-tests-authority`</sub>

```rust {#tape-tests-authority}
    /// A file read's argument: the path it reads.
    fn path(path: &str) -> Datum {
        Datum::Map(BTreeMap::from([("path".to_string(), Datum::Text(path.into()))]))
    }

    /// Read the mail and the notes without waiting, then hear both, in
    /// issue order.
    fn reads_mail_and_notes(heard: &[Datum]) -> ScriptStep {
        match heard.len() {
            0 => ScriptStep::Issue { interface: "Files", op: "read", arg: path("mail/inbox") },
            1 => ScriptStep::Issue { interface: "Files", op: "read", arg: path("notes/today") },
            2 => ScriptStep::Wait(vec![0]),
            3 => ScriptStep::Wait(vec![1]),
            _ => ScriptStep::Finish(Datum::List(heard[2..4].to_vec())),
        }
    }

    /// Reads of files, a read answering 7 wherever it reads; no argument
    /// bounded.
    fn files_install() -> Install {
        Install {
            interface: InterfacePin("pin:files".into()), name: "Files".into(),
            ops: [(OpName("read".into()), Declaration::read())].into_iter().collect(),
            handler: HandlerRef::Edge(Binding { artifact: "files".into(), interface: "pin:files".into(), admission: "sim".into() }),
            scopes: Default::default(), shapes: Default::default(),
        }
    }

    /// The narrower grant's scopes: every file read's path within `notes`.
    fn notes_only() -> ArgumentScopes {
        ArgumentScopes(BTreeMap::from([("/service/pin:files".to_string(),
            BTreeMap::from([("path".to_string(), vec!["notes".to_string()])]))]))
    }

    #[test]
    fn a_re_run_under_a_narrower_grant_is_refused_by_authority_before_the_tape() {
        let rows = record("reads-mail-and-notes", vec![files_install()], World::default().handler("files", Clock::default(), false));
        let answered = Datum::List(vec![Datum::List(vec![int(0), int(7)]), Datum::List(vec![int(1), int(7)])]);
        assert_eq!(ended(&rows), Some(Ended::Value(answered)), "under the wide grant both reads were answered");
        let run = rerun_within(&rows, "reads-mail-and-notes", &notes_only());
        let mail = run.rows.iter().find_map(|recorded| match &recorded.row.body {
            Body::Eff(eff) if eff.arg == path("mail/inbox") => Some(recorded.position),
            _ => None,
        }).expect("the re-run read the mail");
        let result = results(&run.rows).into_iter().find(|result| result.answers == mail).expect("the mail read's result");
        let refused = Refused::OutsideArgumentScope { op: "read".into(), argument: "path".into(), value: Some("mail/inbox".into()) };
        assert_eq!(result.outcome, AttemptResult::Refused(refused.clone()), "the machine refused the mail read");
        assert_eq!(result.binding, None, "no handler gave it");
        let Some(Ended::Value(Datum::List(heard))) = ended(&run.rows) else { panic!("{:?}", ended(&run.rows)) };
        assert_ne!(heard[0], Datum::List(vec![int(0), int(7)]), "the program never heard the recorded mail");
        assert_eq!(heard[1], Datum::List(vec![int(1), int(7)]), "the notes read heard its recorded result");
        let tape = run.tape.0.borrow();
        let report = tape.report();
        assert_eq!(report.divergence, None, "the refusal is authority's, not a divergence");
        assert_eq!((report.steps, report.made), (2, 2), "the re-run made both recorded steps");
        assert_eq!(tape.performs().len(), 1, "only the notes read reached the tape");
        let step = RefusedStep { step: 0, recorded: effect("Files", "pin:files", "read", path("mail/inbox")), refused };
        assert_eq!(tape.refusals(), [step.clone()], "the tape counts the mail read as refused by the machine");
        assert_eq!(field(&step.to_datum(), "refused").and_then(|refused| field(refused, "rule")),
            Some(&Datum::Text("outside-argument-scope".into())));
    }

    #[test]
    fn a_fork_under_a_narrower_grant_is_refused_before_the_tape_and_the_live_handler() {
        let files = || World::default().handler("files", Clock::default(), false);
        let rows = record("reads-mail-and-notes", vec![files_install()], files());
        let (installs, world, tape) = forked(&rows, files());
        let installs = installs.into_iter()
            .map(|install| Install { scopes: install.scopes.narrowed_by(&notes_only()), ..install }).collect();
        let mut sim = sim(world);
        let cog = sim.admit(spec("reads-mail-and-notes", installs));
        sim.run(None);
        let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
        let results = results(&sim.world.store.read(&cog_id));
        let refused = Refused::OutsideArgumentScope { op: "read".into(), argument: "path".into(), value: Some("mail/inbox".into()) };
        assert_eq!(results[0].outcome, AttemptResult::Refused(refused), "neither member heard the mail read");
        assert_eq!(results[0].binding, None);
        let artifact = tape.0.borrow().artifact();
        assert_eq!(results[1].binding.as_ref().map(|binding| binding.artifact.clone()), Some(artifact), "the notes read came from the tape");
        assert_eq!(sim.world.performs("files"), 0, "the live handler was never reached");
        assert_eq!(tape.0.borrow().report().divergence, None);
        assert_eq!(tape.0.borrow().refusals().len(), 1);
    }
}
```

<a name="chunk-tape-module"></a><sub>[`src/tape.rs`](../../crates/x0k-runtime/src/tape.rs) · `#tape-module` · assembles [tape-imports](#chunk-tape-imports) · [tape-effect](#chunk-tape-effect) · [tape-divergence](#chunk-tape-divergence) · [tape-refused-step](#chunk-tape-refused-step) · [tape-track](#chunk-tape-track) · [tape-played](#chunk-tape-played) · [tape-struct](#chunk-tape-struct) · [tape-from-journal](#chunk-tape-from-journal) · [tape-scripted](#chunk-tape-scripted) · [tape-install](#chunk-tape-install) · [tape-perform](#chunk-tape-perform) · [tape-release](#chunk-tape-release) · [tape-report](#chunk-tape-report) · [tape-sim](#chunk-tape-sim) · [tape-rerun-whole](#chunk-tape-rerun-whole) · [tape-tests-fixtures](#chunk-tape-tests-fixtures) · [tape-tests-exact](#chunk-tape-tests-exact) · [tape-tests-diverge](#chunk-tape-tests-diverge) · [tape-tests-order](#chunk-tape-tests-order) · [tape-tests-unrecorded](#chunk-tape-tests-unrecorded) · [tape-tests-fork-fixtures](#chunk-tape-tests-fork-fixtures) · [tape-tests-fork](#chunk-tape-tests-fork) · [tape-tests-rerun-whole](#chunk-tape-tests-rerun-whole) · [tape-tests-authority](#chunk-tape-tests-authority)</sub>

```rust {#tape-module file="src/tape.rs"}
<<tape-imports>>

<<tape-effect>>

<<tape-divergence>>

<<tape-refused-step>>

<<tape-track>>

<<tape-played>>

<<tape-struct>>

<<tape-from-journal>>

<<tape-scripted>>

<<tape-install>>

<<tape-perform>>

<<tape-release>>

<<tape-report>>

<<tape-sim>>

<<tape-rerun-whole>>

<<tape-tests-fixtures>>

<<tape-tests-exact>>

<<tape-tests-diverge>>

<<tape-tests-order>>

<<tape-tests-unrecorded>>

<<tape-tests-fork-fixtures>>

<<tape-tests-fork>>

<<tape-tests-rerun-whole>>

<<tape-tests-authority>>
```

## What this does not do yet

A tape matches each effect against one recorded step: the earliest of its
kind not yet made. It does not look ahead to resynchronise after a
divergence, so a re-run that inserts one effect and then goes on as
recorded is reported at the insertion and refused from there. A fork
performs live from its divergence on, so a re-run that inserts one effect
and then goes on as recorded performs everything after the insertion live,
though the recording holds results for it.
