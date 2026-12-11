# Withdrawing a request's answers

```turtle folio:document
implementation:platform\/runtime-answers-withdrawn a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "A withdrawal takes back the answers a cog gave under one request's id: an input row naming the id, after which the id stays heard, so the cog never hears it again, no caller is answered its reply, its turn reads as no turn, and no effect its turn issued is performed again. For a call that was not sealed it is logical: the journal is append-only, so the request's text and its turn's rows stay in it. A sealed call's key is destroyed once the withdrawal's row is durable, so every copy of its content becomes unreadable. The checkpoint holds the withdrawn ids only when there are some, so a cog that withdrew nothing checkpoints exactly as before." ;
    x0k:concerns "shared-runtime", "journal", "withdrawal", "privacy" ;
    x0k:cites implementation:platform\/runtime,
        implementation:platform\/runtime-rows,
        implementation:platform\/runtime-recovery ;
    x0k:implements architecture:execution-journal ;
    x0k:motivatedBy intent:7ee609d0-cb16-17e5-26d5-dfafb7568227 ;
    folio:tangleCrate "crates/x0k-runtime" ;
    folio:tangleRoot "src/answers_withdrawn.rs" .
```

A cog's journal keeps everything it heard and did
(`x0k:implementation/platform/runtime`), and a caller that asks again under
an id the cog heard is answered from the reply the journal holds. Some
answers must stop being given: a request whose text should never have been
kept, or whose reply should no longer be handed out. A **withdrawal** takes
them back. It is one `input` row naming the request's id
(`InputBody::Withdrawn`, `x0k:implementation/platform/runtime-rows`), and
from that row on:

- **the id stays heard.** The cog never hears it again, so a request sent
  again under it cannot run its turn a second time;
- **its reply is dropped.** No caller is answered it, in this process or
  after a restart, and the turn it closed reads as no turn: what that turn
  did is no longer read back by the caller's id;
- **its turn's effects are dropped.** An effect the turn issued that has no
  final answer is withdrawn, so recovery never performs it again.

A withdrawal of a call that was not sealed is logical. The journal is
append-only, so the request's text and every row of its turn stay in
`journal.x0kj`, and in any checkpoint taken before the withdrawal. A
withdrawal changes what the machine answers, never what the journal holds. A sealed call's rows hold its content sealed under its
key, and no checkpoint holds it at all, so withdrawing a sealed call also
destroys its key once the withdrawal's row is durable, and every copy of
its content becomes unreadable
(`x0k:implementation/platform/runtime-sealed-calls`).

## Hearing a withdrawal

The fold of a journal and a live withdrawal hear it the same way. The turn's
effects are those the cog issued after the arrival and before the reply.

The reply itself is not withdrawn. A program waits on its reply, so a reply
whose `eff` row was written and whose answer row was not is made again as
the cog settles (`x0k:implementation/platform/runtime-recovery`,
"Settling"), even when the withdrawal's row came between the two. Made to a
call whose answers were withdrawn, a reply is answered as any is and holds
nothing: no caller is answered it (`x0k:implementation/platform/runtime`,
"Calls between cogs").

<a name="chunk-withdrawn-hear"></a><sub>[`src/answers_withdrawn.rs`](../../crates/x0k-runtime/src/answers_withdrawn.rs) · `#withdrawn-hear`</sub>

```rust {#withdrawn-hear}
impl Cog {
    /// Hear that the answers under the request `id` are withdrawn: it stays
    /// heard, its reply is dropped, and every effect its turn issued that
    /// has no final answer is withdrawn. `false`, and nothing heard, when
    /// the cog never heard `id`: the row does not fold.
    pub(crate) fn hear_withdrawal(&mut self, id: &str) -> bool {
        let Some(&arrived) = self.arrivals.get(id) else { return false };
        let replied = self.replied.remove(id);
        self.replies.remove(id);
        self.unreadable.remove(id);
        let through = replied.unwrap_or(Position::MAX);
        for (_, issued) in self.issued.range_mut(arrived + 1..through) {
            if !issued.attempts.iter().any(|attempt| attempt.outcome.as_ref().is_some_and(AttemptResult::is_final)) {
                issued.withdrawn = true;
            }
        }
        self.withdrawn_answers.insert(id.to_string());
        true
    }
}
```

## Withdrawing from outside

