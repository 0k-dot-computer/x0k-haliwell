# first-of: a handler made of handlers, tried in order

```turtle folio:document
implementation:platform\/runtime-first-of a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "first-of, a handler combinator: a handler made of other handlers, its members, in order. An effect reaches the first member; a member that declines it hands it to the next, and any outcome a member gives without declining stands, a value, a failure or a refusal alike. Installing it is partial application, like any handler: the install keeps its interface, operations, declarations and scopes, and its handler becomes the combinator's binding, which names every member. Each result row names the member that gave it, and a result a later member gave records what each member that declined it said. A probe asks the members in order and takes the first that saw the effect happen. first-of(tape, live) is a fork: the tape gives what its recording holds, and from the point the re-run leaves the recording the live handler performs." ;
    x0k:concerns "shared-runtime", "handlers", "fallback", "fork", "replay", "self-modification" ;
    x0k:cites implementation:platform\/runtime,
        implementation:platform\/runtime-tape,
        implementation:platform\/runtime-conformance ;
    x0k:constrainedBy architecture:execution-journal,
        architecture:effect-identity,
        architecture:machine-of-cogs ;
    x0k:implements architecture:core-and-edges ;
    x0k:motivatedBy intent:c46c784d-f50c-95ed-ff7b-15535f1bd72d ;
    folio:tangleCrate "crates/x0k-runtime" ;
    folio:tangleRoot "src/first_of.rs" .
```

`core-and-edges` §5 makes fallback a handler combinator — first-of, chain,
cascade — "so a call that falls back still reaches one installed handler".
This chapter builds the first of those. A **first-of** is a handler made of
other handlers, its **members**, in order. An effect reaches the first
member. A member either gives the effect an outcome or **declines** it, and
a declined effect goes to the next member. Nothing in the machine knows
about it: the cog holds one handle, to the combinator, and the journal
names whichever member gave each result.

Its first use is a fork (`core-and-edges` §7). A tape
(`x0k:implementation/platform/runtime-tape`) plays a recorded journal to a
re-run and refuses every effect from the point the re-run leaves the
recording. Installed as `first-of(tape, live)`, the tape declines those
effects instead of refusing them, and the live handler performs them: the
re-run hears the recording up to that point and the world after it.

## What a first-of does

- **A member that declines hands the effect on**; nothing else does. A
  value, the edge's failure and a refusal a member gives without declining
  all stand: the effect does not reach the next member. Declining is the
  member's own word, never read from the outcome's shape, so a member that
  refuses an effect it is responsible for keeps it refused. The tape
  declines only from its divergence on, which covers an effect past the
  end of its recording; a step it holds but whose recording has no result
  it refuses, and that refusal stands, since the recorded run may have
  performed the step and the tape cannot say.
- **A failure is not a decline.** `model-routing` §17 gives first-of as
  the first candidate that meets the call's requirements; a member that
  declines is one that does not meet them for this effect. A member that
  takes the effect and fails keeps its failure: trying the next member
  after a failure is `chain`, a different combinator.
- **The last member's outcome stands**, declined or not. A first-of with
  nothing after a declining member gives the decliner's own refusal.
- **Every result names the member that gave it.** The result row's binding
  is the member's, never the combinator's. A result a later member gave
  records, beside it, what each member that declined the effect recorded
  when it declined, in order, under `declined`, and the giving member's
  own record, if it has one, under `recorded`. A fork's journal therefore
  shows the hand-off row by row: results bound to the tape up to the fork,
  results bound to the live handler from there, the first of those
  carrying the tape's divergence report.
- **A probe asks the members in order.** The first member that saw the
  effect happen answers; a member that cannot say makes the whole answer
  "cannot say", since that member may have performed it; only when every
  member says the effect did not happen did it not happen. Recovery then
  performs it again, from the first member: a tape that declined it
  declines it again, and the live handler performs it.

### Installing is partial application

