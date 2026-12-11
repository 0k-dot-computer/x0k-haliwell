# Evolve: a cog takes a new program at its receive

```turtle folio:document
implementation:platform\/runtime-evolve a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "Evolve: a serving cog that stands at its receive, with nothing else outstanding, takes a new program. The state the cog carries is the argument of that receive, so the machine needs nothing from the old instance: it has the adapter pin the new closed procedure, writes one evolve row naming the program, the state, the pin and the receive it closes, and starts the new program with the state as its input. A cog opened from its journal starts from its last evolve row and replays only what follows." ;
    x0k:concerns "shared-runtime", "evolve", "journal", "cells", "cogs" ;
    x0k:cites implementation:platform\/runtime,
        implementation:platform\/runtime-recovery,
        implementation:platform\/cell-cog-match ;
    x0k:constrainedBy architecture:machine-of-cogs ;
    x0k:implements architecture:execution-journal ;
    x0k:motivatedBy intent:aa741f3d-6c4a-f952-009c-41aca610cef0 ;
    folio:tangleCrate "crates/x0k-runtime" ;
    folio:tangleRoot "src/evolve.rs" .
```

A cog that serves calls for months will outlive its code. `execution-journal`
names the row for that, `evolve`: a supported program evolution at a
declared safe boundary. This chapter is the boundary the machine supports
first, and what it writes there.

## The boundary

A serving cog is at its **receive** when it waits on one effect, a
`next` on the machine's serve interface that no call has reached, and no
other effect of its is unanswered. Nothing is under way: no call taken and
not replied, no effect in the world.

A receive is a boundary only when it carries a state: its argument is
not null. A program that passes nothing to `next` has not said what it
holds, so the machine neither evolves it nor rolls a call of it back;
starting it again from null would lose whatever it held.

A program can say what it holds at its admission. One that **rests on its
input** (`CogSpec::rests_on_input`, recorded in its `admit` row) declares
three things: its receives carry no state; wherever nothing of it is under
way it holds nothing past its input, the input it was admitted on or the
one its latest `evolve` row names; and started from its entry on that
input it goes on as it would have, its first effect the receive it would
have issued next. A carried cell's carrier declares it
(`x0k:implementation/platform/cell-carrier`); no other program is presumed
to. The declaration is not a state, so the machine still neither evolves
nor rolls back a cog whose receive carries none. What it allows is a
resume that starts the program again rather than replaying it from its
first row (`x0k:implementation/platform/runtime-recovery`, "Opening").