`Machine::withdraw_answers` withdraws the answers under each of `ids` from
whichever of `cogs` heard it, as one act: every id is checked before any row
is written, so a refused one withdraws nothing. An id is refused by name
when none of the cogs heard it, when its turn is still under way (a turn is
withdrawn once it replied, so no effect of it is left waiting on an answer
the program needs), when the cog that heard it is still opening or does not open, or when
that cog has ended, since an ended journal takes no row after its terminal,
and no other of `cogs` runs to withdraw it in its place
(`x0k:implementation/platform/runtime-sealed-calls`, "An ended cog's calls");
while that other cog still opens, it is refused as opening, to be asked
again.
An id already withdrawn writes no row again; when it was a sealed call,
its key is destroyed again once the cog's head is durable, so a withdrawal
told that its destroy was refused can be asked again until it is not
(`x0k:implementation/platform/runtime-sealed-calls`). A caller waiting
under the id is told it was withdrawn, and so is every caller that asks
under it later (`Command::Withdrawn`, from `input_of_family` in
`x0k:implementation/platform/runtime`).

Each cog that heard any of the ids gets one row naming all of its ids, so
a crash keeps or loses that cog's part of the withdrawal whole. The row is
applied to the cog as it is written, and the caller of the withdrawal is
answered only once every row is durable
(`x0k:implementation/platform/runtime-native-outcomes`). Between the two, an
ask under a withdrawn id is already refused; a machine crash that loses the
row before it is durable loses that cog's withdrawal with it, and the
caller of the withdrawal was never told it held, so it asks again.

Nothing here decides who may withdraw. No face reaches `withdraw_answers`
yet; the face that does must hold its caller to the cell's owner before it
asks, which is follow-up work under intent `7ee609d0`.

<a name="chunk-withdrawn-withdraw"></a><sub>[`src/answers_withdrawn.rs`](../../crates/x0k-runtime/src/answers_withdrawn.rs) · `#withdrawn-withdraw`</sub>

