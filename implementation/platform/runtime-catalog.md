# A catalog of shipped modules

```turtle folio:document
implementation:platform\/runtime-catalog a x0k:Implementation ;
    x0k:status "draft" ;
    x0k:summary "x0k-runtime-native's catalog: every module the repository ships by a stable name, as source a host compiles, a seed built with the repository, or a seed this build carries in its bytes with the pin they hash to. It compiles nothing. A carried seed reads with no checkout: Catalog::in_build is the catalog of a node that has none, and keeps the carried bytes in a shell's seeds under the pin the list records, refusing bytes that hash to another." ;
    x0k:concerns "shared-runtime", "embedding", "native" ;
    x0k:cites implementation:platform\/runtime-native,
        implementation:platform\/repl-compile,
        implementation:platform\/walker ;
    x0k:motivatedBy intent:981f82e5-2148-208c-5bf5-a54c231f14b2,
        intent:91b63cfe-d839-87a0-e903-de60297a84fc ;
    folio:tangleCrate "crates/x0k-runtime-native" ;
    folio:tangleRoot "src/catalog.rs" .
```


A form that uses a module the repository ships names it, and is compiled
against the module's text: the REPL's compiler reads the module's
declarations from that text, compiles it once, and puts the pin of what it
compiled in the form, where the session's record keeps it
(`x0k:implementation/platform/repl-compile`). A replay reads the form's
seed, which already carries what it linked, and needs no module's source
again; the pin is the record of which version the form used. So the
catalog resolves a name to text and keeps a seed under its pin; it compiles
nothing, because two compiles of one module would have to agree, and one is
the compiler's.

A Gallowglass module a form, a program or a cell `use`s by name
(`Core.Nat`, `Core.Read`) is not listed here: every host finds it under the
self-host's one list of roots (`x0k:implementation/plan-vm/self-host`,
`find_module`, `module_closure`), so no host keeps a list of its own.

Every other shipped module has a stable name, short and relative to the
repository: `cells/intent/fold`, `cells/repl/cog/cell`. The
names come from the list below, not from a scan, so moving a file never
renames a module: the list says where each one is. A module is `source`,
Gallowglass text a host compiles; `seed`, a seed built when the repository
was, such as a cell's program under `programs/by-name`; or `carried`, a
seed this build carries in its bytes, listed with the pin they hash to.

A carried seed is what a node with no checkout runs: the walker every walk
runs is one, `walkers/Servitor.Walker` (`x0k:implementation/platform/walker`,
"The pinned seed"), and the builder of every named Call step's argument is
another, `steps/Walk.CallArgument`. The bodies the steps of `Walk.Loop` and
`Walk.Plan` load are carried too, one seed to a body under
`bodies/<module>.<body>`: the loop's start and tally, and the plan's open
and turn answer readers and its declared, answered, ending, ended,
arrived and misfits steps' bodies
(`x0k:implementation/platform/walk-pinned`, "The shipped bodies"). The
two functions a host applies to walk an intent's units are carried as
`plans/Walk.IntentPlan.units_planned` and
`plans/Walk.IntentPlan.units_walked`
(`x0k:implementation/platform/walk-intent-plan`, "What a host applies").
Each pin is recorded beside its path, so a rebuilt seed reaches a host only as
a new pin in a reviewed list.

- `Catalog::source(name)` is a source module's path and text.
- `Catalog::keep(name, seed, seeds)` keeps the seed a host made of the
  module in the shell's seeds and answers its pin.
- `Catalog::built(name, seeds)` keeps a built module's seed and answers
  its pin, the BLAKE3 of the bytes as built: what a load of that pin checks.
  A built seed's encoding is the builder's, so another encoding of the same
  value has another pin; the catalog serves the artifact the list names.
  A carried seed's bytes come from the build, and are kept only when they
  hash to the pin the list records.
- `Catalog::carried(name)` is a carried module's bytes, refused unless
  they hash to its recorded pin: what a host loads a carried module from
  when it keeps no seeds, as a Call step's builder of named slots is
  (`x0k:implementation/platform/walk-call-slots`).