A first-of is installed where a single handler would be. The install keeps
everything that says what the cog may do and how its effects are held: its
interface, its operations with their declarations, its argument scopes and
its shapes. Only the handler changes, to the combinator's binding, whose
artifact names every member in order: `first-of(tape:<journal>#<pin>,
Counter)`. The cog's closed procedure binds that, so its pin says which
members answer it, and a fork has a pin of its own, apart from the
recording's and from a tape-only re-run's.

So a fork runs under the same rules as the session it forks. A
world-changing operation keeps its declaration and still waits for its row
to be durable before any member performs it; a member that performs live
is the session's own handler, under the session's own binding, and an
effect it holds for a person's hand is held as the session's would be.
Nothing is added for a fork, and nothing is waived.

## The code

<a name="chunk-first-of-imports"></a><sub>[`src/first_of.rs`](../../crates/x0k-runtime/src/first_of.rs) · `#first-of-imports`</sub>

```rust {#first-of-imports}
//! first-of: a handler made of handlers, tried in order. A member that
//! declines an effect hands it to the next; any other outcome stands
//! (`corpora/x0k/implementation/platform/runtime-first-of.md`).
use std::collections::BTreeMap;

use x0k_runtime_contract::{Binding, Datum, Probed};

use crate::install::{HandlerRef, Install};
```

<a name="chunk-first-of-struct"></a><sub>[`src/first_of.rs`](../../crates/x0k-runtime/src/first_of.rs) · `#first-of-struct`</sub>

```rust {#first-of-struct}
/// A handler combinator: its members, in order. An effect reaches the
/// first; a member that declines it hands it to the next.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct FirstOf {
    pub members: Vec<Binding>,
}

impl FirstOf {
    pub fn new(members: Vec<Binding>) -> FirstOf {
        FirstOf { members }
    }

    /// The combinator as an install binds it: its artifact and its
    /// admission name each member's, in order, and its interface is the
    /// members'.
    pub fn binding(&self) -> Binding {
        let joined = |part: fn(&Binding) -> &str| {
            format!("first-of({})", self.members.iter().map(part).collect::<Vec<_>>().join(", "))
        };
        Binding {
            artifact: joined(|member| member.artifact.as_str()),
            interface: self.members.first().map_or_else(String::new, |member| member.interface.clone()),
            admission: joined(|member| member.admission.as_str()),
        }
    }

    /// Install the combinator for `install`'s interface: the same install,
    /// its handler the combinator.
    pub fn install(&self, install: &Install) -> Install {
        Install { handler: HandlerRef::Edge(self.binding()), ..install.clone() }
    }

    /// The member an effect `member` declined goes to next, if any.
    pub fn after(&self, member: usize) -> Option<&Binding> {
        self.members.get(member + 1)
    }
}
```

What a result a later member gave records beside it, and what a probe of
the combinator finds, are the same for every host, so they live here
rather than in the simulated world.

<a name="chunk-first-of-record"></a><sub>[`src/first_of.rs`](../../crates/x0k-runtime/src/first_of.rs) · `#first-of-record`</sub>

```rust {#first-of-record}
/// What a result a later member gave records beside it: what each member
/// that declined the effect recorded, in order, under `declined`, and the
/// giving member's own record under `recorded`, when it has one.
pub fn handed_on(declined: &[Datum], given: Option<Datum>) -> Datum {
    let mut fields = BTreeMap::from([("declined".to_string(), Datum::List(declined.to_vec()))]);
    if let Some(given) = given {
        fields.insert("recorded".to_string(), given);
    }
    Datum::Map(fields)
}

/// What a probe of the combinator finds, from its members' findings in
/// order: the first that saw the effect happen; else a member that cannot
/// say, which may have performed it; else that it did not happen.
pub fn probed(findings: Vec<Probed>) -> Probed {
    let happened = |found: &Probed| matches!(found, Probed::Happened(_) | Probed::Continued { .. });
    if let Some(found) = findings.iter().find(|found| happened(found)) {
        return found.clone();
    }
    if findings.iter().any(|found| matches!(found, Probed::Unknowable)) {
        return Probed::Unknowable;
    }
    if let Some(found) = findings.iter().find(|found| matches!(found, Probed::AskAgain(_))) {
        return found.clone();
    }
    findings.into_iter().next().unwrap_or(Probed::Unknowable)
}
```