The machine checks what it can of the declaration. A cog whose journal
holds a receive that carries a state broke it: a resume replays it from
its first row, since a start on its input would lose the state, and a
start on a receive's state would presume the state is all it holds. A
program that issues anything but a receive first from its entry broke it
too: that issue is refused before it is written, and the cog stops as one
whose replay diverged (`x0k:implementation/platform/runtime`, "Issuing an
effect"). So a resume that starts it fresh never makes an earlier first
effect again. The machine sees only that first issue: that the program
does nothing between its reply's answer and its next receive is the
program's own obligation, which the carrier keeps.

The declaration belongs to the program it was made for. An `evolve` row
that names the program and pin the cog already runs, the row a call
rolled back or abandoned writes, keeps it. One that names another program
or another pin is a real evolve and clears it: the new program declared
nothing.

A resume reads where the program rested from the journal, at a row,
rather than from the cog as it stands ("Resting at a row"): every effect
issued before the row had its final answer, or was withdrawn, at a row
before it, and every call taken before the row was replied at a row
before it. A program that rests on its input can be started again on its
input at a receive that rested so, and where
it rested past its last reply with no receive after it: it starts fresh,
and its first receive is a new one. The journal records where each answer
was written, not where the program heard it, so an answer written before
the row is read as heard before it: a program that rests on its input
hears every earlier answer before it issues its receive.

At that point everything the cog will ever do depends on two things, its
program and what the program holds. A program written as a loop over its
state passes the state to `next` as its argument
(`x0k:implementation/platform/cell-cog-match`), so what it holds is in the
journal already, as that effect's argument. The machine does not need to
ask the old instance for anything.

## What an evolve does

`Machine::evolve` is given the cog and a program's name.

1. It checks the cog is at its receive, and has the adapter pin the closed
   procedure the program makes with the state as its input and the cog's
   installs. Nothing is written yet. A request that arrives for the cog
   meanwhile is held, and reaches the receive that stands once the evolve
   is made or dropped.
2. When the pin comes back, it checks again. If a call arrived meanwhile,
   or the program has no pin, the evolve is dropped and nothing was
   written.
3. Otherwise it writes one `evolve` row: the program, the state, the pin,
   and the position of the receive it closes. The receive is withdrawn; a
   call that reaches for it later finds the new program's receive instead.
4. It starts the program from its entry with the state as its input, its
   first effect taking the next ticket.

A new program whose state has another shape migrates the state it is
handed as its first step. That step is the program's own and pure, so a
replay computes it again; the machine has no migration hook.

A crash before the row leaves the cog on its old program at its receive.
A crash after it leaves a journal that says where the cog stands.

## Opening a cog that has evolved

The fold treats an evolve row as a new beginning. The cog's program, input
and pin are the row's; the receive it names is withdrawn; and the queue of
effects the program will make again is emptied, because the program that
made them is not the one that runs. The instance is started from the new
program's entry and replays only the rows after the row. A checkpoint
taken before an evolve the journal holds is dropped, since it holds an
instance of the program the cog left.

So an evolve also bounds a replay: nothing before a cog's last evolve is
run again.

<a name="chunk-evolve"></a><sub>[`src/evolve.rs`](../../crates/x0k-runtime/src/evolve.rs) · `#evolve`</sub>

```rust {#evolve}
//! Evolve: a serving cog at its receive takes a new program over the
//! state its receive carries
//! (`corpora/x0k/implementation/platform/runtime-evolve.md`).

use std::collections::BTreeMap;
use std::fmt;

use x0k_journal::Recorded;
use x0k_runtime_contract::Datum;

use crate::adapter::Fault;
use crate::ids::{ClosurePin, CogSlot, Now, Position};
use crate::install::{HandlerRef, MachineHandler};
use crate::machine::{Cog, Command, Machine, OpenRefused, Status};
use crate::invocation::Reply;
use crate::row::{Body, AttemptResult, InputBody, Row};

/// Why a cog was not evolved.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum EvolveRefused {
    /// The directory holds no such cog.
    NotHeld,
    /// The cog does not stand at its receive, and why.
    NotAtReceive(Elsewhere),
    /// An evolve of the cog is under way.
    Evolving,
}

impl fmt::Display for EvolveRefused {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            EvolveRefused::NotHeld => write!(f, "no such cog is held"),
            EvolveRefused::NotAtReceive(why) => write!(f, "the cog is not at its receive: {why}"),
            EvolveRefused::Evolving => write!(f, "an evolve of the cog is under way"),
        }
    }
}

impl std::error::Error for EvolveRefused {}

/// Where a cog stands when it is not at its receive.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum Elsewhere {
    /// It is not waiting.
    NotWaiting,
    /// It waits on more than one effect, or on one it did not issue.
    WaitsOnMore,
    /// It waits on something other than a `next` on the serve interface.
    NotAReceive,
    /// A call has reached its receive.
    CallTaken,
    /// Another effect of its is unanswered.
    EffectUnanswered,
    /// Its receive carries no state.
    NoState,
}

impl fmt::Display for Elsewhere {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str(match self {
            Elsewhere::NotWaiting => "it is not waiting",
            Elsewhere::WaitsOnMore => "it waits on more than one effect",
            Elsewhere::NotAReceive => "it waits on something other than a receive",
            Elsewhere::CallTaken => "a call has reached its receive",
            Elsewhere::EffectUnanswered => "another effect of its is unanswered",
            Elsewhere::NoState => "its receive carries no state",
        })
    }
}

impl Cog {
    /// The receive the cog stands at: the one effect it waits on, a `next`
    /// on the serve interface no call has reached, with no other effect
    /// unanswered.
    fn receive(&self) -> Result<Position, Elsewhere> {
        let Status::Waiting(on) = &self.status else { return Err(Elsewhere::NotWaiting) };
        let [ticket] = on.as_slice() else { return Err(Elsewhere::WaitsOnMore) };
        let first = *self.tickets.get(ticket).ok_or(Elsewhere::WaitsOnMore)?;
        let issued = &self.issued[&first];
        let serving = matches!(self.handler_of(first), Some(HandlerRef::Machine(MachineHandler::Serve)));
        if !serving || issued.tag.op.0 != "next" {
            return Err(Elsewhere::NotAReceive);
        }
        if issued.withdrawn || issued.attempts.iter().any(|attempt| attempt.outcome.is_some()) {
            return Err(Elsewhere::CallTaken);
        }
        if issued.arg == Datum::Null {
            return Err(Elsewhere::NoState);
        }
        let unanswered = self.issued.values()
            .filter(|held| !held.withdrawn)
            .filter(|held| !held.attempts.iter().any(|attempt| attempt.outcome.as_ref().is_some_and(AttemptResult::is_final)))
            .count();
        if unanswered != 1 || !self.replay.is_empty() {
            return Err(Elsewhere::EffectUnanswered);
        }
        Ok(first)
    }

    /// Stand on `program` with `input`, pinned as `closure`: the receive
    /// first issued at `closed` is withdrawn, nothing recorded before is
    /// made again, and the instance's first effect takes the next ticket.
    /// A declaration that the program rests on its input stands only while
    /// the program and its pin do.
    fn evolve_to(&mut self, closed: Position, program: String, input: Datum, closure: ClosurePin) {
        if let Some(issued) = self.issued.get_mut(&closed) {
            issued.withdrawn = true;
            issued.counted = false;
            let ticket = issued.ticket;
            self.set.withdraw(ticket);
        }
        self.replay.clear();
        self.rereading.clear();
        if program != self.program || closure != self.closure {
            self.rests_on_input = false;
        }
        self.program = program;
        self.input = input;
        self.closure = closure;
        self.start_ticket = self.set.next_ticket();
    }

    /// Fold an `evolve` row: the cog stands where the row says.
    pub(crate) fn fold_evolve(&mut self, at: Position, evolved: &Datum) -> Result<(), OpenRefused> {
        let forged = |why: &str| OpenRefused::Forged(format!("the evolve row at {at}: {why}"));
        let Datum::Map(fields) = evolved else { return Err(forged("it is not a map")) };
        let (Some(Datum::Text(program)), Some(Datum::Text(closure)), Some(Datum::Integer(closed)), Some(input)) =
            (fields.get("program"), fields.get("closure"), fields.get("closed"), fields.get("input")) else {
            return Err(forged("it names no program, pin, receive or state"));
        };
        let closed = closed.to_u64().filter(|closed| self.issued.contains_key(closed))
            .ok_or_else(|| forged("it closes no effect"))?;
        if let Some(failed) = fields.get("failed") {
            let (to, _) = crate::invocation::reply_of(failed).ok_or_else(|| forged("its failed call names no caller"))?;
            self.abandon(Some((to, at)));
        }
        self.evolve_to(closed, program.clone(), input.clone(), ClosurePin(closure.clone()));
        Ok(())
    }
}

impl Machine {
    /// Evolve `cog` to `program`: at its receive, have the adapter pin the
    /// closed procedure `program` makes with the state the receive
    /// carries. The row is written, and the program started, when the pin
    /// answers and the cog still stands there.
    pub fn evolve(&mut self, cog: CogSlot, program: &str) -> Result<Vec<Command>, EvolveRefused> {
        let held = self.cogs.get_mut(&cog).ok_or(EvolveRefused::NotHeld)?;
        if held.evolving.is_some() {
            return Err(EvolveRefused::Evolving);
        }
        let first = held.receive().map_err(EvolveRefused::NotAtReceive)?;
        let input = held.issued[&first].arg.clone();
        let installs = held.table.view().map(|(_, install)| install.clone()).collect();
        held.evolving = Some((program.to_string(), first));
        Ok(vec![Command::Close { cog, adapter: held.adapter, program: program.to_string(), input, installs }])
    }

    /// The adapter's answer to an evolve's `Command::Close`; `false` when
    /// no evolve of `id` is under way. With the pin, and the cog still at
    /// the same receive, write the `evolve` row and start the program;
    /// otherwise drop the evolve, having written nothing.
    pub(crate) fn evolved(&mut self, now: Now, id: CogSlot, closure: &Result<ClosurePin, Fault>, out: &mut Vec<Command>)
        -> bool {
        let Some(cog) = self.cogs.get_mut(&id) else { return false };
        let Some((program, first)) = cog.evolving.take() else { return false };
        let (Ok(closure), Ok(still)) = (closure, cog.receive()) else { return true };
        if still != first {
            return true;
        }
        let input = cog.issued[&first].arg.clone();
        let row = Datum::Map(BTreeMap::from([
            ("program".to_string(), Datum::Text(program.clone())),
            ("input".to_string(), input.clone()),
            ("closure".to_string(), Datum::Text(closure.0.clone())),
            ("closed".to_string(), Datum::Integer(first.into())),
        ]));
        let position = cog.append(now, Body::Evolve(row), out);
        out.push(Command::WaitDurable { cog_id: cog.cog_id.clone(), position });
        cog.evolve_to(first, program, input, closure.clone());
        cog.start(id, out);
        let cog_id = cog.cog_id.clone();
        if let Some(listening) = self.listening.get_mut(&cog_id) {
            listening.retain(|(listener, _)| *listener != id);
        }
        true
    }
}
```

## A call that faults is rolled back

A serving cog whose program faults while a call is taken and not replied
does not end. The call ends: the machine answers its caller `{error}`,
naming the fault, and the cog goes back to its receive with the state it
had there, the argument of the `next` that took the call.

It is the same row. The machine writes an `evolve` row naming the program
the cog already runs and its pin, the state, the receive that took the
call, and under `failed` the caller's request and what it is answered.
Every effect the faulted call left unanswered is withdrawn, and an
attempt in flight is cancelled where its handler can cancel. Effects that
completed are not undone: a replay never reverses an act. The program is
started again from its entry with the state, as after any evolve. The row
names the program the cog runs, so a declaration that it rests on its
input stands ("The boundary").

A replay does not run the faulted call again: the cog opens from the
row. The fold reads the caller's answer from the row, so a caller that
asks again is answered the same.

A fault with no call taken, a fault in a cog whose receive carried no
state, and a fault met while the program is still making its recorded
effects again, end the cog as before.

<a name="chunk-evolve-2"></a><sub>[`src/evolve.rs`](../../crates/x0k-runtime/src/evolve.rs) · `#evolve` · continues</sub>

```rust {#evolve}

impl Cog {
    /// The call the cog has taken and not replied to: the receive that
    /// took it, by its first position, and the request's identity.
    fn serving(&self) -> Option<(Position, String)> {
        self.issued.iter().rev().find_map(|(first, issued)| {
            let serving = matches!(self.handler_of(*first), Some(HandlerRef::Machine(MachineHandler::Serve)));
            if !serving || issued.tag.op.0 != "next" || issued.withdrawn || issued.arg == Datum::Null {
                return None;
            }
            let from = issued.attempts.iter().find_map(|attempt| attempt.outcome.as_ref().and_then(crate::sealed::caller_of))?;
            (!self.replied.contains_key(&from)).then_some((*first, from))
        })
    }

    /// Withdraw every effect that has no final answer, and answer `failed`
    /// its caller from the row at its position: what a rolled-back call
    /// leaves, live and in the fold.
    fn abandon(&mut self, failed: Option<(String, Position)>) -> Vec<(Position, Position)> {
        let mut cancelled = Vec::new();
        for (first, issued) in &mut self.issued {
            let answered = issued.attempts.iter().any(|attempt| attempt.outcome.as_ref().is_some_and(AttemptResult::is_final));
            if issued.withdrawn || answered {
                continue;
            }
            issued.withdrawn = true;
            issued.counted = false;
            self.set.withdraw(issued.ticket);
            cancelled.extend(issued.attempts.last().map(|attempt| (*first, attempt.at)));
        }
        if let Some((to, at)) = failed {
            self.replied.insert(to, at);
        }
        cancelled
    }

    /// A fault with a call taken: answer the caller the fault, write the
    /// row, and stand at the receive again with the state it carried.
    /// `false` when no call is taken, or the program is still replaying.
    pub(crate) fn rolled_back(&mut self, now: Now, id: CogSlot, why: &str, out: &mut Vec<Command>) -> bool {
        if !self.replay.is_empty() {
            return false;
        }
        let Some((first, from)) = self.serving() else { return false };
        let input = self.issued[&first].arg.clone();
        let answer = Datum::Map(BTreeMap::from([("error".to_string(), Datum::Text(format!("the call faulted: {why}")))]));
        let failed = Datum::Map(BTreeMap::from([
            ("to".to_string(), Datum::Text(from.clone())), ("value".to_string(), answer.clone()),
        ]));
        let row = Datum::Map(BTreeMap::from([
            ("program".to_string(), Datum::Text(self.program.clone())),
            ("input".to_string(), input.clone()),
            ("closure".to_string(), Datum::Text(self.closure.0.clone())),
            ("closed".to_string(), Datum::Integer(first.into())),
            ("failed".to_string(), failed),
        ]));
        // A sealed call's failure is sealed under it: a fault's words can
        // hold what the call carried.
        let marked = match self.sealing.as_ref().filter(|call| **call == from) {
            Some(call) => crate::sealed::Marked::Under(call.clone()),
            None => crate::sealed::Marked::ByRow,
        };
        let position = self.append_marked(now, Body::Evolve(row), marked, out);
        out.push(Command::WaitDurable { cog_id: self.cog_id.clone(), position });
        self.replies.insert(from.clone(), Reply { value: answer, failed: None });
        for (effect, attempt) in self.abandon(Some((from, position))) {
            if let Some(handler) = self.handler_of(effect).cloned() {
                out.push(Command::Cancel { cog: id, attempt, handler });
            }
        }
        let (program, closure) = (self.program.clone(), self.closure.clone());
        self.evolve_to(first, program, input, closure);
        self.start(id, out);
        true
    }
}
```

## Checkpoints fall at the receive

A checkpoint is taken at a wait, once enough rows have been written since
the last (`x0k:implementation/platform/runtime-recovery`, "Checkpoints").
For a cog that serves from a state, the wait that is due may fall in the
middle of a call, where the instance holds a half-made answer. Such a cog
is checkpointed at its receive instead: a checkpoint that is due while a
call is under way waits for the cog to stand at its receive again. There
the instance holds its state and nothing else, so the checkpoint is as
small as the state, and a resume from it never re-enters a call.

A cog whose receive carries no state, as a carried cell's does, is
checkpointed only while no call is under way: from the moment it asks for
its next call until one reaches it. Mid-call its instance holds the call,
the input it was given and whatever was read for it, which for a carried
cell is its whole read set. At its receive it holds the program and
nothing else. It may wait on more than its receive there. A cog that
serves nothing is checkpointed at any wait.

<a name="chunk-evolve-3"></a><sub>[`src/evolve.rs`](../../crates/x0k-runtime/src/evolve.rs) · `#evolve` · continues</sub>

```rust {#evolve}

impl Cog {
    /// Whether a call is under way: a call has reached the cog's latest
    /// `next` and it has not asked for the next; or, for a cog that serves
    /// from a state, it does not stand at its receive.
    pub(crate) fn mid_call(&self) -> bool {
        let latest = self.issued.iter().rev().find(|(first, issued)| {
            issued.tag.op.0 == "next"
                && matches!(self.handler_of(**first), Some(HandlerRef::Machine(MachineHandler::Serve)))
        });
        match latest {
            Some((_, issued)) if issued.arg != Datum::Null => self.receive().is_err(),
            Some((_, issued)) => !issued.withdrawn && issued.attempts.iter().any(|attempt| attempt.outcome.is_some()),
            None => false,
        }
    }
}
```

## Resting at a row

Whether a cog rested at a row is read from what its opening folded: the
row each effect's final answer or withdrawal was written at, and the row
each call was replied at. The rows a resume read after a checkpoint are
all it has rows for; whatever the fold holds from before the first of
them came before any row it asks about. Each position is judged by the
row that holds it, read from those rows:

- An answer or a withdrawal written at the row or after it means its
  effect was under way there.
- An effect withdrawn with no withdrawal row of its own is judged by the
  turn it hit. A withdrawal of a call's answers withdraws what that
  call's turn left without a final answer: the effects issued after the
  call arrived and before its reply. So the effect was under way at the
  row when a withdrawal written at the row or after it names a call that
  arrived before the effect and replied after it, and no withdrawal
  written before the row names such a call. A sealed call is the
  exception: once withdrawn its key may be destroyed, so it is never read
  again, and what its turn left counts as withdrawn at its reply
  (`x0k:implementation/platform/runtime-sealed-calls`). An `evolve` row that ends a
  turn withdraws every effect left without a final answer, and the turn
  it ends has no reply. Every `evolve` row lies before the rows a resume
  asks about, its end and a receive it replays from, so what an abandoned
  turn left never counts.
- A call was replied before the row when its reply's `eff` row is before
  it. Withdrawing the call's answers later drops the reply from the fold,
  not from the journal: a call whose answers were withdrawn was replied
  before the row unless its reply's row is at the row or after it.
- A reply whose `eff` row was written and whose answer row was not is
  done at its row, unless the machine refused it. The machine performs it
  again from that row as it settles, before a fresh start or at the
  catch-up after a start at a receive
  (`x0k:implementation/platform/runtime-recovery`, "Settling"), and its
  answer carries nothing a program reads. A refusal is an answer the
  program reads, so a refused reply was under way. Whether the machine
  refuses it is decided from what stood at its row (`Cog::refusal`),
  save the bound on outstanding effects: its count falls as the program
  hears answers, which no row records, so under that bound such a reply
  counts as under way.

<a name="chunk-evolve-4"></a><sub>[`src/evolve.rs`](../../crates/x0k-runtime/src/evolve.rs) · `#evolve` · continues</sub>

```rust {#evolve}

impl Cog {
    /// Whether nothing of the cog was under way at the row `at`: every
    /// effect first issued before it had its final answer, or was
    /// withdrawn, at a row before it, or is a reply whose answer was never
    /// written and that the machine does not refuse, under no bound on
    /// outstanding effects; and every call taken before it was replied at a
    /// row before it. `rows` are the rows its opening read.
    pub(crate) fn rested_at(&self, at: Position, rows: &[Recorded<Row>]) -> bool {
        let mut settled_late = std::collections::BTreeSet::new();
        let mut taken_back_late = std::collections::BTreeSet::new();
        let mut replied_late = std::collections::BTreeSet::new();
        for recorded in rows.iter().filter(|recorded| recorded.position >= at) {
            match &recorded.row.body {
                Body::EffResult(result) => settled_late.extend(self.attempts.get(&result.answers).copied()),
                Body::Input(InputBody::Arrival { answers, .. }) => settled_late.extend(self.attempts.get(answers).copied()),
                Body::Input(InputBody::Withdrawn { ids }) => taken_back_late.extend(ids.iter()),
                // A sealed reply's row holds whom it went to as its call.
                Body::Eff(eff) if eff.attempt_of.is_none() && eff.tag.op.0 == "reply" && self.serves(recorded.position) =>
                    replied_late.extend(crate::invocation::reply_of(&eff.arg).map(|(to, _)| to)
                        .or_else(|| recorded.row.sealed.as_ref().map(|sealed| sealed.call.clone()))),
                _ => {}
            }
        }
        settled_late.extend(self.withdrawals.range(at..).map(|(_, first)| *first));
        let withdrawn_by_row: std::collections::BTreeSet<Position> = self.withdrawals.values().copied().collect();
        let replied_before = |from: &String| self.replied.get(from).is_some_and(|row| *row < at)
            || self.withdrawn_answers.contains(from) && !replied_late.contains(from);
        // The turn of each call whose answers were withdrawn, from its
        // arrival to its reply, and whether the withdrawal is at `at` or after.
        let turns: Vec<(bool, Position, Position)> = self.withdrawn_answers.iter().filter_map(|id| {
            let arrived = *self.arrivals.get(id)?;
            let (replied, _) = self.issued.range(arrived + 1..).find(|(first, issued)| self.serves(**first)
                && issued.tag.op.0 == "reply"
                && matches!(crate::invocation::arg_field(&issued.arg, "to"), Some(Datum::Text(to)) if to == id))?;
            // A withdrawn sealed call is never read again: it counts as
            // withdrawn at its reply, wherever its withdrawal's row is.
            Some((taken_back_late.contains(id) && !self.sealed_call(id), arrived, *replied))
        }).collect();
        let hit = |late: bool, first: Position| turns.iter()
            .any(|(at_or_after, arrived, replied)| *at_or_after == late && *arrived < first && first < *replied);
        self.issued.range(..at).all(|(first, issued)| {
            let answered = issued.attempts.iter().any(|attempt| attempt.outcome.as_ref().is_some_and(AttemptResult::is_final));
            let withdrawn_late = !withdrawn_by_row.contains(first) && hit(true, *first) && !hit(false, *first);
            let withdrawn = issued.withdrawn && !withdrawn_late;
            let unanswered_reply = self.serves(*first) && issued.tag.op.0 == "reply"
                && issued.attempts.iter().all(|attempt| attempt.outcome.is_none())
                && self.budget.outstanding.is_none()
                && self.refusal(issued.handle, &issued.tag.op, &issued.arg, *first).is_none();
            if settled_late.contains(first) || !(answered || withdrawn || unanswered_reply) {
                return false;
            }
            if issued.withdrawn || !self.serves(*first) || issued.tag.op.0 != "next" {
                return true;
            }
            let from = issued.attempts.iter().find_map(|attempt| attempt.outcome.as_ref().and_then(crate::sealed::caller_of));
            from.is_some_and(|from| replied_before(&from))
        })
    }
}
```

## What this does not do yet

Only the receive of a serving cog is a boundary. A drive or a method graph
suspended across model calls has no receive, and evolving one waits on a
boundary of its own. The native shell has no call for it: it is reached
through the machine, which the simulator does. A re-run against a tape
(`x0k:implementation/platform/runtime-tape`) does not follow a recording
across an evolve. A call that runs out of its budget is not rolled back: it ends the
cog, as it did.