- `Catalog::in_build()` is the catalog with no checkout: its carried seeds
  read, and every other module is refused as needing one.

A name not on the list, a path that does not read, and a source asked for
as a seed or the other way round are refused, each by name.

The list is data, one module to a line, read by the catalog as this
build carries it:

<a name="chunk-shipped-modules"></a><sub>[`shipped-modules.txt`](../../crates/x0k-runtime-native/shipped-modules.txt) · `#shipped-modules`</sub>

```text {#shipped-modules file="shipped-modules.txt"}
cells/calendar/calendar-writes source substrate/cells/calendar/gls/calendar-writes.gls
cells/calendar/cancel-sweep source substrate/cells/calendar/gls/cancel-sweep.gls
cells/calendar/echo-suppression source substrate/cells/calendar/gls/echo-suppression.gls
cells/calendar/fold source substrate/cells/calendar/gls/fold.gls
cells/doc-author/fold source substrate/cells/doc-author/gls/fold.gls
cells/document/fold source substrate/cells/document/gls/fold.gls
cells/email/fold source substrate/cells/email/gls/fold.gls
cells/email/rules source substrate/cells/email/gls/rules.gls
cells/intent/fold source substrate/cells/intent/gls/fold.gls
cells/mattress-world/fold source substrate/cells/mattress-world/gls/fold.gls
cells/mattress-world/gate source substrate/cells/mattress-world/gls/gate.gls
cells/prioritization/fold source substrate/cells/prioritization/gls/fold.gls
cells/repl/fold source substrate/cells/repl/gls/fold.gls
cells/sci/fold source substrate/cells/sci/gls/fold.gls
cells/sci/house-rules source substrate/cells/sci/gls/house-rules.gls
cells/sci/judgment source substrate/cells/sci/gls/judgment.gls
cells/sci/listings source substrate/cells/sci/gls/listings.gls
cells/sci/mail source substrate/cells/sci/gls/mail.gls
cells/servitor/fold source substrate/cells/servitor/gls/fold.gls
cells/settlement/fold source substrate/cells/settlement/gls/fold.gls
cells/thoughthook/fold source substrate/cells/thoughthook/gls/fold.gls
cells/triage/fold source substrate/cells/triage/gls/fold.gls
cells/world/fold source substrate/cells/world/gls/fold.gls
cells/repl/cog/cell source substrate/cells/repl/cog/cell.gls
cells/calendar/seed/calendar seed substrate/cells/calendar/programs/by-name/calendar.seed
cells/doc-author/seed/doc-author seed substrate/cells/doc-author/programs/by-name/doc-author.seed
cells/document/seed/document seed substrate/cells/document/programs/by-name/document.seed
cells/email/seed/email seed substrate/cells/email/programs/by-name/email.seed
cells/intent/seed/intent seed substrate/cells/intent/programs/by-name/intent.seed
cells/mattress-world/seed/mattress-world-gate seed substrate/cells/mattress-world/programs/by-name/mattress-world-gate.seed
cells/mattress-world/seed/mattress-world seed substrate/cells/mattress-world/programs/by-name/mattress-world.seed
cells/repl/seed/repl seed substrate/cells/repl/programs/by-name/repl.seed
cells/sci/seed/sci seed substrate/cells/sci/programs/by-name/sci.seed
cells/sci/seed/settlement seed substrate/cells/sci/programs/by-name/settlement.seed
cells/servitor/seed/claim-inference seed substrate/cells/servitor/programs/by-name/claim-inference.seed
cells/servitor/seed/servitor seed substrate/cells/servitor/programs/by-name/servitor.seed
cells/settlement/seed/settlement seed substrate/cells/settlement/programs/by-name/settlement.seed
cells/thoughthook/seed/thoughthook seed substrate/cells/thoughthook/programs/by-name/thoughthook.seed
cells/triage/seed/claim-inference seed substrate/cells/triage/programs/by-name/claim-inference.seed
cells/triage/seed/settlement seed substrate/cells/triage/programs/by-name/settlement.seed
cells/triage/seed/triage seed substrate/cells/triage/programs/by-name/triage.seed
cells/world/seed/world seed substrate/cells/world/programs/by-name/world.seed
walkers/Servitor.Walker carried substrate/crates/platform/x0k-runtime-native/seeds/walker.seed bc7473f15a087d0d2ffb0d8a572f933eb6749cc6b210df07253c145e0974d865
steps/Walk.CallArgument carried substrate/crates/platform/x0k-runtime-native/seeds/call-argument.seed 1d1e7845ee8e1d603423dfc35302bca65259cbe57b0c8b831638e9b948bd76aa
bodies/Walk.Loop.loop_start carried substrate/crates/platform/x0k-runtime-native/seeds/loop-start.seed 7eeab3e03ace891fd086d21614831e1e4c222f6d34aa1ca8a4e3fdfe4ac15cb4
bodies/Walk.Loop.loop_tally carried substrate/crates/platform/x0k-runtime-native/seeds/loop-tally.seed 7426b30b11c9b717e66f25f0c2d61079b51511a3b8dbda6aeef8f4c8ad6374bf
bodies/Walk.Plan.plan_opened carried substrate/crates/platform/x0k-runtime-native/seeds/plan-opened.seed afa3a7e9f6f41596a6e94179fa392c5e77ce49cc194db3b72be214ac49bc6723
bodies/Walk.Plan.plan_read carried substrate/crates/platform/x0k-runtime-native/seeds/plan-read.seed 63f0e7452f8b2e0c467a9f65bc9916fb6f7e709270186b09fc3efa5edcc1d285
bodies/Walk.Plan.plan_declared carried substrate/crates/platform/x0k-runtime-native/seeds/plan-declared.seed 6538cc46aecb3b499adf08368790746685675aea0da2d97b1edee89592e5d45e
bodies/Walk.Plan.plan_answered carried substrate/crates/platform/x0k-runtime-native/seeds/plan-answered.seed 6aafa6b9736e6d02a68a6e5776fd81e371fda73a2a045282e3fcba1aafcc7623
bodies/Walk.Plan.plan_ending carried substrate/crates/platform/x0k-runtime-native/seeds/plan-ending.seed 62f538919e6e990cd5302ba33d3b696eb23925176600c9912a7b39ea09d0aee4
bodies/Walk.Plan.plan_ended carried substrate/crates/platform/x0k-runtime-native/seeds/plan-ended.seed eb7a640393e72f66dac5182baf71e1faed648903463d0d7c3a1d06133c44c869
bodies/Walk.Plan.plan_arrived carried substrate/crates/platform/x0k-runtime-native/seeds/plan-arrived.seed d23f604d443f143cf3fb7b046bea3d7f6f3c7d35dfa2a39d21378fa3ab55e030
bodies/Walk.Plan.plan_misfits carried substrate/crates/platform/x0k-runtime-native/seeds/plan-misfits.seed e11d55affd7ec3578c01a661451a5e763e4c91e92cf334c203f227266e031485
bodies/Walk.Plan.plan_acquire carried substrate/crates/platform/x0k-runtime-native/seeds/plan-acquire.seed d6e31740a15d2311d9c691288c9268e69289118ee83132ab9169624bbf9dfa34
bodies/Walk.Plan.plan_session carried substrate/crates/platform/x0k-runtime-native/seeds/plan-session.seed dbc7f72280399e73825b8d06964a40fc28b75ddd858e7add233473951d69c66b
bodies/Walk.Plan.plan_boundary carried substrate/crates/platform/x0k-runtime-native/seeds/plan-boundary.seed 6a4e492adb2a66b713c71ac61fdab05aa958398d170a855c09756bbdfa8880fb
bodies/Walk.Plan.plan_handoff carried substrate/crates/platform/x0k-runtime-native/seeds/plan-handoff.seed ff54afb9e59cd89197709d664bcaa9b6735bf4283c185501a5d25565d8a31dae
plans/Walk.IntentPlan.units_planned carried substrate/crates/platform/x0k-runtime-native/seeds/units-planned.seed 9098a614a1acda05c691556b077815506e75a3d026ccdeadbc473917bdc2ec87
plans/Walk.IntentPlan.units_walked carried substrate/crates/platform/x0k-runtime-native/seeds/units-walked.seed 72bc47c68740211f0719c6f0d1aaea7e0c5e8f4614b8e74ba1dc57cbf2ef8ef5
```