## Tests

A cog counts by one and then by two. Under a first-of whose first member
declines every effect, both counts reach the counter behind it, each
result row bound to the counter and recording the decline; under one whose
first member is a counter, the second counter is never reached. The probe
takes the first member that saw the effect happen, and a member that
cannot say outweighs every "did not happen". The tape's own use, the fork,
is tested with the tape (`x0k:implementation/platform/runtime-tape`).

<a name="chunk-first-of-tests"></a><sub>[`src/first_of.rs`](../../crates/x0k-runtime/src/first_of.rs) · `#first-of-tests`</sub>

```rust {#first-of-tests}
#[cfg(test)]
mod tests {
    use x0k_runtime_contract::{EdgeFailure, EffectResult};
    // Under wasm32 the suite's tests run through wasm-bindgen-test.
    #[cfg(target_arch = "wasm32")]
    use wasm_bindgen_test::wasm_bindgen_test as test;

    use super::*;
    use crate::budget::Budget;
    use crate::ids::{EffectName, Position, Tag};
    use crate::machine::CogSpec;
    use crate::row::{Body, Ended, AttemptResult, ResultBody};
    use crate::sim::{counter_install, Counter, Given, Handler, Script, ScriptFn, ScriptStep, Sim, World};

    fn int(n: u64) -> Datum {
        Datum::Integer(n.into())
    }

    /// Count by one, then by two, and end with the last count.
    fn counts_by_one_then_two(heard: &[Datum]) -> ScriptStep {
        match heard.len() {
            0 => ScriptStep::Call { interface: "Counter", op: "next", arg: int(1) },
            1 => ScriptStep::Call { interface: "Counter", op: "next", arg: int(2) },
            _ => ScriptStep::Finish(heard[1].clone()),
        }
    }

    /// A member that declines every effect, saying so.
    struct Declines;

    impl Handler for Declines {
        fn perform(&mut self, _: &EffectName, _: &Tag, _: &Datum) -> AttemptResult {
            AttemptResult::Failed(EdgeFailure::Refused("not mine".into()))
        }

        fn give(&mut self, effect: &EffectName, attempt: Position, tag: &Tag, arg: &Datum) -> Vec<Given> {
            vec![Given {
                effect: effect.clone(), attempt, outcome: self.perform(effect, tag, arg),
                recorded: Some(Datum::Text("not mine".into())), binding: None, declined: true,
            }]
        }

        fn probe(&mut self, _: &EffectName) -> Probed {
            Probed::NotHappened("it performs nothing".into())
        }

        fn performs(&self) -> BTreeMap<EffectName, u32> {
            BTreeMap::new()
        }
    }

    fn member(artifact: &str) -> Binding {
        Binding { artifact: artifact.into(), interface: "pin:counter".into(), admission: "sim".into() }
    }

    /// Run the counting cog with its counter installed as `first_of`, in
    /// `world`: its result rows and the world.
    fn run(first_of: &FirstOf, world: World) -> (Vec<ResultBody>, Option<Ended>, World) {
        let program: ScriptFn = counts_by_one_then_two;
        let mut sim = Sim::new(Script, [("counts".to_string(), program)].into_iter().collect(), world.first_of(first_of));
        let spec = CogSpec {
            adapter: "script", program: "counts".into(), interpreter: Datum::Null, input: Datum::Null,
            installs: vec![first_of.install(&counter_install(true))], budget: Budget::default(), nonce: "first-of-1".into(),
            contained: false, rests_on_input: false,
        };
        let cog = sim.admit(spec);
        sim.run(None);
        let cog_id = sim.machine.cog_id(cog).expect("admitted").clone();
        let rows = sim.world.store.read(&cog_id);
        let results = rows.iter().filter_map(|recorded| match &recorded.row.body {
            Body::EffResult(result) => Some(result.clone()),
            _ => None,
        }).collect();
        let ended = match rows.last().map(|recorded| &recorded.row.body) {
            Some(Body::Terminal(ended)) => Some(ended.clone()),
            _ => None,
        };
        (results, ended, sim.world)
    }

    #[test]
    fn a_declined_effect_reaches_the_next_member_and_its_row_names_that_member() {
        let first_of = FirstOf::new(vec![member("declines"), member("counter")]);
        assert_eq!(first_of.binding().artifact, "first-of(declines, counter)");
        let install = first_of.install(&counter_install(true));
        assert_eq!((install.ops, install.name), (counter_install(true).ops, "Counter".to_string()), "only the handler changes");
        let world = World::default().handler("declines", Declines, false).handler("counter", Counter::default(), true);
        let (results, ended, world) = run(&first_of, world);
        assert_eq!(ended, Some(Ended::Value(int(3))));
        assert_eq!(world.performs("counter"), 2);
        assert!(world.below_watermark.is_empty(), "no count was performed before its row was durable");
        for result in &results {
            assert_eq!(result.binding.as_ref().map(|binding| binding.artifact.as_str()), Some("counter"));
            assert_eq!(result.recorded, Some(handed_on(&[Datum::Text("not mine".into())], None)));
        }
    }

    #[test]
    fn an_outcome_a_member_gives_without_declining_stands() {
        let first_of = FirstOf::new(vec![member("counter"), member("spare")]);
        let world = World::default().handler("counter", Counter::default(), true).handler("spare", Counter::default(), true);
        let (results, ended, world) = run(&first_of, world);
        assert_eq!(ended, Some(Ended::Value(int(3))));
        assert_eq!((world.performs("counter"), world.performs("spare")), (2, 0), "the spare is never reached");
        assert!(results.iter().all(|result| result.recorded.is_none()), "nothing was handed on");
    }

    #[test]
    fn the_last_members_refusal_stands_even_declined() {
        let first_of = FirstOf::new(vec![member("declines")]);
        let (results, ended, _) = run(&first_of, World::default().handler("declines", Declines, false));
        assert!(matches!(ended, Some(Ended::Faulted(_))), "{ended:?}");
        assert_eq!(results[0].outcome, AttemptResult::Failed(EdgeFailure::Refused("not mine".into())));
    }

    #[test]
    fn a_probe_takes_the_first_member_that_saw_it_happen() {
        let happened = Probed::Happened(EffectResult::of(int(1)));
        let no = || Probed::NotHappened("no".into());
        assert_eq!(probed(vec![no(), happened.clone(), Probed::Unknowable]), happened);
        assert_eq!(probed(vec![no(), Probed::Unknowable]), Probed::Unknowable, "a member that cannot say may have done it");
        assert_eq!(probed(vec![no(), Probed::AskAgain("again".into())]), Probed::AskAgain("again".into()));
        assert_eq!(probed(vec![no(), no()]), no());
    }
}
```

<a name="chunk-first-of-module"></a><sub>[`src/first_of.rs`](../../crates/x0k-runtime/src/first_of.rs) · `#first-of-module` · assembles [first-of-imports](#chunk-first-of-imports) · [first-of-struct](#chunk-first-of-struct) · [first-of-record](#chunk-first-of-record) · [first-of-tests](#chunk-first-of-tests)</sub>

```rust {#first-of-module file="src/first_of.rs"}
<<first-of-imports>>

<<first-of-struct>>

<<first-of-record>>

<<first-of-tests>>
```

## What this does not do yet

The combinator runs in the simulated world, which resolves its binding to
its members. A host outside the simulation (`x0k_runtime_contract`'s
`Dispatcher`) has no first-of yet, nor do chain and cascade, the other two
combinators §5 names. A first-of makes the closed procedure that binds it
re-expressible (`core-and-edges` §7); the machine does not compute that
class yet.