```rust {#withdrawn-withdraw}
/// Why answers were not withdrawn, naming the id.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum WithdrawRefused {
    /// None of the cogs heard a request under it.
    NotHeard(String),
    /// Its turn has not replied yet.
    UnderWay(String),
    /// The cog that heard it, or the one that would withdraw it in an
    /// ended cog's place, is still opening.
    Opening(String),
    /// The cog that heard it has ended: its journal takes no row.
    Ended { id: String, cog: CogId },
    /// The cog that heard it does not open, its rows refused: it takes no
    /// row and destroys nothing until its journal is mended.
    Refused { id: String, cog: CogId },
    /// The withdrawal's row for this cog was written and not made durable.
    NotDurable(CogId),
    /// The withdrawal's rows are durable, and the keys of sealed calls were
    /// not destroyed: each cog whose destroy was refused, and why. The
    /// cog's next open destroys them, and so does the withdrawal asked
    /// again (`x0k:implementation/platform/runtime-sealed-calls`).
    NotErased { refused: Vec<(CogId, String)> },
}

impl std::fmt::Display for WithdrawRefused {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            WithdrawRefused::NotHeard(id) => write!(f, "no cog named heard a request under {id}"),
            WithdrawRefused::UnderWay(id) => write!(f, "the turn of {id} is under way; its answers are withdrawn once it replied"),
            WithdrawRefused::Opening(id) => write!(f, "the cog that would withdraw {id} is still opening"),
            WithdrawRefused::Ended { id, cog } =>
                write!(f, "the cog {} that heard {id} has ended, and an ended journal takes no row", cog.as_str()),
            WithdrawRefused::NotDurable(cog) => write!(f, "the withdrawal written to {} was not made durable", cog.as_str()),
            WithdrawRefused::Refused { id, cog } =>
                write!(f, "the cog {} that heard {id} does not open, its rows refused, so it takes no row", cog.as_str()),
            WithdrawRefused::NotErased { refused } => {
                f.write_str("the withdrawal is durable, and sealed calls' keys were not destroyed (")?;
                for (n, (cog, why)) in refused.iter().enumerate() {
                    write!(f, "{}{}: {why}", if n == 0 { "" } else { "; " }, cog.as_str())?;
                }
                f.write_str("); each cog's next open destroys them, and so does asking again")
            }
        }
    }
}

impl Machine {
    /// Withdraw the answers under each of `ids` from whichever of `cogs`
    /// heard it: one `input` row for each cog, naming its ids, written at
    /// once, and a wait for it to be durable. Nothing is written when any id
    /// is refused.
    pub fn withdraw_answers(&mut self, now: Now, cogs: &[CogId], ids: &[String]) -> Result<Vec<Command>, WithdrawRefused> {
        let mut heard = Vec::new();
        let mut for_ended = Vec::new();
        for id in ids {
            let slot = cogs.iter().filter_map(|cog_id| self.slots.get(cog_id).copied())
                .find(|slot| self.cogs[slot].arrivals.contains_key(id)).ok_or_else(|| WithdrawRefused::NotHeard(id.clone()))?;
            let cog = &self.cogs[&slot];
            match &cog.status {
                // An ended cog's answers are withdrawn by a running cog of its family.
                Status::Ended(_) => match self.withdrawing_for(cogs, slot) {
                    Some(running) => for_ended.push((running, slot, id.clone())),
                    None if self.opening_among(cogs) => return Err(WithdrawRefused::Opening(id.clone())),
                    None => return Err(WithdrawRefused::Ended { id: id.clone(), cog: cog.cog_id.clone() }),
                },
                Status::Opening => return Err(WithdrawRefused::Opening(id.clone())),
                Status::Refused(_) => return Err(WithdrawRefused::Refused { id: id.clone(), cog: cog.cog_id.clone() }),
                _ if !cog.replied.contains_key(id) && !cog.withdrawn_answers.contains(id) =>
                    return Err(WithdrawRefused::UnderWay(id.clone())),
                _ => heard.push((slot, id.clone())),
            }
        }
        let mut by_cog: BTreeMap<CogSlot, Vec<String>> = BTreeMap::new();
        let mut again: BTreeMap<CogSlot, Vec<String>> = BTreeMap::new();
        for (slot, id) in heard {
            let ids = match self.cogs[&slot].withdrawn_answers.contains(&id) {
                true => again.entry(slot).or_default(),
                false => by_cog.entry(slot).or_default(),
            };
            if !ids.contains(&id) {
                ids.push(id);
            }
        }
        let mut out = Vec::new();
        for (slot, ids) in by_cog.into_iter().filter(|(_, ids)| !ids.is_empty()) {
            let cog = self.cogs.get_mut(&slot).expect("found above");
            let position = cog.append(now, Body::Input(InputBody::Withdrawn { ids: ids.clone() }), &mut out);
            ids.iter().for_each(|id| { cog.hear_withdrawal(id); });
            let cog_id = cog.cog_id.clone();
            tracing::info!(event_type = "runtime.answers.withdrawn", cog = %cog_id.as_str(), ids = ids.len(), position, "answers withdrawn");
            out.push(Command::WaitDurable { cog_id: cog_id.clone(), position });
            // Its sealed calls' keys go once the row that withdrew them is durable.
            let calls: Vec<String> = ids.iter().filter(|id| self.cogs[&slot].sealed_call(id)).cloned().collect();
            if !calls.is_empty() {
                out.push(Command::Destroy { cog_id: cog_id.clone(), after: position, calls });
            }
            for id in ids.into_iter().filter(|id| self.inputs.remove(id).is_some()) {
                self.sealed_inputs.remove(&id);
                out.push(Command::Withdrawn { cog_id: cog_id.clone(), id });
            }
        }
        self.withdraw_for_ended(now, for_ended, &mut out);
        self.destroy_again(again, &mut out);
        Ok(out)
    }
}
```

## A turn whose answer is gone

A resume reads again every answer its journal recorded by reference past
the point where it starts the program: its first row, unless the program
rested later where it said what it holds there
(`x0k:implementation/platform/runtime-recovery`, "Opening"). An answer by reference is recorded
under the digest its edge gives beside it when it gives one, and checked
again under it on a re-read (`digest_given`): an edge whose answers hold what
must not be confirmed from a guess keys that digest. A handler can say the answer it
gave is gone for good, as a host that held part of a call only in memory
does once the call's caller did not bring it back in time
(`x0k:implementation/malleable-runtime/never-journaled`): its re-read
answers `NotSent`. That turn cannot be replayed, and the cog does not stop
for it. The turn is ended by name as a call that faulted is
(`x0k:implementation/platform/runtime-evolve`): an `evolve` row answers its
caller `{error: why}`, every effect of the turn without a final answer is
withdrawn, and the cog stands at its receive again, on the same program, and
serves the calls after it. A receive that carries no state starts the
program again on the input it was admitted on. A turn some of whose effects
other than reads already had their final answers says it was abandoned
after its writes landed: those writes stand. The row is folded before it is
written, so a row that would not fold is never written. An answer that is gone
outside a call taken stops the cog as any unreadable answer does.

