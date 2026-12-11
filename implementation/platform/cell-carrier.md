# The carrier: an old cell's program, unchanged, as a cog

```turtle folio:document
implementation:platform\/cell-carrier a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "The carrier is one Gallowglass program that runs a cell's existing fold seed as a serving cog: it takes each call from the machine's serve interface, applies the seed to it, performs each request the fold stops at as one declared effect, and replies with the value it ends at. The seed is not changed and the cell's source is not compiled." ;
    x0k:concerns "cells", "cogs", "plan", "migration" ;
    x0k:cites implementation:platform\/cell-cog-host,
        implementation:platform\/repl-session,
        implementation:platform\/runtime-plan,
        implementation:malleable-runtime\/cell-dispatch ;
    x0k:implements architecture:machine-of-cogs ;
    x0k:motivatedBy intent:d65aef79-4638-1a4e-57f2-643f7b677115 ;
    folio:tangleCrate "crates/x0k-cell-cog" ;
    folio:tangleRoot "src/carrier.rs" .
```

A cell written for the old dispatch is a pure function from a call to a
stop. The stop is `Done value`, or `Request tag argument continuation`:
the fold asks its host for something by a text tag and names what to do
with the answer (`x0k:implementation/malleable-runtime/cell-dispatch`).
The old host is a loop that answers those requests. The carrier is that
loop written as a program on the machine, so such a cell is a cog like any
other and its seed does not change.

## What holds

- **The seed is the cell's own.** The carrier is applied to the value a
  cell's shipped seed loads to. No cell source is read and the seed is
  not recompiled, so a cell whose source imports other modules is carried
  as easily as one that does not. Only the carrier itself is compiled.
- **A call is the envelope the fold already takes.** The machine's serve
  interface hands a serving cog `{arg, from}`, and the cell host asks with
  `arg` as `{entry, body}`, which is the envelope an old fold is applied
  to.
- **Every request but a fact's is one effect.** The carrier holds `Fold`,
  with two operations, `request` and `query`. A fold's `Request tag
  argument` is performed as `request {tag, arg}`, and its answer is handed
  to the fold's continuation. What answers a tag is the handler's to say;
  the carrier names none.
- **A read's requests are queries.** The host marks the call it hands a
  read's cog `query: true` beside its entry and body, and the machine
  refuses any effect declared above a query in that call's turn. So each
  request of a marked call is performed as `query {tag, arg}`, declared a
  read, and `request`, declared the widest class, is never asked in a
  read's turn. Whether a tag is a read is the handler's to say, as what
  answers it is: it refuses a query whose tag names no operation its
  service declares a read. A call the host leaves unmarked asks `request`,
  which the machine refuses in a read's turn, so a missing mark refuses a
  read's requests, and a mark on a write's call refuses its writes.
- **A call's declared reads are bound into its body by the edge that reads
  them.** A call whose argument names a read declaration, `reads: {set,
  keys}`, beside its body, and whose body holds none of the declared keys,
  is first read through `Views` as `read {set, keys, call}`, `call` being
  the call's `{entry, body}`. The answer is `{call, cursor}`: the call with
  each read bound into its body by [`reads_bound`], so a read never overwrites
  what the caller sent. The answer's cursor is held for the commit. The
  fold is applied to the answer's `call`, never to the declaration. A
  caller that supplied any declared key has bound the read itself, and
  nothing is read.
- **The fold is applied to what the machine handed the carrier.** A call
  that declares no read is its own `{entry, body}`, and the fold is applied
  to it as it came; a call that read is applied to the answer's `call`.
  Both are data: the machine's answers reach a program as values in normal
  form. A value a program builds is not. Its constructors are pinned laws
  applied to their fields, and the readers a fold's jets answer (`Core.Json`'s
  `field`, `has`, `str_field`, `num_field`) take only data and decline the
  rest, so a fold reading a body the carrier built would run each such
  read as its law. A call whose caller bound the read itself is the one
  input the carrier builds: its declaration is left out of it.
- **A call's facts are one act, at its end.** A `fact.append` or
  `fact.retract` is answered at once, `{}`, and held in the call in the
  order it was asked: neither carried fold reads that answer, and the old
  host's watermark cannot be known before the write. When the fold is done,
  a call that held any fact commits them all through `Facts` as `commit
  {call, attempt, writes, read?}`, the read being its read's cursor, each write `{append: fact}` or `{retract:
  fact}` in request order, naming the call by its `from`, the caller's own
  id taken once; the host's edge makes the act from the cell, the call and
  the attempt, and nets the writes per fact. A fold whose request fails
  first has written nothing, since the facts die with the call. A commit
  answered `{stale_base}` runs the call once more under attempt 2, from a
  fresh read, and a second fails the call. Only a call that has not acted
  runs again: once a request of the call may have acted, a re-run would
  ask it again, so a stale base fails the call `unknown` instead.
- **A call ends in a reply.** `Done value` is replied as the value. A
  call whose request fails, or that the machine refuses, is replied
  failed, and the cog goes on to its next call. The reply carries the
  `{error}` value every reader of a reply reads, and beside it `failed
  {kind, why}`, which the carrier builds and a fold cannot: `refused`
  when nothing the call asked can have happened, `unknown` when something
  may have. A read's call never acts, since the machine refuses its turn
  anything but a read, so it fails `refused`. A write's call has acted
  once a request it made was answered, or failed at its edge, whose
  failure the carrier hears as words and cannot tell began from not; a
  refusal by the machine, a failed read through `Views`, and held facts
  do not act. So a write that fails before it asked anything fails
  `refused`, and one that fails later fails `unknown`.
- **A carried cell keeps no state in its cog.** Its state is whatever its
  requests read and write, as it was under the old host. It hands the
  machine no state at its receive. Wherever no call is under way it holds
  nothing past the input it was admitted on, and its admission says so: it
  rests on its input (`x0k:implementation/platform/runtime-evolve`, "The
  boundary"), so a resume starts it again rather than reading a finished
  call again (`x0k:implementation/platform/cell-cog-host`).

## The law

The carrier is a Gallowglass program, compiled as a cell's source is. Its
effects are the machine's own `issue` and `wait`
(`x0k:implementation/platform/runtime-plan`), declared as `eff
x0k/Machine`, so it hears a request that failed as `Failed` and replies it
as an error rather than faulting the call. A fold's values are the
machine's own: the `Json` and `Step` types every fold declares have the
constructors of the machine's value encoding in the same order, so a
call's body and a request's answer cross with no conversion, and the
carrier declares them the same way.

Serve is the cog's first install, handle 0, `Fold` its second, handle 1,
`Facts` its third, handle 2, and `Views` its fourth, handle 3. A host seats
every carried cell with all four, so each keeps its handle; one a call does
not need is never asked, and an install that is missing answers an ask
refused, and the call fails. The program's entry takes the fold first
and the cog's input second; the host gives it the fold when it loads the
program, so the cog itself starts on its input as any serving cog does.


<a name="chunk-carrier-program"></a><sub>[`gls/carrier.gls`](../../crates/x0k-cell-cog/gls/carrier.gls) · `#carrier-program`</sub>

