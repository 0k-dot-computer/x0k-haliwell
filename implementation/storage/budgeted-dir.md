# x0k-budgeted-dir: a directory of files kept to a byte budget

```turtle folio:document
implementation:storage\/budgeted-dir a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "x0k-budgeted-dir: the one home for a directory of cache files kept to a byte budget. It counts the directory at open, marks an entry used when it is read, and on an insert past the budget removes the entries used longest ago, never one its caller names as kept." ;
    x0k:concerns "storage", "cache", "eviction", "budget" ;
    x0k:motivatedBy intent:2b37e07d-6699-0864-be4e-862b9c0eb8dc,
        intent:047181a8-20ee-3c09-1999-9e868cec0207 ;
    folio:tangleCrate "crates/x0k-budgeted-dir" ;
    folio:tangleRoot "src/lib.rs" .
```

Several stores keep files in a directory of their own and must not grow
without bound: the surface engine's compiled functions, a profile's built
guests, the plan VM's reduction memo and its snapshots. Each wants the same
thing. The directory holds at most a stated number of bytes, and when it
must give some up, the entries nobody has used for longest go first.

This crate is that mechanism's one home. A caller names the directory, its
budget, which file names are entries, and, where some entries must survive
whatever their age, which ones are kept. Everything else is here: counting,
marking use, writing an entry whole, and sweeping.

Its callers:

- `x0k-surface-host`'s function cache (`<profile>/surface-cache/compiled-functions`),
  128 MiB, every file an entry, nothing kept;
- `x0k-surface-build`'s built guests (`<profile>/surface-cache/<hash>.wasm`),
  512 MiB, kept: every guest a `by-name` link or a mounted generation names.

`x0k-plan` keeps two copies of its own, the reduction memo (`Memo::sweep`)
and the VM server's snapshot store (`evict`). They are the remaining callers
to converge on this home (intent 2b37e07d).

<a name="chunk-manifest"></a><sub>[`Cargo.toml`](../../crates/x0k-budgeted-dir/Cargo.toml) · `#manifest`</sub>

```toml {#manifest file="Cargo.toml"}
[package]
name = "x0k-budgeted-dir"
version = "0.1.0"
edition = { workspace = true }
license = "MIT"
description = "A directory of cache files kept to a byte budget: counted at open, a read marks an entry used, an insert past the budget removes the entries used longest ago, never a kept one."
repository = "https://github.com/0k-dot-computer/x0k-haliwell"
readme = "../../README.md"
keywords = ["haliwell", "wasm", "wasmtime", "capabilities", "sandbox"]

[dependencies]
tracing = { workspace = true }

[dev-dependencies]
# The property test: any sequence of inserts and reads, against a model.
proptest = "1"
tempfile = "3"
```

## What holds

Two claims, both decided by the property test at the end of this chapter
over any sequence of inserts and reads, any entry sizes and any kept set:

- **The budget.** After an insert, the directory's entries hold at most its
  budget, unless the entries a sweep may not remove (the kept ones and the
  one just inserted) hold more on their own; then only those remain.
- **The order.** A sweep removes entries in the order they were last used,
  oldest first. Use is a write or a read through this crate. A sweep stops
  once the rest fit in [`SWEPT_TO_EIGHTHS`] eighths of the budget, so the
  next sweep waits for an eighth of the budget of new entries.

Use is the entry's modification time. That survives the process, so a
directory a former process filled is ordered as it left it, and a reader in
another process marks use the same way. Within one process every mark is a
distinct, later time than the one before ([`use_time`]): a file system's clock
ticks coarser than inserts arrive, and two entries marked in one tick would
otherwise tie.