<a name="chunk-withdrawn-abandon"></a><sub>[`src/answers_withdrawn.rs`](../../crates/x0k-runtime/src/answers_withdrawn.rs) · `#withdrawn-abandon`</sub>

```rust {#withdrawn-abandon}
impl Cog {
    /// End, by name, the turn the effect first issued at `first` belongs
    /// to, whose recorded answer is gone (`why`), and go on serving: `false`
    /// when no call taken at the cog's latest receive before `first` is
    /// still unanswered.
    pub(crate) fn turn_abandoned(&mut self, now: Now, id: CogSlot, first: Position, why: &str, out: &mut Vec<Command>) -> bool {
        let serves = |at: &Position| matches!(self.handler_of(*at), Some(HandlerRef::Machine(MachineHandler::Serve)));
        let Some((&closed, receive)) = self.issued.range(..first).rev().find(|(at, issued)| serves(at) && issued.tag.op.0 == "next")
        else { return false };
        let from = receive.attempts.iter().find_map(|attempt| attempt.outcome.as_ref().and_then(crate::sealed::caller_of));
        let Some(from) = from.filter(|from| !self.replied.contains_key(from)) else { return false };
        let input = match &receive.arg {
            Datum::Null => self.input.clone(),
            state => state.clone(),
        };
        // A turn whose writes already landed says so: they stand, though the turn is ended.
        let landed = self.issued.range(closed + 1..).any(|(at, issued)| *at != first && issued.class != DurabilityClass::ReadLocal
            && issued.attempts.iter().any(|attempt| attempt.outcome.as_ref().is_some_and(AttemptResult::is_final)));
        let why = if landed { format!("abandoned after its writes landed: {why}") } else { why.to_string() };
        let answer = Datum::Map(BTreeMap::from([("error".to_string(), Datum::Text(why.clone()))]));
        let failed = Datum::Map(BTreeMap::from([("to".to_string(), Datum::Text(from.clone())), ("value".to_string(), answer.clone())]));
        let row = Datum::Map(BTreeMap::from([
            ("program".to_string(), Datum::Text(self.program.clone())),
            ("input".to_string(), input),
            ("closure".to_string(), Datum::Text(self.closure.0.clone())),
            ("closed".to_string(), Datum::Integer(closed.into())),
            ("failed".to_string(), failed),
        ]));
        // Folded first, at the position it takes: a row that does not fold is never written.
        if self.fold_evolve(self.head, &row).is_err() {
            return false;
        }
        let position = self.append(now, Body::Evolve(row), out);
        out.push(Command::WaitDurable { cog_id: self.cog_id.clone(), position });
        tracing::warn!(event_type = "runtime.turn.abandoned", cog = %self.cog_id.as_str(), call = %from, position, %why,
            "a turn whose answer is gone was ended by name");
        self.replies.insert(from, crate::invocation::Reply { value: answer, failed: None });
        self.opening = None;
        self.open_finished(now, id, Opening::Start, out);
        true
    }
}

/// The digest of `answer` an answer by reference is recorded and checked
/// under: the one its edge gave beside it (`answer_digest`), keyed where the
/// answer must not be confirmed from a guess
/// (`x0k:implementation/malleable-runtime/never-journaled`), or else the
/// machine's own BLAKE3 of its canonical bytes.
pub(crate) fn digest_given(recorded: Option<&Datum>, answer: &Datum) -> String {
    match recorded {
        Some(Datum::Map(beside)) => match beside.get("answer_digest") {
            Some(Datum::Text(digest)) => digest.clone(),
            _ => crate::machine::answer_digest(answer),
        },
        _ => crate::machine::answer_digest(answer),
    }
}

/// A reference as a stop names it: its first 120 characters, and its
/// digest when there is more.
pub(crate) fn shown(reference: &Datum) -> String {
    let full = format!("{reference:?}");
    match full.char_indices().nth(120) {
        Some((cut, _)) => format!("{}… ({})", &full[..cut], crate::machine::answer_digest(reference)),
        None => full,
    }
}
```