```gls {#carrier-program file="gls/carrier.gls"}
external mod Reaver.BPLAN { eq : Nat → Nat → Nat }

type Json =
  | JNull | JBool Nat | JNum Nat | JStr Nat | JArr Json | JObj Json
  | JSeqNil | JSeqCons Json Json | JPair Nat Json
type Step = | Done Json | Request Nat Json (Json → Step)

type Ask = | Ask Nat Nat Json
type Tickets = | Last | More Nat Tickets
type Heard = | Heard Nat Json | Failed Nat Nat | Refused Nat

eff x0k/Machine {
  issue : Ask -> Nat
  wait : Tickets -> Heard
  withdraw : Nat -> Nat
  check : Tickets -> Tickets
}

-- Where the carrier stands: taking the next call; starting the call it
-- holds under an attempt, binding the call's declared reads into its body;
-- driving the fold for the call from the stop the fold reached, with the
-- facts the call has asked to write so far (the latest first), the attempt
-- it is in, the cursor its read answered, or JNull, and what the rows its
-- fold looked up rested on (the latest first); or replying to it.
type Mode =
  | Next
  | Starting Json Nat Nat
  | Driving Json Step Json Nat Json Json Nat
  | Replying Json Json
  | Failing Json Nat Nat

-- Each envelope field and operation the carrier names, as the Nat its text
-- is (its bytes, the first lowest): a literal, so naming one fires no jet.
let k_append : Nat = 0x646e65707061
let k_arg : Nat = 0x677261
let k_ask : Nat = 0x6b7361
let k_attempt : Nat = 0x74706d65747461
let k_body : Nat = 0x79646f62
let k_call : Nat = 0x6c6c6163
let k_commit : Nat = 0x74696d6d6f63
let k_count : Nat = 0x746e756f63
let k_cursor : Nat = 0x726f73727563
let k_entry : Nat = 0x7972746e65
let k_error : Nat = 0x726f727265
let k_failed : Nat = 0x64656c696166
let k_fact_append : Nat = 0x646e657070612e74636166
let k_fact_retract : Nat = 0x746361727465722e74636166
let k_from : Nat = 0x6d6f7266
let k_keys : Nat = 0x7379656b
let k_kind : Nat = 0x646e696b
let k_next : Nat = 0x7478656e
let k_query : Nat = 0x7972657571
let k_read : Nat = 0x64616572
let k_reads : Nat = 0x7364616572
let k_refused : Nat = 0x64657375666572
let k_reply : Nat = 0x796c706572
let k_request : Nat = 0x74736575716572
let k_retract : Nat = 0x74636172746572
let k_row : Nat = 0x776f72
let k_stale_base : Nat = 0x657361625f656c617473
let k_tag : Nat = 0x676174
let k_to : Nat = 0x6f74
let k_unknown : Nat = 0x6e776f6e6b6e75
let k_used : Nat = 0x64657375
let k_value : Nat = 0x65756c6176
let k_views_count : Nat = 0x746e756f632e7377656976
let k_views_row : Nat = 0x776f722e7377656976
let k_why : Nat = 0x796877
let k_writes : Nat = 0x736574697277

let seq_field : Nat → Json → {} Json
  = λ wanted seq → match seq {
      | JSeqCons pair rest → match pair {
          | JPair k v → if (Reaver.BPLAN.eq k wanted) then v else seq_field wanted rest
          | _ → seq_field wanted rest
        }
      | _ → JNull
    }

let field : Nat → Json → {} Json
  = λ wanted json → match json {
      | JObj seq → seq_field wanted seq
      | _ → JNull
    }

let pair : Nat → Json → Json → {} Json
  = λ name value rest → JSeqCons (JPair name value) rest

let error : Nat → {} Json
  = λ why → JObj (pair k_error (JStr why) JSeqNil)

let text_of : Json → {} Nat
  = λ json → match json {
      | JStr n → n
      | _ → 0
    }

-- Whether `body` already holds any of the keys `seq` names: a caller that
-- supplied one has bound the read itself.
let holds_any : Json → Json → {} Nat
  = λ seq body → match seq {
      | JSeqCons name rest → match (field (text_of name) body) {
          | JNull → holds_any rest body
          | _ → 1
        }
      | _ → 0
    }

let seq_of : Json → {} Json
  = λ json → match json {
      | JObj seq → seq
      | JArr seq → seq
      | _ → JSeqNil
    }

-- The call's verb and its body, never its read declaration.
let verb : Json → {} Json
  = λ asked →
      JObj (pair k_entry (field k_entry (field k_arg asked))
        (pair k_body (field k_body (field k_arg asked)) JSeqNil))

-- What the fold is applied to for a call that reads nothing: a call that
-- declares no read is its own verb and body, as the machine handed it; one
-- whose caller bound the read is that call with the declaration left out.
let input_of : Json → {} Json
  = λ asked → match (field k_reads (field k_arg asked)) {
      | JNull → field k_arg asked
      | _ → verb asked
    }

-- The read a call asks: its declaration, with the call beside it for the
-- edge to bind the reads into.
let asking : Json → Json → {} Json
  = λ reads asked → JObj (pair k_call (verb asked) (seq_of reads))

-- The read a call needs: its declaration when it names one and its body
-- holds none of the declared keys, else JNull.
let needed : Json → {} Json
  = λ asked → match (field k_reads (field k_arg asked)) {
      | JNull → JNull
      | reads →
          if (holds_any (seq_of (field k_keys reads)) (field k_body (field k_arg asked)))
          then JNull
          else reads
    }

let reversed : Json → Json → {} Json
  = λ seq onto → match seq {
      | JSeqCons item rest → reversed rest (JSeqCons item onto)
      | _ → onto
    }

-- The read a commit names: the cursor, with what the call's lookups rested
-- on beside it when its fold looked any row up.
let read_of : Json → Json → {} Json
  = λ cursor used → match used {
      | JSeqCons latest earlier → JObj (pair k_used (JArr (reversed used JSeqNil)) (seq_of cursor))
      | _ → cursor
    }

let committed : Json → Nat → Json → Json → Json → {} Json
  = λ asked attempt writes cursor used →
      JObj (pair k_call (field k_from asked)
        (pair k_attempt (JNum attempt)
          (pair k_writes (JArr (reversed writes JSeqNil))
            (match cursor {
              | JNull → JSeqNil
              | _ → pair k_read (read_of cursor used) JSeqNil
            }))))

-- The `Views` operation a lookup request asks, or 0 for any other tag.
let lookup_of : Nat → {} Nat
  = λ tag →
      if (Reaver.BPLAN.eq tag k_views_row) then k_row
      else if (Reaver.BPLAN.eq tag k_views_count) then k_count
      else 0


-- The write a fact request asks for, or JNull for any other tag.
let write_of : Nat → Json → {} Json
  = λ tag arg →
      if (Reaver.BPLAN.eq tag k_fact_append) then JObj (pair k_append arg JSeqNil)
      else if (Reaver.BPLAN.eq tag k_fact_retract) then JObj (pair k_retract arg JSeqNil)
      else JNull

-- Whether the host marked the call a read's, `query: true`: each of its
-- requests is then asked as a query.
let queried : Json → {} Nat
  = λ asked → match (field k_query (field k_arg asked)) {
      | JBool marked → marked
      | _ → 0
    }

-- Perform `op` on the install numbered `at` with `arg`, and wait for what
-- it heard.
let call : Nat → Nat → Json → {Machine | r} Heard
  = λ at op arg →
      ticket <- issue (Ask at op arg) in
      wait (More ticket Last)

-- Whether a request the call asks may act: a write's may, a read's never
-- does, since the machine refuses its turn anything but a read.
let acting : Json → {} Nat
  = λ asked → if (queried asked) then 0 else 1

-- The reply that answers the call `asked` failed for `why`: the `{error}`
-- value every reader of a reply reads, and beside it the failure's kind,
-- `refused` when nothing the call asked can have happened (`acted` is 0),
-- else `unknown`. The fold never builds this reply, so it cannot claim it.
let failed_reply : Json → Nat → Nat → {} Json
  = λ asked why acted →
      JObj (pair k_to (field k_from asked)
        (pair k_value (error why)
          (pair k_failed
            (JObj (pair k_kind (JStr (if acted then k_unknown else k_refused)) (pair k_why (JStr why) JSeqNil)))
            JSeqNil)))

let carry : (Json → Step) → Mode → {Machine | r} Json
  = λ fold mode → match mode {
      | Next →
          heard <- call 0 k_next JNull in
          match heard {
            | Heard ticket asked → carry fold (Starting asked 1 0)
            | _ → pure (JBool 0)
          }
      | Starting asked attempt acted → match (needed asked) {
          | JNull → carry fold (Driving asked (fold (input_of asked)) JSeqNil attempt JNull JSeqNil acted)
          | reads →
              heard <- call 3 k_read (asking reads asked) in
              match heard {
                | Heard ticket answer →
                    carry fold (Driving asked (fold (field k_call answer)) JSeqNil attempt (field k_cursor answer) JSeqNil acted)
                | Failed ticket why → carry fold (Failing asked why acted)
                | Refused why → carry fold (Failing asked why acted)
              }
        }
      | Driving asked stop writes attempt cursor used acted → match stop {
          | Done value → match writes {
              | JSeqCons latest earlier →
                  heard <- call 2 k_commit (committed asked attempt writes cursor used) in
                  match heard {
                    | Heard ticket answer → match (field k_stale_base answer) {
                        | JNull → carry fold (Replying asked value)
                        | _ →
                            if acted then carry fold (Failing asked k_stale_base acted)
                            else if (Reaver.BPLAN.eq attempt 1)
                            then carry fold (Starting asked 2 acted)
                            else carry fold (Failing asked k_stale_base acted)
                      }
                    | Failed ticket why → carry fold (Failing asked why (acting asked))
                    | Refused why → carry fold (Failing asked why acted)
                  }
              | _ → carry fold (Replying asked value)
            }
          | Request tag arg go → match (write_of tag arg) {
              | JNull →
                  if (Reaver.BPLAN.eq (lookup_of tag) 0) then (
                    heard <- call 1 (if (queried asked) then k_query else k_request)
                      (JObj (pair k_tag (JStr tag) (pair k_arg arg JSeqNil))) in
                    match heard {
                      | Heard ticket answer → carry fold (Driving asked (go answer) writes attempt cursor used (acting asked))
                      | Failed ticket why → carry fold (Failing asked why (acting asked))
                      | Refused why → carry fold (Failing asked why acted)
                    })
                  else (
                    heard <- call 3 (lookup_of tag) (JObj (pair k_cursor cursor (pair k_ask arg JSeqNil))) in
                    match heard {
                      | Heard ticket answer →
                          carry fold (Driving asked (go (field k_value answer)) writes attempt cursor
                            (JSeqCons (field k_used answer) used) acted)
                      | Failed ticket why → carry fold (Failing asked why acted)
                      | Refused why → carry fold (Failing asked why acted)
                    })
              | write → carry fold (Driving asked (go (JObj JSeqNil)) (JSeqCons write writes) attempt cursor used acted)
            }
        }
      | Replying asked value →
          sent <- call 0 k_reply
            (JObj (pair k_to (field k_from asked) (pair k_value value JSeqNil))) in
          carry fold Next
      | Failing asked why acted →
          sent <- call 0 k_reply (failed_reply asked why acted) in
          carry fold Next
    }

let main : (Json → Step) → Json → {Machine | r} Json
  = λ fold input → carry fold Next
```

