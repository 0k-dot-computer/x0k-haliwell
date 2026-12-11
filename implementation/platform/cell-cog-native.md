# A match on the native shell, asked as a face asks

```turtle folio:document
implementation:platform\/cell-cog-native a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "A match on the native shell, asked as a face asks." ;
    x0k:concerns "cells", "cogs", "native", "serve", "evolve" ;
    x0k:cites implementation:platform\/cell-cog-match,
        implementation:platform\/runtime-native,
        implementation:platform\/runtime-evolve ;
    x0k:motivatedBy intent:d65aef79-4638-1a4e-57f2-643f7b677115 ;
    folio:tangleCrate "crates/x0k-cell-cog" ;
    folio:tangleRoot "tests/native.rs" .
```

The match's properties are shown on the simulated machine
(`x0k:implementation/platform/cell-cog-match`). This chapter runs the
same cell where cells will run: on the native shell, over a file journal,
asked from outside the machine under ids, as a face asks.

One test, in the order a node would live it. The match is admitted and
two moves are asked under the ids `m1` and `m2`. `m1` asked again is
answered what it was answered. The match is evolved to the rules that
count moves, and the state it then answers carries the count. The shell
is stopped, as a process dies. A second shell over the same directory
opens the cog from its journal: `m1` asked yet again is answered the
same, from the reply in the journal; the state still carries the count,
so the cog opened under the rules it was evolved to; and a third move is
placed. Each shell's announcer heard only the moves made on it.

An evolve on the shell is refused while the cog is still on its way back
to its receive from its last call, so the test asks until it is taken.
Once taken it is made when the program is pinned, and a request asked in
between waits for it: the state asked for right after is answered by the
new rules.

<a name="chunk-native"></a><sub>[`tests/native.rs`](../../crates/x0k-cell-cog/tests/native.rs) · `#native`</sub>