## The turn a request took

A turn is read back by the caller's id once a cog replied to it. A request
whose answers were withdrawn has no reply, so it reads as no turn.

<a name="chunk-withdrawn-turn"></a><sub>[`src/answers_withdrawn.rs`](../../crates/x0k-runtime/src/answers_withdrawn.rs) · `#withdrawn-turn`</sub>

```rust {#withdrawn-turn}
impl Machine {
    /// The turn the input given under `id` took, once a cog replied to it:
    /// the execution that heard it, the position of its arrival and the
    /// first position of its reply. The journal rows between the two are
    /// what the turn did, so its effects are read from the journal by the
    /// caller's id. `None` once its answers are withdrawn.
    pub fn turn_of(&self, id: &str) -> Option<(&CogId, Position, Position)> {
        // A call a running cog withdrew for an ended one of its family has no turn either.
        if self.cogs.values().any(|cog| cog.withdrawn_answers.contains(id)) {
            return None;
        }
        self.cogs.values().find_map(|cog| Some((&cog.cog_id, *cog.arrivals.get(id)?, *cog.replied.get(id)?)))
    }
}
```

## In a checkpoint

A checkpoint holds the withdrawn ids under `withdrawn_answers`, and only
when there are some: a cog that withdrew nothing checkpoints exactly as it
did before withdrawals existed, and a checkpoint without the field reads as
one that withdrew nothing. Its `replied` already leaves each withdrawn id
out, and a restore drops any reply it would find again among the issued
effects.

A checkpoint that holds withdrawals spells its arrivals under
`arrivals_beside_withdrawals` instead of `arrivals`, a field every reader
that predates withdrawals requires. Such a reader refuses the checkpoint
and reads the journal from its first row, where it refuses the withdrawal
row by name: an older binary never resumes a cog and answers a withdrawn
reply again.

<a name="chunk-withdrawn-checkpoint"></a><sub>[`src/answers_withdrawn.rs`](../../crates/x0k-runtime/src/answers_withdrawn.rs) · `#withdrawn-checkpoint`</sub>

```rust {#withdrawn-checkpoint}
/// `fold`, a checkpoint's state, with the cog's withdrawn ids beside it
/// when it has any.
pub(crate) fn spelled_with_withdrawals(cog: &Cog, mut fold: Datum) -> Datum {
    if let (Datum::Map(fields), false) = (&mut fold, cog.withdrawn_answers.is_empty()) {
        let ids = cog.withdrawn_answers.iter().map(|id| Datum::Text(id.clone())).collect();
        fields.insert(WITHDRAWN.to_string(), Datum::List(ids));
        if let Some(arrivals) = fields.remove(ARRIVALS) {
            fields.insert(ARRIVALS_BESIDE_WITHDRAWALS.to_string(), arrivals);
        }
    }
    fold
}

/// The arrivals a checkpoint's state holds, under whichever name it spells
/// them.
pub(crate) fn arrivals_spelled(fields: &Fields) -> Result<&[Datum], NotARow> {
    let name = if fields.contains_key(ARRIVALS_BESIDE_WITHDRAWALS) { ARRIVALS_BESIDE_WITHDRAWALS } else { ARRIVALS };
    match fields.get(name) {
        Some(Datum::List(arrivals)) => Ok(arrivals),
        Some(_) => Err(NotARow(format!("{name:?} is not a list"))),
        None => Err(NotARow(format!("no field {name:?}"))),
    }
}

/// The withdrawn ids a checkpoint's state holds: none when it names none.
pub(crate) fn read_withdrawals(fields: &Fields) -> Result<BTreeSet<String>, NotARow> {
    match fields.get(WITHDRAWN) {
        None => Ok(BTreeSet::new()),
        Some(Datum::List(ids)) => ids.iter().map(|id| match id {
            Datum::Text(id) => Ok(id.clone()),
            _ => Err(NotARow("a withdrawn id that is not text".into())),
        }).collect(),
        Some(_) => Err(NotARow(format!("{WITHDRAWN:?} is not a list"))),
    }
}

/// The checkpoint field the withdrawn ids are held under.
const WITHDRAWN: &str = "withdrawn_answers";

/// The checkpoint field arrivals are held under, and the one a checkpoint
/// that holds withdrawals holds them under.
const ARRIVALS: &str = "arrivals";
const ARRIVALS_BESIDE_WITHDRAWALS: &str = "arrivals_beside_withdrawals";
```