Read from the bottom. The cog starts at `Next`: it asks serve for the
next call, handing it no state. `Starting` applies the fold to the call's
`arg`, or, when the call declares a read its body lacks, first reads it
through `Views` with the call beside it and applies the fold to the call
the answer binds.
Applying it reduces the fold as far as its first stop: a fold that faults
there faults the call, and the machine rolls the call back and answers its
caller the fault. `Driving` reads the stop. A fact request is held and
answered `{}`; any other `Request tag argument go` is performed as
`request {tag, arg}` on `Fold`, or as `query {tag, arg}` for a call marked
a read's (`queried`), and `go` applied to the answer is driven
in turn. At `Done value` a call that held facts commits them, in order,
and is replied the value once a receipt answers; a `stale_base` drives the
fold again from the call's arg under attempt 2. A request that
failed, or that the machine refused, moves to `Failing`, which replies
the call failed, `refused` or `unknown` by whether it `acted`. `Replying`
and `Failing` answer whoever the call was from and go round.

## The program and its install

<a name="chunk-carrier"></a><sub>[`src/carrier.rs`](../../crates/x0k-cell-cog/src/carrier.rs) · `#carrier`</sub>

```rust {#carrier}
//! The carrier: a cell's existing fold seed run as a serving cog
//! (`corpora/x0k/implementation/platform/cell-carrier.md`).

use std::collections::BTreeMap;

use x0k_plan::embed::Program;
use x0k_plan::eval::{EvalError, Evaluator};
use x0k_plan::seed::load_seed;
use x0k_plan::selfhost::{CogCache, CogCompiler};
use x0k_runtime::ids::{InterfacePin, OpName};
use x0k_runtime::install::{HandlerRef, Install};
use x0k_runtime_contract::{Binding, Datum, Declaration, EffectCeiling};
use x0k_runtime_plan::PlanProgram;

use crate::declared_by_source;

/// The name of the interface a carried cell's requests are performed on.
pub const FOLD: &str = "Fold";

/// Its operation for a request: `request {tag, arg}`.
pub const REQUEST: &str = "request";

/// Its operation for a request a read's call makes: `query {tag, arg}`.
pub const QUERY: &str = "query";

/// The name of the interface a carried call's facts are committed on.
pub const FACTS: &str = "Facts";

/// Its one operation: `commit {call, attempt, writes, read?}`.
pub const COMMIT: &str = "commit";

/// The name of the interface a carried call's declared reads are read on.
pub const VIEWS: &str = "Views";

/// Its first operation: `read {set, keys, lookup?, call}`, answered
/// `{call, cursor}`, the call with the reads bound into its body
/// ([`reads_bound`]); a looked-up read binds none.
pub const READ: &str = "read";

/// Its lookup of one row of a looked-up read, `row {cursor, ask}`, answered
/// `{value, used}`: what a fold's `views.row` request asks.
pub const ROW: &str = "row";

/// Its count of a class's rows in a looked-up read, `count {cursor, ask}`,
/// answered `{value, used}`: what a fold's `views.count` request asks.
pub const COUNT: &str = "count";

/// The carrier's source, the Gallowglass program above.
const SOURCE: &str = include_str!("../gls/carrier.gls");

/// Why a seed is not carried.
#[derive(Debug, thiserror::Error)]
pub enum CarrierRefused {
    /// The carrier's source does not compile.
    #[error("the carrier's program: {0:?}")]
    Program(EvalError),
    /// The cell's seed does not load.
    #[error("the cell's seed: {0:?}")]
    Seed(EvalError),
}

/// The program that carries the fold `seed` loads to: the carrier, compiled
/// by the compiler this build carries, given the fold first. Its effects are
/// the machine's own, routed by its signature. The program's values belong
/// to the thread this is called on.
pub fn carried(seed: &[u8]) -> Result<PlanProgram, CarrierRefused> {
    carrier_of(seed).map(PlanProgram::new)
}

/// `carried`'s program as the embedding API runs it, before the PLAN
/// adapter takes it.
pub fn carrier_of(seed: &[u8]) -> Result<Program, CarrierRefused> {
    let mut evaluator = Evaluator::new();
    let mut compiler = CogCompiler::new(crate::COMPILER.to_vec(), CogCache::shared());
    let carrier = Program::compile_using(&mut evaluator, &mut compiler, SOURCE, "Cell.Carrier", "main", &[])
        .map_err(CarrierRefused::Program)?;
    let fold = evaluator.with(|| load_seed(seed)).map_err(CarrierRefused::Seed)?;
    Ok(carrier.applied(fold))
}

/// A carried call's declared reads bound into its body: `call` is the
/// call's `{entry, body}` and `reads` the reads by key. Each read is added
/// to the body under its key wherever the body holds no value for the key,
/// a key being held when the body has it with a value other than null, so
/// a read never overwrites what the caller sent. A body that is no object
/// is taken as an empty one. This is the rule's one statement: the edge
/// that answers `Views.read` applies it and binds nothing else.
pub fn reads_bound(call: Datum, reads: Datum) -> Datum {
    let Datum::Map(mut call) = call else { return call };
    let mut body = match call.remove("body") {
        Some(Datum::Map(body)) => body,
        _ => BTreeMap::new(),
    };
    if let Datum::Map(reads) = reads {
        for (key, read) in reads {
            if body.get(&key).is_none_or(|held| *held == Datum::Null) {
                body.insert(key, read);
            }
        }
    }
    call.insert("body".to_string(), Datum::Map(body));
    Datum::Map(call)
}

/// The install of a carried cell's `Fold` interface, answered by the
/// host's edge `artifact`. A request may be anything its tag names, so it
/// is declared as the widest class: it changes the world, is not safe to
/// do twice, and is asked about before it is done again. A query is a
/// read's request, declared a read; its handler answers only a tag that
/// names a read.
pub fn fold_install(artifact: &str) -> Install {
    let declared = Declaration::consequential(EffectCeiling::NonIdempotent, true).expect("the declaration is consistent");
    declared_by_source(x0k_plan::signature::SHARED_NAMER, Install {
        interface: InterfacePin(String::new()), name: FOLD.to_string(),
        ops: [(OpName(REQUEST.to_string()), declared), (OpName(QUERY.to_string()), Declaration::read())].into(),
        handler: HandlerRef::Edge(Binding {
            artifact: artifact.to_string(), interface: artifact.to_string(), admission: "cell".to_string(),
        }),
        scopes: Default::default(), shapes: Default::default(),
    })
}

/// The install of a carried cell's `Views` interface, answered by the host's
/// edge `artifact`: the reads a call declares, bound before its fold runs. A
/// read changes nothing.
pub fn views_install(artifact: &str) -> Install {
    declared_by_source(x0k_plan::signature::SHARED_NAMER, Install {
        interface: InterfacePin(String::new()), name: VIEWS.to_string(),
        ops: [READ, ROW, COUNT].map(|op| (OpName(op.to_string()), Declaration::read())).into(),
        handler: HandlerRef::Edge(Binding {
            artifact: artifact.to_string(), interface: artifact.to_string(), admission: "cell".to_string(),
        }),
        scopes: Default::default(), shapes: Default::default(),
    })
}

/// The install of a carried cell's `Facts` interface, answered by the host's
/// edge `artifact`: one commit per call, of the facts the call's fold asked
/// to write. It is a probed idempotent write: the act a commit names is
/// answered from its receipt when it is asked again, writing nothing.
pub fn facts_install(artifact: &str) -> Install {
    let declared = Declaration::consequential(EffectCeiling::IdempotentWrite, true).expect("the declaration is consistent");
    declared_by_source(x0k_plan::signature::SHARED_NAMER, Install {
        interface: InterfacePin(String::new()), name: FACTS.to_string(),
        ops: [(OpName(COMMIT.to_string()), declared)].into(),
        handler: HandlerRef::Edge(Binding {
            artifact: artifact.to_string(), interface: artifact.to_string(), admission: "cell".to_string(),
        }),
        scopes: Default::default(), shapes: Default::default(),
    })
}
```