<a name="chunk-lib"></a><sub>[`src/lib.rs`](../../crates/x0k-budgeted-dir/src/lib.rs) · `#lib` · assembles [dir](#chunk-dir) · [open](#chunk-open) · [read](#chunk-read) · [insert](#chunk-insert) · [sweep](#chunk-sweep) · [use](#chunk-use) · [tests](#chunk-tests)</sub>

```rust {#lib file="src/lib.rs"}
//! A directory of cache files kept to a byte budget: counted at open, a read
//! marks an entry used, and an insert past the budget removes the entries
//! used longest ago, never one the caller keeps.

use std::collections::BTreeSet;
use std::ffi::{OsStr, OsString};
use std::fs;
use std::io::{self, Read};
use std::path::{Path, PathBuf};
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::Mutex;
use std::time::{Duration, SystemTime, UNIX_EPOCH};

<<dir>>

<<open>>

<<read>>

<<insert>>

<<sweep>>

<<use>>

<<tests>>
```

## The directory

The count of what the directory holds is kept in memory: the bytes the last
count found, plus every insert since. An insert that takes it past the
budget sweeps, and the sweep counts again from the directory itself, so an
entry replaced under the same name (counted twice) or one another process
removed only makes a sweep come early. While one insert sweeps, another
insert past the budget leaves the sweep to it.

<a name="chunk-dir"></a><sub>[`src/lib.rs`](../../crates/x0k-budgeted-dir/src/lib.rs) · `#dir`</sub>

```rust {#dir}
/// A sweep that has to remove anything leaves the directory at this many
/// eighths of its budget, so the next one waits for an eighth of the budget
/// of new entries.
pub const SWEPT_TO_EIGHTHS: u64 = 7;

/// The names a sweep may never remove, asked of the directory at each sweep.
type Kept = Box<dyn Fn(&Path) -> BTreeSet<OsString> + Send + Sync>;

/// A directory of entries kept to a byte budget. See the crate docs.
pub struct BudgetedDir {
    dir: PathBuf,
    budget: u64,
    is_entry: fn(&OsStr) -> bool,
    kept: Kept,
    /// The entries' bytes as last counted, plus what was inserted since.
    held: AtomicU64,
    /// Held by the one insert sweeping.
    sweeping: Mutex<()>,
}

impl std::fmt::Debug for BudgetedDir {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.debug_struct("BudgetedDir")
            .field("dir", &self.dir)
            .field("budget", &self.budget)
            .field("held", &self.held())
            .finish_non_exhaustive()
    }
}

/// What a sweep did: how many entries it removed, and the bytes the
/// directory's entries hold after it.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct Swept {
    pub removed: usize,
    pub held: u64,
}
```

## Opening

A caller says which file names are entries. Anything else in the directory
(a subdirectory, a link, a file of another kind the caller keeps beside its
entries) is neither counted nor swept. A staged write, `*.part`, is its
writer's and never an entry, whatever the caller's rule says.

<a name="chunk-open"></a><sub>[`src/lib.rs`](../../crates/x0k-budgeted-dir/src/lib.rs) · `#open`</sub>

```rust {#open}
impl BudgetedDir {
    /// The directory `dir`, created if absent, keeping at most `budget`
    /// bytes of the files whose names `is_entry` accepts. What it already
    /// holds is counted now, so a directory a former process left over the
    /// budget is swept by the next insert.
    pub fn open(dir: impl Into<PathBuf>, budget: u64, is_entry: fn(&OsStr) -> bool) -> io::Result<Self> {
        let dir = dir.into();
        fs::create_dir_all(&dir)?;
        let mut opened = Self {
            dir,
            budget,
            is_entry,
            kept: Box::new(|_| BTreeSet::new()),
            held: AtomicU64::new(0),
            sweeping: Mutex::new(()),
        };
        let held = opened.entries().iter().map(|entry| entry.len).sum();
        *opened.held.get_mut() = held;
        Ok(opened)
    }

    /// Never sweep the entries `kept` names. It is asked at each sweep, given
    /// the directory, and answers file names.
    pub fn keeping(mut self, kept: impl Fn(&Path) -> BTreeSet<OsString> + Send + Sync + 'static) -> Self {
        self.kept = Box::new(kept);
        self
    }

    pub fn dir(&self) -> &Path {
        &self.dir
    }

    pub fn budget(&self) -> u64 {
        self.budget
    }

    /// The entries' bytes as this handle last counted them, plus its inserts since.
    pub fn held(&self) -> u64 {
        self.held.load(Ordering::Relaxed)
    }

    /// Where the entry `name` lives.
    pub fn path(&self, name: &str) -> PathBuf {
        self.dir.join(name)
    }
}
```

## Reading

A read marks its entry used, through the handle it read with.

<a name="chunk-read"></a><sub>[`src/lib.rs`](../../crates/x0k-budgeted-dir/src/lib.rs) · `#read`</sub>

```rust {#read}
impl BudgetedDir {
    /// The bytes of the entry `name`, marked used now; `None` when there is
    /// none or it cannot be read.
    pub fn read(&self, name: &str) -> Option<Vec<u8>> {
        let mut file = fs::File::options().read(true).append(true).open(self.path(name)).ok()?;
        let mut bytes = Vec::new();
        file.read_to_end(&mut bytes).ok()?;
        let _ = file.set_modified(use_time());
        Some(bytes)
    }
}
```

## Inserting

An entry is written at a staged name of this process and call, marked used,
and renamed into place, so a reader in any process sees the whole entry or
none, and two writers of one name each replace it whole. An entry is
inserted whatever its size: one larger than the whole budget stays, alone.
A caller that would rather not store it checks first.

<a name="chunk-insert"></a><sub>[`src/lib.rs`](../../crates/x0k-budgeted-dir/src/lib.rs) · `#insert`</sub>

```rust {#insert}
impl BudgetedDir {
    /// Write `bytes` as the entry `name`, then sweep if the directory is past
    /// its budget. The entry just written is never what the sweep removes.
    pub fn insert(&self, name: &str, bytes: &[u8]) -> io::Result<()> {
        self.place(name, |staged| fs::write(staged, bytes))
    }

    /// [`insert`](Self::insert) the file at `from`, copied, as the entry `name`.
    pub fn insert_copy(&self, name: &str, from: &Path) -> io::Result<()> {
        self.place(name, |staged| fs::copy(from, staged).map(drop))
    }

    fn place(&self, name: &str, write: impl FnOnce(&Path) -> io::Result<()>) -> io::Result<()> {
        static STAGED: AtomicU64 = AtomicU64::new(0);
        let staged = self.dir.join(format!("{name}.{}-{}.part", std::process::id(), STAGED.fetch_add(1, Ordering::Relaxed)));
        let placed = write(&staged).and_then(|()| {
            let file = fs::File::options().append(true).open(&staged)?;
            file.set_modified(use_time())?;
            let len = file.metadata()?.len();
            fs::rename(&staged, self.path(name))?;
            Ok(len)
        });
        let len = match placed {
            Ok(len) => len,
            Err(error) => {
                let _ = fs::remove_file(&staged);
                return Err(error);
            }
        };
        let held = self.held.fetch_add(len, Ordering::Relaxed) + len;
        if held > self.budget {
            if let Ok(_sweeping) = self.sweeping.try_lock() {
                let swept = self.sweep_keeping(Some(OsStr::new(name)));
                self.held.store(swept.held, Ordering::Relaxed);
            }
        }
        Ok(())
    }
}
```

## Sweeping

A sweep lists the entries and counts them. Under the budget, it removes
nothing. Over it, it asks the caller which entries are kept, then removes
the others in the order they were last used until the rest fit in seven
eighths of the budget. An entry another process removed first is skipped.

<a name="chunk-sweep"></a><sub>[`src/lib.rs`](../../crates/x0k-budgeted-dir/src/lib.rs) · `#sweep`</sub>

```rust {#sweep}
/// One entry as a sweep lists it.
struct Entry {
    used: SystemTime,
    len: u64,
    path: PathBuf,
}

impl BudgetedDir {
    /// Sweep now: when the entries hold more than the budget, remove the
    /// ones used longest ago, never a kept one.
    pub fn sweep(&self) -> Swept {
        let _sweeping = self.sweeping.lock().unwrap_or_else(std::sync::PoisonError::into_inner);
        let swept = self.sweep_keeping(None);
        self.held.store(swept.held, Ordering::Relaxed);
        swept
    }

    fn sweep_keeping(&self, inserted: Option<&OsStr>) -> Swept {
        let mut entries = self.entries();
        let mut held: u64 = entries.iter().map(|entry| entry.len).sum();
        if held <= self.budget {
            return Swept { removed: 0, held };
        }
        let mut kept = (self.kept)(&self.dir);
        kept.extend(inserted.map(OsStr::to_os_string));
        let swept_to = self.budget / 8 * SWEPT_TO_EIGHTHS;
        entries.sort_by(|a, b| (a.used, &a.path).cmp(&(b.used, &b.path)));
        let mut removed = 0;
        for entry in entries {
            if held <= swept_to {
                break;
            }
            if entry.path.file_name().is_some_and(|name| kept.contains(name)) {
                continue;
            }
            if fs::remove_file(&entry.path).is_ok() {
                held -= entry.len;
                removed += 1;
            }
        }
        tracing::info!(dir = %self.dir.display(), removed, held, budget = self.budget, "budgeted_dir.swept");
        Swept { removed, held }
    }

    /// Every entry: a regular file whose name the caller's rule accepts and
    /// that is not a staged write.
    fn entries(&self) -> Vec<Entry> {
        let Ok(listing) = fs::read_dir(&self.dir) else { return Vec::new() };
        listing
            .filter_map(Result::ok)
            .filter(|entry| {
                let name = entry.file_name();
                !Path::new(&name).extension().is_some_and(|extension| extension == "part") && (self.is_entry)(&name)
            })
            .filter_map(|entry| {
                let meta = entry.metadata().ok().filter(fs::Metadata::is_file)?;
                Some(Entry { used: meta.modified().ok()?, len: meta.len(), path: entry.path() })
            })
            .collect()
    }
}
```

## Marking use

A caller that reads an entry some other way, or serves it from a path, marks
it used with [`mark_used`].

<a name="chunk-use"></a><sub>[`src/lib.rs`](../../crates/x0k-budgeted-dir/src/lib.rs) · `#use`</sub>

```rust {#use}
/// Mark the file at `path` used now; false when it is gone or cannot be marked.
pub fn mark_used(path: &Path) -> bool {
    fs::File::options().append(true).open(path).and_then(|file| file.set_modified(use_time())).is_ok()
}

/// Now, as a mark of use: never earlier than, and always after, the mark
/// this process made before.
fn use_time() -> SystemTime {
    static LAST: AtomicU64 = AtomicU64::new(0);
    let now = SystemTime::now().duration_since(UNIX_EPOCH).map_or(0, |since| since.as_nanos() as u64);
    let mut last = LAST.load(Ordering::Relaxed);
    loop {
        let next = now.max(last + 1);
        match LAST.compare_exchange_weak(last, next, Ordering::Relaxed, Ordering::Relaxed) {
            Ok(_) => return UNIX_EPOCH + Duration::from_nanos(next),
            Err(seen) => last = seen,
        }
    }
}
```

## What the tests pin

The property test runs a sequence of inserts and reads, with entry sizes
mostly under a quarter of the budget (so a sweep chooses among several) and
sometimes up to all of it, and a kept set drawn per case, against a model: a map
from name to bytes and the time of its last use, swept by the rule above.
After every step the directory's entries are the model's, which pins the
order; after every insert the budget claim is checked on its own, so its
failure reads as the budget's. Two more tests pin what the property does
not reach: a directory found over its budget at open, and files the rule
does not accept.

<a name="chunk-tests"></a><sub>[`src/lib.rs`](../../crates/x0k-budgeted-dir/src/lib.rs) · `#tests`</sub>

```rust {#tests}
#[cfg(test)]
mod tests {
    use super::*;
    use proptest::prelude::*;
    use std::collections::BTreeMap;

    /// Every entry in `dir` by name, with its bytes.
    fn listed(dir: &BudgetedDir) -> BTreeMap<String, u64> {
        dir.entries()
            .into_iter()
            .map(|entry| (entry.path.file_name().unwrap().to_str().unwrap().to_string(), entry.len))
            .collect()
    }

    fn any_name(_: &OsStr) -> bool {
        true
    }

    #[derive(Debug, Clone)]
    enum Step {
        Insert { name: u8, len: u64 },
        Read { name: u8 },
    }

    fn step(budget: u64) -> impl Strategy<Value = Step> {
        let len = prop_oneof![4 => 1..=budget / 4, 1 => 1..=budget];
        prop_oneof![
            2 => (0..8u8, len).prop_map(|(name, len)| Step::Insert { name, len }),
            1 => (0..8u8).prop_map(|name| Step::Read { name }),
        ]
    }

    fn case() -> impl Strategy<Value = (u64, u8, Vec<Step>)> {
        (64..4000u64).prop_flat_map(|budget| (Just(budget), any::<u8>(), proptest::collection::vec(step(budget), 1..60)))
    }

    proptest! {
        #![proptest_config(ProptestConfig::with_cases(128))]

        /// After an insert the entries hold at most the budget, unless the
        /// kept ones and the one just inserted hold more alone; and a sweep
        /// removes the entries used longest ago first.
        #[test]
        fn the_directory_keeps_to_its_budget_and_the_oldest_used_goes_first((budget, kept_bits, steps) in case()) {
            let scratch = tempfile::tempdir().unwrap();
            let kept: BTreeSet<String> = (0..8u8).filter(|n| kept_bits & (1 << n) != 0).map(|n| format!("e{n}")).collect();
            let kept_names: BTreeSet<OsString> = kept.iter().map(OsString::from).collect();
            let dir = BudgetedDir::open(scratch.path(), budget, any_name).unwrap().keeping(move |_| kept_names.clone());
            // The model: name -> (last use, bytes).
            let mut model: BTreeMap<String, (u64, u64)> = BTreeMap::new();
            let mut clock = 0u64;
            for step in steps {
                clock += 1;
                match step {
                    Step::Insert { name, len } => {
                        let name = format!("e{name}");
                        dir.insert(&name, &vec![7; len as usize]).unwrap();
                        model.insert(name.clone(), (clock, len));
                        let mut total: u64 = model.values().map(|(_, len)| len).sum();
                        if total > budget {
                            let mut by_use: Vec<(u64, String, u64)> = model.iter().map(|(n, (used, len))| (*used, n.clone(), *len)).collect();
                            by_use.sort();
                            for (_, victim, len) in by_use {
                                if total <= budget / 8 * SWEPT_TO_EIGHTHS {
                                    break;
                                }
                                if victim != name && !kept.contains(&victim) {
                                    model.remove(&victim);
                                    total -= len;
                                }
                            }
                        }
                        let held: u64 = listed(&dir).values().sum();
                        let protected: u64 = listed(&dir).iter().filter(|(n, _)| **n == name || kept.contains(*n)).map(|(_, len)| len).sum();
                        prop_assert!(held <= budget.max(protected), "{held} bytes held over a budget of {budget} ({protected} protected)");
                    }
                    Step::Read { name } => {
                        let name = format!("e{name}");
                        let read = dir.read(&name);
                        prop_assert_eq!(read.as_ref().map(|bytes| bytes.len() as u64), model.get(&name).map(|(_, len)| *len));
                        if let Some(entry) = model.get_mut(&name) {
                            entry.0 = clock;
                        }
                    }
                }
                let expected: BTreeMap<String, u64> = model.iter().map(|(n, (_, len))| (n.clone(), *len)).collect();
                prop_assert_eq!(listed(&dir), expected);
            }
        }
    }

    /// A directory a former process left over the budget is brought under it
    /// by the next insert: the directory is counted at open.
    #[test]
    fn a_directory_opened_over_its_budget_is_brought_under_it_by_the_next_insert() {
        let scratch = tempfile::tempdir().unwrap();
        for k in 0..20 {
            fs::write(scratch.path().join(format!("left-{k}")), vec![3; 1000]).unwrap();
        }
        let dir = BudgetedDir::open(scratch.path(), 10_000, any_name).unwrap();
        assert_eq!(dir.held(), 20_000, "counted at open");
        dir.insert("new", &[1; 1000]).unwrap();
        let held: u64 = listed(&dir).values().sum();
        assert!(held <= 10_000, "the directory still holds {held} bytes");
    }

    /// Only the names the rule accepts are counted and swept: a staged
    /// write, another kind of file and a subdirectory stay as they are.
    #[test]
    fn what_the_rule_does_not_name_is_neither_counted_nor_swept() {
        fn wasm(name: &OsStr) -> bool {
            Path::new(name).extension().is_some_and(|extension| extension == "wasm")
        }
        let scratch = tempfile::tempdir().unwrap();
        fs::write(scratch.path().join("a.wasm.1-0.part"), vec![0; 5000]).unwrap();
        fs::write(scratch.path().join("b.seed"), vec![0; 5000]).unwrap();
        fs::create_dir(scratch.path().join("by-name")).unwrap();
        let dir = BudgetedDir::open(scratch.path(), 2000, wasm).unwrap();
        assert_eq!(dir.held(), 0);
        for k in 0..5 {
            dir.insert(&format!("{k}.wasm"), &[1; 1000]).unwrap();
        }
        assert!(scratch.path().join("a.wasm.1-0.part").exists() && scratch.path().join("b.seed").exists());
        assert!(scratch.path().join("by-name").is_dir());
        assert!(listed(&dir).values().sum::<u64>() <= 2000);
    }
}
```