## The proofs

A script cog serves forever, echoing each request. Its journal is given a
withdrawal row by hand, as a later process would find it, and opened from
its rows and from a checkpoint. One journal is cut between a reply's `eff`
row and its answer, with the withdrawal of that reply's call after it: the
reply is made again and answered, no caller is answered it, and the cog
serves on.

<a name="chunk-withdrawn-tests"></a><sub>[`src/answers_withdrawn.rs`](../../crates/x0k-runtime/src/answers_withdrawn.rs) · `#withdrawn-tests`</sub>

```rust {#withdrawn-tests}
#[cfg(test)]
mod tests {
    use std::collections::BTreeMap;

    use x0k_journal::{ByteRow, Recorded};
    use x0k_runtime_contract::Datum;

    use crate::budget::Budget;
    use crate::checkpoint::Folded;
    use crate::ids::CogId;
    use crate::install::MachineHandler;
    use crate::machine::{CogSpec, InputClass};
    use crate::row::{Body, InputBody, Row};
    use crate::sim::{Crash, Script, ScriptFn, ScriptStep, Sim, World};

    fn field(request: &Datum, name: &str) -> Datum {
        match request {
            Datum::Map(fields) => fields.get(name).cloned().unwrap_or(Datum::Null),
            _ => Datum::Null,
        }
    }

    /// Serve forever: receive, and reply with what was asked.
    fn echoes(heard: &[Datum]) -> ScriptStep {
        match heard.last() {
            Some(request) if heard.len() % 2 == 1 => ScriptStep::Call { interface: "Serve", op: "reply",
                arg: Datum::Map(BTreeMap::from([("to".into(), field(request, "from")), ("value".into(), field(request, "arg"))])) },
            _ => ScriptStep::Call { interface: "Serve", op: "next", arg: Datum::Null },
        }
    }

    fn spec() -> CogSpec {
        CogSpec { adapter: "script", program: "echoes".into(), interpreter: Datum::Null, input: Datum::Null,
            installs: vec![MachineHandler::Serve.install("Serve")], budget: Budget::default(), nonce: "withdraws".into(),
            contained: false, rests_on_input: false }
    }

    fn sim(world: World, every: Option<u64>) -> Sim<Script> {
        let mut sim = Sim::new(Script, [("echoes".to_string(), echoes as ScriptFn)].into_iter().collect(), world);
        if let Some(every) = every {
            sim.machine.checkpoint_every(every);
        }
        sim
    }

    fn text(value: &str) -> Datum {
        Datum::Text(value.into())
    }

    /// A cog that heard and answered `r1` and `r2`, and its world after a
    /// process crash.
    fn answered(every: Option<u64>) -> (CogId, World) {
        let mut sim = sim(World::default(), every);
        let cog = sim.admit(spec());
        let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
        sim.input(&cog_id, "r1", text("first"), InputClass::Write);
        sim.input(&cog_id, "r2", text("second"), InputClass::Write);
        sim.run(None);
        assert_eq!(sim.world.outcomes.get("r1"), Some(&Ok(text("first"))));
        (cog_id, sim.crash(Crash::Process))
    }

    /// `world` with a row withdrawing the answers under `id` after the
    /// rows it holds of `cog_id`.
    fn withdrawn(mut world: World, cog_id: &CogId, id: &str) -> World {
        let rows = world.store.read(cog_id);
        let (position, mclock) = (rows.len() as u64, rows.last().map_or(0, |last| last.row.mclock) + 1);
        let row = Row { mclock, body: Body::Input(InputBody::Withdrawn { ids: vec![id.into()] }), sealed: None };
        let bytes = ByteRow::new(row.body.kind(), row.to_datum().to_cbor());
        world.store.take_in(cog_id, [Recorded { execution: cog_id.clone(), position, seq: position, row: bytes }])
            .expect("the withdrawal is taken in at the head");
        world
    }

    fn opened(world: World, cog_id: &CogId, every: Option<u64>) -> Sim<Script> {
        let mut sim = sim(world, every);
        sim.open(cog_id.clone(), Budget::default());
        sim.run(None);
        sim
    }

    fn arrivals(sim: &Sim<Script>, cog_id: &CogId, id: &str) -> usize {
        sim.world.store.read(cog_id).iter()
            .filter(|recorded| matches!(&recorded.row.body, Body::Input(InputBody::Arrival { id: heard, .. }) if heard == id))
            .count()
    }

    #[test]
    fn a_journal_that_withdraws_nothing_reads_and_checkpoints_as_before() {
        let (cog_id, world) = answered(Some(1));
        let fold = world.kept.get(&cog_id).expect("a checkpoint is kept").fold.clone();
        let Datum::Map(fields) = &fold else { panic!("a checkpoint's state is a map") };
        assert!(!fields.contains_key("withdrawn_answers"), "a cog that withdrew nothing spells no withdrawals");
        let folded = Folded::read(&fold).expect("it reads back");
        assert!(folded.withdrawn_answers.is_empty());
        for every in [None, Some(1)] {
            let (cog_id, world) = answered(Some(1));
            let sim = opened(world, &cog_id, every);
            assert!(sim.machine.turn_of("r1").is_some(), "{every:?}: its turn still reads back");
        }
    }

    #[test]
    fn a_withdrawal_keeps_the_id_heard_and_drops_its_reply_and_its_turn() {
        let (cog_id, world) = answered(None);
        let world = withdrawn(world, &cog_id, "r1");
        let mut sim = opened(world, &cog_id, Some(1));
        assert!(matches!(sim.machine.status(sim.machine.cog_of(&cog_id).expect("opened")),
            Some(crate::machine::Status::Waiting(_))), "the withdrawal folds");
        assert_eq!(sim.machine.turn_of("r1"), None, "a withdrawn request has no turn");
        assert!(sim.machine.turn_of("r2").is_some(), "another request's turn stands");
        sim.world.outcomes.clear();
        sim.input(&cog_id, "r1", text("again"), InputClass::Write);
        sim.input(&cog_id, "r3", text("third"), InputClass::Write);
        sim.run(None);
        assert_eq!(arrivals(&sim, &cog_id, "r1"), 1, "the id stays heard: the cog never hears it again");
        assert_eq!(sim.world.outcomes.get("r1"), None, "no caller is answered its reply");
        assert_eq!(sim.world.outcomes.get("r3"), Some(&Ok(text("third"))));

        let Datum::Map(fields) = &sim.world.kept.get(&cog_id).expect("a checkpoint after the withdrawal").fold else {
            panic!("a checkpoint's state is a map")
        };
        assert_eq!(fields.get("withdrawn_answers"), Some(&Datum::List(vec![text("r1")])));
        assert!(!fields.contains_key("arrivals") && fields.contains_key("arrivals_beside_withdrawals"),
            "a reader that predates withdrawals finds no arrivals and refuses the checkpoint");
        let restored = opened(sim.crash(Crash::Process), &cog_id, Some(1));
        assert_eq!(restored.machine.turn_of("r1"), None, "restored from its checkpoint, still withdrawn");
        assert!(restored.machine.turn_of("r3").is_some());
    }

    #[test]
    fn a_withdrawn_request_is_refused_by_name_and_its_turn_is_never_read_again() {
        let (cog_id, world) = answered(None);
        let mut sim = opened(world, &cog_id, Some(1));
        sim.world.outcomes.clear();
        assert_eq!(sim.withdraw_answers(&[cog_id.clone()], &["r1".into(), "never".into()]),
            Err(super::WithdrawRefused::NotHeard("never".into())));
        assert!(sim.machine.turn_of("r1").is_some(), "a refused withdrawal withdraws nothing");
        sim.withdraw_answers(&[cog_id.clone()], &["r1".into()]).expect("withdrawn");
        sim.run(None);
        let rows = sim.world.store.read(&cog_id);
        assert!(matches!(&rows.last().expect("rows").row.body, Body::Input(InputBody::Withdrawn { ids }) if ids == &["r1"]),
            "one row for the cog, naming its ids");
        sim.withdraw_answers(&[cog_id.clone()], &["r1".into()]).expect("withdrawn again");
        sim.run(None);
        assert_eq!(sim.world.store.read(&cog_id).len(), rows.len(), "withdrawn again, nothing more is written");
        sim.input(&cog_id, "r1", text("again"), InputClass::Write);
        sim.run(None);
        assert!(sim.world.withdrawn.contains("r1"), "asked again, the caller is told it was withdrawn");
        assert_eq!(sim.world.outcomes.get("r1"), None);
        let mut restarted = opened(sim.crash(Crash::Process), &cog_id, Some(1));
        restarted.world.withdrawn.clear();
        restarted.input(&cog_id, "r1", text("again"), InputClass::Write);
        restarted.run(None);
        assert!(restarted.world.withdrawn.contains("r1"), "after a restart too");
        assert_eq!(arrivals(&restarted, &cog_id, "r1"), 1);
    }

    #[test]
    fn a_reply_cut_off_before_its_answer_and_withdrawn_is_made_again_and_holds_nothing() {
        let (cog_id, mut world) = answered(None);
        let rows = world.store.read(&cog_id);
        let reply = rows.iter().rposition(|recorded| matches!(&recorded.row.body, Body::Eff(eff) if eff.tag.op.0 == "reply"))
            .expect("r2's reply");
        let kept: Vec<Recorded<ByteRow>> = rows[..=reply].iter().map(|recorded| Recorded {
            execution: recorded.execution.clone(), position: recorded.position, seq: recorded.seq,
            row: ByteRow::new(recorded.row.body.kind(), recorded.row.to_datum().to_cbor()),
        }).collect();
        world.store = crate::sim::Store::default();
        world.store.take_in(&cog_id, kept).expect("the rows up to r2's reply are taken in");
        let mut sim = opened(withdrawn(world, &cog_id, "r2"), &cog_id, None);
        assert_eq!(sim.machine.turn_of("r2"), None, "the reply made again does not bring the withdrawn answer back");
        sim.world.outcomes.clear();
        sim.input(&cog_id, "r2", text("again"), InputClass::Write);
        sim.input(&cog_id, "r3", text("third"), InputClass::Write);
        sim.run(None);
        assert!(sim.world.withdrawn.contains("r2"), "asked again, the caller is told it was withdrawn");
        assert_eq!(sim.world.outcomes.get("r3"), Some(&Ok(text("third"))), "the reply was answered, and the cog serves on");
    }

    #[test]
    fn a_withdrawal_of_an_id_never_heard_does_not_fold() {
        let (cog_id, world) = answered(None);
        let sim = opened(withdrawn(world, &cog_id, "never"), &cog_id, None);
        let Some(crate::machine::Status::Refused(crate::machine::OpenRefused::Forged(why))) =
            sim.machine.status(sim.machine.cog_of(&cog_id).expect("opened")).cloned() else {
            panic!("{:?}", sim.machine.status(sim.machine.cog_of(&cog_id).expect("opened")))
        };
        assert!(why.contains("never heard"), "{why}");
    }
}
```