The cell host seats a carried cell from its seed
(`x0k:implementation/platform/cell-cog-host`, `seat_carried`) as it seats
a cell from its source: the program's name carries the seed's hash, the
seed is kept beside the journal under it, and a seed that changes is an
evolve at the cell's next call.

## What this does not do yet

A request other than a fact's or a read's is declared as the widest
class, so in a write's turn the machine waits and recovers as for a write
even where a tag only reads; a
call's facts are one probed idempotent write. A call that asked a
write's request and then meets `stale_base` is not run again, so it
fails `unknown` where replaying the first attempt's answers could have
committed it. What such a call asked stays done and unrecorded: the
trigger cell's `fallback/ran` has deleted the fallback runs it imported,
and with the commit lost their record is gone, not read again at the next
fire; a walk its `cog/open` opened stays open. A walk opened for the
instant activate or resume names is taken as the cell's pending walk at
its next turn, since the cell finds walks by their name's prefix. A walk a
fire opened is for the next instant while the facts still name this one,
so it is not taken: if it wakes first it is refused `not_scheduled`, and
the next fire that commits, or a pause or retire, ends it. Nothing here checks a tag against what a cell's
manifest grants; the handlers that answer `Fold` and `Views` must. A call
that declares no read commits no cursor, so the edge can refuse its
commit as stale only through what the call wrote. And every call of a
carried cell goes through its one loop, a read as much as a write.

## What the test pins

The email cell's shipped seed, unchanged, is seated on a cell host with a
scripted handler for `Fold`. A verb the fold routes to a service is
performed as one request under the fold's own tag with the call's body,
and the handler's answer is the call's reply. A verb the fold refuses on
its own is replied its `{error}` and performs nothing. A request the
handler fails fails the call and the cell answers its next call: asked as
a read, the call fails `refused`; as a write, `unknown`.
A later host over the same directory answers a call asked again under its
id as it was answered, and performs nothing.

<a name="chunk-carrier-test"></a><sub>[`tests/carrier.rs`](../../crates/x0k-cell-cog/tests/carrier.rs) · `#carrier-test`</sub>

```rust {#carrier-test file="tests/carrier.rs"}
//! The carrier: the email cell's shipped seed, unchanged, served as a cog.
#![cfg(all(feature = "x0k-checkout", feature = "plan"))]
use std::collections::BTreeMap;
use std::path::Path;
use std::sync::{Arc, Mutex};

use x0k_cell_cog::carrier::fold_install;
use x0k_cell_cog::host::{CellHost, CellHostRefused};
use x0k_cell_cog::{object, text_datum};
use x0k_runtime::ids::{EffectName, Position, Tag};
use x0k_runtime::row::AttemptResult;
use x0k_runtime_contract::{Datum, EdgeFailure};
use x0k_runtime_native::{EdgeHandler, InputClass};

const EMAIL: &[u8] = x0k_seed_embed::include_seed!("../../../../cells/email/programs/by-name/email.seed");

/// Long enough for any ask this test expects answered.
const ANSWERED: std::time::Duration = std::time::Duration::from_secs(30);

/// What the handler was asked, in order.
type Asked = Arc<Mutex<Vec<Datum>>>;

/// Answers `email/accounts` with one account and `email/search` with what
/// it was asked; fails everything else.
struct Scripted(Asked);

fn accounts() -> Datum {
    object([("accounts", Datum::List(vec![object([("account", text_datum("a@example.test"))])]))])
}

impl EdgeHandler for Scripted {
    fn perform(&self, _: &EffectName, _: Position, _: &Tag, arg: &Datum) -> AttemptResult {
        self.0.lock().expect("held").push(arg.clone());
        let Datum::Map(request) = arg else { return AttemptResult::Failed(EdgeFailure::Refused("not a request".into())) };
        match request.get("tag") {
            Some(Datum::Text(tag)) if tag == "email/accounts" => AttemptResult::Returned(accounts()),
            Some(Datum::Text(tag)) if tag == "email/search" => AttemptResult::Returned(object([("searched", request["arg"].clone())])),
            _ => AttemptResult::Failed(EdgeFailure::Refused("the mailbox is closed".into())),
        }
    }
}

/// A host over `dir`. A stopped host lets go of its journal a moment
/// after it stops.
async fn host(dir: &Path, asked: &Asked) -> CellHost {
    for _ in 0..200 {
        let edges = BTreeMap::from([("fold".to_string(), Arc::new(Scripted(asked.clone())) as Arc<dyn EdgeHandler>)]);
        match CellHost::start(dir, edges).await {
            Err(CellHostRefused::Journal(_)) => tokio::time::sleep(std::time::Duration::from_millis(10)).await,
            started => return started.expect("the host starts"),
        }
    }
    panic!("the journal in {dir:?} was never let go");
}

fn error(reply: &Datum) -> Option<&str> {
    match reply {
        Datum::Map(fields) => match fields.get("error") {
            Some(Datum::Text(why)) => Some(why.as_str()),
            _ => None,
        },
        _ => None,
    }
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn an_old_cells_seed_is_served_unchanged_as_a_cog() {
    let dir = std::env::temp_dir().join(format!("x0k-cell-carrier-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    let asked = Asked::default();
    let gmail = object([("account", text_datum("a@example.test")), ("provider", text_datum("gmail")), ("query", text_datum("invoice"))]);

    let live = host(&dir, &asked).await;
    live.seat_carried("email", EMAIL, &Default::default(), vec![fold_install("fold")]).await.expect("seated");

    // A verb the fold routes to its service: one request, under the fold's
    // own tag, with the call's body; the answer is the reply.
    assert_eq!(live.input("email", "e1", "accounts", object([]), InputClass::Write, ANSWERED).await.expect("asked"), accounts());
    assert_eq!(*asked.lock().expect("held"), [object([("arg", object([])), ("tag", text_datum("email/accounts"))])]);
    assert_eq!(live.input("email", "e2", "search", gmail.clone(), InputClass::Write, ANSWERED).await.expect("asked"), object([("searched", gmail.clone())]));

    // What the fold refuses on its own performs nothing.
    let before = asked.lock().expect("held").len();
    assert_eq!(error(&live.input("email", "e3", "search", object([]), InputClass::Write, ANSWERED).await.expect("asked")), Some("account_required"));
    assert_eq!(error(&live.input("email", "e4", "defenestrate", object([]), InputClass::Write, ANSWERED).await.expect("asked")), Some("unknown_email_verb"));
    assert_eq!(asked.lock().expect("held").len(), before);

    // A request that fails fails the call, and the cell goes on.
    let failed = live.input("email", "e5", "archive", object([("reference", gmail.clone())]), InputClass::Write, ANSWERED).await;
    assert!(matches!(failed, Err(CellHostRefused::Failed { .. })), "{failed:?}");
    assert_eq!(live.input("email", "e6", "accounts", object([]), InputClass::Write, ANSWERED).await.expect("asked"), accounts());

    // A later host answers a call asked again as it was answered.
    let performed = asked.lock().expect("held").len();
    live.stop().await;
    let later = host(&dir, &asked).await;
    later.seat_carried("email", EMAIL, &Default::default(), vec![fold_install("fold")]).await.expect("found again");
    assert_eq!(later.input("email", "e2", "search", object([]), InputClass::Write, ANSWERED).await.expect("asked"), object([("searched", gmail)]));
    assert_eq!(asked.lock().expect("held").len(), performed, "asked again, it performs nothing");
    later.stop().await;
    let _ = std::fs::remove_dir_all(&dir);
}

/// A call whose request fails is answered failed, by how far it got, and
/// never as a value: a read's `refused`, since a read's turn acts on
/// nothing; a write's `unknown`, since its request may have begun. The
/// cell serves on.
#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_failed_request_is_answered_by_how_far_its_call_got() {
    let dir = std::env::temp_dir().join(format!("x0k-cell-carrier-failed-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    let asked = Asked::default();
    let live = host(&dir, &asked).await;
    live.seat_carried("email", EMAIL, &Default::default(), vec![fold_install("fold")]).await.expect("seated");
    let reference = object([("reference", object([("account", text_datum("a@example.test")), ("provider", text_datum("gmail"))]))]);
    let failed = |answered: Result<Datum, CellHostRefused>| match answered {
        Err(CellHostRefused::Failed { failed, .. }) => Some((failed.kind, failed.why)),
        other => panic!("the call is answered failed: {other:?}"),
    };
    let read = failed(live.input("email", "f1", "archive", reference.clone(), InputClass::Read, ANSWERED).await);
    assert!(matches!(&read, Some((x0k_runtime::FailedKind::Refused, why)) if why.contains("the mailbox is closed")), "{read:?}");
    let write = failed(live.input("email", "f2", "archive", reference, InputClass::Write, ANSWERED).await);
    assert!(matches!(&write, Some((x0k_runtime::FailedKind::Unknown, why)) if why.contains("the mailbox is closed")), "{write:?}");
    assert_eq!(live.input("email", "f3", "accounts", object([]), InputClass::Write, ANSWERED).await.expect("asked"), accounts());
    live.stop().await;
    let _ = std::fs::remove_dir_all(&dir);
}

/// A carried cell admitted on the record it left behind sealed is a new
/// cog: the input is in its admission, so its id. A later host seating it
/// on the same record finds that cog again, admitting nothing; a record
/// sealed again admits a third.
#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_carried_cell_admitted_on_its_sealed_record_is_found_again_on_it() {
    let dir = std::env::temp_dir().join(format!("x0k-cell-carrier-sealed-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    let asked = Asked::default();
    let sealed = |seq: u64| object([("sealed", object([("location", text_datum("cell-journals/email")),
        ("seq", Datum::Integer(seq.into())), ("head", text_datum(&format!("head-{seq}")))]))]);

    let live = host(&dir, &asked).await;
    let unsealed = live.seat_carried("email", EMAIL, &Default::default(), vec![fold_install("fold")]).await.expect("seated");
    let first = live.seat_carried_from("email", EMAIL, sealed(7), &Default::default(), vec![fold_install("fold")]).await.expect("seated on the seal");
    assert_ne!(first, unsealed, "admitted on its sealed record, the cell is a new cog");
    assert_eq!(live.input("email", "e1", "accounts", object([]), InputClass::Write, ANSWERED).await.expect("asked"), accounts());
    live.stop().await;

    let later = host(&dir, &asked).await;
    let found = later.seat_carried_from("email", EMAIL, sealed(7), &Default::default(), vec![fold_install("fold")]).await.expect("found again");
    assert_eq!(found, first, "the same seal finds the same cog");
    let resealed = later.seat_carried_from("email", EMAIL, sealed(9), &Default::default(), vec![fold_install("fold")]).await.expect("sealed again");
    assert!(resealed != first && resealed != unsealed, "a record sealed again admits a third cog");
    later.stop().await;
    let _ = std::fs::remove_dir_all(&dir);
}
```

