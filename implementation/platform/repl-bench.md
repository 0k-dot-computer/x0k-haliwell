# The REPL bench: its API

```turtle folio:document
implementation:platform\/repl-bench a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "The API of x0k-repl-session as it stands, area by area: opening sessions, forms and source, the trace and moves, tape, re-run and fork, refusals and narrower grants, keep-this, compositions and the harness, verdicts, the keep rule, the judge and decide, and the harness record. One line for each type and method, naming the chapter that defines it. A change to the API is written here." ;
    x0k:concerns "shared-runtime", "repl", "api" ;
    x0k:motivatedBy intent:d73558a8-ccd1-5266-3087-d9ff7fad1b20 ;
    x0k:cites implementation:platform\/repl-session,
        implementation:platform\/repl-fork,
        implementation:platform\/repl-keep,
        implementation:platform\/composition,
        implementation:platform\/repl-harness,
        implementation:platform\/repl-compile,
        implementation:platform\/repl-self-modification,
        implementation:platform\/repl-record .
```

The crate `x0k-repl-session` (`substrate/crates/platform/x0k-repl-session`)
runs a REPL session as one cog on the simulated machine. Its handle is the
bench, `Bench`: one session, driven one machine step at a time. This page
lists what the crate offers, area by area. Each line says what one type or
method does and names the chapter that defines it; the chapter has the
reasons and the tests. When the API changes, this page changes with it.

The crate has no thread, file or wall clock. It builds for
`wasm32-unknown-unknown`, and its suite runs there in node
(`tools/wasm32-check`).

Chapters, by the short name used below:

- **session**: `x0k:implementation/platform/repl-session` (the loop, forms, the bench)
- **fork**: `x0k:implementation/platform/repl-fork`
- **keep**: `x0k:implementation/platform/repl-keep`
- **composition**: `x0k:implementation/platform/composition`
- **harness**: `x0k:implementation/platform/repl-harness`
- **compile**: `x0k:implementation/platform/repl-compile`
- **verdict**: `x0k:implementation/platform/repl-self-modification`
- **record**: `x0k:implementation/platform/repl-record`

Names are re-exported at the crate root (`x0k_repl_session::Bench`), except
where a module path is given. The machine's own types (`CogId`,
`ClosurePin`, `Status`, `World`, `Crash`, `Row`, `Ended`, `EffectFailure`)
are `x0k_runtime`'s, and `Datum`, `EdgeFailure` and `ArgumentScopes` are
`x0k_runtime_contract`'s. Values are PLAN values, `V`
(`x0k_plan::value::V`). An effect's id is `EffectName { cog_id, first }`
(`x0k_runtime::ids`, re-exported as `bench::EffectName`): the session's cog
and the position of the effect's first `eff` row. It is the same across
every crash.

## Opening sessions

- `SessionSpec { interfaces, nonce, slice }`: what a session is opened
  with: its interfaces, a nonce that tells it from another session with
  the same interfaces, and the PLAN steps a form runs before the machine
  takes its turn (`None` bounds nothing). (session)
- `Interface { name, ops, world_changing, scopes }`: an interface a
  session's forms may perform effects on. (session)
- `Interface::read(name, ops)`: an interface whose operations are
  observations, performed again when a crash lost the result. (session)
- `Interface::world_changing(name, ops)`: an interface whose operations
  change the world: performed only once its `eff` row is durable, and
  probed after a crash. (session)
- `interface.pin() -> Result<InterfacePin, Refused>`: the pin the bench
  installs the interface under, the compiler's pin of `0 name ops`
  (`x0k_plan::signature::interface_pin`). A compiled form that declares the
  interface names it by the same pin. (session)
- `Bench::open(spec) -> Result<Bench, Refused>`: admit a session running
  this crate's loop. Nothing runs until it is stepped. (session)
- `Bench::open_with(spec, loop) -> Result<Bench, Refused>`: admit a session
  whose loop `loop` builds. (session)
- `Bench::reopen_on(spec, loop, &cog_id, store) -> Result<Bench, Refused>`:
  open the session `cog_id` in a later process on `store`, an
  `x0k_runtime::sim::Store` holding the rows a store kept of it
  (`store.take_in(&cog_id, rows)`, each row a `Recorded<ByteRow>`, refused
  by position as `NotTaken` when cut short, not a machine row, misfiled or
  out of place). Once stepped, the machine opens the same cog on them and
  replays them; the sender's forms and the loader's seeds are read from
  the journal. (session; runtime-conformance for `Store::take_in`)