<a name="chunk-withdrawn-module"></a><sub>[`src/answers_withdrawn.rs`](../../crates/x0k-runtime/src/answers_withdrawn.rs) · `#withdrawn-module` · assembles [withdrawn-hear](#chunk-withdrawn-hear) · [withdrawn-withdraw](#chunk-withdrawn-withdraw) · [withdrawn-abandon](#chunk-withdrawn-abandon) · [withdrawn-turn](#chunk-withdrawn-turn) · [withdrawn-checkpoint](#chunk-withdrawn-checkpoint) · [withdrawn-tests](#chunk-withdrawn-tests)</sub>

```rust {#withdrawn-module file="src/answers_withdrawn.rs"}
//! Withdrawing the answers a cog gave under one request's id
//! (`corpora/x0k/implementation/platform/runtime-answers-withdrawn.md`).
use std::collections::{BTreeMap, BTreeSet};

use x0k_runtime_contract::{Datum, DurabilityClass};

use crate::ids::{CogId, CogSlot, Now, Position};
use crate::install::{HandlerRef, MachineHandler};
use crate::machine::{Cog, Command, Machine, Opening, Status};
use crate::row::{AttemptResult, Body, InputBody};
use crate::row_datum::{Fields, NotARow};

<<withdrawn-hear>>

<<withdrawn-withdraw>>

<<withdrawn-abandon>>

<<withdrawn-turn>>

<<withdrawn-checkpoint>>

<<withdrawn-tests>>
```