## What the commit test pins

A carried cell whose fold asks for facts, seated with `Fold` and `Facts`
edges of the test's own: the facts it asks for reach `Facts` as one
commit when the fold is done, in the order asked; a call whose request
fails commits nothing; a commit answered `stale_base` runs the call once
more under a second attempt naming the same call, and twice is the
call's error; and a call that asks for no fact commits nothing.

<a name="chunk-carrier-commit-test"></a><sub>[`tests/carrier_commit.rs`](../../crates/x0k-cell-cog/tests/carrier_commit.rs) · `#carrier-commit-test`</sub>

```rust {#carrier-commit-test file="tests/carrier_commit.rs"}
//! The carrier commits a call's facts as one act when its fold is done.
#![cfg(feature = "plan")]
use std::collections::BTreeMap;
use std::path::Path;
use std::sync::{Arc, Mutex};

use num_bigint::BigUint;
use x0k_cell_cog::carrier::{reads_bound, facts_install, fold_install, views_install};
use x0k_cell_cog::host::{CellHost, CellHostRefused};
use x0k_cell_cog::{object, text_datum};
use x0k_plan::seed::save_seed;
use x0k_plan::value::{app, law, nat_big, nat_u, pin, str_nat, V};
use x0k_runtime::ids::{EffectName, Position, Tag};
use x0k_runtime::row::AttemptResult;
use x0k_runtime_contract::{Datum, EdgeFailure};
use x0k_runtime_native::{EdgeHandler, InputClass};

const ANSWERED: std::time::Duration = std::time::Duration::from_secs(30);

fn text(t: &str) -> V {
    nat_big(str_nat(t))
}

/// A JSON object as a fold's value: `JObj` of `JPair` key, `JStr` value.
fn fact(entity: &str, value: &str) -> V {
    let pair = |key: &str, v: V| app(app(nat_u(8), text(key)), v);
    let seq = [pair("entity", app(nat_u(3), text(entity))), pair("predicate", app(nat_u(3), text("x0k:test/status"))),
        pair("value", app(nat_u(3), text(value)))]
        .into_iter().rev().fold(nat_u(6), |rest, item| app(app(nat_u(7), item), rest));
    app(nat_u(5), seq)
}

/// A row lookup as a fold asks it, `{class, id}`.
fn row_ask(class: &str, id: &str) -> V {
    let pair = |key: &str, v: V| app(app(nat_u(8), text(key)), v);
    let seq = [pair("class", app(nat_u(3), text(class))), pair("id", app(nat_u(3), text(id)))]
        .into_iter().rev().fold(nat_u(6), |rest, item| app(app(nat_u(7), item), rest));
    app(nat_u(5), seq)
}

fn fact_datum(entity: &str, value: &str) -> Datum {
    object([("entity", text_datum(entity)), ("predicate", text_datum("x0k:test/status")), ("value", text_datum(value))])
}

/// A fold that asks each request in turn, ignoring every answer, then is
/// done with `{}`: the old dispatch's shape.
fn fold(requests: &[(&str, V)]) -> Vec<u8> {
    let constant = |step: V| law(BigUint::from(1u32), nat_u(0), app(nat_u(0), step));
    let mut step = app(nat_u(0), app(nat_u(5), nat_u(6)));
    for (tag, arg) in requests.iter().rev() {
        step = app(app(app(nat_u(1), text(tag)), arg.clone()), pin(constant(step)));
    }
    save_seed(&pin(constant(step))).expect("the fold saves")
}

/// What the `Facts` edge was asked, and how many commits it answers
/// `stale_base` before a receipt.
#[derive(Clone, Default)]
struct Commits {
    asked: Arc<Mutex<Vec<Datum>>>,
    stale: Arc<Mutex<usize>>,
}

impl EdgeHandler for Commits {
    fn perform(&self, _: &EffectName, _: Position, _: &Tag, arg: &Datum) -> AttemptResult {
        self.asked.lock().expect("held").push(arg.clone());
        let mut stale = self.stale.lock().expect("held");
        if *stale > 0 {
            *stale -= 1;
            return AttemptResult::Returned(object([("stale_base", Datum::Bool(true))]));
        }
        AttemptResult::Returned(object([("receipt", Datum::Bool(true))]))
    }
}

/// A `Fold` edge that refuses every request.
struct Refusing;

impl EdgeHandler for Refusing {
    fn perform(&self, _: &EffectName, _: Position, _: &Tag, _: &Datum) -> AttemptResult {
        AttemptResult::Failed(EdgeFailure::Refused("no such service".into()))
    }
}

/// What the `Views` edge was asked, and whether it fails its reads. It
/// answers every read with the same reads bound into the call it was
/// handed, and the same cursor.
#[derive(Clone, Default)]
struct Reads {
    asked: Arc<Mutex<Vec<Datum>>>,
    failing: Arc<Mutex<bool>>,
}

fn cursor() -> Datum {
    object([("store", text_datum("s")), ("arrival", text_datum("7"))])
}

impl EdgeHandler for Reads {
    fn perform(&self, _: &EffectName, _: Position, tag: &Tag, arg: &Datum) -> AttemptResult {
        self.asked.lock().expect("held").push(arg.clone());
        if *self.failing.lock().expect("held") {
            return AttemptResult::Failed(EdgeFailure::Refused("the set is closed".into()));
        }
        // A lookup is answered the row it asks, resting on that row's entity.
        if tag.op.0 == x0k_cell_cog::carrier::ROW {
            let Datum::Text(id) = field(field(arg, "ask"), "id").clone() else { panic!("a row lookup names its id: {arg:?}") };
            return AttemptResult::Returned(object([("value", object([("id", text_datum(&id))])),
                ("used", object([("entity", text_datum(&format!("x0k:test/{id}")))]))]));
        }
        let reads = object([("count", text_datum("3")), ("note", text_datum("from views"))]);
        AttemptResult::Returned(object([("call", reads_bound(field(arg, "call").clone(), reads)), ("cursor", cursor())]))
    }
}

async fn host(dir: &Path, commits: &Commits, reads: &Reads) -> CellHost {
    for _ in 0..200 {
        let edges = BTreeMap::from([
            ("fold".to_string(), Arc::new(Refusing) as Arc<dyn EdgeHandler>),
            ("facts".to_string(), Arc::new(commits.clone()) as Arc<dyn EdgeHandler>),
            ("views".to_string(), Arc::new(reads.clone()) as Arc<dyn EdgeHandler>),
        ]);
        match CellHost::start(dir, edges).await {
            Err(CellHostRefused::Journal(_)) => tokio::time::sleep(std::time::Duration::from_millis(10)).await,
            started => return started.expect("the host starts"),
        }
    }
    panic!("the journal in {dir:?} was never let go");
}

fn field<'d>(datum: &'d Datum, key: &str) -> &'d Datum {
    match datum {
        Datum::Map(fields) => &fields[key],
        other => panic!("{other:?} is no map"),
    }
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_carried_calls_facts_are_committed_once_when_its_fold_is_done() {
    let dir = std::env::temp_dir().join(format!("x0k-carrier-commit-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    let commits = Commits::default();
    let live = host(&dir, &commits, &Reads::default()).await;
    let installs = || vec![fold_install("fold"), facts_install("facts")];

    let writes = fold(&[("fact.append", fact("x0k:test/a", "open")), ("fact.retract", fact("x0k:test/b", "open")),
        ("fact.append", fact("x0k:test/c", "open"))]);
    live.seat_carried("writes", &writes, &Default::default(), installs()).await.expect("seated");
    let reply = live.input("writes", "w1", "go", object([]), InputClass::Write, ANSWERED).await.expect("asked");
    assert_eq!(reply, object([]), "the fold's value, after its commit");
    let asked = commits.asked.lock().expect("held").clone();
    assert_eq!(asked.len(), 1, "one commit for the call: {asked:?}");
    assert_eq!(field(&asked[0], "writes"), &Datum::List(vec![
        object([("append", fact_datum("x0k:test/a", "open"))]),
        object([("retract", fact_datum("x0k:test/b", "open"))]),
        object([("append", fact_datum("x0k:test/c", "open"))]),
    ]), "the call's writes, in the order its fold asked them");
    let call = field(&asked[0], "call").clone();
    assert!(matches!(&call, Datum::Text(from) if !from.is_empty()), "the commit names the call: {call:?}");

    // A fold that faults after asking to append commits nothing.
    let faults = fold(&[("fact.append", fact("x0k:test/d", "open")), ("nowhere/act", fact("x0k:test/d", "open"))]);
    live.seat_carried("faults", &faults, &Default::default(), installs()).await.expect("seated");
    let failed = live.input("faults", "f1", "go", object([]), InputClass::Write, ANSWERED).await;
    assert!(matches!(&failed, Err(CellHostRefused::Failed { .. })), "{failed:?}");
    assert_eq!(commits.asked.lock().expect("held").len(), 1, "nothing was committed for the faulted call");

    // A commit answered stale_base runs the call once more.
    *commits.stale.lock().expect("held") = 1;
    let reply = live.input("writes", "w2", "go", object([]), InputClass::Write, ANSWERED).await.expect("asked");
    assert_eq!(reply, object([]), "the second attempt's commit landed");
    let asked = commits.asked.lock().expect("held").clone();
    assert_eq!(asked.len(), 3, "two commits for the re-run call");
    assert_eq!(field(&asked[1], "call"), field(&asked[2], "call"), "both attempts name one call");
    assert_ne!(field(&asked[1], "attempt"), field(&asked[2], "attempt"), "under two attempts");

    // Twice stale fails the call, naming `stale_base`.
    *commits.stale.lock().expect("held") = 2;
    let refused = live.input("writes", "w3", "go", object([]), InputClass::Write, ANSWERED).await;
    assert!(matches!(&refused, Err(CellHostRefused::Failed { failed, .. }) if failed.why == "stale_base"), "{refused:?}");
    assert_eq!(commits.asked.lock().expect("held").len(), 5);

    // A fact appended then retracted in one call keeps that order, so the
    // edge nets it to what the old host left: the fact gone.
    let undone = fold(&[("fact.append", fact("x0k:test/e", "open")), ("fact.retract", fact("x0k:test/e", "open"))]);
    live.seat_carried("undone", &undone, &Default::default(), installs()).await.expect("seated");
    assert_eq!(live.input("undone", "u1", "go", object([]), InputClass::Write, ANSWERED).await.expect("asked"), object([]));
    let asked = commits.asked.lock().expect("held").clone();
    assert_eq!(asked.len(), 6);
    assert_eq!(field(&asked[5], "writes"), &Datum::List(vec![
        object([("append", fact_datum("x0k:test/e", "open"))]),
        object([("retract", fact_datum("x0k:test/e", "open"))]),
    ]), "an append then a retract of one fact, in that order");

    // A call that asks for no fact commits nothing.
    live.seat_carried("reads", &fold(&[]), &Default::default(), installs()).await.expect("seated");
    assert_eq!(live.input("reads", "r1", "go", object([]), InputClass::Write, ANSWERED).await.expect("asked"), object([]));
    assert_eq!(commits.asked.lock().expect("held").len(), 6, "no commit for a call with no facts");
    live.stop().await;
    let _ = std::fs::remove_dir_all(&dir);
}
```