<a name="chunk-catalog-module"></a><sub>[`src/catalog.rs`](../../crates/x0k-runtime-native/src/catalog.rs) · `#catalog-module`</sub>

```rust {#catalog-module file="src/catalog.rs"}
//! The modules the repository ships, by stable name: where each one's text
//! or built seed is, its text for a host's compiler, and its seed kept by
//! pin for a load. It compiles nothing.

use std::collections::BTreeMap;
use std::fs;
use std::path::{Path, PathBuf};

use crate::seeds::Seeds;

/// Every shipped module: its name, whether it is `source` or `seed`, and
/// its path from the repository's root, one to a line
/// (`shipped-modules.txt`, beside the crate).
const SHIPPED: &str = include_str!("../shipped-modules.txt");

/// What a shipped module is.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum Shipped {
    /// Gallowglass text a host compiles, at this path.
    Source(PathBuf),
    /// A seed built with the repository, at this path.
    Seed(PathBuf),
    /// A seed this build carries, built from the repository at `path`, and
    /// the pin its bytes hash to.
    Carried { path: PathBuf, pin: String },
}

/// The bytes of every carried seed, by the file name its list gives, as this build carries them.
const CARRIED: [(&str, &[u8]); 18] = [
    ("walker.seed", x0k_seed_embed::include_seed!("../seeds/walker.seed")),
    ("call-argument.seed", x0k_seed_embed::include_seed!("../seeds/call-argument.seed")),
    ("loop-start.seed", x0k_seed_embed::include_seed!("../seeds/loop-start.seed")),
    ("loop-tally.seed", x0k_seed_embed::include_seed!("../seeds/loop-tally.seed")),
    ("plan-opened.seed", x0k_seed_embed::include_seed!("../seeds/plan-opened.seed")),
    ("plan-read.seed", x0k_seed_embed::include_seed!("../seeds/plan-read.seed")),
    ("plan-declared.seed", x0k_seed_embed::include_seed!("../seeds/plan-declared.seed")),
    ("plan-answered.seed", x0k_seed_embed::include_seed!("../seeds/plan-answered.seed")),
    ("plan-ending.seed", x0k_seed_embed::include_seed!("../seeds/plan-ending.seed")),
    ("plan-ended.seed", x0k_seed_embed::include_seed!("../seeds/plan-ended.seed")),
    ("plan-arrived.seed", x0k_seed_embed::include_seed!("../seeds/plan-arrived.seed")),
    ("plan-misfits.seed", x0k_seed_embed::include_seed!("../seeds/plan-misfits.seed")),
    ("plan-acquire.seed", x0k_seed_embed::include_seed!("../seeds/plan-acquire.seed")),
    ("plan-session.seed", x0k_seed_embed::include_seed!("../seeds/plan-session.seed")),
    ("plan-boundary.seed", x0k_seed_embed::include_seed!("../seeds/plan-boundary.seed")),
    ("plan-handoff.seed", x0k_seed_embed::include_seed!("../seeds/plan-handoff.seed")),
    ("units-planned.seed", x0k_seed_embed::include_seed!("../seeds/units-planned.seed")),
    ("units-walked.seed", x0k_seed_embed::include_seed!("../seeds/units-walked.seed")),
];

/// Why a catalog answered nothing.
#[derive(Debug, PartialEq, Eq, thiserror::Error)]
pub enum CatalogRefused {
    #[error("no module {0} is shipped")]
    Unknown(String),
    #[error("{name} is a built seed, not source")]
    NotSource { name: String },
    #[error("{name} is source, not a built seed")]
    NotBuilt { name: String },
    #[error("{name} does not read from {path}: {why}")]
    Unreadable { name: String, path: PathBuf, why: String },
    #[error("the seed made of {name} is not kept: {why}")]
    NotKept { name: String, why: String },
    #[error("{name} reads from a checkout, and this catalog has none")]
    NoCheckout { name: String },
    #[error("{name} is listed as carried, and this build carries no bytes for it")]
    NotCarried { name: String },
    #[error("the bytes this build carries as {name} hash to {held}, not to its pin {pin}")]
    PinMoved { name: String, pin: String, held: String },
}

/// The modules shipped in the repository at `root`, or in this build alone.
pub struct Catalog {
    root: Option<PathBuf>,
    modules: BTreeMap<String, Shipped>,
}

impl Catalog {
    /// The catalog of the repository at `root`, from the list this build
    /// carries.
    pub fn shipped(root: &Path) -> Catalog {
        Catalog::listed(Some(root.to_path_buf()))
    }

    /// The catalog of a node with no checkout: only its carried seeds read.
    pub fn in_build() -> Catalog {
        Catalog::listed(None)
    }

    fn listed(root: Option<PathBuf>) -> Catalog {
        let modules = SHIPPED.lines().filter_map(|line| {
            let mut fields = line.split_whitespace();
            let (name, kind, path) = (fields.next()?, fields.next()?, PathBuf::from(fields.next()?));
            let shipped = match kind {
                "source" => Shipped::Source(path),
                "seed" => Shipped::Seed(path),
                "carried" => Shipped::Carried { path, pin: fields.next()?.to_string() },
                _ => return None,
            };
            Some((name.to_string(), shipped))
        }).collect();
        Catalog { root, modules }
    }

    /// The checkout `name` reads from, or why there is none.
    fn root(&self, name: &str) -> Result<&Path, CatalogRefused> {
        self.root.as_deref().ok_or_else(|| CatalogRefused::NoCheckout { name: name.to_string() })
    }

    /// Every shipped module's name, in order.
    pub fn names(&self) -> impl Iterator<Item = &str> {
        self.modules.keys().map(String::as_str)
    }

    /// What `name` is, or why it is not shipped.
    pub fn module(&self, name: &str) -> Result<&Shipped, CatalogRefused> {
        self.modules.get(name).ok_or_else(|| CatalogRefused::Unknown(name.to_string()))
    }

    /// A source module's path and text, for a host's compiler.
    pub fn source(&self, name: &str) -> Result<(PathBuf, String), CatalogRefused> {
        let Shipped::Source(path) = self.module(name)? else {
            return Err(CatalogRefused::NotSource { name: name.to_string() });
        };
        let path = self.root(name)?.join(path);
        let text = fs::read_to_string(&path)
            .map_err(|why| CatalogRefused::Unreadable { name: name.to_string(), path: path.clone(), why: why.to_string() })?;
        Ok((path, text))
    }

    /// Keep `seed`, which a host made of the source module `name`, in
    /// `seeds`, and answer its pin.
    pub fn keep(&self, name: &str, seed: &[u8], seeds: &Seeds) -> Result<String, CatalogRefused> {
        if !matches!(self.module(name)?, Shipped::Source(_)) {
            return Err(CatalogRefused::NotSource { name: name.to_string() });
        }
        seeds.keep(seed).map_err(|why| CatalogRefused::NotKept { name: name.to_string(), why: why.to_string() })
    }

    /// Keep the built or carried module `name`'s seed in `seeds`, and
    /// answer its pin. A carried seed is kept only under the pin its list
    /// line records.
    pub fn built(&self, name: &str, seeds: &Seeds) -> Result<String, CatalogRefused> {
        let seed = match self.module(name)? {
            Shipped::Source(_) => return Err(CatalogRefused::NotBuilt { name: name.to_string() }),
            Shipped::Seed(path) => {
                let path = self.root(name)?.join(path);
                x0k_plan::seed::read_seed_file(&path)
                    .map_err(|why| CatalogRefused::Unreadable { name: name.to_string(), path: path.clone(), why: why.to_string() })?
            }
            Shipped::Carried { .. } => self.carried(name)?.to_vec(),
        };
        seeds.keep(&seed).map_err(|why| CatalogRefused::NotKept { name: name.to_string(), why: why.to_string() })
    }

    /// The bytes this build carries as the module `name`, when they hash to
    /// the pin its list line records: what a host with no seeds of its own
    /// loads a carried module from.
    pub fn carried(&self, name: &str) -> Result<&'static [u8], CatalogRefused> {
        let Shipped::Carried { path, pin } = self.module(name)? else {
            return Err(CatalogRefused::NotCarried { name: name.to_string() });
        };
        let (_, bytes) = CARRIED.iter().find(|(carried, _)| path.file_name().is_some_and(|file| file == *carried))
            .ok_or_else(|| CatalogRefused::NotCarried { name: name.to_string() })?;
        let held = Seeds::pin_of(bytes);
        if held != *pin {
            return Err(CatalogRefused::PinMoved { name: name.to_string(), pin: pin.clone(), held });
        }
        Ok(bytes)
    }
}
```