- `trait Loop`: what builds a session's loop from its effect table and its
  loader's handle. A function `fn(&BTreeMap<u64, Tag>, u32) ->
  Result<PlanProgram, Fault>` is one, and so is a harness,
  `&Composition`. (session; harness for `&Composition`)
- `program(effects, load)`: the loop this crate runs, as a `Loop`.
  (session)
- `laws() -> String`: the loop's Plan Assembler text, before its tags and
  loader are numbered. (session)
- `program_of(laws, effects, load)`: a loop built from changed loop text.
  (session)
- `FORMS`, `RESULTS`, `LOAD`, `SESSION`: the ingress channel, the egress
  channel, the loader's install name and the program name an admission
  names. (session)
- `bench.tag(interface, op) -> Option<u64>`: the tag a form performs `op`
  of the interface named `interface` under. Tags count the spec's
  interfaces' operations in order, then the machine's `issue`, `wait`,
  `withdraw` and `check`, then `Reduce.reduce`. (session)
- `bench.handler(artifact, handler, world_changing)`: handle every attempt
  on `artifact` with a fake handler (`x0k_runtime::sim`, for example
  `Counter`) from now on, starting with the attempts and probes a hand
  holds. (session)
- `bench.cog_id() -> &CogId`: the session's cog id, which every effect id
  names. (session)
- `bench.closure() -> Option<ClosurePin>`: the pin of the session's closed
  procedure, as its `admit` row records it. Every result row names it.
  (session)
- `bench.status() -> Option<Status>`: where the session stands, while its
  machine runs. (session)
- `bench.world() -> &World`: the simulated world: the store, the handlers
  and what left through the egress. (session)
- `bench.carried() -> usize`: the commands this machine has carried out,
  the boundaries a crash can fall on. (session)
- `Refused`: why the bench did not do what it was told: `NotHeld(effect)`,
  `Unrepresentable(why)`, `Name(name)`, `Admission(why)`, `Tape(why)`,
  `Harness(CompositionRefused)`, `Unjudged(why)`, `Unsent { position }` (a
  value that arrived on the ingress whose seed the journal does not hold).
  (session)

Handles are fixed by the bench: 0 is the ingress, 1 the egress, the
interfaces follow in the spec's order, and the loader, `x0k.repl.load`,
comes last.

## Forms and source

- `Form { name, reads, kind, declares }`: one form: the name its value is
  bound under, the names it reads, its kind, and what it declared for
  later forms (`Option<V>`), a value of the compiler that compiled it,
  which the session holds with the form and never reads; `None` for a form
  that declared nothing. (session)
- `FormKind::Define(v)`: bind `v`, applied to the values the form reads,
  as written; nothing runs. (session)
- `FormKind::Run(law)`: apply `law` to the values the form reads and run
  what that reduces to: `0 tag arg k` performs an effect, `1 value`
  finishes. (session)
- `Form::define(name, value)`, `Form::run(name, reads, law)`: a definition
  that reads nothing, and a run, each declaring nothing. (session)
- `form.to_value() -> Result<V, FormRefused>`: the form as the value the
  session loads, `Form kind name reads value`, or
  `Declaring declares kind name reads value` when it declares something:
  the loop reads the same four fields under either head, and a form that
  declares nothing has the value and pin it always had. (session)
- `form.to_message() -> Result<(Datum, String, Vec<u8>), FormRefused>`:
  the ingress message, a `plan-seed` reference to the form's pin, with the
  pin and the seed. (session)
- `form::message_of(&value)`: the same for any value. (session)
- `Form::from_message(&message, &seeds)`, `Form::from_value(&value)`: read
  a form back from a message, or from its value, taking its four fields
  apart as the loop does. (session)
- `Form::declares_of(&value) -> Option<V>`: what the form a value is
  declared, read from its head alone, decoding no field. (session)
- `plan_text(text) -> Result<V, FormRefused>`: one PLAN value written as
  Plan Assembler text. (session)
- `FormId`: the id the sender gives a form on the ingress, `form-<n>`.
  (session)
- `FormRefused`: `Unsaved(why)`, `NotAForm(why)`, `Text(why)`. (session)
- `bench.submit(&form) -> Result<FormId, FormRefused>`: send a form. The
  sender keeps it until the session's row for it is durable, and sends it
  again after a crash. (session)
- `bench.submit_value(&value) -> Result<FormId, FormRefused>`: send a
  reference to any value's pin, as a sender writing its own message does.
  A value that is not `Form kind name reads value` faults that one form.
  (session)
- `bench.sent() -> usize`: how many forms have been sent. (session)
- `bench.results() -> Vec<Emitted>`: every result the session sent, in the
  order it left. (session)
- `Emitted { effect, name, came }`: one result: the send's effect, the
  form's name and what it came to. (session)
- `Came::Value(v)`, `Came::Defined`, `Came::Fault(why)`: what a form came
  to. `came.same(&other)` compares two, values by `val_eq`. (session)
- `bench.namespace() -> BTreeMap<String, V>`: the bindings, folded from the
  journal. The bench never stores them. (session)
- `bench.namespace_before(position)`: the bindings as they stood before the
  journal row at `position`. (session)
- `trait Compiler`: `compile(&mut self, source, &Bindings) ->
  Result<Compiled, CompileRefused>`, a compiler the session's front end is
  handed. (compile)
- `Bindings { names, signature, declarations }`: what a form is compiled
  against: the names the session binds or will bind once the forms already
  sent are heard, its signature, and what each form sent declared
  (`Vec<V>`, each a `Form::declares`, oldest first). (compile)
- `Compiled { form, signature }`: a compiled form, carrying what it
  declares in `form.declares`, and the signature it is written against.
  (compile)
- `CompileRefused`: `Seed(why)`, `NotAForm(why)`, `Refused(why)`, the last
  in the compiler's own words, which say where: line, column and what is
  wrong, such as an unbound name. (compile)
- `bench.bindings() -> Bindings`: what a form sent now is compiled
  against, its declarations read from the forms the session holds, so a
  session reopened, re-run or forked hands back the same. (compile)
- `bench.submit_source(&mut compiler, source) -> Result<FormId,
  SourceRefused>`: compile and send. Nothing is sent when the compiler
  refuses, or when the form numbers an operation otherwise than the
  session. (compile)
- `SourceRefused`: `Compile(CompileRefused)`, `Signature { tag, form,
  session }` (the tag's interface and operation in the form and in the
  session, compared by name), `Form(FormRefused)`. (compile)
- `Gallowglass::new(seed_text) -> Result<Gallowglass, CompileRefused>`: the
  Gallowglass compiler, loaded once from `Compiler.plan`'s text on an
  evaluator of its own. (compile)
- `gallowglass.declare(declarations) -> Result<(), CompileRefused>`:
  standing declarations, set once on this compiler with no form: the types
  and external items they declare stand for every later form of every
  session it compiles for, compiled here and never again. Refused
  (`NotAForm`) when they bind a name, declare an interface, or declare no
  type and no external item. (compile)
- `gallowglass.compiles() -> u64`: the module compiles run, one a form,
  one each set of standing declarations, and one each set of a session's
  declarations this compiler had not seen. (compile)

A Gallowglass form is declarations, then one binding at the start of a
line: `let name = expr` is a definition, `name <- computation` is a run.
The session's interfaces are declared for it, and its operations are
called by their own names. Session names the form mentions become its
reads. The types and external items a form declares stand for later
forms of its session: a later form builds and matches their constructors,
writes record syntax for their record types (`{ x = 1, y = 2 }`, a record
pattern, a record update) and calls their items without declaring them, and a name declared again
shadows the older one, name by name. The declarations are the session's
state: a form carries their text, the journal holds it with the form, and
any `Gallowglass` handed the session's bindings compiles a later form to
the same pin. Two sessions on one compiler never see each other's.
(compile)

A form's fault is its result; the session keeps its bindings and receives
the next form. The fault texts are: `<read> is not bound`,
`its form does not load: ...`,
`its value is not Form kind name reads value` (with `: <why>` when a
field is not the machine's data), `an effect failed: ...`,
`the form performed a tag it does not declare`,
`the form stopped at neither 0 tag arg k nor 1 value`,
`the evaluator refused its reduction: ...` and
`its value is not a machine value: ...`. (session)

## The trace and moves

- `bench.step() -> Option<Vec<Move>>`: one machine step, as moves. `None`
  when the machine is idle or down. (session)
- `bench.run() -> Vec<Move>`: step until idle: waiting on the ingress, on a
  hand, or ended. (session)
- `Move`: one thing a step did, for a figure to draw. (session)
  - `Appended { position, row }`: a row reached the journal.
  - `Durable { upto }`: the store made the rows durable up to `upto`.
  - `Raised { effect, ticket, interface, op, arg }`: the program raised an
    effect; its `eff` row was written.
  - `Performed { effect, attempt, by }`: the machine gave an attempt to
    its handler.
  - `Fulfilled { effect, attempt, by, result }`: a handler or a hand gave
    the attempt its result; `by` names who gave it.
  - `Probed { effect, attempt, by }`: recovery put an attempt with no
    result to its probe.
  - `Found { effect, attempt, by, finding }`: the probe's finding.
  - `Delivered { form }`: a form reached the session's receive.
  - `Received { form, position }`: the form's `input` row was written.
  - `Heard { effect, ticket, result, from_record }`: the program heard an
    effect's result; `from_record` when its row was read back at the last
    reopening.
  - `Started`: the session's instance was made from its entry.
  - `Ran { steps }`: the instance ran and stopped, spending these PLAN
    steps.
  - `Emitted(Emitted)`: the session sent a form's result.
  - `Replayed { position, row }`: a reopened session made a recorded
    effect again, and the machine matched it to its row.
  - `Read { rows }`: the journal was read back, this many rows.
  - `Crashed(Crash)`, `Reopened`, `Ended(Ended)`.
- `bench.pending() -> Vec<Pending>`: effects with no final result yet, in
  journal order, each followed by the probe of it a hand holds. (session)
- `Pending { kind, effect, ticket, interface, op, arg, by, held }`: one
  such; `held` when a hand holds it now. (session)
- `Kind::Effect`, `Kind::Probe { attempt }`: what a pending item waits
  for: the effect's result, or word of whether the attempt happened.
  (session)
- `By::Hand`, `By::Handler(artifact)`, `By::Machine(kind)`,
  `By::FirstOf(members)`: who gives an attempt its result. (session)
- `bench.fulfil(&effect, Ok(v) | Err(EdgeFailure)) -> Result<(), Refused>`:
  give a held effect its result. (session)
- `bench.report(&effect, finding) -> Result<(), Refused>`: say what the
  world shows of a held probe. (session)
- `Finding::Happened(v)`: recorded with `v` and performed no more.
  `Finding::NotHappened`: performed once more. `Finding::Unknowable`:
  parked. (session)
- `bench.result_order() -> Vec<EffectName>`: effects in the order their
  final results were written, the order a program waiting on all of them
  hears them in. (session)
- `bench.journal() -> Vec<JournalRow>`: every row of the session's
  journal, typed. (session)
- `JournalRow { position, row, durable }`: one row; `row.to_datum()` is
  what is stored. (session)
- `bench.crash(Crash::Process | Crash::Machine) -> Vec<Move>`: crash the
  process or the machine. (session)
- `bench.reopen() -> Vec<Move>`: reopen the session from its journal on a
  fresh machine; its replay then shows as ordinary steps. (session)

## Tape, re-run and fork

- `recorded.rerun(loop) -> Result<Bench, Refused>`: a new session with the
  same interfaces, nonce and slice, its loop built by `loop`, every
  interface bound to the recorded session's tape, and every value the
  recorded session was sent sent to it in order. Nothing reaches the
  world. Pass `program` for an exact re-run. (session; built in fork)
- `recorded.fork(loop) -> Result<Bench, Refused>`: a re-run whose
  interfaces are each bound to first-of(the tape, the interface's own
  handler): results come from the tape up to where the fork leaves the
  recording, and live from there. (fork)
- `bench.forked() -> bool`: whether the session is a fork. (fork)
- `rerun.rerun_of() -> Option<(CogId, ClosurePin)>`: the recorded session
  this one re-runs. (session)
- `rerun.divergence() -> Option<Divergence>`: where the re-run left its
  tape: the first effect that did not match, else the first recorded
  effect it has not made yet. (session)
- `Divergence { step, recorded, new, value }`: the step, the recorded and
  the new effect, each `{interface, pin, op, arg}` or `None`, and the whole
  report as one value. Its text reads `forked at step k: ...` for a fork.
  (session; fork for the text)
- `recorded.compare(&other) -> Comparison`: two sessions' outcomes side by
  side. (session)
- `Comparison { forms, bindings }`: every form's outcome, in the order the
  forms were sent, and every name either session binds at the end.
  `.same()` and `.differences()`. (session)
- `FormOutcome { form, name, recorded, rerun }`, `BindingOutcome { name,
  recorded, rerun }`: one form, one name; each has `.same()`. (session)
- `bench.given_results() -> Vec<GivenResult>`: every final result an effect
  on the session's interfaces was given, in the order written, with who
  gave it. (fork)
- `GivenResult { effect, position, interface, op, giver, result }`: one
  such result. (fork)
- `Giver::Tape { step }`, `Giver::Live(By)`, `Giver::Machine`: the tape,
  one of the session's own handlers or a hand, or the machine refusing the
  effect before any handler. (fork)

A form whose effect the tape refuses faults with
`an effect failed: refused: the re-run left its tape at step N: ...`.

## Refusals and narrower grants

- `interface.within(argument, scopes) -> Interface`: hold the field
  `argument` of every operation's argument within `scopes`. A scope covers
  itself and everything under it past `/`. (session)
- `interface.scopes: ArgumentScopes`: the grant's scopes, keyed by
  `/service/<interface pin>`. Narrower scopes for a re-run are spelled the
  same way. (session)
- `recorded.rerun_within(loop, &scopes)`, `recorded.fork_within(loop,
  &scopes)`: a re-run or fork whose interfaces' scopes are narrowed by
  `scopes`. The machine refuses what the narrower grant does not hold
  before the tape or a live handler hears of it. (session; fork)
- `rerun.refusals() -> Vec<RefusedStep>`: the recorded steps the re-run made
  that the machine refused before any handler, in the order made.
  (session)
- `RefusedStep { step, recorded, refused, value }`: the step, the effect as
  recorded, the refusal `{rule, op, argument, value}`, and the whole as one
  value. (session)

A refused form faults with
`an effect failed: the machine refused it: read gives path "mail/inbox", outside every scope the grant holds for path`.
A refused step does not make a divergence.

## Keep-this

- `bench.signature() -> Signature`: the tag table the session's forms are
  written against: every interface a form may call, in tag order, each by
  its pin. (keep)
- `bench.keep(&form_id, insist) -> Result<Kept, KeepRefused>`: distil a
  run the session finished into a composition node. Observations become
  pinned inputs; every other interface the run called becomes a
  requirement, or its installed handler for names in `insist`. (keep)
- `Kept { node, signature, session, form, name, value }`: the node, the
  signature its tags are numbered by, where it came from, and the value
  the form came to. (keep)
- `kept.form() -> Result<Form, KeepRefused>`: the node closed as a run
  form that reads nothing: each observation is given its recorded result,
  and every other effect reaches the session it runs on. Submit it on a
  session with the same signature. (keep)
- `KeepRefused`: `NoSuchForm`, `NotAForm`, `NotARun`, `Faulted { form,
  why }`, `Unfinished`, `Unbound`, `NotCalled`, `Unsigned { interface, op
  }`, `NotPinned`, `Unrepresentable`. (keep)

## Compositions and the harness

- `Node { procedure, inputs, interfaces }`: a procedure applied to a
  binding for each input and each interface it calls. `node.value()`,
  `node.pin()`, `node.procedure_pin()`. (composition)
- `Input::Read { name, binding }`, `Input::Observed { interface, op, arg,
  binding }`: a value the procedure reads by name, or an observation and
  its recorded result. (composition)
- `InterfaceBinding { interface, name, binding }`: an interface a node
  calls, by its pin, and what it is bound to. (composition)
- `Binding`: `Value(v)` (0), `Pinned(v)` (1), `From { node, output }` (2;
  output 0 is the node's whole value, `k + 1` its item `k`), `Param(name)`
  (3), `Requirement(interface pin)` (4), `Handler(descriptor)` (5). The
  numbers are the constructor tags of `binding.value()`. (composition)
- `Composition { params, nodes, outputs, transitions }`, with `Named {
  name, node }`, `Output { name, binding }` and `Transition { node, class,
  to, context }`, whose `Context` is `Fresh` (0, the default), `Keep` (1)
  or `Compact` (2). `composition.value()`, `composition.pin()`,
  `composition.node(name)`. (composition)
- `Edit`: `Set { node, input, binding }` (0), `Rewire { node, input, from,
  output }` (1), `Insert { name, node }` (2), `Remove { name }` (3), `Swap {
  node, procedure }` (4). `edit.value()`, `edit.pin()`. (composition)
- `composition.apply(&edit) -> Result<Composition, CompositionRefused>`: the
  composition the edit makes; the old one is untouched. (composition)
- `Composition::from_value(&v)`, `Node::from_value(&v)`,
  `Binding::from_value(&v)`, `Edit::from_value(&v)`: read one back from
  its value, with the same pin. An interface's name, which the value
  leaves out, comes from its handler's `route`, else its pin. A value of
  another shape is `CompositionRefused::Malformed(why)`. (composition)
- `composition.order()`: the order the walker runs the nodes in.
  (composition)
- `composition.procedure(&signature)`, `composition.procedure_pin(&signature)`:
  the composition as a procedure with a pin, on a session with that
  signature. (composition)
- `composition.form(name, &signature) -> Result<Form, CompositionRefused>`:
  the composition as a run form reading its params. It comes to `1`
  applied to the list of its outputs. (composition)
- `CompositionRefused`: `NoSuchNode`, `NoSuchInput`, `NotAFrom`,
  `NameTaken`, `Dangling { node, by }`, `NoProducer`, `NoSuchParam`,
  `Unresolved`, `Waiting(names)`, `Unsigned`, `Unrepresentable`,
  `Malformed`. (composition)
- `bench.harness() -> &Composition`: the harness the next session opens
  from: one node, `LOOP` (`"loop"`), the loop law with each interface bound
  to its installed handler's descriptor. (harness)
- `bench.swap_loop(loop) -> Result<Edit, Refused>`: the edit that swaps the
  harness's loop for the one `loop` builds. (harness)
- `bench.keep_change(&edit) -> Result<Change, Refused>`: apply the edit to
  the harness and record it. The running session keeps its closed
  procedure. (harness)
- `bench.changes() -> &[Change]`: the changes kept since the session was
  admitted. (harness)
- `Change { edit, edit_pin, before, after, judgement }`: a kept change,
  with the harness's pin before and after it, and the judgement that kept
  it (`None` for `keep_change` by hand). (harness)

The walker raises no effect of its own: a composition's journal holds
exactly its nodes' effects. Transitions are carried and pinned, not
walked.

## Verdicts, the keep rule and decide

- `comparison.value() -> V`: the comparison as the PLAN value a verdict
  procedure reads. (verdict)
- `Expectation::Same`, `Expectation::CarriesOnPast(name)`,
  `Expectation::DiffersOnlyIn(names)`: what a change is expected to do to
  one recorded session. `expectation.value()`. (verdict)
- `VerdictProcedure::standard()`: the verdict law the chapter writes.
  `VerdictProcedure::of(law)`: another. `procedure.procedure()`,
  `procedure.pin()`. (verdict)
- `procedure.judge(&comparison, &expectation) -> Result<Verdict,
  VerdictRefused>`: the verdict on one recorded session beside its re-run,
  reduced in Rust. (verdict)
- `Verdict { keep, reasons, value, procedure }`: keep or discard, one
  reason a check, the verdict as machine data `{verdict, reasons}`, and the
  pin of the procedure that gave it. `Verdict::read(value, procedure)`
  reads one from its value. (verdict)
- `Reason { check, name, form, held }`: one check (`same`, `may differ`,
  `carries on`, `gets a value` or `names a form`), the form or binding it
  checked, and whether it held. Keep holds when every reason held.
  (verdict)
- `KeepRule::standard()`: the keep rule the chapter writes, keep when
  there is at least one verdict and every verdict is keep.
  `KeepRule::of(law)`: another, a law from a verdict procedure and a list
  of `0 comparison expectation` to `{verdict, sessions}`.
  `rule.procedure()`, `rule.pin()`. (verdict)
- `Judge::open(nonce, &harness, store) -> Result<Judge, JudgeRefused>`:
  the judge, a session with no interfaces on which judging runs, holding
  `harness` and keeping its journal in `store`, any `JournalStore<Row =
  ByteRow>`. It defines the harness as the form `HARNESS` (`"harness"`).
  `judge.bench()` is its session. (verdict)
- `Judge::reopen(&judge_cog_id, store) -> Result<Judge, JudgeRefused>`:
  the judge reopened in a later process on the journal it kept in `store`:
  the same cog, its rows replayed by the machine, holding the harness and
  the changes they fold to, and going on appending to `store`, first the
  rows the replay made past the last one stored, before it returns. A
  store with no row of the judge is `NoHarness`. (record)
- `judge.judge(&edit, &cases, &procedure, &rule) -> Result<Judgement,
  JudgeRefused>`: judge `edit` to the judge's harness over `cases`, each
  `(Comparison, Expectation)`: the edit defined as the form `EDIT`
  (`"edit"`), then one run form, `JUDGEMENT` (`"judgement"`), whose
  result's `eff` row names every pin below. A judgement of keep moves the
  judge's harness. (verdict)
- `judge.harness() -> &Composition`, `judge.changes() -> &[Change]`: the
  harness the next change is judged against, and the changes kept, each
  with its judgement. (verdict)
- `Judgement { keep, sessions, value, rule, procedure, edit, before, after,
  effect }`: the rule's keep or discard, each recording's verdict in the
  order given, the judgement as machine data, the pins of the rule, the
  verdict procedure, the edit and the harness before and after it, and the
  send that journalled it. `Judgement::read(value, effect)`. (verdict)
- `bench.decide(&edit, &judgement) -> Result<Decision, Refused>`: keep the
  change when its judgement is keep. A judgement of another edit, or of
  another harness than the bench's, is `Refused::Unjudged(why)`. (verdict)
- `Decision::Kept(Change)`, `Decision::Discarded`. (verdict)
- `VerdictRefused`: `Unrepresentable(why)`, `NotAVerdict(why)`. (verdict)
- `JudgeRefused`: `Verdict(VerdictRefused)`, `Bench(Refused)`,
  `Form(FormRefused)`, `Composition(CompositionRefused)`, `Faulted(why)`,
  `Journal(x0k_journal::Error)`, `Stored(NotTaken)` (a stored row the
  simulated store does not take in), `Unopened(Option<Status>)` (the
  machine did not open the judge on its rows: `Refused(Forged(..))` for
  rows not this cog's, `Refused(Diverged { at })` for a row the loop does
  not make again), `Unfollowed { position }` (a judgement of keep the
  machine replays but whose pins are not the record's harness and edit:
  the pins are text the judging form carries), `NoHarness`. (verdict)

To try a change: record sessions under one harness, open a judge with
`Judge::open(nonce, first.harness(), store)`, make the edit with
`first.swap_loop(..)`, apply it to `first.harness()`, fork each recording
under the candidate, pair `rec.compare(&fork)` with its expectation, judge
the pairs with `judge.judge(&edit, &cases, &procedure, &rule)`, and pass
the judgement to `first.decide(&edit, &judgement)`.

## The harness record

- `HarnessRecord { harness, changes }`: what a judge's journal records:
  the harness a later session opens from, and each change kept to it, in
  order, with its judgement. (record)
- `HarnessRecord::read(&store, &judge_cog_id) -> Result<HarnessRecord,
  JudgeRefused>`: replay a judge's journal from a store on the machine, as
  `Judge::reopen` does, writing nothing, and fold the rows the store
  holds once the machine has accepted them: the harness last defined, with
  the edit of each judgement of keep applied, every pin checked. A row the
  replay makes past the last one stored, such as a judgement sent again
  after a crash cut the journal at a row's end, is not folded;
  `Judge::reopen` on the same store stores it, and the record then holds
  it. It refuses exactly the stores
  `Judge::reopen` refuses, with the same reason: `Stored(..)` for a row
  not taken in, `Unopened(..)` for rows the machine does not open on (a
  verdict rewritten is `Diverged`, a row removed `Forged`), `Unfollowed`
  for a judgement of keep not of the record's harness and edit, `NoHarness`
  for a store with no row of the judge. (record)
- `MemoryJournal`: a `JournalStore<Row = ByteRow>` held in memory, durable
  when an append returns, for as long as it lives; clones share one store.
  Under wasm32 it stands where natively a `FileJournal<ByteRow>` keeps the
  journal in a file. (record)

The judge appends each row its machine made durable to its store, at the
same position and as the machine row's kind and canonical CBOR, and waits
for the store's watermark. In a later process, open the store and go on
with the same judge, `Judge::reopen(&judge_cog_id, store)`, so its lineage
stays one journal; `HarnessRecord::read` it by the judge's cog id to open
sessions with `Bench::open_with(spec, &record.harness)`. A judge opened
afresh with `Judge::open(nonce, &record.harness, store)` is a new cog and
starts a lineage of its own.