A call's declared reads, on the same host with a `Views` edge of the
test's own that binds as the host's does, and a fold that is done with
what it was given: a read the body lacks is asked with the call beside it,
read once, and bound without overwriting what the caller sent; a body
that supplies a declared key reads nothing, and one that holds it as null
reads it; a call that declares nothing is given its verb and body as
before; a writing call's commit carries its read's cursor, and a stale
base reads again; and a read that fails is the call's error with nothing
committed.

<a name="chunk-carrier-reads-test"></a><sub>[`tests/carrier_commit.rs`](../../crates/x0k-cell-cog/tests/carrier_commit.rs) · `#carrier-reads-test`</sub>

```rust {#carrier-reads-test file="tests/carrier_commit.rs"}

/// A fold that is done with exactly what it was given.
fn echo() -> Vec<u8> {
    let given = app(app(nat_u(0), app(nat_u(0), nat_u(0))), nat_u(1));
    save_seed(&pin(law(BigUint::from(1u32), nat_u(0), given))).expect("the fold saves")
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_carried_calls_declared_reads_are_bound_into_its_body_before_its_fold_runs() {
    let dir = std::env::temp_dir().join(format!("x0k-carrier-reads-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    let (commits, reads) = (Commits::default(), Reads::default());
    let live = host(&dir, &commits, &reads).await;
    let installs = || vec![fold_install("fold"), facts_install("facts"), views_install("views")];
    let declared = object([("set", text_datum("plan")), ("keys", Datum::List(vec![text_datum("count")]))]);
    let verb = |body: Datum| object([("entry", text_datum("show")), ("body", body)]);
    let asking = |call: Datum| {
        let Datum::Map(mut asked) = declared.clone() else { unreachable!("a declaration is a map") };
        asked.insert("call".to_string(), call);
        Datum::Map(asked)
    };

    // A read the body lacks is read once, and bound without overwriting.
    live.seat_carried("echo", &echo(), &Default::default(), installs()).await.expect("seated");
    let mine = object([("note", text_datum("mine"))]);
    let seen = live.input_reading("echo", "r1", "show", mine.clone(), declared.clone(), InputClass::Write, ANSWERED)
        .await.expect("asked");
    assert_eq!(seen, verb(object([("count", text_datum("3")), ("note", text_datum("mine"))])),
        "the fold sees the read bound in, and the caller's own value kept");
    assert_eq!(*reads.asked.lock().expect("held"), [asking(verb(mine))],
        "one read, of the declared set and keys, with the call beside it");

    // A body that supplies a declared key has bound the read itself.
    let supplied = object([("count", text_datum("9"))]);
    let seen = live.input_reading("echo", "r2", "show", supplied.clone(), declared.clone(), InputClass::Write, ANSWERED)
        .await.expect("asked");
    assert_eq!(seen, verb(supplied));
    assert_eq!(reads.asked.lock().expect("held").len(), 1, "nothing read for a body that holds a declared key");

    // A key held as null is not held: the read is bound in its place.
    let null = object([("count", Datum::Null)]);
    let seen = live.input_reading("echo", "r2n", "show", null, declared.clone(), InputClass::Write, ANSWERED)
        .await.expect("asked");
    assert_eq!(seen, verb(object([("count", text_datum("3")), ("note", text_datum("from views"))])));
    assert_eq!(reads.asked.lock().expect("held").len(), 2, "a body that holds a declared key as null reads it");

    // A call that declares nothing is given its verb and body as before.
    let seen = live.input("echo", "r3", "show", object([]), InputClass::Write, ANSWERED).await.expect("asked");
    assert_eq!(seen, verb(object([])));
    assert_eq!(reads.asked.lock().expect("held").len(), 2);

    // A writing call's commit carries its read's cursor; a stale base reads again.
    live.seat_carried("writes", &fold(&[("fact.append", fact("x0k:test/a", "open"))]), &Default::default(), installs()).await.expect("seated");
    live.input_reading("writes", "w1", "go", object([]), declared.clone(), InputClass::Write, ANSWERED).await.expect("asked");
    assert_eq!(field(&commits.asked.lock().expect("held")[0], "read"), &cursor(), "the commit names the read it rests on");
    *commits.stale.lock().expect("held") = 1;
    live.input_reading("writes", "w2", "go", object([]), declared.clone(), InputClass::Write, ANSWERED).await.expect("asked");
    assert_eq!(reads.asked.lock().expect("held").len(), 5, "the re-run read afresh: two reads for the stale call");
    assert_eq!(commits.asked.lock().expect("held").len(), 3);

    // A row a fold looks up is asked of the read's cut, and the commit
    // names what each lookup rested on beside the cursor.
    let row = object([("class", text_datum("x0k:test/Task")), ("id", text_datum("r"))]);
    live.seat_carried("looks", &fold(&[("views.row", row_ask("x0k:test/Task", "r")), ("fact.append", fact("x0k:test/a", "open"))]),
        &Default::default(), installs()).await.expect("seated");
    live.input_reading("looks", "l1", "go", object([]), declared.clone(), InputClass::Write, ANSWERED).await.expect("asked");
    let asked = reads.asked.lock().expect("held").clone();
    assert_eq!(asked.last(), Some(&object([("cursor", cursor()), ("ask", row)])), "the lookup names the read's cursor");
    let committed = commits.asked.lock().expect("held").last().cloned().expect("a commit");
    let Datum::Map(mut named) = cursor() else { unreachable!("a cursor is a map") };
    named.insert("used".to_string(), Datum::List(vec![object([("entity", text_datum("x0k:test/r"))])]));
    assert_eq!(field(&committed, "read"), &Datum::Map(named), "the commit names the row its fold looked up");

    // A read that fails fails the call, refused, since a read acts on
    // nothing; nothing is committed.
    *reads.failing.lock().expect("held") = true;
    let failed = live.input_reading("writes", "w3", "go", object([]), declared, InputClass::Write, ANSWERED).await;
    assert!(matches!(&failed, Err(CellHostRefused::Failed { failed, .. }) if failed.kind == x0k_runtime::FailedKind::Refused),
        "{failed:?}");
    assert_eq!(commits.asked.lock().expect("held").len(), 4, "a failed read commits nothing");
    live.stop().await;
    let _ = std::fs::remove_dir_all(&dir);
}
```