```rust {#native}
//! The match on the native shell, asked from outside under ids.
#![cfg(all(feature = "x0k-checkout", feature = "plan"))]
use std::collections::BTreeMap;
use std::path::{Path, PathBuf};
use std::sync::{Arc, Mutex};
use std::time::Duration;

use x0k_cell_cog::{cell_spec, compiled, declared_by_source, int, match_rules_v2, object, text_datum, CELL};
use x0k_runtime::adapter::Adapter;
use x0k_runtime::budget::Budget;
use x0k_runtime::ids::{CogId, EffectName, InterfacePin, OpName, Position, Tag};
use x0k_runtime::install::{HandlerRef, Install};
use x0k_runtime::row::AttemptResult;
use x0k_runtime_contract::{Binding, Datum, Declaration, EffectCeiling};
use x0k_runtime_native::{held, EdgeHandler, InputClass, MachineJournal, Make, Shell};
use x0k_runtime_plan::{PlanAdapter, PlanProgram};

/// Hears each move announced.
#[derive(Default)]
struct Announced(Mutex<Vec<Datum>>);

impl EdgeHandler for Announced {
    fn perform(&self, _: &EffectName, _: Position, _: &Tag, arg: &Datum) -> AttemptResult {
        self.0.lock().expect("held").push(arg.clone());
        AttemptResult::Returned(Datum::Null)
    }
}

fn moves() -> Install {
    declared_by_source(x0k_plan::signature::SHARED_NAMER, Install {
        interface: InterfacePin(String::new()), name: "Moves".into(),
        ops: [(OpName("announce".into()), Declaration::consequential(EffectCeiling::NonIdempotent, true).expect("consistent"))].into(),
        handler: HandlerRef::Edge(Binding { artifact: "moves".into(), interface: "moves".into(), admission: "test".into() }),
        scopes: Default::default(), shapes: Default::default(),
    })
}

/// A shell over the journal in `dir` that knows the match's rules and the
/// changed ones, its moves heard by the announcer answered. A stopped
/// shell lets go of its journal a moment after it stops.
async fn shell(dir: &Path) -> (Shell, Arc<Announced>) {
    let make: Arc<Make<PlanAdapter>> = Arc::new(|| {
        let v1 = include_str!("../gls/tictactoe.gls");
        let programs: BTreeMap<String, PlanProgram> = [
            (CELL.to_string(), compiled(v1, "Cell.Match")),
            ("rules-v2".to_string(), compiled(&match_rules_v2(v1), "Cell.MatchV2")),
        ].into();
        (PlanAdapter, held(programs))
    });
    std::fs::create_dir_all(dir).expect("a scratch directory");
    let mut store = MachineJournal::open_as(dir.join("journal.x0kj"));
    for _ in 0..200 {
        if store.is_ok() {
            break;
        }
        tokio::time::sleep(Duration::from_millis(10)).await;
        store = MachineJournal::open_as(dir.join("journal.x0kj"));
    }
    let announced = Arc::new(Announced::default());
    let edges = BTreeMap::from([("moves".to_string(), announced.clone() as Arc<dyn EdgeHandler>)]);
    (Shell::start(Arc::new(store.expect("the journal opens")), PlanAdapter.caps(), 1, make, edges), announced)
}

fn verb(entry: &str, body: Datum) -> Datum {
    object([("entry", text_datum(entry)), ("body", body)])
}

fn placing(player: u64, cell: u64) -> Datum {
    object([("cell", int(cell)), ("player", int(player))])
}

fn placed(cells: [u64; 9], winner: u64) -> Datum {
    object([("board", Datum::List(cells.into_iter().map(int).collect())), ("winner", int(winner))])
}

/// Long enough for any ask this test expects answered.
const ANSWERED: Duration = Duration::from_secs(30);

/// The count of moves the state `asked` under `id` answers, when the
/// rules count them.
async fn moves_counted(shell: &Shell, cell: &CogId, id: &str) -> Option<Datum> {
    match shell.input(cell, id, verb("board", object([])), InputClass::Write, ANSWERED).await.ok() {
        Some(Datum::Map(state)) => state.get("moves").cloned(),
        _ => None,
    }
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_match_on_the_native_shell_is_asked_under_ids_evolved_and_opened_again() {
    let dir: PathBuf = std::env::temp_dir().join(format!("x0k-cell-cog-native-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    let first = placed([1, 0, 0, 0, 0, 0, 0, 0, 0], 0);

    let (live, heard) = shell(&dir).await;
    let slot = live.admit(cell_spec(vec![moves()])).await.expect("admitted");
    let cell = live.cog_id(slot).await.expect("the cell's cog");
    assert_eq!(live.input(&cell, "m1", verb("move", placing(1, 0)), InputClass::Write, ANSWERED).await.ok(), Some(first.clone()));
    assert_eq!(live.input(&cell, "m2", verb("move", placing(2, 4)), InputClass::Write, ANSWERED).await.ok(), Some(placed([1, 0, 0, 0, 2, 0, 0, 0, 0], 0)));
    assert_eq!(live.input(&cell, "m1", verb("move", placing(1, 0)), InputClass::Write, ANSWERED).await.ok(), Some(first.clone()), "asked again, answered again");
    let mut counted = None;
    for attempt in 0..50 {
        // The cog may still be on its way back to its receive from the last call.
        if live.evolve(slot, "rules-v2").await.is_err() {
            tokio::time::sleep(Duration::from_millis(5)).await;
            continue;
        }
        counted = moves_counted(&live, &cell, &format!("after-evolve-{attempt}")).await;
        break;
    }
    assert_eq!(counted, Some(int(2)), "the match runs the rules that count moves");
    assert_eq!(heard.0.lock().expect("held").len(), 2);
    live.stop().await;

    let (later, heard) = shell(&dir).await;
    later.open(cell.clone(), Budget::default()).await.expect("the cog opens from its journal");
    assert_eq!(later.input(&cell, "m1", verb("move", placing(1, 0)), InputClass::Write, ANSWERED).await.ok(), Some(first), "answered from the journal");
    assert_eq!(moves_counted(&later, &cell, "after-restart").await, Some(int(2)), "opened under the rules it was evolved to");
    assert_eq!(later.input(&cell, "m3", verb("move", placing(1, 1)), InputClass::Write, ANSWERED).await.ok(), Some(placed([1, 1, 0, 0, 2, 0, 0, 0, 0], 0)));
    assert_eq!(*heard.0.lock().expect("held"), [placing(1, 1)], "the second shell announced only the move made on it");
    later.stop().await;
}

/// The directory of a shell that an earlier build ran a match in and
/// stopped: its journal, what it kept beside it, and the cog's id.
const RECORDED: &str = "tests/fixtures/match-recorded-under-name-and-ops-pins";

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
#[ignore = "records the fixture a later build reopens: run by hand with X0K_RECORD_MATCH naming an empty directory"]
async fn records_the_match_a_later_build_reopens() {
    let dir = PathBuf::from(std::env::var("X0K_RECORD_MATCH").expect("X0K_RECORD_MATCH names the directory to record into"));
    let (live, _) = shell(&dir).await;
    let slot = live.admit(cell_spec(vec![moves()])).await.expect("admitted");
    let cell = live.cog_id(slot).await.expect("the cell's cog");
    assert_eq!(live.input(&cell, "m1", verb("move", placing(1, 0)), InputClass::Write, ANSWERED).await.ok(),
        Some(placed([1, 0, 0, 0, 0, 0, 0, 0, 0], 0)));
    assert_eq!(live.input(&cell, "m2", verb("move", placing(2, 4)), InputClass::Write, ANSWERED).await.ok(),
        Some(placed([1, 0, 0, 0, 2, 0, 0, 0, 0], 0)));
    live.stop().await;
    std::fs::write(dir.join("cog-id"), cell.as_str()).expect("the cog's id is kept");
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn a_match_an_earlier_build_recorded_opens_answers_from_its_journal_and_goes_on() {
    let recorded = Path::new(&std::env::var_os("CARGO_MANIFEST_DIR").expect("cargo sets CARGO_MANIFEST_DIR")).join(RECORDED);
    let dir: PathBuf = std::env::temp_dir().join(format!("x0k-cell-cog-recorded-{}", std::process::id()));
    let _ = std::fs::remove_dir_all(&dir);
    let mut copying = vec![(recorded.clone(), dir.clone())];
    while let Some((from, to)) = copying.pop() {
        std::fs::create_dir_all(&to).expect("the copy's directory");
        for entry in std::fs::read_dir(&from).expect("the directory lists") {
            let entry = entry.expect("an entry");
            if entry.path().is_dir() {
                copying.push((entry.path(), to.join(entry.file_name())));
            } else {
                std::fs::copy(entry.path(), to.join(entry.file_name())).expect("the file copies");
            }
        }
    }
    let cell = CogId::new(std::fs::read_to_string(recorded.join("cog-id")).expect("the recorded cog's id"));
    let rows = |dir: &Path| MachineJournal::read_existing_as(&dir.join("journal.x0kj")).expect("the journal reads").len();
    let before = rows(&recorded);
    assert!(before > 3, "the fixture holds a match's rows: {before}");

    let (later, heard) = shell(&dir).await;
    later.open(cell.clone(), Budget::default()).await.expect("the recorded cog opens from its journal");
    assert_eq!(later.input(&cell, "m1", verb("move", placing(1, 0)), InputClass::Write, ANSWERED).await.ok(),
        Some(placed([1, 0, 0, 0, 0, 0, 0, 0, 0], 0)), "a move it was asked is answered from its journal");
    assert!(heard.0.lock().expect("held").is_empty(), "and nothing it announced is announced again");
    assert_eq!(later.input(&cell, "m3", verb("move", placing(1, 1)), InputClass::Write, ANSWERED).await.ok(),
        Some(placed([1, 1, 0, 0, 2, 0, 0, 0, 0], 0)), "the match goes on under the interfaces it was recorded with");
    assert_eq!(*heard.0.lock().expect("held"), [placing(1, 1)]);
    later.stop().await;
    assert!(rows(&dir) > before, "the new move's rows follow the recorded ones");
}
```
