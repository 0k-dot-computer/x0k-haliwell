# Resuming a cog from its journal

```turtle folio:document
implementation:platform\/runtime-recovery a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "How the machine resumes a cog, written once for every adapter: verify the journal is this machine's record of the execution, fold it into the cog's effects and outstanding set, settle every effect left without a final answer by the one recovery rule its operation declared, and run the program again with its recorded effects queued for matching. The rule replays a recorded answer, performs an attempt known not sent, asks an observation once more, puts a consequential effect to its probe, and parks what nothing can settle." ;
    x0k:concerns "shared-runtime", "recovery", "replay", "journal", "effects" ;
    x0k:cites implementation:platform\/runtime,
        implementation:platform\/runtime-rows,
        implementation:platform\/runtime-conformance,
        implementation:malleable-runtime\/effect-recovery ;
    x0k:implements architecture:effect-identity,
        architecture:execution-journal ;
    x0k:motivatedBy intent:ee2d8c8f-9786-df30-2d9c-7eeb77758a77 ;
    folio:tangleCrate "crates/x0k-runtime" ;
    folio:tangleRoot "src/open.rs" .
```

A cog's process can die between any two of the machine's commands, and the
machine it ran on can lose power with rows still in the operating
system's cache. Either way what remains is a prefix of the cog's journal,
and `execution-journal` makes a prefix enough: resuming is reading it, and
nothing else has to agree with it. This appendix to
`x0k:implementation/platform/runtime` is that reading. It is the machine's,
for every adapter: no adapter runs recovery as a program of its own
(`machine-of-cogs` §5).

```x0k:transclude {ref="x0k:architecture/execution-journal#what-a-crash-leaves"}
```

Take the cog of the machine's suite, which counts twice through a counter
and reads a clock once. Say its process died after the counter performed
the first count and before the answer came back. The journal holds the
`admit` row and the first count's `eff` row, durable because a count
changes the world, and nothing after. The counter's world holds the count.
Resuming must neither count again nor lose the count: it has to ask the
counter whether that effect happened.

## Opening

The embedder opens an execution by its id and the adapter that will run it;
the machine asks for the journal and waits for its rows.

<a name="chunk-open-imports"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#open-imports`</sub>

```rust {#open-imports}
//! Resuming an execution from its journal: verify, fold, settle every
//! effect left without an answer, and run the program again against the
//! record (`corpora/x0k/implementation/platform/runtime-recovery.md`).
use x0k_journal::Recorded;
use x0k_runtime_contract::{Datum, EdgeFailure, OnPark, Probed, Recovery, Reference};

use crate::budget::Budget;
use crate::checkpoint::{row_digest, Checkpoint, Folded};
use crate::ids::{is_machine_interface, CapabilityId, CogSlot, CogId, Now, Position};
use crate::install::{HandlerRef, MachineHandler, Table};
use crate::machine::{root_id, AdmitRefused, Cog, Command, Issued, Machine, OpenRefused, Opening, Reread, Served, Status};
use crate::recovery::{what_next, Attempt, Next};
use crate::row::{AdmitBody, Body, EffBody, InputBody, AttemptResult, Row};
use crate::set::State;
```

<a name="chunk-open-open"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#open-open`</sub>

```rust {#open-open}
impl Machine {
    /// Resume `cog_id` from its journal on `adapter`, under `budget`: have the
    /// embedder read its rows.
    pub fn open(&mut self, cog_id: CogId, adapter: &'static str, budget: Budget)
        -> Result<(CogSlot, Vec<Command>), AdmitRefused> {
        let id = self.enter(cog_id.clone(), adapter, budget)?;
        Ok((id, vec![Command::Read { cog: id, cog_id, checkpoint: true }]))
    }
```

When the rows arrive they are verified, the handles their admission
recorded are installed again, and the rows are folded into the cog. A
journal that ended is released with its terminal. The instance starts from
its entry, and every effect the journal left without a final answer is
settled once the program has caught up with its record: made its recorded
effects, withdrawals and checks again. Settling any earlier could perform
an effect the program withdrew in a step the crash cut off before the
withdrawal was written.

<a name="chunk-open-opened"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#open-opened`</sub>

```rust {#open-opened}
    pub(crate) fn opened(&mut self, now: Now, id: CogSlot, rows: Vec<Recorded<Row>>, checkpoint: Option<Checkpoint>,
        out: &mut Vec<Command>) {
        let Some(cog) = self.cogs.get_mut(&id) else { return };
        if cog.status != Status::Opening {
            return;
        }
        if let Some(admit) = cog.spawned.take() {
            if rows.is_empty() {
                self.close(id, admit, out);
                return;
            }
        }
        if let Some(checkpoint) = checkpoint {
            if self.restored(now, id, &rows, checkpoint, out) {
                self.adopt_children(id, out);
            } else {
                let cog_id = self.cogs[&id].cog_id.clone();
                out.push(Command::Read { cog: id, cog_id, checkpoint: false });
            }
            return;
        }
        let verified = verify_journal(&cog.cog_id, cog.adapter, &rows);
        let admit = match verified {
            Ok(admit) => admit,
            Err(refused) => {
                let cog = self.cogs.get_mut(&id).expect("held above");
                return cog.halt(id, Status::Refused(refused), out);
            }
        };
        // No cog withdraws for a cog that runs.
        if let Some(why) = self.withdrawn_for_a_running_cog(&rows) {
            let cog = self.cogs.get_mut(&id).expect("held above");
            return cog.halt(id, Status::Refused(OpenRefused::Forged(why)), out);
        }
        let mut table = Table::default();
        self.install(&mut table, admit.installs);
        let cog = self.cogs.get_mut(&id).expect("held above");
        cog.table = table;
        cog.program = admit.program;
        cog.input = admit.input;
        cog.closure = admit.closure.unwrap_or_default();
        cog.rests_on_input = admit.rests_on_input;
        if let Err(refused) = rows.iter().skip(1).try_for_each(|recorded| cog.fold(recorded)) {
            return cog.halt(id, Status::Refused(refused), out);
        }
        cog.head = rows.len() as u64;
        cog.caught_up_to(now, id, &rows, Opening::Start, out);
        self.adopt_children(id, out);
    }
```

After the fold, the cog stands at the last row read. A terminal ends it;
otherwise every effect with no final outcome is settled once the program
has caught up with its record.

<a name="chunk-open-caught-up"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#open-caught-up`</sub>

```rust {#open-caught-up}
impl Cog {
    /// After the fold: stand at the last row read, and end if it is a
    /// terminal. Otherwise have every arrival not yet acknowledged
    /// acknowledged once durable, read again every journal read and load the
    /// rows recorded as references, and then make the instance as `opening`
    /// says.
    fn caught_up_to(&mut self, now: Now, id: CogSlot, rows: &[Recorded<Row>], opening: Opening, out: &mut Vec<Command>) {
        self.mclock = rows.last().map_or(0, |recorded| recorded.row.mclock);
        self.clock.fetch_max(self.mclock, std::sync::atomic::Ordering::Relaxed);
        self.last = rows.last().map(|recorded| recorded.row.clone());
        // Everything folded stands as what a replay could not make again:
        // the journal is committed once at open, so a read waits on it once.
        self.unmade = self.head.checked_sub(1);
        // Every destroy its withdrawal rows name is driven again, whether
        // the cog ends here or serves on.
        self.redrive_destroys(out);
        if let Some(Body::Terminal(ended)) = rows.last().map(|recorded| &recorded.row.body) {
            return self.halt(id, Status::Ended(ended.clone()), out);
        }
        // An answer that reached a total was written, and the end it called
        // for was not: end now, before the program runs past that answer.
        if let Some(unit) = self.budget.spent_unit(&self.spent) {
            let ended = crate::row::Ended::Exhausted(unit);
            let position = self.append(now, Body::Terminal(ended.clone()), out);
            out.push(Command::WaitDurable { cog_id: self.cog_id.clone(), position });
            return self.halt(id, Status::Ended(ended), out);
        }
        self.unsettled = self.issued.iter()
            .filter(|(_, issued)| !issued.attempts.iter().any(|attempt| attempt.outcome.as_ref().is_some_and(AttemptResult::is_final)))
            .map(|(first, _)| *first)
            .collect();
        if let Some((&last, _)) = self.unacked.last_key_value() {
            out.push(Command::WaitDurable { cog_id: self.cog_id.clone(), position: last });
        }
        let restart = self.restart_point(rows);
        let opening = match restart {
            Some(restart) => {
                self.restart_at(restart);
                Opening::Start
            }
            None => opening,
        };
        // What the program replays from: a receive, nothing, or every row read.
        let replays_from = match restart {
            Some(Restart::At(receive)) => receive,
            Some(Restart::Fresh) => self.head,
            // A replay reads nothing before the last `evolve` row: the
            // program starts again from the state it names.
            None => rows.iter().rev().find(|recorded| matches!(recorded.row.body, Body::Evolve(_))).map_or(0, |recorded| recorded.position),
        };
        if let Some(call) = self.open_sealed(id, replays_from, out) {
            return self.halt(id, Status::Stopped(format!("replaying it would read the withdrawn call {call} again")), out);
        }
        if self.rereading.is_empty() && self.unopened.is_empty() {
            return self.open_finished(now, id, opening, out);
        }
        for attempt in self.rereading.keys().copied().collect::<Vec<_>>() {
            out.push(self.perform(id, self.attempts[&attempt], attempt, false));
        }
        self.opening = Some(opening);
    }

    /// Settle what the journal left unanswered, once the program has caught
    /// up, and make the instance: from its entry, or from its snapshot,
    /// standing at its wait.
    pub(crate) fn open_finished(&mut self, now: Now, id: CogSlot, opening: Opening, out: &mut Vec<Command>) {
        self.settle_once_caught_up(now, id, out);
        match opening {
            Opening::Start => self.start(id, out),
            Opening::Restore { snapshot, waiting } => {
                out.push(Command::Restore {
                    cog: id, adapter: self.adapter, program: self.program.clone(), table: self.table.clone(), snapshot,
                });
                self.status = Status::Running;
                self.wait(id, waiting, out);
            }
        }
    }
}
```