A write's call whose fold asks a service before its facts, on a host
whose `Fold` edge counts what it is asked: a commit answered `stale_base`
does not re-run the call, since the re-run would ask the service again:
the service is asked once, and the call fails `unknown`, naming
`stale_base`.

<a name="chunk-carrier-retry-test"></a><sub>[`tests/carrier_commit.rs`](../../crates/x0k-cell-cog/tests/carrier_commit.rs) · `#carrier-retry-test`</sub>

```rust {#carrier-retry-test file="tests/carrier_commit.rs"}

/// A `Fold` edge that answers every request `{}` and counts them.
#[derive(Clone, Default)]
struct Counting {
    asked: Arc<Mutex<usize>>,
}

impl EdgeHandler for Counting {
    fn perform(&self, _: &EffectName, _: Position, _: &Tag, _: &Datum) -> AttemptResult {
        *self.asked.lock().expect("held") += 1;
        AttemptResult::Returned(object([]))
    }
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_stale_base_rerun_does_not_ask_again_what_the_first_attempt_asked() {
    let dir = std::env::temp_dir().join(format!("x0k-carrier-retry-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    let (counting, commits) = (Counting::default(), Commits::default());
    let mut started = None;
    for _ in 0..200 {
        let edges = BTreeMap::from([
            ("fold".to_string(), Arc::new(counting.clone()) as Arc<dyn EdgeHandler>),
            ("facts".to_string(), Arc::new(commits.clone()) as Arc<dyn EdgeHandler>),
        ]);
        match CellHost::start(&dir, edges).await {
            Err(CellHostRefused::Journal(_)) => tokio::time::sleep(std::time::Duration::from_millis(10)).await,
            other => { started = Some(other.expect("the host starts")); break; }
        }
    }
    let live = started.expect("the journal was let go");
    let sends = fold(&[("mail/send", fact("x0k:test/m", "once")), ("fact.append", fact("x0k:test/m", "sent"))]);
    live.seat_carried("sends", &sends, &Default::default(), vec![fold_install("fold"), facts_install("facts")]).await.expect("seated");
    *commits.stale.lock().expect("held") = 1;
    let reply = live.input("sends", "s1", "go", object([]), InputClass::Write, ANSWERED).await;
    assert_eq!(*counting.asked.lock().expect("held"), 1, "the service was asked once: {reply:?}");
    assert_eq!(commits.asked.lock().expect("held").len(), 1, "the stale commit alone, no re-run: {reply:?}");
    assert!(matches!(&reply, Err(CellHostRefused::Failed { failed, .. })
        if failed.why == "stale_base" && failed.kind == x0k_runtime::FailedKind::Unknown), "{reply:?}");
    live.stop().await;
    let _ = std::fs::remove_dir_all(&dir);
}
```

## What a carried fold costs