Every module on the list reads from where the list says, and a carried
one's bytes there hash to its recorded pin; a source module kept by a host is
held under its pin; a built one is kept under the hash of its bytes and loads
back; a carried one reads with no checkout; the bodies of the loop's and
the plan's steps are carried, each under the pin its list line records;
and each refusal names what it refuses.

<a name="chunk-catalog-proof"></a><sub>[`tests/catalog.rs`](../../crates/x0k-runtime-native/tests/catalog.rs) · `#catalog-proof`</sub>

```rust {#catalog-proof file="tests/catalog.rs"}
//! The catalog of shipped modules
//! (`corpora/x0k/implementation/platform/runtime-catalog.md`).
#![cfg(all(feature = "x0k-checkout", feature = "plan"))]
use x0k_runtime_native::catalog::{Catalog, CatalogRefused, Shipped};
use x0k_runtime_native::Seeds;

fn catalog() -> Catalog {
    Catalog::shipped(&x0k_env::repo_root!())
}

#[test]
fn every_shipped_module_reads_from_where_the_list_says() {
    let catalog = catalog();
    let names: Vec<&str> = catalog.names().collect();
    assert!(names.contains(&"cells/intent/fold"), "{names:?}");
    for name in names {
        let readable = match catalog.module(name).expect("listed") {
            Shipped::Source(_) => catalog.source(name).map(|(_, text)| !text.is_empty()),
            Shipped::Seed(path) => x0k_plan::seed::read_seed_file(&x0k_env::repo_root!().join(path)).map(|seed| !seed.is_empty())
                .map_err(|why| CatalogRefused::Unreadable { name: name.into(), path: path.clone(), why: why.to_string() }),
            Shipped::Carried { path, pin } => x0k_plan::seed::read_seed_file(&x0k_env::repo_root!().join(path))
                .map(|seed| Seeds::pin_of(&seed) == *pin)
                .map_err(|why| CatalogRefused::Unreadable { name: name.into(), path: path.clone(), why: why.to_string() }),
        };
        assert_eq!(readable, Ok(true), "{name}");
    }
}

#[test]
fn a_module_is_kept_under_its_pin_and_each_refusal_names_what_it_refuses() {
    let dir = tempfile::tempdir().expect("a scratch directory");
    let seeds = Seeds::beside(&dir.path().join("journal.x0kj"));
    let catalog = catalog();

    let made = b"the seed a host made of the intent fold".to_vec();
    let pin = catalog.keep("cells/intent/fold", &made, &seeds).expect("kept");
    assert_eq!(pin, Seeds::pin_of(&made));
    assert_eq!(seeds.held(&pin), Some(made), "held under its pin");

    let built = catalog.built("cells/intent/seed/intent", &seeds).expect("a built seed is kept");
    let bytes = x0k_plan::seed::read_seed_file(&x0k_env::repo_root!().join("substrate/cells/intent/programs/by-name/intent.seed")).expect("built");
    assert_eq!(built, Seeds::pin_of(&bytes), "a built seed's pin is the hash of its bytes as built");
    assert_eq!(seeds.held(&built), Some(bytes), "and it loads back");

    assert_eq!(catalog.source("cells/no-such/fold"), Err(CatalogRefused::Unknown("cells/no-such/fold".into())));
    assert_eq!(catalog.source("cells/intent/seed/intent"), Err(CatalogRefused::NotSource { name: "cells/intent/seed/intent".into() }));
    assert_eq!(catalog.built("cells/intent/fold", &seeds), Err(CatalogRefused::NotBuilt { name: "cells/intent/fold".into() }));
    assert!(matches!(catalog.keep("cells/intent/seed/intent", b"x", &seeds), Err(CatalogRefused::NotSource { .. })));
}

/// With no checkout, the walker's carried seed is kept under the pin its
/// list line records, as the bytes its path holds; every module read from
/// a checkout is refused as needing one.
#[test]
fn a_carried_seed_reads_with_no_checkout_under_its_recorded_pin() {
    let dir = tempfile::tempdir().expect("a scratch directory");
    let seeds = Seeds::beside(&dir.path().join("journal.x0kj"));
    let catalog = Catalog::in_build();
    let Ok(Shipped::Carried { path, pin }) = catalog.module("walkers/Servitor.Walker").cloned() else {
        panic!("the walker is a carried seed");
    };
    assert_eq!(catalog.built("walkers/Servitor.Walker", &seeds), Ok(pin.clone()), "kept under its recorded pin");
    let bytes = x0k_plan::seed::read_seed_file(&x0k_env::repo_root!().join(path)).expect("its path holds it");
    assert_eq!(seeds.held(&pin), Some(bytes), "the bytes the build carries are those its path holds");
    assert_eq!(catalog.source("cells/intent/fold"), Err(CatalogRefused::NoCheckout { name: "cells/intent/fold".into() }));
    assert_eq!(catalog.built("cells/intent/seed/intent", &seeds),
        Err(CatalogRefused::NoCheckout { name: "cells/intent/seed/intent".into() }));
}

/// Each body `Walk.Loop`'s and `Walk.Plan`'s steps load is carried, and
/// each function a host applies to walk an intent's units: with no checkout
/// it is kept under the pin its list line records, the BLAKE3 of the seed
/// its path holds.
#[test]
fn the_loop_and_plan_bodies_are_carried_under_the_pins_their_lines_record() {
    let dir = tempfile::tempdir().expect("a scratch directory");
    let seeds = Seeds::beside(&dir.path().join("journal.x0kj"));
    let catalog = Catalog::in_build();
    let bodies = ["Walk.Loop.loop_start", "Walk.Loop.loop_tally", "Walk.Plan.plan_opened", "Walk.Plan.plan_read",
        "Walk.Plan.plan_declared", "Walk.Plan.plan_answered", "Walk.Plan.plan_ending", "Walk.Plan.plan_ended",
        "Walk.Plan.plan_arrived", "Walk.Plan.plan_misfits"];
    let plans = ["plans/Walk.IntentPlan.units_planned".to_string(), "plans/Walk.IntentPlan.units_walked".to_string()];
    for name in bodies.into_iter().map(|body| format!("bodies/{body}")).chain(plans) {
        let Ok(Shipped::Carried { path, pin }) = catalog.module(&name).cloned() else {
            panic!("{name} is a carried seed");
        };
        assert_eq!(catalog.built(&name, &seeds), Ok(pin.clone()), "{name} is kept under its recorded pin");
        let bytes = x0k_plan::seed::read_seed_file(&x0k_env::repo_root!().join(path)).expect("its path holds it");
        assert_eq!(Seeds::pin_of(&bytes), pin, "{name}'s pin is the BLAKE3 of its seed's bytes");
        assert_eq!(seeds.held(&pin), Some(bytes), "{name} loads back as the bytes its path holds");
    }
}
```