A resume never reads again what was recorded before a point where it
can start the program again. Replayed from its first row, a program reads
again every answer its journal recorded by reference, every journal read
and every seed load; where a handler no longer holds such an answer, as a
host that held part of a call only in memory no longer does after a
restart (`x0k:implementation/malleable-runtime/never-journaled`), the
replay cannot go on. So when replaying would read again something recorded
before a point where a program that rests on its input rested, as the
boundary defines it (`x0k:implementation/platform/runtime-evolve`, "The
boundary"), the program is started again there on its input and replays
only what follows:

- **past every row**, when it rested at the journal's end: it starts
  fresh, nothing is replayed, and its first receive is a new one;
- otherwise **at the cog's latest receive**, when it rested at that
  receive's row: its first effect replays the receive, and whatever
  followed it, the turn it took included, is replayed with its answers
  read again.

Only a program that rests on its input, and whose journal shows it kept
its word, is started again. A receive that carries a state broke it: a
start on its input would lose the state, and a start on the state would
presume the state is all it holds, as a program that passes a count to
its receive and answers from a read it holds beside it shows. So does
every program that declared nothing: starting it again could lose
whatever it held, and a resume never guesses. Both are replayed from
their first row. A program that issues anything but its receive first is
stopped at that issue, before it is written ("The boundary" says how), so
a fresh start never makes a first effect twice; started at a receive, its
replay meets the receive it recorded and stops as diverged otherwise.

Where it rested is read at the row ("Resting at a row"): an effect issued
before the receive and answered or withdrawn after it, or a call taken
before it and replied after it, each means something was under way
there, and the program is replayed from its first row. A reply whose
`eff` row was written and whose answer row was not is done at its row,
unless the machine refuses it: settling performs it again from that row
("Settling"), and the turn that made it is not read again. A reply cut
off before its refusal's row is under way, and the replay refuses it as
the program meets it again. A turn cut off before its reply's row is
under way, and is read again as any turn cut off is. A checkpoint past the
turn does the same job faster, and losing one again costs a replay and
nothing else.

<a name="chunk-open-past-finished"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#open-past-finished`</sub>

```rust {#open-past-finished}
/// Where a resume starts the program again rather than replaying what
/// was recorded before.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
enum Restart {
    /// At the receive first issued here: the program's first effect
    /// replays it.
    At(Position),
    /// Past every row: the program starts fresh, its first effect a new one.
    Fresh,
}

impl Cog {
    /// Where a resume starts a program that rests on its input again so
    /// that nothing recorded before it is read again: past every row, when
    /// it rested there; otherwise at the newest receive it rested at, of
    /// those after the first row it would read again. `None` when the
    /// program declared nothing, a receive of it carried a state, nothing
    /// recorded before would be read again, or it rested at none of them.
    fn restart_point(&self, rows: &[Recorded<Row>]) -> Option<Restart> {
        // A sealed row is read again too: a resume opens it.
        let first_reread = self.rereading.keys().map(|attempt| self.attempts[attempt])
            .chain(self.sealed_rows.keys().filter_map(|at| self.effect_of_row(*at))).min()?;
        let carries_state = |first: &Position, issued: &Issued|
            self.serves(*first) && issued.tag.op.0 == "next" && issued.arg != Datum::Null;
        if !self.rests_on_input || self.issued.iter().any(|(first, issued)| carries_state(first, issued)) {
            return None;
        }
        if self.rested_at(self.head, rows) {
            return Some(Restart::Fresh);
        }
        // A receive it did not rest at, as one after a reply whose answer a
        // crash lost, is walked back over to an earlier one it rested at.
        self.issued.iter().rev()
            .filter(|(first, issued)| self.serves(**first) && issued.tag.op.0 == "next" && !issued.withdrawn)
            .map(|(first, _)| *first)
            .take_while(|receive| first_reread < *receive)
            .find(|receive| self.replay.contains(receive) && self.rested_at(*receive, rows))
            .map(Restart::At)
    }

    /// Start the program at `restart` on the cog's input: nothing
    /// recorded before it is made or read again.
    fn restart_at(&mut self, restart: Restart) {
        let from = match restart {
            Restart::At(receive) => {
                self.start_ticket = self.issued[&receive].ticket;
                receive
            }
            Restart::Fresh => {
                self.start_ticket = self.set.next_ticket();
                self.head
            }
        };
        self.replay.retain(|at| *at >= from);
        let attempts = &self.attempts;
        self.rereading.retain(|attempt, _| attempts[attempt] > from);
    }
}
```

The rows are this execution's only if they are this machine's record of
it: the first is an `admit` at position 0 whose identity hashes to the id
being opened, positions follow one another, nothing follows a terminal,
and the admission names the adapter opening it. Each check refuses by name.

<a name="chunk-open-verify"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#open-verify`</sub>

```rust {#open-verify}
/// The rows are this execution's, as this machine writes them: an `admit`
/// row at 0 whose identity names `cog_id`, on this adapter, and positions
/// that follow one another. Answers its admission.
fn verify_journal(cog_id: &CogId, adapter: &str, rows: &[Recorded<Row>]) -> Result<AdmitBody, OpenRefused> {
    if let Some((at, _)) = rows.iter().enumerate().find(|(at, recorded)| recorded.position != *at as u64) {
        return Err(OpenRefused::Forged(format!("the row at {at} holds position {}", rows[at].position)));
    }
    let Some(Body::Admit(admit)) = rows.first().map(|recorded| &recorded.row.body) else {
        return Err(OpenRefused::Forged("the first row is not an admit row".into()));
    };
    let named = match &admit.parent {
        Some((parent, at)) => parent.child(*at),
        None => root_id(admit),
    };
    if &named != cog_id {
        return Err(OpenRefused::Forged(format!("its admission names {named}, not {cog_id}")));
    }
    if let Some(at) = rows.iter().position(|recorded| matches!(recorded.row.body, Body::Terminal(_))) {
        if at + 1 != rows.len() {
            return Err(OpenRefused::Forged(format!("rows follow the terminal row at {at}")));
        }
    }
    if admit.adapter != adapter {
        return Err(OpenRefused::Pins { admitted: admit.adapter.clone(), running: adapter.to_string() });
    }
    Ok(admit.clone())
}
```

## Folding

Folding rebuilds what the live cog held. An `eff` row with no `attempt_of`
is an effect the program issued: it takes the next ticket, as it did when
it was issued, and joins the replay queue. A later attempt joins its
effect. A result row records its attempt's outcome, and a final one
arrives in the outstanding set exactly as it did live, at its own row;
that is what makes the replay hear what the live run heard. A withdrawal
takes its effect out of the set and joins the replay queue, and so does a
check, with what it found.

<a name="chunk-open-fold"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#open-fold`</sub>

```rust {#open-fold}
impl Cog {
    /// Fold one recorded row into the cog: its effects, their attempts and
    /// what each came to, its withdrawals and checks, and the queue of what
    /// the program will make again.
    fn fold(&mut self, recorded: &Recorded<Row>) -> Result<(), OpenRefused> {
        let at = recorded.position;
        let forged = |why: &str| OpenRefused::Forged(format!("the row at {at}: {why}"));
        let sealed = recorded.row.sealed.as_ref().map(|sealed| sealed.call.clone());
        if recorded.row.sealed.as_ref().is_some_and(|sealed| !sealed.chunks.is_empty()) {
            self.sealed_rows.insert(at, recorded.row.clone());
        }
        match &recorded.row.body {
            Body::Eff(EffBody { tag, handle: Some(handle), arg, class, attempt_of: None }) => {
                let ticket = self.set.issue();
                self.attempts.insert(at, at);
                self.tickets.insert(ticket, at);
                self.replay.push_back(at);
                self.issued.insert(at, Issued {
                    ticket, tag: tag.clone(), handle: *handle, arg: arg.clone(), class: *class,
                    attempts: vec![Attempt { at, outcome: None }], withdrawn: false, counted: false, sealed: sealed.clone(),
                });
                if let (Some(HandlerRef::Machine(MachineHandler::Serve)), "reply") = (self.handler_of(at), tag.op.0.as_str()) {
                    // A sealed reply went to the call whose key seals it: all
                    // the cog keeps of a reply once heard is whom it went to.
                    let to = crate::invocation::reply_of(arg).map(|(to, _)| to).or(sealed.clone());
                    if let Some(to) = to {
                        if sealed.is_some() {
                            self.issued.get_mut(&at).expect("inserted above").arg =
                                Datum::Map([("to".to_string(), Datum::Text(to.clone()))].into_iter().collect());
                        }
                        self.replied.insert(to, at);
                    }
                }
            }
            Body::Eff(EffBody { tag, handle: None, arg: Datum::Integer(withdrew), attempt_of: None, .. })
                if is_machine_interface(&tag.interface.0) && tag.op.0 == "withdraw" => {
                let first = withdrew.to_u64().ok_or_else(|| forged("a withdrawal of no effect"))?;
                if !self.issued.contains_key(&first) {
                    return Err(forged("a withdrawal of no effect"));
                }
                // An act that cannot be withdrawn stayed outstanding, as the
                // live withdrawal decided from the same declaration. A
                // withdrawn effect is never performed again, but the set
                // hears the withdrawal only where the replay makes it, so a
                // wait the program made before it hears what it heard.
                if self.withdrawal_of(first).is_some() {
                    self.issued.get_mut(&first).expect("held above").withdrawn = true;
                }
                self.withdrawals.insert(at, first);
                self.replay.push_back(at);
            }
            Body::EffResult(result) if self.withdrawals.contains_key(&result.answers) => {}
            Body::Eff(EffBody { attempt_of: Some(first), .. }) => {
                let issued = self.issued.get_mut(first).ok_or_else(|| forged("an attempt of no effect"))?;
                issued.attempts.push(Attempt { at, outcome: None });
                self.attempts.insert(at, *first);
            }
            Body::EffResult(result) => {
                let first = *self.attempts.get(&result.answers).ok_or_else(|| forged("an answer to no attempt"))?;
                self.spent = self.spent.plus(&crate::budget::recorded_units(result.recorded.as_ref(), "cost"));
                let handed = crate::budget::recorded_units(result.recorded.as_ref(), "budget");
                if self.handler_of(first) == Some(&HandlerRef::Machine(MachineHandler::Spawn)) && !handed.0.is_empty() {
                    self.handed.insert(first, handed);
                }
                let issued = self.issued.get_mut(&first).expect("an attempt names its effect");
                let attempt = issued.attempts.iter_mut().find(|attempt| attempt.at == result.answers)
                    .expect("an attempt is held under its effect");
                if attempt.outcome.is_some() {
                    return Err(forged("a second answer to one attempt"));
                }
                attempt.outcome = Some(result.outcome.clone());
                let ticket = issued.ticket;
                match (self.handler_of(first), &result.outcome) {
                    (Some(HandlerRef::Machine(MachineHandler::JournalRead)), AttemptResult::Returned(Datum::Map(read))) => {
                        let count = read.get("rows").and_then(|rows| match rows {
                            Datum::Integer(rows) => rows.to_u64(),
                            _ => None,
                        }).ok_or_else(|| forged("a journal read that names no row count"))?;
                        let Some(Datum::Text(digest)) = read.get("digest") else {
                            return Err(forged("a journal read that names no digest"));
                        };
                        self.rereading.insert(result.answers, Reread::Rows { row: at, count, digest: digest.clone() });
                    }
                    (Some(HandlerRef::Machine(MachineHandler::Load)),
                        AttemptResult::Returned(Datum::Reference(Reference::Value { identity, .. }))) => {
                        self.rereading.insert(result.answers, Reread::Seed { row: at, pin: identity.clone() });
                    }
                    (Some(HandlerRef::Edge(_)), AttemptResult::Returned(answered)) if self.by_reference_of(first) => {
                        let reread = answered_by_reference(at, answered)
                            .ok_or_else(|| forged("an answer by reference that names no reference and digest"))?;
                        self.rereading.insert(result.answers, reread);
                    }
                    // A sealed answer arrives once a resume opens its row.
                    (_, AttemptResult::Sealed { .. }) => {}
                    (_, outcome) if outcome.is_final() => {
                        self.set.arrive(ticket, at, outcome.clone());
                    }
                    _ => {}
                }
            }
            Body::Input(InputBody::Arrival { answers, id, value, read, opens_turn }) => {
                let first = *self.attempts.get(answers).ok_or_else(|| forged("an arrival for no attempt"))?;
                if self.serves(first) {
                    self.served.insert(at, Served { read: *read, opens_turn: *opens_turn });
                }
                let issued = self.issued.get_mut(&first).expect("an attempt names its effect");
                let attempt = issued.attempts.iter_mut().find(|attempt| attempt.at == *answers)
                    .expect("an attempt is held under its effect");
                if attempt.outcome.is_some() {
                    return Err(forged("a second answer to one attempt"));
                }
                let ticket = issued.ticket;
                // A sealed request arrives once a resume opens its row.
                match &sealed {
                    Some(call) => attempt.outcome = Some(AttemptResult::Sealed { call: call.clone(), kind: crate::row::FinalKind::Returned }),
                    None => {
                        attempt.outcome = Some(AttemptResult::Returned(value.clone()));
                        self.set.arrive(ticket, at, AttemptResult::Returned(value.clone()));
                    }
                }
                self.arrivals.insert(id.clone(), at);
                self.heard_at.insert(at);
                if let Some(HandlerRef::Machine(MachineHandler::Ingress { channel })) = self.handler_of(first) {
                    self.unacked.insert(at, (channel.clone(), id.clone()));
                }
            }
            Body::Admit(_) => return Err(forged("an admit row past position 0")),
            Body::Terminal(_) => {}
            Body::Input(InputBody::Granted { handle, install }) => {
                let capability = CapabilityId(self.capabilities.fetch_add(1, std::sync::atomic::Ordering::Relaxed) + 1);
                if self.table.mint(install.clone(), capability) != *handle {
                    return Err(forged("a grant that does not take the next handle"));
                }
            }
            Body::Input(InputBody::Revoked { handle }) => {
                self.table.revoke(*handle, at);
            }
            Body::Input(InputBody::Check { on, ready }) => {
                self.checks.insert(at, (on.clone(), ready.clone()));
                self.replay.push_back(at);
            }
            Body::Input(InputBody::Interrupted { spent, why, reduce }) => {
                self.interrupts.insert(at, (spent.clone(), why.clone(), *reduce));
                self.heard_at.insert(at);
                self.replay.push_back(at);
            }
            Body::Input(InputBody::Withdrawn { ids }) => {
                if !ids.iter().all(|id| self.arrivals.contains_key(id)) {
                    return Err(forged("a withdrawal of the answers under a request the cog never heard"));
                }
                ids.iter().for_each(|id| { self.hear_withdrawal(id); });
            }
            Body::Input(InputBody::WithdrawnFor { cog, ids, sealed }) => {
                if cog == &self.cog_id || ids.iter().any(|id| self.arrivals.contains_key(id)) || !sealed.iter().all(|id| ids.contains(id)) {
                    return Err(forged("a withdrawal for an ended cog that names this cog, a request it heard, or a sealed call it does not withdraw"));
                }
                self.withdrawn_for(ids, sealed);
            }
            Body::Evolve(evolved) => self.fold_evolve(at, evolved)?,
            Body::Eff(_) => return Err(forged("a row this machine does not write")),
        }
        self.track_sealing(&recorded.row.body, sealed.as_deref());
        Ok(())
    }
```

An answer by reference is folded as a journal read is: its row holds the
reference and the digest, never the answer, so the resume reads it again
before the program runs. A restore does the same for an answer by
reference that its checkpoint's set holds arrived and not yet heard: the
checkpoint holds it as its row recorded it, and the instance hears it only
once it has been read again.

<a name="chunk-open-by-reference"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#open-by-reference`</sub>

```rust {#open-by-reference}
/// What reads again the answer recorded at `row` as `answered`: the
/// reference and digest of an answer by reference, if it names both.
pub(crate) fn answered_by_reference(row: Position, answered: &Datum) -> Option<Reread> {
    let Datum::Map(answered) = answered else { return None };
    match (answered.get("reference"), answered.get("digest")) {
        (Some(reference), Some(Datum::Text(digest))) => Some(Reread::Answer { row, reference: reference.clone(), digest: digest.clone() }),
        _ => None,
    }
}

impl Cog {
    /// Read again every answer by reference the restored set holds arrived
    /// and not yet heard, before the instance hears it.
    fn reread_arrived(&mut self) {
        let arrived: Vec<(Position, Reread)> = self.set.entries().iter().filter_map(|(ticket, state)| {
            let State::Arrived { row, outcome: AttemptResult::Returned(answered) } = state else { return None };
            let first = *self.tickets.get(ticket)?;
            let attempt = self.issued[&first].attempts.iter().rev().find(|attempt| attempt.outcome.is_some())?.at;
            self.by_reference_of(first).then(|| answered_by_reference(*row, answered)).flatten()
                .map(|reread| (attempt, reread))
        }).collect();
        self.rereading.extend(arrived);
    }
}
```

## The rule

`effect-identity` §3 states one rule for an attempt with no outcome, keyed
by what the effect's operation declares. It is a function of the effect's
attempts alone, oldest first, and of the declaration: it performs nothing.
The lane form of the same rule, over a journal per effect, is
`x0k:implementation/malleable-runtime/effect-recovery`; here an effect's
attempts are the rows that name its first position in the execution's
own journal.

```x0k:transclude {ref="x0k:architecture/effect-identity#3-one-recovery-rule-and-what-each-effect-declares"}
```

<a name="chunk-recovery-doc"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#recovery-doc`</sub>

```rust {#recovery-doc}
//! The one recovery rule (`effect-identity` §3), written once for every
//! adapter. It reads one effect's attempts and its declaration and says
//! what comes next; it performs nothing and writes no row.
use x0k_runtime_contract::{Declaration, Recovery};

use crate::ids::Position;
use crate::row::AttemptResult;
```

<a name="chunk-recovery-attempt"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#recovery-attempt`</sub>

```rust {#recovery-attempt}
/// One attempt: its `eff` row, and what was recorded for it.
#[derive(Clone, Debug, PartialEq)]
pub struct Attempt {
    pub at: Position,
    pub outcome: Option<AttemptResult>,
}
```

<a name="chunk-recovery-next"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#recovery-next`</sub>

```rust {#recovery-next}
/// What recovery does with one effect.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum Next {
    /// It has its final outcome; a wait hears it from its row.
    Answered,
    /// Prepare a new attempt naming the first, then perform it.
    Perform,
    /// Put `attempt` to the handler's probe: did it happen?
    Probe { attempt: Position },
    /// Record `attempt` unknown, to be asked again, then perform once more.
    AskAgain { attempt: Position },
    /// Nothing can settle it: its path waits for an explicit resolution.
    Park { attempt: Position },
}
```

A final outcome is answered: the wait hears it from its row. An attempt
recovery recorded `not_sent`, or `unknown` to be asked again, is followed
by one more. An attempt with no outcome goes by the declaration: an
observation is asked once more, and parks if it was asked again before; a
consequential effect goes to its probe, or parks when it has none.

What a park means is the effect's own declaration too (`on_park`). By
default it waits: its path waits for an explicit resolution, so an effect
someone must decide on is never answered by the machine. An effect that
declares a park answered unknown, such as an agent turn whose session a
restart took, is answered at once with a final row, failed, unknown, naming
why (`parked: …`), and the wait hears it: it may have acted, and nothing can
say whether it did. The same holds where its probe cannot say. A cog keeps
the declarations its admission spelled, so a journal admitted before an
effect declared it resumes as it was admitted.

<a name="chunk-recovery-what-next"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#recovery-what-next`</sub>

```rust {#recovery-what-next}
/// The rule, over an effect's attempts, oldest first.
pub fn what_next(attempts: &[Attempt], declared: &Declaration) -> Next {
    let Some(last) = attempts.last() else { return Next::Perform };
    let asked_again = |attempt: &Attempt| matches!(attempt.outcome, Some(AttemptResult::Unknown { ask_again: true, .. }));
    match &last.outcome {
        Some(outcome) if outcome.is_final() => Next::Answered,
        Some(AttemptResult::NotSent(_)) => Next::Perform,
        Some(AttemptResult::Unknown { ask_again: true, .. }) => Next::Perform,
        Some(_) | None => match declared.recovery() {
            Recovery::Observation if attempts.iter().any(asked_again) => Next::Park { attempt: last.at },
            Recovery::Observation => Next::AskAgain { attempt: last.at },
            Recovery::Consequential { probe: true } => Next::Probe { attempt: last.at },
            Recovery::Consequential { probe: false } => Next::Park { attempt: last.at },
        },
    }
}
```

<a name="chunk-recovery-module"></a><sub>[`src/recovery.rs`](../../crates/x0k-runtime/src/recovery.rs) · `#recovery-module` · assembles [recovery-doc](#chunk-recovery-doc) · [recovery-attempt](#chunk-recovery-attempt) · [recovery-next](#chunk-recovery-next) · [recovery-what-next](#chunk-recovery-what-next)</sub>

```rust {#recovery-module file="src/recovery.rs"}
<<recovery-doc>>

<<recovery-attempt>>

<<recovery-next>>

<<recovery-what-next>>
```

## Settling

Settling passes over a withdrawn effect: it is never performed again.
Settling applies the rule and does what it says. A new attempt is a row of
its own naming the first, written before it is performed, and held to the
durability gate like any first attempt. In the example, the count's effect
has no outcome and declares a probe, so the machine has the counter's
handler probe it; the counter holds the effect by name and answers
`Happened`, with the count it gave.

Doing an effect again is said in the host's log, so a reader outside the
host sees it without reading the journal's rows. An effect performed again
under its existing attempt, as a wake is, logs
`runtime.effect.performed_again`; a new attempt row logs
`runtime.effect.attempted_again`. Each names the cog, the effect (the
position of its first `eff` row), the attempt's position and the
operation.

<a name="chunk-open-settle"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#open-settle`</sub>

```rust {#open-settle}
    /// Apply the recovery rule to the effect first issued at `first`.
    pub(crate) fn settle(&mut self, now: Now, id: CogSlot, first: Position, out: &mut Vec<Command>) {
        let issued = &self.issued[&first];
        if issued.withdrawn {
            return;
        }
        let declared = self.table.resolve(issued.handle)
            .and_then(|installed| installed.install.ops.get(&issued.tag.op).copied());
        let Some(declared) = declared else { return };
        let last = issued.attempts.last().filter(|attempt| attempt.outcome.is_none()).map(|attempt| attempt.at);
        let arrives = matches!(self.handler_of(first), Some(HandlerRef::Machine(handler)) if handler.arrives());
        if let (true, Some(last)) = (arrives, last) {
            tracing::info!(event_type = "runtime.effect.performed_again", cog = %self.cog_id, effect = first,
                attempt = last, op = %issued.tag.op.0, "an effect performed again under its attempt");
            return out.push(self.perform(id, first, last, false));
        }
        match what_next(&issued.attempts, &declared) {
            Next::Answered => {}
            Next::Perform => self.attempt(now, id, first, out),
            Next::AskAgain { attempt } => {
                let unknown = AttemptResult::Unknown { detail: "interrupted; asked again".into(), ask_again: true };
                self.record(now, id, attempt, unknown, None, None, false, out);
                self.attempt(now, id, first, out);
            }
            Next::Probe { attempt } => out.push(self.perform(id, first, attempt, true)),
            Next::Park { attempt } if declared.on_park() == OnPark::Unknown => {
                let why = match declared.recovery() {
                    Recovery::Observation => "parked: an observation interrupted twice",
                    Recovery::Consequential { .. } => "parked: nothing can probe how it ended",
                };
                self.answer_parked(now, id, first, attempt, why, false, out);
            }
            Next::Park { .. } => self.set.park(issued.ticket),
        }
    }
```

<a name="chunk-open-attempt"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#open-attempt`</sub>

```rust {#open-attempt}
    /// A new attempt of the effect first issued at `first`: its own `eff`
    /// row, naming the first, then performed.
    fn attempt(&mut self, now: Now, id: CogSlot, first: Position, out: &mut Vec<Command>) {
        let issued = &self.issued[&first];
        let body = EffBody {
            tag: issued.tag.clone(), handle: Some(issued.handle), arg: issued.arg.clone(), class: issued.class,
            attempt_of: Some(first),
        };
        let at = self.append(now, Body::Eff(body), out);
        self.attempts.insert(at, first);
        let issued = self.issued.get_mut(&first).expect("held above");
        issued.attempts.push(Attempt { at, outcome: None });
        tracing::info!(event_type = "runtime.effect.attempted_again", cog = %self.cog_id, effect = first,
            attempt = at, op = %issued.tag.op.0, "an effect asked again under a new attempt");
        self.perform_when_durable(now, id, first, at, out);
    }
```

A probe's finding becomes rows. `Happened` writes the answer the world
holds, marked as the probe's, and it arrives in the set like any answer;
`NotHappened` writes `not_sent` and performs once more; a second
`AskAgain`, or `Unknowable`, parks the effect.

<a name="chunk-open-probed"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#open-probed`</sub>

```rust {#open-probed}
    /// What a probe found: a recorded answer, one more attempt, or a park.
    pub(crate) fn probed(&mut self, now: Now, id: CogSlot, attempt: Position, probed: Probed, out: &mut Vec<Command>) {
        let Some(&first) = self.attempts.get(&attempt) else { return };
        let asked_again = self.issued[&first].attempts.iter()
            .any(|held| matches!(held.outcome, Some(AttemptResult::Unknown { ask_again: true, .. })));
        match probed {
            Probed::Happened(answer) => {
                let recorded = answer.recorded.map(Datum::Map);
                self.record(now, id, attempt, AttemptResult::Returned(answer.value), None, recorded, true, out);
            }
            Probed::Continued { result: answer, continuation } => {
                let recorded = Datum::Map([("continuation".to_string(), continuation)].into_iter().collect());
                self.record(now, id, attempt, AttemptResult::Returned(answer.value), None, Some(recorded), true, out);
            }
            Probed::NotHappened(detail) => {
                self.record(now, id, attempt, AttemptResult::NotSent(detail), None, None, true, out);
                self.attempt(now, id, first, out);
            }
            Probed::AskAgain(detail) if !asked_again => {
                self.record(now, id, attempt, AttemptResult::Unknown { detail, ask_again: true }, None, None, true, out);
                self.attempt(now, id, first, out);
            }
            Probed::AskAgain(_) | Probed::Unknowable if self.parks_unknown(&first) => {
                self.answer_parked(now, id, first, attempt, "parked: its probe could not say how it ended", true, out);
            }
            Probed::AskAgain(_) | Probed::Unknowable => {
                let ticket = self.issued[&first].ticket;
                self.set.park(ticket);
            }
        }
    }

    /// Whether the effect first issued at `first` declares a park answered
    /// unknown.
    fn parks_unknown(&self, first: &Position) -> bool {
        let issued = &self.issued[first];
        self.table.resolve(issued.handle).and_then(|installed| installed.install.ops.get(&issued.tag.op))
            .is_some_and(|declared| declared.on_park() == OnPark::Unknown)
    }

    /// Answer `attempt` of the effect first issued at `first` as failed,
    /// unknown, where its declaration says a park is answered so: a final
    /// row its wait hears, and a log line naming why.
    #[allow(clippy::too_many_arguments)]
    fn answer_parked(&mut self, now: Now, id: CogSlot, first: Position, attempt: Position, why: &str, by_probe: bool,
        out: &mut Vec<Command>) {
        tracing::info!(event_type = "runtime.effect.parked_unknown", cog = %self.cog_id, effect = first, attempt,
            op = %self.issued[&first].tag.op.0, why, "a park its effect declares answered unknown is answered failed, unknown");
        self.record(now, id, attempt, AttemptResult::Failed(EdgeFailure::Unknown(why.to_string())), None, None, by_probe, out);
    }
}
```

A wake asked before a crash and not yet answered is performed again once
the cog opens over the journal the crash left: the log says so once, as
performed again, and never as a new attempt, and the cog ends at its wake.

<a name="chunk-open-log-tests"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#open-log-tests`</sub>

```rust {#open-log-tests}
#[cfg(test)]
mod logged {
    use std::sync::{Arc, Mutex, PoisonError};

    use x0k_runtime_contract::Datum;

    // Under wasm32 the suite's tests run through wasm-bindgen-test.
    #[cfg(target_arch = "wasm32")]
    use wasm_bindgen_test::wasm_bindgen_test as test;

    use crate::budget::Budget;
    use crate::install::MachineHandler;
    use crate::machine::{CogSpec, Status};
    use crate::row::{Body, Ended};
    use crate::sim::{counter_and_clock, Crash, Script, ScriptFn, ScriptStep, Sim, World};

    /// Wake at five, and end with the time the wake came.
    fn wakes(heard: &[Datum]) -> ScriptStep {
        match heard {
            [] => ScriptStep::Call { interface: "Wake", op: "at", arg: Datum::Integer(5u64.into()) },
            _ => ScriptStep::Finish(heard[0].clone()),
        }
    }

    fn sim(world: World) -> Sim<Script> {
        Sim::new(Script, [("wakes".to_string(), wakes as ScriptFn)].into_iter().collect(), world)
    }

    /// What `run` logs at info and above, as text.
    ///
    /// The suite's other tests run on other threads of the same process,
    /// with no subscriber. While one dispatcher alone is registered,
    /// tracing caches a callsite's interest from the default of whichever
    /// thread hits it first, so a callsite a sibling test hits first while
    /// `run` logs is cached as never and `run`'s event through it is lost.
    /// A second dispatcher, held while `run` logs, has every callsite's
    /// interest asked of every registered dispatcher instead, this one's
    /// included.
    fn logged(run: impl FnOnce()) -> String {
        let lines = Arc::new(Mutex::new(Vec::new()));
        let sink = Arc::clone(&lines);
        let _asked_too = tracing::Dispatch::new(tracing::subscriber::NoSubscriber::default());
        let subscriber = tracing_subscriber::fmt().with_ansi(false).without_time().with_max_level(tracing::Level::INFO)
            .with_writer(move || Captured(Arc::clone(&sink))).finish();
        tracing::subscriber::with_default(subscriber, run);
        let text = String::from_utf8_lossy(&lines.lock().unwrap_or_else(PoisonError::into_inner)).into_owned();
        text
    }

    /// A log writer into a shared buffer.
    struct Captured(Arc<Mutex<Vec<u8>>>);

    impl std::io::Write for Captured {
        fn write(&mut self, bytes: &[u8]) -> std::io::Result<usize> {
            self.0.lock().unwrap_or_else(PoisonError::into_inner).extend_from_slice(bytes);
            Ok(bytes.len())
        }

        fn flush(&mut self) -> std::io::Result<()> {
            Ok(())
        }
    }

    #[test]
    fn a_wake_asked_before_a_crash_is_logged_once_as_performed_again_and_never_as_a_new_attempt() {
        let spec = CogSpec {
            adapter: "script", program: "wakes".into(), interpreter: Datum::Null, input: Datum::Null,
            installs: vec![MachineHandler::Wake.install("Wake")], budget: Budget::default(), nonce: "wakes-1".into(),
            contained: false, rests_on_input: false,
        };
        let mut first = sim(counter_and_clock());
        let cog = first.admit(spec);
        let cog_id = first.machine.cog_id(cog).expect("admitted").clone();
        let asked = |sim: &Sim<Script>| sim.world.store.read(&cog_id).iter()
            .any(|recorded| matches!(&recorded.row.body, Body::Eff(eff) if eff.tag.op.0 == "at"));
        while !asked(&first) && first.step() {}
        assert!(asked(&first), "the wake's attempt row was written before the crash");
        let mut again = sim(first.crash(Crash::Process));
        let mut status = None;
        let log = logged(|| {
            let cog = again.open(cog_id.clone(), Budget::default());
            again.run(None);
            status = again.machine.status(cog).cloned();
        });
        assert_eq!(status, Some(Status::Ended(Ended::Value(Datum::Integer(5u64.into())))), "the cog ends at its wake");
        assert_eq!(log.matches("runtime.effect.performed_again").count(), 1, "performed again once: {log}");
        assert_eq!(log.matches("runtime.effect.attempted_again").count(), 0, "no new attempt: {log}");
    }
}
```

<a name="chunk-open-module"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#open-module` · assembles [open-imports](#chunk-open-imports) · [open-open](#chunk-open-open) · [open-opened](#chunk-open-opened) · [open-restored](#chunk-open-restored) · [open-caught-up](#chunk-open-caught-up) · [open-past-finished](#chunk-open-past-finished) · [open-verify](#chunk-open-verify) · [open-fold](#chunk-open-fold) · [open-settle](#chunk-open-settle) · [open-attempt](#chunk-open-attempt) · [open-probed](#chunk-open-probed) · [open-by-reference](#chunk-open-by-reference) · [open-log-tests](#chunk-open-log-tests)</sub>

```rust {#open-module file="src/open.rs"}
<<open-imports>>

<<open-open>>

<<open-opened>>

<<open-restored>>

<<open-caught-up>>

<<open-past-finished>>

<<open-verify>>

<<open-fold>>

<<open-settle>>

<<open-attempt>>

<<open-probed>>

<<open-by-reference>>

<<open-log-tests>>
```

## Running again

Recovery leaves the program to the instance. The instance starts from its
entry, or again where it rested when that spares reading again what was
recorded before ("Opening"), and makes its effects, withdrawals and checks again; while the
replay queue holds recorded ones, each is matched against the next of them
and nothing is written or performed (`x0k:implementation/platform/runtime`,
"Issuing an effect"), except a refusal the crash cut off. A replayed check
is handed what its row found. A recorded interrupt is met at the spend it
was taken at: the machine bounds the runs so the program pauses there,
then sets it going interrupted, as it went the first time
("Interrupting a run"). Its waits hear by the visibility rule from
the folded answers, the same answers in the same order. When the queue is
empty the program is past its record: the effects the journal left
unanswered are settled, and every issue is live.

The suite (`x0k:implementation/platform/runtime-conformance`) crashes the
example at every boundary between two commands, both ways, and resumes
each on a fresh machine: every run ends with the same value, and the
counter performs each count exactly once. Among those runs are both of the
probe's branches, an observation asked again, and, in a run crashed twice,
an observation parked.

What is hard here is what replay assumes: that the program is deterministic
over what it heard. The machine checks it at every issue it matches, and
refuses the cog the moment the program performs something its journal does
not hold. It cannot check what the program computes between effects. A
jet that answered differently from its law would go unseen until the
program's next effect differed, which is why the `admit` row pins the
interpreter's configuration with the program.

## Checkpoints

Replaying from the first row costs a resume the whole history. A
checkpoint bounds it to the rows written since: it holds a waiting cog's
state at one position, folded, and its instance's bytes, stopped at the
same wait. It is a cache kept beside the journal, never part of it, so
losing one costs a replay and nothing else.

<a name="chunk-checkpoint-imports"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#checkpoint-imports`</sub>

```rust {#checkpoint-imports}
//! Checkpoints: a waiting cog's state and its instance's bytes at one
//! position, kept beside the journal so a resume folds only the rows
//! written since (`corpora/x0k/implementation/platform/runtime-recovery.md`).
use std::collections::{BTreeMap, BTreeSet};

use x0k_runtime_contract::Datum;

use crate::budget::Units;
use crate::ids::{ClosurePin, Handle, Position, Ticket};
use crate::install::Install;
use crate::machine::{Cog, Issued, Served};
use crate::recovery::Attempt;
use crate::row::{AttemptResult, Body, EffBody, Row};
use crate::row_datum::{
    as_int, as_text, read_bool, read_field, read_install, read_map, read_outcome, read_text, read_u64, spell_install,
    spell_outcome, Fields, NotARow,
};
use crate::set::{Outstanding, State};
```

<a name="chunk-checkpoint-struct"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#checkpoint-struct`</sub>

```rust {#checkpoint-struct}
/// A cog at `at`: every row before it folded into `fold`, and its instance,
/// stopped at a wait, as `instance`. `head` is the digest of the row at
/// `at - 1`; a checkpoint is used only while that row stands unchanged.
#[derive(Clone, Debug, PartialEq)]
pub struct Checkpoint {
    pub at: Position,
    pub head: String,
    pub instance: Vec<u8>,
    pub fold: Datum,
}
```

A checkpoint names the row before its position by digest. A crash loses a
suffix of the rows, never a row in the middle, so while that row stands
unchanged every row before it does too.

<a name="chunk-checkpoint-digest"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#checkpoint-digest`</sub>

```rust {#checkpoint-digest}
/// A row's digest: the BLAKE3 of its canonical bytes.
pub fn row_digest(row: &Row) -> String {
    format!("b3:{}", blake3::hash(&row.to_datum().to_cbor()).to_hex())
}
```

The state is what a fold of the rows before the position would rebuild:
what the cog runs and holds installed, its outstanding set, every effect
it issued with each attempt and what came of it, its withdrawals, what it
has spent, and what it waits on. It is taken only once the program has
caught up, so nothing is left to replay before it. What the cog has
replied is held by position: each caller and the row holding its reply, its
`reply` effect or the evolve row of a call that faulted, never the reply's
value. A restore adds the replies the checkpoint holds issued, as a fold
reads them from the rows, so a reply issued before the checkpoint and
performed after it is the cog's, and an input given again is told it.

What the cog has heard is held only in part. It hears arrivals and
interrupts, and a restore reads the arrivals' positions back from the
arrivals the checkpoint holds, since an id heard once is never written
again. An interrupt is no effect and answers none, so no other field
records where one was taken, and the rows before the checkpoint are not
read. Those positions are the one part of what the cog heard that a
checkpoint has to carry. The list is as long as the number of interrupts
the cog has taken. A checkpoint written before it was kept holds none.
The checks and interrupts a replay makes again are not held at all: a
cog lets go of each one once its replay has made it, and a restored
instance stands past every one the checkpoint covers.

<a name="chunk-checkpoint-fold-of"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#checkpoint-fold-of`</sub>

```rust {#checkpoint-fold-of}
/// The cog's state, waiting on `on`, as a checkpoint holds it: what it
/// runs, what it holds installed, its outstanding set, every effect it has
/// issued with each attempt, its withdrawals, what it has spent, where it
/// was interrupted, and the requests whose answers were withdrawn.
pub(crate) fn fold_of(cog: &Cog, on: &[Ticket]) -> Datum {
    let mut fold = crate::sealed::spelled_with_sealed_for(cog, crate::answers_withdrawn::spelled_with_withdrawals(cog, fold_spelled(cog, on)));
    if let (true, Datum::Map(fields)) = (cog.rests_on_input, &mut fold) {
        fields.insert("rests_on_input".into(), Datum::Bool(true));
    }
    fold
}

fn fold_spelled(cog: &Cog, on: &[Ticket]) -> Datum {
    // An answer by reference that arrived unheard is held as its row
    // records it, never as itself.
    let held = |ticket: &Ticket, outcome: &AttemptResult| cog.tickets.get(ticket)
        .filter(|first| cog.by_reference_of(**first))
        .and_then(|first| cog.issued[first].attempts.iter().rev().find_map(|attempt| attempt.outcome.clone()))
        .unwrap_or_else(|| outcome.clone());
    let set = cog.set.entries().iter().map(|(ticket, state)| {
        let (stands, row, outcome) = match state {
            State::Open => ("open", Datum::Null, Datum::Null),
            State::Parked => ("parked", Datum::Null, Datum::Null),
            State::Arrived { row, outcome } => ("arrived", as_int(*row), spell_outcome(&held(ticket, outcome))),
        };
        Datum::map([("ticket", as_int(ticket.0.into())), ("stands", as_text(stands)), ("row", row), ("outcome", outcome)])
    });
    let issued = cog.issued.iter().map(|(first, issued)| crate::sealed::spelled_issued(issued, Datum::map([
        ("first", as_int(*first)),
        ("ticket", as_int(issued.ticket.0.into())),
        ("eff", Row { mclock: 0, body: Body::Eff(EffBody {
            tag: issued.tag.clone(), handle: Some(issued.handle), arg: crate::sealed::held_arg(cog, *first, issued), class: issued.class,
            attempt_of: None,
        }), sealed: None }.to_datum()),
        ("attempts", Datum::List(issued.attempts.iter().map(|attempt| Datum::map([
            ("at", as_int(attempt.at)),
            ("outcome", Datum::List(attempt.outcome.iter().map(spell_outcome).collect())),
        ])).collect())),
        ("withdrawn", Datum::Bool(issued.withdrawn)),
        ("counted", Datum::Bool(issued.counted)),
    ])));
    let arrived: BTreeSet<Position> = cog.arrivals.values().copied().collect();
    Datum::map([
        ("adapter", as_text(cog.adapter)),
        ("program", as_text(&cog.program)),
        ("closure", as_text(&cog.closure.0)),
        ("input", cog.input.clone()),
        ("installs", Datum::List(cog.table.view().map(|(_, install)| spell_install(install)).collect())),
        ("revoked", Datum::List(cog.table.revocations()
            .map(|(handle, at)| Datum::List(vec![as_int(handle.0.into()), as_int(at)])).collect())),
        ("set", Datum::List(set.collect())),
        ("next", as_int(cog.set.next_ticket().0.into())),
        ("issued", Datum::List(issued.collect())),
        ("withdrawals", Datum::List(cog.withdrawals.iter()
            .map(|(at, first)| Datum::List(vec![as_int(*at), as_int(*first)])).collect())),
        ("arrivals", Datum::List(cog.arrivals.iter()
            .map(|(id, at)| Datum::List(vec![as_text(id), as_int(*at)])).collect())),
        ("served", Datum::List(cog.served.iter()
            .map(|(at, served)| Datum::List(vec![as_int(*at), Datum::Bool(served.read), Datum::Bool(served.opens_turn)]))
            .collect())),
        ("replied", Datum::List(cog.replied.iter()
            .map(|(to, at)| Datum::List(vec![as_text(to), as_int(*at)])).collect())),
        ("unacked", Datum::List(cog.unacked.iter()
            .map(|(at, (channel, id))| Datum::List(vec![as_int(*at), as_text(channel), as_text(id)])).collect())),
        ("spent", Datum::Map(cog.spent.0.iter().map(|(unit, n)| (unit.clone(), as_int(*n))).collect())),
        ("handed", Datum::List(cog.handed.iter()
            .map(|(first, handed)| Datum::List(vec![as_int(*first), crate::budget::spelled(handed)])).collect())),
        ("interrupted", Datum::List(cog.heard_at.iter()
            .filter(|at| !arrived.contains(at)).map(|at| as_int(*at)).collect())),
        ("waiting", Datum::List(on.iter().map(|ticket| as_int(ticket.0.into())).collect())),
    ])
}

```

<a name="chunk-checkpoint-folded"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#checkpoint-folded`</sub>

```rust {#checkpoint-folded}
/// A checkpoint's state, read back.
pub(crate) struct Folded {
    pub(crate) adapter: String,
    pub(crate) program: String,
    pub(crate) closure: ClosurePin,
    pub(crate) input: Datum,
    pub(crate) installs: Vec<Install>,
    pub(crate) revoked: Vec<(Handle, Position)>,
    pub(crate) arrivals: BTreeMap<String, Position>,
    /// Each arrival on a receive, whether it was a read and whether it
    /// opened a turn of its own; a checkpoint written before arrivals
    /// recorded reads holds none, and one written before they recorded
    /// turns says none opened one.
    pub(crate) served: BTreeMap<Position, Served>,
    /// Each request replied to and the row holding its reply; a checkpoint
    /// written before replies were held by position holds none.
    pub(crate) replied: BTreeMap<String, Position>,
    pub(crate) unacked: BTreeMap<Position, (String, String)>,
    pub(crate) set: Outstanding,
    pub(crate) issued: BTreeMap<Position, Issued>,
    pub(crate) withdrawals: BTreeMap<Position, Position>,
    pub(crate) spent: Units,
    /// What each child was handed; a checkpoint written before children's
    /// budgets were carved holds none.
    pub(crate) handed: BTreeMap<Position, Units>,
    /// Where each interrupt the cog heard was taken.
    pub(crate) interrupted: Vec<Position>,
    pub(crate) waiting: Vec<Ticket>,
    /// The requests whose answers were withdrawn; a checkpoint of a cog
    /// that withdrew none holds none.
    pub(crate) withdrawn_answers: BTreeSet<String>,
    /// Whether the cog's admission declared its program rests on its
    /// input; a checkpoint of one that did not holds nothing of it.
    pub(crate) rests_on_input: bool,
    /// The sealed calls of an ended cog of its family whose answers it
    /// withdrew; a checkpoint of a cog that withdrew none holds none.
    pub(crate) sealed_for: BTreeSet<String>,
}
```

<a name="chunk-checkpoint-read"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#checkpoint-read`</sub>

```rust {#checkpoint-read}
impl Folded {
    /// The state `fold` holds, or the field that is not one.
    pub(crate) fn read(fold: &Datum) -> Result<Folded, NotARow> {
        let fields = read_map(fold, "a checkpoint's fold")?;
        let mut set = BTreeMap::new();
        for entry in read_list(fields, "set")? {
            let entry = read_map(entry, "a set entry")?;
            let state = match read_text(entry, "stands")?.as_str() {
                "open" => State::Open,
                "parked" => State::Parked,
                "arrived" => State::Arrived { row: read_u64(entry, "row")?, outcome: read_outcome(read_field(entry, "outcome")?)? },
                other => return Err(NotARow(format!("an effect that stands {other:?}"))),
            };
            set.insert(read_ticket(entry, "ticket")?, state);
        }
        let mut issued = BTreeMap::new();
        for entry in read_list(fields, "issued")? {
            let entry = read_map(entry, "an issued effect")?;
            let Body::Eff(eff) = Row::from_datum(read_field(entry, "eff")?)?.body else {
                return Err(NotARow("an issued effect that is not an eff row".into()));
            };
            let attempts = read_list(entry, "attempts")?.iter().map(|attempt| {
                let attempt = read_map(attempt, "an attempt")?;
                let outcome = match read_field(attempt, "outcome")? {
                    Datum::List(held) if held.len() <= 1 => held.first().map(read_outcome).transpose()?,
                    _ => return Err(NotARow("an attempt's outcome is not a list of none or one".into())),
                };
                Ok(Attempt { at: read_u64(attempt, "at")?, outcome })
            }).collect::<Result<Vec<_>, NotARow>>()?;
            issued.insert(read_u64(entry, "first")?, Issued {
                ticket: read_ticket(entry, "ticket")?, tag: eff.tag,
                handle: eff.handle.ok_or_else(|| NotARow("an issued effect with no handle".into()))?, arg: eff.arg, class: eff.class, attempts,
                withdrawn: read_bool(entry, "withdrawn")?, counted: read_bool(entry, "counted")?,
                sealed: crate::sealed::read_issued_sealed(entry)?,
            });
        }
        let revoked = read_list(fields, "revoked")?.iter().map(|pair| {
            let (handle, at) = read_pair(pair, "a revocation")?;
            u32::try_from(handle).map(|handle| (Handle(handle), at)).map_err(|_| NotARow("a handle past 32 bits".into()))
        }).collect::<Result<Vec<_>, NotARow>>()?;
        let withdrawals = read_list(fields, "withdrawals")?.iter().map(|pair| read_pair(pair, "a withdrawal"))
            .collect::<Result<BTreeMap<_, _>, NotARow>>()?;
        let mut arrivals = BTreeMap::new();
        for arrival in crate::answers_withdrawn::arrivals_spelled(fields)? {
            let [Datum::Text(id), Datum::Integer(at)] = read_items(arrival, "an arrival")? else {
                return Err(NotARow("an arrival that is not [id, position]".into()));
            };
            arrivals.insert(id.clone(), at.to_u64().ok_or_else(|| NotARow("an arrival past 64 bits".into()))?);
        }
        let mut served = BTreeMap::new();
        for arrival in fields.get("served").map_or(Ok(&[][..]), |_| read_list(fields, "served"))? {
            let (at, read, opens_turn) = match read_items(arrival, "a served arrival")? {
                [Datum::Integer(at), Datum::Bool(read)] => (at, *read, false),
                [Datum::Integer(at), Datum::Bool(read), Datum::Bool(opens_turn)] => (at, *read, *opens_turn),
                _ => return Err(NotARow("a served arrival that is not [position, read, opens_turn]".into())),
            };
            served.insert(at.to_u64().ok_or_else(|| NotARow("an arrival past 64 bits".into()))?, Served { read, opens_turn });
        }
        let mut replied = BTreeMap::new();
        for reply in fields.get("replied").map_or(Ok(&[][..]), |_| read_list(fields, "replied"))? {
            let [Datum::Text(to), Datum::Integer(at)] = read_items(reply, "a reply")? else {
                return Err(NotARow("a reply that is not [caller, position]".into()));
            };
            replied.insert(to.clone(), at.to_u64().ok_or_else(|| NotARow("a reply past 64 bits".into()))?);
        }
        let mut unacked = BTreeMap::new();
        for arrival in read_list(fields, "unacked")? {
            let [Datum::Integer(at), Datum::Text(channel), Datum::Text(id)] = read_items(arrival, "an unacknowledged arrival")? else {
                return Err(NotARow("an unacknowledged arrival that is not [position, channel, id]".into()));
            };
            let at = at.to_u64().ok_or_else(|| NotARow("an arrival past 64 bits".into()))?;
            unacked.insert(at, (channel.clone(), id.clone()));
        }
        let spent = read_map(read_field(fields, "spent")?, "spent units")?;
        let spent = spent.keys().map(|unit| Ok((unit.clone(), read_u64(spent, unit)?)))
            .collect::<Result<BTreeMap<_, _>, NotARow>>()?;
        let next = read_ticket(fields, "next")?;
        let mut handed = BTreeMap::new();
        for entry in fields.get("handed").map_or(Ok(&[][..]), |_| read_list(fields, "handed"))? {
            let [Datum::Integer(first), units] = read_items(entry, "a handed budget")? else {
                return Err(NotARow("a handed budget that is not [position, units]".into()));
            };
            handed.insert(first.to_u64().ok_or_else(|| NotARow("a spawn past 64 bits".into()))?, crate::budget::units_of(units));
        }
        let interrupted = fields.get("interrupted").map_or(Ok(&[][..]), |_| read_list(fields, "interrupted"))?
            .iter().map(|at| match at {
                Datum::Integer(at) => at.to_u64().ok_or_else(|| NotARow("an interrupt past 64 bits".into())),
                _ => Err(NotARow("an interrupt's position that is not an integer".into())),
            }).collect::<Result<_, _>>()?;
        Ok(Folded {
            adapter: read_text(fields, "adapter")?,
            program: read_text(fields, "program")?,
            closure: ClosurePin(read_text(fields, "closure")?),
            input: read_field(fields, "input")?.clone(),
            installs: read_list(fields, "installs")?.iter().map(read_install).collect::<Result<_, _>>()?,
            set: Outstanding::rebuilt(set, next),
            issued,
            withdrawals,
            revoked,
            arrivals,
            served,
            replied,
            unacked,
            spent: Units(spent),
            handed,
            interrupted,
            waiting: read_list(fields, "waiting")?.iter().map(|ticket| match ticket {
                Datum::Integer(n) => n.to_u64().and_then(|n| u32::try_from(n).ok()).map(Ticket)
                    .ok_or_else(|| NotARow("a ticket past 32 bits".into())),
                _ => Err(NotARow("a ticket that is not an integer".into())),
            }).collect::<Result<_, _>>()?,
            withdrawn_answers: crate::answers_withdrawn::read_withdrawals(fields)?,
            rests_on_input: fields.get("rests_on_input") == Some(&Datum::Bool(true)),
            sealed_for: crate::sealed::read_sealed_for(fields)?,
        })
    }
}

fn read_list<'a>(fields: &'a Fields, name: &str) -> Result<&'a [Datum], NotARow> {
    match read_field(fields, name)? {
        Datum::List(held) => Ok(held),
        _ => Err(NotARow(format!("{name:?} is not a list"))),
    }
}

fn read_ticket(fields: &Fields, name: &str) -> Result<Ticket, NotARow> {
    u32::try_from(read_u64(fields, name)?).map(Ticket).map_err(|_| NotARow(format!("{name:?} is past 32 bits")))
}

fn read_pair(pair: &Datum, what: &str) -> Result<(u64, u64), NotARow> {
    match pair {
        Datum::List(pair) => match pair.as_slice() {
            [Datum::Integer(first), Datum::Integer(second)] => first.to_u64().zip(second.to_u64())
                .ok_or_else(|| NotARow(format!("{what} past 64 bits"))),
            _ => Err(NotARow(format!("{what} that is not two integers"))),
        },
        _ => Err(NotARow(format!("{what} that is not a pair"))),
    }
}

fn read_items<'a>(datum: &'a Datum, what: &str) -> Result<&'a [Datum], NotARow> {
    match datum {
        Datum::List(items) => Ok(items),
        _ => Err(NotARow(format!("{what} that is not a list"))),
    }
}
```

<a name="chunk-checkpoint-module"></a><sub>[`src/checkpoint.rs`](../../crates/x0k-runtime/src/checkpoint.rs) · `#checkpoint-module` · assembles [checkpoint-imports](#chunk-checkpoint-imports) · [checkpoint-struct](#chunk-checkpoint-struct) · [checkpoint-digest](#chunk-checkpoint-digest) · [checkpoint-fold-of](#chunk-checkpoint-fold-of) · [checkpoint-folded](#chunk-checkpoint-folded) · [checkpoint-read](#chunk-checkpoint-read)</sub>

```rust {#checkpoint-module file="src/checkpoint.rs"}
<<checkpoint-imports>>

<<checkpoint-struct>>

<<checkpoint-digest>>

<<checkpoint-fold-of>>

<<checkpoint-folded>>

<<checkpoint-read>>
```

A resume is handed the newest kept checkpoint and the rows from the one it
names on. If that row stands, the checkpoint's state replaces the fold of
everything before it, only the rows after it are folded, and the instance
is made from its bytes, standing at its wait, which the folded rows may
answer at once. If the row does not stand, or the adapter writes no
instances, the checkpoint is dropped and the cog is read again from its
first row.

<a name="chunk-open-restored"></a><sub>[`src/open.rs`](../../crates/x0k-runtime/src/open.rs) · `#open-restored`</sub>

```rust {#open-restored}
    /// Resume from `checkpoint`, if it holds: the row before its position
    /// stands unchanged, the adapter writes instances as bytes, and its
    /// state reads back on this adapter. Then fold only the rows after it,
    /// and make the instance from its bytes, standing at its wait. `false`
    /// drops it: the cog is read again from its first row.
    fn restored(&mut self, now: Now, id: CogSlot, rows: &[Recorded<Row>], checkpoint: Checkpoint, out: &mut Vec<Command>)
        -> bool {
        let cog = &self.cogs[&id];
        // A checkpoint taken before an evolve holds an instance of the program the cog left.
        if rows.iter().skip(1).any(|recorded| matches!(recorded.row.body, Body::Evolve(_))) {
            return false;
        }
        let follows = rows.iter().enumerate().all(|(n, recorded)| recorded.position + 1 == checkpoint.at + n as u64);
        let stands = rows.first().is_some_and(|first| row_digest(&first.row) == checkpoint.head);
        let folded = match Folded::read(&checkpoint.fold) {
            Ok(folded) if follows && stands && cog.snapshots && folded.adapter == cog.adapter => folded,
            _ => return false,
        };
        let mut table = Table::default();
        self.install(&mut table, folded.installs);
        for (handle, at) in folded.revoked {
            table.revoke(handle, at);
        }
        let cog = self.cogs.get_mut(&id).expect("held above");
        cog.table = table;
        cog.program = folded.program;
        cog.closure = folded.closure;
        cog.input = folded.input;
        cog.rests_on_input = folded.rests_on_input;
        cog.set = folded.set;
        cog.attempts = folded.issued.iter()
            .flat_map(|(first, issued)| issued.attempts.iter().map(move |attempt| (attempt.at, *first)))
            .collect();
        cog.tickets = folded.issued.iter().map(|(first, issued)| (issued.ticket, *first)).collect();
        cog.issued = folded.issued;
        cog.withdrawals = folded.withdrawals;
        cog.spent = folded.spent;
        cog.handed = folded.handed;
        cog.arrivals = folded.arrivals;
        cog.served = folded.served;
        // What it heard: each arrival's row, and where each interrupt was taken.
        cog.heard_at = cog.arrivals.values().copied().chain(folded.interrupted).collect();
        // A reply is the cog's from its row on, as the fold reads it: one
        // the checkpoint holds issued but not yet performed is replied too.
        let issued_replies: Vec<(String, Position)> = cog.issued.iter()
            // A refused reply answered no one.
            .filter(|(first, issued)| issued.tag.op.0 == "reply" && cog.serves(**first)
                && !issued.attempts.iter().any(|attempt| attempt.outcome.as_ref().is_some_and(crate::sealed::answered_refused)))
            .filter_map(|(first, issued)| match crate::invocation::arg_field(&issued.arg, "to") {
                Some(Datum::Text(to)) => Some((to.clone(), *first)),
                _ => None,
            })
            .collect();
        cog.replied = folded.replied;
        cog.replied.extend(issued_replies);
        cog.withdrawn_answers = folded.withdrawn_answers;
        cog.sealed_for = folded.sealed_for;
        cog.replied.retain(|to, _| !cog.withdrawn_answers.contains(to));
        cog.unacked = folded.unacked;
        cog.checkpointed = checkpoint.at;
        cog.reread_arrived();
        if let Err(refused) = rows.iter().skip(1).try_for_each(|recorded| cog.fold(recorded)) {
            cog.halt(id, Status::Refused(refused), out);
            return true;
        }
        cog.head = checkpoint.at + rows.len() as u64 - 1;
        let opening = Opening::Restore { snapshot: checkpoint.instance, waiting: folded.waiting };
        cog.caught_up_to(now, id, rows, opening, out);
        true
    }
}
```

The suite ports the old host's cost law: a history of eight counts and one
of twenty-four, crashed the same distance from their ends, fold the same
rows on resume, under a quarter of the longer one's; with no checkpoint every
row is folded. A checkpoint whose head does not stand is dropped, and the
replay that follows writes what a resume with no checkpoint writes. A
resume from a checkpoint and one by replay, from the same crash, write the
same rows and perform the same effects. And the sweep holds through
checkpoints: crashed at every boundary both ways, checkpointing every two
rows, every run ends the same and performs no count twice, some of them
restored after a process crash and some after a machine crash, which can
lose rows a kept checkpoint covered.