A carried call's fold reads the values the machine handed the carrier, so
it fires every jet the fold fires applied alone to the same verb and body,
as the old host applied it, as often, and none more often. The carrier
names each envelope field and operation it uses (`arg`, `entry`, `body`,
`next`, `reply`, and a read's `reads`, `call` and `cursor`) by a literal,
the Nat the name's text is, so naming one fires no jet. That is the cost
law: a carried call costs what the fold alone costs, however large the
read.
The test drives the carrier's program by hand through the embedding API, each
measurement on a thread of its own, on the intent cell's own seed with a
plan of 76 intents as its read and with half of it. A `dag` call that
reads the plan through `Views`, and one whose caller sent no declaration,
the plan in its body, each reply what the fold alone answers, fire every
jet it fires, and none more often, at both sizes.

<a name="chunk-carrier-jets-test"></a><sub>[`tests/carrier_jets.rs`](../../crates/x0k-cell-cog/tests/carrier_jets.rs) · `#carrier-jets-test`</sub>

```rust {#carrier-jets-test file="tests/carrier_jets.rs"}
//! A carried fold fires the jets the fold alone fires
//! (`corpora/x0k/implementation/platform/cell-carrier.md`).
#![cfg(all(feature = "x0k-checkout", feature = "plan"))]
use std::collections::BTreeMap;

use x0k_cell_cog::carrier::{reads_bound, carrier_of};
use x0k_cell_cog::{object, text_datum};
use x0k_plan::embed::Outcome;
use x0k_plan::eval::{jet_fire_count_for, Evaluator};
use x0k_plan::value::{app, get_nat, nat_u, V};
use x0k_runtime_contract::Datum;

/// The intent cell's seed, its parts joined: a seed over the part limit is
/// written as `<seed>`, `<seed>.1`, …, so it is read whole at run time.
fn intent_seed() -> Vec<u8> {
    let path = x0k_env::repo_root!().join("substrate/cells/intent/programs/by-name/intent.seed");
    x0k_plan::seed::read_seed_file(&path).expect("the intent seed reads")
}
const PLAN: &str = include_str!("fixtures/plan-reads.json");
const ROOT: &str = "007a83a3-3e53-a80b-940f-951c4b3e6142";

/// Every run-time jet's fires on this thread so far, by its bind name.
fn pins() -> BTreeMap<&'static str, u64> {
    x0k_plan::jets::RUNTIME_PINS.iter().map(|(bind, id, ..)| (*bind, jet_fire_count_for(id))).collect()
}

/// The jets that fired since `before`, and how many times each.
fn fired_since(before: &BTreeMap<&'static str, u64>) -> BTreeMap<&'static str, u64> {
    pins().into_iter().map(|(bind, now)| (bind, now - before[bind])).filter(|(_, fired)| *fired > 0).collect()
}

/// `run` on a thread of its own: each measurement starts from a cold
/// evaluator, its memo of the seed's constants empty, as a process does.
fn cold<T: Send + 'static>(run: impl FnOnce() -> T + Send + 'static) -> T {
    std::thread::spawn(run).join().expect("the measurement runs")
}

fn field(datum: &Datum, key: &str) -> Datum {
    match datum {
        Datum::Map(fields) => fields.get(key).cloned().unwrap_or(Datum::Null),
        _ => Datum::Null,
    }
}

/// What the fold applied alone to `verb` answers, as the old host applies
/// it, and the jets it fires.
fn alone(verb: &Datum) -> (Datum, BTreeMap<&'static str, u64>) {
    let _ = x0k_plan::jets::arm_pinned_for_bodies();
    let fold = x0k_plan::eval::force(x0k_plan::seed::load_seed(&intent_seed()).expect("the seed loads")).expect("forces");
    let input = x0k_plan::data::plan_input(&verb.to_json().expect("json"), "the fold alone").expect("an input");
    let before = pins();
    let step = x0k_plan::eval::force(app(fold, input)).expect("the fold reduces");
    let (_, fields) = x0k_plan::codec::decode_ctor(&step).expect("a step");
    let answer = x0k_plan::data::plan_to_json(&fields[0], 0).expect("an answer");
    (Datum::from_json(&answer), fired_since(&before))
}

/// What a carried call replies, and the jets it fires: the carrier driven
/// by hand, its receive answered `asked`, and a read it asks answered
/// `{call, cursor}`, the call bound by [`reads_bound`] to `reads`, as the `Views`
/// edge answers it.
fn carried(asked: &Datum, reads: &Datum) -> (Datum, BTreeMap<&'static str, u64>) {
    let program = carrier_of(&intent_seed()).expect("the seed is carried");
    let mut evaluator = Evaluator::new();
    let _ = evaluator.arm_runtime_jets();
    let heard = |ticket: u64, value: V| app(app(nat_u(0), nat_u(ticket)), value);
    let (mut pending, mut tickets) = (BTreeMap::new(), 0u64);
    let before = evaluator.with(pins);
    let mut outcome = evaluator.start(&program, Some(x0k_runtime_plan::codec::to_plan(&Datum::Null).expect("an input")));
    loop {
        let Ok(Outcome::Effect(request)) = outcome else { panic!("the carrier stops only at its effects") };
        let op = program.effect(request.tag).expect("a declared effect").1.to_string();
        let (_, fields) = x0k_plan::codec::decode_ctor(&request.arg).expect("a constructor");
        let answer = match op.as_str() {
            "issue" => {
                let handle = u64::try_from(&get_nat(&fields[0])).expect("a handle");
                let named = String::from_utf8(get_nat(&fields[1]).to_bytes_le()).expect("an operation's name");
                let arg = x0k_runtime_plan::codec::to_datum(&fields[2]).expect("a datum");
                if (handle, named.as_str()) == (0, "reply") {
                    return (field(&arg, "value"), evaluator.with(|| fired_since(&before)));
                }
                tickets += 1;
                pending.insert(tickets, (handle, named, arg));
                nat_u(tickets)
            }
            "wait" => {
                let ticket = u64::try_from(&get_nat(&fields[0])).expect("a ticket");
                let (handle, named, arg) = pending.remove(&ticket).expect("an issued ticket");
                let answered = match (handle, named.as_str()) {
                    (0, "next") => asked.clone(),
                    (3, "read") => object([("call", reads_bound(field(&arg, "call"), reads.clone())), ("cursor", text_datum("cut 7"))]),
                    other => panic!("the carrier asked {other:?}"),
                };
                heard(ticket, x0k_runtime_plan::codec::to_plan(&answered).expect("an answer"))
            }
            other => panic!("the carrier performed {other}"),
        };
        outcome = evaluator.resume(&request, answer);
    }
}

/// How a carried call's jets stand against the fold alone's, by pin: what
/// the fold alone fired that the carried call did not, and what the carried
/// call fired past it.
fn against(alone: &BTreeMap<&'static str, u64>, carried: &BTreeMap<&'static str, u64>) -> [BTreeMap<&'static str, u64>; 2] {
    let past = |more: &BTreeMap<&'static str, u64>, less: &BTreeMap<&'static str, u64>| -> BTreeMap<&'static str, u64> {
        more.iter().map(|(pin, fired)| (*pin, fired.saturating_sub(less.get(pin).copied().unwrap_or(0))))
            .filter(|(_, by)| *by > 0).collect()
    };
    [past(alone, carried), past(carried, alone)]
}

/// `reads` with only the first `rows` of its plan.
fn plan_of(reads: &Datum, rows: usize) -> Datum {
    let Datum::Map(mut reads) = reads.clone() else { panic!("the reads are a map") };
    if let Some(Datum::List(plan)) = reads.get_mut("plan") {
        plan.truncate(rows);
    }
    Datum::Map(reads)
}

/// How a carried dag over `reads`, read through Views and sent in its body,
/// stands against the fold alone, by [`against`]: each replies what the fold
/// alone answers.
fn dag_against(reads: &Datum) -> [[BTreeMap<&'static str, u64>; 2]; 2] {
    let body = object([("root", text_datum(ROOT)), ("depth", Datum::Integer(1u64.into())),
        ("now", text_datum("2026-10-17T00:00:00Z"))]);
    let declared = object([("set", text_datum("x0k:vocabulary-set/plan")), ("keys", Datum::List(vec![text_datum("plan")]))]);
    let verb = reads_bound(object([("entry", text_datum("dag")), ("body", body.clone())]), reads.clone());
    let (answer, by_itself) = { let verb = verb.clone(); cold(move || alone(&verb)) };
    assert!(by_itself.values().sum::<u64>() > 1000, "the fold alone fires its jets: {by_itself:?}");
    let reading = object([("arg", object([("entry", text_datum("dag")), ("body", body), ("reads", declared)])),
        ("from", text_datum("caller"))]);
    let (replied, read) = { let reads = reads.clone(); cold(move || carried(&reading, &reads)) };
    assert_eq!(replied, answer, "a call that reads replies what the fold alone answers");
    let sent = object([("arg", verb), ("from", text_datum("caller"))]);
    let (replied, given) = cold(move || carried(&sent, &Datum::Null));
    assert_eq!(replied, answer, "a call that declares no read replies the same");
    [against(&by_itself, &read), against(&by_itself, &given)]
}

#[test]
fn a_carried_dag_fires_the_jets_the_fold_alone_fires_however_large_its_read() {
    let reads = Datum::from_json(&serde_json::from_str(PLAN).expect("the plan fixture is JSON"));
    let whole = dag_against(&reads);
    let half = dag_against(&plan_of(&reads, 38));
    for [short, past] in whole.iter().chain(&half) {
        assert!(short.is_empty(), "a carried call fires every jet the fold alone fires: {short:?}");
        assert!(past.is_empty(), "and none more often: the carrier names its envelope fields by literals: {past:?}");
    }
}
```
